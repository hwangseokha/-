# Lecture 10-13: Advanced Architectures & Scaling Laws

## 📅 학습 날짜
- 시작: ___________
- 완료: ___________

## 🎯 학습 목표
- [ ] Transformer의 변형 아키텍처 이해
- [ ] 추론 최적화 기법
- [ ] Scaling Laws 이해 및 적용
- [ ] IsoFLOP 분석

---

## 📝 핵심 개념

### 1. Alternative Architectures

#### Standard Transformer
**구조:**
```
Input
  ↓
Token Embedding + Positional Encoding
  ↓
[Transformer Block] × N
  ├─ Multi-Head Attention
  ├─ Add & Norm
  ├─ Feed-Forward Network
  └─ Add & Norm
  ↓
Output Projection
```

**파라미터 수:**
-

#### Efficient Transformers

**1. Linear Attention**
- 개념:
- 복잡도: O(N²) → O(N)
- 논문: Transformers are RNNs

**2. Sparse Attention**
- 개념:
- 예시: Longformer, BigBird
- 장점:
- 단점:

**3. State Space Models (SSMs)**
- Mamba, S4
- 개념:
- 특징:

**4. Mixture of Experts (MoE)**
- 개념:
- 활성화되는 파라미터: 전체의 X%
- 장점:
- 단점:

#### Architectural Components

**Position Encoding:**
- Absolute vs Relative
- RoPE (Rotary Position Embedding)
- ALiBi

**Normalization:**
- LayerNorm vs RMSNorm
- Pre-norm vs Post-norm

**Activation Functions:**
- GELU
- SwiGLU
- 비교:

### 2. Inference Optimization

#### KV Cache
**문제:**


**해결:**
```python
class KVCache:
    def __init__(self):
        self.k_cache = []
        self.v_cache = []

    def update(self, k, v):
        # TODO: 구현
        pass
```

**메모리 절감 효과:**


#### Quantization
**개념:**


**방법:**
1. **Post-Training Quantization (PTQ)**
   -

2. **Quantization-Aware Training (QAT)**
   -

**비트 수 vs 정확도:**
| 비트 수 | 정확도 | 메모리 | 속도 |
|---------|--------|--------|------|
| FP32 | | | |
| FP16 | | | |
| INT8 | | | |
| INT4 | | | |

#### Speculative Decoding
**개념:**


**알고리즘:**
1.
2.
3.

### 3. Scaling Laws

#### Kaplan Scaling Laws (2020)

**주요 발견:**
- Loss는 모델 크기(N), 데이터셋 크기(D), 계산량(C)의 power law
- 공식:

```
L(N) = (Nc / N)^αN
L(D) = (Dc / D)^αD
```

**최적 할당:**
- 계산 예산이 주어졌을 때:

#### Chinchilla Scaling Laws (2022)

**Kaplan과의 차이:**
-

**주요 결론:**
- 같은 계산 예산으로 더 작은 모델을 더 많은 데이터로 학습하는 것이 더 효율적
- Compute-Optimal: N ∝ D

**예시:**
| 모델 | 파라미터 | 토큰 수 | FLOPs |
|------|---------|---------|-------|
| Gopher | 280B | 300B | |
| Chinchilla | 70B | 1.4T | (동일) |

**성능:** Chinchilla > Gopher

#### IsoFLOP Analysis

**개념:**
- 동일한 계산 예산(FLOPs)으로 다양한 (N, D) 조합 실험

**실습:**
```python
def calculate_flops(n_params, n_tokens, n_layers, d_model):
    """
    학습에 필요한 FLOPs 계산
    """
    # Forward pass
    flops_forward = # TODO

    # Backward pass (약 2x forward)
    flops_backward = 2 * flops_forward

    return flops_forward + flops_backward

def find_optimal_allocation(compute_budget):
    """
    주어진 계산 예산에서 최적의 N, D 찾기
    """
    # TODO: 구현
    pass
```

---

## 💻 코드 구현

### 1. Alternative Architecture 구현

```python
import torch
import torch.nn as nn

class LinearAttention(nn.Module):
    """
    Linear Attention 구현
    O(N²) → O(N) 복잡도
    """
    def __init__(self, d_model, n_heads):
        super().__init__()
        # TODO: 구현

    def forward(self, q, k, v):
        # TODO: 구현
        pass


class MixtureOfExperts(nn.Module):
    """
    Sparse MoE 레이어
    """
    def __init__(self, d_model, n_experts, top_k):
        super().__init__()
        self.experts = nn.ModuleList([
            nn.Linear(d_model, d_model) for _ in range(n_experts)
        ])
        self.gate = nn.Linear(d_model, n_experts)
        self.top_k = top_k

    def forward(self, x):
        # TODO: 구현
        # 1. Gate로 expert 선택
        # 2. Top-k expert만 활성화
        # 3. 가중합 반환
        pass
```

