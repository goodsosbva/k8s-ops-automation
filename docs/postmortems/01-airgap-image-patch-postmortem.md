# 포스트모템 01: 폐쇄망 Kubernetes 수동 이미지 패치와 GitOps Drift 리스크 분석

> **문서 성격**: Day 2 운영 포스트모템 (Before vs After 개선 설계)  
> **연계 문서**: [인터랙티브 흐름도·따라가기 버전](./01-airgap-image-patch-postmortem.html) · [전체 폐쇄망 배포 아키텍처](../architecture/airgap-deploy-flow.md)  
> **익명화 기준**: 사내 도메인·호스트·네임스페이스·계정은 `skills/flow-lab-blog/anon.py` 기준으로 치환했으며, 자격 증명 값은 기재하지 않았다.

---

## 1. 배경 및 환경 제약

외부 인터넷과 분리된 폐쇄망 Kubernetes 환경에서 `svc-app` 네임스페이스의 두 워크로드(`svc-app-pipeline-api`, `svc-app-react-app`)에 신규 컨테이너 이미지를 반영해야 했다. 환경에는 다음 세 가지 구조적 제약이 있었다.

| 구분 | 항목 | 값 / 제약 내용 |
|---|---|---|
| 반입 경로 | 이미지 전달 방식 | 외부 레지스트리 직접 Pull 불가, Bastion/작업 노드(`k8s-deploy`)로 `tar` 파일 SFTP 반입 |
| 레지스트리 분리 | Nexus Push 포트 | `nexus.example.com:50000` (작업 노드에서 `nerdctl push` 시 사용) |
| 레지스트리 분리 | Nexus Pull 포트 | `nexus.example.com:55000` (클러스터 Deployment의 `image` 필드에서 워커 노드 Pull 시 사용) |
| 대상 워크로드 | Deployment / 컨테이너 | `svc-app-pipeline-api`(`pipeline-api`), `svc-app-react-app`(`react-app`) |
| 이미지 원본 | tar 내부 원본 참조 | `harbor.example.com/app/pipeline-api:20261006-164837`, `harbor.example.com/app/react-app:20261006-164836` |

> **핵심 주의점**: `tar` 파일명(`pipeline-api.tar`, `react-app.tar`)은 내부에 저장된 원본 이미지 이름·태그와 다를 수 있으며, Nexus 업로드 포트(`:50000`)와 Kubernetes Pod가 이미지를 가져오는 Pull 포트(`:55000`)가 서로 다르다.

---

## 2. 처리 순서 흐름과 값의 연결

처리가 시작되는 지점을 1번으로 두고, 앞 구간의 출력이 다음 구간의 입력이 되도록 전체 경로를 6개 구간으로 정리했다.

```mermaid
flowchart LR
  S1["1. SFTP tar 반입<br/>/root/patch-work/*.tar"]
  S2["2. nerdctl 적재·태그 확인<br/>harbor.example.com/app/*:tag"]
  S3["3. Nexus Push 등록<br/>nexus.example.com:50000/svc-app/*:tag"]
  S4["4. Deployment 이미지 지정<br/>nexus.example.com:55000/svc-app/*:tag"]
  S5["5. 롤링 업데이트·Pull<br/>kubelet / containerd (:55000)"]
  S6["6. 롤아웃·로그 검증<br/>Ready / IMAGE / logs"]

  S1 --> S2 --> S3 --> S4 --> S5 --> S6
```

### 구간별 입출력 및 실패 시 영향

| 번호 | 구간 | 입력 | 참조 리소스 / 설정 | 출력 | 누락·오류 시 결과 |
|---|---|---|---|---|---|
| 1 | 이미지 tar 반입 | 빌드 산출물 `tar` 2종 | SFTP 세션, `/root/patch-work` | 작업 노드 로컬 `tar` 파일 | `nerdctl load` 실패 (전송 중 손상 시 무결성 오류) |
| 2 | 로컬 적재 및 태그 확인 | `pipeline-api.tar`, `react-app.tar` | `nerdctl` 로컬 이미지 저장소 | `harbor.example.com/app/...:tag` | 원본 참조 불일치로 `nerdctl tag` 실패 (`image not found`) |
| 3 | Nexus Push 등록 | 원본 이미지 태그 | Nexus `:50000` 인증 정보 | `nexus.example.com:50000/svc-app/...:tag` | `401 Unauthorized` 또는 포트 오기재로 업로드 중단 |
| 4 | Deployment 이미지 지정 | Nexus `:55000` Pull 주소 | `Deployment` 매니페스트, `kube-apiserver` | 갱신된 `spec.template.spec.containers[*].image` | `:50000` 오기재 시 Pull 실패, GitOps `selfHeal: true` 환경에서는 Drift 원복 |
| 5 | 롤링 업데이트 및 Pull | 새 Pod 스펙 (`:55000`) | `kubelet`, `containerd`, Nexus `:55000` | 새 이미지 적재 및 신규 Pod 기동 | `ImagePullBackOff` 발생 (기존 Pod는 롤링 전략 범위 내 유지) |
| 6 | 롤아웃 및 로그 검증 | 신규 Pod 상태·로그 | `kubectl rollout status`, `kubectl logs` | 배포 완료 확인 | 검증 생략 시 앱 기동 오류·구버전 잔존 미탐지 (배포 자체는 중단되지 않음) |

