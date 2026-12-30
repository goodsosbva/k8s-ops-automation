# 포스트모템 02: GitOps 배포 중단 및 워커 노드 Harbor Pull 401 장애 분석

> **문서 성격**: Day 2~3 운영 포스트모템 (장애 RCA 및 Before vs After 개선 설계)  
> **연계 문서**: [인터랙티브 흐름도·따라가기 버전](./02-gitops-harbor-401-postmortem.html) · [전체 폐쇄망 배포 아키텍처](../architecture/airgap-deploy-flow.md)  
> **익명화 기준**: 사내 도메인·호스트·계정은 `skills/flow-lab-blog/anon.py` 기준으로 치환했으며, 비밀번호·토큰 값은 자리표시자로 처리했다.

---

## 1. 장애 요약

| 항목 | 내용 |
|---|---|
| 영향 범위 | `dev`, `stg` 환경의 GitOps 자동 동기화 중단 및 `ccms-dev-user` 신규 Pod 기동 실패 |
| 1차 증상 | Argo CD `Settings > Repositories`에서 대상 GitLab 저장소 연결 상태 `Failed` |
| 2차 증상 | GitLab 연결 복구 후 Argo CD Sync는 정상 완료되었으나, 신규 Pod가 `ImagePullBackOff` (`401 Unauthorized`)로 정지 |
| 근본 원인 | 비밀번호 변경 이후 두 곳의 정적 인증 정보가 갱신되지 않음: ① Argo CD 기존 GitLab 저장소 연결 정보, ② `imagePullSecrets` 미사용 환경에서 실제 Pull을 담당하는 워커 노드의 `/etc/containerd/config.toml` Harbor 인증 정보 |
| 당시 긴급 조치 | Argo CD 저장소 인증 갱신 → 워커 노드 `/etc/containerd/config.toml` Harbor 인증 갱신 및 `containerd` 재시작 |
| 복구 결과 | `dev`, `stg` 환경 신규 Pod 이미지 Pull 및 GitOps 배포 정상화 |

---

## 2. 장애 타임라인

| 단계 | 발생 현상 / 수행 작업 | 확인 지점 | 상태 |
|---|---|---|---|
| T1 | 계정 비밀번호 변경 이후 Argo CD의 Application 배포가 더 이상 반영되지 않음 | Argo CD `Settings > Repositories` | GitLab 저장소 연결 `Failed` |
| T2 | Argo CD 기존 저장소 연결의 인증 정보를 새 비밀번호로 갱신 | Argo CD UI | `Connection Successful`, Application Sync 재개 |
| T3 | 동기화로 생성된 `dev` 환경 `ccms-dev-user` 신규 Pod가 Ready로 넘어가지 못함 | `kubectl get pods -A` | `ImagePullBackOff` |
| T4 | 빌드·Harbor Push·Argo CD Sync는 모두 정상임을 확인하고, Pod 이벤트에서 `401 Unauthorized` 메시지 확인 | `kubectl describe pod` | 실패 구간을 워커 노드 이미지 Pull로 특정 |
| T5 | Pod의 `spec.imagePullSecrets`가 비어 있고 Helm 설정이 `imagePullSecret.create: false`임을 확인 | `kubectl get pod -o jsonpath` | 실제 인증 경로가 워커 노드 `containerd`임을 특정 |
| T6 | 워커 노드 `/etc/containerd/config.toml`의 Harbor 인증 정보를 갱신하고 `systemctl restart containerd` 수행 | `k8s-worker-*` 노드 | `dev`/`stg` 신규 Pod 이미지 Pull 및 배포 정상화 |

---

## 3. 처리 순서 흐름과 인증 경로 분리

GitOps 배포에서 **Git 동기화 인증**과 **컨테이너 이미지 Pull 인증**은 서로 다른 주체가 서로 다른 단계에서 수행한다. 처리 시작점인 GitLab 동기화를 1번으로 두고 6개 구간으로 정리했다.

```mermaid
flowchart LR
  S1["1. GitLab 저장소 연결<br/>Argo CD Repo Credential"]
  S2["2. Argo CD Sync<br/>Deployment/Pod 스펙 반영"]
  S3["3. 스케줄링·CRI 호출<br/>kubelet → containerd"]
  S4["4. imagePullSecrets 확인<br/>미지정 시 노드 설정 폴백"]
  S5["5. Harbor 인증·Pull<br/>/etc/containerd/config.toml"]
  S6["6. 이미지 적재·Pod 기동<br/>dev / stg Running"]

  S1 --> S2 --> S3 --> S4 --> S5 --> S6
```

### 구간별 입출력 및 장애 지점

