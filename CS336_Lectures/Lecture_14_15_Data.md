# Lecture 14-15: Data Curation and Processing

## 📅 학습 날짜
- 시작: ___________
- 완료: ___________

## 🎯 학습 목표
- [ ] 데이터가 모델 성능에 미치는 영향 이해
- [ ] Common Crawl 처리 파이프라인 구축
- [ ] 데이터 필터링 및 중복 제거 기법
- [ ] 데이터 품질 평가 방법

---

## 📝 핵심 개념

### 1. 데이터의 중요성

**"Garbage In, Garbage Out"**


**좋은 학습 데이터의 특성:**
1. **다양성 (Diversity)**
   -

2. **품질 (Quality)**
   -

3. **규모 (Scale)**
   -

4. **균형 (Balance)**
   -

**데이터 vs 모델 크기:**
- Chinchilla 법칙:

### 2. Common Crawl

**Common Crawl이란?**
- 월간 웹 크롤링 데이터
- 크기: ~수백 TB
- 형식: WARC (Web ARChive)

**구조:**
```
WARC File
├─ WARC-Type: response
├─ WARC-Target-URI: http://example.com
├─ Content-Type: application/http
└─ [HTML Content]
```

**문제점:**
- HTML 태그, 스크립트, 광고 등 노이즈
- 중복 콘텐츠
- 저품질 페이지
- 여러 언어 혼재

### 3. Data Processing Pipeline

```
Common Crawl (WARC)
    ↓
1. Extraction (HTML → Text)
    ↓
2. Language Identification
    ↓
3. Quality Filtering
    ↓
4. Deduplication
    ↓
5. Toxicity & PII Filtering
    ↓
Clean Training Data
```

#### Step 1: HTML to Text Extraction

**도구:**
- BeautifulSoup
- Trafilatura
- jusText
- Custom parsers

**고려사항:**
- 주요 콘텐츠만 추출
- 네비게이션, 푸터, 광고 제거
- 텍스트 구조 유지 (제목, 문단)

**예제:**
```python
from trafilatura import extract

def extract_text(html_content):
    """
    HTML에서 주요 텍스트 추출
    """
    text = extract(html_content)
    return text
```

#### Step 2: Language Identification

**도구:**
- langdetect
- fastText langid
- pycld3

**전략:**
-

#### Step 3: Quality Filtering

**휴리스틱 필터:**
1. **길이 필터**
   - 너무 짧은 문서 제거 (< 100 words)
   - 너무 긴 줄 제거

2. **반복 제거**
   ```python
   def has_repetition(text, max_ratio=0.2):
       """
       반복되는 n-gram 비율 계산
       """
       # TODO
       pass
   ```

3. **특수 문자 비율**
   - 알파벳이 아닌 문자 비율이 너무 높으면 제거

4. **"stop words" 비율**
   - 일반적인 단어가 충분히 있는지 확인

**머신러닝 기반 필터:**
- Classifier 학습 (좋은 문서 vs 나쁜 문서)
- 특징:
  - Perplexity (언어 모델 기준)
  - 가독성 점수
  - 도메인 평판

#### Step 4: Deduplication

**왜 중요한가?**
- 학습 데이터의 20-30%가 중복
- 중복 데이터는 모델을 편향시킴
- 평가 데이터 오염 방지

**방법:**

**1. Exact Deduplication**
```python
def exact_dedup(documents):
    """
    정확히 같은 문서 제거
    """
    seen = set()
    unique_docs = []
    for doc in documents:
        doc_hash = hash(doc)
        if doc_hash not in seen:
            seen.add(doc_hash)
            unique_docs.append(doc)
    return unique_docs
```

**2. Near Deduplication (MinHash + LSH)**
```python
from datasketch import MinHash, MinHashLSH

def create_minhash(text, num_perm=128):
    """
    문서의 MinHash 생성
    """
    m = MinHash(num_perm=num_perm)
    for word in text.split():
        m.update(word.encode('utf8'))
    return m

def near_dedup(documents, threshold=0.9):
    """
    유사한 문서 찾기 (Jaccard similarity > threshold)
    """
    lsh = MinHashLSH(threshold=threshold, num_perm=128)

    # 인덱싱
    for i, doc in enumerate(documents):
        m = create_minhash(doc)
        lsh.insert(f"doc_{i}", m)

    # 중복 찾기
    duplicates = set()
    for i, doc in enumerate(documents):
        m = create_minhash(doc)
        results = lsh.query(m)
        if len(results) > 1:
            duplicates.add(i)

    # 중복 제거
    return [doc for i, doc in enumerate(documents) if i not in duplicates]
```

**3. Suffix Array 기반 (문장 레벨)**
- 긴 공통 부분 문자열 찾기
- 더 정교한 중복 제거

#### Step 5: Safety Filtering

**PII (Personally Identifiable Information) 제거:**
- 이메일 주소
- 전화번호
- 주소
- 신용카드 번호

```python
import re

def remove_pii(text):
    """
    PII 정보 제거 또는 마스킹
    """
    # 이메일
    text = re.sub(r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b',
                  '[EMAIL]', text)

    # 전화번호 (미국)
    text = re.sub(r'\b\d{3}[-.]?\d{3}[-.]?\d{4}\b',
                  '[PHONE]', text)

    # TODO: 더 많은 패턴 추가

    return text
```

