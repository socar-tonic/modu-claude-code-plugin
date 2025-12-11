---
description: NestJS DTO 생성 - class-validator와 Swagger 데코레이터가 포함된 DTO를 생성합니다.
argument-hint: <DTO명> [필드:타입,...]
allowed-tools: Read, Write, Edit, Glob, Grep
---

# NestJS DTO 생성

DTO명: $1
필드 정보: $ARGUMENTS

## 작업 지침

1. DTO 파일을 생성하세요:
   - Create, Update, Response DTO 세트
   - class-validator 데코레이터 (@IsString, @IsEmail, @IsOptional 등)
   - @nestjs/swagger 데코레이터 (@ApiProperty, @ApiPropertyOptional)
   - 예시 값 포함

2. 생성 위치:
   - 관련 모듈의 dto/ 디렉토리

3. Update DTO는 PartialType을 사용하여 Create DTO를 상속

4. 필드가 지정되지 않은 경우 사용자에게 물어보세요.

## 예시 출력

```typescript
import { ApiProperty, ApiPropertyOptional } from '@nestjs/swagger';
import { IsString, IsEmail, IsOptional, MinLength } from 'class-validator';

export class CreateUserDto {
  @ApiProperty({ description: '이메일', example: 'user@example.com' })
  @IsEmail()
  email: string;

  @ApiProperty({ description: '이름', example: '홍길동', minLength: 2 })
  @IsString()
  @MinLength(2)
  name: string;

  @ApiPropertyOptional({ description: '전화번호' })
  @IsOptional()
  @IsString()
  phone?: string;
}
```
