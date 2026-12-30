# 아키텍처 다이어그램: 폐쇄망 Kubernetes 이미지 반입·배포 및 인증 경계

> **문서 성격**: Day 3 아키텍처 설계 문서 (Before 수동 운영 vs After 선언적 자동화)  
> **연계 문서**: [인터랙티브 흐름도·따라가기 버전](./airgap-deploy-flow.html) · [포스트모템 01: 폐쇄망 이미지 패치](../postmortems/01-airgap-image-patch-postmortem.md) · [포스트모템 02: GitOps/Harbor 401 복구](../postmortems/02-gitops-harbor-401-postmortem.md)  
> **익명화 기준**: 사내 도메인·호스트·IP 대역은 `skills/flow-lab-blog/anon.py` 기준으로 치환했다 (`harbor.example.com`, `nexus.example.com`, `gitlab.example.com`, `10.0.x.x`).

---

## 1. 엔드투엔드 폐쇄망 반입·배포 아키텍처

외부망에서 빌드된 이미지가 DMZ/Bastion의 무결성·취약점 검증을 거쳐 폐쇄망 레지스트리(Push `:50000` / Pull `:55000` 또는 Harbor)에 등록되고, GitOps(GitLab + Argo CD)와 `imagePullSecrets`를 통해 워커 노드 `containerd`로 전달되는 전체 데이터·인증·트래픽 흐름이다.

```mermaid
flowchart LR
  subgraph EXT["1. 외부망 / 반입 경계 (DMZ · Bastion)"]
    TAR["이미지 tar + sha256<br/>(pipeline-api, react-app)"]
    CLI["k8s-ops-automation CLI<br/>sha256 검증 · Trivy 스캔<br/>nerdctl load / tag"]
  end

  subgraph REG["2. 사설 레지스트리 (폐쇄망)"]
    PUSH["Nexus Push 엔드포인트<br/>nexus.example.com:50000<br/>(쓰기 권한)"]
    STORE[("컨테이너 이미지 저장소<br/>불변 @sha256 digest")]
    PULL["Nexus Pull (:55000) /<br/>Harbor (harbor.example.com)<br/>(Pull 전용 Robot Account)"]
  end

  subgraph GITOPS["3. GitOps 제어 평면"]
    GIT["GitLab GitOps 저장소<br/>values.yaml (digest 고정)<br/>Deploy Token (Read-Only)"]
    ARGO["Argo CD<br/>Polling · App-of-Apps<br/>선언적 상태 수렴"]
  end

  subgraph K8S["4. Kubernetes 클러스터 (10.0.x.x)"]
    API["kube-apiserver<br/>Deployment · SealedSecret"]
    SEC["imagePullSecrets<br/>(네임스페이스별 Pull 전용)"]
    NODE["워커 노드 (k8s-worker-N)<br/>kubelet → containerd(CRI)"]
    POD["신규 Pod (svc-app / dev / stg)<br/>Rolling Update · Ready 검증"]
  end

  TAR -->|"SFTP 반입"| CLI
  CLI -->|"nerdctl push (:50000)"| PUSH
  PUSH --> STORE
  STORE --> PULL
  CLI -.->|"--mode gitops: digest PR"| GIT
  CLI -.->|"--mode direct (비-GitOps):<br/>스냅샷 + digest 적용"| API
  GIT -->|"Read-Only 인증"| ARGO
  ARGO -->|"선언적 Sync"| API
  API --> NODE
  SEC -->|"자격 증명 전달"| NODE
  NODE -->|"HTTPS Pull (:55000 / 443)"| PULL
  NODE --> POD
```

---

## 2. 인증 및 제어 흐름 비교 (Before vs After)

두 건의 포스트모템에서 드러난 문제의 공통점은 **"명령형 직접 조작"과 "노드/개인 계정에 묶인 인증"**이었다. 아래 시퀀스 다이어그램은 기존 운영(Before)과 개선 아키텍처(After)의 경계 차이를 보여 준다.

```mermaid
sequenceDiagram
  autonumber
  participant Op as 운영자 / CLI (k8s-deploy)
  participant Reg as 사설 레지스트리 (Nexus/Harbor)
  participant Git as GitLab + Argo CD
  participant K8s as kube-apiserver / Secret
  participant Node as 워커 노드 (kubelet + containerd)

  rect rgb(234, 242, 253)
    Note over Op,Node: After (권장 선언적 경로 — GitOps + 불변 digest + Robot Account)
    Op->>Op: 1. tar sha256 무결성 검증 & Trivy 취약점 스캔
    Op->>Reg: 2. nerdctl push (:50000) 및 불변 @sha256 digest 획득
    Op->>Git: 3. values.yaml digest 업데이트 PR 생성 (--mode gitops)
    Git->>K8s: 4. Argo CD가 Read-Only Deploy Token으로 Sync 반영
    K8s->>Node: 5. Pod 스펙 + 네임스페이스 imagePullSecrets(Robot Account) 전달
    Node->>Reg: 6. containerd가 :55000 / Harbor로 Pull 요청 (200 OK)
    Node-->>K8s: 7. 신규 Pod Ready 및 롤아웃 완료 보고
  end

  rect rgb(252, 236, 236)
    Note over Op,Node: Before (기존 수동 경로의 장애·리스크 지점)
    Op--xK8s: kubectl set image 직접 실행 → Argo CD selfHeal 시 Drift 원복
    Node--xReg: imagePullSecrets 미지정 → /etc/containerd/config.toml 구 비밀번호로 401 Unauthorized
  end
```