### 2. Inference Optimization

```python
class OptimizedInference:
    """
    추론 최적화 기법들
    """
    def __init__(self, model):
        self.model = model
        self.kv_cache = {}

    @torch.inference_mode()
    def generate_with_kv_cache(self, input_ids, max_length):
        """
        KV Cache를 사용한 생성
        """
        # TODO: 구현
        pass

    @torch.no_grad()
    def quantize_model(self, bits=8):
        """
        모델 양자화
        """
        # TODO: PTQ 구현
        pass

    def speculative_decode(self, draft_model, target_model, input_ids):
        """
        Speculative Decoding
        """
        # TODO: 구현
        pass
```

### 3. Scaling Laws Fitting

```python
import numpy as np
from scipy.optimize import curve_fit

def power_law(x, a, b, c):
    """
    Power law: L = a / x^b + c
    """
    return a / (x ** b) + c

def fit_scaling_law(model_sizes, losses):
    """
    Scaling law를 데이터에 fitting
    """
    popt, pcov = curve_fit(power_law, model_sizes, losses)
    return popt

# 실험 데이터
model_sizes = np.array([1e6, 10e6, 100e6, 1e9, 10e9])  # 파라미터 수
losses = np.array([])  # TODO: 실험으로 얻은 loss 값

# Fitting
params = fit_scaling_law(model_sizes, losses)
print(f"Fitted parameters: a={params[0]}, b={params[1]}, c={params[2]}")

# 예측
def predict_loss(n_params, params):
    return power_law(n_params, *params)
```

---

## 📊 실험 및 분석

### 실험 1: Architecture Comparison
| Architecture | Params | Speed (tokens/s) | Memory (GB) | Perplexity |
|--------------|--------|------------------|-------------|------------|
| Standard Transformer | | | | |
| Linear Attention | | | | |
| Sparse Attention | | | | |
| MoE | | | | |

**분석:**
-

### 실험 2: Inference Optimization
| Method | Latency (ms) | Throughput | Memory |
|--------|--------------|------------|---------|
| Baseline | | | |
| + KV Cache | | | |
| + Quantization (INT8) | | | |
| + Speculative Decoding | | | |

**분석:**
-

### 실험 3: Scaling Laws
```python
# IsoFLOP 실험 결과
experiments = [
    {"params": 100e6, "tokens": 10e9, "loss": },
    {"params": 200e6, "tokens": 5e9, "loss": },
    {"params": 50e6, "tokens": 20e9, "loss": },
]

# 그래프 그리기
# TODO: matplotlib으로 시각화
```

**최적 할당:**
- 계산 예산 C에 대해:
  - 최적 파라미터 수: N* =
  - 최적 토큰 수: D* =

---

## 🤔 질문 & 이해가 안 되는 부분

1.

2.

3.

---

## 🔬 추가 실험 아이디어

- [ ] Mamba vs Transformer 비교
- [ ] MoE의 load balancing 분석
- [ ] 다양한 데이터셋에서 scaling law 검증

---

## 📚 참고 자료

### 필독 논문
- [ ] **Scaling Laws for Neural Language Models** (Kaplan et al., 2020)
- [ ] **Training Compute-Optimal Large Language Models** (Hoffmann et al., 2022 - Chinchilla)
- [ ] **Mamba: Linear-Time Sequence Modeling with Selective State Spaces** (Gu & Dao, 2023)
- [ ] **Mixture-of-Experts with Expert Choice Routing** (Zhou et al., 2022)
- [ ] **FlashAttention** (Dao et al., 2022)

### 코드 자료
- Efficient Transformers: https://github.com/lucidrains/
- Mamba: https://github.com/state-spaces/mamba

---

## ✅ 핵심 요약

**3가지 핵심 내용:**
1. Linear Attention과 State Space Models는 O(N²) 복잡도를 O(N)으로 줄임

2. Chinchilla 연구는 같은 계산 예산으로 작은 모델을 더 많은 데이터로 학습하는 것이 효율적임을 보임

3. KV Cache, Quantization, Speculative Decoding으로 추론 속도를 크게 향상 가능

---

## 📌 다음 강의 준비
- [ ] 데이터 품질이 모델 성능에 미치는 영향 조사
- [ ] Common Crawl 데이터셋 탐색
