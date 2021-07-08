# 튜닝

## 1. 팁
### 쿼리 자체 수정보다 힌트 추가하는 방법 추천

1. 방법

### 전체적으로 몇 초 걸리는지 파악

ii.	실행계획 보고 첫 번째 from 절 or with 절부터 원인 파악 > 느린 곳이 어딘지
iii.	테이블 속성 확인 필수 – 건수 등
iv.	Join된 테이블일 경우, 드라이빙 테이블 등 각 건수 파악 > 인덱스로 되는지도 파악 필요
outer join > swap-join-input 
v.	Index가 좋은지, FULL SCAN이 좋은지.. 등으로 힌트 추가
vi.	사용자 함수가 있을 땐, 사용자함수를 SELECT로 바로 호출하지 말고 아니라 FROM DUAL로 호출한 다음 사용

C.	힌트 정리
i.	Materialize
1.	View 형태로 temp table 만듦
2.	밑에서 반복해서 쓸 때 사용
ii.	Swap_join_filter()
추가된 Right Join을 제어하기 위한 Hint이다. Right Join이란 Join Order가 왼쪽(Left)에 올 수 밖에 없는 Table의 Join 순서를 

오른쪽(Right)에 오게끔 변경한다는 의미
Join의 왼쪽(Left) 위치에서 오른쪽(Right) 위치로 변경한다.
출처: https://argolee.tistory.com/33 [놀멍]
iii.	px_join_filter(DM)
구성요소가 집합의 구성원인 지 점검하는데 사용되는 확률적 자료 구조이다. Bloom Filter 는 두 집합의 원소가 한쪽은 적고 한쪽은 많은데, 그 교집합이 수는 적을 경우 탁월한 성능을 보인다 . 교집합은 오라클의 조인에 해당하며, bloom filter 는 대용량 데이터를 조인 할 때 더욱 효과적이다.
Bloom Filter 를 사용하기 위해서는 몇 가지 전제 조건이 필요한데 , 정리하여 보면 아래와 같다 .
조인방법 은 반드시 Hash Join 또는 Merge Join 이어야 한다 .
Partition Table 조인이어야 한다 ( 조인 Key 는 Partition Key 여야 한다 ).
Partition Table 조인이 아닌 경우라면 , Parallel Query 이어야 한다 
parallel Query 도 아니고 partition table 도 아닌 경우라도 Inline View 안에 Group by 를 적절하게 포함한 경우엔 Bloom Filter 를 사용할 수 있다 ( 조인 칼럼 은 Group by 절에 사용된 칼럼 이어야 한다 ).
iv.	No_index
1.	
v.	NO_MERGE VS NO UNNEST
서브쿼리 튜닝
NO_MERGE : 뷰나 인라인뷰에 사용, 인라인 뷰 = from절의 서브쿼리
NO UNNEST : 인라인뷰 외의 where 절 등의 서브쿼리에 사용
	NO_MERGE	NO UNNEST
공통점	서브쿼리를 해체하지 말아라
차이점	뷰나 인라인뷰에 사용, 인라인 뷰 = from절의 서브쿼리	인라인뷰 외의 where 절 등의 서브쿼리에 사용
		https://everyday-deeplearning.tistory.com/entry/ORACLESQL-%ED%8A%9C%EB%8B%9D-%EC%84%9C%EB%B8%8C%EC%BF%BC%EB%A6%AC-%ED%8A%9C%EB%8B%9D%EC%A1%B0%EC%9D%B8-%ED%9E%8C%ED%8A%B8-nomerge-nounnest


