# 🎓 에듀트랙 (EduTrack)

> **교사 평가 및 생활기록부(세특) 행정 업무 자동화 플랫폼**
>
> 수기 시험 채점, 전산 입력, 생활기록부 세부능력 및 특기사항(세특) 작성 등 교사의 반복적인 행정 업무를 분석해, 데이터 수집·정제부터 AI 문서 초안 생성까지 하나의 파이프라인으로 자동화한 웹·앱 통합 솔루션입니다.

## 📌 프로젝트 개요 (Project Overview)

> *본 저장소는 팀 프로젝트 종료 후 개인 포트폴리오 아카이빙 목적으로 정리한 저장소입니다.*

* **개발 기간**: 2026.03 \~ 2026.06 (4개월)

* **개발 인원**: 3명 (컴퓨터공학과 캡스톤 디자인 프로젝트)

* **핵심 목표**:

  1. 교사의 시험 채점, 전산 입력, 세특 초안 작성 등 반복 행정 업무 자동화

  2. 휘발되는 수기 평가 데이터의 클라우드 디지털 자산화

  3. 누적된 평가·개념 태그 데이터를 활용한 학생별 취약점 분석 및 AI 세특 초안 자동 생성

## 🛠 기술 스택 및 아키텍처 (Tech Stack & Architecture)

### 시스템 구성도 (System Topology)

```
[교사 웹 대시보드] (HTML/CSS/JS, Chart.js) 🌐
       │
       ▼ (REST API / 실시간 동기화)
[Firebase Cloud Firestore] (NoSQL DB) 🗄️
       ▲ (데이터 파싱 및 채점·세특 생성 요청)
       │
[Python AI 백엔드 서버] (Flask) 🐍 ─── [Vision AI / LLM 파이프라인] 🤖
       ▲
       │ (디지털 OMR 답안 제출 / 예외 상황 감지)
[학생용 모바일 앱] (Android Studio, Kotlin) 📱
```

### 업무 자동화 및 데이터 처리 흐름 (Workflow)

```mermaid
flowchart TD
    U["교사 가입 신청<br/>(Users: status=승인대기)"] --> U2["관리자 재직증명서 확인<br/>(status=활성 시 기능 허용)"]
    U2 --> A["교사 웹 대시보드<br/>종이 시험지(PDF/이미지) 업로드"]
    A --> B["Vision AI 파싱<br/>문항·정답 데이터 추출"]
    B --> C[("Firestore: Exams<br/>questions / tag")]
    D["학생 모바일 앱 (Kotlin)<br/>OMR 제출 & 화면 이탈 감지"] --> E["Python(Flask) 백엔드<br/>자동 채점 & 예외 판정"]
    E --> F[("Firestore: Submissions<br/>answers / score / is_cheated")]
    C --> G["문항 개념 태그 ↔ 정/오답 매핑"]
    F --> G
    G --> H[("Firestore: Analytics<br/>weak_concepts / ai_keywords")]
    H --> I["AI 세특 초안 & 성취 키워드 산출<br/>(교사 최종 검토 후 활용)"]
```

### 상세 기술 스택

* **Database:** Firebase Cloud Firestore (NoSQL 실시간 동기화 데이터베이스)

* **Backend & AI:** Python (Flask), Vision AI, LLM API

* **Frontend (Web):** HTML5, CSS3, JavaScript, Chart.js

* **Frontend (App):** Android Studio, Kotlin

## ✨ 핵심 구현 기능 (Key Features)

### 1. AI 기반 세특 초안 자동 생성 및 교사용 웹 대시보드 (`Frontend-Web` / `AI`)

* **AI 생활기록부(세특) 자동화:** DB에 누적된 학생별 정/오답 이력과 문항별 개념 태그 데이터를 정제·매핑해, 교사가 생활기록부 작성에 바로 검토·활용할 수 있는 AI 세특 초안 및 성취 키워드 자동 산출 기능 구현.

* **Zero-Typing 출제 시스템:** 기존 종이 시험지(PDF/이미지)를 업로드하면 Vision AI로 문항과 정답 데이터를 파싱해 별도 타이핑 없이 디지털 평가방 생성.

* **실시간 모니터링 및 시각화:** `Chart.js`를 활용해 학급별 문항 오답률 추이 및 학생별 다차원 성취도 지표(레이더 차트)를 대시보드에 실시간 시각화.

* **권한·승인 기반 접근 제어(RBAC):** 회원가입을 신청한 교사는 관리자 대시보드에서 재직증명서 확인 및 최종 승인(`활성`) 전까지 핵심 서비스 접근 제한.

### 2. 학생용 디지털 OMR 모바일 애플리케이션 (`Frontend-App`)

* **다이렉트 OMR 평가방 입장:** QR 코드 스캔 및 고유 링크 연동을 통해 별도의 복잡한 절차 없이 가상 OMR 카드 마킹 화면으로 즉시 진입.

* **부정행위 실시간 감지 알고리즘:** 응시 중 화면 이탈, 앱 백그라운드 전환, 허가되지 않은 단축키(`Alt`, `Ctrl`) 입력을 실시간 트래킹하여 자동 경고 및 2회 적발 시 강제 퇴장(0점) 처리 로직 구현.

