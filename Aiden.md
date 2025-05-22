# 순환 구조 및 헝가리안 알고리즘 적용 (5/21-22 추가)
- 1단계: 매칭 시기 1-2주차인 경우 매칭 제외, 좋아하는 음식 + 싫어하는 음식 조합의 경우 후보군에서 제외
- 2단계: 매칭 시기에 따라 비용을 부여하고, 궁합이 맞지 않는 MBTI일수록 추가적으로 비용 부여
- 3단계: 해당 비용 기반으로 헝가리안 알고리즘에 따른 비용의 전역적 최적화를 목표로한 1:1 매칭

- 추가 고민
    1. 사용자가 더욱 많아지면 클러스터를 분류해서 클러스터 내에서 헝가리안 알고리즘을 적용하여 매칭을 하는 것을 고려해야 함: 시간복잡도가 O(n^3)이기 때문!
    2. 해결 전략: K-means, Spectral Clustering 등으로 n명의 사용자를 군집화 (30~50명 단위)/군집 내부에서만 헝가리안 알고리즘 적용/주차 순환 방식으로 군집 간 교차 매칭 유도 가능
    3. 헝가리안 알고리즘에서 랜덤 비용의 개념을 통해 마니또 매칭의 재미를 더할 수 있음, 예를 들어 점수 부여에서 `noise`를 도입하여 어떤 주에는 단순하게 성향, 좋아하는 음식, 싫어하는 음식, 취미에 따라 최적화가 이루어지지 않을 수 있는 오락적 요소를 가미할 수 있음! (+ 기획)
    4. 확장 시 클러스터 기반 분산 매칭
---

# 마니또 매칭 시스템 설계: 직접 + 간접 추천과 헝가리안 알고리즘 결합 전략

이 문서는 마니또 매칭 시스템에서 직접 추천과 간접 추천을 조합하고,  
이를 헝가리안 알고리즘 기반 최적화 매칭으로 연결하는 방법을 설명합니다.

---

## 직접 추천 (Direct Recommendation)

- 유저의 선호 정보(예: MBTI, 음식 취향, 취미, 활동 유형 등)를 기반으로  
  **모든 가능한 매칭 조합에 대해 유사도 점수**를 계산합니다.
- **과거에 이미 매칭된 유저**는 중복을 피하기 위해  
  점수에 **패널티를 적용**하거나 **추천 우선순위에서 제외**합니다.
- 주로 **명시적인 취향 반영이 중요한 경우**에 적합합니다.

---

## 간접 추천 (Indirect Recommendation)

- 유저 A와 **성향이 유사한 유저군 B₁, B₂, ..., Bₖ**을 먼저 탐색합니다.
- 이들이 과거에 선호했던 마니또 후보군 C₁, C₂, ... 를 수집하고,
- A와 Cⱼ 간의 **간접 유사도 점수**를 계산합니다.
- **간접 점수 계산 예시**:
  ```
  score(A, C) = 평균(sim(A, Bᵢ) * sim(Bᵢ, C)) for all i
  ```
- 간접 추천은 **cold start 사용자**, **잠재 선호 발굴**에 적합합니다.

---

## 두 방식 결합 (Adaptive Hybrid Matching)

- 직접 점수와 간접 점수를 **가중 평균**하여 통합 점수 계산:

```python
score_total = alpha * score_direct + (1 - alpha) * score_indirect
```

- 이때 `alpha`는 날짜, 상황, 사용자 상태에 따라 동적으로 조정 가능:
  - 월, 화: alpha ↓ → 탐색 강화 (간접 추천 우세)
  - 금, 토: alpha ↑ → 신뢰 기반 (직접 추천 우세)

---

## 최종 매칭 절차 (Hungarian 기반)

1. 유저 간 임베딩/선호 기반으로 `score_direct`, `score_indirect` 계산
2. 통합 점수 `score_total` 계산
3. 이를 **비용 행렬(cost matrix)**으로 변환:
   ```python
   cost = 1 - normalize(score_total)
   ```
4. 헝가리안 알고리즘 적용:

```python
from scipy.optimize import linear_sum_assignment

row_ind, col_ind = linear_sum_assignment(cost)
matching = list(zip(row_ind, col_ind))
```

---

## 헝가리안 알고리즘 개요

- **문제 유형**: 최소 비용 완전 매칭
- **입력**: 정사각형 비용 행렬 (n x n)
- **시간복잡도**: O(n³)
- **핵심 원리**: Kőnig's Theorem 기반으로 0-cost 간선 매칭을 보장

---

## 효율적인 적용 전략

| 전략 | 설명 | 효과 |
|------|------|------|
| Top-k 필터링 | 각 유저의 유사도 상위 k명만 고려 | 비용 행렬 희소화, 속도 향상 |
| K-Means 클러스터링 | 유사한 유저끼리 그룹핑 후 내부 매칭 | O(n³) → O(n³ / k²) |
| 임베딩 기반 필터링 | Siamese/BERT 기반 벡터 유사도 활용 | 의미 기반 매칭 |
| 그리디 + 헝가리안 보정 | 빠른 초기 매칭 후 고정밀 재매칭 | 정밀도 + 속도 조합 |

