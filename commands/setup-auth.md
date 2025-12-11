---
description: NestJS 인증 설정 - JWT 또는 세션 기반 인증 시스템을 설정합니다.
argument-hint: [타입: jwt|session|oauth]
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---

# NestJS 인증 설정

인증 타입: $ARGUMENTS

## 작업 지침

1. 필요한 패키지 설치:
   - JWT: `@nestjs/jwt`, `@nestjs/passport`, `passport-jwt`
   - Session: `express-session`, `@nestjs/passport`, `passport-local`
   - OAuth: `passport-google-oauth20` 등

2. Auth 모듈 생성:
   - `src/modules/auth/auth.module.ts`
   - `src/modules/auth/auth.service.ts`
   - `src/modules/auth/auth.controller.ts`
   - `src/modules/auth/strategies/` (Passport 전략)
   - `src/modules/auth/guards/` (인증 Guard)

3. 환경 변수 설정:
   - JWT_SECRET
   - JWT_EXPIRES_IN
   - 기타 필요한 설정

4. 로그인/회원가입 엔드포인트 구현

5. 보호된 라우트에 Guard 적용 방법 안내

## JWT 인증 구조

```
src/modules/auth/
├── auth.module.ts
├── auth.service.ts
├── auth.controller.ts
├── dto/
│   ├── login.dto.ts
│   └── register.dto.ts
├── strategies/
│   └── jwt.strategy.ts
├── guards/
│   └── jwt-auth.guard.ts
└── decorators/
    └── current-user.decorator.ts
```