### 3. 실시간 자동 채점 및 데이터 정제 파이프라인 (`Backend`)

* **자동 채점 및 DB 적재:** 학생이 OMR 답안을 제출하면 Python(Flask) 서버에서 정답과 교차 검증해 자동 채점하고 결과를 Firestore에 실시간 적재.

* **개념 태그 자동 매핑:** 단순 총점 합산을 넘어 문항별 단원 개념 태그(예: 방정식, 함수 등)와 정/오답 결과를 분석 데이터와 매핑하는 로직 설계.

## 🗄️ 데이터베이스 설계 (Database Architecture)

웹·앱·AI 서버 간 실시간 데이터 정합성을 유지하고, **가입 승인 절차·부정행위 예외 상황·AI 세특 생성용 정제 데이터**를 명확히 분리하기 위해 Firestore 4개 컬렉션 구조로 설계했습니다.

```
📁 Users (사용자 및 승인 관리 컬렉션)
 └─ 📄 {uid} (문서 ID)
     ├─ 🔑 role : "teacher" | "student" | "admin" (RBAC 권한 구조)
     ├─ 📧 email : 계정 이메일
     └─ ✅ status : "승인대기" | "활성" (교사 가입 승인 기준 관리)

📁 Exams (평가/시험 컬렉션: 출제 데이터)
 └─ 📄 {exam_id} (문서 ID)
     ├─ 👤 teacher_id : 출제자 UID 참조
     ├─ 📄 title : 시험지 제목
     └─ 📋 questions : [ { "num": 1, "answer": 3, "tag": "방정식" }, ... ] (배열 객체)

📁 Submissions (OMR 제출 및 예외 기록 컬렉션)
 └─ 📄 {submission_id} (문서 ID)
     ├─ 📄 exam_id : 응시한 시험 ID 참조
     ├─ 👤 student_id : 응시자 UID 참조
     ├─ 🖊️ answers : [1, 3, 2, 4, 2] (학생 마킹 답안 배열)
     ├─ 💯 score : 85 (자동 채점 총점)
     └─ ⚠️ is_cheated : false (비정상 응시 예외 플래그)

📁 Analytics (AI 세특 생성용 학습 분석 컬렉션)
 └─ 📄 {student_id} (문서 ID: UID와 동일)
     ├─ 🏷️ weak_concepts : ["함수", "확률"] (취약 개념 태그 리스트 배열)
     └─ 💡 ai_keywords : ["논리력 우수", "계산 실수"] (생기부용 성취 키워드 배열)
```

## 🔄 데이터 매핑 예시 (구조 설명용 샘플)

> *프로젝트 종료(2026.06) 이후 클라우드 서버와 데모 파일이 만료되어, 실제 데이터 흐름을 아래 스키마 예시로 갈음합니다.*

* **① 입력 데이터 결합 (`Exams` + `Submissions`)**

```json
{
  "exam_tags": [
    { "num": 1, "answer": 3, "tag": "방정식" },
    { "num": 2, "answer": 1, "tag": "함수" }
  ],
  "student_submission": {
    "answers": [3, 4],
    "score": 50,
    "is_cheated": false
  }
}
```

* **② 정제 결과 (`Analytics` 적재 및 세특 초안 입력용)**

```json
{
  "weak_concepts": ["함수"],
  "ai_keywords": ["방정식 개념 이해 우수", "함수 응용 보완 필요"]
}
```

## 🧑‍💻 담당 역할 (My Role)

* **AI 세특 자동 생성 구현:** 문항별 개념 태그(`Exams`)와 학생별 정/오답 결과(`Submissions`)를 매핑해 취약 개념 및 성취 키워드(`Analytics`)로 구조화하고, 이를 기반으로 교사용 AI 세특 초안을 자동 생성하는 흐름 구현.

* **현업 업무 분석 및 데이터·예외 구조 설계:** 교사의 출제·채점·생기부 작성 절차를 분석해 요구사항 명세서(PRD)와 웹·앱·서버 간 전체 데이터 흐름도를 작성하고, 권한·승인 상태(`status`)와 부정행위 예외(`is_cheated`)를 포함한 Firestore NoSQL 스키마 설계.

* **학생용 앱 및 예외 감지 로직:** Kotlin 기반 학생용 OMR 화면 구성 및 부정행위 실시간 감지·강제 퇴장 로직 구현.

## 📈 프로젝트 회고 (Project Conclusion)

교사의 반복적인 행정 업무를 그대로 코드로 옮기는 것이 아니라, **업무 순서와 승인 기준, 예외 상황을 먼저 데이터 모델로 구조화한 뒤 자동화 파이프라인을 설계하는 과정**의 중요성을 체감했습니다. 다수의 클라이언트가 동시에 답안을 제출하는 환경에서 데이터 정합성을 유지하도록 NoSQL 구조를 개선하며, 개별 기능 구현을 넘어 전체 시스템의 연결성과 운영 안정성을 고려하는 자동화 설계 역량을 길렀습니다.
