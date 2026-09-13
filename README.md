# AIHT (AI 맞춤형 헬스케어 플랫폼)
> **Spring Boot 기반 AI 맞춤형 건강 관리 및 운동 추천 플랫폼 (Capstone Project)** <br/>
> 사용자의 신체 데이터를 분석하여 최적의 식단과 요일별 운동 루틴을 추천하고, <br/>
> AI 트레이너와 실시간 상담, 게시판 기능이 가능한 웹 서비스입니다.

## 🗓 프로젝트 개요
- **진행 기간:** 2025.04 ~ 2025.10
- **개발 인원:** 백엔드 개발자 2명
- **담당 역할:** 백엔드 아키텍처 및 DB 공동 설계/개발, 사용자 맞춤형 데이터 시각화 및 UI 연동

## 🛠 기술 스택 (Tech Stack)
### Backend & View (Core)
<img src="https://img.shields.io/badge/java-007396?style=for-the-badge&logo=java&logoColor=white"> <img src="https://img.shields.io/badge/spring boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"> <img src="https://img.shields.io/badge/database-4479A1?style=for-the-badge&logo=mysql&logoColor=white"> <img src="https://img.shields.io/badge/Thymeleaf-005F0F?style=for-the-badge&logo=Thymeleaf&logoColor=white">

### Frontend
<img src="https://img.shields.io/badge/javascript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"> <img src="https://img.shields.io/badge/html5-E34F26?style=for-the-badge&logo=html5&logoColor=white"> <img src="https://img.shields.io/badge/css3-1572B6?style=for-the-badge&logo=css3&logoColor=white">

### Open API
`Kakao Login` `Naver Login` `ChatGPT API` `ExerciseDB`

## 🚀 핵심 기능 (Core Features)
1. **OAuth 2.0 소셜 로그인 및 인증**
   - 카카오/네이버 소셜 로그인 연동 및 DB 정보와 대조하여 자동 회원가입 분기 처리
2. **AI 맞춤형 식단 및 요일별 운동 추천**
   - 인바디 데이터 기반 AI 분석 및 요일별 맞춤형 운동 루틴 제공
   - '오늘의 운동' 체크박스 UI를 통한 직관적인 수행 여부 기록 및 DB 저장 (`workout_log` 테이블 연동)
3. **실시간 AI 트레이너 상담 (GPT API 연동)**
   - ChatGPT API와 운동 데이터 API를 연동하여 사용자의 질문 의도를 파악하고 자연어로 답변 제공
4. **커뮤니티 및 인바디 데이터 시각화**
   - 자유게시판 CRUD, 키워드 검색 및 게시글 추천 기능
   - 사용자의 인바디(체지방률, 골격근량 등) 변화 추이를 동적 그래프로 시각화 지원

## 🧩 개발 전략 및 데이터베이스 설계
- **Spring MVC 기반 아키텍처:** 화면 단(View)과 비즈니스 로직(Server)을 명확히 분리하는 MVC 패턴을 적용하여 유지보수성을 높였습니다. Thymeleaf를 활용한 서버 사이드 렌더링(SSR) 방식으로 화면과 데이터를 안정적으로 바인딩했습니다.
- **외부 API 연동 및 예외 처리:** ChatGPT 및 운동 데이터 Open API와 통신하는 과정에서 발생할 수 있는 응답 지연 및 예외 상황을 고려하여 로직을 설계하고, 서버의 안정성을 확보하는 데 주력했습니다.
- **데이터베이스 모델링 및 최적화:** 데이터 무결성을 위해 `member_table`, `inbody_table`, `workout_log` 등 8개의 테이블을 관계형(ERD)으로 설계했습니다. 특히 시각화 데이터를 불러올 때 발생하는 다중 쿼리 문제를 해결하기 위해, 회원 테이블을 중심으로 적절한 JOIN 구문을 활용하여 쿼리 조회 성능을 최적화했습니다.
