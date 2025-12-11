---
description: NestJS Interceptor 생성 - 로깅, 변환, 캐싱 등을 위한 Interceptor를 생성합니다.
argument-hint: <Interceptor명> [타입: logging|transform|cache|timeout]
allowed-tools: Read, Write, Edit, Glob, Grep
---

# NestJS Interceptor 생성

Interceptor명: $1
타입: $ARGUMENTS

## 작업 지침

1. Interceptor 타입:
   - logging: 요청/응답 로깅
   - transform: 응답 데이터 변환
   - cache: 응답 캐싱
   - timeout: 요청 타임아웃
   - custom: 커스텀 로직

2. Interceptor 파일 생성:
   - `src/common/interceptors/<interceptor명>.interceptor.ts`
   - NestInterceptor 인터페이스 구현

3. 전역 또는 컨트롤러/메서드 레벨 적용 방법 안내

## Interceptor 템플릿

```typescript
import {
  Injectable,
  NestInterceptor,
  ExecutionContext,
  CallHandler,
} from '@nestjs/common';
import { Observable } from 'rxjs';
import { map, tap } from 'rxjs/operators';

@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const now = Date.now();
    const request = context.switchToHttp().getRequest();

    console.log(`[${request.method}] ${request.url}`);

    return next.handle().pipe(
      tap(() => console.log(`Response time: ${Date.now() - now}ms`)),
    );
  }
}
```
