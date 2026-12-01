# SQL 작성 규칙

## 적용 범위

- SQL 서식과 의미를 구분한다. 서식 정리 작업에서는 JOIN 종류·검색 조건·정렬 방향·집계 정책을 임의로 변경하지 않는다.
- DB 방언·버전·기존 프로젝트의 바인딩 규약을 따른다. Oracle 예제라고 다른 DB에 Oracle 함수·문법을 강제하지 않는다.
- 실제 필요한 컬럼만 조회한다. SELECT·JOIN·서브쿼리가 어느 응답 필드·검사에 사용되는지 확인한다.

## 키워드·컬럼 정렬

- 주요 키워드 `SELECT`, `FROM`, `WHERE`, `AND`의 우측 끝을 맞춘다.
- `FROM`은 `SELECT` 시작보다 두 칸, `WHERE`는 한 칸 들여쓴다. `AND`는 우측 끝을 맞춘다.
- SELECT 두 번째 컬럼부터 선행 콤마를 사용한다. 컬럼 시작 위치를 맞춘다.
- JOIN은 FROM의 테이블 시작 위치에 맞추고, 여러 의미 있는 조건은 ON·AND를 세로로 정렬한다.
- `GROUP BY`, `ORDER BY`는 키워드와 전체 컬럼 목록을 반드시 한 줄로 작성한다. 컬럼 수나 줄 길이를 이유로 여러 줄로 나누지 않는다. 서브쿼리와 분석함수 `OVER (...)` 내부의 `ORDER BY`에도 동일하게 적용한다.
- 오름차순 `ASC`는 생략하고 내림차순에만 `DESC`를 붙인다.

```sql
GROUP BY C.UNIV_SE, C.YEAR, C.SMT, C.DEPT_CD, C.MJR_CD, C.PRFSR_NO, C.EVL_CYCL, C.LCTR_EVL_TYPE, C.QITEM_SN
ORDER BY C.UNIV_SE, C.YEAR, C.SMT, C.DEPT_CD, C.MJR_CD, C.PRFSR_NO, C.EVL_CYCL, C.LCTR_EVL_TYPE, C.QITEM_SN
```

```sql
SELECT A.TENANT_ID
     , A.RECORD_ID
     , A.PRCS_RSN
     , A.REQUEST_DATE
  FROM APP_RECORD A
       LEFT JOIN APP_STATE S
         ON S.TENANT_ID = A.TENANT_ID
        AND S.RECORD_ID = A.RECORD_ID
 WHERE A.TENANT_ID = #{tenantId, jdbcType=VARCHAR}
   AND A.RECORD_ID = #{recordId, jdbcType=VARCHAR}
 ORDER BY A.REQUEST_DATE DESC, A.RECORD_ID
```

## 업무 흐름에 따른 FROM·JOIN 순서

- 조회하려는 기준 대상을 `FROM`에 먼저 두고, 그 대상에 속하거나 연결되는 관련 대상을 업무 흐름 순서대로 `JOIN`한다. 예를 들어 개설강좌 → 담당교수 → 교원정보 순서로 읽히게 작성한다.
- 기준 테이블은 `A`, 다음 관련 테이블은 `B`처럼 등장 순서에 맞는 별칭을 사용한다. 기존 역할별 별칭이나 프로젝트의 코드 테이블 별칭 규약이 있으면 이를 함께 지킨다.
- 테이블 순서·별칭을 바꾸면 SELECT·ON·WHERE·GROUP BY·ORDER BY·서브쿼리 참조까지 실제 컬럼의 원래 출처에 맞게 변경한다. 기준 대상의 조건은 의미가 같은 범위에서 기준 테이블에 작성한다.
- 이 원칙은 업무 가독성을 위한 작성 순서이며 실제 DB 실행 순서는 옵티마이저가 결정한다. 기존 JOIN 종류·복합키·필터·집계 기준과 OUTER JOIN의 보존 대상을 스타일 때문에 바꾸지 않는다.

```sql
SELECT A.LECTURE_ID
     , B.PROFESSOR_ID
  FROM OPEN_LECTURE A
       INNER JOIN LECTURE_PROFESSOR B ON A.LECTURE_ID = B.LECTURE_ID
```

## JOIN 줄바꿈

- 조건 하나인 단순 JOIN은 한 줄로 작성한다.
- 반복되는 단순 코드명 조회 JOIN은 코드 분류·ID·언어 조건이 여러 개여도 한 줄로 작성할 수 있다.
- 실제 업무 관계·복합 키를 읽어야 하는 JOIN은 ON과 각 AND를 나눈다. 모든 JOIN을 무조건 압축하거나 무조건 펼치지 않는다.
- 서브쿼리를 한 줄에 몰아넣지 않는다. SELECT·FROM·분석함수·JOIN 조건을 각각 읽을 수 있게 정리한다.

```sql
       LEFT JOIN APP_MEMBER U ON U.MEMBER_ID = P.PROCESSOR_ID
       LEFT JOIN CODE_TEXT CS ON CS.CLASS_ID = 'STATUS' AND CS.CODE_ID = A.STATUS AND CS.LANG_CD = #{lang, jdbcType=CHAR}
       LEFT JOIN (
           SELECT H.TENANT_ID
                , H.RECORD_ID
                , H.PRCS_RSN
                , ROW_NUMBER() OVER (
                        PARTITION BY H.TENANT_ID, H.RECORD_ID
                            ORDER BY H.PROCESS_SN DESC
                  ) AS RN
             FROM APP_PROCESS H
       ) P
         ON P.TENANT_ID = A.TENANT_ID
        AND P.RECORD_ID = A.RECORD_ID
        AND P.RN = 1
```

