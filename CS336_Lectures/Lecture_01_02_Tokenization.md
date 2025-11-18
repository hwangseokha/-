# Lecture 1-2: Overview & Tokenization

## 📅 학습 날짜
- 시작: ___________
- 완료: ___________

## 🎯 학습 목표
- [ ] 언어 모델의 기본 개념 이해
- [ ] 토크나이제이션의 필요성 이해
- [ ] BPE (Byte Pair Encoding) 알고리즘 이해
- [ ] 다양한 토크나이저 비교

---

## 📝 핵심 개념

### 1. 언어 모델이란?
**정의:**


**주요 응용 분야:**
-
-
-

### 2. Tokenization
**왜 필요한가?**


**토크나이제이션 방법:**
1. **Character-level:**
   - 장점:
   - 단점:

2. **Word-level:**
   - 장점:
   - 단점:

3. **Subword-level (BPE, WordPiece):**
   - 장점:
   - 단점:

### 3. BPE (Byte Pair Encoding)

**알고리즘 동작 방식:**
```
1.
2.
3.
```

**예제:**
```python
# BPE 예제 코드
text = "low lower lowest"

# Step 1:

# Step 2:

# Result:

```

---

## 💻 코드 구현

### BPE Tokenizer 구현
```python
class BPETokenizer:
    def __init__(self, vocab_size):
        self.vocab_size = vocab_size
        self.vocab = {}

    def train(self, texts):
        """
        BPE 알고리즘을 사용하여 어휘를 학습
        """
        # TODO: 구현
        pass

    def encode(self, text):
        """
        텍스트를 토큰 ID로 변환
        """
        # TODO: 구현
        pass

    def decode(self, token_ids):
        """
        토큰 ID를 텍스트로 변환
        """
        # TODO: 구현
        pass
```

**실습 과제:**
- [ ] 위의 BPETokenizer 클래스 완성하기
- [ ] 작은 텍스트 코퍼스로 테스트하기
- [ ] 다른 vocab_size로 실험해보기

---

## 🤔 질문 & 이해가 안 되는 부분

1.

2.

3.

---

## 🔬 추가 실험 아이디어

- [ ] Character-level vs Subword-level 성능 비교
- [ ] 다양한 언어(한국어, 일본어 등)에 BPE 적용
- [ ] Vocabulary 크기가 모델 성능에 미치는 영향 분석

---

## 📚 참고 자료

### 필독 논문
- [ ] **Neural Machine Translation of Rare Words with Subword Units** (Sennrich et al., 2016)
  - BPE의 원리를 설명한 논문

### 추가 자료
- SentencePiece: https://github.com/google/sentencepiece
- Hugging Face Tokenizers: https://huggingface.co/docs/tokenizers/

---

## ✅ 핵심 요약

**3가지 핵심 내용:**
1.

2.

3.

---

## 📌 다음 강의 준비
- [ ] Transformer 아키텍처 논문 읽기 (Attention is All You Need)
- [ ] PyTorch 기초 복습
