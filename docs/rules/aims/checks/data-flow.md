# 데이터·API·저장 연결 체크

적용 대상: 화면 필드·DTO·API·Mapper·저장·상태·실패 처리 수정.

기준: [Controller](../conventions/controller-style.md), [DTO](../conventions/dto-style.md), [Service](../conventions/service-style.md), [Mapper](../conventions/mapper-xml-style.md), [화면 Ajax](../conventions/template-js-style.md#ajax).

## 필드와 조회 연결

- [ ] HTML name·JS selector·요청 파라미터·DTO·Mapper 바인딩·SQL 별칭·grid field가 같은 값으로 연결되는가?
- [ ] URL·HTTP method·JSON/폼 전송 방식과 Controller 바인딩이 일치하는가?
- [ ] Service 반환형·응답 제네릭·Mapper statement ID·namespace·resultType이 일치하는가?
- [ ] 통합 학과 화면은 통합 코드 분리·두 코드 조건·통합 표시명의 연결이 [DTO 계약](../conventions/dto-style.md#통합-학과-필드)과 일치하는가?
- [ ] enum 코드 바인딩과 목록 표시명 변환이 각 역할에 맞게 연결되는가?
- [ ] 제공된 키·DDL·현재 요청 계약을 근거로 JOIN·변경 조건의 키 누락을 확인했는가? 불명확한 업무 범위를 추측하지 않았는가?

## 저장과 실패 처리

- [ ] 기존 업무에 필요한 필수값·길이·대상 존재·기간·상태 제한이 화면과 서버에 연결되는가? 요구하지 않은 목록 비교·추가 검증을 임의로 넣지 않았는가?
- [ ] 확인창 취소 시 저장·삭제가 진행되지 않고, 성공 여부 확인 후에만 성공 처리·그리드 갱신이 실행되는가?
- [ ] 공통 오류 알림을 누락하거나 중복 처리하지 않으며 실패를 정상 응답으로 바꾸지 않는가?
- [ ] 등록자·수정자·IP가 서버 요청 컨텍스트에서 설정되고 Service의 대학구분 전달 계약을 지키는가?
- [ ] 관련 저장 순서와 트랜잭션·실패 복구 범위를 실제 호출·설정으로 대조했는가? 프로시저·일괄/행별 처리 방식을 전역 정책으로 바꾸지 않았는가?
- [ ] 설문조사 문항유형 전환을 수정한다면 [해당 업무 계약](../contracts/survey-question-transition.md)의 취소 복구·저장 경계·응답 검사 범위를 유지했는가?

업무상 집계 기준이나 허용 정책이 불명확하면 차이를 설명하고 확인한다. 이 목록을 근거로 새 정책이나 추가 방어 처리를 자동 도입하지 않는다.
