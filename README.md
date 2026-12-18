<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0%3AB5EAD7%2C50%3AC7CEEA%2C100%3AFFDAC1&amp;height=190&amp;section=header&amp;text=류제무%20%28Ryu%20Jemu%29&amp;fontSize=44&amp;fontColor=1E293B&amp;fontAlignY=38&amp;desc=AI%20Agent%20%C2%B7%20Backend%20%C2%B7%20Data%20Engineering%20%C2%B7%20ML&amp;descSize=17&amp;descAlignY=62" width="100%" alt="류제무 — AI Agent · Backend · Data Engineering · ML" />

**측정 조건과 데이터 정합성을 끝까지 검증하는 백엔드 · 데이터 · AI 엔지니어**

<a href="https://velog.io/@jemu_ryu/posts"><img src="https://img.shields.io/badge/Tech_Blog-20C997?style=for-the-badge&amp;logo=velog&amp;logoColor=white" alt="Tech Blog" /></a>
<a href="mailto:decemryu77@gmail.com"><img src="https://img.shields.io/badge/Email-334155?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="Email" /></a>
</div>

---

## 👋 소개

- **학력**: 한양대학교 ERICA 컴퓨터학부 주전공 · 융합보안학과 제2전공 (`2023.03 – 2027.02 졸업예정`, 평점 `4.18 / 4.5`)
- **연구**: 한양대학교 ERICA ICI Lab 학부연구생 (`2025.03 – 2026.06`, 무선통신 강화학습 동적 과금 및 LLM 시계열 최적화)
- **자격**: 정보처리기사 · SQLD · ADsP · AWS Certified Cloud Practitioner · Azure AI Fundamentals
- **도메인별 주력 기술**
  - **AI · ML**: `LangGraph` · `PyTorch` · `ChromaDB / pgvector`
  - **Backend**: `FastAPI` · `Spring Boot` · `PostgreSQL`
  - **Data · Infra**: `Kafka` · `ClickHouse` · `Airflow`

---

## 📑 논문 및 학술 성과 (최신순)

