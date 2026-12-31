# /lint

포맷 + 아키텍처 + 주석 규칙을 검사하고 위반 항목을 안내합니다.
규칙 상세는 `docs/CODE_RULES.md`를 참조하세요.

## 실행 순서

1. `./gradlew validateCode` 실행
2. 변경된 Java 파일의 주석을 `docs/CODE_RULES.md`의 "코드 작성 규칙"과 "주석 컨벤션" 기준으로 직접 검토 (도구로 강제되지 않으므로 1번 결과와 무관하게 실행)
   - 업무 규칙이 걸린 조건문에 주석이 빠진 곳
   - 단순 null · 빈 값 확인에 단 주석, "무엇"을 반복하는 주석
3. 1 · 2번 모두 위반이 없으면 "lint 통과" 출력 후 종료
4. 위반이 있으면 위반 항목을 분석해서 아래 형식으로 출력:

```
[Spotless] 포맷 위반
- src/main/java/.../FooController.java: 미사용 import, 줄 끝 공백
→ 수정: ./gradlew spotlessApply -PspotlessFiles="..."

[ArchUnit] 아키텍처 위반
- FooController.getFoo(): @Operation 어노테이션 누락
- BarException: ApplicationException 상속 누락
→ 수정: 위 항목을 직접 수정 후 재실행

[주석] 주석 규칙 위반
- src/main/java/.../RefundService.java:42: PG 응답 코드 분기에 주석 누락
→ 수정: 주석만 추가·삭제 (로직 변경 금지)
```

5. 위반 항목을 수정합니다.
   - Spotless 위반은 `spotlessApply`로 자동 수정
   - ArchUnit 위반은 직접 코드 수정
   - 주석 위반은 주석만 직접 수정
6. 수정 후 `./gradlew validateCode` 재실행해서 통과 확인
