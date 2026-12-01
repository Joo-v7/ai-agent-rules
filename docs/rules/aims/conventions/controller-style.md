# AIMS Controller·화면 진입 계약

기본 Java·모델 준비 형식은 [common/java-style.md](../../common/java-style.md)와 [common/controller-style.md](../../common/controller-style.md), 주입과 응답·공통 API는 이 문서의 기존 AIMS 규약을 따른다.

## 클래스와 선언

- `@Controller`, 클래스 단위 `@RequestMapping`, `@RequiredArgsConstructor`를 사용한다.
- 필요한 서비스만 `private final` 필드로 주입한다. 업무에서 사용하지 않는 서비스·Logger·유틸은 추가하지 않는다.
- 화면 전용 고정값은 의미 주석과 함께 `private static final`로 선언한다. 예시의 대학구분을 다른 화면에 무조건 복사하지 않는다.
- 클래스 JavaDoc에는 메뉴 계층·화면명과 `컨트롤러 클래스`를 적고, 작성자·작성 시기는 프로젝트 작성자 규칙을 따른다.

## 화면 진입 메서드의 처리 순서

1. 화면 전용 선택 목록을 생성하고 모델에 연결한다.
2. 필요한 공통코드를 일괄 조회하고 각 모델에 연결한다.
3. 학과·전공 등 공통 모듈의 목록을 조회한다.
4. 검색 DTO를 생성하여 기본값을 설정하고 `search` 모델로 전달한다.
5. 화면에서 필요한 나머지 초기값을 설정하고 템플릿 경로를 반환한다.

- 필요한 단계만 작성하며, 사용하지 않는 목록·모델 속성을 추가하지 않는다.
- 화면 진입 메서드는 초기 데이터만 준비한다. 신청 가능 여부 검증이나 저장 업무를 섞지 않는다.
- 검색 기본값은 실제로 확정된 값만 설정한다. 자동 조회·추가 기본값을 임의로 넣지 않는다.

## 화면 전용 선택 목록

- 코드·표시명을 직접 구성하는 선택 목록은 `List<CmmBaseDto.CodeResponse>` 지역변수로 먼저 선언한다.
- 목록명과 모델 속성명은 `dateTypeList`처럼 `List` 접미사를 사용한다.
- `List.of(`와 닫는 괄호는 별도 줄에 두고, 코드·명칭만 설정하는 짧은 Builder는 항목마다 한 줄로 작성한다.
- 표시명은 `messageSource.getMessage(...)`로 가져온다. 번역문을 Java에 직접 작성하지 않는다.
- 목록을 만든 바로 다음에 `model.addAttribute("목록명", 목록변수)`로 연결한다.

```java
// 조회날짜 구분. 셀렉트
List<CmmBaseDto.CodeResponse> dateTypeList = List.of(
    CmmBaseDto.CodeResponse.builder().cdId("aplyDt").cdNm(messageSource.getMessage("sim.dualmng.aplyDt")).build(),
    CmmBaseDto.CodeResponse.builder().cdId("prcsDt").cdNm(messageSource.getMessage("sim.dualmng.prcsDt")).build()
);
model.addAttribute("dateTypeList", dateTypeList);
```

## 공통코드 일괄 조회와 모델 연결

- 여러 코드 분류는 `cmmBaseService.codeMultiList()` 한 번으로 조회한다. 분류마다 `codeList()`를 반복 호출하지 않는다.
- 요청은 `CmmBaseDto.CodeMultiRequest.builder().cdClsfList(...).build()`로 만들고, Builder 호출은 단계마다 줄을 나눈다.
- 반환값은 `Map<String, List<CmmBaseDto.CodeResponse>> codeGroup`에 받는다.
- 각 모델은 `codeGroup.get("코드분류")`로 연결하고, 해당 필드의 목적 주석을 바로 위에 쓴다.
- 코드 부가정보 필터가 필요하면 조회한 목록에 적용한다. 필터 때문에 별도 코드 조회를 추가하지 않는다.
- 필터의 문자열 비교는 `"값".equals(code.get필드())` 형태로 작성한다.
- 요구사항에 없는 `getOrDefault(..., List.of())`나 추가 코드 유효성 검사를 임의로 넣지 않는다. 빈 코드 그룹의 별도 처리가 필요하면 공통 API의 동작과 업무 요구사항을 먼저 확인한다.