---

## 3. 네트워크·포트·인증 매핑 표

| 구간 | 출발지 | 목적지 | 프로토콜 / 포트 | 인증 주체 및 방식 | 실패 시 증상 |
|---|---|---|---|---|---|
| 1. 이미지 반입 | 외부 빌드 서버 / 운영 PC | `k8s-deploy` (`/root/patch-work`) | SFTP (`TCP 22`) | SSH 키 / `sha256sum` 검증 | 파일 누락 또는 손상된 `tar` 적재 실패 |
| 2. 레지스트리 Push | `k8s-deploy` (`nerdctl`) | `nexus.example.com:50000` | HTTPS (`TCP 50000`) | Push 전용 계정 (`nerdctl login`) | `401 Unauthorized`, `connection refused` |
| 3. GitOps 동기화 | Argo CD Repo Server | `gitlab.example.com` | HTTPS (`TCP 443`) | GitLab Deploy Token (Read-Only) | Repository `Failed`, Sync 중단 |
| 4. 클러스터 제어 | Argo CD / `k8s-ops-automation` | `k8s-api.example.com` | HTTPS (`TCP 6443`) | 최소 권한 RBAC / ServiceAccount | `Forbidden`, 컨텍스트 오적용 |
| 5. 이미지 Pull (Nexus) | `k8s-worker-N` (`containerd`) | `nexus.example.com:55000` | HTTPS (`TCP 55000`) | 네임스페이스 `imagePullSecrets` | `ImagePullBackOff`, `manifest unknown` |
| 6. 이미지 Pull (Harbor) | `k8s-worker-N` (`containerd`) | `harbor.example.com` | HTTPS (`TCP 443`) | Harbor Robot Account (`imagePullSecrets`) | `HEAD /v2/.../manifests/<tag>: 401 Unauthorized` |

---

## 4. 구성 요소별 역할과 경계 ("합치면 생기는 문제")

| 구성 요소 | 종류 | 책임 (단일 역할) | 경계를 무너뜨릴 때 발생하는 문제 |
|---|---|---|---|
| `k8s-ops-automation` CLI | 프로그램 | 폐쇄망 `tar` 검증(`sha256`), 재태깅, `:50000` Push, digest 추출, 스냅샷/감사 로그 | GitOps 관리 대상 클러스터에 `kubectl set image`를 직접 실행하면 Argo CD와 상태 충돌(Drift)이 발생한다 |
| Nexus `:50000` / `:55000` | 프로그램(엔드포인트) | 업로드(쓰기) 경로와 클러스터 Pull(읽기) 경로 분리 | Deployment에 `:50000`을 기입하거나 쓰기 계정을 워커 노드에 배포하면 보안·통신 장애가 난다 |
| GitLab + Argo CD | 프로그램 | Git 커밋(단일 진실 공급원)을 기준으로 클러스터 상태를 선언적으로 수렴 | 개인 계정 비밀번호에 묶으면 계정 변경 시 전체 환경의 배포 파이프라인이 중단된다 |
| `imagePullSecrets` (Robot Account) | k8s 기본 리소스 | 네임스페이스별 Pull 전용 최소 권한 자격 증명 제공 | 노드 `/etc/containerd/config.toml`에 공용 평문 계정을 두면 테넌트 격리 붕괴·노드 증설 시 401 재발·런타임 재시작 리스크가 생긴다 |
| Sealed Secrets / ESO | 커스텀 리소스(CRD) + 컨트롤러 | 시크릿을 평문 없이 GitOps 저장소 또는 외부 KMS와 안전하게 동기화 | Secret YAML을 평문으로 Git에 커밋하거나 노드 로컬 파일로 방치하면 자격 증명 유출 사고로 이어진다 |

---

## 5. `k8s-ops-automation` 적용 모드 분기 기준

```mermaid
flowchart TD
  Start["신규 이미지 tar + sha256 반입"] --> Verify["1. sha256 무결성 검증 & nerdctl load"]
  Verify --> Push["2. Nexus :50000 Push & 불변 @sha256 digest 획득"]
  Push --> Check{"대상 클러스터에<br/>Argo CD(GitOps)가<br/>적용되어 있는가?"}
  Check -->|"아니오 (비-GitOps 폐쇄망)"| Direct["--mode direct<br/>패치 전 digest 스냅샷 저장<br/>→ Deployment digest 반영<br/>→ Waiting.Reason 조기 감지<br/>→ 실패 시 스냅샷 명시적 롤백"]
  Check -->|"예 (GitOps 관리 대상)"| GitOps["--mode gitops<br/>GitOps values.yaml digest 업데이트<br/>→ PR 생성 및 리뷰<br/>→ Argo CD 선언적 Sync & 롤백"]
  Direct --> Audit["JSON 감사 로그 기록 (.jsonl)"]
  GitOps --> Audit
```
