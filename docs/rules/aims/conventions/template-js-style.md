# AIMS Thymeleaf·공통 페이지 계약

공통 명명·주석·빈 줄·이벤트·컬럼 서식은 [common/template-js-style.md](../../common/template-js-style.md)와 [common/code-style.md](../../common/code-style.md)를 따른다. 아래는 AIMS의 공통 기능·화면별 계약이며 다른 회사 화면 전체에 같은 동작을 강제하지 않는다.

## 화면 구성·공통 기능 적용

- 문서의 설명·예제를 기본으로 작성하고 현재 작업 화면의 실제 요청·응답·공통 함수 연결을 확인한다. 사용자가 그 작업에서 직접 지정한 sample이 있으면 필요한 차이만 적용한다.
- 특정 조회·등록·탭 화면의 소스 경로를 규칙의 고정 참고 대상으로 지정하지 않는다. 호출 이름 한 줄만 맞추지 말고 아래 계약에 따라 초기값·이벤트·응답·갱신을 연결한다.
- 사용자가 수정한 배치·컬럼·필드명·선언 순서를 보존한다. 현재 요구에 없는 그리드·승인 버튼 등 다른 업무 기능까지 복사하지 않는다.
- 공통 기능은 화면 호출부와 공통 구현을 모두 읽는다. 파라미터, template, 초기값, `init`, change 이벤트, 조회 API까지 확인하고 빠짐없이 연결한다.
- 기능이 없다고 답하기 전에 전체 HTML과 공통 fragment·JavaScript에서 실제 함수명과 데이터 필드명을 검색한다. 일반 모달 예제와 안내문 조회처럼 업무까지 연결된 기존 구현을 구분해서 설명한다.
- 사용자가 정리한 HTML 배치, 컬럼 순서·너비·정렬, 선언 위치, 기능 묶음 순서와 주석을 보존한다.

- 팝업 코드는 각 팝업의 열기 함수, 모달 호출 버튼, Enter 단건 조회, 코드 삭제 순서로 작성한다. 소수의 팝업을 `cfg`, 배열 순회, 동적 선택자 또는 새 공통 바인딩 함수로 추상화하지 않는다.
- 공통 별칭 `pageModal.open()`, `pageModal.fetchList()`, `pageUtil`을 사용한다. 같은 기능을 `parent.$.pageModal` 직접 호출로 다시 작성하지 않는다.
- 학생 팝업의 대학구분은 hidden input에서 읽어 `param.searchModalUnivSe`로 전달한다. 교회 팝업에는 사용하지 않는 대학구분을 추가하지 않는다.
- 위 hidden 입력은 대학구분이 고정된 화면의 계약이다. 대학구분을 선택하는 화면은 실제 선택 컨트롤의 현재 값을 전달한다. 고정 hidden 예시를 복사하여 선택한 대학구분을 무시하지 않는다.
- 팝업 초기값은 주석과 함께 `initValue: { ...param }` 형태의 여러 줄 객체로 전달한다. `initValue: { param }`처럼 한 단계 감싸지 않는다.
- Promise는 `.then((list) => { ... })`, `.catch((err) => { ... })`를 사용한다. 단건 결과는 `const item = list[0];`에 받은 뒤 실제 필드 ID에 반영한다. 실패 시 오류를 기록하고 검색 이름 필드를 비운다. 기존 상세정보·그리드의 추가 초기화는 별도 요구가 있을 때만 수행한다.
- 검색 팝업 선택과 Enter 단건 조회 성공은 검색영역의 코드·이름만 설정한다. 조회 버튼 자동 클릭, 상세 조회, 하단 초기화를 임의로 연결하지 않는다.
- Enter 결과가 없거나 여러 건이면 이름 필드를 비우고 입력한 코드를 팝업 초기 검색어로 전달한다. X 버튼은 해당 코드·이름과 그 입력의 검증 오류만 비운다. 이미 조회된 학생정보·사진·그리드까지 지우지 않는다.
- `$.page.create()`의 반환 객체는 `setCreateMode()`, `loadDetail()` 등 실제로 다시 호출해야 하는 화면에서만 변수에 받는다.
- 제목, 필드, 달력과 주소는 기존 fragment·공통 플러그인을 사용한다. 주석은 해당 기능 바로 위에 짧게 작성하며 불필요한 공통 처리 설명을 추가하지 않는다.
- 화면 진입 시 자동 조회·별도 초기화, 팝업 선택 후 자동 조회, 첫 행 자동 선택이나 등록 모드 전환 같은 업무 동작은 별도 요구사항이다. 스타일을 맞춘다는 이유로 다른 화면의 업무 동작까지 복사하지 않는다.

