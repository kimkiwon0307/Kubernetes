# Kubernetes 이론 — 2장 1교시
## kubeadm·kubelet·containerd·CRI와 클러스터 구성 원리

### 1. 핵심 구성요소

| 구성요소 | 역할 |
|---|---|
| **kubeadm** | Kubernetes 클러스터 초기화 및 Node 참여 구성 |
| **kubelet** | Node에 할당된 Pod의 실행 상태 관리 |
| **containerd** | 컨테이너 이미지·실행·생명주기 관리 |
| **CRI** | kubelet과 컨테이너 런타임 간 표준 통신 인터페이스 |
| **kubectl** | API Server에 Kubernetes 관리 요청 전달 |

**핵심:** kubeadm은 구축 도구이고, kubelet과 containerd는 클러스터 운영 중 지속적으로 동작한다.

### 2. kubeadm init과 join

**`kubeadm init` — Control Plane 초기화**

```text
사전 환경 점검(Preflight)
    ↓
인증서·kubeconfig 생성
    ↓
Static Pod YAML 생성
    ↓
kubelet이 YAML 감시
    ↓
containerd가 Control Plane 컨테이너 실행
    ↓
API Server·etcd·Scheduler 등 동작
```

- Static Pod 경로: `/etc/kubernetes/manifests/`
- 인증서 경로: `/etc/kubernetes/pki/`
- 관리자 kubeconfig: `/etc/kubernetes/admin.conf`

**`kubeadm join` — Worker Node 참여**

```text
API Server 연결
    ↓
Bootstrap Token·CA Hash로 클러스터 발견 및 검증
    ↓
TLS Bootstrap·kubelet 인증서 발급
    ↓
Node 등록 및 상태 보고
    ↓
Ready 상태 확인
```

※ `join` 성공과 Node `Ready`는 동일하지 않다. CNI·kubelet·containerd 등의 상태도 정상이어야 한다.

### 3. Static Pod와 CRI 동작 원리

```text
/etc/kubernetes/manifests/
          ↓
        kubelet
          ↓
         CRI
          ↓
       containerd
          ↓
    컨테이너 실행
```

- **Static Pod:** kubelet이 로컬 YAML을 직접 읽어 관리하는 Pod
- **CRI:** kubelet과 containerd의 통신 규격
- **Socket:** `/run/containerd/containerd.sock`
- API Server가 아직 실행되지 않았더라도 kubelet이 Static Pod를 통해 Control Plane을 시작할 수 있다.

### 4. 실제 클러스터 확인 실습

**환경:** Ubuntu 24.04 / Kubernetes v1.37.1 / containerd 2.2.1

| Node | IP | 상태 |
|---|---|---|
| control-plane | 192.168.111.150 | Ready |
| worker1 | 192.168.111.152 | Ready |
| worker2 | 192.168.111.151 | Ready |

**핵심 점검 명령어**

```bash
# Node 상태 확인
kubectl get nodes -o wide

# Control Plane Pod 확인
kubectl get pods -n kube-system

# Worker 장애 단서 확인
kubectl describe node worker1

# kubelet·containerd 서비스 확인
systemctl status kubelet
systemctl status containerd
```

**실습 확인 결과**

- Control Plane Static Pod 4개 Running
- kubelet·containerd 서비스 Active
- `staticPodPath`: `/etc/kubernetes/manifests`
- `cgroupDriver`: `systemd`
- Worker 1: Ready=True, Flannel 정상 상태 보고
- `crictl` 미설치로 직접 CRI 진단은 수행하지 않음

### 5. 주요 장애 대응

| 장애 | 원인 후보 | 점검 방향 |
|---|---|---|
| `kubeadm init` 실패 | Preflight·포트 충돌·런타임 설정 | 오류 메시지부터 확인 |
| kubelet 장애 | 서비스 중지·설정·인증서 문제 | 서비스 상태·로그 확인 |
| 컨테이너 생성 실패 | containerd·CRI·CNI·이미지 문제 | Pod Events와 런타임 확인 |
| Worker `NotReady` | kubelet·런타임·네트워크·자원 문제 | Node Conditions·Events 확인 |
| Worker `Unknown` | 상태 보고 중단 | 서버·kubelet·네트워크 연결 확인 |

**장애 대응 기본 절차**

```text
증상 확인
  ↓
영향 범위 파악
  ↓
Conditions·Events·Logs 확인
  ↓
원인 추론
  ↓
조치
  ↓
정상 복구 검증
```

### 6. 핵심 결론

1. **kubeadm**은 클러스터를 초기화하고 Node를 참여시킨다.
2. **kubelet**은 Pod 실행 상태를 관리한다.
3. **containerd**는 실제 컨테이너를 실행한다.
4. **CRI**는 kubelet과 컨테이너 런타임의 통신 규격이다.
5. **Static Pod**를 이용하여 Control Plane을 처음 실행할 수 있다.
6. **NotReady는 장애의 증상이지 원인이 아니다.** Conditions와 Events를 통해 원인을 추론해야 한다.

**학습 목표:** Kubernetes 클러스터의 구축 과정과 각 구성요소의 역할을 설명하고, Node 장애 발생 시 필요한 점검 순서를 판단할 수 있다.
