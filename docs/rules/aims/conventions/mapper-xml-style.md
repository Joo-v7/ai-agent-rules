# AIMS Mapper·Oracle SQL 계약

Java 선언·XML 동적 태그·SQL 표현은 [common/java-style.md](../../common/java-style.md), [common/mapper-xml-style.md](../../common/mapper-xml-style.md), [common/sql-style.md](../../common/sql-style.md)를 따른다. 아래는 기존 프로젝트 규약이며 다른 DB·JPA 작업에 강제하지 않는다.

## Mapper 인터페이스

- Mapper에 `@EgovMapper`를 사용한다.
- Mapper 빈 이름은 클래스명을 lower camel case로 작성한다.
- Mapper 메서드와 XML statement의 `id`를 정확히 일치시킨다.
- 파라미터가 하나의 조건 집합이면 DTO 하나로 전달한다.
- 단일 필드만 전달해야 하는 명확한 이유가 없으면 관련 DTO를 사용한다.
- 목록 파라미터는 `List<업무DTO>`로 선언한다.

## 메서드 이름

- 조회 목록은 `select...List`로 작성한다.
- 상세 조회는 `select...` 또는 기존 업무의 상세 조회 명명 규칙을 따른다.
- 최대값 조회는 `selectMax...`로 작성한다.
- 등록은 `insert대상역할`로 작성한다.
- 수정은 `update대상역할`로 작성한다.
- 삭제는 `delete대상역할`로 작성한다.
- 메서드명에서 실제 대상 테이블의 역할이 드러나게 작성한다.
- 일괄 INSERT라는 이유로 `insert...List` 접미사를 붙이지 않는다.
- 목록 파라미터라는 사실을 메서드명에 중복 표현하지 않는다.
- 약어는 DTO와 DB 명칭에 맞춰 일관되게 사용한다.

```java
void insertAccountMaster(List<RsmVauploadDto.AccountMasterRequest> list);
void insertAccountUploadHist(RsmVauploadDto.UploadHistoryRequest dto);
void insertAccountUploadDtl(List<RsmVauploadDto.UploadDetailRequest> list);
```

## XML 기본 구조

- namespace를 Mapper 인터페이스의 전체 경로와 일치시킨다.
- statement 바로 위에 SQL 목적을 설명하는 XML 주석을 작성한다.
- `resultType`에는 실제 응답 DTO의 전체 경로를 작성한다.
- 내부 정적 클래스는 MyBatis 형식인 `$`로 연결한다.
- 파라미터 속성명은 DTO 필드명과 정확히 일치시킨다.
- 문자열과 숫자 파라미터에 프로젝트 방식의 `jdbcType`을 명시한다.

## Report Designer용 SQL

- 적용 범위는 AIMS의 Report Designer에 등록하는 리포트 SQL이다. 일반 MyBatis Mapper·프로시저 SQL 전체로 확대 적용하지 않는다.
- 최종 Report Designer SQL은 맨 위에 설명 주석이나 TODO 주석을 두지 않고 `SELECT`로 시작한다. 선행 `--`, `/* ... */` 주석을 모두 금지한다. 사용자가 선행 주석으로 리포트 오류를 확인하여 정한 규칙이며, 필요한 설명은 쿼리 내부의 관련 구간에 작성한다.
- 최종 Report Designer SQL에는 `WITH`절(CTE)을 사용하지 않는다. 중간 조회는 `FROM (SELECT ...)` 또는 `JOIN (SELECT ...)` 형식의 인라인 뷰·서브쿼리로 작성한다.
- 최종 Report Designer SQL의 맨 마지막에는 세미콜론(`;`)을 붙이지 않는다.
- 리포트 필드로 전달되는 출력 컬럼을 정의하는 **최상위 SELECT**의 모든 항목에 `AS` 별칭을 명시한다. 원본 컬럼을 그대로 조회해도 `A.YEAR AS YEAR`처럼 같은 이름을 명시한다.
- 계산식·집계·분석함수 결과도 `AS`로 출력 필드명을 명시한다. 기존 MRD에서 사용하는 필드명과 일치시키고, 변환 과정에서 출력 이름이나 집계·검색 조건을 임의로 바꾸지 않는다.
- 내부 서브쿼리의 단순 컬럼까지 동일 이름의 `AS`를 일괄 추가할 필요는 없다. 최상위 출력 컬럼에 대한 규칙이다.
- 사용자 지정 Report Designer 작성 계약이며, `WITH` 미사용을 Oracle SQL 전반의 문법 제약으로 해석하지 않는다. 사용자가 리포트 작성 계약을 변경하는 경우 재검토한다.

```sql
SELECT A.YEAR AS YEAR
     , A.SMT AS SMT
     , A.SMT_NM AS SMT_NM
     , A.SORT_SEQ AS SORT_SEQ
     , A.QITEM_CN AS QITEM_CN
     , NVL(B.AVG_SCR, 0) AS AVG_SCR
  FROM (
        SELECT YEAR, SMT, SMT_NM, SORT_SEQ, QITEM_CN
          FROM REPORT_ITEM_SOURCE
       ) A
       LEFT JOIN REPORT_SCORE_SOURCE B ON B.SORT_SEQ = A.SORT_SEQ
```

