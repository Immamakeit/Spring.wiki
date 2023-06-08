SQL d 오답노트
===

데이터 모델의 3가지 관점
===
```	
	데이터, 프로세스, 데이터와 프로세스
```

3층 스키마에서 물리적 저장 구조를 의미하는 것
===
```
	내부 스키마
	(개발자 관점)
```

엔티티의 특징
===
```
1. 반드시 속성(attributes)이 있어야 한다
2. 2개 이상의 인스턴스가 있어야 한다.
3. 엔티티에는 유일한 식별자가 있어야 한다.
4. 다른 엔티티와 최소 한 개 이상의 관계가 있어야 한다.

```

엔티티의 유무형에 따른 분류 
===
```
	유형 엔티티, 개념 엔티티, 사건 엔티티
```

특성에 따른 속성 분류
===
```
	기본 속성, 설게 속성, 파생 속성
```

엔티티의 분류
===
```
	키, 메인, 행위
```

최대한 범용적인 값을 사용하고, 유일한 값을 만들기 위해서 사용되는 식별자?
===
```
	인조 식별자
```

데이터 모델링의 고려사항?
===
```
	데이터 중복, 비유연성, 비일관성
```

속성에 이름을 부여하는 방법?
===
```
	1. 해당 기업의 업무 프로세스 분석, 업무에서 사용하는 명칭 사용
	
	2. 속성의 이름은 유일성 보장
	3. 의미가 있는 문자 사용
	4. 서술어, 약어, 문자와 숫자 조합한 복잡한 형태 사용 지양 
```

주식별자로 부적절한 것
===
```
	학생명 (중복 가능성 높음)
```

반정규화를 통한 성능향상과 관련 낮은 것?
===
```
	반정규화를 수행하고 입력을 했다.

	-> 입력은 반정규화를 통한 성능 향상과 관련 없다.
```

정규화 단계에서 주식별자(primary key)와 관련성이 가장 낮은 것
===
```
	제 3 정규화

	-> 제 3 정규화는 주식별자를 제외한 칼럼 간에 종속성을 확인해서 종속성이 있으면 분할하는 과정이다.
```

데이터 모델링 시에 기본키를 선정한 후에도 후보키가 존재하며, 후보키가 기본키의 속성 중 하나를 함수적으로 종속하는 것은?
===
```
	BCNF
```

반정규화, 정규화 설명
===
```
	1. 반정규화를 할 때 범위 처리 빈도, 통계 프로세스, 테이블 조인 수, 대량 번위 처리를 조사해야 함.

	2. 반정규화는 테이블, 속성, 관계 반정규화로 구분된다
	3. 반정규화를 수행하지 않고, 클러스터링, 뷰, 응용 프로그램, 인덱스 조정을 통해서 다른 방법으로 성능을 유도할 수 있는지 고려해야 한다.
```

다음 테이블의 문제점
===

| 특허 출원번호 | 특허명 | 특허 출원자 |
|-------|:-----:|------:|
| 0001 | 임베트스 sqld | 임호진 |
| 0002 | 임베스트 sqlp | 강지영, 임호진 |
| 0003 | 임베스트 보안기사 | 김호동, 강지영, 임호진 |

```
	특허 출원자를 보면 다중값을 가지고 있는 다중값 속성이다. 다중값 속성은 별도의 릴레이션으로 도출되어야 하는데 하나의 칼럼에 삽입했다.
```


Emp 테이블의 이름을 New_Emp테이블로
변경하는 sql문?
===
```
 alter table Emp rename to New_Emp
```

Emp 테이블에 age칼럼을 추가하시오 (age 칼럼은 숫자형 2자리이고, 기본값은 1이다.)
===
```
 alter table Emp add (age number(2) default 1)
```

insert문의 성능을 향상시키기 위해서 butter cache기록을 생략하는 옵션
===
```
	Nologging
```

테이블 공간 초기화, emp 테이블 구조는 삭제하지 않고 데이터를 삭제하는 sql
===
```
 truncate table emp;
```

