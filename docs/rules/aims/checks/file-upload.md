# 첨부파일·Excel 업로드 체크

적용 대상: 공통 첨부파일·파일 업로드·Excel 양식/업로드 수정.

기준: [화면 파일 필드](../conventions/template-js-style.md#파일-필드), [Controller 첨부파일](../conventions/controller-style.md#첨부파일), [Service Excel 업로드](../conventions/service-style.md#excel-업로드), [Service 첨부파일](../conventions/service-style.md#첨부파일).

## 소스 확인

- [ ] fragment의 파일 배열명·FormData·별도 AtchFileDto가 연결되고 임의로 배열을 재조립하지 않는가?
- [ ] 필요한 파일 존재·허용 확장자를 서버에서도 확인하는가?
- [ ] 빈 데이터·헤더 불일치·파싱 실패의 처리가 구분되고 파싱 예외가 그대로 노출되지 않는가?
- [ ] 다운로드 양식과 업로드 헤더가 같고 식별번호·앞자리 0을 보존하도록 처리하는가?
- [ ] 파일 내 중복 검사가 필요한 업무는 그 처리가 연결되고, 정상·오류 행과 저장 건수 처리가 기존 정책과 일치하는가?
- [ ] 첨부파일키·저장 결과와 업무 데이터 연결을 보존하고 파일 저장과 DB 롤백의 범위를 혼동하지 않는가?