## JavaScript 변수와 공통 기능 사용

- 페이지 설정을 `state` 객체로 감싸지 않는다. 일반 그리드는 `DataGrid.create()`, CRUD 페이지는 `$.page.create()` 옵션으로 구성한다.
- `baseUrl` 변수를 만들거나 URL을 문자열로 이어 붙이지 않는다. `url: /*[[@{/pages/.../list}]]*/ ''` 및 `baseUrl: /*[[@{/pages/...}]]*/ ''`처럼 옵션에 직접 작성한다.
- `univSe`, `studentModal` 등 단순한 설정값을 페이지 상단의 별도 변수 묶음으로 만들지 않는다. 필요한 위치에서 hidden 값을 읽거나 `pageModal.open('studentSearch', ...)`로 사용한다.
- 실제 호출이 필요한 `page`, `scoreGrid`, `validator` 등 기능 객체와 반복 사용하거나 업무상 필요한 지역 변수는 유지한다. 모든 변수를 없애거나 같은 코드를 임의로 추상화하라는 뜻이 아니다.
- 화면에 이미 표시한 정보를 복원하기 위해 `selectedStudent` 같은 전체 응답 캐시를 추가하지 않는다. 먼저 표시 영역과 저장 폼의 책임을 분리한다.
- 폼 초기화·CRUD 버튼 기본 제어는 `$.page`의 기존 처리를 사용한다. 공통 처리를 확인하지 않고 `initApplyForm()` 같은 중복 초기화 함수를 만들지 않는다.
- 기존 처리코드·승인 여부로 판단할 수 있는 업무에 `editableYn` 같은 계산 응답 필드와 SELECT의 `CASE`를 임의로 추가하지 않는다. 해당 업무의 기존 상태 판단을 따른다. 서버 수정·삭제 검증과 SQL의 상태 제한 조건은 별도로 유지한다.

## HTML 기본 구조

- AIMS의 `layout/page-layout`을 사용한다.
- `<html>`에 Thymeleaf와 Layout namespace를 선언한다.
- `th:lang="${lang}"`을 사용한다.
- `<title>`은 `${page.title}`을 사용하고 한글 fallback을 작성한다.
- 화면 내용은 `layout:fragment="pageContent"`에 작성한다.
- 스크립트는 `layout:fragment="pageScript"`에 작성한다.
- 스크립트는 `th:inline="javascript"`를 사용한다.
- DOM 초기화 코드는 `$(function () { ... });` 안에 작성한다.
- 기존 파일에 fragment나 JavaScript 처리를 추가할 때는 같은 역할의 묶음 마지막에 배치한다. 공통 모달의 검색 템플릿과 팝업 등록 코드는 기존 모달 묶음 마지막에 같은 순서로 추가하고, 사용자가 정리한 순서를 유지한다.

## Fragment 우선

- HTML 요소를 직접 만들기 전에 `templates/fragments`의 기존 fragment를 확인한다.
- 검색영역은 `fragments/content-section :: search`를 사용한다.
- 상세 타이틀은 목적에 맞는 기존 `detailTitle` 계열 fragment를 사용한다.
- 상세 내용은 `detailSection`을 사용한다.
- 리스트 타이틀은 목적에 맞는 기존 `listTitle` 계열 fragment를 사용한다.
- 입력 필드는 `fragments/form-field`의 기존 fragment를 사용한다.
- 기존 fragment로 구현할 수 있는 UI를 페이지에서 새로 만들지 않는다.
- fragment 파라미터 순서를 실제 선언과 기존 호출 예시로 확인한다.
- 같은 의미의 필드를 `stdnoView`처럼 이름을 바꿔 불필요하게 두 개 만들지 않는다. 읽기 전용 필드로 표시 가능한지 먼저 확인한다.

## 폼

