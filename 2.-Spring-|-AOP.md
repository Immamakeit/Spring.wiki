 *0526*
 ===
 AOP 적용 _context.xml_
 ```
 <?xml version="1.0" encoding= "UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.3.xsd">
	
	<!--  AOP 처리 -->
	<bean id = "basicAdvice1" class="com.exam.spring.advice.BasicAdvice1"/>
	<bean id="pointcutAdvice1" class="org.springframework.aop.support.DefaultPointcutAdvisor" >
		<property name="advice">
			<ref bean="basicAdvice1"/>
		</property>
		<property name="pointcut">
			<bean class="org.springframework.aop.support.JdkRegexpMethodPointcut">
				<property name="pattern" value=".*execute.*" />
			</bean>
		</property>
	</bean>
	
	<bean name="action1" class="com.exam.spring.model.WriteAction" scope="prototype"/>
	<bean name="action2" class="com.exam.spring.model.WriteAction" scope="prototype">
		<property name="writer">
			<value>왕</value>
		</property>
	</bean>

	<!-- AOP적용 -->
	<bean id= "proxy" class="org.springframework.aop.framework.ProxyFactoryBean">
		<property name="target" ref="action1" />
		<property name="interceptorNames" >
			<list>
				<value>pointcutAdvice1</value>
			</list>
		</property>
	</bean>
	

	
	
</beans>
 ```

**App** _advice적용할지 안할지 정하면 됨_

```
package com.exam.spring;

import org.springframework.context.support.GenericXmlApplicationContext;

import com.exam.spring.advice.BasicAdvice1;
import com.exam.spring.model.WriteAction;

public class App {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		
		GenericXmlApplicationContext ctx
		= new GenericXmlApplicationContext("classpath:com/exam/spring/context.xml");

		//
		WriteAction action1 = (WriteAction)ctx.getBean("action");
		//WriteAction action1 = (WriteAction)ctx.getBean("proxy");

		//전처리 구간
		action1.execute();
		//후처리 구간

		
		ctx.close();
	}

}

```
---

_전처리 / 후처리 이용한시간측정_
===

_WriteAction_
```java
package com.exam.spring.model;

public class WriteAction {
	private String writer;
	
	public WriteAction() {
		// TODO Auto-generated constructor stub
		System.out.println("WriteAction 호출"); 
		
	}
	
	public void setWriter(String writer) {
		this.writer = writer;
	}
	
	// core concern (핵심기능)
	public void execute() {
		System.out.println( "execute호출");
	}
	
}

```
BasicAdvice2
```java
package com.exam.spring.advice;

import org.aopalliance.intercept.MethodInterceptor;
import org.aopalliance.intercept.MethodInvocation;

public class BasicAdvice2 implements MethodInterceptor {

	@Override
	public Object invoke(MethodInvocation invocation) throws Throwable {
		// TODO Auto-generated method stub
		
		//전처리 구간
		System.out.println("전처리 2");
		
		Object rtnObj = invocation.proceed();
		
		//후처리 구간
		System.out.println("후처리 2");
		
		return rtnObj;
	}

}

```
BasicAdvice1
```java
package com.exam.spring.advice;

import org.aopalliance.intercept.MethodInterceptor;
import org.aopalliance.intercept.MethodInvocation;
import org.springframework.util.StopWatch;

public class BasicAdvice1 implements MethodInterceptor {

	@Override
	public Object invoke(MethodInvocation invocation) throws Throwable {
		// TODO Auto-generated method stub
		
		//전처리 구간
		System.out.println("전처리" + invocation.getMethod().getName());
		System.out.println( invocation.getMethod().getName() + "메서드 시작");
		
		StopWatch stopWatch = new StopWatch();
		stopWatch.start( invocation.getMethod().getName() );
		
		Object rtnObj = invocation.proceed();
		
		//후처리 구간
		System.out.println("후처리");
		stopWatch.stop();
		
		System.out.println("처리 시간 " + stopWatch.getTotalTimeMillis() );
		
		return rtnObj;
	}

}

```


_Context_ aop설정 구간과 적용 구간 잘 반영하기

