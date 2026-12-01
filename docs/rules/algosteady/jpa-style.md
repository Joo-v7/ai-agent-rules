# Algosteady JPA·SQL·Flyway 계약

Java 표현은 [common/java-style.md](../common/java-style.md), SQL 서식은 [common/sql-style.md](../common/sql-style.md)를 따른다. 아래 Entity·Repository·스키마 규약은 기존 프로젝트 선택을 보존한다.

## 영속성의 책임

Entity는 영속 상태와 업무상 상태 변경을, Repository는 저장·조회를 담당한다. Service가 조회 결과의 의미와 트랜잭션을 결정한다. Entity에 HTTP 응답을 만들게 하거나 Repository에 업무 예외·Docker 실행을 넣지 않는다.

기능의 domain·repository 패키지를 유지한다. Entity라는 접미사나 새 패키지를 형식 통일 목적으로 도입하지 않는다.

## Entity 선언과 필드

- @Getter·@NoArgsConstructor(access = AccessLevel.PROTECTED)·@Entity·@Table을 사용한다. JPA용 기본 생성자는 protected로 제한한다.
- ID, 업무 필드, 상태·시간 필드의 흐름을 드러낸다. 필드마다 매핑 애너테이션과 선언을 묶고 빈 줄로 구분한다.
- 업무 생성은 private 생성자와 static create, 상태 변경은 markRunning·complete·markFailed 등 의미 있는 메서드로 표현한다.
- 전체 @Setter·@Data·연관 필드를 포함한 자동 equals/hashCode/toString을 기본으로 추가하지 않는다. DTO의 Builder 규칙은 Entity 생성 규칙이 아니다.
- ID 타입과 생성 방식은 스키마를 따른다. 현재 콘텐츠의 Long 식별자와 작업·제출·테스트 결과의 UUID를 임의로 통일하지 않는다.

다음은 기존 ExecutionTestResult의 ID·관계·결과 필드 일부다. 클래스의 다른 필드와 생성 메서드는 생략했다.

```java
@Id
private UUID id;

@Column(nullable = false)
private UUID jobId;

@Column(nullable = false)
private String testId;

@JdbcTypeCode(SqlTypes.JSON)
@Column(nullable = false, columnDefinition = "jsonb")
private String result;
```

## 생성과 상태 변경

새 Entity를 만드는 create와 저장된 Entity를 바꾸는 메서드를 구분한다. 생성자 안의 ID·시간 초기화와 검증·복사는 필요한 실제 처리이므로 단순 Lombok 생성자로 대체하지 않는다.

관리가 시작된 Entity는 Service의 트랜잭션 안에서 변경한다. 변경 감지로 반영되는 필드에 save를 기계적으로 반복하지 않는다. 반대로 새 Entity 저장이 필요한 곳의 save를 제거하지 않는다.

상태 전환의 허용 조건·완료 시간·오류 사유는 기존 계약을 보존한다. 가독성 변경을 이유로 새 상태나 방어 조건을 추가하지 않는다.

## 매핑·관계·스냅샷

- 컬럼명·타입·nullable·unique·길이·외래 키는 Flyway 스키마와 일치시킨다.
- enum의 문자열 저장과 별도 코드 변환을 구분한다. @Enumerated와 @Convert를 한 필드에 중복 적용하지 않는다.
- 기능 경계에서 필요한 참조는 기존 ID 연결을 유지한다. judging에서 training Entity로 역방향 연관을 추가하지 않는다.
- 연관이 실제로 필요할 때만 fetch·cascade·orphanRemoval을 생명주기에 맞게 정한다. 모든 관계에 같은 설정을 복사하지 않는다.
- 양방향 연관이 있다면 관계 변경 메서드에서 양쪽을 맞춘다. 현재 없는 연관을 예제 때문에 추가하지 않는다.
- JSONB 스냅샷은 과제·버전별 원본이다. 같은 버전의 내용을 덮어써 기존 작업이 참조하는 의미를 바꾸지 않는다.
- 콘텐츠 버전과 DB 마이그레이션 버전은 다르다. 콘텐츠 변경을 기존 마이그레이션 수정이나 DB 초기화로 해결하지 않는다.

