# Lecture 16-17: Alignment and Fine-Tuning

## 📅 학습 날짜
- 시작: ___________
- 완료: ___________

## 🎯 학습 목표
- [ ] 언어 모델 정렬(Alignment)의 필요성 이해
- [ ] Supervised Fine-Tuning (SFT) 구현
- [ ] RLHF (Reinforcement Learning from Human Feedback)
- [ ] DPO, GRPO 등 최신 정렬 기법

---

## 📝 핵심 개념

### 1. Alignment의 필요성

**Pre-trained LM의 문제:**
- 사실이 아닌 내용 생성
- 유해한 콘텐츠 생성
- 사용자 의도 파악 실패
- 일관성 없는 응답

**목표:**
- **Helpful**: 사용자에게 도움이 되는 응답
- **Harmless**: 해롭지 않은 안전한 응답
- **Honest**: 사실에 기반한 정직한 응답

**Alignment 단계:**
```
Pre-training (Base Model)
    ↓
Supervised Fine-Tuning (SFT)
    ↓
Reinforcement Learning (RLHF, DPO, etc.)
    ↓
Aligned Model
```

### 2. Supervised Fine-Tuning (SFT)

**개념:**
- 고품질 instruction-response 쌍으로 fine-tuning
- 모델이 지시사항을 따르도록 학습

**데이터 형식:**
```json
{
  "instruction": "Explain what is a neural network.",
  "input": "",
  "output": "A neural network is a computational model inspired by biological neural networks..."
}
```

**손실 함수:**
```python
# Cross-Entropy Loss on output tokens only
loss = -log P(output | instruction, input)
```

**구현:**
```python
def supervised_fine_tuning(model, dataset, epochs):
    """
    SFT 구현
    """
    optimizer = torch.optim.AdamW(model.parameters(), lr=1e-5)

    for epoch in range(epochs):
        for batch in dataset:
            instruction = batch['instruction']
            output = batch['output']

            # Forward
            inputs = tokenizer(instruction + output)
            logits = model(inputs)

            # Loss (output 토큰에만)
            loss = compute_loss(logits, inputs, mask_instruction=True)

            # Backward
            optimizer.zero_grad()
            loss.backward()
            optimizer.step()
```

**데이터셋 예시:**
- Alpaca
- Dolly
- FLAN
- ShareGPT

### 3. RLHF (Reinforcement Learning from Human Feedback)

**3단계 과정:**

#### Step 1: SFT (위 참조)

#### Step 2: Reward Model 학습

**개념:**
- 인간 선호도를 학습하는 모델
- 입력: (prompt, response)
- 출력: scalar reward

**데이터 수집:**
```
Prompt: "Write a poem about the moon"

Response A: [좋은 시]
Response B: [나쁜 시]

Human annotation: A > B
```

**손실 함수 (Bradley-Terry model):**
```python
def reward_model_loss(r_chosen, r_rejected):
    """
    Pairwise ranking loss
    """
    return -torch.log(torch.sigmoid(r_chosen - r_rejected))
```

**구현:**
```python
class RewardModel(nn.Module):
    def __init__(self, base_model):
        super().__init__()
        self.base_model = base_model
        self.value_head = nn.Linear(hidden_size, 1)

    def forward(self, input_ids):
        outputs = self.base_model(input_ids)
        # Last token representation
        last_hidden = outputs[:, -1, :]
        reward = self.value_head(last_hidden)
        return reward

# 학습
for batch in preference_data:
    prompt = batch['prompt']
    chosen = batch['chosen']
    rejected = batch['rejected']

    r_chosen = reward_model(prompt + chosen)
    r_rejected = reward_model(prompt + rejected)

    loss = -torch.log(torch.sigmoid(r_chosen - r_rejected))
    loss.backward()
```

#### Step 3: RL Fine-tuning (PPO)

**목표:**
- Reward를 최대화하도록 policy (LM) 학습
- KL divergence로 원본 모델과 너무 멀어지지 않도록 규제

**Objective:**
```
maximize E[reward(x, y)] - β * KL(π_θ || π_ref)

여기서:
- π_θ: 학습 중인 policy (LM)
- π_ref: reference model (SFT 모델)
- β: KL penalty coefficient
```

