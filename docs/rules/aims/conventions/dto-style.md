# AIMS DTO·바인딩 계약

클래스·필드 주석·빈 줄·타입 표현은 [common/dto-style.md](../../common/dto-style.md)와 [common/java-style.md](../../common/java-style.md)를 적용한다. 아래 모델 구조·명명·바인딩은 기존 AIMS 규칙의 선택이다.

## 현재 선택 요약

| 항목 | 현재 선택 | 적용 범위 | 근거 | 이유·재검토 조건 |
| --- | --- | --- | --- | --- |
| DTO 묶음 | private 생성자의 기능별 최상위 DTO와 public static 요청·응답 클래스 | 해당 업무 DTO | 기존 규칙·조회 요청/응답 분석 | 회사 참조·매핑 구조 유지. 구성 변경 시 확인 |
| 요청 생성 | 역할별 기본 생성자·Setter 또는 Builder | 요청·저장 모델별 | 기존 규칙 | 실제 바인딩·생성 경로 보존 |
| 첨부파일 | AtchFileDto.UploadRequest 별도 요청 | 파일 업무 | 기존 규칙 | 공통 fragment·배열 계약 보존 |

## 클래스 이름

- 목록 검색 조건은 `SearchRequest`로 작성한다.
- 단건 키 요청은 `KeyRequest`로 작성한다.
- 일반 등록·수정 요청은 `Request`로 작성한다.
- 목록 응답은 `ListResponse` 또는 화면 역할이 드러나는 응답명으로 작성한다.
- 상세 응답은 `DetailResponse`로 작성한다.
- 기능별 응답은 `UploadResponse`, `AccountResponse`처럼 역할이 드러나는 이름을 사용한다.
- DB 저장 전용 DTO는 `AccountMasterRequest`, `UploadHistoryRequest`처럼 대상 역할이 드러나게 작성한다.
- `AccountSearchRequest`처럼 불필요하게 긴 이름을 만들지 않는다.

## 필드 이름

- 검색 조건 필드에는 `search` 접두사를 사용한다.
- DB 컬럼명은 카멜 케이스로 변환한다.
- 약어는 DB 컬럼의 의미와 프로젝트 표기를 유지한다.
- `UNIV_SE`는 `univSe`, `BANK_CD`는 `bankCd`, `VR_ACTNO`는 `vrActno`로 작성한다.
- `HSTRY_SN`은 `hstrySn`, `TRGT_NOCS`는 `trgtNocs`, `NML_NOCS`는 `nmlNocs`로 작성한다.
- `ERR_NOCS`는 `errNocs`, `ULD_YN`은 `uldYn`, `ATCH_FILE_ID`는 `atchFileId`로 작성한다.
- 같은 값을 `uploadSe`, `uploadType`처럼 계층마다 다르게 부르지 않는다.

## 통합 학과 필드