## 강의평가 집계결과 컬럼의 작업 가정

- 2026-11-25 사용자 승인. 적용 범위는 강의평가 summary·result의 `*_new.sql`이며, 현재 프로시저의 저장 의미를 설명하는 규칙이 아니다. 프로시저 수정 후 재집계하는 것을 전제로 한다.
- `ATNLC_STDNT_CNT`: 전체 수강학생 수. `EVL_STDNT_CNT`: 평가 제외 기준을 적용한 대상 학생 수. 재수강 제외 등 구체적인 제외 기준은 미확정이며 조회 쿼리에서 임의로 추가하지 않는다.
- `AVG_TOT_SCR`: 평가대상 학생별 객관식 총점의 평균. `AVG_GPA`: 입력된 객관식 점수 합계 / 점수가 있는 객관식 응답 건수. 두 값은 미완료 응답을 포함한다.
- `RSPNS_STDNT_CNT`: 평가대상 중 완료 학생 수. `RSPNS_AVG_TOT_SCR`: 완료 학생별 객관식 총점의 평균. `RSPNS_AVG_GPA`: 완료 학생의 객관식 점수 합계 / 점수가 있는 객관식 응답 건수.
- 주관식은 점수 계산에서 제외하고 객관식 점수가 없으면 평균은 NULL로 둔다. 주관식만 완료한 학생은 완료 인원에 포함한다.
- 강좌 전체 평점은 `RSPNS_AVG_GPA`를 사용한다. 교수별·교원구분별·소계·전체 평점은 강좌 평균에 완료 응답인원을 가중치로 적용하고, 평균이 NULL인 강좌는 평균의 분모에서 제외한다. 소계·합계는 반올림한 중간 평균을 다시 평균하지 않는다.
- result 리포트의 문항별 평균은 RESULT_QITEM의 완료 응답 점수·인원으로 계산하며 강좌 평균으로 대체하지 않는다. 점수별 인원·올1/올5·절사 평균은 별도 저장 항목이 필요하다.
- 프로시저의 실제 저장 계약이 확정되거나 평가 제외·평균 산정 기준이 바뀌면 이 작업 가정과 new SQL을 함께 재검토한다.

## 교수별 강의평가평점순 집계(06)

- 사용자 승인 기준: 교수당 한 행으로 집계하고 교과목명은 쉼표로 연결한다. 학과명은 교원 소속의 학과·전공 통합 명칭으로 표시한다.
- 수강·응답인원은 강좌별 인원을 합산한다. 같은 학생의 서로 다른 강좌 수강·응답은 각각 반영한다.
- 문항별 점수는 `SUM(강좌별 문항 평균 × 해당 문항 응답인원) / SUM(해당 문항 응답인원)`으로 계산한다. 전체 평점은 `SUM(강좌 평균 × 강좌 응답인원) / SUM(강좌 응답인원)`으로 계산한다.
- 전체집계도 반올림된 교수 평균을 다시 평균하지 않고 강좌별 가중합과 인원 합계로 계산한다. 완료된 공개 객관식·재수강 제외 조건과 기존 반올림 자릿수를 유지한다.
- 적용 범위는 교수별 강의평가평점순(06)이다. 문항 대응 기준·평균 산정 정책이 바뀌면 재검토한다.

## Report Designer 검색 파라미터

- 사용자 승인 기준이며 Report Designer SQL에만 적용한다. MyBatis의 `#{...}` 바인딩과 혼용하지 않는다.
- 문자열 검색 파라미터는 `':(searchUnivSe)'` 형식으로 작성하고, 화면에서 전달하는 파라미터명과 일치시킨다.
- 필수 조건은 해당 업무의 비교 연산자를 사용한다. 대학구분·학년도·학기처럼 정확히 일치해야 하는 조건에는 `=`를 사용한다.
- 선택 입력인 문자열 접두 검색에는 `LIKE ':(searchStdno)' || '%'`를 사용한다. 날짜·숫자·범위 조건이나 정확히 일치해야 하는 업무 조건까지 LIKE로 바꾸지 않는다.
- 선택값이 비어 있을 때 조건을 제한하지 않는지 소스로 확인한다. 필수 파라미터를 누락해 전체 조회하는 방식으로 바꾸지 않는다.
- 분석·DB 직접 확인을 위해 사용자가 명시적으로 요청한 검증용 WITH 쿼리는 중간 결과물로 구분한다. 최종 리포트용으로 전환할 때 서브쿼리로 바꾸고 컬럼·조건·계산식의 소스 차이를 확인한다.
- 검증용 리터럴은 최종 반영 시 파라미터로 교체하고, 언어 조건도 기존 리포트의 언어 파라미터 계약을 따른다.

