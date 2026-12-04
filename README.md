# Prompting Recipe 백엔드

Prompting Recipe는 프롬프팅 기법을 튜토리얼과 퀴즈로 배우고, 직접 쓴 프롬프트를 AI에게 평가받는 학습 사이트입니다. 이 레포는 Prompting Recipe의 API 서버입니다.

> 2025년 6월부터 10월까지 디자이너 2명, 프론트엔드 2명, 백엔드 1명, AI 1명이 함께 만들었습니다. 백엔드는 [SongSeungYun](https://github.com/SongSeungYun)이 맡았습니다. 지금은 운영하지 않습니다.

## 주요 기능

- 프롬프팅 기법별 튜토리얼과 빈칸 문제
- 객관식, 주관식 퀴즈와 채점
- 작성한 프롬프트의 AI 평가 (실행 결과, 점수, 피드백)
- 기법별 학습 진도
- 정보 게시판과 갤러리 게시판, 댓글
- 이메일 인증 회원가입, 아이디 로그인, 구글과 카카오 로그인

## 기술 스택

NestJS, TypeScript, TypeORM, PostgreSQL, Redis, BullMQ, Passport, JWT, AWS S3, Swagger

## 구조

| 모듈 | 내용 |
|---|---|
| `auth` | 가입, 로그인, 소셜 로그인, 토큰 발급과 재발급 |
| `email` | 인증 메일 큐와 발송 워커 |
| `redis` | 인증 코드와 인증 완료 표시 저장 |
| `users` | 회원, 로그인 수단, 리프레시 토큰 |
| `tutorials` | 기법별 튜토리얼과 빈칸 문제 |
| `quizzes` | 퀴즈 출제와 채점 |
| `user-progress` | 학습 진도 |
| `ai` | AI 평가 서버 호출 |
| `info-boards`, `gallery-boards` | 정보 게시판, 갤러리 게시판, 댓글 |
| `upload` | 갤러리 이미지 S3 업로드 |

성공 응답은 `statusCode`, `timestamp`, `path`, `message`, `data` 형식으로 감싸서 보내고, 예외는 전역 필터가 `data`를 뺀 같은 형식으로 보냅니다.

## 회원가입과 로그인

1. `POST /auth/email/send-verification` 요청이 오면 인증 코드를 Redis에 5분 동안 저장하고, 메일 발송 작업을 BullMQ 큐(`email-queue`)에 넣은 뒤 바로 응답합니다.
2. `EmailProcessor` 워커가 큐에서 작업을 꺼내 메일을 보냅니다.
3. `POST /auth/email/check-verification`에서 코드가 맞으면 인증 완료 표시를 Redis에 10분 동안 남깁니다.
4. `POST /auth/register`는 인증 완료 표시가 있을 때만 가입을 처리합니다.

로그인은 아이디(`loginId`)와 비밀번호로 하고 비밀번호는 bcrypt로 해시해 저장합니다. 구글과 카카오 로그인은 같은 이메일의 회원이 있으면 그 계정에 연결하고 없으면 새로 만듭니다.

로그인하면 액세스 토큰과 리프레시 토큰을 함께 발급합니다. 액세스 토큰은 `POST /auth/refresh`로 다시 받고, 리프레시 토큰은 bcrypt로 해시해 사용자당 하나만 저장합니다.

## AI 평가

`POST /evaluations`는 프롬프트를 AI 평가 서버로 보내 실행 결과와 점수, 피드백을 받아 옵니다. 주관식 퀴즈 채점도 같은 평가를 쓰고 80점 이상이면 통과입니다. AI 평가 서버는 이 레포에 들어 있지 않습니다.

## 실행

Node.js 18, PostgreSQL(SSL 연결), Redis, SMTP 메일 서버가 필요합니다. 테이블은 TypeORM `synchronize`로 생성됩니다.

```bash
cp .env.example .env
npm install
npm run start:dev
```

`.env`에는 DB, Redis, JWT, 소셜 로그인, 메일, S3 값을 넣습니다. 구글과 카카오 키가 없으면 서버가 시작되지 않습니다.

소셜 로그인 콜백 주소(`http://localhost:3000`)와 AI 평가 서버 주소(`http://localhost:8000`)는 코드에 고정되어 있습니다. 서버를 띄운 뒤 `/api-docs`에서 Swagger 문서를 볼 수 있습니다.