| 번호 | 구간 | 입력 | 참조 리소스 / 설정 | 출력 | 누락·오류 시 결과 |
|---|---|---|---|---|---|
| 1 | GitLab 저장소 연결 | Git 저장소 URL | Argo CD Repository Credential | 최신 매니페스트 커밋 조회 | `Failed` — 동기화 자체가 중단됨 (1차 장애) |
| 2 | Argo CD Sync | Git 매니페스트 | Argo CD Application Controller | 클러스터 Deployment·Pod 갱신 | 새 이미지 태그가 클러스터에 반영되지 않음 |
| 3 | 스케줄링·CRI 호출 | 신규 Pod 스펙 | `kube-scheduler`, `kubelet` | 워커 노드 `containerd`에 `PullImage` 요청 | 노드 배정 지연(`Pending`) |
| 4 | `imagePullSecrets` 확인 | Pod `spec.imagePullSecrets` | 네임스페이스 `dockerconfigjson` Secret | 레지스트리 자격 증명(또는 빈 값) | **중단되지 않고 워커 노드 `containerd` 정적 설정으로 폴백** |
| 5 | Harbor 인증·Pull | 이미지 주소 `harbor.example.com/ccms/dev-user:<tag>` | `/etc/containerd/config.toml` | `HEAD /v2/ccms/dev-user/manifests/<tag>` (`200 OK`) | **`401 Unauthorized` → `ImagePullBackOff` (2차 장애)** |
| 6 | 이미지 적재·Pod 기동 | 이미지 레이어 | `containerd`, `kubelet` | 컨테이너 생성 및 `Running` | `dev`/`stg` 신규 Pod 기동 실패 |

### 근본 원인 분석 (RCA): 왜 빌드·Push·Sync는 성공인데 Pull만 401이 났는가

1. **인증 주체가 세 갈래로 분리되어 있었다**:
   - **CI 파이프라인(빌드·Push)**: 새 비밀번호(또는 별도 CI 토큰)로 Harbor Push 성공.
   - **Argo CD(Git Sync)**: T2에서 저장소 연결 비밀번호를 갱신해 매니페스트 동기화 성공.
   - **워커 노드 `containerd`(이미지 Pull)**: Pod에 `imagePullSecrets`가 없는 상태(`imagePullSecret.create: false`)였기 때문에, `kubelet`은 자격 증명을 넘기지 못했고 `containerd`가 노드의 `/etc/containerd/config.toml`에 저장된 **이전 Harbor 비밀번호**로 인증을 시도해 `401 Unauthorized`가 발생했다.
2. **Kubernetes 이미지 Pull 인증 우선순위를 모르면 추적이 길어진다**:
   - 우선순위 1: Pod `spec.imagePullSecrets` (또는 연결된 ServiceAccount의 `imagePullSecrets`)
   - 우선순위 2: 위 항목이 비어 있으면 노드 컨테이너 런타임(`containerd`)의 레지스트리 인증 설정(`/etc/containerd/config.toml` 또는 `hosts.toml`)을 사용
   - 따라서 클러스터 안에서 Secret을 찾아도 보이지 않을 때, 즉시 노드 레벨 `containerd` 설정으로 시야를 넓혀야 원인을 특정할 수 있다.

### 서로 같아야 하는 핵심 값

| 연결 항목 | 한쪽 값 | 다른 쪽 값 | 다르면 생기는 일 |
|---|---|---|---|
| GitLab 자격 증명 | GitLab 계정의 현재 비밀번호/토큰 | Argo CD `Settings > Repositories` 등록 인증 정보 | 저장소 연결 `Failed`, Argo CD Sync 중단 |
| 레지스트리 호스트 키 | Pod `spec.containers[*].image`의 호스트(`harbor.example.com`) | `config.toml`의 `registry.configs."harbor.example.com".auth` | 호스트 매칭 실패로 익명 Pull 시도 → `401 Unauthorized` |
| Harbor 자격 증명 | Harbor 계정의 현재 비밀번호/로봇 토큰 | `config.toml`(또는 `imagePullSecrets`)의 `username`/`password` | `HEAD /v2/.../manifests/<tag>: 401 Unauthorized` → `ImagePullBackOff` |
| `imagePullSecrets` 이름 (개선 후) | Pod/ServiceAccount의 `imagePullSecrets[*].name` | 같은 네임스페이스의 `kubernetes.io/dockerconfigjson` Secret 이름 | Secret 미조회로 익명 Pull 시도 → `ImagePullBackOff` |

### 역할 분리와 합치면 생기는 문제