### 서로 같아야 하는 핵심 값

| 연결 항목 | 한쪽 값 | 다른 쪽 값 | 다르면 생기는 일 |
|---|---|---|---|
| 원본 이미지 태그 | `nerdctl images`에 출력된 원본 이름:태그 | `nerdctl tag <원본>` 첫 번째 인자 | `image not found` 오류로 재태깅 실패 |
| 저장소 경로·태그 | Push 주소의 `/svc-app/<앱>:<태그>` | Pull 주소의 `/svc-app/<앱>:<태그>` | Nexus에 없는 태그를 조회해 `manifest unknown` 발생 |
| 컨테이너 이름 | `Deployment`의 `spec.template.spec.containers[*].name` | `kubectl set image`의 `<컨테이너명>=<이미지>` | `unable to find container named ...` 오류로 반영 거부 |
| 레지스트리 포트 분리 | `nerdctl push` 대상 `:50000` | `Deployment`의 `image` 대상 `:55000` | 작업 노드 Push 실패 또는 워커 노드 Pull 연결 거부 |

### 역할 분리와 합치면 생기는 문제

| 구성 요소 | 종류 | 왜 따로 있어야 하는가 | 합치거나 생략하면 생기는 문제 |
|---|---|---|---|
| 변경 전 YAML 백업 파일 | 파일 | 명령형 변경 전 스펙과 기존 이미지 참조를 로컬에 고정한다 | 롤백 기준이 클러스터 리비전 히스토리에만 의존해 연속 실패 시 정상 버전을 잃는다 |
| Nexus Push(`:50000`) / Pull(`:55000`) | 프로그램(엔드포인트) | 쓰기 권한이 있는 업로드 경로와 읽기 전용 클러스터 Pull 경로를 분리한다 | 워커 노드에 쓰기 경로를 열거나, 반대로 읽기 전용 포트에 Push를 시도해 권한·통신 오류가 난다 |
| 작업 노드 `nerdctl` / 워커 노드 `containerd` | 프로그램 | `nerdctl load`는 작업 노드 로컬 캐시에만 적재되며 클러스터 노드로 전파되지 않는다 | 작업 노드에 적재만 하고 Push를 생략하면 워커 노드에서 `ImagePullBackOff`가 발생한다 |
| 이미지 반입 CLI / GitOps 컨트롤러 | 프로그램 | 폐쇄망 레지스트리 적재(명령형 I/O)와 클러스터 상태 수렴(선언형 Git)은 책임이 다르다 | CLI가 GitOps 관리 대상에 `kubectl set image`를 직접 실행하면 Drift 또는 자동 원복 충돌이 생긴다 |

---

## 3. 당시 수행 절차 (Before)

당시 긴급 패치에서는 작업 노드(`k8s-deploy`)에서 다음 4단계 수동 절차로 반영을 완료했다.

### 3-1. 이미지 반입 및 변경 전 Deployment 백업

```bash
# 작업 디렉터리 준비 (k8s-deploy)
mkdir -p /root/patch-work

# SFTP 세션에서 로컬 tar 파일 업로드
# sftp> cd /root/patch-work
# sftp> put "pipeline-api.tar"
# sftp> put "react-app.tar"

# 파일 크기, 현재 컨텍스트 확인 및 변경 전 Deployment YAML 백업
ls -lh /root/patch-work/pipeline-api.tar /root/patch-work/react-app.tar
kubectl config current-context
kubectl get deployment -n svc-app \
  svc-app-pipeline-api svc-app-react-app \
  -o yaml > /root/patch-work/deployment-before-patch.yaml
```

### 3-2. tar 적재, 원본 태그 확인 및 Nexus Push (`:50000`)

```bash
cd /root/patch-work
nerdctl load -i pipeline-api.tar
nerdctl load -i react-app.tar
nerdctl images | grep 20261006

nerdctl tag harbor.example.com/app/pipeline-api:20261006-164837 \
  nexus.example.com:50000/svc-app/pipeline-api:20261006-164837
nerdctl tag harbor.example.com/app/react-app:20261006-164836 \
  nexus.example.com:50000/svc-app/react-app:20261006-164836

nerdctl login nexus.example.com:50000
nerdctl push nexus.example.com:50000/svc-app/pipeline-api:20261006-164837
nerdctl push nexus.example.com:50000/svc-app/react-app:20261006-164836
```

