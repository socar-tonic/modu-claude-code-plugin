---
description: NestJS E2E 테스트 생성 - API 엔드포인트에 대한 통합 테스트를 생성합니다.
argument-hint: <모듈명>
allowed-tools: Read, Write, Edit, Glob, Grep
---

# NestJS E2E 테스트 생성

대상 모듈: $1

## 작업 지침

1. 모듈의 Controller 분석:
   - 모든 엔드포인트 식별
   - 필요한 인증/권한 확인
   - 요청/응답 형식 파악

2. E2E 테스트 파일 생성:
   - `test/<모듈명>.e2e-spec.ts`
   - supertest를 사용한 HTTP 요청 테스트

3. 테스트 케이스:
   - 각 엔드포인트 정상 동작
   - 유효성 검사 실패 케이스
   - 인증 실패 케이스
   - 404, 409 등 에러 케이스

4. 테스트 데이터베이스 설정 안내

## E2E 테스트 구조

```typescript
describe('UserController (e2e)', () => {
  let app: INestApplication;

  beforeAll(async () => {
    const moduleFixture = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleFixture.createNestApplication();
    app.useGlobalPipes(new ValidationPipe());
    await app.init();
  });

  afterAll(async () => {
    await app.close();
  });

  describe('POST /users', () => {
    it('should create a user', () => {
      return request(app.getHttpServer())
        .post('/users')
        .send({ email: 'test@example.com', name: 'Test' })
        .expect(201);
    });
  });
});
```
