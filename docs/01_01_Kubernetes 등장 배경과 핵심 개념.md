<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/1a3b4b35-fae5-4686-aa7a-2937774a2f0a" />

# Kubernetes 이론 — 1장 1교시
## Kubernetes 등장 배경과 핵심 개념

### 1. Kubernetes 등장 배경
- 여러 서버에서 컨테이너를 운영하면서 배포·확장·장애 복구·관리의 복잡성이 증가함.
- Kubernetes는 컨테이너 애플리케이션의 배포·확장·복구·운영을 자동화하는 **컨테이너 오케스트레이션 플랫폼**임.

### 2. VM · Container · Docker · Kubernetes 차이

| 기술 | 핵심 역할 |
|---|---|
| VM | 물리 서버 자원을 가상화해 독립된 운영체제 환경 제공 |
| Container | 호스트 OS 커널을 공유하며 애플리케이션을 격리 실행 |
| Docker | 컨테이너 이미지 제작·실행·관리 |
| Kubernetes | 여러 노드의 컨테이너 애플리케이션 배포·운영 관리 |

- **Docker:** 컨테이너를 만들고 실행하는 도구
- **Kubernetes:** 여러 서버에 걸친 컨테이너 운영을 조정하는 플랫폼
- Kubernetes는 Docker Engine이 필수는 아니며, `containerd` 등의 런타임을 사용함.

### 3. Kubernetes 주요 기능 5가지

| 기능 | 역할 | 관련 개념 |
|---|---|---|
| Scheduling | Pod를 실행할 Node 선택 | Scheduler |
| Self-Healing | 장애 발생 시 실행 상태 복구 | kubelet, ReplicaSet |
| Scaling | Pod 개수 확장·축소 | Deployment, HPA |
| Service Discovery | Pod IP 변경과 관계없이 서비스 연결 | Service, DNS |
| Rolling Update | 새 버전으로 점진적 교체 | Deployment |

### 4. Kubernetes 동작 원리

**선언적 관리(Declarative)**

관리자가 작업 순서를 하나씩 지시하는 대신 원하는 최종 상태를 정의하는 방식.

- **Desired State:** 관리자가 원하는 상태
- **Actual State:** 현재 실제 상태
- **Controller:** 원하는 상태와 실제 상태를 비교하고 조정
- **Reconciliation:** 두 상태의 차이를 줄이는 반복적인 과정
- **Self-Healing:** 장애 발생 시 원하는 실행 상태를 회복하도록 조정하는 동작

**동작 예시**

```text
Desired State: Pod 3개
        ↓
Actual State: Pod 2개
        ↓
ReplicaSet Controller가 차이 감지
        ↓
새 Pod 1개 생성 요청
        ↓
Scheduler가 Node 선택
        ↓
kubelet + containerd가 컨테이너 실행
        ↓
Pod 3개 유지
```

> Kubernetes는 장애 복구를 시도하지만, 애플리케이션 코드 오류 등 모든 장애를 자동으로 해결하는 것은 아님.

### 5. Kubernetes 도입 판단

| 운영 환경 | 적합한 기술 예시 |
|---|---|
| 소규모 웹사이트 | VM, Docker |
| 단순한 다중 컨테이너 서비스 | Docker Compose |
| 여러 서버·빈번한 배포·자동 확장 필요 | Kubernetes |
| AWS 중심의 관리형 컨테이너 운영 | Amazon ECS |
| Kubernetes 기반 AWS 운영 | Amazon EKS |

**도입 판단 기준**
- 서비스 규모
- 가용성 요구사항
- 배포 빈도
- 운영 인력 및 역량
- 관리 복잡성과 비용

### 6. 핵심 결론

**Kubernetes는 여러 서버에서 컨테이너 애플리케이션을 효율적으로 운영하고, Desired State와 Actual State의 차이를 지속적으로 조정하여 원하는 상태를 유지하도록 관리하는 플랫폼이다.**

Kubernetes는 모든 환경에서 필수인 기술이 아니며, 서비스 요구사항에 따라 VM·Docker Compose·ECS·EKS 등을 적절히 선택해야 한다.