```xml
<?xml version="1.0" encoding= "UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.3.xsd">
	
	<!--  AOP 처리 -->
	<bean id="basicAdvice1" class="com.exam.spring.advice.BasicAdvice1" />

	<bean id="pointcutAdvice1" class="org.springframework.aop.support.DefaultPointcutAdvisor">
		<property name="advice">
			<ref bean="basicAdvice1" />
		</property>
		<property name="pointcut">
			<bean class="org.springframework.aop.support.JdkRegexpMethodPointcut">
				<property name="pattern" value=".*execute.*" />
			</bean>
		</property>
	</bean>

	<bean id="pointcutAdvice2" class="org.springframework.aop.support.DefaultPointcutAdvisor">
		<property name="advice">
				<bean class="com.exam.spring.advice.BasicAdvice2" />
		</property>
	
		<property name="pointcut">
		<bean class="org.springframework.aop.support.JdkRegexpMethodPointcut">
			<property name="pattern" value=".*execute.*" />
		</bean>
	</property>
</bean>

	
	<bean name="action1" class="com.exam.spring.model.WriteAction" scope="prototype"/>
	<bean name="action2" class="com.exam.spring.model.WriteAction" scope="prototype">
		<property name="writer">
			<value>왕</value>
		</property>
	</bean>

	<!-- AOP적용 -->
	<bean id= "proxy" class="org.springframework.aop.framework.ProxyFactoryBean">
		<property name="target" ref="action1" />
		<property name="interceptorNames" >
			<list>
				<value>pointcutAdvice1</value>
				<value>pointcutAdvice2</value>
			</list>
		</property>
	</bean>
	

	
	
</beans>
```




_App_
```java
package com.exam.spring;

import org.springframework.context.support.GenericXmlApplicationContext;

import com.exam.spring.advice.BasicAdvice1;
import com.exam.spring.model.WriteAction;

public class App2 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		
		GenericXmlApplicationContext ctx
		= new GenericXmlApplicationContext("classpath:com/exam/spring/context.xml");

		//
	
		
		WriteAction action2 = (WriteAction)ctx.getBean("action2");
		//WriteAction action2 = (WriteAction)ctx.getBean("proxy");
	
		
		//전처리 구간
		action2.execute();
		//후처리 구간


		ctx.close();
	}

}

```
AspectJ
===

*pom.xml에서 라이브러리* *가져오기*

 _/dependencies_안쪽에 
```xml
	<!--AspectJ-->
		<dependency>
			<groupId>org.aspectj</groupId>
			<artifactId>aspectjrt</artifactId>
			<version>1.9.19</version>
		</dependency>
		<dependency>
			<groupId>org.aspectj</groupId>
			<artifactId>aspectjweaver</artifactId>
			<version>1.9.19</version>
		</dependency>
		<!---->
```

__BasicAdvice가 implement받지 않음.POJO 클래스로 만듬__

*BasicAdvice*
```java
package com.exam.spring.advice;

import org.aspectj.lang.ProceedingJoinPoint;

//POJO
public class BasicAdvice {
	public Object logAround( ProceedingJoinPoint joinPoint) throws Throwable {
		
		//전처리
		System.out.println("전처리 1");
		Object rtnObj = joinPoint.proceed();
		System.out.println("후처리 1");
		//후처리
		
		return rtnObj;
	}
}

```

_Context_

_이름구역 선언이랑 *랑 execute() 사이는 떨어져있어야함_

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:aop="http://www.springframework.org/schema/aop"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.3.xsd
						http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop-4.3.xsd">
	

	<bean name="action1" class="com.exam.spring.model.WriteAction" scope="prototype"/>
	<bean name="action2" class="com.exam.spring.model.WriteAction" scope="prototype">
		<property name="writer">
			<value>왕</value>
		</property>
	</bean>
	
	<bean id="basicAdvice1" class="com.exam.spring.advice.BasicAdvice" scope="prototype"/>
	
	<!-- AOP설정 -->
	<aop:config>
		<aop:aspect ref="basicAdvice1">
			<aop:pointcut id="pointCut" expression="execution( * execute() )"/>
			<aop:around method="logAround" pointcut-ref="pointCut"/>
		</aop:aspect>
	</aop:config>
	
</beans>
```

_App_

```java
package com.exam.spring;

import org.springframework.context.support.GenericXmlApplicationContext;

import com.exam.spring.model.WriteAction;

public class App {

	public static void main(String[] args) {
		// TODO Auto-generated method stub

		
			GenericXmlApplicationContext ctx
			= new GenericXmlApplicationContext("classpath:com/exam/spring/context.xml");
			
			WriteAction action1 = (WriteAction)ctx.getBean("action1");
		
			action1.execute();
			
			ctx.close();
	}

}


```