**Toxicity Filtering:**
- Perspective API
- 커스텀 classifier

### 4. Data Quality Metrics

**측정 지표:**
1. **Perplexity** (언어 모델 기준)
2. **Diversity** (unique n-grams 비율)
3. **Toxicity Score**
4. **Duplicate Rate**

**벤치마크:**
| Dataset | Size | Dedup Rate | Avg Quality Score |
|---------|------|------------|-------------------|
| Common Crawl (raw) | | | |
| After filtering | | | |
| Final | | | |

---

## 💻 코드 구현

### 완전한 Data Pipeline

```python
import multiprocessing as mp
from typing import List, Dict
import json

class DataPipeline:
    """
    Common Crawl 데이터 처리 파이프라인
    """

    def __init__(self, config: Dict):
        self.config = config

    def process_warc_file(self, warc_path: str) -> List[str]:
        """
        WARC 파일 처리
        """
        documents = []

        # 1. WARC 읽기
        # TODO

        # 2. HTML → Text
        # TODO

        # 3. 필터링
        # TODO

        return documents

    def extract_text(self, html: str) -> str:
        """HTML에서 텍스트 추출"""
        # TODO: trafilatura 사용
        pass

    def filter_quality(self, text: str) -> bool:
        """품질 필터링"""
        # 길이 체크
        if len(text.split()) < self.config['min_words']:
            return False

        # 반복 체크
        if self.has_repetition(text):
            return False

        # TODO: 더 많은 휴리스틱

        return True

    def has_repetition(self, text: str, n: int = 3, threshold: float = 0.2) -> bool:
        """
        반복되는 n-gram 탐지
        """
        words = text.split()
        if len(words) < n:
            return False

        ngrams = [tuple(words[i:i+n]) for i in range(len(words)-n+1)]
        unique_ratio = len(set(ngrams)) / len(ngrams)

        return unique_ratio < (1 - threshold)

    def deduplicate(self, documents: List[str]) -> List[str]:
        """
        문서 중복 제거
        """
        # MinHash + LSH 사용
        # TODO
        pass

    def run_pipeline(self, input_dir: str, output_dir: str):
        """
        전체 파이프라인 실행
        """
        # 병렬 처리
        with mp.Pool(processes=mp.cpu_count()) as pool:
            # TODO: WARC 파일들 처리
            pass

# 사용 예제
config = {
    'min_words': 100,
    'max_repetition': 0.2,
    'dedup_threshold': 0.9,
}

pipeline = DataPipeline(config)
pipeline.run_pipeline('input_warc/', 'output_clean/')
```

---

## 📊 실험 및 분석

### 실험 1: Filtering 영향

| Stage | Num Docs | Total Size (GB) | Avg Length (words) |
|-------|----------|----------------|-------------------|
| Raw Common Crawl | | | |
| After HTML extraction | | | |
| After language filter | | | |
| After quality filter | | | |
| After deduplication | | | |

**분석:**
- 필터링으로 제거된 비율:
- 데이터 품질 개선:

### 실험 2: 데이터 품질이 모델 성능에 미치는 영향

| Training Data | Perplexity ↓ | GLUE Score ↑ | ToxiGen ↓ |
|---------------|--------------|--------------|-----------|
| Raw (no filter) | | | |
| Basic filtering | | | |
| Full pipeline | | | |

**결론:**
-

### 실험 3: Deduplication Methods

| Method | Time | Memory | Recall | Precision |
|--------|------|--------|--------|-----------|
| Exact | | | | |
| MinHash + LSH | | | | |
| Suffix Array | | | | |

---

## 🤔 질문 & 이해가 안 되는 부분

1.

2.

3.

---

## 🔬 추가 실험 아이디어

- [ ] 다양한 품질 필터 조합 실험
- [ ] 도메인별 품질 분석 (뉴스 vs 블로그 vs 포럼)
- [ ] 데이터 믹싱 비율 최적화

---

## 📚 참고 자료

### 필독 논문
- [ ] **The Pile: An 800GB Dataset of Diverse Text** (Gao et al., 2020)
- [ ] **Quality at a Glance: An Audit of Web-Crawled Multilingual Datasets** (Kreutzer et al., 2022)
- [ ] **Deduplicating Training Data Makes Language Models Better** (Lee et al., 2022)
- [ ] **Data Quality for Language Models** (Dodge et al., 2021)

### 도구 및 라이브러리
- Common Crawl: https://commoncrawl.org/
- Trafilatura: https://github.com/adbar/trafilatura
- datasketch (MinHash): https://github.com/ekzhu/datasketch
- The Pile: https://pile.eleuther.ai/

---

## ✅ 핵심 요약

**3가지 핵심 내용:**
1. 데이터 품질이 모델 성능에 결정적 영향을 미침 - "Garbage In, Garbage Out"

2. 효과적인 중복 제거가 필수적 - MinHash + LSH로 near-duplicate 탐지

3. 다단계 필터링 파이프라인: HTML 추출 → 언어 식별 → 품질 필터 → 중복 제거 → 안전성 필터

---

## 📌 다음 강의 준비
- [ ] RLHF 논문 읽기 (InstructGPT)
- [ ] DPO, GRPO 알고리즘 사전 학습
