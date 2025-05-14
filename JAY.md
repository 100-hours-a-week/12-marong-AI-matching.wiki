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