```sql
AND A.UNIV_SE = ':(searchUnivSe)'
AND A.YEAR = ':(searchYear)'
AND A.SMT = ':(searchSmt)'
AND A.STDNO LIKE ':(searchStdno)' || '%'
```

## 코드 테이블·뷰 별칭

- 공통코드·학과코드 등 코드 관련 테이블과 뷰의 별칭은 `C`로 시작한다. `VW_COMMON_CODE`, `VW_COMMON_CODE_STEP`, `VW_DEPART_CODE_ALL`, `SYS_COMMON_CODE` 등에 적용한다.
- 기본 별칭은 `C + 코드 구분의 첫 알파벳`으로 정한다. 예: `SR_STTS_CD → CS`, `CHG_CD_DTL → CC`, `MJR_SE → CM`, `APLY_STTS → CA`, `SMT → CS`, `REALM_CD → CR`.
- 학과코드 뷰 `VW_DEPART_CODE_ALL`은 `CD`를 사용한다.
- 같은 쿼리 범위에서 별칭이 겹치면 `C` 접두사는 유지하고 뒤 문자를 코드 구분과 관련된 다른 알파벳으로 정한다. 예: `CS`가 이미 있으면 학기 코드는 `CT` 등으로 구분한다.
- SELECT·JOIN·WHERE·GROUP BY·ORDER BY와 서브쿼리의 참조를 같은 별칭으로 일관되게 맞춘다. 별칭 변경만 요청된 작업에서는 조회 조건, 조인 종류, 결과 컬럼명과 DTO 바인딩을 바꾸지 않는다.
다음은 별칭 연결 방식의 예시다. M은 기존 학생 조회 테이블 별칭이며, 이 JOIN을 모든 쿼리에 추가하라는 뜻은 아니다.

```sql
SELECT M.STDNO
     , CD.CD_NM AS DEPT_MJR_NM
     , CS.CD_NM AS SR_STTS_NM
     , CC.CD_NM AS SR_DTL_NM
  FROM SIM_STUDENT_MASTER M
       LEFT OUTER JOIN VW_DEPART_CODE_ALL CD ON CD.UNIV_SE = M.UNIV_SE AND CD.DEPT_CD = M.DEPT_CD AND CD.MJR_CD = M.MJR_CD AND CD.LANG_CD = #{lang, jdbcType=CHAR}
       LEFT OUTER JOIN VW_COMMON_CODE CS ON CS.CD_CLSF = 'SR_STTS_CD' AND CS.CD_ID = M.SR_STTS_CD AND CS.LANG_CD = #{lang, jdbcType=CHAR}
       LEFT OUTER JOIN VW_COMMON_CODE CC ON CC.CD_CLSF = 'CHG_CD_DTL' AND CC.CD_ID = M.CHG_CD_DTL AND CC.LANG_CD = #{lang, jdbcType=CHAR}
```

실제 세부 상태 컬럼이 다른 업무에서는 해당 컬럼을 사용한다. 예제의 별칭 규칙을 적용하며 SELECT 이름·JOIN 종류·키·언어 조건까지 다른 업무 값으로 바꾸지 않는다.

## 동적 조건의 계약

문자열 비교·동적 태그 형식은 common Mapper 문서를 따른다. 선택 조건과 항상 필요한 대학구분·복합 키 조건을 구분하고, 조회와 변경의 범위를 실제 업무에 맞춘다.

## 일괄 INSERT

- 여러 행을 한 번에 저장할 때는 Oracle 방식의 `INSERT ALL`을 사용한다.
- `<foreach collection="list" item="item">`을 사용한다.
- 각 파라미터에 `item.` 접두사를 붙인다.
- 마지막에 `SELECT 1 FROM DUAL`을 작성한다.
- 서비스에서 빈 목록을 차단한 뒤 Mapper를 호출한다.
- 일괄 저장 대상으로 정한 경로에서는 행별 INSERT 대신 위 방식을 따른다. 행별 상태 처리와 실패 순서가 다른 기존 경로까지 임의로 일괄화하지 않는다.

## 조회와 중복 검사

- 대량 처리 반복문에서 사용할 기존 데이터는 목록으로 한 번 조회한다.
- 일괄 처리 대상의 행별 SELECT COUNT(*) 반복은 Service의 DB 조회 적용 범위와 함께 검토한다. 기존 행별 검증 흐름의 변경은 영향 범위를 먼저 확인한다.
- 필요한 컬럼만 SELECT한다.
- 중복 검사 목록은 서비스에서 `Set`으로 변환할 수 있게 단순 값 목록으로 반환한다.

## 정렬·실제 구현과의 차이

정렬 표현은 common SQL 문서를 적용하고 실제 순서·최신 기준은 화면과 설계서에서 확인한다. 기존 정렬 방향을 서식 작업으로 바꾸지 않는다.

기존 쿼리에는 학과 뷰에 DC를 쓰는 등 위 명명 기준과 다른 구간도 있다. 문서 기준과의 차이이며, 이를 전역 예외로 일반화하거나 스타일 정리만으로 전체 파일을 변경하지 않는다.
