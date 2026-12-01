# Algosteady 오류·실행 결과·로그 계약

일반 예외·원인 보존·트랜잭션 확인은 [common/service-style.md](../common/service-style.md), 주석·JavaDoc은 [common/java-style.md](../common/java-style.md)를 적용한다. 아래는 기존 규칙에 기록된 오류 계약이다.

## 오류 종류의 구분

요청을 처리할 수 없는 것과 제출 코드가 올바르게 실행되지 않은 것은 다르다. HTTP 오류, 프로그램 결과, 실행 환경 장애를 각각의 책임에서 표현한다.

| 상황 | 현재 처리 기준 |
| --- | --- |
| 필수 입력·형식·언어·공개 예시 오류 | 400과 한국어 안내 |
| 없는 과제·버전·작업·제출 | 404와 대상에 맞는 안내 |
| 예상하지 못한 API 내부 오류 | 500, 일반 안내와 서버 원인 로그 |
| 컴파일 실패·비정상 종료·시간/출력 초과 | 실행 결과에 실제 상태·진단 보존 |
| 기대 출력·종료 코드 등과 불일치 | judging에서 테스트 판정 |
| Docker·서버 실행 환경 장애 | 작업 FAILED와 중단·실패 사유 |

현재 업무 오류는 ResponseStatusException, 공통 변환은 GlobalExceptionHandler, 오류 본문은 ErrorResponseDto의 message 필드로 처리한다. 스타일 통일을 위해 ErrorCode enum·NotFoundException 계층·새 오류 래퍼를 만들지 않는다.

## 업무 오류 발생 위치

값의 출처와 업무 의미를 아는 Service에서 오류를 발생시킨다. 제출 상세는 인증된 회원 ID를 확인한 뒤, 제출 ID와 회원 ID에 해당하는 `GRADING` 작업을 조회한다. 그 조건에 맞는 작업이 없으면 404로 처리한다.

```java
ExecutionJob submission = executionJobRepository.findByIdAndMemberIdAndKind(submissionId, memberId, ExecutionJob.Kind.GRADING)
        .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "제출 기록을 찾을 수 없습니다."));
```

필수 문자열 여부는 DTO Validation, 과제·버전·예시 관계는 Service에서 확인한다. 메시지는 대상과 필요한 이유를 한국어로 설명한다. 모든 예외를 내부 오류로 바꾸거나 다른 기능의 메시지를 복사하지 않는다.

## 공통 HTTP 변환

- @RestControllerAdvice에서 공통 변환한다. 각 Controller에 같은 catch를 복사하지 않는다.
- ResponseStatusException은 지정된 상태와 reason을 ErrorResponseDto로 전달한다. 따라서 reason에는 클라이언트에 보여줄 업무 안내만 넣는다.
- MethodArgumentNotValidException은 400과 현재 계약의 필드 검증 메시지로 처리한다.
- JSON 해석 실패·URL 타입 오류·필수 파라미터 누락은 400의 입력 안내로 처리한다.
- 처리되지 않은 Exception은 상세 원인을 로그에 남기고 일반 500 메시지를 반환한다. 내부 예외의 getMessage를 그대로 노출하지 않는다.

다음은 실제 공통 처리 구조의 업무 오류 메서드 예시다. ResponseEntity·ErrorResponseDto 등 import와 클래스 선언은 생략했다.

```java
/**
 * 업무 오류의 HTTP 응답 변환
 * @param exception HTTP 상태와 안내 사유를 가진 예외
 * @return 지정된 상태와 오류 메시지
 */
@ExceptionHandler(ResponseStatusException.class)
public ResponseEntity<ErrorResponseDto> handleStatus(ResponseStatusException exception) {
    return ResponseEntity.status(exception.getStatusCode()).body(ErrorResponseDto.builder()
            .message(exception.getReason())
            .build());
}
```

HTTP 상태와 오류 본문이 어긋나지 않게 한다. 기존 message 응답을 스타일 작업으로 필드별 오류 목록이나 새 코드 체계로 확대하지 않는다.

## catch·중단·정리

- 복구, 오류 변환, 자원 정리처럼 처리할 이유가 있는 곳에서만 catch한다.
- catch(Exception) 후 원인 없이 새 RuntimeException을 던지지 않는다. 변환이 필요하면 cause와 업무 맥락을 보존한다.
- 실패를 빈 값·빈 목록·성공 결과로 바꾸어 숨기지 않는다. 실제 선택값의 부재와 장애를 구분한다.
- InterruptedException은 스레드 중단 상태를 복원하고 기존 중단 흐름에 따라 종료한다. 이후 테스트를 정상 작업처럼 계속하지 않는다.
- 정리 오류가 원래 오류를 덮어쓰지 않게 한다. 기존 try-with-resources·suppressed exception 처리와 자원 소유권을 유지한다.
- DB 제약 오류는 실제 제약과 flush·commit 시점을 확인한다. 모든 무결성 위반을 같은 중복 오류로 간주하지 않는다.

## 실행·채점 결과

runner는 stdout·stderr·종료 코드·실행 시간·제한 상태를 사실대로 반환한다. judging이 해당 테스트의 기대값과 비교한다. 종료 코드가 0이 아니어도 과제에서 기대하는 오류 종료일 수 있으므로 일괄 시스템 장애로 바꾸지 않는다.

컴파일 실패는 작업 처리를 마친 실행 결과가 될 수 있다. 따라서 작업 COMPLETED와 테스트 통과는 같지 않다. Docker 장애는 프로그램 오답과 구분하여 FAILED로 남긴다. 이를 UI 문구를 단순화하는 과정에서 합치지 않는다.

검사를 진행하지 못한 기준과 실행해서 실패한 기준도 구분한다. 표시 색상은 현재 화면 계약을 따르고 서버 판정 자체를 바꾸지 않는다.

## 로그와 주석

실제 로그가 있을 때만 @Slf4j를 사용한다. 문자열 결합 대신 자리표시자를 사용하고 스택이 필요한 오류는 예외 객체를 함께 전달한다.

```java
log.error("작업 처리 중 오류가 발생했습니다. jobId={}", jobId, exception);
```

작업 ID 등 추적에 필요한 값을 남기고 제출 코드 전체·토큰·비밀번호를 관성적으로 출력하지 않는다. 같은 오류를 Service와 공통 처리기 등 모든 계층에서 중복 기록하지 않는다. 정상 조회마다 로그를 추가하지 않는다.

## 완료 전 확인

- HTTP 오류, 실행 결과, 환경 장애를 올바르게 구분했는가?
- 사용자 메시지와 내부 원인 로그를 구분했는가?
- 원인·중단 상태·정리 실패가 보존되는가?
- 없는 예외 계층이나 중복 로그를 추가하지 않았는가?
