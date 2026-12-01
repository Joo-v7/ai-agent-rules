# Algosteady 규칙 진입

## 적용과 기록의 근거

[common/README.md](../common/README.md)와 작업에 해당하는 공통·프로젝트 문서를 함께 읽는다. 이 디렉터리는 Algosteady의 선택·고유 계약·예외를 관리한다. 일반 작성 스타일과 작업 절차를 복제하지 않는다.

기존 문서에 명시된 선택은 현재 적용 범위를 유지했다. 과거 사용자 승인이나 이유를 새로 추정하지 않는다. 새로 확정된 클래스 JavaDoc·DTO 서식은 common을 적용하며, 기존 소스 전체를 재작성하라는 지시가 아니다. 미확정 설계는 [공통 설계 기준](../common/design-decisions.md)의 해당 항목으로 검토한다.

| 작업·결정의 원본 | 프로젝트 문서 | 함께 읽을 common |
| --- | --- | --- |
| Java 주입·Lombok·메타데이터 | [java-style.md](java-style.md) | [Java](../common/java-style.md) |
| HTTP 바인딩·상태·응답 | [controller-style.md](controller-style.md) | [Controller](../common/controller-style.md) |
| Service 구성·DB·비동기 경계 | [service-style.md](service-style.md) | [Service](../common/service-style.md) |
| HTTP DTO·내부 실행 모델 | [dto-style.md](dto-style.md) | [DTO](../common/dto-style.md) |
| Entity·Repository·Flyway | [jpa-style.md](jpa-style.md) | [SQL](../common/sql-style.md) |
| API 오류·실행 결과·로그 | [exception-style.md](exception-style.md) | [Service](../common/service-style.md) |
| 페이지·폴링·URL·복구 | [frontend-style.md](frontend-style.md) | [React·TypeScript](../common/react-typescript-style.md) |
| DB·Docker·HTTP·프론트 검증 | [test-style.md](test-style.md) | [작업·검증](../common/workflow-review.md) |

## 핵심 실행 모듈의 책임

```text
com.algosteady/
├── exercise/          콘텐츠 검증·버전별 등록·조회
├── training/          제출 접수·본인 제출 기록 조회
├── judging/           작업 상태·기대값 비교·채점 결과
│   └── runner/        준비·컴파일·프로그램 실행
└── common/            공통 오류 응답 등 공통 처리
```

위 그림은 핵심 실행 영역이다. 인증·회원·일일 학습 등 현재 기능을 제거하거나 이 구조로 합치라는 뜻이 아니다.

| 항목 | 현재 선택 | 적용 범위 | 근거 | 이유·재검토 조건 |
| --- | --- | --- | --- | --- |
| 실행 영역의 의존 방향 | training → judging → exercise | 제출·채점·콘텐츠 | 기존 규칙 | 상태 소유권 유지. 새 기능이 경계를 바꾸면 확인 |
| 제출과 실행 상태 | judging의 실행 작업에 원본·상태·결과를 통합하고 training은 제출 접수·조회 담당 | 핵심 실행 영역 | 사용자 선택(2026-11-26) | 제출과 작업의 중복 저장 제거. 상세 계약은 service-style.md 참고 |
| runner 책임 | 준비·컴파일·실행, 기존 model·service·infrastructure·language·config 구성 | runner | 기존 규칙 | JPA·제출 저장·기대값 비교를 맡기지 않음. 경계 변경 시 확인 |

judging에서 training의 Entity·Repository를 역참조하지 않는다. 실제 호출부의 인증·일일 배정 등 기존 관계는 함께 조사하고 보존한다. 주요 동작 계약은 위 표의 관련 계층 문서에서 확인한다.

## 언어별 콘텐츠

- 사용자 선택(2026-11-25): 개념·시각화는 공유하고 언어별 설명·함수 규격만 별도로 정의한다. `languages.<언어>.learning`·`contract`에서 다른 필드를 교체하고, 언어에 맞지 않는 채점 기준은 `criteria`로 대체한다.
- 선택 언어의 규격은 조회·실행·채점에 동일하게 적용하며 저장된 버전 원본은 변경하지 않는다. C의 할당·해제 검사를 Python에 그대로 적용하지 않는다. 새로운 언어의 동작 계약이 공통 구조와 맞지 않을 때 재검토한다.
