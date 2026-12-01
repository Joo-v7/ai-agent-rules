# AIMS 규칙 진입

## 적용과 근거

[common/README.md](../common/README.md)에서 개인 스타일·작업 기준을 읽고 아래의 관련 프로젝트 문서를 함께 확인한다. 최신 사용자 지시와 지정 sample이 우선한다. 개인 선호를 이유로 회사의 계층·주입·DTO·SQL·공통 응답·화면·메시지 방식을 교체하지 않는다.

아래 문서의 기존 명시적 규약은 적용 범위를 유지했다. 코드에서 확인한 관례와 혼재 사항은 별도로 표시하며 과거 승인 이력·이유를 추정하여 채우지 않는다. 새로운 중요한 선택은 [설계 검토 기준](../common/design-decisions.md)을 사용하고 해당 계층 문서 한 곳에 기록한다.

## 문서 역할과 사용 순서

- `conventions/`: 기존 계층별 작성 방식·공통 API 계약의 원본. 개인 스타일은 common을 참조한다.
- `contracts/`: 대학원·특정 업무의 승인된 기준. 해당 적용 범위 밖으로 확대하지 않는다.
- `checks/`: 변경한 기능에서 빠뜨리기 쉬운 연결을 소스로 확인하는 목록. 상세 규칙을 복제하지 않고 원본으로 연결한다.
- 작업 시작 시 이 문서와 [검토 절차](workflow-review.md)를 읽고, 아래 표에서 변경 대상에 해당하는 계약·체크만 선택한다. 모든 체크를 매 작업에 일괄 적용하지 않는다.
- 신규 기능은 승인된 기준을 적용하고, 기존 코드 수정은 요청 범위에서 대조한다. 체크에서 발견한 범위 밖 문제는 알리고 임의로 수정하지 않는다.
- 기본 검증은 소스 확인이다. DB 실행·별도 모의 데이터 생성·Excel 실행·리포트 미리보기/출력 검증은 별도 요청이 있을 때만 수행한다.

## 작업별 문서

| 작업 | 프로젝트 선택·계약의 원본 | 함께 읽을 common |
| --- | --- | --- |
| Java DTO | [dto-style.md](conventions/dto-style.md) | [DTO](../common/dto-style.md)·[Java](../common/java-style.md) |
| 화면·API 진입 | [controller-style.md](conventions/controller-style.md) | [Controller](../common/controller-style.md) |
| Service·대학구분·파일·검증 | [service-style.md](conventions/service-style.md) | [Service](../common/service-style.md) |
| Mapper·Oracle SQL·Report Designer 리포트 SQL | [mapper-xml-style.md](conventions/mapper-xml-style.md) | [Mapper XML](../common/mapper-xml-style.md)·[SQL](../common/sql-style.md) |
| Thymeleaf·공통 페이지·모달 | [template-js-style.md](conventions/template-js-style.md) | [템플릿·JS](../common/template-js-style.md) |
| 다국어 키·메시지 API | [message-style.md](conventions/message-style.md) | [메시지 제안](../common/message-style.md) |
| 회사 계약의 연결·검증 | [workflow-review.md](workflow-review.md) | [작업·검증](../common/workflow-review.md) |

## 업무별 계약

| 문서 | 한 줄 요약 |
| --- | --- |
| [대학원](contracts/graduate.md) | 학생 판별·학년도/학기·대학구분별 종속 조회 기준 |
| [설문조사 문항유형 전환](contracts/survey-question-transition.md) | 취소 복구·선택지 삭제·문항 저장 트랜잭션의 기존 승인 범위 |

## 기능별 체크 선택

| 변경 대상 | 확인 문서 |
| --- | --- |
| 학생·교수·교과목 검색 | [검색 팝업](checks/search-popup.md) |
| 검색조건·초기값·표시 전환 | [검색영역](checks/search-form.md) |
| 대학원 기능 | [대학원](checks/graduate.md)과 실제 기능의 체크 |
| 그리드·Excel 다운로드 | [그리드·Excel](checks/grid-excel.md) |
| 필드·통합 학과·API·저장·상태 | [데이터·API·저장 연결](checks/data-flow.md) |
| 첨부파일·Excel 업로드 | [파일 업로드](checks/file-upload.md) |
| Report Designer SQL | [리포트 쿼리](checks/report.md) |
| 공통 안내문·다국어 키 | [안내문·다국어](checks/notice-message.md) |

예: 대학원 검색 화면에 학생 팝업과 Excel 다운로드를 추가하면 대학원 계약과 대학원·검색 팝업·검색영역·그리드 Excel 체크를 선택한다. 팝업 하나를 수정한다는 이유로 모든 메뉴나 관련 없는 저장·업로드를 검사하지 않는다.

## 회사 기준 적용

신규 화면은 이 문서에서 연결한 Controller·DTO·Service·Mapper·화면 계약과 예제로 구성한다. 현재 작업의 공통 fragment·모달·유틸은 호출부와 실제 선언의 연결을 확인한다. 사용자가 그 작업에서 직접 지정한 sample이 있으면 필요한 차이만 적용하고, 다른 업무의 기능·조건은 함께 복사하지 않는다.

문서에 작성 형식·공통 API·업무별 제한을 직접 설명한다. 기존 구현에서 다른 방식을 발견하면 현재 영역의 계약과 적용 범위를 조사하며, 한 파일의 형태를 프로젝트 전체 규칙이나 승인된 예외로 확대하지 않는다.

요청 밖의 잠금·동시성·추가 방어 처리는 [AGENTS.md](../../../AGENTS.md)의 확인 절차를 따른다. 이미 요청·승인한 작업과 기존 책임 안의 지역 구현은 반복 승인받지 않는다.

## HTML·XML 파일 상단 주석

- HTML·XML 파일 상단에 전체 메뉴 경로를 나열하는 주석을 추가하지 않는다. Java 클래스의 메뉴 계층 JavaDoc 규칙을 HTML·XML에 확대 적용하지 않는다.
- HTML의 기능 영역·동작 목적 주석과 Mapper XML의 SQL 목적 주석은 유지한다.

## 작성자 메타데이터

| 항목 | 현재 선택 | 적용 범위 | 근거 | 이유·재검토 조건 |
| --- | --- | --- | --- | --- |
| author | (주)가민정보시스템 김주혁 | 김주혁 사용자를 위해 신규 생성하는 최상위 Java 타입 | 기존 규칙 | 회사 표기 유지. 명시적 변경 요청 시 재검토 |
| since | 실제 최초 작성 연월 yyyy.MM | 신규 Java 타입 | 기존 규칙 | 최초 도입 연월 관례. 수정할 때마다 갱신하지 않음 |

클래스 JavaDoc의 모양은 common을 따른다. 기존 작성자·연월을 덮어쓰거나 없는 과거 정보를 추측하지 않는다.
