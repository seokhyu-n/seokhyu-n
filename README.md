### 석현 · Seokhyun
Software Developer | Android · Backend · AI

평택대학교 스마트콘텐츠학과 — 프로젝트를 직접 만들면서 문제를 찾고 해결하는 과정에 관심이 많습니다.

---

### Tech Stack

**Languages**
`Kotlin` `Java` `C++` `Python`

**Mobile**
`Android` `CameraX` `Google Maps SDK` `ViewModel · LiveData`

**Backend / Database**
`Spring Boot` `Kafka` `FastAPI` `Node.js` `Firebase` `PostgreSQL` `MySQL`

**AI / ML**
`PyTorch` `TensorFlow Lite` `MoveNet` `OpenAI API` `Claude API`  
`RAG` `하이브리드 검색(BM25 · 벡터)` `리랭킹(bge-reranker-v2-m3)` `임베딩(KURE-v1)` `HyDE` `MCP` `LLM 평가`

**Deploy**
`Render` `Linux`

**Tools**
`Git` `GitHub` `Android Studio` `VS Code`

---

### Featured Projects

**[insurance-policy-rag](https://github.com/seokhyu-n/insurance-policy-rag)**  
보험 약관 RAG 검색 & 상담사용 멀티턴 RAG 챗봇

하이브리드 검색(BM25 + KURE-v1, RRF)에 bge 리랭커와 HyDE를 더하고, Run마다 한 가지씩 바꿔 비교하면서 검색 성능을 개선했습니다.

- 대회 리더보드 MRR@5 0.5321(공식 Baseline) → **0.9733** (Claude Opus 리랭킹 포함, Opus 없는 구조는 0.8911)
- 상담 챗봇은 멀티턴 평가셋(11개 대화, 41턴)으로 v1 → v3 개선: 상태 정확도 0.732 → 0.951, Hit@5 0.833 → 0.917

**[game-wiki-agent](https://github.com/seokhyu-n/game-wiki-agent)**  
1인 개발 게임의 위키 자동 최신화 파이프라인 & 게임 문서 검색 MCP 서버

게임 저장소의 문서와 코드에서 자료를 뽑아 위키 화면 생성과 자동 검사까지 명령 하나로 실행합니다. 한 단계라도 실패하면 중단하고, 마지막 확인과 공개는 사람이 결정합니다.

- 15단계 파이프라인, 실제 실행 84초 (화면 74장)
- 읽기 전용 MCP 서버 (도구 10개, 토큰 인증): 게임 데이터 조회, 기획 문서 의미 검색
- GitHub Actions로 게임 변경을 확인해 PR을 만들고, 실패하면 LangChain 에이전트가 원인을 진단 (이 부분의 코드는 비공개)

**[hw2-bug-triage](https://github.com/seokhyu-n/hw2-bug-triage)**  
자유 서술 버그 제보를 구조화하고 담당자에게 배정하는 LLM 트리아지 서비스

RunBuddy 앱의 한국어 제보를 추출 → 분류 → 알려진 이슈 연결 → 우선순위·완성도 채점 순서로 처리합니다. 프레임워크 없이 FastAPI와 Claude로 만들었고, 담당 개발자는 멀티턴 챗봇으로 제보를 조회하고 재분석을 요청합니다.

- 평가셋 250건에서 기법을 하나씩 끄고 3회씩 비교: Rubric을 빼면 우선순위 정확도 0.864 → 0.712
- 튜닝에 쓰지 않은 새 사례 100건의 첫 측정(3회 평균): 분류 0.987, 우선순위 0.940
- 평가 사례와 정답은 AI로 작성했고, 250건 셋은 판단이 갈리는 사례를 사람이 검토

**[SmartBulk](https://github.com/seokhyu-n/SmartBulk-app)**  
AI 기반 개인 맞춤 운동 추천 및 자세 피드백 Android 애플리케이션

Kotlin으로 개발한 Android 앱으로, TensorFlow Lite MoveNet을 이용한 온디바이스 자세 인식과 Firebase (Authentication / Realtime Database / Cloud Functions), Anthropic Claude API를 활용했습니다.

초기 수업 프로젝트에서는 자세 인식이 안정적으로 동작하지 않는 문제가 있었습니다. 처음에는 각도 임계값 문제로 판단했지만, 다시 분석해보니 카메라 프레임 회전 보정과 YUV 변환, TFLite 입력 처리 과정에 원인이 있었습니다. 이를 바탕으로 카메라/모델 추론과 운동별 판정 로직을 분리하고, 단일 임계값 대신 운동별 상태 머신 방식으로 구조를 다시 설계했습니다.

- 운동 종류별 자세 판정 로직 (10종)
- 연습 모드 / 날짜 기반 운동 계획 / 오늘의 운동 체크리스트
- Firebase Cloud Functions를 통한 AI 식단 추천 (API 키는 서버에서만 관리)

**[CVRP Road Demo](https://github.com/seokhyu-n/cvrp-road-demo)**  
차량 용량 제약이 있는 배송 경로 최적화(CVRP) 웹 데모

지도에 배송지를 입력하면 PyTorch 기반 모델(Transformer Encoder + Pointer 스타일 Decoder)이 방문 순서를 예측하고, 차량 용량 제약은 후처리 단계에서 검증하여 실제 운행 가능한 경로로 변환합니다. OSRM API로 실제 도로 기준 거리/시간을 계산하고 Leaflet으로 지도에 시각화합니다.

- FastAPI 백엔드 + PyTorch 기반 경로 예측 모델
- Kakao Local API / OpenStreetMap 지오코딩
- OSRM 실도로 라우팅, Leaflet 지도 시각화
- v1(학교 프로젝트): 초기 모델은 Baseline 대비 평균 −2.65%였지만, capacity-only repair + best-of-20 샘플링으로 평균 +7.2% 개선
- v2(2026.11): 같은 모델로 추론과 후처리를 고쳐, 실제 도로 거리가 Nearest Neighbor보다 **평균 13.3%(고객 20명) · 12.2%(50명) 짧아짐**. 참조 해 OR-Tools보다는 11.2% · 13.0% 김

**[RunBuddy](https://github.com/seokhyu-n/RunBuddy)** · 팀 프로젝트 (3명)  
실시간 러닝 트래킹 & AI 러닝 코치 Android 앱

GPS로 거리·페이스·칼로리·고도를 실시간 측정하고, 자연어로 요청하면 OpenAI가 러닝 코스를 추천해 지도에 표시합니다. AI API 연동(앱 ↔ Node.js AI 서버 ↔ OpenAI)과 러닝 중 지도 표시를 맡았습니다.

- API 키를 앱에 두지 않도록 AI 서버를 분리해 Render에 배포
- Google Maps Polyline 실시간 경로 시각화

**[BASISI](https://github.com/haakim7/Basisi)** · 팀 프로젝트 (5명)  
AI 데이터 분석 기반 베이비시터 검증·매칭 플랫폼

AI 및 메시징 처리를 맡아, 후기 등록 이벤트를 Kafka로 비동기 처리하는 파이프라인과 LLM 후기 감성 분석, 시터 활동 점수(불꽃 온도) 로직을 개발했습니다.

- Spring Boot · Kafka · LLM API(OpenAI · Gemini)

---

### Currently Learning

Backend Development · Database · Linux · Cloud · AI

---

### Certifications

- SQLD
- 리눅스마스터 2급