- 메인 검색 폼은 공통 search fragment가 생성하는 `searchForm`을 사용한다.
- 상세 그리드 조회 조건은 별도의 숨김 폼으로 분리한다.
- JavaScript로 전송하는 폼은 `onsubmit="return false;"`를 사용한다.
- 서버 DTO 필드명과 input의 `name`을 동일하게 작성한다.
- 검색 필드는 `search` 접두사를 사용한다.
- 고정 키는 hidden input으로 전달하되 서버에서도 다시 설정하거나 검증한다.
- 첨부파일 폼은 `FormData`로 전송한다.
- 표시만 하는 학생정보는 `contentForm` 밖 일반 영역에 둔다. 바인딩을 위해 `studentForm`을 새로 만들지 않는다. 기존 `bindFormData()`는 ID가 있는 일반 영역에도 사용할 수 있다.
- `contentForm`에는 신청 등 실제 등록·수정하는 항목과 요청에 필요한 hidden 키만 둔다. 별도 표시 영역의 학번과 hidden 요청 학번은 필요에 따라 함께 둘 수 있으나 ID를 중복하지 않고 `#contentForm [name="stdno"]`처럼 영역을 지정한다.
- 학생정보와 신청내역에 같은 이름의 학과명 등이 있어도 상세 바인딩으로 학생정보를 덮지 않도록 대상 영역을 분리한다.
- 초기화 버튼은 사용자 지정 범위만 비운다. 복수전공/부전공 신청의 경우 신청정보와 최소이수 학점만 초기화하고 학생정보·사진·신청내역·성적이수내역은 유지한다.
- 조회는 필수값 확인 후 새 데이터로 갱신한다. 실패에 대비한다는 이유로 조회 전에 전체 화면을 비우는 `clearStudent()` 같은 처리를 임의로 추가하지 않는다.
- 조회 시 신청정보 초기화처럼 한 이벤트 안에서 끝나는 간단한 처리는 그 위치에서 공통 함수를 호출한다. 별도 초기화 함수나 조회 완료 콜백을 추가해 중복 실행하지 않는다.

## 파일 필드

- 단일 첨부파일은 `singleFile` fragment를 사용한다.
- fragment가 생성하는 `fileSn[]`, `fileSe[]`, `fileNm[]`, `fileDelete[]`, `files[]` 이름을 변경하지 않는다.
- 파일 input의 ID가 필요하면 fragment의 `id` 파라미터로 전달한다.
- JavaScript에서 실제 선택 파일은 `files[0]`으로 확인한다.
- 파일 input을 직접 만들 때는 `accept=".xlsx,.xls"`처럼 허용 확장자를 작성한다.
- 브라우저 확장자 검사와 서버 확장자 검사를 함께 사용한다.

## 버튼

- 조회 버튼은 search fragment가 생성하는 `searchBtn`을 재사용한다.
- 조회 버튼을 중복 생성하지 않는다.
- 업무 버튼에는 역할이 드러나는 ID를 사용한다.
- 버튼 ID는 `uploadBtn`, `uploadFormDownBtn`처럼 동작명과 `Btn` 접미사를 사용한다.
- 버튼 라벨은 다국어 키를 사용한다.
- 버튼 내부에는 Font Awesome 아이콘과 텍스트를 함께 배치한다.
- Excel 관련 버튼은 Excel 파일 아이콘을 사용한다.
- 업로드 버튼은 upload 아이콘을 사용한다.
- 버튼 스타일은 같은 화면과 인접 화면의 기존 스타일을 따른다.
- 검색 버튼과 업무 실행 버튼의 역할을 섞지 않는다.

## 그리드

- 일반 그리드는 `DataGrid.create()`를 사용한다.
- CRUD 상세 화면은 기존 구조에 맞으면 `$.page.create()`를 사용한다.
- 그리드 selector와 `listTitle`의 grid ID를 일치시킨다.
- 조회 조건 폼은 `formSelector`로 연결한다.
- 초기 조회가 필요 없으면 `initialLoad: false`를 명시한다.
- 행 번호가 필요하면 `showRowNo: true`를 사용한다.
- 숫자 컬럼은 오른쪽 정렬한다.
- 컬럼 제목에는 다국어 키를 사용한다.
- 응답 필드명을 그리드 `field`에 그대로 사용한다.
- 상단 행 선택으로 하단 그리드를 조회하면 선택 행의 키를 하단 검색 폼에 설정한 뒤 `refresh()`를 호출한다.
- 상단 목록 재조회에 따른 종속 영역 초기화는 사용자와 확정한 시점·범위를 따른다. 초기화를 이유로 무관한 그리드나 표시 정보를 미리 비우지 않는다.
- 조회되지 않은 하단 그리드는 빈 데이터로 유지한다.

## 검색 기본값과 선택 항목