### 3-3. Pull 포트(`:55000`) 지정 Deployment 이미지 교체

```bash
kubectl set image deployment/svc-app-pipeline-api \
  pipeline-api=nexus.example.com:55000/svc-app/pipeline-api:20261006-164837 \
  -n svc-app

kubectl set image deployment/svc-app-react-app \
  react-app=nexus.example.com:55000/svc-app/react-app:20261006-164836 \
  -n svc-app
```

### 3-4. 롤아웃, 이미지 태그, Pod 상태 및 로그 검증

```bash
kubectl rollout status deployment/svc-app-pipeline-api -n svc-app
kubectl rollout status deployment/svc-app-react-app -n svc-app

kubectl get deployment -n svc-app \
  svc-app-pipeline-api svc-app-react-app \
  -o 'custom-columns=NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image'

kubectl get pods -n svc-app -o wide
kubectl logs -n svc-app deployment/svc-app-pipeline-api --tail=100
kubectl logs -n svc-app deployment/svc-app-react-app --tail=100
```

---

## 4. 리스크 및 한계 분석

당시 패치는 정상 완료되었지만, 운영 표준(Production Readiness) 관점에서 재검토한 결과 세 가지 구조적 리스크가 확인되었다.

### 리스크 1: GitOps(`selfHeal: true`) 환경과 충돌하는 명령형 Drift

- `kubectl set image`는 클러스터 라이브 오브젝트의 `spec.template.spec.containers[*].image`만 직접 수정한다.
- Argo CD가 관리하는 워크로드에서는 Git 저장소의 선언된 태그와 클러스터 상태가 어긋나는 **OutOfSync(Drift)**가 발생한다.
- 특히 `automated.selfHeal: true`가 켜진 애플리케이션은 Argo CD가 몇 분 안에 이미지를 **Git의 구버전으로 자동 원복**해 패치가 무력화된다.

### 리스크 2: 수동 태깅·포트 오타 및 `tar` 무결성(`sha256`) 미검증

- SFTP 전송 완료 여부만 `ls -lh`로 확인했기 때문에, 전송 중 일부 바이트가 손상되거나 의도하지 않은 빌드 파일이 반입되어도 사전에 걸러내지 못한다.
- `:50000`(Push)과 `:55000`(Pull), 네임스페이스, 타임스탬프 태그(`20261006-164837` vs `20261006-164836`)를 사람이 매번 복사·치환하므로 오타 위험이 상존한다.
- 변경 가능한 태그(`:20261006-164837`)만 참조하면 동일 태그로 덮어쓰기가 발생했을 때 노드 간 이미지 불일치가 생길 수 있다.

### 리스크 3: `kubectl rollout undo` 기반 롤백의 한계

- 일반적으로 명령형 롤백에 `kubectl rollout undo`를 떠올리지만, **연속 2회 잘못된 패치가 들어가면 직전 리비전 역시 실패한 버전**이므로 정상 버전으로 돌아가지 못한다.
- 또한 `kubectl rollout status --timeout`이 만료될 때까지 기다려야 실패를 인지할 수 있어, `ImagePullBackOff`나 `ErrImagePull` 같은 명백한 실패 상황에서도 복구 판단이 늦어진다.

---

## 5. Before vs After 개선 비교

| 비교 항목 | Before (당시 수동 패치) | After (개선 설계 · 자동화 CLI + 선언적 경계) |
|---|---|---|
| 반입 파일 무결성 | `ls -lh`로 파일 크기만 육안 확인 | `sha256sum` 체크섬 검증 실패 시 즉시 중단 |
| 이미지 버전 식별 | 가변 태그(`:20261006-164837`) 수동 입력 | Push 직후 레지스트리 `@sha256:...` **불변 digest** 추출 및 고정 |
| 포트·경로 변환 | `:50000` / `:55000`을 사람이 명령마다 직접 치환 | 설정 프로파일(`push_registry`, `pull_registry`)로 자동 매핑 |
| 사전 검증 | 실제 적용 후 오류 확인 | `--dry-run`으로 체크섬·태그 파싱·대상 컨텍스트·매핑 결과 사전 출력 |
| 실패 탐지 속도 | `rollout status` 타임아웃까지 대기 | Pod `containerStatuses[*].state.waiting.reason`(`ImagePullBackOff`, `ErrImagePull`, `CrashLoopBackOff`) 조기 감지 |
| 롤백 방식 | YAML 백업 수동 보관 또는 `rollout undo` 의존 | **패치 전 실행 중이던 digest 스냅샷**을 저장해 실패 시 해당 digest로 명시적 복구 |
| 변경 이력 감사 | 터미널 이력에만 분산 | 실행 시각·컨텍스트·전/후 digest·결과를 **JSON 감사 로그**로 기록 |
| GitOps 경계 | 클러스터 직접 `kubectl set image` (Drift 유발) | `--mode direct`(비-GitOps 전용)와 `--mode gitops`(반입·검증만 CLI, 반영은 Git PR) 명확히 분리 |

