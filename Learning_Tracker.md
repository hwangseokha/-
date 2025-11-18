# CS336 학습 진도 추적

이 파일을 사용하여 학습 진도를 체크하세요!

---

## 📊 전체 진도

```
[  ] Module 1: Basics (Lecture 1-2)
[  ] Module 2: GPU Programming (Lecture 3-7)
[  ] Module 3: Distributed Training (Lecture 8-9)
[  ] Module 4: Architectures & Scaling (Lecture 10-13)
[  ] Module 5: Data (Lecture 14-15)
[  ] Module 6: Alignment (Lecture 16-17)
```

**전체 완료율:** 0/6 (0%)

---

## 📅 주차별 계획

### Week 1-2: 기초
**목표 완료일:** ___________

#### 강의
- [ ] Lecture 1 시청 (예상 시간: 1.5시간)
- [ ] Lecture 1 노트 작성 및 정리
- [ ] Lecture 2 시청 (예상 시간: 1.5시간)
- [ ] Lecture 2 노트 작성 및 정리

#### 이론 학습
- [ ] Transformer 논문 읽기 (Attention is All You Need)
- [ ] BPE 논문 읽기 (Neural Machine Translation of Rare Words)

#### 실습
- [ ] BPE Tokenizer 기본 구현
- [ ] 작은 텍스트로 토크나이저 테스트
- [ ] 다양한 vocab size 실험

#### Assignment 1 시작
- [ ] Assignment 1 문제 확인
- [ ] BPE Tokenizer 완성
- [ ] Transformer 아키텍처 구현 시작

**학습 노트:**


**어려웠던 점:**


**다음 주 목표:**


---

### Week 3-4: GPU & 시스템
**목표 완료일:** ___________

#### 강의
- [ ] Lecture 3 시청
- [ ] Lecture 4 시청
- [ ] Lecture 5 시청
- [ ] Lecture 6 시청
- [ ] Lecture 7 시청

#### 이론 학습
- [ ] GPU 아키텍처 문서 읽기
- [ ] CUDA 프로그래밍 가이드
- [ ] FlashAttention 논문 읽기
- [ ] FlashAttention-2 논문 읽기

#### 실습
- [ ] 간단한 CUDA 커널 작성
- [ ] Triton 튜토리얼 완료
- [ ] Flash Attention 구현 (Triton)
- [ ] 성능 벤치마킹

#### Assignment 2
- [ ] Flash Attention 2 구현
- [ ] 다양한 sequence length에서 테스트
- [ ] 성능 최적화

**학습 노트:**


**벤치마크 결과:**


**다음 주 목표:**


---

### Week 5-6: 분산 학습
**목표 완료일:** ___________

#### 강의
- [ ] Lecture 8 시청
- [ ] Lecture 9 시청

#### 이론 학습
- [ ] PyTorch Distributed 문서
- [ ] ZeRO 논문 읽기 (DeepSpeed)
- [ ] Megatron-LM 논문
- [ ] FSDP 이해

#### 실습
- [ ] DDP 기본 구현
- [ ] 단일 vs 다중 GPU 속도 비교
- [ ] Optimizer Sharding 구현
- [ ] Gradient Accumulation

#### Assignment 2 완료
- [ ] DDP 구현
- [ ] Optimizer Sharding
- [ ] 성능 측정 및 분석

**학습 노트:**


**Scaling Efficiency:**


**다음 주 목표:**


---

### Week 7-8: 고급 아키텍처 & Scaling
**목표 완료일:** ___________

#### 강의
- [ ] Lecture 10 시청
- [ ] Lecture 11 시청
- [ ] Lecture 12 시청
- [ ] Lecture 13 시청

#### 이론 학습
- [ ] Kaplan Scaling Laws 논문
- [ ] Chinchilla 논문
- [ ] Efficient Transformers Survey
- [ ] Mamba/SSM 논문
- [ ] Mixture of Experts 논문

#### 실습
- [ ] Linear Attention 구현
- [ ] Sparse Attention 패턴 실험
- [ ] KV Cache 구현
- [ ] Model Quantization
- [ ] Speculative Decoding

#### Assignment 3
- [ ] 다양한 모델 크기로 학습
- [ ] Loss 데이터 수집
- [ ] Scaling Law Fitting (IsoFLOP)
- [ ] 최적 할당 분석

**학습 노트:**


**Scaling Law 결과:**


**다음 주 목표:**


---

### Week 9-10: 데이터
**목표 완료일:** ___________

#### 강의
- [ ] Lecture 14 시청
- [ ] Lecture 15 시청

