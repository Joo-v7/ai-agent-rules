# rise 규칙 진입과 확인한 회사 관례

## 적용 범위와 근거

[common/README.md](../common/README.md)를 먼저 읽고 작업 기술에 따라 [Java](../common/java-style.md)·[Controller](../common/controller-style.md)·[Service](../common/service-style.md)·[Mapper XML](../common/mapper-xml-style.md)·[SQL](../common/sql-style.md)·[템플릿·JS](../common/template-js-style.md)·[작업 검증](../common/workflow-review.md)을 확인한다.

이 문서는 기존 별도 rise 규칙을 찾지 못한 상태에서 예산·관리자 관련 대표 영역을 비교하여 정리한 것이다. 아래 표는 **코드에서 확인한 관례**이며 프로젝트 전체에 대해 사용자가 승인한 새 설계 목록이 아니다. 회사 구조·API를 개인 취향으로 변경하지 않는 원칙은 사용자 지시다.

## 확인한 관례

| 항목 | 확인한 형태 | 조사 범위 | 이유·재검토 조건 |
| --- | --- | --- | --- |
| 계층·주입 | Service 인터페이스·구현체, @Resource 이름 주입 | 예산신청·집행 업로드·관리자 | 해당 빈 이름과 호출 유지. 계층·주입 변경 필요 시 확인 |
| 데이터 전달 | HashMap<String, Object> 조건과 List<EgovMap> 결과 | 위 Service·Mapper | 기존 키·값 타입·사용처 보존. DTO 도입·응답 변경 시 확인 |
| Mapper | service/impl의 Mapper, egovframe @Mapper | 예산신청 영역 | AIMS의 @EgovMapper·별도 패키지 규약을 복사하지 않음 |
| HTTP·JSON | .do 요청, error N/Y와 dataList·성공/오류 필드, SiiruUtil.writeJson | 예산신청 조회 | JSP 소비 계약 유지. 공통 래퍼·상태 변경 시 확인 |
| 화면 | JSP·JSTL·공통 include, 기존 ajaxForm | 예산신청·집행 화면 | Thymeleaf fragment·AIMS pageUtil로 교체하지 않음 |
| SQL | mariadb sqlmap과 기존 Oracle 연계 | 예산·관리자 관련 영역 | 실제 Mapper·데이터소스·방언을 확인. Oracle INSERT ALL을 MariaDB에 강제하지 않음 |

## 요청·응답 예시

확인한 조회 흐름은 로그인·요청 확인 → Service에 HashMap 조건 전달 → Mapper 결과를 List<EgovMap>으로 수신 → 응답 Map 구성 → SiiruUtil.writeJson으로 전송 순서다. 조회 결과가 여러 건인 성공 응답의 바깥 형태는 다음과 같으며 업무 필드는 dataList 안의 기존 키를 유지한다.

```json
{
    "error": "N",
    "successTitle": "Success",
    "dataList": []
}
```

```json
{
    "error": "Y",
    "errorTitle": "Login Error",
    "errorMsg": "로그인 후 이용하시기 바랍니다."
}
```

JSP의 기존 ajaxForm 콜백은 error가 N일 때 dataList를 바인딩한다. 실패 응답에서 성공 표시·목록 갱신을 이어 실행하지 않는다. 현재 화면의 다른 응답 필드가 있다면 보존하며 이 예제만으로 전체 프로젝트의 오류 계약을 재편하지 않는다.

## 트랜잭션·실패 처리

XML 트랜잭션 구성에는 기본 데이터소스의 txManager·Oracle 데이터소스의 txManagerOracle이 있고, 두 advice가 `execution(* com.comin..impl.*Impl.*(..))` pointcut에 연결되어 있다. 두 advice는 전체 메서드에 `rollback-for="Exception"`을 지정한다. 집행 업로드 영역에는 메서드 @Transactional도 존재한다.

이는 정적으로 확인한 설정이다. 실제 활성화·프록시·전파·실패 경로를 확인하기 전에는 클래스 readOnly 기본값이나 두 DB의 원자적 롤백을 확정하지 않는다. DB 업무 Service에 대한 개인 선호만으로 회사 설정을 덮어쓰지 않는다.

특정 코드의 예외 원인 형변환·catch 후 반환·고정 업무값을 따라야 하는 규칙으로 만들지 않는다. 관련 작업에서 문제가 확인되면 요청 범위와 실패 의미를 조사하고 필요한 변경만 확인한다. 파일·외부 시스템 변경을 DB 롤백으로 되돌린다고 설명하지 않는다.

## 작성자·메시지·화면 보존

- JavaDoc 모양은 common을 적용하되 기존 회사 작성자·연월을 보존한다. 조사 코드에는 서로 다른 작성자·날짜 표기가 있다. 신규 파일은 해당 업무의 명시적 회사 표기·작성자 정보를 확인하며 Joo로 일괄 치환하지 않는다.
- DTO를 신규 도입할지와 Map을 유지할지는 서식 선호로 정하지 않는다. DTO를 사용하기로 한 범위에서는 common DTO 서식을 적용한다.
- 화면의 조회·초기화·합계·차수·응답 키는 해당 화면의 업무 계약이다. 한 화면의 자동 조회·전체 초기화를 다른 메뉴의 기본값으로 복사하지 않는다.
- 기존 메시지 처리와 JSP 문구를 AIMS의 다국어 키 체계로 재편하지 않는다. 메시지 파일에 필요한 변경은 키·문구로 제공하고 사용자가 반영한다.

## 미확정 선택의 기록

현재 작업에 중요한 미확정 선택이 생기면 [설계 선택 기준](../common/design-decisions.md)의 관련 항목으로 조사하고 질문한다. 기존 범위에 대한 같은 질문은 반복하지 않는다. 확인한 관례와 사용자 확정을 분리하여 이 문서의 관련 부분만 갱신한다. 아직 필요하지 않은 설계 항목을 빈 표로 늘어놓거나 계층별 문서를 미리 나누지 않는다.

## Git 변경 파일 목록 응답 형식 — 사용자 지정

사용자가 rise 프로젝트의 Git 변경 파일 목록을 요청하면 현재 `git status`를 확인하고, 경로를 제외한 파일명만 한 줄에 하나씩 출력한다. 앞뒤 설명, 제목, 불릿·번호, 코드 블록, 링크, 상태 기호는 붙이지 않는다. 추적되지 않은 파일도 포함하고 `.gitignore` 같은 숨김 파일명은 그대로 표시한다. 사용자가 해당 요청에서 다른 형식을 지정하면 그 지시를 우선한다.