- 학과·전공을 하나의 통합 학과로 사용하는 화면에 적용한다. 별도 학과·전공이 필요한 업무를 일괄 변경하지 않는다.
- 통합 검색코드는 `deptMjrCd` 또는 검색 DTO의 `searchDeptMjrCd`, 통합 표시명은 `deptMjrNm`을 사용한다. SQL 출력명은 `DEPT_MJR_NM`으로 연결한다.
- 실제 테이블의 `DEPT_CD`, `MJR_CD`와 필요한 요청 필드는 유지한다. 통합 검색코드를 사용하는 조회에서는 두 코드가 필요한 조건에 빠짐없이 전달되는지 확인한다.
- 통합 학과 목록은 [Controller 학과·전공 계약](controller-style.md#학과전공-조회), 코드 뷰와 별칭은 [Mapper 계약](mapper-xml-style.md#코드-테이블뷰-별칭)을 따른다.

## Lombok

- 폼·검색 요청, Java에서만 구성하는 저장 요청, MyBatis로 채우는 응답을 구분한다. 각 역할의 애너테이션·생성자 범위는 아래 규약을 적용한다.
- 단순 요청 DTO에는 `@Getter`, `@Setter`, `@NoArgsConstructor`를 사용한다.
- Builder가 필요한 저장용 DTO에는 `@Builder` 또는 `@SuperBuilder`를 사용한다.
- 상속 DTO에서 Builder가 필요하면 부모와 자식 모두 `@SuperBuilder`를 사용한다.
- 응답 생성이나 MyBatis 매핑에 필요한 생성자 범위만 연다.
- 상속 DTO에는 `@EqualsAndHashCode(callSuper = true)` 등 상속 의도를 명시한다.
- 사용하지 않는 Lombok 애너테이션을 관성적으로 추가하지 않는다.
- Controller가 `new`로 직접 생성하거나 Spring, Jackson, MyBatis가 직접 생성하는 DTO에는 접근 가능한 기본 생성자를 둔다.
- Service에서 Builder로만 만들고 Mapper 입력으로만 사용하는 저장 DTO에는 불필요한 `@Setter`와 기본 생성자를 추가하지 않는다.
- `@AllArgsConstructor`는 전체 필드 생성자를 실제로 사용할 때만 추가한다.
- `@SuperBuilder`를 사용한다는 이유만으로 `@AllArgsConstructor`를 추가하지 않는다.
- 상속하지 않는 DTO에는 `@EqualsAndHashCode(callSuper = true)`를 사용하지 않는다.

## 상속

- 여러 요청 또는 응답에 실제로 반복되는 필드가 있을 때만 공통 부모 클래스를 만든다.
- 여러 목록 응답에 공통 필드가 반복되면 부모 응답 클래스의 이름을 `Response`로 작성하고, 기능별 응답 클래스가 `Response`를 상속하게 한다.
- 학년, 학번, 성명, 학과명처럼 여러 응답에서 함께 사용하는 필드는 각 기능별 응답에 중복 선언하지 않고 공통 `Response`에 선언한다.
- 대학구분과 은행코드처럼 같은 의미로 반복되는 필드는 공통 `Request`에 둘 수 있다.
- 공통 필드가 있다는 이유만으로 역할이 다른 DTO를 억지로 상속시키지 않는다.
- 파일 업로드 DTO를 업무 요청 DTO의 부모로 만들지 않는다.
- 화면 폼 요청과 첨부파일 요청은 Controller 파라미터에서 별도로 받는다.

## Enum 코드 바인딩

- 상세 조회는 키 확인 → Mapper 조회 → 결과 부재 확인 → 응답의 applyCodes() → 관련 데이터 조합 순서로 처리한다. applyCodes()는 enum을 화면 바인딩용 코드 문자열로 옮기며 DB 조회·다국어 표시명 조회는 하지 않는다.
- Grade·Gender 등 기존 enum 필드와 실제 컨트롤이 사용하는 코드 필드를 유지한다. 예를 들어 grade·gender에는 gradeCode·genderCode를 대응시킨다. 업무가 scyr·gndr 같은 이름을 쓰면 그 이름을 유지한다.
- Service의 단건 조회 후 DTO의 `applyCodes()`를 호출한다. HTML의 코드 기반 select/radio는 이 코드 필드와 기존 `gradeList`·`genderList`를 사용하고, 조회 전용이면 비활성화한다.
- 목록의 표시명은 필요한 경우 `CodeUtils.getText()`로 처리한다. 상세 코드 바인딩과 목록 표시명 변환을 같은 처리로 간주하지 않는다.
- 현재 화면의 컨트롤과 응답 사용처를 확인해 필요한 코드·명칭 필드만 둔다. `applyCodes()`에 다국어 조회 서비스나 업무 로직을 넣지 않는다.

### 바인딩 예시

다음은 응답 클래스 안의 메서드 본문과 단건 조회의 후처리 발췌다. grade·gender는 기존 enum, 코드 필드는 String이라는 조건의 예시이며 업무별 이름을 바꾸는 근거가 아니다.

```java
// 응답의 applyCodes() 본문: 화면에 전달할 코드 연결
this.gradeCode = this.grade != null ? this.grade.getCode() : "";
this.genderCode = this.gender != null ? this.gender.getCode() : "";
```

```java
// 단건 조회 결과가 없으면 코드 바인딩 전에 반환
if (detailDto == null) {
    throw new ApiBizException("error.not.found");
}
detailDto.applyCodes();
```

폼 검색 요청은 @Getter·@Setter·@NoArgsConstructor로 바인딩하고, Java에서 Builder로만 만드는 저장 요청은 별도 Builder 구성으로 둔다. 저장 요청의 편의를 위해 폼 요청에 불필요한 생성자·상속을 추가하지 않는다.

## 타입과 포맷

- DB 날짜 응답은 프로젝트 표준 날짜 타입을 사용한다.
- 화면 출력 형식이 정해졌으면 `@JsonFormat`으로 명시한다.
- 건수와 순번은 DB 컬럼 타입과 기존 코드에 맞는 숫자 타입을 사용한다.
- 앞자리 `0`이 중요한 값은 문자열로 유지한다.
