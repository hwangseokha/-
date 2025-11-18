# Stanford CS336: Language Modeling from Scratch - 학습 자료

이 저장소는 Stanford CS336 강의를 공부하기 위한 체계적인 학습 자료입니다.

## 📁 저장소 구조

```
.
├── README.md                          # 이 파일
├── CS336_Study_Guide.md              # 전체 강의 가이드
├── Learning_Tracker.md               # 학습 진도 추적
└── CS336_Lectures/                   # 강의별 상세 노트
    ├── Lecture_01_02_Tokenization.md
    ├── Lecture_03_07_GPU_Programming.md
    ├── Lecture_08_09_Distributed_Training.md
    ├── Lecture_10_13_Architectures_Scaling.md
    ├── Lecture_14_15_Data.md
    └── Lecture_16_17_Alignment.md
```

## 🎯 빠른 시작

### 1. 강의 정보 확인
먼저 `CS336_Study_Guide.md`를 읽어 강의 전체 구조를 파악하세요.

### 2. 개발 환경 설정
```bash
# Python 가상환경 생성
python -m venv cs336_env
source cs336_env/bin/activate  # Windows: cs336_env\Scripts\activate

# 필수 패키지 설치
pip install torch torchvision torchaudio
pip install transformers datasets
pip install triton  # CUDA GPU가 있는 경우
pip install numpy pandas matplotlib tqdm
```

### 3. GitHub 저장소 클론 (선택)
```bash
git clone https://github.com/stanford-cs336/spring2025-lectures.git
cd spring2025-lectures
```

### 4. 강의 시청 시작
- **YouTube 플레이리스트:** https://youtube.com/playlist?list=PLoROMvodv4rOY23Y0BoGoBGgQ1zmU_MT_
- 각 강의를 보면서 `CS336_Lectures/` 폴더의 해당 노트 파일에 필기하세요

### 5. 진도 추적
`Learning_Tracker.md`에서 학습 진도를 체크하세요.

## 📚 학습 순서

### Week 1-2: 기초
1. Lecture 1-2 시청 및 노트 작성
2. BPE Tokenizer 구현
3. Transformer 논문 읽기

### Week 3-4: GPU & 시스템
1. Lecture 3-7 시청
2. CUDA/Triton 기초 학습
3. Flash Attention 구현

### Week 5-6: 분산 학습
1. Lecture 8-9 시청
2. DDP 실습
3. Optimizer Sharding 구현

### Week 7-8: 고급 아키텍처
1. Lecture 10-13 시청
2. Scaling Laws 실험
3. Alternative Architectures 탐구

### Week 9-10: 데이터
1. Lecture 14-15 시청
2. 데이터 파이프라인 구축
3. Common Crawl 처리

### Week 11-12: 정렬
1. Lecture 16-17 시청
2. SFT 구현
3. DPO/GRPO 실습

## 🎓 강의 리소스

- **공식 웹사이트:** https://stanford-cs336.github.io/
- **YouTube 플레이리스트:** https://youtube.com/playlist?list=PLoROMvodv4rOY23Y0BoGoBGgQ1zmU_MT_
- **GitHub (Spring 2025):** https://github.com/stanford-cs336/spring2025-lectures
- **Course Website:** https://cs336.stanford.edu/

## 📝 과제

각 모듈마다 과제가 있습니다:

1. **Assignment 1 (Basics)**: BPE Tokenizer, Transformer, Adam
2. **Assignment 2 (Systems)**: Flash Attention, DDP, Optimizer Sharding
3. **Assignment 3 (Scaling)**: Scaling Laws Fitting
4. **Assignment 4 (Data)**: Common Crawl Processing
5. **Assignment 5 (Alignment)**: SFT, GRPO

## 🔧 필수 도구

- **Python 3.10+**
- **PyTorch 2.0+**
- **CUDA Toolkit** (GPU 사용 시)
- **Git**

## 💡 학습 팁

1. **실습 중심**: 코드를 직접 작성하고 실험하세요
2. **커뮤니티 활용**: 막히는 부분은 GitHub Issues에서 질문하세요
3. **점진적 학습**: 한 번에 모든 것을 이해하려 하지 마세요
4. **프로젝트 기반**: 작은 프로젝트로 적용해보세요

## 📖 추천 참고 자료

### 필독 논문
- Attention is All You Need (Transformer)
- GPT-3 (Large Language Models)
- Chinchilla (Scaling Laws)
- FlashAttention-2 (Efficient Attention)
- InstructGPT (RLHF)
- DPO (Direct Preference Optimization)

### 온라인 리소스
- nanoGPT: https://github.com/karpathy/nanoGPT
- The Illustrated Transformer: https://jalammar.github.io/illustrated-transformer/
- Hugging Face Course: https://huggingface.co/course

## 🤝 기여

이 학습 자료를 개선하고 싶다면:
1. 발견한 오류나 개선 사항을 이슈로 등록
2. 추가 리소스나 예제 코드 기여
3. 학습 노트 공유

## 📧 질문 및 토론

- GitHub Discussions (공식 저장소)
- Reddit: r/MachineLearning
- Discord/Slack 커뮤니티

## 📜 라이센스

이 학습 자료는 교육 목적으로 자유롭게 사용할 수 있습니다.

---

**행운을 빕니다! 🚀**

언어 모델을 밑바닥부터 구축하는 멋진 여정을 시작하세요!
