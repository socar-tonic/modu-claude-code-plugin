---
description: NestJS 테스트 코드 생성 - Service 또는 Controller에 대한 단위 테스트를 생성합니다.
argument-hint: <파일경로>
allowed-tools: Read, Write, Edit, Glob, Grep
---

# NestJS 테스트 코드 생성

대상 파일: $1

## 작업 지침

1. 대상 파일을 분석하세요:
   - Service인지 Controller인지 확인
   - 의존성 (Repository, 다른 Service) 파악
   - 모든 public 메서드 식별

2. 테스트 파일을 생성하세요:
   - `<파일명>.spec.ts` 형식
   - Jest 기반 테스트
   - 모든 의존성 모킹

3. 테스트 케이스 포함:
   - 정상 동작 테스트
   - 에러 케이스 (NotFoundException 등)
   - 엣지 케이스

4. AAA 패턴 (Arrange-Act-Assert) 사용

## 테스트 구조

```typescript
describe('ServiceName', () => {
  let service: ServiceName;
  let repository: jest.Mocked<Repository<Entity>>;

  beforeEach(async () => {
    // 모듈 설정
  });

  describe('methodName', () => {
    it('should do something when condition', async () => {
      // Arrange
      // Act
      // Assert
    });
  });
});
```