문자열 결합에 사용되는 것?
===
```
	concat
	
	or

	 ||
```

다음 sql문의 실행 결과
===
**select coalesce(null,'2','1') from dual**

->
```
	2
	coalesce ->  null 이 아닌 첫번째 값.
 
```


다음 sql문의 실행 결과
===
**select ceil(10, 9) from dual**

->
```
	11

	ceil함수는 숫자보다 크거나 같은 최소의 정수를 돌려준다.
```

emp 테이블에서 dept테이블의 기본키 deptno칼럼을 참조하는 외래키 fk_dept를 추가하고자 한다. 적절한 alter문 
===
```
 alter table emp
 add constraint fk_dept foreign key(deptno) 
 references dept(deptno);
```

다음 sql구문을 'limbest', '기술사'로 나오게 수정하시오.(서브쿼리 문제)
===
_select 'limbest', from dual 
union all
select ','기술사' from dual;_

```
select max(A), max(B) from 
(select 'limbest' A, '' B from dual 
union all
select ''A, '기술사' B from dual;)
```

그룹 함수 중에서 각 그룹에 대해서 sub-total을 만들어주는 것?
===
```
	rollup
```

lead(sal) -> sal1번에 있는 것은 sal 칼럼의 다음 행을 보여주고 있는 것이다.
===
```
 select ename, sal,
 lead over ( order by ename) as sal1
 from emp;
```

job은 salesman으로 조회 (connect by)
===
```
 select  level. empno, ename, mgr
 from emp
 start with job = 'SALAESMAN'
 connect by prior  empno = mgr; 
```

rollup query작성
===
```
 select b.dname. a.job sum(a.sal) sal,
 from emp a, dept b
 where a.deptno = b.deptno
 GROUP BY ROLLUP (b.dname, a.job);
```

파티션 인덱스 구분
===
|구분| 주요 내용|
|----|----|
|Global Index| 여러개의 파티션에서 하나의 인덱스를 사용함|
|Local Index| 해당 파티션 별로 각자의 인덱스를 사용한다|
|Prefixed Index| 파티션 키와 인덱스 키가 동일함|
|Non prefixed Index| 파티션 인덱스 키가 다름|


From절에 기술한 테이블 순서대로 조인을 하는 힌트(Oracle)은 무엇인지?
===
```
	ORDERED
```

설명에 해당하는 테이블 생성
===
```
 테이블 이름은 limbest, 컬럼은 id, name, age, id는 기본키,
 name은 null값을 허용하지 않음, age는 정수형 숫자 3자리로 기본값은 1이다 id최대 칼럼길이는 10, name은 20, 단 id는 고정길이이다.
```

->

```
 create table limbest (
	id char(10) primary key,
	name varchar(20) not null,
	age number(3) default 1
 );
```

다음의 가족 테이블을 생성하는 DDL문
===
```
 사원(사번,이름,나이)
 가족(이름,나이, 부양사번)
 가족 테이블의 부양사번은 사원 테이블의 사번을 참조하는
 외래키(Foreign Key) 이다.
```

->

```
 create table 가족 (
	이름 varchar2(20),
	부양사번 varchar2(20),
	나이 number(2) default 1,
	constraint family_pk primary key(이름, 나이),
	constraint family_fk foreign key(부양사번) 
	references 사원(사번)
 );
```

MGR 컬럼에 대해서 인덱스를 생성하는 쿼리
===
```
 create index idx MGR on emp(mgr);

```

Truncate table에 대한 설명
===
```
 where 절 지정 불가
 truncate table은 rollback 될 수 없다.
 자동으로 commit 된다.
 외래키 무결성을 확인하지 않고, 실행된다.
```

emp테이블에서 mgr컬럼값이 null이면 "9999"로 출력되는 
select문
===
```
 select nvl(mgr, 9999) from emp;
```

