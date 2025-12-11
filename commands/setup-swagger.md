---
description: NestJS Swagger 설정 - API 문서화를 위한 Swagger/OpenAPI 설정을 추가합니다.
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---

# NestJS Swagger 설정

## 작업 지침

1. 패키지 설치 확인:
   ```bash
   npm install @nestjs/swagger swagger-ui-express
   ```

2. main.ts에 Swagger 설정 추가:
   - DocumentBuilder로 API 정보 설정
   - SwaggerModule.setup으로 문서 경로 설정
   - Bearer Auth, API Key 등 인증 스키마 추가

3. nest-cli.json에 플러그인 설정:
   ```json
   {
     "compilerOptions": {
       "plugins": ["@nestjs/swagger"]
     }
   }
   ```

4. API 엔드포인트: `/api-docs`

## Swagger 설정 예시

```typescript
const config = new DocumentBuilder()
  .setTitle('API Documentation')
  .setDescription('API 설명')
  .setVersion('1.0')
  .addBearerAuth()
  .build();

const document = SwaggerModule.createDocument(app, config);
SwaggerModule.setup('api-docs', app, document);
```