---

## 전체 파이프라인 예시

```text
1. 사용자 성향 → 벡터 임베딩
2. S_direct, S_indirect 점수 계산
3. 가중 평균으로 score_total 계산 (alpha 동적 조정 가능)
4. score_total → 비용 행렬 변환
5. Hungarian 알고리즘으로 최적 매칭 수행
```

---

## 적용 시나리오

- 마니또 추천 시스템 (맞춤형 페어링)
- 신규 유저 / cold-start 문제 대응
- 감정 흐름 기반 adaptive 매칭
- 리소스 배분, 팀 빌딩, 멘토링 배정 등

---

## 참고 문헌

- Hungarian Algorithm: https://en.wikipedia.org/wiki/Hungarian_algorithm  
- Python 구현: `scipy.optimize.linear_sum_assignment`  
- Collaborative Filtering, Siamese Network, GNN 기반 확장 가능


---

## 모델 기반 확장 전략

### Collaborative Filtering (CF 기반 간접 매칭 확장)

- **사용자-항목 행렬 기반** 유사도 추정
- 마니또 매칭에서는 `유저-유저` 또는 `유저-매칭 대상` 간의 과거 선호/매칭 이력을 행렬화
- 잠재 요인 분해(Matrix Factorization), ALS, SVD 등 기법을 사용
- 예시: A와 B의 과거 매칭/선호가 유사하면 → A에게 B가 좋아했던 대상을 추천

📌 장점: cold start 유저에도 간접 정보로 추천 가능

---

### Siamese Network (신규 유저 유사도 추정)

- 동일한 구조의 두 뉴럴 네트워크를 통해 두 유저의 성향 임베딩을 비교
- 입력: 유저 프로필, MBTI, 텍스트 응답 등
- 출력: 두 유저 간 유사도 점수

```python
sim(A, B) = Siamese(embedding_A, embedding_B)
```

- 새로운 유저 A에 대해 기존 유저들과의 유사도를 빠르게 예측하여  
  A와 유사한 유저들이 선호했던 대상을 간접적으로 추천 가능

장점: 개인화된 유사도 추정, cold start에 강함

---

### GNN (Graph Neural Network 기반 확장)

- 유저들을 노드로, 과거 매칭 관계를 엣지로 하는 그래프 구성
- GCN, GAT 등의 GNN 모델로 이웃 정보 전파

예시 흐름:
```text
A —(유사)→ B —(과거 매칭)→ C, D
→ A와 C, D 간의 간접 연결 유도
```

- GNN은 B의 정보뿐 아니라 B의 매칭 관계인 C, D의 정보도 A에게 전파해줌
- 다단계 관계(2-hop, 3-hop) 확장 가능

**장점: 구조적 정보, 연결성, 매칭 이력 전파에 강함**

---

## 정리: 추천 시스템으로서의 확장 가능성

| 모델 | 목적 | 효과 |
|------|------|------|
| Collaborative Filtering | 간접 유사도 기반 추천 | 선호 이력 활용 |
| Siamese Network | 개인화된 유사도 추정 | 텍스트 기반 정밀 비교 |
| GNN | 연결 정보 전파 | 그래프 기반 매칭 확장 |

이러한 모델들을 헝가리안 매칭과 결합하면,  
단순 선호 기반을 넘어서 **정교한 추론과 최적 배정이 가능한 지능형 매칭 시스템**을 만들 수 있습니다.

---
## MBTI 궁합표의 초기 매칭 활용 방안

초기에는 사용자에 대한 정보가 부족하기 때문에,  
**MBTI 궁합표**를 기반으로 한 유사도 점수는 직접 매칭과 간접 매칭의 **출발점**으로 매우 유용하게 작동할 수 있습니다.

---

### 직접 매칭에서의 활용

- MBTI 궁합표를 기반으로 **S_direct 초기 행렬**을 생성
- 유저 A와 유저 B의 궁합 점수는 0~1 사이의 값으로 정규화
- 점수가 높을수록 더 잘 어울리는 관계라고 판단
- 이후 Hungarian 알고리즘의 입력으로 사용할 수 있도록 **비용 행렬로 변환**:

```python
cost_direct = 1 - normalize(S_direct)
```

---

### 간접 매칭에서의 활용

- A와 유사한 유저군 B₁, B₂, ..., Bₖ을 찾을 때에도 MBTI 궁합 기반 유사도 사용 가능
- 이 유저군이 선호했던 대상 C와의 궁합을 다시 MBTI로 평가
- A와 C 사이의 **간접 점수 계산** 예시:

```text
score(A, C) = 평균(MBTI_sim(A, Bᵢ) × MBTI_sim(Bᵢ, C))
```

- 이 값을 `S_indirect` 초기 버전으로 활용 가능

---

### 직접 + 간접 점수의 통합

- MBTI 궁합 기반 직접/간접 점수를 결합하여 초기 `score_total`을 생성:

```python
score_total = α * S_direct + (1 - α) * S_indirect
```

- 이후 이 통합 점수를 기반으로 Hungarian 알고리즘을 적용

---

### 활용 시나리오

| 상황 | MBTI 궁합표 활용 |
|------|------------------|
| 신규 유저 | 기본적인 직접 매칭 점수 제공 |
| cold start | 직접/간접 모두 초기 점수 구성 |
| 질문 기반 선호가 없는 경우 | fallback 유사도 정보 제공 |
| 추천 초기 가중치 설정 | α ≈ 0.8~1.0 (직접 점수 우세) |

---

### 예제: MBTI 궁합표 기반 점수 행렬 초기화

```python
# 예: MBTI 궁합표 딕셔너리 기반
mbti_scores = {
    ("INFP", "ENFJ"): 0.9,
    ("INFP", "ESTJ"): 0.3,
    # ...
}

# 유저 목록
users = ["A", "B", "C"]
mbti_types = {"A": "INFP", "B": "ENFJ", "C": "ESTJ"}

# 초기 S_direct 구성
S_direct = [[mbti_scores.get((mbti_types[u1], mbti_types[u2]), 0.5)
             for u2 in users] for u1 in users]
```

### MBTI 궁합표를 사용하기 전 주의점
- 삼각 역설에 유의해야 함: 예시로 아래 그림을 보면 INTP는 INTJ와 유사하고 INTJ는 ESFP와 궁합이 잘 맞음. 반면에 INTP은 ESFP와 궁합이 매우 상극인 경우 간접 추천의 의미는 없음.
<img width="856" alt="스크린샷 2025-05-15 오후 2 29 04" src="https://github.com/user-attachments/assets/e590396f-4946-4f9e-a150-fd318c937436" />

**예시**

- MBTI 궁합표가 좋은 궁합뿐 아니라 **싫은 궁합까지 명시**하는 경우,  
   위와 같은 삼각 역설이 발생할 가능성이 더 커짐.

   - 만약 A가 B를 좋아하고, B는 C를 좋아하지만,  
   A는 C를 명백히 싫어한다고 되어 있다면, 간접 추천의 논리가 무너짐.

   - 또한 어떤 MBTI가 다른 MBTI와의 관계를 모두 명확히 알고 있다면,  
   간접 추천을 할 의미가 없음. 왜냐하면 **모든 관계를 명시한 직접 점수가 이미 존재**하기 때문임.

- 따라서 어떤 MBTI가 좋아하는 MBTI에 대한 궁합표상 정보 이외의 나머지 정보는 '모름'으로 간주하는 것이 대안적 방법이 될 수 있음.

## 그래프 기반 삼각 역설 검증 예시

## 1. 준비: MBTI 궁합표 (예시)
```
python
mbti_list = ['INTP', 'INTJ', 'ENFP', 'ESFP', 'INFJ']

# 궁합표 (0.0 ~ 1.0 사이의 친밀도)
compatibility = {
    ('INTP', 'INTJ'): 0.9,
    ('INTJ', 'ENFP'): 0.9,
    ('INTP', 'ENFP'): 0.6,   # 약간 낮지만 OK
    ('ENFP', 'ESFP'): 0.9,
    ('INTP', 'ESFP'): 0.2,   # ❌ 삼각 역설 발생
    ('INTP', 'INFJ'): 0.9,
    ('ENFP', 'INFJ'): 0.9,
    ('INTJ', 'INFJ'): 0.9
}

# 대칭 보장
for (a, b), v in list(compatibility.items()):
    compatibility[(b, a)] = v
```

## 2. 삼각 역설 검출 코드
```
python

# 임계값 설정
STRONG = 0.8
WEAK = 0.3

triangular_paradox = []

for a in mbti_list:
    for b in mbti_list:
        for c in mbti_list:
            if a == b or b == c or a == c:
                continue

            ab = compatibility.get((a, b), 0.5)
            bc = compatibility.get((b, c), 0.5)
            ac = compatibility.get((a, c), 0.5)

            if ab >= STRONG and bc >= STRONG and ac <= WEAK:
                triangular_paradox.append((a, b, c, ab, bc, ac))
```

## 3. 출력 예시
```
python
for a, b, c, ab, bc, ac in triangular_paradox:
    print(f"⚠️ 삼각 역설: {a}↔{b}={ab:.1f}, {b}↔{c}={bc:.1f}, {a}↔{c}={ac:.1f}")
```

```
출력 예:
⚠️ 삼각 역설: INTP↔INTJ=0.9, INTJ↔ENFP=0.9, INTP↔ENFP=0.6
⚠️ 삼각 역설: INTP↔ENFP=0.6, ENFP↔ESFP=0.9, INTP↔ESFP=0.2
```
---

### 참고

- MBTI 궁합표는 초기 점수 추정에 유용하며, 다른 임베딩 기반 점수와 쉽게 통합될 수 있습니다.
- 이후 사용자의 활동 데이터를 통해 점수를 보완하거나, 임베딩 모델 학습을 통해 정교화할 수 있습니다.
---