## Repository와 Projection

기존 ExecutionTestResultRepository의 `List<ExecutionTestResult> findAllByJobId(UUID jobId);`와 JpaRepository 구성을 유지한다. 실제 집계·Projection 메서드를 단순 조회 예제에 맞추어 제거하지 않는다.

- 단순 조건은 기존 findBy·existsBy 경로를 사용한다.
- 존재만 확인할 때 전체 목록을 읽지 않는다. 부재에 대한 HTTP 예외는 Service에서 정한다.
- 페이지 조회는 Page·Pageable과 DB 정렬을 사용한다. 전부 읽어 Java에서 잘라내지 않는다.
- 요약에는 필요한 Projection을 사용해 코드·출력 등 큰 데이터를 불필요하게 읽지 않는다. 테스트 결과의 요약과 상세를 구분한다.
- 지연 로딩과 반복 조회 횟수를 확인한다. Fetch Join·EntityGraph·Projection은 실제 문제 해결에 필요한 범위에서 사용한다.
- 조회 메서드 JavaDoc은 조건·정렬·반환 의미를 설명한다. 잠금·정렬·JPQL은 스타일 작업으로 변경하지 않는다.

## SQL·DDL 적용

공통 SQL 형식에 현재 스키마의 컬럼 대소문자·바인딩 방식을 적용한다. SQL과 JPQL의 테이블·Entity·속성을 혼동하지 않는다. DDL의 후속 컬럼 선행 콤마를 유지하고 적용된 스키마·제약·정렬을 서식 작업으로 바꾸지 않는다.

## 트랜잭션·Flyway

- DB 변경은 Flyway, JPA는 ddl-auto=validate·open-in-view=false를 유지한다.
- 사용자 선택(2026-11-26): 서비스 운영 전 개발 단계에서는 스키마 변경을 `V1__init.sql`에 직접 반영하며 변경 이력용 마이그레이션 파일을 추가하지 않는다. 기존 DB의 초기화·데이터 삭제는 이 선택에 포함하지 않는다. 운영을 시작할 때 마이그레이션 정책을 재검토한다.
- 새 제약·인덱스·데이터 변환은 기존 데이터와 적용 순서를 검토한다. 스타일 정리와 함께 추가하지 않는다.
- DTO 변환에 필요한 조회는 Service의 트랜잭션 안에서 준비한다. 연관 조회를 편하게 하려고 open-in-view를 켜지 않는다.
- flush·commit의 실제 제약 검사 시점을 고려한다. 무결성 오류를 전부 중복 데이터 오류로 번역하지 않는다.
- DB 저장 검증은 필요하면 flush 후 영속성 컨텍스트를 비워 재조회한다. 같은 객체 비교만으로 저장을 확인하지 않는다.

## 완료 전 확인

- Entity·Repository·마이그레이션의 타입과 제약이 일치하는가?
- 새 저장과 관리 상태 변경을 구분하고 불필요한 setter·save가 없는가?
- 모듈 경계·콘텐츠 불변성·실제 조회 횟수·정렬을 보존했는가?
- 변경된 매핑·쿼리는 실제 PostgreSQL 동작까지 확인했는가?

## 학습 목록 표시 순서

- 사용자 선택(2026-11-26): 새 테이블 없이 기존 `exercise_content.display_order`로 분류 내 실습 순서를 관리한다. 분류 순서는 기존 `exercise_category.display_order`를 사용한다.
- 콘텐츠 파일의 `displayOrder`는 서버 시작 시 해당 버전 행의 표시 순서에 반영한다. 채점 스냅샷과 버전 비교에서는 제외하므로 순서 변경만으로 콘텐츠 버전을 올리지 않는다.
- 목록은 실습별 최신 등록 버전을 선택한 뒤 분류 순서·실습 순서·실습 ID 순서로 정렬한다. 같은 실습의 버전·언어 변경만으로 카드 위치가 바뀌지 않도록 콘텐츠 파일의 순서를 유지한다.
