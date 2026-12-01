# Algosteady 테스트 환경·검증 계약

일반 검증·보고는 [common/workflow-review.md](../common/workflow-review.md), Java 테스트의 이름·주석·준비→실행→검증 표현은 [common/java-style.md](../common/java-style.md)를 따른다. 아래 도구·환경은 기존 프로젝트 규칙의 선택이다.

## 검증의 목적

테스트는 구현 문장을 따라 적는 것이 아니라 입력과 관찰 가능한 결과의 관계를 확인한다. 제품 코드가 올바르다고 가정해 반환값을 그대로 기대값으로 만들지 않는다. 스타일 수정에서는 기존 입력·C 코드·기대값·검증 항목·DB 재조회·롤백 검증을 보존한다.

기존 테스트 이름·라이브러리는 서식 정리만으로 일괄 교체하지 않는다.

## 검증 계층 선택

| 확인할 내용 | 범위 |
| --- | --- |
| 업무 조건·판정·상태 전이 | Service 단위 테스트와 필요한 mock |
| JSON 바인딩·Validation·HTTP 상태·오류 응답 | MockMvc 등 HTTP 검증 |
| 매핑·쿼리·JSONB·페이지·트랜잭션 | 필요한 JPA 또는 실제 PostgreSQL 통합 테스트 |
| 프로세스·컴파일·시간/출력 제한·컨테이너 정리 | runner 단위 테스트와 실제 Docker 검증 |
| 표시 문구·시간 계산·분류 선택 | 프론트 순수 함수 테스트 |
| 취소·복구·화면 이동·클릭 결과 | 영향받는 브라우저 흐름 |

모든 단위 테스트를 SpringBootTest로 만들지 않는다. 반대로 현재 API·DB·롤백을 함께 확인하는 통합 테스트를 작은 slice 테스트로 바꾸어 검증 범위를 줄이지 않는다.

## Mockito 선언과 실제 협력 객체

Service 단위 테스트는 @ExtendWith(MockitoExtension.class), @Mock, @InjectMocks로 대상과 협력 객체를 필드에서 명시한다. JSON 직렬화가 검증에 필요한 경우 실제 JsonMapper를 유지하며 함께 주입할 때 @Spy를 사용할 수 있다.

다음은 작업 상태·판정을 검사하는 Service 단위 테스트의 주입 선언 예시다. 클래스 JavaDoc·작성자 메타데이터는 이 발췌에서 생략했다. import는 생략했으며 JsonMapper는 Jackson 3의 tools.jackson.databind.json.JsonMapper다. 다른 테스트에 필요 없는 mock까지 복사하지 않는다.

```java
@ExtendWith(MockitoExtension.class)
class JudgingServiceTests {

    @InjectMocks
    private JudgingService judgingService;

    @Mock
    private ExecutionJobRepository executionJobRepository;

    @Mock
    private ExecutionTestResultRepository executionTestResultRepository;

    @Mock
    private ExerciseService exerciseService;

    @Spy
    private JsonMapper jsonMapper = JsonMapper.builder().build();
}
```

when으로 반환값을 준비하고 verify로 필요한 협력을 확인한다. 모든 호출 횟수를 기계적으로 고정하지 않는다. 상태·응답이 핵심이면 그 결과를 우선 검증하고, 저장 내용은 ArgumentCaptor로 확인할 수 있다.

## 실제 판정 검증 예시

다음은 위 선언의 테스트 클래스 안에 둘 수 있는 메서드다. Assertions·Mockito·Optional과 기존 실행 모델을 사용하며 컴파일 실패와 시스템 실패를 혼동하지 않는 동작을 검증한다.

```java
@Test
@DisplayName("컴파일 실패는 작업 완료 결과로 저장합니다.")
void complete_success_withCompilationFailure() {
    // given
    ExecutionJob executionJob = ExecutionJob.create("stack-array", "1.0.0", "c", "code", "example");
    Mockito.when(executionJobRepository.findById(executionJob.getId())).thenReturn(Optional.of(executionJob));
    ExecutionResult executionResult = new ExecutionResult(new PreparationResult(PreparationResult.Status.FAILED, "", "error", 1, null), List.of());

    // when
    judgingService.complete(executionJob.getId(), executionResult);

    // then
    Assertions.assertEquals(ExecutionJob.Status.COMPLETED, executionJob.getStatus());
    Assertions.assertNotNull(executionJob.getCompletedAt());
}
```

여기의 콘텐츠 식별자는 해당 단위 테스트의 입력일 뿐 등록된 최신 버전을 주장하지 않는다. 실제 콘텐츠 전체를 검증하는 테스트는 아래의 콘텐츠 발견 방식을 사용한다.

