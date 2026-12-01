# AIMS 메시지 키·공통 API 계약

키·문구의 작성 스타일, 의미·번역 일치 확인과 사용자 반영 원칙은 [common/message-style.md](../../common/message-style.md)를 따른다. 메시지 파일은 직접 편집하지 않는다.

## 기존 프로젝트 규약

| 항목 | 현재 선택 | 적용 범위 | 이유·재검토 조건 |
| --- | --- | --- | --- |
| 키 구조 | 업무영역.화면.키 | 화면 라벨·버튼 | 기존 URL·기능 접두사 유지 |
| 전용 안내·경고 | 업무영역.화면.msg.의미있는이름 | 업무 메시지 | 역할·원인이 달라지면 사용처와 함께 검토 |
| Java 조회 | CmmMessageSource | 서버 문구·파일명·시트명 | 기존 API·공통 성공 키 재사용 |
| 템플릿 | Thymeleaf 메시지·JS 인라인 | HTML·JavaScript | 서버·템플릿 표시 연결 보존 |

위 선택은 기존 문서의 규약이다. 코드에 있다고 승인된 메시지 정책을 새로 추정하지 않는다.

## 이름·라벨의 회사 계약

DB 컬럼 약어와 DTO 표기를 유지한다. TRGT_NOCS→trgtNocs, NML_NOCS→nmlNocs, ERR_NOCS→errNocs, VR_ACTNO→vrActno 등 실제 업무 필드와 키를 맞춘다. 버튼은 upload·uploadFormDown, 목록은 history·accountList 등 기존 기능명을 사용한다.

동일한 한글도 역할·표시 조건이 다르면 분리한다. 파일 누락·빈 데이터·잘못된 양식을 하나의 모호한 문구로 합치지 않는다. 사용자가 확정한 한글은 키 정리만을 이유로 바꾸지 않는다.

## 사용 예와 반영

```html
<span th:text="#{rsm.vaupload.upload}">업로드</span>
```

```javascript
title: /*[[#{sim.dualapply.msg.gradeLimit}]]*/ ''
```

렌더링 전 fallback이 있는 기준 화면은 그 형식을 보존한다. 키 변경은 Service·Controller·HTML·JS 사용처와 실제 언어 파일을 검색하여 연결한다. 필요한 properties 항목·위치·미사용 삭제 후보를 사용자에게 제공하고 파일 반영은 사용자에게 맡긴다.

시트명·파일명·업무 오류를 Java 문자열로 중복 작성하지 않고 공통 성공 메시지는 Controller 계약의 기존 키를 사용한다. 실제 키 존재·동적 사용·지원 언어를 확인하여 미확인 범위를 보고한다.