다음의 날짜 데이터를 문자로 바꾸고 문자에서 연도만 출력하는
SQL구문
===
_select sysdate from dual;_
```
 -> select to_char( sysdate , yyyy );
```

다음의 sql문을 ANSI/ISO 표준 sql문으로 변경하시오 (inner join)
===
_select * from emp, dept where emp.dpetno = dept.deptno_
```
  -> select * from emp inner join dept on emp.deptno = dept.deptno

```

emp 테이블과 dept테이블을 조인했다. 두 개의 테이블에 있는 모든 칼럼을 출력한다. join은 deptno컬럼을 사용한다. 두 개의 테이브 교집합을 조회되게 하고 dept테이블에만 있는 행도 나오게 해야 한다. ISO 표준 select문을 작성하라 (from 절의 테이블 순서는 emp, dept 순이다.)
===
```
 
 select * from emp right outher join dept
 on emp.deptno = dept.deptno;

```
**dept 테이블(순서상 두번째임) 에만 있는 테이블도 조회되게 하려면 오른쪽을 끌어와야 하므로 right outer join을 사용한다.**

select round(10.51234, 1)의 실행결과
===
```
	뒤에 인수가 없으면 정수 부분을 반올림 하면 되지만
	1이 있으므로 소수의 두번째부터 반올림 해서
	
	=> 10.5
```

connect by에 대한 설명
===
```
 1. connect_by_isleaf는 전개과정에서 leaf데이터이면 1을, 아니면 0을 가진다

 2. connect_by_iscycle은 root까지의 경로에 존재하는 데이터를 의미한다.

 3. connect_by_root 는 root노드의 정보를 표시함.

 4. sys_connect_by_path는 하위레벨의 칼럼까지 모두 표시함.
```

속성의 종류
===
_주소는 복합속성_

|종류|설명|
|----|-------|
|단일 속성| 하나의 의미로 구성된 것으로 _회원ID_,_이름_ 등이다.|
|복합 속성| 여러개의 의미가 있는 것 - > _주소_ (시,군,동 등)|
|다중값 속성|속성에 여러개의 값을 가질 수 있는 것 -> _상품리스트_ , 다중값 속성은 엔티티로 분해된다.|

슈퍼타입과 서브타입의 변환방법의 종류
===
```
 One To One -> 테이블 수가 많아서 조인많이 발생, 관리 어렵다. 개별 도출
 Plus -> 조인이 발생 관리 어렵, 슈퍼타입과 서브타입 테이블로 도출
 Single -. 수퍼타입과 서브타입을 하나로 도출, 조인 성능 좋고, 관리 편함, 입출력 성능이 나쁘다.

```

카디널리티 계산하는 식
===
```
 선택도 * 전체 레코드 수
```

Barker표기법, IE표기법
===
```
barker가 훨 단순함.
ie 는 전형적인 까마귀 발, | 등을 사용함
```

정규화
===
```
 속성의 중복값을 제거 -> 1차
 
 복합 인스턴스에 대해 각 인스턴스의 종속성 종복을 제거 -> 2차

 이행함수 종속정 제거 -> 3차

 다치종속성 제거 -> 4차

```

서브쿼리에 대한 설명
===
```
1. 서브쿼리에는 order by구를 사용할 수 없다.
2. 서브쿼리에 여러개 행 반환시 in,any,all,exists등 사용
3. from구에 사용되면 inline view, where절에 사용되면 서브쿼리
4. 서브쿼리는 메인쿼리의 칼럼을 모두 사용할 수 있다.
5. 메인쿼리는 서브쿼리의 칼럼을 사용할 수 없다 (inline view in from 은 사용가능)

```

sql문 실행계획 읽는 순서
===
```
Nested Loop
    Hash Join
        Table Acces full table
        Table Acces full table2
    Table acces(by rowid) table3
        index(unique_scan) pk_table3
        
```

*들여쓰기 많이 들어간 순서대로 같은 레벨이면 묶어서 보고 위에서 부터 아래로 읽는다.*

