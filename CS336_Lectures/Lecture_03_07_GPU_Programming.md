# Lecture 3-7: GPU Programming & Performance

## 📅 학습 날짜
- 시작: ___________
- 완료: ___________

## 🎯 학습 목표
- [ ] GPU 아키텍처 이해
- [ ] CUDA 프로그래밍 기초
- [ ] Triton을 사용한 커널 작성
- [ ] Flash Attention 구현
- [ ] 성능 벤치마킹

---

## 📝 핵심 개념

### 1. GPU 아키텍처

**CPU vs GPU:**
| 특성 | CPU | GPU |
|------|-----|-----|
| 코어 수 | | |
| 메모리 | | |
| 적합한 작업 | | |

**GPU 메모리 계층:**
```
Global Memory (가장 느림)
    ↑
Shared Memory
    ↑
Register (가장 빠름)
```

**메모리 대역폭:**
-
-

### 2. CUDA 프로그래밍

**기본 개념:**
- Thread:
- Block:
- Grid:

**간단한 CUDA 커널 예제:**
```cuda
__global__ void vectorAdd(float* A, float* B, float* C, int N) {
    // TODO: 구현
}
```

### 3. Triton

**왜 Triton인가?**
-
-

**Triton vs CUDA:**
| | Triton | CUDA |
|---|--------|------|
| 난이도 | | |
| 성능 | | |
| 유연성 | | |

**기본 Triton 커널:**
```python
import triton
import triton.language as tl

@triton.jit
def add_kernel(
    x_ptr, y_ptr, output_ptr,
    n_elements,
    BLOCK_SIZE: tl.constexpr,
):
    # TODO: 구현
    pass
```

### 4. Flash Attention

**기본 Attention의 문제점:**
1. 메모리 복잡도: O(N²)
2.
3.

**Flash Attention의 핵심 아이디어:**
-
-

**Tiling 전략:**
```
[설명 및 다이어그램]
```

---

## 💻 코드 구현

### Flash Attention 2 구현 (Triton)

```python
@triton.jit
def flash_attention_kernel(
    Q, K, V, Out,
    stride_qz, stride_qh, stride_qm, stride_qk,
    stride_kz, stride_kh, stride_kn, stride_kk,
    stride_vz, stride_vh, stride_vn, stride_vk,
    stride_oz, stride_oh, stride_om, stride_ok,
    Z, H, N_CTX, D_HEAD,
    BLOCK_M: tl.constexpr,
    BLOCK_N: tl.constexpr,
    BLOCK_DMODEL: tl.constexpr,
):
    """
    Flash Attention 2 커널 구현
    """
    # TODO: 구현
    pass
```

**구현 단계:**
1. [ ] Tile 인덱싱 설정
2. [ ] Q, K 로드
3. [ ] Attention 점수 계산
4. [ ] Softmax 적용 (online softmax)
5. [ ] V와 곱하기
6. [ ] 출력 저장

---

## 📊 성능 벤치마킹

### 실험 설정
```python
# 벤치마크 코드
import torch
import time

def benchmark_attention(seq_len, d_model, implementation):
    """
    다양한 구현의 성능 비교
    """
    # TODO: 벤치마킹 코드
    pass
```

### 결과 기록

| 구현 | Sequence Length | Time (ms) | Memory (GB) |
|------|----------------|-----------|-------------|
| Naive | 1024 | | |
| PyTorch (scaled_dot_product) | 1024 | | |
| Flash Attention 2 | 1024 | | |
| Naive | 4096 | | |
| Flash Attention 2 | 4096 | | |

**분석:**
-

---

## 🤔 질문 & 이해가 안 되는 부분

1.

2.

3.

---

## 🔬 추가 실험 아이디어

- [ ] 다양한 BLOCK_SIZE 실험
- [ ] Causal vs Non-causal attention 성능 비교
- [ ] Multi-head attention 최적화

---

## 📚 참고 자료

### 필독 논문
- [ ] **FlashAttention: Fast and Memory-Efficient Exact Attention** (Dao et al., 2022)
- [ ] **FlashAttention-2: Faster Attention with Better Parallelism** (Dao, 2023)

### 코드 자료
- Triton 튜토리얼: https://triton-lang.org/
- Flash Attention 공식 구현: https://github.com/Dao-AILab/flash-attention

---

## ✅ 핵심 요약

**3가지 핵심 내용:**
1. GPU는 병렬 연산에 최적화되어 있으며, 메모리 계층을 이해하는 것이 중요

2. Flash Attention은 메모리 복잡도를 O(N²)에서 O(N)으로 줄임

3. Triton을 사용하면 Python 수준의 편의성으로 고성능 GPU 커널 작성 가능

---

## 📌 다음 강의 준비
- [ ] PyTorch Distributed 문서 읽기
- [ ] Multi-GPU 환경 설정 확인