| 구성 요소 | 종류 | 왜 따로 있어야 하는가 | 합치거나 생략하면 생기는 문제 |
|---|---|---|---|
| GitLab 저장소 인증 / Harbor 레지스트리 인증 | 설정(인증) | 코드·매니페스트 조회 권한과 컨테이너 이미지 Pull 권한은 대상 시스템과 회전 주기가 다르다 | 개인 계정에 두 권한을 묶어두면 비밀번호 1회 변경 시 GitOps Sync와 워커 노드 Pull이 연쇄 중단된다 |
| 네임스페이스 `imagePullSecrets` / 노드 `containerd` 설정 | k8s 기본 리소스 / 파일 | 워크로드별 접근 경계(최소 권한)는 클러스터 리소스로 선언적으로 관리해야 한다 | 노드 파일에 공용 계정을 넣으면 해당 노드의 모든 네임스페이스 Pod가 동일 권한으로 이미지를 끌어올 수 있다 |
| Harbor Robot Account / 개인 사용자 계정 | 계정(권한) | 기계 간 통신은 Pull 전용 최소 권한과 독립 만료 주기가 필요하다 | 담당자 비밀번호 변경이나 퇴사 시 운영 클러스터 전체의 신규 Pod 스케줄링이 멈춘다 |

---

## 4. 당시 진단 및 긴급 조치 명령 (Before)

### 4-1. 신규 Pod 이벤트 및 `imagePullSecrets` 확인

```bash
# 실패한 신규 Pod 조회
kubectl get pods -A | grep ccms-dev-user

# Pod 이벤트에서 401 Unauthorized 오류 및 이미지 경로 확인
kubectl describe pod -n dev <new-pod>
# 확인된 이벤트:
# Failed to pull image "harbor.example.com/ccms/dev-user:<tag>":
# HEAD https://harbor.example.com/v2/ccms/dev-user/manifests/<tag>: 401 Unauthorized
# Back-off pulling image ... (ImagePullBackOff)

# Pod에 imagePullSecrets가 연결되어 있는지 확인 (출력 없음 확인)
kubectl get pod -n dev <new-pod> \
  -o jsonpath='{.spec.imagePullSecrets[*].name}'
```

### 4-2. 워커 노드 `containerd` 인증 갱신 및 재시작

```bash
# 각 워커 노드(k8s-worker-1, k8s-worker-2 ...)에서 실행
sudo vi /etc/containerd/config.toml
```

```toml
# /etc/containerd/config.toml 일부
[plugins."io.containerd.grpc.v1.cri".registry.configs."harbor.example.com".auth]
  username = "<Harbor 계정>"
  password = "<변경된 비밀번호>"
```

```bash
# 변경 반영을 위해 containerd 재시작 및 상태 확인
sudo systemctl restart containerd
sudo systemctl status containerd --no-pager

# dev / stg 환경 신규 Pod 정상 기동 확인
kubectl get pods -n dev -l app=ccms-dev-user -o wide
kubectl get pods -n stg -l app=ccms-dev-user -o wide
```

---

## 5. 당시 긴급 조치의 프로덕션 3대 리스크

긴급 장애 복구 자체는 신속하게 성공했지만, `/etc/containerd/config.toml`을 워커 노드마다 직접 편집하고 재시작하는 방식은 운영 환경에서 세 가지 심각한 리스크를 남긴다.

1. **평문 자격 증명 노출 및 과도한 권한 범위**
   - `/etc/containerd/config.toml`에 레지스트리 계정과 비밀번호가 평문(또는 단순 Base64)으로 저장된다.
   - 노드 전역 설정이므로 해당 노드에 스케줄된 **모든 네임스페이스의 Pod가 동일한 Harbor 계정 권한을 공유**해 테넌트 격리가 무너진다.
2. **노드 증설·교체(Auto Scaling / Re-provisioning) 시 설정 유실**
   - 수동 SSH 편집은 IaC/구성 관리에 기록되지 않으므로, 장애 교체나 오토스케일링으로 새 워커 노드가 합류하면 동일한 `401 Unauthorized` 장애가 재발한다.
   - 노드 수가 늘어날수록 노드 간 설정 불일치(Configuration Drift)가 발생해 특정 노드에 배정된 Pod만 실패하는 간헐적 장애로 이어진다.
3. **컨테이너 런타임 재시작 영향 범위**
   - `systemctl restart containerd`는 잘못된 TOML 구문 오타가 있을 경우 노드 전체가 `NotReady` 상태로 빠질 위험이 있다.
   - 기존 `containerd-shim` 프로세스는 살아 있더라도 재시작 시점에 신규 Pod 생성, 이미지 Pull, Probe 연결이 일시적으로 흔들릴 수 있다.

---

## 6. Before vs After 개선 비교 및 정석 설계

### 6-1. Before vs After 비교표

