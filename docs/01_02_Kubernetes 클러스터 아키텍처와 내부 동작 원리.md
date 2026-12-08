# Kubernetes 이론 — 1장 2교시
## Kubernetes 클러스터 아키텍처와 내부 동작 원리

### 1. Kubernetes 클러스터 구조

Kubernetes 클러스터는 **Control Plane과 Worker Node**로 구성된다.

| 구분 | 핵심 역할 |
|---|---|
| Control Plane | 클러스터 전체 상태 관리·Pod 배치·상태 조정 |
| Worker Node | 실제 Pod와 컨테이너 실행 |

- **Control Plane:** 관리·제어
- **Worker Node:** 애플리케이션 실행

### 2. Control Plane 핵심 구성요소

| 구성요소 | 역할 |
|---|---|
| API Server | Kubernetes API 요청 접수·인증·인가·처리 |
| etcd | Deployment·Pod·Node 등 클러스터 상태 저장 |
| Scheduler | Pod를 실행할 적절한 Worker Node 선택 |
| Controller Manager | Desired State와 Actual State의 차이 조정 |

**핵심 암기:** API Server = 창구 / etcd = 저장소 / Scheduler = 배치 / Controller Manager = 상태 조정

### 3. Worker Node 핵심 구성요소

| 구성요소 | 역할 |
|---|---|
| kubelet | 노드에 할당된 Pod의 실행 상태 관리·상태 보고 |
| containerd | 컨테이너 이미지 관리 및 실제 컨테이너 실행 |
| kube-proxy | Service 트래픽 전달을 위한 네트워크 규칙 관리 |
| CNI (예: Flannel) | Pod 네트워크 구성 및 Pod 간 통신 지원 |

- **CRI:** kubelet과 containerd 같은 컨테이너 런타임의 통신 인터페이스
- kube-proxy 기능은 일부 CNI 구현에서 다른 방식으로 대체할 수 있다.

### 4. Deployment 생성부터 Pod 실행까지

```text
kubectl apply -f deployment.yaml
          ↓
API Server
(요청 검증·처리)
          ↕
etcd
(클러스터 상태 저장)
          ↓
Deployment Controller
(ReplicaSet 생성·관리)
          ↓
ReplicaSet Controller
(원하는 개수만큼 Pod 생성)
          ↓
Scheduler
(Pod 실행 Node 선택)
          ↓
Worker Node의 kubelet
(Pod 실행 관리)
          ↓
CRI → containerd
(컨테이너 실제 실행)
          ↓
Pod 상태 보고 및 지속적인 관리
```

※ 실제 구성요소들은 API Server를 통해 비동기적으로 협력한다.

**핵심 관계:** `Deployment → ReplicaSet → Pod → Scheduler → kubelet → containerd`

### 5. 실무 장애 대응

| 장애 유형 | 주요 원인 | 우선 점검 |
|---|---|---|
| Control Plane 장애 | API Server·etcd·네트워크·서버 자원 | API Server 접근 및 구성요소 상태 |
| Node `NotReady` | kubelet·containerd·CNI·자원 문제 | Node Conditions·Events·서비스 로그 |
| Pod `Pending` | CPU/메모리 부족·Taint·Affinity·PVC·실행 준비 문제 | Pod Events·Node 할당 여부 |

**핵심 점검 명령어**

```bash
kubectl get nodes
kubectl describe node <NODE_NAME>

kubectl get pods -o wide
kubectl describe pod <POD_NAME>
kubectl logs <POD_NAME>

systemctl status kubelet
systemctl status containerd
journalctl -u kubelet -n 50 --no-pager
```

- `NotReady`: Node 상태·kubelet·런타임·네트워크 점검
- `Pending` + Node 미할당: Scheduler·자원 요청량·배치 조건 점검
- Pod가 생성되어도 `Running`과 `Ready`는 구분해야 한다.
- Control Plane 장애가 발생해도 기존 Pod가 반드시 즉시 종료되는 것은 아니다.

### 6. 장애 대응 기본 절차

**증상 확인 → 영향 범위 파악 → Events·로그 수집 → 원인 추론 → 조치 → 정상 복구 검증**

원인을 확인하지 않고 Pod 삭제, 서비스 재시작, 클러스터 초기화부터 수행하지 않는다.

### 7. 핵심 결론

**Control Plane은 클러스터를 관리하고, Worker Node는 애플리케이션을 실행한다.**

관리자가 Deployment를 생성하면 API Server와 etcd가 상태를 처리·저장하고, Controller가 ReplicaSet과 Pod 생성을 조정한다. Scheduler가 실행 Node를 선택하면 kubelet과 containerd가 실제 컨테이너를 실행한다.
