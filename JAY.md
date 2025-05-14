# 매칭 메커니즘 요약

## 요약

- **거리 기반 스와이프 매칭**  
  Tinder, Badoo/Mamba, Tantan, Plenty of Fish 등은 사용자의 위치·활동성을 1차 필터로 활용하고, 서로 스와이프(또는 ‘좋아요’)가 일치해야 매칭이 완성됩니다. :contentReference[oaicite:0]{index=0}
- **설문/호환성 기반 매칭**  
  OkCupid와 eharmony는 프로필 설문/심리 테스트 결과로 호환성 점수를 계산해 매칭합니다. :contentReference[oaicite:1]{index=1}
- **실제 교차 기반 매칭**  
  Happn은 사용자 간 물리적 궤적 교차(250m 이내) 정보를 기반으로 매칭을 제안합니다. :contentReference[oaicite:2]{index=2}
- **Gale–Shapley 프로포즈-앤-리젝트**  
  Hinge는 자체 “Most Compatible” 기능에 안정 결혼 알고리즘(Gale–Shapley)을 응용합니다. :contentReference[oaicite:3]{index=3}
- **실시간 스트리밍·커뮤니티 매칭**  
  Tango Live 등은 라이브 스트림·그룹 구성 기능을 통해 사용자 참여도 및 관심사 기반으로 연결합니다. :contentReference[oaicite:4]{index=4}

---

## 1. 거리 기반 스와이프 매칭

| 앱                  | 매칭 방식 요약                                                                 |
|---------------------|-------------------------------------------------------------------------------|
| **Tinder**          | 사용자 활동성과 최근 접속 시각을 최우선으로, 위치·성별·연령 필터 적용 후 서로 우측 스와이프 시 매칭 :contentReference[oaicite:5]{index=5} |
| **Badoo / Mamba**   | 성별·나이·위치·관심사 등 기본 필터링 후 인기도 순으로 프로필 노출                                       |
| **Plenty of Fish**  | 최근 활동 여부와 명시적·암묵적 선호도 결합, ‘Meet Me’ 스와이프 후 매칭                                    |
| **Tantan**          | Tinder과 유사한 스와이프 매칭, AI 학습을 통해 추천 정확도 향상 중                                         |

---

## 2. 설문·호환성 기반 매칭

| 앱            | 매칭 방식 요약                                                           |
|---------------|-------------------------------------------------------------------------|
| **OkCupid**   | 사용자의 설문 답변 일치도를 가중치와 함께 계산해 ‘Match %’ 산출 :contentReference[oaicite:6]{index=6} |
| **eharmony**  | 70여 개 심층 설문을 통해 심리학적 호환성 지표 점수화 :contentReference[oaicite:7]{index=7}        |

---

## 3. 실제 교차 기반 매칭

| 앱      | 매칭 방식 요약                                                            |
|---------|----------------------------------------------------------------------------|
| **Happn** | 하루 동안 250m 이내에서 궤적이 교차된 사용자끼리 피드에 노출 :contentReference[oaicite:8]{index=8} |

---

## 4. Gale–Shapley 기반 프로포즈-앤-리젝트

| 앱      | 매칭 방식 요약                                                      |
|---------|--------------------------------------------------------------------|
| **Hinge** | ‘Most Compatible’ 기능에 Gale–Shapley 알고리즘 활용 :contentReference[oaicite:9]{index=9} |

---

## 5. 실시간 스트리밍·커뮤니티 매칭

| 앱             | 매칭 방식 요약                                                        |
|----------------|-----------------------------------------------------------------------|
| **Tango Live** | 라이브 스트리밍·1:1·그룹 채팅 참여도를 기반으로 추천 :contentReference[oaicite:10]{index=10} |

---

# 시스템 아키텍처 제안

```mermaid
flowchart LR
  A[API Gateway] --> B[User Service]
  A --> C[Geo & Activity Service]
  A --> D[Matching Engine]
  D --> E[Recommendation Service]
  E --> F[Notification Service]
  D --> G[Messaging Service]
  H[Analytics & ML] --> D
  I[Cache & Search] --> D
  I --> B
  J[Monitoring & Logging] --> A
  J --> D
```
# 매칭·추천 시스템 AI 기법 정리

> 매칭 및 추천 시스템에 널리 사용되는 주요 AI 기술 7가지 분류별 상세 설명

---

## 목차

