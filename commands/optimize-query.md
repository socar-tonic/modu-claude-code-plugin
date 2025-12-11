---
description: TypeORM/Prisma 쿼리 최적화 - N+1 문제 탐지, 인덱스 제안, 쿼리 성능 분석을 수행합니다.
argument-hint: <파일경로>
allowed-tools: Read, Write, Edit, Glob, Grep
---

# 쿼리 최적화 분석

대상 파일: $1

## 작업 지침

1. 파일 분석:
   - Repository 메서드 확인
   - 쿼리 패턴 분석
   - 관계 로딩 방식 확인

2. 문제 탐지:
   - N+1 쿼리 문제
   - 불필요한 전체 컬럼 조회
   - 누락된 인덱스
   - 비효율적인 Join

3. 최적화 제안:
   - relations 또는 leftJoinAndSelect 사용
   - select로 필요한 컬럼만 조회
   - 인덱스 추가 위치 제안
   - QueryBuilder 활용

4. 수정된 코드와 함께 성능 개선 포인트 설명

## 최적화 체크리스트

- [ ] N+1 쿼리 없음
- [ ] 필요한 컬럼만 SELECT
- [ ] 적절한 인덱스 존재
- [ ] 페이지네이션 적용
- [ ] 캐싱 고려
