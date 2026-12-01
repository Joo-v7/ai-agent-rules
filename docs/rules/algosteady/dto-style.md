# Algosteady DTO·내부 모델 계약

서식·필드 주석·타입 표현은 [common/dto-style.md](../common/dto-style.md), 클래스 JavaDoc은 [common/java-style.md](../common/java-style.md)를 따른다. 기존의 DTO 필드 간 빈 줄·필요한 필드에만 주석이라는 지침은 최신 사용자 결정으로 대체되었다.

## 현재 선택

아래는 기존 규칙에 기록된 모델별 선택이다. 이를 다른 프로젝트의 기본값이나 영구 금지로 일반화하지 않는다.

| 항목 | 현재 선택 | 적용 범위 | 근거 | 이유·재검토 조건 |
| --- | --- | --- | --- | --- |
| HTTP 모델 | Lombok Builder 일반 클래스 | HTTP 요청·응답 | 기존 규칙 | 현재 바인딩·생성 경로 유지. 계약·역직렬화 방식 변경 시 확인 |
| 내부 실행 모델 | 기존 record | runner 요청·결과 | 기존 규칙 | 실행 단계 데이터 전달. Builder 클래스로 일괄 통일하지 않음 |
| 파일 구성 | 기능의 dto/request·dto/response에 별도 파일 | HTTP 모델 | 기존 규칙 | 요청·응답 역할 구분. 중첩·공유 구조 변경 시 확인 |
| 응답 변환 | static from, 기존 of·Builder 조합 유지 | 응답 모델 | 기존 규칙 | 단순 매핑 책임 유지. 조회·상태 변경 책임 이전 시 확인 |

Entity 생성·변경은 [jpa-style.md](jpa-style.md)의 별도 계약이다. DTO의 Setter·Builder 선택을 Entity로 확대하지 않는다.

## 요청 생성·바인딩

- 요청은 @Getter·@Builder·@Setter·@NoArgsConstructor, Builder용 @AllArgsConstructor(access = AccessLevel.PRIVATE)를 사용하는 기존 경로를 유지한다.
- @Builder는 Java 생성 경로이며 JSON 바인딩을 대신하지 않는다. @Valid와 실제 역직렬화를 함께 확인한다.
- 필수 문자열·참조는 기존 @NotBlank·@NotNull 계약, 범위·길이는 실제 제한값을 사용한다. 지원 언어·과제·버전·예시 관계는 Service에서 확인한다.
- 요청 Setter는 바인딩 목적이다. 서비스 상태를 저장하는 객체로 요청을 임의 재사용하지 않는다.

## 응답과 변환

- 응답은 @Getter·@Builder·@AllArgsConstructor(access = AccessLevel.PRIVATE)를 사용한다. 바인딩하지 않는 응답에 Setter·기본 생성자를 관성적으로 추가하지 않는다.
- 식별자·enum·시간·null·빈 목록의 API 의미를 유지한다. UI에서 숨겼다고 응답·DB 필드를 바로 삭제하지 않는다.
- Entity·내부 호출 코드·비공개 테스트를 응답에 직접 노출하지 않는다. 하위 값도 해당 응답 모델로 변환한다.
- from(submission, job)처럼 여러 원본을 조합할 수 있다. Repository 조회·Service 호출·채점·상태 변경을 변환 메서드에 넣지 않는다.
- 필요한 연관 데이터는 Service에서 준비하고, 지연 로딩이 필요하면 기존 트랜잭션 안에서 변환한다.
- Builder 초기값은 실제 생성 결과를 확인한다. 필드 초기화가 Builder에 자동 반영된다고 가정하지 않는다.
- @Data·@SuperBuilder·Mapper 라이브러리·공통 성공 래퍼는 현재 형식에 추가하기 위한 기본 선택이 아니다. 새 필요가 있으면 영향과 기존 계약을 검토한다.

## 적용 예시와 서식 차이

공개 예시 실행 HTTP 요청은 exerciseId·contentVersion·language·code·exampleId를 문자열로 바인딩하고 기존 @NotBlank·@Valid 계약을 연결한다. 요청은 위의 Lombok 클래스 구성으로 만들고, 내부 실행 요청은 실행 언어·코드·호출 코드·테스트 입력을 전달하는 record로 유지한다. HTTP 바인딩 형식을 맞추려고 내부 실행 모델을 바꾸지 않는다.

예를 들어 응답이 작업 ID만 반환하면 UUID jobId 필드와 해당 응답 Builder를 사용한다. JSON 입력이 아닌 응답에는 Setter·기본 생성자를 추가하지 않는다. 필드 주석과 빈 줄은 공통 DTO 예제를 적용한다.

최신 공통 DTO 서식은 기존 소스의 빈 줄·주석과 차이가 있을 수 있으며, 그 차이를 프로젝트 예외로 기록하지 않는다.
