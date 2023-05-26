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
_전처리/후처리 통한 시간 측정_
===