| 비교 항목 | Before (당시 긴급 복구) | After (프로덕션 정석 설계) |
|---|---|---|
| 인증 주체 | 개인/공용 Harbor 계정 (비밀번호 변경 시 연쇄 장애) | **Harbor Robot Account** (프로젝트·Pull 전용 최소 권한, 독립 만료 정책) |
| 인증 전달 경로 | 워커 노드 `/etc/containerd/config.toml` 수동 편집 | 네임스페이스별 `kubernetes.io/dockerconfigjson` **`imagePullSecrets`** |
| GitOps 저장소 인증 | 개인 GitLab 계정 비밀번호 | GitLab **Deploy Token / Project Access Token** (Read-Only) |
| 노드 확장성 | 새 노드 합류 시 설정 누락으로 401 재발 | 클러스터 리소스 기반이라 노드 증설·교체 시 추가 작업 불필요 |
| 갱신 영향도 | 노드마다 SSH 접속 + `containerd` 재시작 필요 | Secret 갱신만으로 즉시 반영 (런타임 재시작 불필요) |
| 시크릿 암호화·회전 | 노드 로컬 파일 평문 보관 | **Sealed Secrets**(Git 암호화 커밋) 또는 **External Secrets Operator(ESO)** 기반 주기적 로테이션 |

### 6-2. 1단계 즉시 적용안: Harbor Robot Account + 네임스페이스별 `imagePullSecrets`

Harbor에서 `ccms` 프로젝트 전용 Pull-only Robot Account(`robot$ccms+k8s-pull`)를 발급하고, 네임스페이스(`dev`, `stg`)별로 `imagePullSecrets`를 분리해 Helm 값에 명시한다.

```bash
# 네임스페이스별 Pull 전용 Secret 생성 (토큰 값은 셸 히스토리 남지 않게 환경변수/파일 경유)
kubectl create secret docker-registry harbor-pull-secret \
  --namespace dev \
  --docker-server=harbor.example.com \
  --docker-username='robot$ccms+k8s-pull' \
  --docker-password="$HARBOR_ROBOT_TOKEN" \
  --dry-run=client -o yaml | kubectl apply -f -
```

```yaml
# Helm values-dev.yaml (기존 imagePullSecret.create: false 제거)
imagePullSecrets:
  - name: harbor-pull-secret
```

또는 네임스페이스의 기본 `ServiceAccount`에 `imagePullSecrets`를 패치해 워크로드 매니페스트 중복을 줄일 수 있다.

```bash
kubectl patch serviceaccount default -n dev \
  -p '{"imagePullSecrets": [{"name": "harbor-pull-secret"}]}'
```

### 6-3. 2단계 시크릿 관리 고도화 비교 (GitOps 호환)

| 방식 | 동작 구조 | 장점 | 적합한 환경 |
|---|---|---|---|
| **Sealed Secrets** | `kubeseal`로 공개키 암호화한 `SealedSecret` CRD를 Git에 커밋 → 클러스터 컨트롤러가 `Secret`으로 복호화 | 외부 KMS/Vault 없는 폐쇄망에서도 GitOps로 Secret 버전 관리 가능 | **폐쇄망·온프레미스 환경** (마스터 키 백업·복원 스크립트 필수) |
| **External Secrets Operator (ESO)** | Vault / AWS Secrets Manager의 Robot 토큰을 주기적(`refreshInterval`)으로 조회해 K8s `Secret` 동기화 | 토큰 로테이션 자동화, 감사 로그 중앙화 | 중앙 시크릿 저장소(Vault/KMS)가 구축된 환경 |

> **참고 (containerd 최신 설정 구조)**: 부득이하게 노드 레벨 레지스트리 설정(예: 사설 CA, 미러 설정)이 필요한 경우에도 구형 `config.toml` 인라인 설정 대신 `config_path = "/etc/containerd/certs.d"` 디렉터리 기반 `hosts.toml`을 Ansible 등 구성 관리 도구로 배포해 런타임 재시작과 설정 드리프트를 최소화한다.

---

## 7. 후속 액션 아이템

| 우선순위 | 작업 항목 | 목표 시점 | 완료 기준 (DoD) |
|---|---|---|---|
| P0 | `k8s-gitops-platform-lab`에서 GHCR + `imagePullSecrets` 기반 Pull 인증 및 `ImagePullBackOff` 장애 재현 런북 작성 | Week 2 | 잘못된 Secret 주입 시 `401` 재현 및 Secret 교정으로 런타임 재시작 없이 복구 확인 |
| P1 | GitOps 저장소 인증을 개인 계정 대신 읽기 전용 Deploy Token으로 분리하는 체크리스트 정리 | Week 2 | 비밀번호 변경과 배포 파이프라인의 결합 제거 문서화 |
| P2 | `kind` + Calico 환경에 Sealed Secrets(마스터 키 백업/복원 스크립트 포함) 및 최소 권한 RBAC 적용 | Week 5 | 클러스터 재생성 후에도 `SealedSecret` 복호화·Pod Pull 정상 검증 |
