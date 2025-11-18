# Lecture 8-9: Distributed Training

## 📅 학습 날짜
- 시작: ___________
- 완료: ___________

## 🎯 학습 목표
- [ ] 분산 학습의 필요성 이해
- [ ] torch.distributed 사용법
- [ ] Data Parallel vs Model Parallel
- [ ] Optimizer Sharding 구현
- [ ] 통신 최적화

---

## 📝 핵심 개념

### 1. 분산 학습이 필요한 이유

**문제:**
- 모델이 단일 GPU 메모리보다 큼
- 학습 시간이 너무 오래 걸림
- 배치 사이즈를 키우고 싶음

**해결책:**
-
-

### 2. Collective Operations

**All-Reduce:**
```
GPU 0: [1, 2, 3]   →   [10, 14, 18]
GPU 1: [4, 5, 6]   →   [10, 14, 18]
GPU 2: [5, 7, 9]   →   [10, 14, 18]
```

**Broadcast:**


**Gather:**


**Scatter:**


**All-Gather:**


### 3. Parallelism 전략

#### Data Parallelism (DP)
**개념:**


**장점:**
-

**단점:**
-

**코드 예제:**
```python
import torch.distributed as dist
from torch.nn.parallel import DistributedDataParallel as DDP

# TODO: DDP 설정
```

#### Model Parallelism (MP)
**개념:**


**언제 사용?**
-

#### Pipeline Parallelism


#### Tensor Parallelism


### 4. Optimizer Sharding (ZeRO)

**ZeRO의 3단계:**

**Stage 1: Optimizer State Partitioning**
-

**Stage 2: Gradient Partitioning**
-

**Stage 3: Parameter Partitioning**
-

**메모리 절감 효과:**
| Stage | 메모리 | 통신 오버헤드 |
|-------|--------|--------------|
| Baseline | | |
| ZeRO-1 | | |
| ZeRO-2 | | |
| ZeRO-3 | | |

---

## 💻 코드 구현

### 1. 기본 분산 학습 설정

```python
import os
import torch
import torch.distributed as dist
from torch.nn.parallel import DistributedDataParallel as DDP

def setup(rank, world_size):
    """
    분산 학습 환경 초기화
    """
    os.environ['MASTER_ADDR'] = 'localhost'
    os.environ['MASTER_PORT'] = '12355'

    # TODO: 초기화
    dist.init_process_group("nccl", rank=rank, world_size=world_size)

def cleanup():
    dist.destroy_process_group()

def train(rank, world_size):
    """
    분산 학습 메인 함수
    """
    setup(rank, world_size)

    # 모델 생성
    model = # TODO
    ddp_model = DDP(model, device_ids=[rank])

    # 학습 루프
    # TODO

    cleanup()
```

### 2. Optimizer Sharding 구현

```python
from torch.distributed.optim import ZeroRedundancyOptimizer

def create_optimizer(model, rank, world_size):
    """
    ZeRO optimizer 생성
    """
    optimizer = ZeroRedundancyOptimizer(
        model.parameters(),
        optimizer_class=torch.optim.AdamW,
        # TODO: 파라미터 설정
    )
    return optimizer
```

### 3. 커스텀 통신 패턴

```python
def all_reduce_gradients(model):
    """
    그래디언트를 모든 GPU에서 평균
    """
    for param in model.parameters():
        if param.grad is not None:
            dist.all_reduce(param.grad.data, op=dist.ReduceOp.SUM)
            param.grad.data /= dist.get_world_size()
```

---

## 🔧 실습 과제

### Task 1: DDP 학습 구현
- [ ] 간단한 모델로 DDP 학습 구현
- [ ] 단일 GPU vs 다중 GPU 속도 비교
- [ ] Gradient accumulation 추가

### Task 2: Optimizer Sharding
- [ ] ZeRO-1 구현 및 메모리 사용량 측정
- [ ] ZeRO-2, ZeRO-3와 비교

### Task 3: 통신 최적화
- [ ] Gradient bucketing 구현
- [ ] 통신 오버헤드 프로파일링

---

## 📊 성능 측정

### 실험 결과 기록

**실험 1: Scaling Efficiency**
| GPUs | Batch Size | Time/Iter (s) | Throughput | Scaling Efficiency |
|------|------------|---------------|------------|-------------------|
| 1 | 32 | | | 100% |
| 2 | 64 | | | |
| 4 | 128 | | | |
| 8 | 256 | | | |

**실험 2: 메모리 사용량**
| 방법 | 모델 파라미터 | GPU 메모리 (GB) | 최대 배치 크기 |
|------|--------------|----------------|---------------|
| 일반 | | | |
| DDP | | | |
| ZeRO-1 | | | |
| ZeRO-2 | | | |
| ZeRO-3 | | | |

---

## 🤔 질문 & 이해가 안 되는 부분

1.

2.

3.

---

## 🔬 추가 실험 아이디어

- [ ] FSDP (Fully Sharded Data Parallel) 사용해보기
- [ ] Pipeline parallelism 구현
- [ ] Gradient compression 기법 적용

---

## 📚 참고 자료

### 필독 논문
- [ ] **ZeRO: Memory Optimizations Toward Training Trillion Parameter Models** (Rajbhandari et al., 2020)
- [ ] **PyTorch Distributed: Experiences on Accelerating Data Parallel Training** (Li et al., 2020)
- [ ] **Megatron-LM: Training Multi-Billion Parameter Language Models** (Shoeybi et al., 2019)

### 공식 문서
- PyTorch Distributed: https://pytorch.org/tutorials/intermediate/dist_tuto.html
- DeepSpeed: https://www.deepspeed.ai/

---

## ✅ 핵심 요약

**3가지 핵심 내용:**
1. Data Parallelism은 같은 모델을 여러 GPU에서 실행하며 gradient를 평균

2. ZeRO는 optimizer state, gradient, parameter를 분산하여 메모리 절감

3. 통신 오버헤드를 줄이기 위해 gradient bucketing과 overlap 사용

---

## 📌 다음 강의 준비
- [ ] Transformer 변형 모델들 조사
- [ ] Efficient Transformers 논문 읽기