#### 이론 학습
- [ ] The Pile 논문
- [ ] Data Quality 논문
- [ ] Deduplication 논문
- [ ] Common Crawl 문서

#### 실습
- [ ] HTML to Text 변환 (Trafilatura)
- [ ] 언어 식별기 구현
- [ ] 품질 필터링 휴리스틱
- [ ] MinHash + LSH 중복 제거
- [ ] PII 필터링

#### Assignment 4
- [ ] Common Crawl 데이터 다운로드
- [ ] 전체 파이프라인 구현
- [ ] 데이터 품질 분석
- [ ] 필터링 전후 비교

**학습 노트:**


**데이터 통계:**
- 원본 크기:
- 필터링 후 크기:
- 중복 제거율:

**다음 주 목표:**


---

### Week 11-12: Alignment
**목표 완료일:** ___________

#### 강의
- [ ] Lecture 16 시청
- [ ] Lecture 17 시청

#### 이론 학습
- [ ] InstructGPT 논문 (RLHF)
- [ ] DPO 논문
- [ ] Constitutional AI 논문
- [ ] RLAIF 논문
- [ ] PPO 알고리즘

#### 실습
- [ ] Supervised Fine-Tuning 구현
- [ ] Reward Model 학습
- [ ] DPO 구현
- [ ] GRPO 구현
- [ ] 안전성 평가

#### Assignment 5
- [ ] SFT 데이터 준비
- [ ] SFT 학습
- [ ] Preference 데이터 수집
- [ ] DPO/GRPO 학습
- [ ] 평가 및 비교

**학습 노트:**


**Alignment 결과:**
- Base vs SFT:
- SFT vs DPO:
- Safety Score:

**강의 완료!** 🎉

---

## 📈 학습 통계

### 강의 시청
- **총 강의 수:** 17개
- **시청 완료:** _____ / 17
- **총 시청 시간:** _____ 시간

### 과제
- **Assignment 1:** [ ] 미시작 / [ ] 진행중 / [ ] 완료
- **Assignment 2:** [ ] 미시작 / [ ] 진행중 / [ ] 완료
- **Assignment 3:** [ ] 미시작 / [ ] 진행중 / [ ] 완료
- **Assignment 4:** [ ] 미시작 / [ ] 진행중 / [ ] 완료
- **Assignment 5:** [ ] 미시작 / [ ] 진행중 / [ ] 완료

### 논문 읽기
- [ ] Attention is All You Need (Transformer)
- [ ] GPT-3
- [ ] Kaplan Scaling Laws
- [ ] Chinchilla
- [ ] FlashAttention
- [ ] FlashAttention-2
- [ ] ZeRO
- [ ] Megatron-LM
- [ ] The Pile
- [ ] Deduplication
- [ ] InstructGPT
- [ ] DPO
- [ ] Constitutional AI

**읽은 논문:** _____ / 13

---

## 🎯 개인 목표

### 단기 목표 (이번 달)
1.
2.
3.

### 중기 목표 (3개월)
1.
2.
3.

### 장기 목표 (6개월)
1.
2.
3.

---

## 💭 학습 일지

### [날짜: YYYY-MM-DD]
**학습 내용:**
-

**새로 배운 개념:**
-

**어려웠던 점:**
-

**해결 방법:**
-

**내일 할 일:**
-

---

### [날짜: YYYY-MM-DD]
**학습 내용:**
-

**새로 배운 개념:**
-

**어려웠던 점:**
-

**해결 방법:**
-

**내일 할 일:**
-

---

## 🏆 마일스톤

- [ ] 첫 번째 모듈 완료 (Basics)
- [ ] Assignment 1 완료
- [ ] Flash Attention 구현 성공
- [ ] Assignment 2 완료
- [ ] 분산 학습 실습 완료
- [ ] Scaling Laws 실험 완료
- [ ] Assignment 3 완료
- [ ] 데이터 파이프라인 구축 완료
- [ ] Assignment 4 완료
- [ ] Alignment 구현 완료
- [ ] Assignment 5 완료
- [ ] 전체 강의 완료! 🎉
- [ ] 개인 프로젝트 시작
- [ ] 블로그 포스팅 작성
- [ ] 커뮤니티에 경험 공유

---

## 📚 추가 학습 자료

### 읽을 책
- [ ] Deep Learning (Goodfellow et al.)
- [ ] Speech and Language Processing (Jurafsky & Martin)

### 추가 강의
- [ ] Andrej Karpathy - Neural Networks: Zero to Hero
- [ ] Hugging Face NLP Course

### 프로젝트 아이디어
1.
2.
3.

---

**마지막 업데이트:** ___________

**다음 학습 세션:** ___________
