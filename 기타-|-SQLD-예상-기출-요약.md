
sql d  예상 기출
===

---

select 문 정렬
===
```
from- where - grouby - having - select - orderby
```

DML
===
```
	tcl과 관련(rollback, commit)
	select
	insert
	delete

	merge -> tcl과 관련 없 
	
```

DDL
===
```	
	create, alter, modify, drop
```

DCL (TCL 과 연관지어서 나옴)
===
```	
	grant(on to),
	revoke

	role(객체,여러개 보유 가능)
```
```
	 truncate( 입주민 퇴거,구조 남음)
	VS
	 drop( 건물 철거 )
```

TCL
===
```	
	rollback, commit

	auto commit off
	and 
	begin transaction
	== DDL 커밋기능 삭제
```
```
	 truncate 
	VS
	 delete
```

select
===
```
	distinct(지각 기능)
	-> 중복값 제거

ex) distinct deptno, mgr == group by(deptno, mgr)
```

alias(select절 경우, from절 경우)
===
```
	select -> 1. select as 생략가능
			  2. 컬럼명에 띄어쓰기 있는 경우
	from -> !as 사용불가!
```

concat (concat인수가 반드시 두 개여야함.)
===
```
	+ -> sql server
	|| -> oracle
```

논리연산자
===
```
	AND -> A 와 B 둘 다 만족.
	OR -> A B 둘 중 하나만 만족.
	NOT -> A B 둘 다 아님.
```
```
	연산순위
	1. not
	2. and
	3. or
	-> 3개 항이 같은 절에 있을 때 위 순서대로 처리되어야 함.

```

sql 연산자
===
```
	between and -> a between 1 and 2 
	-> 1 <=  a <= 2 
	
	in -> a in (1, 2, 3) 
	-> a =1 or a=2 or a=3 

```


like , escape
===
```
	_ -> 미지의 한 글자
	% -> 0이상의 글자

	ex) _L% = 이름의 두 번째 글자가 L인 사원들 전부가 해당.

	ename like 'A_A' 

	escape -> 와일드카드를 문자로 취급.
	ex) A_A -> A@_A -> 언더바를 문자로 취급.
	@ 가 아니라 아무문자 취급 가능

```

Rownum (oracle)*
===
```
	where 절에서 rownum 
	=> 1인경우 포함.
	적층 구조, 범위형태로 부여.	
```
```
	ex)
	select empno, sal 
	from emp
	where rownum <= 3
	order by sal desc(sal 기준 정렬)

	=> order by sal 가장 마지막에 실행.
	=> 그래서 rownum이 3이하인 애들이 먼저 뽑힘 (무작위인 상태로)
	=> 그 이후 order by 가 실행 
	=> 무작위 상태 위에 3컬럼이 출력되고 그 이후에 거기서 sal 기준 내림차순 (큰값이 맨위) 정렬된 채 출력된다. 
```


TOP (sql server)
===
```
	select top(n)(컬럼명) => 컬럼 출력시 상위 n개를 가져오겠다는 뜻
```

Null
===
```
	 부재, 모르는 값
```

Null 계산
===
```
	null 산술연산

	null + 2
	nul - 4
	null * null

	=> null이 출력
```

```
	null 비교연산

	null = null
	=> 얘네가 where절에 들어가면
	false와 같이 출력
```

null 정렬의 의미
===
```
	oracle에서는 무한대
	-> null이 있는 값을 정렬시(오름차순 시)
		맨 마지막에 null이 나옴.

	sql server에서는 최소의 의미 -> minus 무한대
	-> null이 있는 값을 정렬시(오름차순 시)
		맨 처음에 null이 나옴.
```

nvl, nvl2, isnull, null if, coalesce
===
```
	(암기 형태)
	1. nvl, nvl2, isnull, => 널뛰기
	2. isnull => 같이 놀자
	3. coalesce => 널아닌 첫번째 값.

```
_예시_
```
	nvl = (값1,값2)
	-> 값 1 is null = 값2

	nvl2 = (값1,값2, 값3)
	-> 값1 is null = 값3
	-> 값1 is not null = 값2

	isnull = (값1,값2)
	-> nvl과 동일한 합수

	null if = (값1, 값2)
	-> 같으면 null, 다르면 값1

	coalsece = (값1, 값2 ....)[무한대]
	-> null, null, 2 = 2
	-> 2,1,3 = 2
```