**PPO 알고리즘:**
```python
def ppo_step(policy_model, ref_model, reward_model, prompts):
    """
    PPO 업데이트
    """
    # 1. Generate responses
    responses = policy_model.generate(prompts)

    # 2. Compute rewards
    rewards = reward_model(prompts, responses)

    # 3. Compute KL penalty
    logprobs_policy = policy_model.log_prob(prompts, responses)
    logprobs_ref = ref_model.log_prob(prompts, responses)
    kl_penalty = logprobs_policy - logprobs_ref

    # 4. Total reward
    total_reward = rewards - beta * kl_penalty

    # 5. PPO loss
    # TODO: advantage 계산, clipping 등
    loss = compute_ppo_loss(...)

    return loss
```

**문제점:**
- 복잡한 구현 (4개 모델: policy, ref, reward, value)
- 불안정한 학습
- 높은 계산 비용

### 4. DPO (Direct Preference Optimization)

**핵심 아이디어:**
- Reward model 없이 직접 선호도 데이터로 학습
- RL 대신 supervised learning

**수학적 유도:**
```
RLHF objective를 변형하면:

p(y_w > y_l | x) = σ(β log π_θ(y_w|x)/π_ref(y_w|x) - β log π_θ(y_l|x)/π_ref(y_l|x))

여기서:
- y_w: chosen (better) response
- y_l: rejected (worse) response
```

**손실 함수:**
```python
def dpo_loss(policy_model, ref_model, batch, beta=0.1):
    """
    DPO 손실 함수
    """
    prompt = batch['prompt']
    chosen = batch['chosen']
    rejected = batch['rejected']

    # Log probabilities
    logp_chosen_policy = policy_model.log_prob(prompt, chosen)
    logp_rejected_policy = policy_model.log_prob(prompt, rejected)

    logp_chosen_ref = ref_model.log_prob(prompt, chosen)
    logp_rejected_ref = ref_model.log_prob(prompt, rejected)

    # DPO loss
    logits = beta * (
        (logp_chosen_policy - logp_chosen_ref) -
        (logp_rejected_policy - logp_rejected_ref)
    )

    loss = -torch.nn.functional.logsigmoid(logits).mean()

    return loss
```

**장점:**
- 간단한 구현 (2개 모델만)
- 안정적인 학습
- Reward model 학습 불필요

### 5. GRPO (Group Relative Policy Optimization)

**개념:**
- DPO의 변형
- 여러 샘플을 그룹으로 묶어서 상대적 비교

**차이점:**
```
DPO: pairwise comparison (A vs B)
GRPO: group comparison (A vs B vs C vs D)
```

**손실 함수:**
```python
def grpo_loss(policy_model, ref_model, batch, beta=0.1):
    """
    GRPO 손실 함수
    """
    prompt = batch['prompt']
    responses = batch['responses']  # List of multiple responses
    rankings = batch['rankings']    # Human rankings

    # 각 response의 점수 계산
    scores = []
    for response in responses:
        logp_policy = policy_model.log_prob(prompt, response)
        logp_ref = ref_model.log_prob(prompt, response)
        score = beta * (logp_policy - logp_ref)
        scores.append(score)

    # Ranking loss (예: ListMLE)
    loss = compute_ranking_loss(scores, rankings)

    return loss
```

### 6. Other Alignment Methods

#### RLAIF (RL from AI Feedback)
- 인간 대신 AI (GPT-4 등)로 선호도 생성
- 비용 절감

#### Constitutional AI
- "Constitution" (원칙들)을 따르도록 학습
- Self-critique and revision

#### Expert Iteration
```
1. 정책으로 여러 샘플 생성
2. 가장 좋은 샘플 선택 (expert)
3. Expert 샘플로 정책 업데이트
4. 반복
```

---

## 💻 코드 구현

### 완전한 Alignment Pipeline