## HTTP 바인딩과 오류 응답

- 정상 JSON은 HTTP 요청 DTO의 Builder와 jsonMapper.writeValueAsString으로 만든다. 누락 필드·깨진 JSON은 검증 목적에 맞는 원문을 사용한다.
- 요청 수행 결과는 ResultActions로 받아 when과 then을 구분할 수 있다. 여러 응답은 registration·firstPage·details처럼 역할을 붙인다.
- Content-Type은 MediaType.APPLICATION_JSON으로 표현한다. HTTP 상태뿐 아니라 필요한 ID·메시지·필드와 비공개 정보 비노출을 검증한다.
- Builder 생성 성공으로 JSON 역직렬화 성공을 대신하지 않는다. @Valid와 전역 예외 처리의 실제 연결을 확인한다.
- Spring Boot 4·Jackson 3의 실제 의존성을 사용한다. 오래된 패키지 import를 복사하지 않는다.
- 기존 Service의 JUnit Assertions, DB 테스트의 AssertJ 등 각 테스트의 표현을 유지한다. assertion 라이브러리 변경을 위해 의존성을 추가하지 않는다.

## PostgreSQL·트랜잭션

- PostgreSQL·Flyway·JSONB 계약은 실제 대상 DB로 확인한다. 테스트를 편하게 하려고 애플리케이션 DB 전략을 바꾸지 않는다.
- 저장 검증은 필요하면 flush 후 영속성 컨텍스트를 비워 재조회한다. 같은 관리 객체의 필드만 비교하여 DB 반영을 확인했다고 하지 않는다.
- 제출·작업 등록의 원자성과 실패 시 롤백을 확인하는 기존 검증을 유지한다. 테스트의 바깥 트랜잭션과 실제 커밋 동작은 구분한다.
- 작업자 실행을 검증하지 않는 API·DB 테스트는 기존 @MockitoBean 등의 대체 방식으로 대기 작업 소비를 막는다. 실제 worker 흐름은 별도로 확인한다.
- 테스트 데이터·트랜잭션을 독립적으로 관리하고 사용자 DB를 임의 초기화하지 않는다.

## 콘텐츠 확장과 매개변수화

등록된 모든 과제의 공통 검증은 콘텐츠 리소스를 발견하는 기존 공통 테스트 소스를 사용한다. 과제를 추가할 때마다 과제 ID·버전 목록을 @CsvSource 등에 수동 복제하지 않는다.

단, 특정 과제의 경계 조건이나 고정 입력을 검증하는 테스트는 명시적인 과제와 기대값이 필요하다. 이 입력까지 자동 발견으로 바꾸어 테스트 의도를 숨기지 않는다. 공통 규격과 개별 알고리즘 동작을 구분한다.

반복 준비는 @BeforeEach 또는 실제 재사용 fixture로 모을 수 있다. 한 번 사용하는 준비를 helper 계층으로 감추거나 테스트별 차이를 많은 boolean 인자에 숨기지 않는다.

## Docker·프론트 검증과 정리

Docker 검증은 엔진·이미지가 필요한 별도 범위로 수행하고 실행 전제와 실제 수행 여부를 보고한다. 기준 코드, 오답·컴파일 실패, 비정상 종료, 시간·출력 제한, 후속 테스트·콜백·중단 정리를 변경 영향에 맞게 검증한다. 모든 콘텐츠 변경에 같은 전체 검증을 무조건 반복하지 않는다.

프론트는 표시 함수 테스트와 build·lint를 구분한다. Node에서 실행하는 TypeScript 테스트는 테스트용 tsconfig와 Node 타입·모듈 해석을 함께 검사한다. .ts import를 IDE 표시만 보고 제거하거나 애플리케이션 설정에 테스트 전용 옵션을 무리하게 섞지 않는다.

임시 스크립트·로그·캡처·컨테이너는 생성 경로와 소유권을 추적해 사용 후 정리한다. 실제로 실행 중인 검증의 파일이나 다른 작업의 자원은 삭제하지 않는다. 반복 사용할 프로젝트 소스·테스트·문서는 임시 파일과 구분한다.

## 검증 범위와 보고

작은 가독성 변경에 구현을 그대로 반복하는 테스트를 새로 만들지 않는다. 판정·경계·회귀 위험이 있으면 의미 있는 테스트를 보강한다. 이미 통과한 검증은 추가 변경·실패·새 우려가 있을 때 다시 수행한다.

완료 전에는 이름·DisplayName·본문이 같은 동작을 설명하는지, 기존 입력·기대값·검증 강도가 유지되는지 확인한다. 실패·오류·skip을 구분하고 실행하지 않은 DB·Docker·브라우저 검증을 통과했다고 보고하지 않는다.
