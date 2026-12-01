# Java 작성 스타일

## 이름·타입·선언

- 이름·분기·주석 문체·분리 판단은 [code-style.md](code-style.md)를 따른다.
- 클래스는 역할이 드러나는 PascalCase, 변수·메서드는 camelCase, 상수는 UPPER_SNAKE_CASE로 작성한다.
- 제품·테스트 코드 모두 Java의 `var` 대신 실제 타입과 제네릭 타입을 명시한다. Object·raw collection·불필요한 캐스팅으로 타입을 숨기지 않는다. 다이아몬드 연산자와 명확한 람다 매개변수 추론은 허용한다.
- 새 구간은 공백 4칸, 선언과 같은 줄의 여는 중괄호를 기본으로 한다. 기존 파일의 명시적 형식은 보존한다.
- 애너테이션은 한 줄에 하나씩 작성한다. 필요한 import를 명시하며 새 와일드카드 import를 추가하지 않는다.
- 사용하지 않는 import·주입 필드·setter·Logger는 추가하지 않는다. 처리 제거 후 실제로 사용하지 않게 된 항목은 변경 범위에서 정리한다.
- Lombok 사용 여부·생성자 접근 범위·주입 방식은 프로젝트 선택이다. 초기화·검증·방어적 복사가 있는 생성자를 단순 대입 생성자로 바꾸지 않는다.
- 인터페이스·구현체를 사용하는 경우 시그니처와 JavaDoc의 의미를 맞춘다. 그 형식을 다른 프로젝트에 도입하는 근거로 삼지 않는다.

## 클래스 JavaDoc

Java 클래스는 짧은 역할 설명을 여러 줄 JavaDoc으로 작성하고 애너테이션보다 앞에 둔다. 설명과 메타데이터 사이에는 빈 `*` 줄을 둔다. 인터페이스·enum·record도 타입 역할을 같은 문체로 설명하되 기존 내부 모델의 선언 구조는 보존한다.

```java
/**
 * OAuth 로그인·세션·API 접근 설정
 *
 * @author Joo
 * @since 2026.01
 */
@Configuration
@RequiredArgsConstructor
public class SecurityConfig {
}
```

- `/**`로 시작하고 `*/`로 닫는다. 끝에 별표를 추가한 `**/` 형식을 사용하지 않는다.
- 위 작성자와 연월은 형식 예시다. 실제 작성자·신규 파일의 연월은 프로젝트 규칙을 적용한다. 회사의 작성자 표기를 Joo로 바꾸지 않는다.
- 기존 `@author`·`@since`는 보존한다. 없는 최초 작성자·연월을 추측하거나 수정할 때마다 `@since`를 갱신하지 않는다.
- `@since`의 공식 의미는 해당 요소가 처음 도입된 릴리스다. 최초 작성 연월을 쓰는 프로젝트는 그 관례를 프로젝트 문서에 명시한다.
- 중첩 타입의 동일 메타데이터까지 반복할지는 기존 프로젝트 구성을 따른다. DTO 필드 서식은 [dto-style.md](dto-style.md)의 예제로 확인한다.

근거: [Oracle JavaDoc 명세](https://docs.oracle.com/en/java/javase/26/docs/specs/javadoc/doc-comment-spec.html)의 author·since·Traditional Documentation Comments. 태그 문법과 프로젝트의 메타데이터 정책을 구분한다.

## 메서드 JavaDoc

업무 메서드·인터페이스 메서드·분리한 검증·DTO 변환은 목적과 실제 입력·반환 의미를 설명한다. 자명한 getter를 설명하려고 수동 메서드를 추가하지 않는다. 인자가 없으면 `@param`, void면 `@return`을 쓰지 않는다.

```java
/**
 * 신청내역 목록 조회
 * @param searchDto 목록 조회조건
 * @return 조회조건에 해당하는 신청내역
 */
List<RecordDto.ListResponse> selectRecordList(RecordDto.SearchRequest searchDto);
```

## 필드 선언 위치

- `@Value` 등 설정 주입 필드는 생성자 주입 의존성보다 위에 둔다. 두 블록 사이에는 빈 줄을 둔다.
- 생성자로 주입하는 `private final` 의존성은 빈 줄 없이 연속 선언한다. 필드를 메서드 사이에 끼워 넣지 않는다.
- 초기화한 자원·일반 상태·Entity·DTO의 필드 간격은 주입 필드와 구분한다. 이 서식을 이유로 `@Resource`를 생성자 주입으로 바꾸지 않는다.

```java
@Value("${server.servlet.session.cookie.name}")
private String sessionCookieName;

private final AuthService authService;
private final MemberService memberService;
private final SessionRegistry sessionRegistry;
```

## 줄바꿈과 반복

- 단순 선언·대입·호출은 한 줄에 둔다. Builder·Stream은 단계별로 펼친다. 짧은 코드·명칭 목록 Builder의 예외는 [controller-style.md](controller-style.md)를 따른다.
- 긴 체인에 조회·검증·변경을 모두 넣지 않는다. 짧고 명확한 map·filter는 유지하고 중첩 수집·부수 효과·중단 처리는 지역 변수와 반복문으로 드러낸다.
- 컬렉션 검사와 변경은 분리하되 단락 평가·추가 시점·순서를 보존한다. 원자 연산이 필요한 동시성 컬렉션을 단순 contains 후 add로 바꾸지 않는다.

### 선언 줄바꿈

메서드 선언(인터페이스 포함)은 길이에 관계없이 한 줄로 작성하는 것이 공통 기본값이다. 해당 프로젝트에 명시적 예외가 있으면 그 기준을 적용한다. 기존 record 선언이나 파일 전체의 서식으로 확대하지 않는다.

## 테스트 표현

기존 JUnit 계열 테스트에서는 대상·결과·조건이 드러나는 이름, 필요한 `@DisplayName`, 준비→실행→검증 순서를 사용한다. 새 이름의 예는 `register_success`, `register_fail_withInvalidInput`이다. 기존 의미 있는 이름은 유지한다.

단계가 있는 본문은 `// given`, `// when`, `// then`으로 구분하고 예외 검증은 `// when / then`으로 합칠 수 있다. 단순 assertion마다 주석을 반복하지 않는다. 테스트 도구·mock·검증 계층은 [설계 선택](design-decisions.md)과 프로젝트 규칙을 확인한다.