vi.	Where 절에 있는 Or 조건 빼는 방법 
1.	Union all로 분리시키기
2.	USE_CONCAT
항상 일어나진 않는다… 옵티마이저의 판단에 따라 적용된다.
3.	새로운 with절 추가하기
vii.	MERGE_AJ 
1.	AND NOT EXISTS (-- PRIME 기준 제외 대상 조회
          SELECT  /*+ merge_aj */
viii.	parallel_index(A 2)
1.	index사용하면서 parallel 쓰고 싶을 때 사용

====================================

수행 방식에 따른 조인의 종류별 비교
-	Nested loop join, sort merge join, hash join
	 조인하고자 하는 데이터의 양과 특성에 따라 성능에 유리하게 작용하는 조인 방식은 달라진다.

	                /수행 방식	/선택 기준	/INNER TABLE의 조인 컬럼 인덱스

NESTED LOOP JOIN	/드라이빙 테이블의 데이터를 WHERE 절에 정의된 검색 조건으로 걸러낸 후, 조인 대상 테이블( INNER TABLE )의 데이터에 반복 접근하여 조인	
/드라이빙 테이블의 접근해야 할 대상 데이터 수가 적은 OLTP 업무에 유리

드라이빙 테이블의 조건에 해당하는 데이터가 적고, (제일 중요)
INNER TABLE의 조인 조건인 컬럼에 인덱스가 존재할 때,
---------고려 사항----------
1.	드라이빙 테이블을 잘 선정했는가?
2.	조인 순서가 효츌적인가?
3.	드라이빙 테이블의 인덱스가 적절한가?
4.	INNER TABLE의 조인 컬럼에 인덱스가 있는가를 판단	 /반드시 필요


HASH JOIN	/드라이빙 테이블로부터 생성한 HASH TABLE의 데이터와 INNER TABLE데이터의 해시 값을 조인
/많은 양의 데이터를 조인해야 할 경우, 조인될 두 테이블 중 하나를 해시 테이블로 선정하여 
조인될 테이블의 조인 키 값을 해시 알고리즘으로 비교하여 매치되는 결과값을 얻는 방식
	= 비교를 통한 조인에서만 사용
조인 대상 데이터가 많은 배치 업무에 유리
조인 컬럼이 정렬되어있지 않을 때, 권고
검색해야 할 데이터의 양이 많아 테이블의 전체를 읽는 것이 유리할 때, 사용      /반드시 필요하진 않음

SORT MERGE JOIN	/조인 컬럼을 기준으로 두 테이블의 데이터를 정렬한 후 조인	/조인이 아니면서 조인 대상 데이터가 많은 배치 업무에 유리	/반드시 필요하진 않음


===============================

HINT
-	Join 방식에 따른 힌트
	조인 순서
	여러 테이블을 조인할 때, 조인 순서가 중요한 영향을 미치므로, 변별력이 높은 테이블이 먼저 수행되도록 고정시킬 필요가 있다.
	ORDERED : from 절 순서대로
	LEADING( b a c ) : 기입 순서대로
	Ex) from절에 sub쿼리가 있어, join하고 where 절에 조건이 적용되는 쿼리 >> 순서변경으로 where 절이 먼저 적용되게 함.
	Use_hash
	조인 시, 드라이빙 테이블의 검색가 대부분일 경우, hash join이 유리.
	Use_nl
	조인하여 추출된 결과가 적을 경우 사용
	Leading 등 조인 순서를 명시하는 것이 더 정확한 튜닝이다.

-	접근 경로 및 인덱스 - Scan 방식에 따른 비교
	Full
	FULL( table_name )
	어떨 때 사용?
	FULL TABLE SCAN을 하고자 할 때.
	Index scan이 적합하지 않음에도 불구하고 실행 계획에서 index scan을 채택하고 있는 경우
	Order by 절에서 정렬하라고 하는데 index를 scan할 때, 사용 >  order by 절이 있을 때는 full 스캔이 편함
	INDEX 보다 FULL이 유리할 때
	변별력이 좋지 않은 컬럼이 인덱스로 있으면 FULL이 유리할 수도 있다.
	통상적으로 10~15% 검색, 그러나 1억건의 10퍼면 1,000만건이다. 이럴때는 FULL SCAN이 유리하다.

	Index
	INDEX( table_name or별칭  index_name )
	어떨 때 사용?
	성능 검색에 유리하지 않은 인덱스를 쓰고 있는 경우, 유리한 인덱스로 유도
	Where 절에서 사용하는 조건 중 변별력이 높은 인덱스로 유도
	인덱스를 사용할 수 없을 때…
	컬럼의 내, 외부 변형
	A컬럼이 숫자형일때,
EX) WHERE A = ‘1234’  > WHERE A = TO_NUMBER(‘1234’)
	WHERE A LIKE
	IS NULL, NOT NULL로 비교
	LIKE 검색 시 변수 앞 % 사용
	여러 칼럼에 OR 조건 사용
	UNION ALL로 변경
	부정형 비교
	인덱스 컬럼 선정 기준
	조건절에 자주 등장하는 컬럼, 조건에 해당하는 것이 15~20%정도일 때
	항상 ‘=’조건으로 비교될 때
	분포도가 좋은 컬럼, 하지만 데이터 양이 크면 주의 필요
	ORDER BY 에서 자주 사용하는 정렬 순서로 컬럼 순서 지정

-	기타
	PARALLEL( table_name degree )
	하나의 작업을 여러 개의 서버 프로세스가 동시에 병렬로 처리하도록 설정하는 힌트
	쓰기 좋을 때는? >> 대량의 데이터를 가지고 할 수 밖에 없는 작업의 성능개선을 위해
	대상을 걸러내는 검색조건이 없을 때
	순위 정할 때
	MERGE & NO_MERGE
	뷰의 merge란, 뷰를 통해 데이터를 가져오는 작업을 최적화하고자, 메인쿼리의 조건들과 병합하여 최소한으로 테이블에 접근하도록 내부적으로 sql을 변형시키는 것.
	언제 사용?
	서브쿼리가 있을 때, 각 테이블에서 조회되는 것이 유리할 때 NO_MERGE 사용
	뷰나 인라인뷰에 사용, 인라인 뷰 = from절이 서브쿼리일 때
	UNNEST & NO_UNNEST
	서브쿼리와 메인쿼리를 합쳐 조인 형태로 실행계획을 변형하도록 유도
	NO_UNNEST : 조인 형태로 되지 않게 막을 때
