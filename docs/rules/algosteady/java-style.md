# Algosteady Java 선택과 적용 예외

기본 표현은 [common/java-style.md](../common/java-style.md), 명명·분기·분리 기준은 [common/code-style.md](../common/code-style.md)를 적용한다.

## 현재 선택

아래는 별도 표시가 없는 한 기존 규칙의 선택을 보존한 것이다. 스타일 정리만으로 구현 방식·라이브러리를 교체하지 않는다.

| 항목 | 현재 선택 | 적용 범위 | 근거 | 이유·재검토 조건 |
| --- | --- | --- | --- | --- |
| 의존성 주입 | private final·생성자 주입, 단순 대입 생성자는 @RequiredArgsConstructor | Spring 구성요소 | 기존 규칙 | 현재 생성·주입 경로 보존. 초기화·접근 범위 변경 시 확인 |
| 조회 멤버 | 기존 일반 클래스·enum은 필요한 @Getter | 해당 타입 | 기존 규칙 | 수동 getter 도입이나 일괄 setter 생성으로 확대하지 않음 |
| 모델 명명 | HTTP는 RequestDto·ResponseDto, 내부 실행은 Request·Result | 모델별 | 기존 규칙 | 외부 모델과 내부 모델 역할 구분 |
| 작성자 | 신규 최상위 타입은 @author Joo | 개인 프로젝트 신규 Java 타입 | 사용자 확정 | 기존 작성자를 덮어쓰지 않음 |
| since 표기 | 신규 타입의 실제 최초 작성 연월 yyyy.MM | 개인 프로젝트 신규 Java 타입 | 사용자 확정 | 수정일로 갱신하지 않음. 기존 연월은 보존 |

검증·초기화·방어적 복사가 있는 생성자는 직접 작성하고 기존 private·package 접근 범위를 보존한다. @Component·설정 등록과 생성자 생성의 역할을 혼동하지 않는다.

## 다른 형식의 적용 경계

- 메서드·생성자 선언은 한 줄을 기본으로 두고, 길고 복잡한 표현은 의미 단위로 줄을 나눌 수 있다. 기존 Algosteady의 적용 범위이며 공통 통합안이 확정될 때까지 유지한다.
- HTTP DTO와 내부 record의 형식·생성 경로는 [dto-style.md](dto-style.md)에서 관리한다.
- Entity의 필드 묶음·생성·상태 변경 방식은 [jpa-style.md](jpa-style.md)에서 관리한다.
- 클래스·DTO JavaDoc의 새 공통 서식이 기존의 한 줄 타입 주석·DTO 필드 빈 줄 지침보다 우선한다. 이 차이는 개인 스타일 결정이며 모델 구조 변경이 아니다.
- exerciseId·contentVersion·language·jobId·testId 등 기존 개념의 업무 명칭을 임의로 교체하지 않는다.
