# Mapper·MyBatis XML 작성 규칙

## 인터페이스

- 기존 Mapper annotation과 빈 명명 방식을 따른다. 다른 프로젝트의 annotation을 의존성까지 추가하여 도입하지 않는다.
- Mapper 메서드와 XML statement ID를 정확히 맞춘다.
- 선언과 JavaDoc 형식은 [java-style.md](java-style.md), SQL 표현은 [sql-style.md](sql-style.md)를 따른다.
- 조건 전달은 기존 DTO·Map·단순 인자 계약을 따른다. DTO 선호를 이유로 회사의 Map이나 공개 시그니처를 재편하지 않는다.
- 메서드명은 프로젝트의 조회·저장 동사 규약 안에서 대상 역할이 드러나게 작성한다. 아래 select 예제를 이유로 기존 get·set 명명 계약을 변경하지 않는다.
- 일괄 INSERT라는 이유만으로 메서드명에 불필요한 List 접미사를 추가하지 않는다. 기존 공개 이름은 요청 없이 바꾸지 않는다.

```java
/**
 * 신청 처리이력 목록 조회
 * @param keyDto 신청 키
 * @return 신청의 처리이력
 */
List<RecordDto.ProcessResponse> selectProcessList(RecordDto.KeyRequest keyDto);
```

## XML과 파라미터

- namespace는 실제 Mapper 경로와, resultType은 실제 응답 DTO 경로와 맞춘다. 내부 정적 클래스의 표기는 사용하는 MyBatis 규약에 맞춘다.
- statement 바로 위에 `<!-- 목적 -->` 주석을 둔다. 조회 대상과 실제 반환 내용을 간결하게 적는다.
- 파라미터명·DTO 필드·SELECT 별칭·응답 필드를 일치시킨다. 기존의 jdbcType 명시 방식을 유지한다.
- 공통 쿼리 조각은 같은 파일의 재사용 지점이 있을 때 사용한다. `<include>`가 해결되는 namespace와 refid를 확인한다.
- 같은 조각을 여러 SELECT에 쓰는 경우 뒤에 붙는 AND·ORDER BY가 문법적으로 이어지는지 확인한다.
- 값 유무로 목록·단건을 합칠지는 실제 반환 타입·사용처를 확인해 결정한다. 쿼리 수를 줄이려고 단건·목록 계약을 임의로 바꾸지 않는다.

## 동적 조건을 읽기 쉽게 작성

- `<if>`와 조건 SQL을 한 줄에 몰아넣지 않는다. 여는 태그·SQL·닫는 태그를 각각 배치한다.
- 선택 문자열은 null과 빈 문자열을 모두 검사한다. 서버가 반드시 설정해야 하는 필수 WHERE를 선택 조건으로 바꾸지 않는다.
- `<choose>`, `<when>`, `<otherwise>`도 중첩 구조가 보이게 줄을 나눈다.
- 같은 값의 비교 방식은 기존 MyBatis 규약을 따른다. 한 글자 문자열은 OGNL이 문자로 해석할 수 있으므로 문자열 equals 방식으로 명시한다.
- WHERE에 필요한 AND를 동적 분기 밖에 잘못 두거나, 연산자와 컬럼 선택이 읽기 어렵게 흩어지지 않게 한다.

```xml
<if test="searchRecordId != null and searchRecordId != ''">
   AND A.RECORD_ID = #{searchRecordId, jdbcType=VARCHAR}
</if>
<if test='"C".equals(rowStatus)'>
   AND A.STATUS = 'C'
</if>
<if test="searchEndDate != null and searchEndDate != ''">
    <choose>
        <when test="searchDateType == 'requestDate'">
           AND A.REQUEST_DATE &lt; TO_DATE(#{searchEndDate, jdbcType=VARCHAR}, 'YYYY-MM-DD') + 1
        </when>
        <otherwise>
           AND A.PROCESS_DATE &lt; TO_DATE(#{searchEndDate, jdbcType=VARCHAR}, 'YYYY-MM-DD') + 1
        </otherwise>
    </choose>
</if>
```

- 날짜 예제는 조회날짜 종류가 유효한지 확인된 Oracle 조건의 형식이다. 실제 허용값·DB 방언을 확인하여 적용한다.

## 일괄 처리와 검증

- 서비스에서 빈 목록을 확인하고 Mapper를 호출한다. 행별 조회·INSERT를 반복하기 전에 일괄 조회·저장이 가능한지 확인한다.
- Oracle의 기존 방식이 INSERT ALL이면 foreach의 item 접두사와 마지막 SELECT 1 FROM DUAL을 맞춘다. 다른 DB에는 해당 DB의 지원 방식을 사용한다.
- 필요한 컬럼만 SELECT하고 실제 사용하지 않는 최신 이력 JOIN·서브쿼리·응답 필드를 관성적으로 유지하지 않는다. 제거 전 전체 사용처와 검증 의존성을 확인한다.
- SQL 텍스트 안에 입력 중 섞인 한글·자모·충돌 표시가 없는지 확인한다. XML 문법 검사는 SQL 실행 검증을 대신하지 않는다.
- 별칭이 실제 FROM/JOIN에 존재하는지, 단건 조회가 여러 행을 반환할 수 없는지, 조인 키·분석함수 파티션을 확인한다.