1. [협업 필터링 (Collaborative Filtering)](#1-협업-필터링-collaborative-filtering)  
2. [콘텐츠 기반 필터링 (Content-Based Filtering)](#2-콘텐츠-기반-필터링-content-based-filtering)  
3. [하이브리드 & 앙상블 (Hybrid & Ensemble)](#3-하이브리드--앙상블-hybrid--ensemble)  
4. [그래프 기반 기법 (Graph-Based Methods)](#4-그래프-기반-기법-graph-based-methods)  
5. [시퀀스 & 세션 기반 추천 (Sequential & Session-Based)](#5-시퀀스--세션-기반-추천-sequential--session-based)  
6. [강화학습 & 밴딧 (Reinforcement Learning & Bandits)](#6-강화학습--밴딧-reinforcement-learning--bandits)  
7. [LLM·생성형 AI (LLM & Generative AI)](#7-llmㆍ생성형-ai-llm--generative-ai)  

---

## 1. 협업 필터링 (Collaborative Filtering)

### 1.1 Matrix Factorization (MF)
- **개념**: 사용자–아이템 평점 행렬을 저차원 잠재공간으로 분해  
- **대표 기법**: SVD, Alternating Least Squares(ALS)  
- **장점**:  
  - 잡음 제거 효과  
  - 대규모 암묵/명시적 피드백 학습에 최적화  

### 1.2 Neural Collaborative Filtering (NCF)
- **구성**:  
  1. GMF(Generic MF)  
  2. MLP(Multi-Layer Perceptron)  
- **특징**:  
  - 선형 MF 한계 극복  
  - 비선형 상호작용 학습  

### 1.3 Implicit Feedback MF
- **암묵적 피드백**: 클릭·뷰·스와이프 등  
- **기법**: Spark ML의 ALS(Implicit ALS)  
- **특징**:  
  - 명시적 평점 없이도 높은 성능  
  - 대규모 로그에 확장성 우수  

---

## 2. 콘텐츠 기반 필터링 (Content-Based Filtering)

### 2.1 TF-IDF / BM25
- **원리**: 단어 빈도(TF) × 역문헌빈도(IDF)  
- **BM25**: 길이 보정 및 포화 효과 적용

### 2.2 Sentence-Transformer (SBERT)
- **구성**: Siamese BERT 구조  
- **용도**: 문장／프로필 유사도 계산  
- **장점**: 의미 기반 추천 가능

### 2.3 Vision-Transformer / CNN
- **용도**: 이미지 임베딩 추출  
- **검색**: Faiss 등 유사도 검색 라이브러리 활용

---

## 3. 하이브리드 & 앙상블 (Hybrid & Ensemble)

### 3.1 Factorization Machines (FM)
- **원리**: 고차원 희소 피처 간 이차 상호작용 모델링  
- **응용**: 추천, 분류, 회귀

### 3.2 LightGBM / XGBoost
- **구성**: MF 점수 + 전통 피처(연령·거리 등)  
- **용도**: 순위 학습, 랭킹 모델

### 3.3 Wide & Deep
- **구성**:  
  - **Wide**: 선형 기억(메모리제이션)  
  - **Deep**: 비선형 일반화  
- **사례**: Google Play 앱 추천

---

## 4. 그래프 기반 기법 (Graph-Based Methods)

### 4.1 Graph Neural Networks (GNN)
- **원리**: 사용자–아이템 이분 그래프 이웃 집계  
- **사례**: LightGCN

### 4.2 Knowledge Graph Embedding
- **모델**: TransE, RotatE  
- **용도**: 관심사·속성·관계 임베딩

---

## 5. 시퀀스 & 세션 기반 추천 (Sequential & Session-Based)

### 5.1 Transformer 기반 (SASRec, BERT4Rec)
- **SASRec**: Self-Attention으로 핵심 아이템 선택  
- **BERT4Rec**: 마스킹 학습, 양방향 컨텍스트 활용

### 5.2 RNN / CNN 계열 (GRU4Rec, NextItNet)
- **GRU4Rec**: 세션별 RNN 추천  
- **NextItNet**: Dilated CNN + Residual 블록

---

## 6. 강화학습 & 밴딧 (Reinforcement Learning & Bandits)

### 6.1 Multi-Armed Bandit
- **알고리즘**: ε-greedy, UCB  
- **용도**: 실시간 탐색-활용 균형

### 6.2 Deep RL
- **모델**: DQN, DDPG  
- **목표**: 장기적 사용자 만족도(LTV) 최적화

---

## 7. LLM·생성형 AI (LLM & Generative AI)

### 7.1 Prompt 기반 추천
- **원리**: 프로필·컨텍스트 → 자연어 질문  
- **장점**:  
  - 설명 가능성(투명성)  
  - 피처 엔지니어링 최소화

### 7.2 RAG (Retrieval-Augmented Generation)
- **구성**:  
  1. 문서/DB 검색  
  2. LLM 입력 + 강화된 컨텍스트  
- **활용**: K-RagRec, RALLRec+ 등 하이브리드 추천

---

> **구현 단계 예시**  
> 1. 후보 생성 (CF, 콘텐츠, 시퀀스 등)  
> 2. 랭킹(ML·앙상블·밴딧)  
> 3. 실시간 재학습 & A/B 테스트

```mermaid
flowchart LR
  A[API Gateway] --> B[User Service]
  A --> C[Geo & Activity]
  A --> D[Matching Engine]
  D --> E[Recommendation]
  E --> F[Notification]
  D --> G[Messaging]
  H[Analytics & ML] --> D
  I[Cache & Search] --> D
  J[Monitoring] --> A
  J --> D