정렬의 특성(order by)
===
```
	1. 가장 마지막에 실행.
	2. 성능이 느려질 가능성(쿼리문 실행 시)
	3. null 값과의 관계
		oracle -> 무한대 취급
		mysql -> minus 무한대 취급
```	
_정렬 종류_
```
	1. 컬럼번호 정렬
	-> 출력되는 컬럼의수보다 큰 값 불허

	2. 인수 두개 출력
	-> ex) sal desc, ename asc
		= sal 이 같으면  ename 오름차순
	
	3.출력되지 않는 컬럼명으로 정렬 후 출력 가능
	ex) select ename orderby sal (가능)
	
```

숫자 함수
===
```	
	round(자릿 수 확인) 
	ex) round(138 94)인수 <- 파악
			  012엣 반올림

	ceil(oracle) / ceiling (sql server)

```

문자열 함수
===
```
	upper -> 대문자화
	lower -> 소문자화
	Lpad (hello, 10, '*') -> *****hello
	Rpad (hello, 10, '*') -> hello*****

	Trim
	Ltrim -> 왼쪽 공백 제거
	Rtrim -> 오른쪽 공백 제거

	substring -> (6, 5)여섯번째 위치부터 5개의 문자를 출력
	
	nstr(5) -> 5번째 문자를 출력
```

날짜 함수
===
```
	to_char
	to_date
	-> 데이터의 형변환을 일으키는 함수.

	sysdate(oracle) ->  현재시간 출력
	getdate() (sql server) -> 현재시간

	날짜데이터 + 100 -> 100일 이후( day 가 단위 default)
```

decode / case
===
```
	case 
	(조건1) when then
	(조건2)when then
	else
	-> else 가 없는 경우 조건1, 조건 2만족 못하면 null 값 출력.
	end
```

집계 함수*
===
```
	null과의 관계
	ex) 
	| A칼럼 | B칼럼 ||C칼럼|
	|-------|-------|-------|
	| null  | null  | 1  | 
	| 3     | 2     | 2  |
	| null  | 2     | 3  |
	-> sum(A) = 3
	   sum(B) = 4
	   count(A) = 1
	   count(*) = 3 -> 행을 하나하나 다셈
	   
	   sum(A+B+C) = null이 포함되면 null로 출력 => 7 [A+B+C라는 컬럼을 새로 만들고 거기서 sum() 을 돌릴 것!]

	   sum(A)+sum(B)+sum(C) = 3+4+6=13

```

group by
===
```
	지각기능 존재
	where 다음에 실행됨
	group수준으로 정보를 바꿈.
	having은 그룹에 대한 조건식
```

JOIN
===
```
	1. natruan join using -> 중복된 컬럼 사라지고 하나만 출력, 제일 앞에 등장
	* using은 alias 사용안됨.
	
	2. left, outer 조인
	ex) A left outer join B
	 = A col1 = B col1 (+)
	 left는 오른쪽에 붙임

	 3. join하면 할수록 뚱뚱해짐, 컬럼이 늘어남 left면 오른쪽으로 새컬럼들이 붙고
	 right면 왼쪽으로 새컬럼이 붙음.

	 4. from a,b,c 면 a b 를 합하고 그 결과가 c 랑 조인하는 순서임.

```

서브쿼리
===
```
	바뀌는 관계

	select -> scalar
	from -> inline view =          	  메인쿼리   컬럼사용가능
	where -> 거의 모든 서브쿼리(중첩서브쿼리)
	group by -> (x)
	having -> 거의 모든 서브쿼리 (중첩서브쿼리)
	order by -> scalar사용 가능
```

```

	row 한개를 볼때 전체 컬럼을 다 봄.

	select
	from
	where {
		select from b
		a col1
	}
```
in,any, sum, all, exist
```
	exist는 모든 문자 출력가능, 존재하기만 하면 true, 없으면 false
```