```python
import torch
import torch.nn as nn
from transformers import AutoModelForCausalLM, AutoTokenizer

class AlignmentPipeline:
    """
    전체 alignment 파이프라인
    """

    def __init__(self, model_name):
        self.tokenizer = AutoTokenizer.from_pretrained(model_name)
        self.model = AutoModelForCausalLM.from_pretrained(model_name)

    def supervised_fine_tune(self, sft_dataset, epochs=3):
        """
        Step 1: SFT
        """
        print("Starting SFT...")
        # TODO: 구현
        pass

    def train_reward_model(self, preference_dataset):
        """
        Step 2: Reward Model (RLHF용)
        """
        print("Training reward model...")
        self.reward_model = RewardModel(self.model)

        for batch in preference_dataset:
            # TODO: reward model 학습
            pass

    def rlhf_training(self, prompts, ppo_config):
        """
        Step 3: RLHF (PPO)
        """
        print("Starting RLHF...")
        # TODO: PPO 구현
        pass

    def dpo_training(self, preference_dataset, beta=0.1, epochs=3):
        """
        Alternative: DPO
        """
        print("Starting DPO...")

        # Reference model (frozen)
        self.ref_model = AutoModelForCausalLM.from_pretrained(
            self.model.config._name_or_path
        )
        self.ref_model.eval()

        optimizer = torch.optim.AdamW(self.model.parameters(), lr=1e-6)

        for epoch in range(epochs):
            total_loss = 0
            for batch in preference_dataset:
                loss = dpo_loss(
                    self.model,
                    self.ref_model,
                    batch,
                    beta
                )

                optimizer.zero_grad()
                loss.backward()
                optimizer.step()

                total_loss += loss.item()

            print(f"Epoch {epoch+1}, Loss: {total_loss:.4f}")

    def evaluate(self, test_prompts):
        """
        평가
        """
        self.model.eval()
        with torch.no_grad():
            for prompt in test_prompts:
                response = self.model.generate(prompt)
                print(f"Prompt: {prompt}")
                print(f"Response: {response}\n")

# 사용 예제
pipeline = AlignmentPipeline("gpt2")

# SFT
pipeline.supervised_fine_tune(sft_data)

# DPO
pipeline.dpo_training(preference_data)

# 평가
pipeline.evaluate(test_prompts)
```

---

## 📊 실험 및 분석

### 실험 1: Alignment Methods 비교

| Method | Training Time | Memory | Win Rate vs Base | Safety Score |
|--------|--------------|--------|------------------|--------------|
| Base (No alignment) | - | - | - | |
| SFT only | | | | |
| SFT + RLHF | | | | |
| SFT + DPO | | | | |
| SFT + GRPO | | | | |

**분석:**
-

### 실험 2: Alignment Tax

**Alignment Tax**: Alignment 후 일부 능력 감소

| Benchmark | Base Model | After SFT | After RLHF |
|-----------|------------|-----------|------------|
| MMLU | | | |
| HumanEval | | | |
| HellaSwag | | | |
| TruthfulQA | | | |

**Trade-off:**
-

### 실험 3: β (KL coefficient) 영향

| β | Win Rate | KL Divergence | Output Diversity |
|---|----------|---------------|------------------|
| 0.01 | | | |
| 0.1 | | | |
| 0.5 | | | |
| 1.0 | | | |

**최적 β:**
-

---

## 🤔 질문 & 이해가 안 되는 부분

1.

2.

3.

---

## 🔬 추가 실험 아이디어

- [ ] 다양한 preference dataset 비교
- [ ] AI feedback vs Human feedback
- [ ] Multi-objective alignment (helpfulness + safety + factuality)

---

## 📚 참고 자료

### 필독 논문
- [ ] **Training language models to follow instructions with human feedback** (Ouyang et al., 2022 - InstructGPT)
- [ ] **Direct Preference Optimization: Your Language Model is Secretly a Reward Model** (Rafailov et al., 2023)
- [ ] **Constitutional AI: Harmlessness from AI Feedback** (Bai et al., 2022)
- [ ] **RLAIF: Scaling Reinforcement Learning from Human Feedback with AI Feedback** (Lee et al., 2023)
- [ ] **Proximal Policy Optimization** (Schulman et al., 2017)

### 코드 자료
- TRL (Transformer Reinforcement Learning): https://github.com/huggingface/trl
- OpenAssistant: https://github.com/LAION-AI/Open-Assistant
- Alpaca: https://github.com/tatsu-lab/stanford_alpaca

---

## ✅ 핵심 요약

**3가지 핵심 내용:**
1. Alignment는 모델을 helpful, harmless, honest하게 만드는 과정

2. RLHF는 강력하지만 복잡; DPO는 간단하면서도 효과적인 대안

3. Alignment에는 trade-off가 있음 (alignment tax) - 안전성과 능력 사이의 균형 필요

---

## 🎉 강의 완료!

축하합니다! Stanford CS336의 모든 강의를 마쳤습니다.

**다음 단계:**
1. [ ] 전체 과제 완성하기
2. [ ] 작은 언어 모델 처음부터 학습시켜보기
3. [ ] 학습한 내용을 블로그에 정리하기
4. [ ] 커뮤니티에서 다른 학습자들과 경험 공유하기

**프로젝트 아이디어:**
- 특정 도메인(의료, 법률 등)에 특화된 언어 모델
- 효율적인 추론을 위한 최적화 기법 비교
- 새로운 alignment 방법 제안

**행운을 빕니다! 🚀**