```java
// 공통코드 여러건 쿼리 하나로 호출
Map<String, List<CmmBaseDto.CodeResponse>> codeGroup = cmmBaseService.codeMultiList(
    CmmBaseDto.CodeMultiRequest.builder()
        .cdClsfList(List.of("MJR_SE", "APLY_STTS"))
        .build()
);
// 전공구분. 복수전공·부전공 공통코드 셀렉트
model.addAttribute("mjrSeList", codeGroup.get("MJR_SE").stream()
    .filter(code -> "dualapply".equals(code.getCdVl1()))
    .toList()
);
// 신청상태. 공통코드 셀렉트
model.addAttribute("aplySttsList", codeGroup.get("APLY_STTS"));
```

## 학과·전공 조회

- 학과와 전공을 포함한 목록은 `haksaService.deptListAll()`, 학과 기준 목록은 `haksaService.deptList()`로 조회한다.
- `HaksaDto.CodeRequest`에는 해당 업무에 필요한 대학구분·상위 코드만 전달한다. 조회조건의 업무 의미를 확인하지 않고 값을 복사하지 않는다.
- 코드 조회 요청과 모델 연결이 한 번인 단순 호출은 한 줄로 작성한다.

```java
// 학과 공통모듈 리스트 (전체)
model.addAttribute("deptAllList", haksaService.deptListAll(HaksaDto.CodeRequest.builder().searchCodeUnivSe(UNIV_SE).build()));
// 학과 공통모듈 리스트 (학과기준)
model.addAttribute("deptList", haksaService.deptList(HaksaDto.CodeRequest.builder().searchCodeUnivSe(UNIV_SE).searchCodeCdId("0000").build()));
```

## 화면 진입 메서드 조합 예시

- 아래 예시는 복수전공/부전공 관리 화면의 선언·호출·주석·줄바꿈을 설명한다. 메시지 키·기본값·필터는 다른 화면의 공통 업무조건이 아니다.
- 메서드 본문은 8칸, 여러 줄 호출의 인자는 12칸, 그 안의 Builder 체인은 16칸으로 들여쓴다.

```java
/**
 * 복수전공/부전공 관리 화면
 * @param model 화면 데이터
 * @return 복수전공/부전공 관리 화면
 */
@GetMapping
public String dualmng(ModelMap model) {
    // 조회날짜 구분. 셀렉트
    List<CmmBaseDto.CodeResponse> dateTypeList = List.of(
        CmmBaseDto.CodeResponse.builder().cdId("aplyDt").cdNm(messageSource.getMessage("sim.dualmng.aplyDt")).build(),
        CmmBaseDto.CodeResponse.builder().cdId("prcsDt").cdNm(messageSource.getMessage("sim.dualmng.prcsDt")).build()
    );
    model.addAttribute("dateTypeList", dateTypeList);

    // 공통코드 여러건 쿼리 하나로 호출
    Map<String, List<CmmBaseDto.CodeResponse>> codeGroup = cmmBaseService.codeMultiList(
        CmmBaseDto.CodeMultiRequest.builder()
            .cdClsfList(List.of("MJR_SE", "APLY_STTS"))
            .build()
    );
    // 전공구분. 복수전공·부전공 공통코드 셀렉트
    model.addAttribute("mjrSeList", codeGroup.get("MJR_SE").stream()
        .filter(code -> "dualapply".equals(code.getCdVl1()))
        .toList()
    );
    // 신청상태. 공통코드 셀렉트
    model.addAttribute("aplySttsList", codeGroup.get("APLY_STTS"));

    // 학과 공통모듈 리스트 (학과기준)
    model.addAttribute("deptList", haksaService.deptList(HaksaDto.CodeRequest.builder().searchCodeUnivSe(UNIV_SE).searchCodeCdId("0000").build()));

    // 검색옵션 기본 셋팅
    SimDualmngDto.SearchRequest searchDto = new SimDualmngDto.SearchRequest();
    searchDto.setSearchUnivSe(UNIV_SE);
    searchDto.setSearchAplyStts("001"); // 신청상태 : 신청
    model.addAttribute("search", searchDto);
    model.addAttribute("univSe", UNIV_SE);

    // 학생검색 초기값 설정
    model.addAttribute("disabled", false);
    model.addAttribute("searchFlnm", "");
    return "pages/ubm/sim/stdchg/dualmng";
}
```

## 검색 DTO와 고정 업무값

- 검색조건 DTO는 `SearchRequest searchDto`, 단건 키 요청은 `KeyRequest keyDto`, 일반 저장 요청은 `Request dto`로 명명한다.
- 대학구분 등 화면 초기값은 페이지 진입 시 DTO에 설정한다. 목록 API에서 요청의 검색조건을 고정값으로 다시 덮어쓰지 않는다.
- 저장·수정·삭제 API에서 필요한 서버 고정값 처리와 권한 확인은 해당 업무의 확정된 요구사항을 따른다.
- hidden input은 화면 전달용이며, 서버가 신뢰할 사용자 신원·권한의 근거로 삼지 않는다.
- `search` 모델에 검색 DTO를 넣고, 화면에 별도로 필요한 대학구분은 `univSe` 모델로 전달한다.
- 템플릿 반환값은 실제 템플릿 경로와 일치시킨다.