- 사용자 승인 기준: `common.select`의 ‘선택’은 사용자의 선택을 유도하는 항목이다. 조회 또는 특정 작업에서 필수일 수 있지만, 조회에서는 미선택을 전체 조회로 허용하고 다른 작업에서는 필수로 정할 수도 있다.
- ‘선택’이라는 표시만으로 해당 필드를 모든 작업에서 필수로 간주하지 않는다. 조회·생성·저장 등 동작별 확정된 필수조건과 화면·서버·SQL의 처리를 맞춘다.
- `common.all`의 ‘전체’는 해당 검색조건으로 범위를 제한하지 않는 의미다. SQL에서도 전체 조회 의미가 유지되어야 한다.
- 최초 렌더링의 기본값과 change 이벤트의 초기화 값은 별도로 확인한다. 기본값을 설정했어도 이벤트의 `.val('')`가 덮어쓸 수 있다.
- 빈 값 항목이 없는 select를 임의로 `.val('')`로 비우지 않는다. 기본값으로 초기화하는 업무라면 승인된 값을 사용하며, 임의의 첫 항목 선택 정책을 새로 만들지 않는다.
- 검색조건 표시 전환은 해당 필드의 라벨·입력·검색버튼·X 버튼까지 함께 처리한다. 숨긴 검색값을 비울지 유지할지는 기존 업무 기준을 따른다.
- 상위 조건에 종속된 목록과 선택값은 확정된 범위대로 갱신한다. 대학원 기준은 [대학원 계약](../contracts/graduate.md)을 따른다.

## 그리드 필터와 Excel 파일명

