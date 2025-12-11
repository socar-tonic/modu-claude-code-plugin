---
description: TypeORM/Prisma 마이그레이션 생성 - 데이터베이스 스키마 변경을 위한 마이그레이션을 생성합니다.
argument-hint: <마이그레이션명> [설명]
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---

# 데이터베이스 마이그레이션 생성

마이그레이션명: $1
설명: $ARGUMENTS

## 작업 지침

1. ORM 확인:
   - TypeORM: `ormconfig.ts` 또는 `data-source.ts` 확인
   - Prisma: `prisma/schema.prisma` 확인

2. TypeORM인 경우:
   ```bash
   npm run typeorm migration:generate src/database/migrations/$1 -- -d src/database/data-source.ts
   ```
   또는 빈 마이그레이션:
   ```bash
   npm run typeorm migration:create src/database/migrations/$1
   ```

3. Prisma인 경우:
   ```bash
   npx prisma migrate dev --name $1
   ```

4. 마이그레이션 파일 검토 및 필요시 수정

5. 롤백 방법 안내
