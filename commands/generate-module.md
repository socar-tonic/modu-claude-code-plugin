---
description: NestJS 모듈 생성 - Controller, Service, DTO, Entity를 포함한 완전한 CRUD 모듈을 생성합니다.
argument-hint: <모듈명> [필드목록]
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---

# NestJS 모듈 생성

모듈명: $1
추가 정보: $ARGUMENTS

## 작업 지침

1. 먼저 프로젝트 구조를 파악하세요:
   - NestJS 프로젝트인지 확인 (nest-cli.json, package.json)
   - 사용 중인 ORM 확인 (TypeORM, Prisma, MikroORM)
   - 기존 모듈 구조 참고

2. 다음 파일들을 생성하세요:
   - `src/modules/<모듈명>/<모듈명>.module.ts`
   - `src/modules/<모듈명>/<모듈명>.controller.ts`
   - `src/modules/<모듈명>/<모듈명>.service.ts`
   - `src/modules/<모듈명>/entities/<모듈명>.entity.ts` (TypeORM) 또는 Prisma schema 업데이트
   - `src/modules/<모듈명>/dto/create-<모듈명>.dto.ts`
   - `src/modules/<모듈명>/dto/update-<모듈명>.dto.ts`

3. 생성 규칙:
   - class-validator 데코레이터로 DTO 유효성 검사 추가
   - @nestjs/swagger 데코레이터로 API 문서화
   - Repository 패턴 적용
   - 에러 처리 (NotFoundException 등) 포함

4. app.module.ts에 새 모듈 import 추가

5. 필드가 지정되지 않은 경우 사용자에게 물어보세요.