PL/SQL 사용 순서
===
```
CURSOR선언 -> CURSOR OPEN -> FETCH -> CURSOR CLOSE
```

Oracle 데이터베이스의 계층형 질의에 대한 설명
===
```
 1. startwith는 계층 구조의 시작점 지정 구문
 2. order siblings by는 형제 노드 사이에 정렬을 수행
 3. 루트노드의 level값은 1이다.
 4. 순방향 전개란 부모노드로부터 자식 노드로 전개하는 것이고 역방향 전개는 자식 노드에서 부모노드로 전개하는 방식이다.
```

반정규화의 이유로 올바르지 _않은_것
===
```
 반정규화를 수행하면, 데이터 무결성 보장이 어려움, 중복데이터를 허용하기 때문에

```

erd를 사용해서 여러 네트워크로 분리되어 있는 분산 데이터베이스를 구축하고 운영할때 올바르지 _않은_ 것
===
```
 고객, 주문, 제품, 배송지 정보 데이터에 대한 데이터 무결성 확보가 어려움
```

분산 데이터베이스에 대한 설명으로 옳지 _않은_ 것?
===
```
분산데이터베이스는 지역 dbms와 물리적 데이터베이스 간에 사상이 보장되지 못한다.
 
 -> 지역사항 투명성으로 보장됨에 따라 각 지역 시스템 이름과 무관한 이름이 사용가능하다.
```

ANSI JOIN에서 가장 올바르지 _않은_ 갓
===
```
 SELECT EMP.DEPTNO, EMPNO.ENAME, DNAME FROM EMP NATURAL JOIN DEPT;

 -> 식별자를 사용할 수 없음 Natural join이 사용된 열에는

```
트랜잭션 특징
===
```
 
 원자성
    all or nothing. 트랙잰션 처리가 완전히 끝나지 않았을 경우 = 전혀 이루어지지 않는 경우
 
 일관성
    실행 결과로 데이터베이스가 모순되지 않아야 한다.

 고립성
    트랜잭션 실행 중에 생성하는 결과는 접근불가능
    부분적인 실행결과를 다른 트랜잭션이 볼 수 없다.
    
 연속성
    실행이 성공적으로 완료 시,  그 결과는 영구보장 되어야 함.
 
```

sql문 틀린 이유(rownum)
===
```
 select ename, sal from(select ename, sal from emp order by sal desc) 
 where rownum = 2;

 틀린 이유 ->

 2개의 행을 검색하고 싶으면  rownum<=2 와 같은 값으로 지정해야함
```

window function올바르지 않은 sql문
===
```
 sum(급여) over(partition by job order by empno range between unbounded preceding and unbounded preceding) sal 

 -> 

 end point에 preceding 이 사용됨.
```

인덱스에 대한 설명으로 올바르지 _않은_ 것.
===
```
 인덱스는 Equal조건에서만 사용할 수 있다.

 ->

 Between, > 등으로 범위 검색에도 사용할 수 있다.
```

PL/SQL에 대한 설명이 _아닌_ 것
===
```

 PL/SQL문의 기본구조로 DELCLARE, BEGIN ~ END, 
 EXCEPTION이 반드시 사용되어야 한다.

 ->

 EXCEPTION은 필수는 아님.

```

데이터베이스 무결성 확보를 위한 방안으로 올바르지 _않은_ 것
===
```
 lock
 
---

 제약조건, 애플리케이션 로직검사, 트리거(동시성 제어 문제, 현업에선 사용 x) = O
```

여러 개의 행을 리턴받을 시에 
===
```
 any, all, exist 를 이용한 서브쿼리를 작성해야 함.
```

고유키(Unique key)
===
```
 null값은 허용, 중복은 x
```

테이블에 null값 존재 시
===
```
 select * from mytestA whre name not in (select name from mytestB);

 -> 테이블에 null값이 있으므로 not in을 사용 시 모든 조건이 false가 되어서 0건이 조회됨
```