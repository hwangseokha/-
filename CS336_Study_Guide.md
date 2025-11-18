# Stanford CS336: Language Modeling from Scratch
## Spring 2025 학습 가이드

---

## 📚 강의 개요

**Stanford CS336: Language Modeling from Scratch**는 대규모 언어 모델(LLM)을 처음부터 끝까지 직접 구축하는 스탠포드 대학의 강의입니다.

### 강의 정보
- **강사:** Tatsunori Hashimoto, Percy Liang
- **조교:** Marcel Röd, Neil Band, Rohith Kudipudi
- **총 영상 수:** 17개
- **업데이트:** 2025년 7월
- **YouTube 플레이리스트:** https://youtube.com/playlist?list=PLoROMvodv4rOY23Y0BoGoBGgQ1zmU_MT_
- **공식 웹사이트:** https://stanford-cs336.github.io/
- **GitHub 저장소:** https://github.com/stanford-cs336/spring2025-lectures

### 강의 목표
현대 NLP의 핵심인 언어 모델을 **밑바닥부터** 만들며 다음을 학습합니다:
- 데이터 수집 및 전처리
- Transformer 모델 아키텍처 구현
- 모델 학습 및 최적화
- 평가 및 배포

---

## 📖 강의 구성

### Module 1: 기초 (Basics)
**Lecture 1-2: Overview & Tokenization**
- 언어 모델 개요
- 토크나이제이션 원리
- BPE (Byte Pair Encoding) 구현

**학습 포인트:**
- 언어 모델의 발전 과정
- 프론티어 모델(Frontier Models)에 적용되는 기술
- 토크나이저의 역할과 구현

### Module 2: GPU 프로그래밍 & 성능 최적화
**Lecture 3-7: Training Primitives & GPU Programming**
- GPU 아키텍처와 벤치마킹
- CUDA 커널 작성
- Triton을 이용한 커널 퓨전
- 실행 추적 프레임워크

**학습 포인트:**
- GPU의 메모리 계층 구조
- 효율적인 연산을 위한 커널 최적화
- Flash Attention 2 구현 (Triton)

### Module 3: 분산 학습 (Distributed Training)
**Lecture 8-9: Distributed Systems**
- Collective Operations
- torch.distributed 활용
- 병렬화 전략 (Data Parallel, Model Parallel)
- 원격 실행 및 분산 유틸리티

**학습 포인트:**
- 데이터 병렬 처리 구현
- Optimizer Sharding
- 분산 학습의 통신 최적화

### Module 4: 모델 아키텍처 & 확장
**Lecture 10-13: Advanced Architectures & Scaling**
- 대안 아키텍처 탐구
- 추론 최적화
- 스케일링 법칙과 이론
- IsoFLOP 분석

**학습 포인트:**
- Transformer의 변형 모델들
- 추론 시 성능 개선 기법
- 스케일링 법칙 fitting

### Module 5: 데이터 & 평가
**Lecture 14-15: Data Curation**
- 데이터 수집 및 정제
- Common Crawl 처리
- 데이터 필터링 및 중복 제거
- 데이터 품질 평가

**학습 포인트:**
- HTML to Text 변환
- 효율적인 데이터 파이프라인 구축
- 데이터 품질이 모델 성능에 미치는 영향

### Module 6: 정렬 & 파인튜닝
**Lecture 16-17: Alignment**
- Supervised Fine-Tuning (SFT)
- Expert Iteration
- GRPO (Group Relative Policy Optimization)
- 정렬 알고리즘 변형

**학습 포인트:**
- 인간 선호도 정렬
- RLHF (Reinforcement Learning from Human Feedback)
- 안전하고 유용한 모델 만들기

---

## 🎯 과제 (Assignments)

### Assignment 1: Basics
**구현 항목:**
- [ ] BPE Tokenizer
- [ ] Transformer Architecture
- [ ] Adam Optimizer

**목표:** 언어 모델의 기본 구성 요소 이해

### Assignment 2: Systems
**구현 항목:**
- [ ] Flash Attention 2 (Triton)
- [ ] Distributed Data Parallel
- [ ] Optimizer Sharding

**목표:** GPU 프로그래밍과 분산 학습 마스터

### Assignment 3: Scaling
**구현 항목:**
- [ ] IsoFLOP 방법론을 사용한 스케일링 법칙 Fitting

**목표:** 모델 크기와 성능의 관계 이해

### Assignment 4: Data
**구현 항목:**
- [ ] Common Crawl HTML → Text 변환
- [ ] 데이터 필터링
- [ ] 중복 제거 (Deduplication)

**목표:** 대규모 데이터 처리 파이프라인 구축

### Assignment 5: Alignment
**구현 항목:**
- [ ] Supervised Fine-Tuning
- [ ] Expert Iteration
- [ ] GRPO 및 변형 구현

**목표:** 모델 정렬 기법 습득

---

## 📝 학습 진도 체크리스트

### Week 1-2: 기초
- [ ] Lecture 1 시청 및 노트 작성
- [ ] Lecture 2 시청 및 노트 작성
- [ ] Assignment 1 시작: BPE Tokenizer 구현
- [ ] Transformer 논문 읽기 (Attention is All You Need)

