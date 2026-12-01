# Controller 작성 규칙

공통 Java 형식은 [java-style.md](java-style.md), 계층·응답·예외 선택은 [design-decisions.md](design-decisions.md)를 확인한다. 아래 MVC 예제는 해당 구조를 쓰는 작업에만 적용한다.

## 역할과 기본 구조

- Controller·Service 구조를 쓰는 프로젝트에서는 요청 바인딩·확정된 서버값·Service 호출·모델과 응답 구성을 구분하여 읽히게 작성한다. 업무 검증과 저장의 실제 책임 위치는 프로젝트 규칙을 따른다.
- Spring MVC를 쓰는 경우 기존 프로젝트의 Controller·요청 매핑·응답·주입 방식을 따른다. 예제 때문에 다른 프로젝트에 같은 프레임워크를 도입하지 않는다.
- 메서드는 화면 진입·목록·상세·등록·수정·삭제·추가 기능 등 같은 역할끼리 묶는다. 기존 파일의 사용자 작성 순서는 유지한다.

## 화면 초기 데이터 준비

1. 화면 전용 선택 목록을 만들고 모델에 연결한다.
2. 여러 분류의 공통코드는 일괄 API가 있다면 한 번 조회한다.
3. 필요한 조직·분류 등 공통 목록을 조회한다.
4. 검색 요청 DTO에 확정된 기본값을 설정하고 모델에 연결한다.
5. 나머지 화면 초기값을 설정한 뒤 템플릿을 반환한다.

- 필요한 단계만 작성한다. 자동 조회·기본 검색 상태·사용자별 선택값은 요구사항 없이 추가하지 않는다.
- 각 묶음 앞에는 목적 주석, 묶음 사이에는 빈 줄을 둔다.
- 선택 목록을 긴 `model.addAttribute(... List.of(...))` 한 줄 안에 숨기지 않는다. 목록 지역변수를 먼저 만들고 바로 다음 줄에 모델과 연결한다.
- 짧은 코드·명칭 Builder는 항목마다 한 줄로 둔다. 일반적인 복합 Builder는 단계별 줄바꿈을 적용한다.

```java
// 조회날짜 구분 목록 설정
List<CodeResponse> dateTypeList = List.of(
    CodeResponse.builder().code("requestDate").name(messages.get("record.requestDate")).build(),
    CodeResponse.builder().code("processDate").name(messages.get("record.processDate")).build()
);
model.addAttribute("dateTypeList", dateTypeList);

// 화면에서 사용하는 코드 분류 일괄 조회
Map<String, List<CodeResponse>> codeGroup = codeService.selectCodeGroups(
    CodeGroupRequest.builder()
        .classifications(List.of("RECORD_TYPE", "RECORD_STATUS"))
        .build()
);

// 신청상태 선택 목록
model.addAttribute("statusList", codeGroup.get("RECORD_STATUS"));

// 검색 기본값 설정
RecordDto.SearchRequest searchDto = new RecordDto.SearchRequest();
searchDto.setSearchTenantId(tenantId);
model.addAttribute("search", searchDto);
```

- 이 예제의 서비스·메시지 API 명칭은 형식 설명용이다. 실제 코드에서는 해당 프로젝트의 기존 일괄 조회·메시지 API를 사용한다.
- 응답 계약상 존재하는 코드 그룹에 요구되지 않은 `getOrDefault(..., List.of())`를 추가해 누락을 숨기지 않는다. 빈 결과 정책이 필요하면 계약·업무 요구를 확인한다.
- 비슷한 목록 API도 의미를 구분한다. 상위 조직만 조회하는 API와 하위 분류까지 포함한 API를 이름이 비슷하다는 이유로 바꾸지 않는다.

## 요청·응답

- HTTP method·상태·본문·헤더는 프로젝트와 기존 클라이언트 계약을 확인한다. REST 관례를 이유로 회사의 기존 `.do` 요청을 일괄 변경하지 않는다.
- HTML 폼과 JSON 요청을 구분하여 바인딩한다. 폼 요청을 임의로 JSON 방식으로 바꾸지 않는다.
- 목록 검색은 `searchDto`, 단건 키는 `keyDto`, 일반 저장은 `dto`처럼 역할이 보이게 명명한다.
- 반환 형태는 프로젝트 계약을 따른다. 직접 응답이면 불필요한 임시 변수 없이 반환할 수 있다. 래퍼를 쓰는 경우 결과 타입을 명시하여 구성하고 기존 성공 메시지를 사용한다.
- 파일 요청 파라미터·업무 DTO의 구성은 기존 공통 파일 계약을 따른다. 파일 정보가 없는 API에 파일 DTO를 추가하지 않는다.
- 세션·인증에서 가져와야 할 신원·권한·처리자 값을 hidden input으로 신뢰하지 않는다.
- 화면 초기값 설정과 매 요청의 강제 덮어쓰기를 구분한다. 범위 식별값을 임의의 고정값으로 덮어쓰지 않는다.

## 다운로드

- 기존 Excel·파일 응답 유틸을 사용하고 파일명·시트명·헤더를 화면 언어에 맞춘다.
- 다운로드 코드값을 표시명으로 바꿔야 하는지 확인한다. 화면 formatter만으로 Excel까지 번역된다고 가정하지 않는다.
- 앞자리 0이 필요한 식별번호는 텍스트로 보존한다.
- 파일 부재·다운로드 권한 오류의 응답은 기존 업무 정책을 따른다. 모든 예외를 임의로 404로 변환하지 않는다.