## 조회조건의 코드값·플래그 주석

- 조회 기준을 정하는 코드값·플래그 조건에는 같은 줄 끝에 짧은 `--` 주석으로 업무 의미를 적는다. 값의 의미가 필요한 경우 코드와 표시명을 함께 적는다.
- 코드 의미는 해당 프로젝트의 실제 정의와 사용자 확인을 기준으로 한다. 확인되지 않은 코드명을 추측해서 적거나 예시의 코드값을 다른 업무에 고정하지 않는다.
- 기존 사용자가 작성한 의미 있는 주석은 보존하고, 주석을 추가하면서 비교 연산자·값·제외 조건을 변경하지 않는다.

```sql
AND RLS_YN = 'Y' -- 공개여부
AND QITEM_TYPE = '001' -- 객관식
AND QITEM_SE NOT IN ('003', '004') -- 문항구분: 003/머리말, 004/꼬리말
```

## 별칭과 값의 의미

- 별칭은 대상 역할을 구분할 수 있게 짧고 일관되게 사용한다. 같은 쿼리 범위에서 충돌하지 않게 한다.
- 공통코드·코드 뷰 별칭은 `C` 접두사와 코드 의미를 조합하는 방식을 기본으로 하되 프로젝트에 명시된 규약을 우선한다.
- 원본 컬럼을 그대로 반환하면 불필요한 의미 변경 별칭을 붙이지 않는다. `P.PRCS_RSN AS APRV_RSN`처럼 다른 의미로 바꾸지 않는다.
- `NVL(P.APRV_YN, 'N') AS APRV_YN`처럼 기본값을 적용하고 같은 컬럼명을 유지하는 별칭은 가능하다.
- 계산한 코드·표시명·합계·분석함수 값에는 실제 결과를 설명하는 별칭을 사용한다.
- JOIN을 제거하면 그 별칭을 참조하는 SELECT·ON·WHERE·서브쿼리도 전부 확인한다.
- LEFT JOIN과 INNER JOIN의 의미를 구분한다. 이름 표시용 JOIN을 유효성 검증으로 해석하지 않는다. 사용 여부·언어·활성 조건을 근거 없이 추가하지 않는다.
- 분석함수의 PARTITION BY가 보장하는 단위와 JOIN 조건을 대조한다. 대상·연도당 한 행을 대상당 한 행이라고 가정하지 않는다.

## INSERT·UPDATE·DELETE

- 컬럼·바인딩 값을 선행 콤마로 정렬하고 INSERT 컬럼과 VALUES의 위치를 맞춘다.
- UPDATE는 SET 항목과 WHERE 조건을 각각 줄바꿈한다. 값 변경과 키 조건을 긴 한 줄에 합치지 않는다.
- 조회·수정·삭제의 복합 범위 조건을 일치시킨다. 조직·테넌트 등 필수 조건을 빠뜨리지 않는다.
- SQL Mapper 내부에서는 불필요한 끝 세미콜론을 붙이지 않는다. 별도 실행 스크립트는 해당 DB 실행 형식을 따른다.

```sql
UPDATE APP_RECORD
   SET ABANDON_YN = 'Y'
     , MODIFIER_ID = #{modifierId, jdbcType=VARCHAR}
     , MODIFIED_AT = CURRENT_TIMESTAMP
 WHERE TENANT_ID = #{tenantId, jdbcType=VARCHAR}
   AND RECORD_ID = #{recordId, jdbcType=VARCHAR}
```

```sql
INSERT INTO APP_RECORD (
          TENANT_ID
        , RECORD_ID
        , PRCS_RSN
) VALUES (
          #{tenantId, jdbcType=VARCHAR}
        , #{recordId, jdbcType=VARCHAR}
        , #{prcsRsn, jdbcType=VARCHAR}
)
```

## 날짜·상태·이력

- DB 컬럼이 DATE·TIMESTAMP면 문자형일 때의 TO_DATE 변환을 남기지 않는다. 날짜 문자열이면 저장 형식과 변환 패턴을 일치시킨다.
- 화면에 날짜만 표시해도 DB 값에 시간이 포함될 수 있다. DTO 타입·직렬화·정렬·검색 조건을 함께 확인한다.
- 시간 포함 컬럼에서 종료일 하루 전체를 포함하려면 해당 DB에 맞는 '종료일 다음 날 미만' 조건을 사용할 수 있다. Oracle에서 날짜에 `+ 1`은 다음 날이며 코드 주석에서 비교 목적을 설명한다.
- 선택 기간은 시작일만·종료일만·둘 다·둘 다 없음의 요구사항을 각각 확인한다. 없는 날짜에 임의 기본값을 넣지 않는다.
- 최종 처리일시·단계별 결재일시, 신청상태·처리상태를 구분한다. 다른 테이블에서 의미가 비슷하다는 이유로 같은 코드값·갱신 규칙을 사용하지 않는다.
- 이력의 최신 기준이 일련번호인지 일시인지 확인한다. 순서 번호가 크다는 것과 처리 시간이 최신이라는 것을 자동으로 동일시하지 않는다.