### Week 3-4: GPU & 시스템
- [ ] Lecture 3-7 시청
- [ ] CUDA 기초 학습
- [ ] Triton 튜토리얼 완료
- [ ] Assignment 2 시작: Flash Attention 구현

### Week 5-6: 분산 학습
- [ ] Lecture 8-9 시청
- [ ] PyTorch Distributed 문서 읽기
- [ ] 병렬화 전략 실습
- [ ] Assignment 2 완료

### Week 7-8: 고급 아키텍처
- [ ] Lecture 10-13 시청
- [ ] 대안 아키텍처 논문 읽기
- [ ] 스케일링 법칙 논문 읽기 (Kaplan et al., Chinchilla)
- [ ] Assignment 3 완료

### Week 9-10: 데이터
- [ ] Lecture 14-15 시청
- [ ] Common Crawl 데이터셋 탐색
- [ ] 데이터 정제 파이프라인 구축
- [ ] Assignment 4 완료

### Week 11-12: 정렬
- [ ] Lecture 16-17 시청
- [ ] RLHF 논문 읽기 (InstructGPT)
- [ ] DPO, GRPO 논문 읽기
- [ ] Assignment 5 완료

---

## 🔧 필수 도구 및 환경 설정

### 개발 환경
```bash
# Python 3.10+
python --version

# PyTorch 설치
pip install torch torchvision torchaudio

# Triton 설치
pip install triton

# 기타 필수 라이브러리
pip install numpy pandas matplotlib tqdm transformers
```

### GPU 요구사항
- NVIDIA GPU (CUDA 지원)
- 최소 8GB VRAM (권장: 16GB+)
- CUDA Toolkit 11.8+

### 선택 사항
- Weights & Biases (실험 추적)
- Jupyter Notebook (인터랙티브 학습)

---

## 📚 추천 참고 자료

### 필독 논문
1. **Attention is All You Need** (Vaswani et al., 2017)
   - Transformer 아키텍처의 기초

2. **GPT-3: Language Models are Few-Shot Learners** (Brown et al., 2020)
   - 대규모 언어 모델의 가능성

3. **Training Compute-Optimal Large Language Models** (Hoffmann et al., 2022 - Chinchilla)
   - 스케일링 법칙

4. **FlashAttention-2: Faster Attention with Better Parallelism** (Dao, 2023)
   - 효율적인 어텐션 구현

5. **InstructGPT: Training language models to follow instructions** (Ouyang et al., 2022)
   - RLHF와 정렬

### 온라인 리소스
- **Karpathy's nanoGPT:** https://github.com/karpathy/nanoGPT
- **The Illustrated Transformer:** https://jalammar.github.io/illustrated-transformer/
- **Hugging Face Course:** https://huggingface.co/course

---

## 💡 학습 팁

### 1. 실습 중심 학습
- 강의를 보면서 코드를 직접 타이핑하세요
- 과제를 단순히 완료하는 것을 넘어 실험해보세요
- 하이퍼파라미터를 바꿔가며 결과를 관찰하세요

### 2. 커뮤니티 활용
- GitHub Discussions에서 질문하세요
- 동료 학습자와 스터디 그룹을 만드세요
- Reddit의 r/MachineLearning에서 토론에 참여하세요

### 3. 프로젝트 기반 학습
- 작은 언어 모델을 처음부터 학습시켜보세요
- 특정 도메인(의료, 법률 등)에 특화된 모델을 만들어보세요
- 학습한 내용을 블로그에 정리하세요

### 4. 점진적 학습
- 모든 것을 한 번에 이해하려 하지 마세요
- 개념을 계층적으로 쌓아가세요
- 이해가 안 되는 부분은 표시해두고 나중에 다시 보세요

---

## 🎓 강의 노트 템플릿

각 강의마다 아래 템플릿을 사용하여 노트를 작성하세요:

```markdown
# Lecture X: [제목]

## 날짜
YYYY-MM-DD

## 핵심 개념
-
-
-

## 상세 노트
### 주제 1

### 주제 2

## 코드 스니펫
```python
# 중요한 코드 예제
```

## 질문 & 이해가 안 되는 부분
-

## 추가 학습이 필요한 부분
-

## 실습 아이디어
-

## 참고 자료
-
```

---

## 🚀 다음 단계

1. **YouTube 플레이리스트 구독**
   https://youtube.com/playlist?list=PLoROMvodv4rOY23Y0BoGoBGgQ1zmU_MT_

2. **GitHub 저장소 클론**
   ```bash
   git clone https://github.com/stanford-cs336/spring2025-lectures.git
   cd spring2025-lectures
   ```

3. **개발 환경 설정**
   - Python 가상환경 생성
   - 필수 패키지 설치

4. **Lecture 1부터 시작!**

---

## 📞 문의 및 토론

- **Course Website:** https://stanford-cs336.github.io/
- **GitHub Issues:** https://github.com/stanford-cs336/spring2025-lectures/issues
- **Discord/Slack:** [커뮤니티 링크가 있다면 추가]

---

**행운을 빕니다! 🎉**

이 강의를 통해 최첨단 언어 모델의 내부를 깊이 이해하고, 직접 구현하는 귀중한 경험을 쌓으시길 바랍니다!