---

## 6. 개선 설계 (Day 5~6 `k8s-ops-automation` CLI 스펙)

이 포스트모템의 개선안은 그대로 `k8s-ops-automation` 폐쇄망 패치 자동화 CLI의 요구사항 스펙으로 연결된다.

### 6-1. 모드별 책임 경계

| 모드 | 대상 환경 | CLI 수행 범위 | 클러스터 반영 주체 |
|---|---|---|---|
| `--mode direct` (1주차 MVP) | GitOps 미적용 폐쇄망 클러스터 | `sha256` 검증 → 로드·재태깅·Push → digest 추출 → 패치 전 digest 스냅샷 저장 → 반영 → `Waiting.Reason` 조기 감지 → 실패 시 스냅샷 digest 복구 → JSON 감사 로그 | CLI (`kubectl set image` + digest 고정) |
| `--mode gitops` (확장 설계) | Argo CD 관리 클러스터 | `sha256` 검증 → 로드·재태깅·Push → digest 추출 → GitOps 저장소 `values.yaml` 업데이트 패치/PR 생성 → JSON 감사 로그 | Argo CD (PR 머지 후 선언적 Sync) |

### 6-2. 자동화 파이프라인 동작 명세

1. **사전 점검 (`--dry-run` 지원)**
   - `sha256` 매니페스트와 `tar` 파일 해시 대조 (불일치 시 즉시 종료 코드 `2` 반환).
   - 현재 `kubectl` 컨텍스트, 대상 네임스페이스·Deployment·컨테이너 이름 존재 여부 사전 확인.
   - `tar` 내부 이미지 이름 파싱 및 `push_registry(:50000)` → `pull_registry(:55000)` 변환 결과를 실행 전 출력.
2. **패치 전 스냅샷 저장**
   - 변경 전 Deployment의 현재 `image`와 Running Pod의 실제 `imageID`(`@sha256:...`)를 JSON 스냅샷으로 저장한다.
3. **적재·Push·digest 고정**
   - `nerdctl load` → Push 레지스트리(`:50000`) 태깅·업로드 → 레지스트리가 반환한 `repoDigest`를 획득해 Pull 레지스트리(`:55000`)의 `<repo>@sha256:<digest>` 참조를 생성한다.
4. **조기 실패 감지 및 스냅샷 기반 명시적 롤백**
   - 롤아웃 감시 루프에서 신규 ReplicaSet의 Pod `Waiting.Reason`이 `ImagePullBackOff`, `ErrImagePull`, `InvalidImageName`, `CrashLoopBackOff`에 진입하면 타임아웃을 기다리지 않고 즉시 중단한다.
   - `kubectl rollout undo` 대신 **2단계에서 저장한 패치 전 정상 digest**로 Deployment 이미지를 명시적으로 복구해 연속 실패 시에도 안전하게 되돌린다.
5. **JSON 감사 로그 출력**
   - `timestamp`, `operator`, `kube_context`, `namespace`, `deployment`, `tar_sha256`, `previous_image`, `target_image_digest`, `mode`, `status`, `rollback_triggered` 필드를 JSON Lines(`.jsonl`)로 남긴다.

---

## 7. 후속 액션 아이템

| 우선순위 | 작업 항목 | 목표 시점 | 완료 기준 (DoD) |
|---|---|---|---|
| P0 | 로컬 `kind` + 로컬 레지스트리 환경에서 `direct` 모드 CLI MVP 구현 (`sha256` 검증, `--dry-run`, digest 스냅샷 롤백, `Waiting.Reason` 조기 감지, JSON 감사 로그) | Week 1 Day 5~6 | 정상 패치 및 의도적 `ImagePullBackOff` 유발 시 자동 스냅샷 롤백 실행 로그 확보 |
| P1 | Helm Chart + GitHub Actions(Trivy 스캔 + `values.yaml` 자동 PR) + Argo CD 선언적 배포 파이프라인 구축 | Week 2 | PR 머지만으로 배포·선언적 롤백이 동작하는 증적 로그 커밋 |
| P2 | `--mode gitops` 확장 (CLI는 반입·digest 추출까지만 담당하고 Git PR 생성 위임) | Week 6 (여유분) | Argo CD `selfHeal: true` 환경에서 Drift 없이 패치 반영 확인 |
