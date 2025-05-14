# 직접 추천
 - 유저 선호 정보 기반으로 모든 매칭의 경우의 수에 대한 유사도 점수 계산
 - 매칭된 기록이 있는 경우 추천 기준 점수에 별도로 반영하여 우선순위가 낮아지도록 함

# 간접 추천
 - 그 유저와 유사한 다른 유저를 찾고 그 유저 선호 정보를 기반으로 모든 매칭의 경우의 수에 대한 잠제 유사도 점수 계산
 - 마찬가지로 매칭된 기록 있는 경우 추천 기준 점수에 별도로 반영하여 우선순위가 낮아지도록 함


# (간접 추천) Siamese + GNN 기반 마니또 유저 매칭 전략

이 문서는 Siamese Neural Network와 GNN(Graph Neural Network)을 결합하여 마니또 유저-유저 매칭을 정교하게 수행하는 방법을 설명합니다.

---

## 개념 요약

> **Siamese Network로 유저 A와 가장 유사한 기존 유저 B를 찾고**,  
> **B가 과거에 매칭된 적이 있는 유저(C, D, E 등)를 기반으로, A에게 C, D, E 또는 그들과 유사한 유저를 추천**하는 구조입니다.

---

## 전체 구조 흐름

### Siamese Network

- 입력: 유저 A의 성향 임베딩 (MBTI, 취미, 관심사 등)
- 출력: 가장 유사한 기존 유저 B

```text
sim(A, B1), sim(A, B2), ... → B = argmax(sim(A, Bi))
```

### GNN 확장 탐색

- B를 그래프의 시드(seed) 노드로 사용
- B가 과거에 매칭된 적 있는 유저들(C, D, E)을 GNN 이웃으로 탐색
- GNN은 이들 노드(C, D, E)를 학습하여 이웃 정보까지 전파

### 최종 추천

- C, D, E 직접 추천
- 또는 C, D, E의 임베딩을 기준으로 유사한 다른 유저 추천 (Ex. C' ≈ C)

---

## 흐름 예시 (시각적 구조)

```text
     [C]   [D]   [E] ← B의 과거 매칭 상대
       \   |   //
          [B] ← A와 가장 유사한 유저
             |
            [A] ← 현재 신규 유저

⇒ A에게 C, D, E 추천 또는
⇒ A에게 C, D, E와 유사한 유저 추천
```

---

## 구현 예시 (의사코드)

```python
# 1. A의 임베딩
embedding_A = siamese.get_embedding(user_A)

# 2. 가장 유사한 유저 B 찾기
user_B = find_most_similar_user(embedding_A)

# 3. B의 과거 매칭 상대들 가져오기
matched_users = get_matched_users(user_B)  # [C, D, E]

# 4. 유사한 유저 추천
final_candidates = recommend_similar_users(matched_users)

# 5. 추천 출력
recommend(user_A, final_candidates)
```

---

## GNN에서 매칭 정보 활용 방법

- GNN 노드: 유저
- 엣지:
  - 매칭 이력 (B→C 연결)
  - 대화 지속 시간, 매칭 만족도 → edge weight
- 여러 hop 이웃까지 전파 가능
  - A → B → D → F (2-hop 확장 가능)

---

## 이 구조의 장점

| 항목 | 내용 |
|------|------|
| Cold Start 해결 | A는 신규 유저지만, B의 이웃을 통해 확장 추천 가능 |
| 정밀도 향상 | 유사도 + 이웃 기반 협업 추천 결합 |
| 연결 기반 확장성 | GNN으로 2~3단계 이웃까지 확장 추천 가능 |
| 피드백 반영 | 매칭 성공/실패 이력 기반으로 가중치 조절 가능 |

---
