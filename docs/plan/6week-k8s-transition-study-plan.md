# 6주 Kubernetes 인프라 엔지니어 전환 학습·구축 계획서

> **프레젠테이션 덱 바로 보기 (GitHub 인라인 슬라이드)**: [6week-k8s-transition-study-plan.pdf](./6week-k8s-transition-study-plan.pdf)  
> **브라우저 인터랙티브 슬라이드 (`←`/`→`, 전체 보기 `G`)**: [6week-k8s-transition-study-plan.html](./6week-k8s-transition-study-plan.html)  
> **기간**: `2026.12.28 ~ 2027.02.07` (6주) · **작성자**: 권현성 ([github.com/goodsosbva](https://github.com/goodsosbva))

---

## 1. 왜 이 학습 계획서를 만들었는가

프론트엔드 실무에서 출발해 폐쇄망 Kubernetes 이미지 패치(`nerdctl`·Nexus `:50000`/`:55000`), GitOps·`containerd` Harbor 401 장애 복구, 보안 패치 대응 설계, CKA(2026.01) 취득까지 이어오며 **"깊게 팔수록 팀의 배포 안정성과 협업에 직접 기여하는 인프라 업무"**에 확신을 얻었습니다.

단순히 강의를 따라 치는 학습이 아니라, **기존 실무 조치의 안티패턴 리스크를 정면으로 분석하고 프로덕션 표준(자동화 CLI · 선언적 GitOps · IaC · Observability · 보안 실검증 · 커널/네트워크 원리)으로 완성하는 6주 실행 계획**입니다.

---

## 2. 한눈에 보는 6주 로드맵

```mermaid
flowchart LR
  subgraph A["Track A · 핵심 포트폴리오 & 1차 지원 (W1~W3)"]
    W1["Week 1<br/>포스트모템 2건<br/>Calico · 폐쇄망 CLI MVP"]
    W2["Week 2<br/>Helm · Argo CD GitOps<br/>장애 3종 1차 런북"]
    W3["Week 3<br/>1차 서류 지원<br/>Prometheus · Grafana · Loki"]
  end
  subgraph B["Track B · 클라우드 IaC · 보안 & 2차 지원 (W4~W6)"]
    W4["Week 4<br/>Terraform AWS VPC/EKS<br/>비용·IRSA 설계"]
    W5["Week 5<br/>Calico NetPol · RBAC<br/>Sealed Secrets · 2차 지원"]
    W6["Week 6<br/>HTTPS 포트폴리오<br/>꼬리질문 모의 면접"]
  end
  W1 --> W2 --> W3 --> W4 --> W5 --> W6
```

---

## 3. 주차별 학습·구축 내용, 이유(Why) 및 완료 기준(DoD)

| 주차 | 기간 | 무엇을 공부하고 구축하는가 (What) | 왜 공부하는가 (Why) | 완료 기준 (DoD) |
|---|---|---|---|---|
| **Week 1** | 12/28 – 01/03 | 사례 1·2 포스트모템(Before vs After), 폐쇄망 아키텍처, `kind + Calico`(`podSubnet: 192.168.0.0/16`), 폐쇄망 패치 CLI MVP(`sha256`, `--dry-run`, 패치 전 digest 스냅샷 롤백, `Waiting.Reason` 조기 감지, JSON 감사 로그) | 과거 수동 `kubectl set image`(Drift)·노드 평문 `config.toml` 편집의 안티패턴 리스크를 정면 분석하고, 재발 방지 자동화 도구로 전환 | 포스트모템 2건·아키텍처 커밋 + Calico NetworkPolicy 1건 차단 + CLI 정상/롤백 실행 로그 확보 후 `k8s-ops-automation` Pin |
| **Week 2** | 01/04 – 01/10 | 모노레포(`apps/`+`gitops/`), 멀티스테이지 Dockerfile, Helm Chart, GitHub Actions(Trivy CVE 전/후 비교 → GHCR Push → `values.yaml` 자동 PR), Argo CD Polling 동기화, 장애 3종(`OOMKilled`·`ImagePullBackOff`·`Readiness Probe`) 1차 런북 | 명령형 배포에서 Git 단일 진실 공급원(SSOT)으로 전환하고, 장애 재현→진단→복구→재발방지 표준 절차 확보 | Trivy CVE 비교표 + `argocd app get`/`helm template`/`rollout status` 증적 + 장애 3종 1차 런북 커밋 후 `k8s-gitops-platform-lab` Pin |
| **Week 3** | 01/11 – 01/17 | 전반: 1차 서류 지원(온프레미스·폐쇄망·GitOps 친화 공고 우선)<br/>후반: 경량 `kube-prometheus-stack`(`retention: 6h`) + `Loki`(`SingleBinary`) 구축 및 2주차 런북에 PromQL/LogQL·알람 룰 통합 | `kubectl logs` 사후 대응에서 메트릭·로그·알람 기반 사전 탐지(Observability) 운영으로 확장 | 1차 서류 지원 완료 + 장애 3종 재현 시 알람 발화 및 Grafana/Loki 원인 추적 증적 커밋 |
| **Week 4** | 01/18 – 01/24 | `terraform-aws-modules`(VPC/EKS) `dev`/`prod` 분리, `prod` 무자격증명 정적 검증 CI(`fmt`/`validate`/`tflint`/`trivy config`), `dev` Single NAT + Spot 단기 `apply→destroy`, 설계 문서 2건(`IRSA vs EKS Pod Identity`, `S3 Gateway Endpoint` NAT 비용 절감) | 온프레미스 편중을 넘어 클라우드 인프라 코드화(IaC)와 실무 과금·권한 통제 역량 증명 | CI 정적 검증 통과 + AWS `dev` 기동·종료 체크리스트(잔여 ENI/EBS/EIP 0건) + 설계 문서 2건 커밋 |
| **Week 5** | 01/25 – 01/31 | Calico `NetworkPolicy`(Ingress/Egress 차단 실측), 네임스페이스 최소 권한 RBAC(`kubectl auth can-i`), `Sealed Secrets`(마스터 키 백업/복원 스크립트), 클라우드·대규모 트래픽 공고 2차 지원 | 클러스터 기본 개방 네트워크·과도한 권한·평문 Secret 리스크를 실측 차단 로그와 키 복구 절차로 검증 | NetworkPolicy 차단 로그 + RBAC 매트릭스 + Sealed Secrets 복원 테스트 완료 + 2차 지원 완료 |
| **Week 6** | 02/01 – 02/07 | 버퍼 흡수, 전체 레포 다이어그램·실행 로그 마감, 포트폴리오 GitHub Pages(HTTPS) 전환, 포스트모템·기본기 꼬리질문 모의 면접 *(여유 시 CLI `--mode gitops` 확장)* | 서류와 면접 간 일관성 완성 및 실전 꼬리질문 방어력 극대화 | 공개 레포 2종 마감 + HTTPS 포트폴리오 반영 + 모의 면접 리허설 완료 |

---

## 4. 전 주차 공통 심화 기본기 루틴 (주 6~8시간)

도구 사용법을 넘어 리눅스 커널·네트워크·K8s 내부 동작 원리를 매주 보지 않고 **1분 설명**할 수 있도록 훈련합니다.

- **W1–W2 (컨테이너 · OS 커널)**: `namespace` vs `cgroups`, `systemd`/`journald`, OOM Killer(`oom_score + oom_score_adj`, `SIGKILL(9) → Exit 137`), `containerd-shim`/`runc`, Kubernetes 이미지 Pull 인증 우선순위
- **W3–W4 (네트워킹 · 트래픽)**: K8s Service(`iptables` vs `IPVS`), Calico 패킷 흐름, CoreDNS(`ndots:5` 성능 함정), Ingress vs Gateway API, TLS 핸드셰이크
- **W5–W6 (워크로드 수명주기 · 안정성)**: Pod 라이프사이클(`SIGTERM` → `preStop` → Graceful Shutdown), QoS 클래스(`BestEffort → Burstable → Guaranteed`), `OOMKilled` vs `Evicted`, 롤링 업데이트(`maxSurge`/`maxUnavailable`)

---

## 5. 핵심 공개 저장소 2종

- **`goodsosbva/k8s-ops-automation`**: 폐쇄망 포스트모템 2건, 아키텍처 다이어그램, `kind + Calico` 부트스트랩, 폐쇄망 이미지 패치 자동화 CLI MVP 및 JSON 감사 로그
- **`goodsosbva/k8s-gitops-platform-lab`**: Helm + GitHub Actions(Trivy) + Argo CD GitOps, Terraform AWS VPC/EKS, 경량 Observability & 장애 3종 런북, Calico/RBAC/Sealed Secrets 보안 실검증
