# k8s-ops-automation

폐쇄망 Kubernetes 운영 과정에서 반복되는 수작업과 장애 원인 추적을 자동화하고, 기존 현장 대응 사례를 선언적 운영 관점으로 개선한 포스트모템을 기록하는 저장소입니다.

## Contents

- `docs/postmortems/`: 폐쇄망 이미지 패치 및 GitOps 배포 복구(Before vs After 개선안)
- `airgap-image-patch/`: `sha256` 검증, `--dry-run`, 패치 전 digest 스냅샷 기반 롤백, Pod `Waiting.Reason` 조기 감지, JSON 감사 로그를 포함한 패치 자동화 CLI (Day 5~6 구현)
