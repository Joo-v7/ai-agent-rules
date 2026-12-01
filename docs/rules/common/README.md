# 공통 규칙 진입

공통 문서는 코드 스타일과 설계·작업 판단 기준을 다룬다. 프로젝트 문서는 해당 프로젝트의 확정 결정, 회사·기술·업무 계약과 명시적 예외를 다룬다.

작성 스타일은 사용자의 최신 지시·명시적으로 지정한 sample → 프로젝트의 명시적 규칙 → common 기본 스타일 순서로 적용한다. 규칙 탐색·질문·결정 기록 절차는 [AGENTS.md](../../../AGENTS.md)를 따른다.

## 작업에 맞는 문서

| 상황 | 확인할 곳 |
| --- | --- |
| 조사·변경 범위·검증·보고·기준 갱신 | [workflow-review.md](workflow-review.md) |
| 중요한 설계 선택을 검토하거나 확정된 결정을 기록할 때 | [design-decisions.md](design-decisions.md)의 관련 항목 |
| 이미 확정된 프로젝트 결정·업무 계약·예외 | 해당 프로젝트의 규칙 진입 문서와 관련 항목 |
| 현재 스키마·API·실행 방법 등 확인할 수 있는 사실 | 코드·스키마·프로젝트 문서의 해당 원본 |

## 코드 스타일

코드 변경 작업은 [code-style.md](code-style.md), 해당 프로젝트의 규칙 진입 문서, 아래의 관련 기술·계층 규칙을 함께 확인한다. 예제는 서식 참고용이며, 실제 이름·값·동작은 작업 대상에서 확인한다.

| 변경 대상 | 읽을 문서 |
| --- | --- |
| Java 선언·클래스 JavaDoc·필드 배치 | [java-style.md](java-style.md) |
| 요청·화면 모델·응답 | [controller-style.md](controller-style.md) |
| 업무 흐름·검증·저장 | [service-style.md](service-style.md) |
| DTO 필드·주석·타입 | [dto-style.md](dto-style.md) |
| 템플릿·jQuery 화면 | [template-js-style.md](template-js-style.md) |
| React·TypeScript·CSS | [react-typescript-style.md](react-typescript-style.md) |
| SQL | [sql-style.md](sql-style.md) |
| MyBatis Mapper·XML | [mapper-xml-style.md](mapper-xml-style.md) |
| 다국어 키·사용자 문구 제안 | [message-style.md](message-style.md) |