- **ICEIC 2027 국제학술대회 논문 채택** (`2026.11`, **제1저자** · 논문번호 `1571381741`, `2027.01` 발표 예정 · 학회 논문집 수록 트랙)
  - **논문명**: *MAP: An AI Travel and Mobility Service Supporting User-Driven Itinerary Revision*
  - **핵심 내용**: 기상·장소·경로 외부 API 통합 환경에서 사용자 고정 장소 보존과 부분 재탐색(HITL)을 지원하는 LangGraph 기반 일정 수정 아키텍처 제안 ([연계 조직 `we-meet-trip`](https://github.com/we-meet-trip))
- **IEEE Transactions on Artificial Intelligence 서베이 공저** (`2026.08` 재투고 심사 중 · `2026.11` 프리프린트 [arXiv:2611.19876](https://arxiv.org/abs/2611.19876) · **7인 중 제4저자**)
  - **논문명**: *Large Language Model-based Optimization for Wireless Communication: A Survey*
  - **핵심 내용**: 무선통신 최적화를 위한 LLM 활용 체계 분류 서베이 · 밀리미터파(mmWave) 빔 예측 절(`Section III.E`) 집필, 예측 품질·추론 GPU 메모리 비교 사례(`Figure 7`) 및 참고문헌 114건 검증 참여 ([선행 연구 코드](https://github.com/Ryu-Jemu/gpt2-beam-prediction))
- **ASK 2026 학부생논문경진대회 은상** (`2026.05`, 한국정보처리학회 · **제1저자 구두발표** · [논문 원문 `KIPS_C2026A0229`](https://ask.kips.or.kr/file/downloadSoConfManuscript/abs/KIPS_C2026A0229F))
  - **논문명**: *강화학습 기반 5G 네트워크 슬라이싱의 Three-Part Tariff 동적 가격 최적화*
  - **핵심 내용**: URLLC·eMBB 가입자 이탈과 QoS를 고려한 연속 가격 결정 MDP 정식화 및 이탈 배수(`m=1` vs `m=3`) 조건별 `PPO`·`SAC`·`TD3`·고정 정책 비교, 이후 내생 QoS·SLA 제약 CMDP(`PPO-Lagrangian`)로 학술지(KTCCS) 확장 ([연구 저장소](https://github.com/Ryu-Jemu/ask2026-network-pricing))
- **2025 한양대학교 SW·ICT·AI 종합학술대회 최우수상** (`2025.12`, 총장상 · 6인 팀 Dartoo)
  - **발표명**: *Dart OpenAPI를 이용한 개인 투자자 대상 금융 비서 시스템 디자인*
  - **핵심 내용**: 전자공시 원문 자동 수집·다중 인코딩 정규화, 구조화 JSON 3줄 요약 검증 및 관심 기업 알림 파이프라인 설계 ([선행 통합 PoC](https://github.com/Ryu-Jemu/dartoo-ingestion-poc))
- **AI_TOP_100 CAMPUS 본선 진출** (`2026.04`, 카카오임팩트·브라이언임팩트 · 예선 약 3,000명 중 본선 100인 선발)

---

## 🤖 AI & Agent (최신순)

### [VOGUE · Fashion Planner](https://github.com/kg-trend) · `2026.11`
- **역할 / 형태**: 팀 프로젝트 오픈소스 공개본(`kg-trend` 5개 저장소) · 오케스트레이터 실행 상태 저장소 무결성 및 검색 가중치 검증 참여
- **핵심 스택**: `Neo4j` · `FastAPI` · `CLIP`
- **핵심 기능**
  - 패션 매거진 기사 기반 Neo4j 트렌드 지식그래프 탐색, 규칙+CLIP 과잉재고 매칭, 신상품 기획안·시장 조사 6단계 멀티서비스 오케스트레이션
- **핵심 트러블슈팅**
  - **중복 실행 및 산출물 무결성 충돌**: `workflow_store.py`에 요청 ID별 파일 잠금·입력 해시 충돌 거부·Content-addressed Blob 원자적 교체(SHA256 검증) 및 `BEGIN IMMEDIATE` 기반 추가 전용(Append-only) 의사결정 기록 구현

### [lgcns-idealens-rag](https://github.com/Ryu-Jemu/lgcns-idealens-rag) · `2026.11`
- **역할 / 형태**: LG CNS AI 캠프 1팀 · 근거 대조 파이프라인 및 목표 기반 PR 분석 에이전트 구현
- **핵심 스택**: `FastAPI` · `ChromaDB` · `LangGraph`
- **핵심 기능**
  - KIPRIS 특허 청구항·네이버 뉴스·DART 공시 하이브리드(ChromaDB + BM25) 검색 및 근거 ID 검증 기반 사업성 검토 보고서 생성
  - PR 변경 파일·라인·식별자 실대조 리뷰 및 병합 후 Notion 블록 자동 변환 적재
- **핵심 트러블슈팅**
  - **PR 리뷰 환각 인용 및 스키마 버전 불일치**: 실제 변경 파일 밖 인용 제외 경로와 코드 앵커 미확인 참고 표시 경로를 분리하고, 구버전 특허 근거 필드 하위 호환 파서 적용

### [lgcns-glove-rag](https://github.com/Ryu-Jemu/lgcns-glove-rag) · `2026.09`
- **역할 / 형태**: LG CNS AI 캠프 미니프로젝트 · 규칙집 수집·하이브리드 검색·인용 검증·SSE 스트리밍 및 화면 배포 담당
- **핵심 스택**: `FastAPI` · `pgvector` · `BM25`
- **핵심 기능**
  - KBO 규칙집 PDF 청킹 및 조항 번호 매칭 + Kiwi 형태소 `BM25` + `pgvector` 벡터 검색의 RRF 순위 통합
  - 질문 유형(규칙 해석 vs 구단·일정 외부 도구) 분류 및 근거 출처 배지 SSE 실시간 스트리밍
- **핵심 트러블슈팅**
  - **단일 벡터 검색의 조항 누락 및 범위 밖 응답 혼선**: 전문 야구 용어·조항 번호 질의를 RRF 하이브리드 검색으로 보완하고 응답 스키마에 출처 유형(규칙집/도구/자료 부족) 강제

### [factcheck-examiner-agent](https://github.com/Ryu-Jemu/factcheck-examiner-agent) · `2026.06`
- **역할 / 형태**: 클라우드AI프로그래밍 기말 개인 프로젝트
- **핵심 스택**: `LangGraph` · `ChromaDB` · `FastAPI`
- **핵심 기능**
  - 텍스트·SNS 이미지 주장 추출 → 반박/지지 양측 전속 리서처 RAG(번들 데모 코퍼스 32건·기법 4종) → 검사·변호 3턴 적대 토론 → 판사 재검색 루프 및 반론 카드 생성
- **핵심 트러블슈팅**
  - **가짜 인용 제거 후 단정 판정 잔존 및 재검색 무한 루프**: 비존재 인용 ID 제거로 근거가 0건이 된 단정 판정을 `INSUFFICIENT`(신뢰도 상한 `0.5`)로 자동 강등하고, 재검색 신규 증거 0건 시 즉시 합성 노드로 종료 단락(오프라인 테스트 22건 통과)

<details>
<summary><b>선행 AI 시제품 더보기 (2026.04 – 2024.11)</b></summary>

#### [travel-agent-poc](https://github.com/Ryu-Jemu/travel-agent-poc) · `2026.04` (개인)
- **핵심 스택**: `FastAPI` · `LangGraph` · `Gemini`
- **핵심 기능**: M.A.P 본 서비스 선행 검증용 9노드 여행 추천 상태 그래프 및 상위 단계 입출력 계약 감사(`audit`) 노드
- **핵심 트러블슈팅**: 무키 환경 지연 초기화(오프라인 통합 테스트 6건 통과) 및 Gemini 리스트 블록 응답 정규화 파서 적용

#### [wemeet-wealthy-chatbot](https://github.com/Ryu-Jemu/wemeet-wealthy-chatbot) · `2024.11` (일리소프트 WE-Meet 산학 인턴십 연계 · 챗봇 시제품 담당)
- **핵심 스택**: `Python` · `OpenAI API`
- **핵심 기능**: 사회초년생 금융 용어·복리 의사결정 보조 대화 루프 및 상담 웹 UI 프로토타입
- **핵심 트러블슈팅**: 동일 금융 질의 반복 호출 실험으로 범용 LLM 단독 구조의 답변 편차·최신 약관 정합성 한계를 규명하고 환경변수 기반 키 분리 적용

</details>

---

## ⚙️ Backend & Service (최신순)

### [짠드라이브 · ZZAN DRIVE](https://github.com/ZZAN-DRIVE/zzan-drive-pleos) · `2026.11`
- **역할 / 형태**: 현대자동차그룹 차량용 앱 개발 공모전 4인 팀 메인 개발 (`ZZAN-DRIVE` 조직 공개)
- **핵심 스택**: `Kotlin` · `Android Automotive`
- **핵심 기능**
  - Pleos Connect 차량 센서 데이터 기반 주유·충전소 우회 연료비·통행료·시간 가치 통합 총지출 비교 및 캐릭터 음성 안내·절약액 성장 시스템
- **핵심 트러블슈팅**
  - **에뮬레이터 마이크 미입력 및 시연·실차 데이터 혼선**: Virtual Console 실차 연동 모드와 무조작 시연 모드를 분리하고 음성 응답 5초 대기 후 터치 폴백과 `adb` 기반 시나리오 E2E 자동 검증 스크립트(`bootstrap.sh --e2e`) 구축

### [codex-hackathon-ttagong](https://github.com/Ryu-Jemu/codex-hackathon-ttagong) · `2026.11`
- **역할 / 형태**: Codex Community Hackathon Seoul 출품작 (2시간 30분 빌드)
- **핵심 스택**: `React` · `TypeScript` · `Vite`
- **핵심 기능**
  - 16개 시·도 행정경계 기반 최근 7일 친절 포인트 인구 10만 명당 환산 온기지도, 로컬 Codex CLI 게시 심사 브리지, 커스텀 LP 선곡 편집기
- **핵심 트러블슈팅**
  - **수도권 절대 건수 쏠림 및 병렬 작업 충돌**: 주민등록 인구통계 환산 지표와 타일 무결성 검증기로 지역 편향을 보정하고, Git worktree 격리로 공개 정적 모드와 로컬 심사 모드를 무충돌 통합

### [grok-buildday-kokbot](https://github.com/Ryu-Jemu/grok-buildday-kokbot) · `2026.11`
- **역할 / 형태**: Grok Bot Seoul Build Day 09팀 출품작 정제 공개본
- **핵심 스택**: `JavaScript` · `WebGL` · `Python`
- **핵심 기능**
  - 강의 자막 타임스탬프 실시간 질문 태깅(`콕`), 출력 예측 선행형 WebGL 논리회로 실험실, 로컬 통합 학습 대시보드
- **핵심 트러블슈팅**
  - **WebGL 컨텍스트 미지원 환경 대응**: SVG 기반 논리회로 폴백 렌더러와 외부 패키지·API 키 의존 없는 표준 Python 정적 데모 서버 구성

### [M.A.P · 사용자 주도 AI 여행 일정 플랫폼](https://github.com/we-meet-trip) · `2026.03 – 2026.11`
- **역할 / 형태**: 5인 팀 기획·아키텍처·백엔드·에이전트·CI/CD·배포 실무 리드 (`we-meet-trip` 7개 MSA 공개 저장소 · `2026.09` iOS App Store 공개 이력)
- **연계 논문**: **ICEIC 2027 국제학술대회 제1저자 채택** (*MAP: An AI Travel and Mobility Service Supporting User-Driven Itinerary Revision*, `#1571381741`)
- **핵심 스택**: `Spring Boot` · `FastAPI` · `PostGIS`
- **핵심 기능**
  - TourAPI·기상청·카카오·OSRM 공간 게이트웨이(`Hub`), 규칙·2-opt 경로 최적화와 LLM 설명을 분리한 14노드 추천(`Agent`), 인증·동의·일정 BFF(`User`), Flutter 앱 통합
- **핵심 트러블슈팅**
  - **시간 예산 축소 시 사용자 고정 장소 탈락 및 비동기 상태 역전**: 고정 장소 보존 회귀 패치(Agent CI `403건` 통과)와 완료 이벤트 선도착 경합 방어 최종 상태 우선 규칙 적용
  - **교체 배포 실패 시 정상 서비스 동반 중단 및 DB 과권한**: 실패 시 기존 컨테이너 복귀·프로브 검증 스크립트 보완(시험 배포 25분·6종 `2,370회` 프로브 실패 `0건`) 및 서비스별 최소 권한 DB 역할·마이그레이션 임시 잡 분리

### [starindex-sky-etl](https://github.com/Ryu-Jemu/starindex-sky-etl) · `2026.10`
- **역할 / 형태**: 개인 프로젝트
- **핵심 스택**: `Spring Boot` · `SwiftUI` · `PostgreSQL`
- **핵심 기능**
  - 기상청·천문연·VIIRS 야간광 수집 Spring Batch 예약 ETL 6종(Neon PostgreSQL 18 · S3 호환 공개 팩 발행) 및 기기 내 C 천문 엔진 기반 무서버 스카이뷰
- **핵심 트러블슈팅**
  - **해외 러너 공공데이터 IP 차단 무음 성공 및 암야 지수 경계 오차**: 연결 실패 시 종료 코드 `75` 반환으로 새 러너 최대 3회 재시도·조기 중단을 적용하고, 온전한 암야 1시간 필터·단일 반올림(ADR-019)으로 지수 일관성 확보

### [Dartoo · 전자공시 AI 금융 비서](https://github.com/team-dartoo) & [dartoo-ingestion-poc](https://github.com/Ryu-Jemu/dartoo-ingestion-poc) · `2025.07 – 2026.07`
- **역할 / 형태**: 6인 팀 내 백엔드 4서비스(수집·공시·요약·알림) 구현·안정화 및 Spring 사용자 알림 API 확장
- **연계 학술 성과**: **2025 한양대학교 SW·ICT·AI 종합학술대회 최우수상(총장상)** (*Dart OpenAPI를 이용한 개인 투자자 대상 금융 비서 시스템 디자인*)
- **핵심 스택**: `FastAPI` · `Spring Boot` · `RabbitMQ`
- **핵심 기능**
  - DART 공시 폴링·다중 인코딩(`cp949`/`euc-kr`/`utf-8`) 정규화·MinIO 적재, JSON 스키마 검증 3줄 요약 및 Spring 사용자 북마크 연동 Bulk 알림 파이프라인
- **핵심 트러블슈팅**
  - **DART `014`(파일 미준비) 영구 실패 오분류 및 브로커 지연 기동**: Redis ZSET·Hash 기반 단계별 지연 재조회(`5분·30분·5시간`, 성공 후 제거·일일 쿼터 공유)와 RabbitMQ 지수 백오프 지연 재연결·DLQ 중복 방지 적용

### [unity-ar-drawing](https://github.com/Ryu-Jemu/unity-ar-drawing) · `2026.06`
- **역할 / 형태**: 개인 기술 검증 시제품
- **핵심 스택**: `Unity 6` · `AR Foundation` · `MediaPipe`
- **핵심 기능**
  - XR Simulation 평면·고정 깊이 투영 및 스트로크별 `ARAnchor` 공간 고정과 macOS 웹캠 검지·엄지 핀치 드로잉 분리 검증
- **핵심 트러블슈팅**
  - **Unity `6000.1+` uGUI 충돌 및 단안 깊이 모호성**: `6000.0 LTS` 고정·`HandSpike` 프로젝트 격리·`inputsystem` 매니페스트 명시로 컴파일 충돌을 해결하고 SLAM 추적과 실카메라 손 인식을 독립 경로로 검증

### [oauth-jwt-poc](https://github.com/Ryu-Jemu/oauth-jwt-poc) · `2026.04`
- **역할 / 형태**: 개인 인증 서버 선행 검증
- **핵심 스택**: `Spring Boot` · `PostgreSQL` · `JWT`
- **핵심 기능**
  - Google ID 토큰 공개키·`aud` 검증, 소셜 계정 Upsert, 자체 Access/Refresh JWT 발급 및 Flyway 스키마 관리
- **핵심 트러블슈팅**
  - **Base64URL 패딩 비트로 인한 위조 토큰 테스트 위양성**: 서명 끝자리 문자 변경 시 하위 패딩 비트가 무시되어 동일 바이트로 통과하던 원인을 규명하고 중간 바이트 변조로 교정(테스트 12건 통과)

<details>
<summary><b>초기 웹 · 협업 · 객체지향 프로젝트 더보기 (2025.06 – 2023.12)</b></summary>

#### [f1-guide-kiosk](https://github.com/Ryu-Jemu/f1-guide-kiosk) · `2025.06` (개인)
- **핵심 스택**: `JavaScript` · `HTML/CSS` · `p5.js`
- **핵심 기능**: 1080×1920 세로형 F1 팀·차량 기술 오버레이·규정 슬라이드 탐색 UI(`ranking.html`은 레이아웃 안내 틀까지 구현)
- **핵심 트러블슈팅**: 수동 화살표 조작 시 자동 슬라이드 인터벌과 50초 무입력 랜딩 복귀 타이머를 동시 리셋해 이중 전환 방지

#### [navi-migrant-web](https://github.com/Ryu-Jemu/navi-migrant-web) · `2025.05` (6인 팀 내 프론트엔드 단독 구현)
- **핵심 스택**: `React` · `JavaScript`
- **핵심 기능**: 국내 체류 이주민용 비자 체크리스트·캘린더·커뮤니티·채팅 12개 모바일 웹 화면 및 4종 API 모듈 구성
- **핵심 트러블슈팅**: 팀 백엔드 API 완성 전 MSW(`mockServiceWorker`) 및 로컬 저장소 폴백 분리로 독립 화면 흐름 검증

#### [arcade-shooter-java](https://github.com/Ryu-Jemu/arcade-shooter-java) · `2024.12` (과목 합동 프로젝트 · Clove 팀 점수·기동 담당, 학습·열람 전용)
- **핵심 스택**: `Java` · `JUnit` · `Gradle`
- **핵심 기능**: `ScoreManager` 누적 점수·보너스 연동, 누적 이동거리 HUD, 방향키 더블탭 순간이동·쿨다운 게이지 및 합성 에셋 생성기
- **핵심 트러블슈팅**: 반대 방향키 동시 입력 시 더블탭 오작동과 순간이동 좌표 Setter 위치 미갱신 오류를 수정하고 `(30, 40) → 거리 50` 등 JUnit 테스트 32건 검증

#### [java-mvc-blackjack](https://github.com/Ryu-Jemu/java-mvc-blackjack) · `2023.12` (2인 팀)
- **핵심 스택**: `Java`
- **핵심 기능**: `Card`·`CardDeck`·`Dealer`·`Gamer`·`Player`·`Rule` 등 8개 클래스 책임 분리 기반 블랙잭 도메인 구현
- **핵심 트러블슈팅**: 카드 추출 즉시 덱 원소 제거로 중복 지급을 차단하고 딜러 16 이하 드로우·버스트 판정 규칙 캡슐화

</details>

---

## 📡 Data Engineering & Infra (최신순)

### [aitop100-kakao-gateway](https://github.com/Ryu-Jemu/aitop100-kakao-gateway) · `2026.10`
- **역할 / 형태**: AI_TOP_100 [2026] 예선 개인 인프라·게이트웨이 공개 정제본
- **핵심 스택**: `Python` · `WebSocket` · `GCP`
- **핵심 기능**
  - 카카오 봇 아웃바운드 WebSocket 상주 데몬, 인바운드 무개방(SSH 전용) GCP `e2-micro` 최소권한 서비스 계정 격리, Gemini `403` → Vertex AI 자동 폴백
- **핵심 트러블슈팅**
  - **세션 순단(`1001`) 및 Vertex 리전 `404`**: 하트비트 타임아웃 감시 후 지수 백오프 `RESUME` 복구를 구현하고, `us-central1` 모델 `404` 실측 후 `global` 엔드포인트 전환 및 `sha256` 검증 무중단 배포 적용

### [search-log-pipeline](https://github.com/Ryu-Jemu/search-log-pipeline) · `2026.10`
- **역할 / 형태**: 개인 프로젝트 (실험 조건·장애 지점·검증 설계 주도)
- **핵심 스택**: `Kafka` · `ClickHouse` · `Airflow`
- **핵심 기능**
  - MS MARCO ORCAS 클릭 로그 재생·검증 수집·DLQ 분리, Airflow 워터마크 시간별 확정 지표(`+1분 잠정 → +15분 확정 → +60분 재집계`), 보류 시드 SQL 어뷰징 탐지 및 Prometheus·Grafana 경보
- **핵심 트러블슈팅**
  - **단건 INSERT 병목 해소**: 2 vCPU·초당 `5,000건` 유입 기준 단건 처리량 `98 events/s`(고정 비용 `8.5ms`) 진단 → `50,000건 / 200ms` 배치 전환으로 **`4,961 events/s`(p95 `244ms`)** 개선
  - **크래시 중복 적재 제거**: 무작위 종료의 중복 `0건` 착시를 적재 직후 지정 장애 주입 12회(중복 `62,984건`)로 규명 → 데이터·파티션 오프셋 동시 INSERT 및 `max(offset)+1` 재개로 **15회 장애(`709,950건`) 유실·중복 `0건`** 달성

### [job-platform-pipeline](https://github.com/Ryu-Jemu/job-platform-pipeline) · `2026.10`
- **역할 / 형태**: 개인 프로젝트
- **핵심 스택**: `Airflow` · `PostgreSQL` · `Python`
- **핵심 기능**
  - 4개 채용 플랫폼 호스트별 속도 제한·백오프 수집 DAG, 기업명 정규화·`pg_trgm` 제목 유사도 기반 중복 공고 통합(`4,964 → 4,571건`, 원천 링크 보존) 및 정적 웹 탐색기 자동 생성
- **핵심 트러블슈팅**
  - **중첩 JSON 학력 필드 파싱 오류 및 재적재 멱등성**: 원본·정제 테이블 분리 구조로 다형성 파서 수정 후 재수집 없이 원본 전량을 재처리하고, Upsert 키 기준 재실행 시 7개 테이블 행 증가 `0건` 검증

### [arm64-linux-labs](https://github.com/Ryu-Jemu/arm64-linux-labs) · `2026.06`
- **역할 / 형태**: 운영체제론 개인 커널 실습 및 팀 프로젝트(팀장)
- **핵심 스택**: `C` · `Linux Kernel` · `pthread`
- **핵심 기능**
  - 커널 연결리스트 동적 할당·안전 삭제 모듈, `init_task` 프로세스 트리 DFS 순회 커널 모듈, POSIX 세마포어·단일 `mutex` Sleeping TA 동기화
- **핵심 트러블슈팅**
  - **데드락 차단 및 ARM64 ABI 이식**: `mutex` 해제 후 `sem_wait` 호출 분리로 순환 대기를 원천 차단하고, Linux `6.10` aarch64 부팅 드라이버(NVMe/VMXNET3) 내장화 및 x86 `ORIG_RAX` → ARM64 `GETREGSET`(`NT_PRSTATUS`) `ptrace` 레지스터 이식 수행

---

## 🧠 ML & Deep Learning (최신순)

### [ask2026-network-pricing](https://github.com/Ryu-Jemu/ask2026-network-pricing) · `2026.01 – 2026.07`
- **역할 / 형태**: 제1저자 연구 기획·환경 정식화·실험·논문 작성
- **연계 논문**: **ASK 2026 은상** (*강화학습 기반 5G 네트워크 슬라이싱의 Three-Part Tariff 동적 가격 최적화*, `KIPS_C2026A0229`) 및 **KTCCS 투고 확장 연구** (내생 QoS · CMDP)
- **핵심 스택**: `PyTorch` · `Stable-Baselines3` · `Gymnasium`
- **핵심 기능**
  - 5G URLLC·eMBB 슬라이스 연속 요금 결정 MDP 및 내생 부하·SLA 위반 제약 CMDP 환경, `PPO`·`SAC`·`TD3`·`PPO-Lagrangian` vs `GP-UCB`·`Oracle MPC` 7시드 페어드 평가
- **핵심 트러블슈팅**
  - **조건별 우위 경계 규명 및 헤드리스 CI 장애 해결**: `m=3` 고이탈 조건의 `PPO` 순보상 우위(`+105.8%`, `p < 0.001`)와 `m=1` 비유의 및 `m=5` SLA 만족률 한계(`0.54`)를 함께 규명하고, 비대화형 CI에서 선택 의존성(`tqdm`·`rich`) 미설치 시 중단되던 스모크 학습을 TTY·모듈 탐색 분기로 해결

### [gpt2-beam-prediction](https://github.com/Ryu-Jemu/gpt2-beam-prediction) · `2025.10 – 2026.01`
- **역할 / 형태**: ICI Lab 학부연구생 개인 모델·전처리 구현
- **연계 논문**: **IEEE Transactions on Artificial Intelligence 서베이 공저** ([arXiv:2611.19876](https://arxiv.org/abs/2611.19876), `Section III.E` mmWave 빔 예측 집필 연계)
- **핵심 스택**: `PyTorch` · `Transformers`
- **핵심 기능**
  - DeepMIMO 과거 40시점 3채널(빔·출발각) 길이 5 패치 어텐션·어휘 프로토타입(256개) 재프로그래밍 및 동결 GPT-2 + 텍스트 프리픽스 결합(**학습 파라미터 339,338개** 제한, 미래 10시점 예측)
- **핵심 트러블슈팅**
  - **수치 안정화 및 추론 자원 경계 분석**: `NaN`/`Inf` 입력·손실 가드, Warmup + Cosine 스케줄, Gradient Clipping(`1.0`)으로 MPS 20,000 윈도 학습을 안정화하고, 학습 파라미터 축소와 동결 백본 포함 전체 추론 메모리 비용의 차이를 분리 분석

### [lora-nlp-finetuning](https://github.com/Ryu-Jemu/lora-nlp-finetuning) · `2025.12`
- **역할 / 형태**: 딥러닝 교과 개인 실습
- **핵심 스택**: `PyTorch` · `Transformers` · `PEFT`
- **핵심 기능**
  - `bert-base-uncased` GLUE CoLA 문장 분류 미세조정(시험 분할 정확도 `80.15%`) 및 `mbart-large-50` IWSLT2017 불-영 번역 Rank-8 LoRA 파인튜닝(부분집합 `BLEU 38.716`)
- **핵심 트러블슈팅**
  - **데이터 로더 버전 충돌 및 단일 GPU 메모리 한계**: `datasets==2.21.0` 고정으로 `iwslt2017` 스크립트 호환성을 복구하고 LoRA(`q_proj`·`v_proj`, `r=8`) + `fp16` + Gradient Accumulation(`4`)으로 VRAM 한도 내 학습 완주

---

## 📊 Data Analysis (최신순)

### [multiplex-cinema-dashboard](https://github.com/Ryu-Jemu/multiplex-cinema-dashboard) · `2026.02`
- **역할 / 형태**: 개인 대시보드 파이프라인 구현 (2024-2 비즈니스애널리틱스 6인 팀 입지 분석 확장)
- **핵심 스택**: `Python` · `pandas` · `Folium`
- **핵심 기능**
  - 2004~2021 박스오피스 추이, 8개 권역 소비지출·점유율 상관, 극장·역세권·쇼핑몰 공간 분포 지도 및 블로그 키워드를 단일 인라인 `dashboard.html`로 자동 조립
- **핵심 트러블슈팅**
  - **DOM 변경 취약 크롤러 및 형태소 환경 의존성 제거**: 스크래핑 수집기를 Kakao·Naver 공식 검색 API로 교체하고 JVM/KoNLPy 미설치 환경용 정규식 토크나이저 폴백 및 무키(No-API) 차트 빌드 토글 구성

### [seoul-crime-analysis](https://github.com/Ryu-Jemu/seoul-crime-analysis) · `2025.06`
- **역할 / 형태**: 4인 팀 쿠킹 내 데이터 전처리·회귀/VIF 분석 및 Folium 잔차 지도 담당
- **핵심 스택**: `Python` · `statsmodels` · `Folium`
- **핵심 기능**
  - 서울시 25개 자치구 범죄·CCTV·인구·소득·유흥주점·가로등 데이터 정규화 병합, `VIF < 5` 다중공선성 검증, `OLS`(`R² = 0.843`) vs `LassoCV`·`RidgeCV` 비교 및 GeoJSON 잔차 지도 시각화
- **핵심 트러블슈팅**
  - **이종 행정구역 표기·인코딩 통합 및 해석 경계 정립**: `cp949`·쉼표 숫자·주소 내 자치구명 추출 전처리로 25개 구 완전 병합을 달성하고, 비유의 변수(CCTV `p = 0.297`)의 인과 확대 해석 배제 및 원자료 소계 중복 스케일 영향 범위를 투명하게 기록

### [news-stock-sentiment](https://github.com/Ryu-Jemu/news-stock-sentiment) · `2024.12`
- **역할 / 형태**: 전산통계학 연계 뉴스 수집·감성 분석 파이프라인 구현
- **핵심 스택**: `Python` · `KcELECTRA` · `pandas`
- **핵심 기능**
  - 종목 키워드 기반 네이버 금융 뉴스 클렌징, `KcELECTRA` 일별 평균 감성지수 산출 및 `FinanceDataReader` 실제 종가 시계열 대조
- **핵심 트러블슈팅**
  - **휴장일 뉴스-거래일 주가 날짜 축 불일치**: 주말·공휴일 발행 기사와 영업일 종가 시계열 간 날짜 정규화 병합을 적용하고 단순 선형 가중합 규칙의 통계적 한계 명시

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0%3AB5EAD7%2C50%3AC7CEEA%2C100%3AFFDAC1&amp;height=90&amp;section=footer" width="100%" alt="" />