- 공통코드 표시 컬럼의 검색 필터는 텍스트 `input` 대신 `headerFilter: 'list'`로 목록에서 선택하도록 구성한다. 공통 그리드가 요구하는 값·표시명 매핑과 실제 응답값을 일치시킨다.
- 위 목록형 필터는 화면 그리드 컬럼 필터이며, Excel 프로그램 내부의 자동필터 설정을 뜻하지 않는다.
- 화면에서 지정하는 Excel 다운로드 파일명·시트명에도 다국어 메시지를 사용한다. 기존 공통 다운로드 API가 확장자를 붙이는지 확인하여 중복하지 않는다.
- 서버가 파일을 생성하면 [Controller Excel 계약](controller-style.md#excel-다운로드)을 함께 따른다. 문구 변경은 [메시지 계약](message-style.md)의 권한 범위를 따른다.

## 검색과 필수값 검증

- 필수 검색값은 `$('#searchForm').validate({ rules: { searchStdno: {required: true} } })`로 검사하고 조회 버튼 시작에서 `if (!searchValidator.form()) return;`으로 실행을 차단한다. 업무별 필수 필드는 해당 검색 계약에 맞춘다.
- 등록·수정 폼의 validator와 검색 폼의 validator는 각 폼에 맞게 분리한다.
- 단순 필수값을 직접 `if`로 비교하고 `setFieldError()`·메시지 생성·focus를 따로 조합하지 않는다. 기존 validator로 해결 가능한지 먼저 확인한다.
- 필드별 업무 오류가 `pageUtil.setFieldError()`로 표시되는 기존 흐름은 그 용도에 한해 유지한다. 정상 입력이나 해당 검색값 삭제 시 관련 오류를 공통 방식으로 제거한다.
- 화면 검증 후에도 서버에서 같은 필수값을 검사한다. 학생 로그인 시 본인 학번을 사용해야 하는 업무는 요청 학번 대신 서버의 로그인 학생 학번으로 처리하고, 담당자 조회는 선택한 학생 학번을 사용한다.

## 안내문과 안내 표시

- 안내문은 `customModal.noticeReg.open(options)`를 사용한다. options.param의 year·smt·gdntcCd를 모달 폼에 설정하고, 년도·학기·코드가 모두 있을 때 `/cmm/notice/list`를 GET으로 조회해 gdntcNm·gdntcCn을 표시한다.
- 공통 안내문 조회 `/cmm/notice/list`가 있으면 같은 기능의 페이지 전용 Controller·Service API나 별도 Swal·모달 template을 만들지 않는다.
- 공통 모달을 호출할 때 실제 년도·학기·안내문코드를 전달한다. 선택 목록이 비어 있는 경우에는 `init(ctx)`에서 옵션을 추가하고 `.val(gdntcCd).trigger('change.noticeReg')`까지 연결해야 조회된다. 호출 함수 이름만 재사용하고 옵션 초기화를 누락하지 않는다.
- 조회 전용 화면에서 등록 모달을 재사용할 때는 기존 `init(ctx)` 확장점에서 년도·학기·코드 변경을 막고 제목·내용을 읽기 전용으로 하며 저장 버튼을 숨긴다. 공통 등록 화면의 동작은 바꾸지 않는다.
- 고정 안내문은 기존 `alert alert-warning` 등 기준 HTML을 재사용한다. 다국어 값의 HTML 줄바꿈·공백을 표시해야 하면 해당 메시지의 실제 형식을 확인하고 `th:text`와 `th:utext`를 구분한다. 표시 코드의 변경 범위를 지키고, 메시지 파일은 직접 편집하지 않고 필요한 키·문구를 제공한다.

## 알림과 확인

- 단순 경고는 `toast.fire()`를 사용한다.
- 사용자 실행 확인은 `swal.fire()`를 사용한다.
- 확인창 결과의 `result.isConfirmed`를 검사한다.
- 취소하면 즉시 반환한다.
- 업무 메시지는 다국어 키를 사용한다.
- 단순 파일 누락이나 확장자 오류에 큰 확인창을 사용하지 않는다.

## Ajax

- 일반 업로드는 `pageUtil.ajaxUpload()`를 사용한다.
- `FormData`에는 실제 폼 요소를 전달한다.
- CSRF 문서에는 `document`를 전달한다.
- 성공 후 관련 그리드만 새로 조회한다.
- 공통 Ajax 유틸이 처리하는 응답을 중복 처리하지 않는다.
- 업무 예외가 HTTP 200과 `success: false`로 반환되는 호출은 `onSuccess` 첫 줄에서 `res.success`를 확인한다.
- 해당 호출에 `notify` 옵션이 없어 공통 오류 알림이 표시되지 않으면 `res.title`과 `res.message`로 실패 알림을 표시한 뒤 즉시 반환한다.
- 실패 응답에서 성공 알림과 그리드 갱신을 실행하지 않는다.
- 업로드 성공 후 상단 목록을 갱신하고 종속된 하단 목록을 초기화한다.

## 학생검색 연결 예시

아래는 학번·성명 검색 필드와 고정 대학구분 hidden 값이 있는 화면의 예시다. 학생을 선택하면 학번·성명을 반영하고, 검증이 연결된 학번 입력의 오류만 정리한다. 업무 조회는 조회 버튼에서 실행한다.

```javascript
function openSearchStudentPopup(param = {}) {
    pageModal.open('studentSearch', {
        param: {
            searchModalUnivSe: $('input[name="univSe"]').val().trim()
        },
        initValue: {
            ...param
        },
        onSelect: function (item) {
            // 선택한 학생의 학번·성명만 검색영역에 설정
            $('#searchStdno').val(item.gridItem1);
            $('#searchFlnm').val(item.gridItem2);
            pageUtil.clearFieldError($('#searchStdno'));
        }
    });
}
```

Enter 단건 검색은 fetchList('studentSearch', {searchModalUnivSe, searchModalText1})로 요청한다. 결과가 정확히 한 건이면 gridItem1·gridItem2를 검색영역에 설정하고 종료한다. 0건·여러 건이면 이름을 비우고 입력한 검색어로 위 팝업을 연다. X 버튼은 학번·성명과 해당 입력에 표시된 검증 오류를 비운다. 업무 데이터 조회·폼 초기화·그리드 갱신은 조회 버튼의 명시적 처리에 둔다.

## 안내문 옵션·조회 예시

아래 year·smt·gdntcCd·gdntcNm은 호출부에서 확정한 년도·학기·안내문 코드·표시명이다. 선택 옵션이 비어 있을 수 있고 조회 전용으로 사용할 때의 예시다.

```javascript
customModal.noticeReg.open({
    param: {
        year: year,
        smt: smt,
        gdntcCd: gdntcCd
    },
    lockGdntcCd: true,
    init: function (ctx) {
        // 안내문 코드 옵션을 구성하고 실제 내용 조회 연결
        const select = ctx.find('#gdntcCd');
        const option = select[0].ownerDocument.createElement('option');
        option.value = gdntcCd;
        option.textContent = gdntcNm;
        select.find('option:not(:first)').remove();
        select.append(option).val(gdntcCd).trigger('change.noticeReg');

        // 조회용 모달의 검색 조건·내용 변경과 저장 제한
        ctx.find('#year, #smt, #gdntcCd').prop('disabled', true);
        ctx.find('#gdntcNm, #gdntcCn').prop('readonly', true);
        ctx.find('#noticeRegSaveBtn').hide();
    }
});
```

공통 모달은 param 반영과 change·저장 이벤트 연결, 최초 조회를 수행한 다음 호출부 init(ctx)를 실행한다. 따라서 선택 옵션이 아직 없으면 최초 코드 설정만으로 조회가 완성되지 않는다. 옵션을 만든 뒤 change.noticeReg를 발생시키는 단계가 필요하다. 공통 등록 모달 자체의 동작을 변경하지 않는다.

## 구현 차이의 적용

공통 주석·기능 묶음·빈 줄·줄바꿈은 common의 템플릿 예제로 확인한다. 검색 validator와 수동 필드 오류 처리가 혼재한 영역은 현재 요청 계약을 확인하되, 발견한 한 구현을 전역 예외나 전체 교체 근거로 쓰지 않는다.