집합연산자
===
```
	union -> 정렬O,느림
		  -> 두 개 합침
		  -> 중복값 한번 출력

	intersect -> 정렬O,느림
		 	  -> 교집합 출력
	minus(oracle) -> 정렬O,느림
	except(sql server) -> 정렬O,느림
			  -> A minus or except B 
			  -> A 에서 B에 해당하는 값 공유값 포함 빼고 출력
	union all -> 중복O,정렬작업X,빠름
			  -> 중복값 두번 출력
```

제약조건
===
```
	pk = unique + not null
	unique
	not null
```

VIEW
===
```
	독립성 -> 참조 데이ㅓ 바뀌면 자동으로 바뀜
	편리성
	보안성
```

그룹함수
===
```
	roll up 
	ex) 인수가 두개인 경우
		roll up (A,B) , roll up ( B,A ) = 결과가 같지 않음, 계층 구조 진행

	cube
	ex) cube (A,B) , cube ( B,A ) = 결과가 같음

	grouping sets

	=> 예상문제 
	1. null값이면 다 칠함.
	2. 총합행이 있으면 roll up, cube중 하나
	3. 양 쪽으로 둘다 결과가 나오면 cube
	4. 하나면 roll up
	5. 행의 수가 적어보이면 roll up, 많아 보이면 cube

	grouping
```

윈도우 함수
===
```
	rows -> 차이점
	range -> 같은 값
	rank -> 중복 건너뜀 = 1등 1등 3등
	dease rank -> 건너뛰지않음 = 1,1,2,3
	partition by
	order by
```

계층형 질의
===
```
	prior 자식데이터 = 부모데이터

	부모데이터에서 자식데이터 -> 순방향
```
_예시_
```
	level2 King ename
	level2 James mgr
	level3 Scott

	prior ename = mgr
```

절차형 PL/SQL
===
```
	Exception = 생략형
	procedure = 반드시 값이 안나옴
	user defined function = 반드시 값이 나옴
	trigger = commit,rollback 안됨
```
---

데이터 모델링
===
*업무를 모델링*
```

	1. 데이터 구조화론 -> 프로세스중심 데이터베이스

    2. 데이터 자체 -> 관계형 데이터베이스

	3. 객체 자향 데이터베이스 (현업에서 망함)
	-> sql 안 먹힘
```

엔티티 (업무상 관리하고자 하는 대상)
===
```
	ex) 병원에서 환자를 관리할 때 엔티티
	-> 환자
```
*특징*
```
	1. 특성을 두 개이상 가져야 한다.
	2. 인스턴스 두 개 이상 가져야 한다.
	3. 관계는 하나 이상 가져야 한다.
	4. 업무에서 사용해야함,업무 프로세스에 이용되어야 함.
	5. 복잡하지 않고 명료해야함
```

*분류*
```
	유형

	개념

	사건
----------
	기본

	중심
	
	행위
```

속성 (관리하고자 하는대상의 특성, 인스턴스)
===
```
	엔티티가 가지는 실제값
```
*분류*
```
	기본
	설계
	파생
```
도메인
===
```
	데이터 유형, 크기, 제약조건

	ex) 물리적 데이터 모델링에서
		check, primary key가 해당.
```

관계
===
_그리는 방법_
```
필수관계는 둘 다 까마귀 발

	1. IE 표기법
		pk 를 위에 롤리고 나머지 일반 속성 아래로 그림
		
		까마귀 발에 - 그으면
		1 >-  -|< 2 ==  1번이 2번을 optional, 2번이 1번을 mendatory

	2. Barker 표기법
		식별자는 # , 나머지는 O fh
		실선(mendatory)과 점선(optional).
```
*식별자 비식별자 표기법 (IE에만 있음)*
```
	점선 = 비식별자
	실선 = 식별자
```
*주식별자 특성*
```
	유일성
	최소성
	불변성
	존재성(not null)

	위에 전부 만족 시 후본키가 되고
	그 중에서 선정된 게 기본키(primary key)
	선정되지 않은 키 -> 대체키
```
*식별, 비식별*

  |식별|비식별|
  |--------|--------|
  |강한관계|약한관계|
  |sql구문 복잡|불필요한 조인 다수,느려짐|
  |pk수 증가|pk수 관계없음|
  
