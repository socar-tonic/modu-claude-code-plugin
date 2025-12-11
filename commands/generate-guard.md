---
description: NestJS Guard 생성 - 인증, 권한 검사를 위한 Guard를 생성합니다.
argument-hint: <Guard명> [타입: jwt|role|api-key]
allowed-tools: Read, Write, Edit, Glob, Grep
---

# NestJS Guard 생성

Guard명: $1
타입: $ARGUMENTS

## 작업 지침

1. Guard 타입 확인:
   - jwt: JWT 토큰 검증 Guard
   - role: 역할 기반 권한 Guard
   - api-key: API Key 검증 Guard
   - custom: 커스텀 로직

2. Guard 파일 생성:
   - `src/common/guards/<guard명>.guard.ts`
   - CanActivate 인터페이스 구현
   - ExecutionContext 활용

3. 관련 데코레이터 생성 (필요시):
   - `src/common/decorators/`

4. 사용 예시 안내

## Guard 템플릿

```typescript
import { Injectable, CanActivate, ExecutionContext } from '@nestjs/common';
import { Reflector } from '@nestjs/core';

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.getAllAndOverride<string[]>('roles', [
      context.getHandler(),
      context.getClass(),
    ]);
    if (!requiredRoles) return true;

    const { user } = context.switchToHttp().getRequest();
    return requiredRoles.some((role) => user.roles?.includes(role));
  }
}
```