## API 요청과 응답

- 각 데이터 API에 `@ResponseBody`를 붙인다.
- 목록·상세 조회는 `@GetMapping`, 일반 폼 요청은 `@ModelAttribute`로 받는다.
- 목록·상세의 서비스 결과는 타입이 명확한 `data` 지역변수에 받고 `ApiResultDto.successData(data)`로 반환한다.
- 등록·실행은 `@PostMapping`, 수정은 `@PutMapping`, 삭제는 `@DeleteMapping`으로 선언한다.
- JSON 행 목록을 저장할 때는 `@RequestBody List<...> dtoList`로 받는다. 폼 요청까지 JSON 방식으로 바꾸지 않는다.
- 저장 API는 서비스 호출 후 `ApiResultDto<Void>`를 반환하고 성공 문구는 기존 공통 메시지를 사용한다.
- 등록은 `success.reg`, 수정은 `success.mod`, 삭제는 `success.del`, 기타 처리는 확정된 공통 처리 메시지를 사용한다.
- Controller는 요청 바인딩·확정된 서버값 설정·서비스 호출·응답 생성만 담당한다. 업무 검증과 상태 변경은 Service에 둔다.
- 예제의 로그만 남기는 미구현 메서드를 업무 처리로 복사하지 않는다.

```java
@GetMapping("/list")
@ResponseBody
public ApiResultDto<List<ExampleDto.Response>> selectExampleList(@ModelAttribute ExampleDto.SearchRequest searchDto) {
    List<ExampleDto.Response> data = exampleService.selectExampleList(searchDto);
    return ApiResultDto.successData(data);
}

@GetMapping("/view")
@ResponseBody
public ApiResultDto<ExampleDto.DetailResponse> selectExample(@ModelAttribute ExampleDto.KeyRequest keyDto) {
    ExampleDto.DetailResponse data = exampleService.selectExample(keyDto);
    return ApiResultDto.successData(data);
}

@PostMapping("/write")
@ResponseBody
public ApiResultDto<Void> insertExample(@ModelAttribute ExampleDto.Request dto, @ModelAttribute AtchFileDto.UploadRequest fileDto) {
    exampleService.insertExample(dto, fileDto);
    return ApiResultDto.success("Success", messageSource.getMessage("success.reg"));
}
```

## 첨부파일

- 업무 요청 DTO와 `AtchFileDto.UploadRequest fileDto`는 별도 파라미터로 받는다. 서로 형변환하거나 파일 배열을 임의로 다시 조립하지 않는다.
- 첨부파일이 없는 API에는 파일 DTO를 추가하지 않는다.
- 파일 응답 API는 `ResponseEntity`로 본문·콘텐츠 타입·파일명을 설정한다.
- 파일이 없을 때의 응답과 예외 처리는 해당 업무의 확정된 정책을 따른다. 모든 예외를 임의로 404로 바꾸지 않는다.

## Excel 다운로드

- Excel 생성에는 기존 `ExcelUtils.builder()`를 사용한다.
- 파일명에는 Controller에서 `.xlsx` 확장자를 붙인다.
- 시트명과 파일명은 다국어 메시지를 사용한다.
- 업로드 양식의 헤더는 업로드 파싱 헤더와 일치시킨다.
- 코드값·식별번호는 앞자리 0을 보존하는 텍스트 형식을 사용한다.

## 표현의 적용

선택 목록을 별도 List로 준비하고 바로 모델에 연결하는 형태, 짧은 코드·명칭 Builder 한 항목 한 줄과 일반 Builder 체인의 차이는 common Controller 문서를 따른다. 위 예제의 실제 타입·공통 API·모델명·응답 계약은 AIMS 기준이다. 작업별 코드 부가정보·기본값은 예제의 고정 정책이 아니다.

## 완료 전 문서 기준 점검

- 공통코드가 일괄 조회되고 필요한 코드 분류가 모두 포함되어 있는가?
- 화면 전용 목록이 별도 List로 선언되고 올바른 모델명으로 연결되는가?
- 코드 부가정보 필터와 검색 기본값은 확정된 요구사항과 같은가?
- 학과 조회 조건·템플릿 경로·HTML에서 읽는 모델명이 일치하는가?
- 조회 DTO·서비스 반환값·응답 제네릭 타입이 일치하는가?
- common 형식에 위 공통 API·바인딩·모델 연결 계약을 맞췄는가?
- 기존 코드와 다른 업무 처리 또는 추가 방어 로직을 임의로 넣지 않았는가?