*ERD 서술규칙*
```
	1. 시선에 따라 좌상단에서 우하단 순으로
	2. 관계명 반드시 표기하는 건 아님.
	3. UML은 객체지향 모델링에서만 쓰임.
```

성능 데이터 모델링
===
```
1. 아키텍처 (구조를 고침)-> 파티션, 테이블 정규화, 반정규화
== 빠름, 더 성능이 좋음

2. sql 명령문 -> join수행원리, optimizer, 실행계획

```

정규화
===
```
	1차 정규화
	-> atomicity확보, 속성 두개인 거 짜름
	
	2차 정규화
	-> 부분 함수 종속성 제거
	
	3차 정규화
	-> 이행 함수 종속 제거

	BCNF
	-> 후보 키가 상속하는 거 제거. 후보키를 뜯어냄 복합키에 포함되어 있는 경우

```

*효능*
```
	select 절에서는 join때문에 느려질 수 있음

	insert, update 성능이 좋아짐, 테이블이 적어지기 때문
```
**성는 개선 수행전에 정규화가 가장 먼저 수행됨**

반정규화
===
```
	데이터 무결성 해침.

```
_대상 분석_
```
	대 량범위 처리 빈도수 조사
	범 위 처리 빈도수 조사 
	한 
	통 계처리 여부
	조림

```


_대체 방법(얘네도 안되면 반정규화)_
```
	응 용 시스템 변경(application)
	클 러스터링
	뷰 테이블 처리 고려
	인 덱스 처리 권유
```

_반정규화 기법_
```
테이블 = 병합(1:1, *슈퍼/서브, 1:n )
	     분할 (
			부 분테이블,
			통 계테이블,
			중 복테이블
			 )

속성 = 파생컬럼, 오류, 이력컬럼추가
	   pk -> fk일반속성으로 편입, 중복속성

관계 = 중복관계 추가 (not neccesary)

```

Row migration, changing 해결방법
===
```
	=> 파티션 - (
		list,
		range(관리쉬움, 가장 많이 쓰임), hash(관리어렵)
	)
```

슈퍼/서브타입
===
```
	용량 -(
		
		작은 경우 : one to one 타입 사용
		-> ㅁ-ㅁ-ㅁ-ㅁ , 트랜젝션이 개별로

		큰 경우 : 트랜젝션 유형으로 분류
	)

	트랜젝션 -> (
		
		1. 공통/차이 ㅁ<ㅁㅁ

		2. 전체 통용  = 하나의 통합된 테이블
					!큰 네모!
	)


```

분산 데이터 베이스
===
```
	투명성 확보

여러 개 서버로 뜯어놓음 = 반정규화와 유사 
	-> 무결성 해침
```

Join 수행 원리*
===
```
NL -> (
	random access
	대용량 soring작업에 유리
);

Sort merge -> (

	join 기준으로 정렬

)

Hash -> (

	등가조인 only

	Hash(함수) 처리를 위해 별도 저장공간 필요

	선행 테이블이 작음.
)

```

옵티마이징
===
```

	Rule Based Optimizer -> 방법 기준

	Cost Based Optimizer -> 싼 거 기준
```

인덱스
===
```
	사용하지 않는 때 -> {부정형, like, 묵시적형변환}

	사용 시 느려지는 경우 -> {
		insert, update, delete (DML)
		들의 성능이 저하됨
	}
```

실행계획
===
```
	순서 ->

	1. 들여쓰기(tab) 이 많을수록 우선순위 높음

	2. 같은 레벨이면 위에 있는 에가 먼저 사용


	3. 들여쓰기 안에 들여쓰기 얘들은 관계 된 애랑 묶여서 다님, 같은 레벨이라면 뭉텅이
	우선순위는 들여쓰기로 구분.

	ex)
	1
		2
			3
		4
			5

	=> 실행 순서
	3 2 5 4 1
		

```

---


