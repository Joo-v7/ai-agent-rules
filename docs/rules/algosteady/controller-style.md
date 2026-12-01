# Algosteady HTTP 진입·응답 계약

표현은 [common/controller-style.md](../common/controller-style.md)와 [common/java-style.md](../common/java-style.md)를 따른다. 주입·Lombok·메타데이터는 [java-style.md](java-style.md), DTO 생성은 [dto-style.md](dto-style.md)의 선택을 적용한다.

## 기존 규칙의 선택

| 항목 | 현재 선택 | 적용 범위 | 이유·재검토 조건 |
| --- | --- | --- | --- |
| Controller 구성 | 기능별 조회·변경 API 통합 | 기능별 HTTP 진입 | 독립 책임·새 복잡성이 있으면 검토 |
| 성공 응답 | DTO 직접 반환, 비동기 등록 202 | 현재 실행·제출 API | 클라이언트 계약 변경 시 확인 |
| 오류 변환 | 공통 RestControllerAdvice | HTTP 오류 | 세부 형식은 예외 문서에서 관리 |

## 책임과 경계

Controller는 HTTP 입력 바인딩, 형식 검증, Service 호출, HTTP 응답을 담당한다. 요청을 받았을 때 무엇이 실행되는지 짧게 보여준다. Repository 조회·Entity 변경·트랜잭션·Docker 실행·채점 계산은 넣지 않는다.

## 입력의 출처와 검증

| 입력 | 표현 | 검증 위치 |
| --- | --- | --- |
| 경로의 작업·제출 ID | @PathVariable UUID | 타입 변환은 바인딩, 존재 확인은 Service |
| 언어·버전·페이지 조건 | @RequestParam | 필수 여부는 바인딩, 지원·범위 조건은 계약에 맞는 검증 |
| 코드·과제·예시 정보 | @Valid @RequestBody 요청 DTO | 형식은 Validation, 콘텐츠 관계는 Service |

제출 API는 @AuthenticationPrincipal의 회원을 Service로 전달하고 본인 데이터 범위를 유지한다. 공개 실행 조회의 비로그인 허용 등은 실제 API별 계약을 확인한다.

필수값과 선택값의 기본값을 계약대로 구분한다. 예시 ID가 공백이 아닌 것과 해당 콘텐츠의 공개 예시인 것은 다른 검증이다. 서버가 선택할 호출 코드·입력·기대값을 클라이언트의 주장으로 대체하지 않는다.

요청 DTO는 Lombok Builder 클래스이되 JSON 바인딩 경로가 있어야 한다. @Builder만으로 역직렬화를 가정하지 않는다. DTO의 @NotBlank 등은 Controller의 @Valid와 함께 검증한다.

## 응답과 오류

- 응답의 목적이 다른 경우에만 필요한 조합을 수행한다. Entity를 직접 응답하거나 업무 판정을 Controller에 넣지 않는다.
- 실제 HTTP 상태는 @ResponseStatus 또는 ResponseEntity로 정한다. 고정 상태는 간단한 기존 방식을 유지하고 동적 상태·헤더가 필요할 때 ResponseEntity를 사용한다.
- 비동기 실행·제출 등록은 현재 계약의 202 Accepted와 식별자를 반환한다. 채점 완료까지 대기하지 않으며 무조건 생성 요청을 201로 통일하지 않는다.
- 조회 성공은 기존 200과 DTO 계약을 유지한다. 공통 성공 래퍼·인증·권한 처리를 취향만으로 교체하지 않는다. 현재 OAuth 회원·세션·CSRF 처리와 실제 진입 조건을 보존한다.
- 예외는 공통 @RestControllerAdvice에 전달한다. 메서드마다 같은 try/catch와 오류 DTO 생성을 복사하지 않는다.

## 완료 전 확인

- 입력의 출처, @Valid, 반환 상태가 실제 API 계약과 일치하는가?
- 콘텐츠 존재·언어·버전·공개 예시 관계는 Service에서 확인하는가?
- HTTP 바인딩 실패와 업무 오류가 공통 처리기로 전달되는가?
- Repository·트랜잭션·실행 로직을 Controller에 넣지 않았는가?
