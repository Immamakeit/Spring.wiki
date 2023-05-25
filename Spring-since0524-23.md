Welcome to Spring

_0524_

Codes will be displayed below
app.java/ context에서 가져온거 세팅 하는것(_복붙_)

```
package com.exam.spring03;

import org.springframework.context.support.GenericXmlApplicationContext;

public class App {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		
		GenericXmlApplicationContext ctx = new GenericXmlApplicationContext( "classpath:com/exam/spring03/context.xml" );
		
		//new 없이 생성
		HelloBean1 helloBean1 = (HelloBean1)ctx.getBean("helloBean1");
		
		
		helloBean1.sayHello("홍길동");
		
		ctx.close();

	}

}

```
 HelloBean1 helloBean1 = new HelloBean(); 와 같은 과정이라고 볼 수 있다.

각 클래스들이 호출되는지 알아보려면 _sysout_ 찍어보기 _생성자_ 만들어서 그 안에다가.


__이건 스프링 입장에서 비효율적인 처리__

```
public BoardTO(BoardTO to) {
		// TODO Auto-generated constructor stub
	//	System.out.println("boardTo 호출 (boardTO to)");
	//	this.seq = to.getSeq();
	//	this.subject = to.getSubject();
} 

```

__스프링 입장에서 효율적인 처리__
```
	public BoardTO(String seq, String subject) {
		// TODO Auto-generated constructor stub
		System.out.println("boardTo 호출 (String seq, String subject)");
		this.seq = seq;
		this.subject = subject;
	}
```
#Context 에서 이미 to에 벨류값을 집어넣주고 있고, 굳이 to객체를 또 생성할 필요가 없다.
*value가 다수일 때* 매칭되는 순서는 TO생성자 안에 지정된 순서대로 맞춰서 들어가진다 _!유의!_
```
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.3.xsd">
	
	<bean name="to" class="com.exam.spring08.BoardTO">
		<constructor-arg value="1" />
		<constructor-arg value="제목1" />
	</bean>

	<bean name="listAction2" class="com.exam.spring08.ListAction" scope="prototype">
		<constructor-arg>
			<ref bean="to"/>
		</constructor-arg>
	</bean>
	
</beans>

```
BoardTO 

```
package com.exam.spring08;

#public class BoardTO {
	
	private String seq;
	private String subject;
	                         
                     __여기 입력된 데이터 순서대로 배정__
	public BoardTO(String seq, String subject) {
		// TODO Auto-generated constructor stub
		System.out.println("boardTo 호출 (String seq, String subject)");
		this.seq = seq;
		this.subject = subject;
	}
	
//public BoardTO(BoardTO to) {
		// TODO Auto-generated constructor stub
	//	System.out.println("boardTo 호출 (boardTO to)");
	//	this.seq = to.getSeq();
	//	this.subject = to.getSubject();
//}

	public String getSeq() {
		return seq;
	}

	public String getSubject() {
		return subject;
	}
	

}

```

#ListAction Class
```
package com.exam.spring08;

public class ListAction {
	
	private BoardTO to;
	
	public ListAction(BoardTO to) {
		// TODO Auto-generated constructor stub

		System.out.println("ListAction 호출 (BoardTO to)" + to);
		this.to = to;
	}
	
	public void execute() {
		System.out.println(to.getSeq());
		System.out.println(to.getSubject());
	
	}
	
	
}
```
App 실행클래스
```
package com.exam.spring08;

import org.springframework.context.support.GenericXmlApplicationContext;

public class App {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
			
		GenericXmlApplicationContext ctx = new GenericXmlApplicationContext("classpath:com/exam/spring08/context.xml");
		
		ListAction listAction2 = (ListAction)ctx.getBean("listAction2");
		listAction2.execute();

		ctx.close();
		
	}

}

```

***

_0525_

<span style="color: olive;">setter로 주입</span>

_property로 TO의setter들 값을 이름으로 지정하고 밸류로 값 부여_

```
<bean name="to" class="com.exam.spring02.BoardTO">
	<property name="seq" value="1"/>
	<property name="subject" value="제목1"/>
</bean>

<bean name="undefined" class="com.exam.spring02.undefined" scope="prototype"></bean>

</beans>

```
__App__
```
public class App2 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub

		

		GenericXmlApplicationContext ctx = new GenericXmlApplicationContext("classpath:com/exam/spring02/context.xml");
		
		BoardTO to = (BoardTO)ctx.getBean("to");
		System.out.println(to.getSeq());
		System.out.println(to.getSubject());
		
		to.setSeq(2);
		to.setSubject("제목2");
		System.out.println(to.getSeq());
		System.out.println(to.getSubject());
		
		ctx.close();
	}

}


```
__Setter를 건드리는 거임/BoardTO__
```
public class BoardTO {
	
	private int seq;

	private String subject;

	public int getSeq() {
		return seq;
	}

	public void setSeq(int seq) {
		System.out.println("setSeq호출");
		this.seq = seq;
	}

	public String getSubject() {
		return subject;
	}

	public void setSubject(String subject) {
		System.out.println("setSubject호출");
		this.subject = subject;
	}

}

```
_context_ 에서 to객체화 안시키고 클래스 안에다가 바로 to 가져다 쓰는 법

```
<bean name="writeAction2" class="com.exam.spring02.WriteAction" scope="prototype">
	<constructor-arg>
		<bean class="com.exam.spring02.BoardTO" scope="prototype">
			<property name="seq" value="2"/>
			<property name="subject" value="제목2"/>
		</bean>
	</constructor-arg>
</bean>

```




