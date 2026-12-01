# DTO 작성 스타일과 확인 기준

## 적용 범위

DTO의 이름·필드·주석을 읽기 좋게 작성하는 기준이다. class·record, 중첩·별도 파일, 요청·응답 분리 방식, Builder·Setter·생성자·상속·변환 위치는 [설계 선택](design-decisions.md)과 프로젝트 규칙을 따른다. 필드가 비슷하다는 이유만으로 기존 구조를 합치거나 공통 부모를 추가하지 않는다.

## 기본 서식

클래스 역할·작성자 메타데이터는 [java-style.md](java-style.md)를 따른다. 각 DTO 필드 바로 위에는 `/** 의미 */` 한 줄 주석을 작성한다. 필드 주석·애너테이션·선언을 한 묶음으로 두고 다음 필드 앞에 빈 줄을 넣지 않는다.

다음은 기존 Algosteady 응답 구성을 유지하며 서식만 설명하는 예시다. Builder·접근 범위·별도 파일 구조를 공통으로 강제하는 예제가 아니다. 메타데이터는 기존 정보를 보존하고 신규 작성 시 프로젝트 정책을 적용한다.

```java
/**
 * 변경 요청에 사용할 CSRF 토큰과 헤더 이름
 *
 * @author Joo
 * @since 2026.01
 */
@Getter
@Builder
@AllArgsConstructor(access = AccessLevel.PRIVATE)
public class CsrfTokenResponseDto {

    /** CSRF 토큰을 전달할 요청 헤더 이름 */
    private String headerName;
    /** CSRF 토큰 */
    private String token;
}
```

이 서식은 DTO에 적용한다. Entity의 필드 간격이나 내부 record 선언을 같은 구조로 바꾸지 않는다.

## 이름과 의미

- 대상·역할이 드러나는 이름을 사용한다. 의미 없는 DataDto·TempDto처럼 임시 이름으로 책임을 숨기지 않는다.
- SearchRequest·KeyRequest·ListResponse, search 접두사, DB 약어의 camel case 변환은 해당 프로젝트가 채택한 명명 규약을 따른다.
- 계층을 연결하는 동일 값은 명칭·바인딩을 일관되게 유지한다. 외부 API와 DB의 이름이 다른 기존 매핑 계약을 이름 통일만을 위해 바꾸지 않는다.
- 코드·표시명·계산값·현재 사용자·실제 처리자·조회 대상을 구분한다. 복합 키·IP·일시·허용값은 확인한 의미만 적는다.
- 화면에 숨겨진 필드라도 API·저장·검증에서 사용하는지 확인한다. 표시 모양만 바꾸며 코드값이나 저장 의미를 변경하지 않는다.

## 타입·생성 경로

- DB·JDBC·JSON·폼의 실제 값과 바인딩 경로를 확인한다. 앞자리 0이 필요한 식별번호는 숫자로 바꾸지 않는다.
- 날짜·시간·문자열 날짜·DATE·TIMESTAMP를 구분하고 표시 형식과 저장 타입을 혼동하지 않는다. 시간 포함 값을 표시 형식만 보고 LocalDate로 바꾸지 않는다.
- 기본 생성자·setter·전체 생성자·Builder는 실제 생성·매핑에 필요한 범위만 둔다. Builder 생성 성공으로 JSON 역직렬화 성공을 대신하지 않는다.
- 이미 사용하는 상속 Builder는 부모·자식 규약을 맞춘다. 상속하지 않는 DTO에 상속용 equals/hashCode 설정을 추가하지 않는다.
- enum 코드·표시명 변환이 있다면 실제 컨트롤·목록·다운로드의 사용 필드를 확인한다. 변환 책임과 위치는 프로젝트 계약을 따른다.
- 입력 제한·기본값·null·빈 목록·파일 요청 구성은 실제 사용처를 확인한다. 다른 DTO의 정책을 형식 예제로부터 복사하지 않는다.

