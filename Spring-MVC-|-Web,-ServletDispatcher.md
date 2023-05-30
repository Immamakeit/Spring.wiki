
__Spring mvc__

_1. ( web.xml가진채로 ) Dynamic Web Project 생성 후_ 

_2. convert it to Maven Project_

_3. Server켜서 Tomcat9.0 경로설정, Properties ->Web 에서 다 iso-utf-8로 되어있어야 함_

---

*pom.xml설정*
===
```
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.exam</groupId>
  <artifactId>web</artifactId>
  <version>0.0.1-SNAPSHOT</version>
  <packaging>war</packaging>
  
  
	<name>template01 Maven Webapp</name>
	<url>http://maven.apache.org</url>
  
  <properties>

		<!-- Generic properties -->
		<java.version>11</java.version>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
		
		<!-- Web -->
		<jsp.version>2.2</jsp.version>
		<jstl.version>1.2</jstl.version>
		<servlet.version>2.5</servlet.version>
		
		<!-- Spring -->
		<spring-framework.version>5.2.8.RELEASE</spring-framework.version>

		<!-- Hibernate / JPA -->
		<hibernate.version>5.6.9.Final</hibernate.version>

		<!-- Logging -->
		<logback.version>1.2.11</logback.version>
		<slf4j.version>1.7.36</slf4j.version>

		<!-- Test -->
		<junit.version>4.11</junit.version>

	</properties>
  
  	<dependencies>
	
		<!-- Spring MVC -->
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-webmvc</artifactId>
			<version>${spring-framework.version}</version>
		</dependency>
		
		<!-- Other Web dependencies -->
		<dependency>
			<groupId>javax.servlet</groupId>
			<artifactId>jstl</artifactId>
			<version>${jstl.version}</version>
		</dependency>
		<dependency>
			<groupId>javax.servlet</groupId>
			<artifactId>servlet-api</artifactId>
			<version>${servlet.version}</version>
			<scope>provided</scope>
		</dependency>
		<dependency>
			<groupId>javax.servlet.jsp</groupId>
			<artifactId>jsp-api</artifactId>
			<version>${jsp.version}</version>
			<scope>provided</scope>
		</dependency>
	
		<!-- Spring and Transactions -->
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-tx</artifactId>
			<version>${spring-framework.version}</version>
		</dependency>

		<!-- Logging with SLF4J & LogBack -->
		<dependency>
			<groupId>org.slf4j</groupId>
			<artifactId>slf4j-api</artifactId>
			<version>${slf4j.version}</version>
			<scope>compile</scope>
		</dependency>
		<dependency>
			<groupId>ch.qos.logback</groupId>
			<artifactId>logback-classic</artifactId>
			<version>${logback.version}</version>
			<scope>runtime</scope>
		</dependency>

		<!-- Hibernate -->
		<dependency>
			<groupId>org.hibernate</groupId>
			<artifactId>hibernate-entitymanager</artifactId>
			<version>${hibernate.version}</version>
		</dependency>

		
		<!-- Test Artifacts -->
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-test</artifactId>
			<version>${spring-framework.version}</version>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>junit</groupId>
			<artifactId>junit</artifactId>
			<version>${junit.version}</version>
			<scope>test</scope>
		</dependency>

	</dependencies>	
  	
  <build>
    <plugins>
      <plugin>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.8.1</version>
        <configuration>
          <release>11</release>
        </configuration>
      </plugin>
      <plugin>
        <artifactId>maven-war-plugin</artifactId>
        <version>3.2.3</version>
      </plugin>
    </plugins>
  </build>
  
  
</project>
```


*web.xml* | "servlet dispather에 관한 사항"
===
```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://xmlns.jcp.org/xml/ns/javaee" xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_4_0.xsd" id="WebApp_ID" version="4.0">
  <display-name>web01</display-name>
  <welcome-file-list>
    <welcome-file>index.html</welcome-file>
    <welcome-file>index.jsp</welcome-file>
    <welcome-file>index.htm</welcome-file>
    <welcome-file>default.html</welcome-file>
    <welcome-file>default.jsp</welcome-file>
    <welcome-file>default.htm</welcome-file>
  </welcome-file-list>
  
  <!-- encoding  -->
  <filter>
  	<filter-name>encodingFilter</filter-name>
  	<filter-class>org.springframework.web.filter.CharacterEncodingFilter</filter-class>
  	<init-param>
  		<param-name>encoding</param-name>
  		<param-value>utf-8</param-value>
  	</init-param>
  </filter>
  <filter-mapping>
  	<filter-name>encodingFilter</filter-name>
  	<url-pattern>*.do</url-pattern>
  </filter-mapping>
  <servlet>
  	<servlet-name>appServlet</servlet-name>
  	<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
  	<init-param>
  		<param-name>contextConfigLocation</param-name>
  		<param-value>/WEB-INF/servlet-context.xml</param-value>
  	</init-param>
  	<load-on-startup>1</load-on-startup>
  </servlet>
  <servlet-mapping>
  	<servlet-name>appServlet</servlet-name>
  	<url-pattern>*.do</url-pattern>
  </servlet-mapping>
  
</web-app>
```
__param-value__ 를 추가생성하고 적용하려면 context.xml파일명이랑 매칭시키기__

_ex)_
servlet-context.xml
-> servlet-context2.xml

---
__Servlet-context.xml__  |*"!BeanConfiguration담당!"*

```xml
<?xml version="1.0" encoding= "UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.3.xsd">
	
	<!-- 
	
	MVC model2
		list1.do -> listview1.jsp
		list2.do -> listview2.jsp
		
	-->
	<bean name="/list1.do" class="org.springframework.web.servlet.mvc.ParameterizableViewController">
		<property name="viewName" value="/listview1.jsp"/>
	</bean>
	
	<bean name="/list2.do" class="org.springframework.web.servlet.mvc.ParameterizableViewController">
		<property name="viewName" value="/listview2.jsp"/>
	</bean>
	
	<bean name="/list3.do" class="org.springframework.web.servlet.mvc.ParameterizableViewController">
		<property name="viewName" value="/listview3.jsp"/>
	</bean>
	
		<bean name="/list4.do" class="org.springframework.web.servlet.mvc.ParameterizableViewController">
		<property name="viewName" value="/WEB-INF/views/listview4.jsp"/>
	</bean>

</beans>
```

_jsp File들 만들고_

index.jsp 
에서 실행해서 링크타고 들어감
===
```html
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
	hello jsp <br>
	<a href="list1.do">list1.do</a> <br><br>
	<a href="list2.do">list2.do</a> <br><br>
	<a href="list3.do">list3.do</a> <br><br>
	<a href="list4.do">list4.do</a> <br><br>

</body>
</html>
```


_"param value 매칭 web.xml에서"_

**Servlet-context.xml2**
---

```xml
<?xml version="1.0" encoding= "UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.3.xsd">
	

	<!--  가상 경로  -->
	<bean name="/list5.do" class="org.springframework.web.servlet.mvc.ParameterizableViewController">
		<property name="viewName" value="listview5.jsp"/>
	</bean>
	
		<bean name="/list6.do" class="org.springframework.web.servlet.mvc.ParameterizableViewController">
		<property name="viewName" value="listview6.jsp"/>
	</bean>
	
	<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
		<property name="prefix" value="/WEB-INF/views"/>
		<property name="suffix" value=".jsp"/>
	</bean>

</beans>
```
Web02로 _model2껴서 제작_
===

WEB-INF views밑에 form.jsp, form_ok.jsp생성

---
*webapp에 index.jsp생성* "form,formOk만 보면됨"
```html
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
	hello jsp <br>
	<a href="list1.do">list1.do</a> <br><br>
	<a href="list2.do">list2.do</a> <br><br>
	<a href="list3.do">list3.do</a> <br><br>
	<a href="list4.do">list4.do</a> <br><br>
	<a href="./board/list5.do">./board/list5.do</a> <br><br>
		
	<a href="list5.do">list5.do</a> <br><br>
	<a href="list6.do">list6.do</a> <br><br>

	<a href="form.do">form</a> <br><br>
	<a href="form_ok.do">formOk</a> <br><br>

</body>
</html>
```

*JAVA Resources에서 model2패키지 생성*
---

그 안에 Form, FormAction _Controller_ implement하고 생성하기

**Form**
```java
package model2;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.springframework.web.servlet.ModelAndView;
import org.springframework.web.servlet.mvc.Controller;

public class Form implements Controller {

	@Override
	public ModelAndView handleRequest(HttpServletRequest request, HttpServletResponse response) throws Exception {
		// TODO Auto-generated method stub
		
		System.out.println("Form 호출");
		
		return new ModelAndView("/form");
	}

}
```

**FormOk**
```java
package model2;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.springframework.web.servlet.ModelAndView;
import org.springframework.web.servlet.mvc.Controller;

public class FormOk implements Controller {

	@Override
	public ModelAndView handleRequest(HttpServletRequest request, HttpServletResponse response) throws Exception {
		// TODO Auto-generated method stub
		
		System.out.println("formok호출 : " + request.getParameter("data"));
		
		//전통방식 //기존 모델2
		//request.setAttribute("data", request.getParameter("data"));
		
		//Spring 방식
		ModelAndView modelAndView = new ModelAndView();
		
		modelAndView.setViewName("form_ok");
		modelAndView.addObject("data", request.getParameter("data"));
		
		return modelAndView;
	}

}

```
_!web.xml에서 param value매칭!_

**servlet-context.xml**
```xml
<?xml version="1.0" encoding= "UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.3.xsd">
	
	<!-- 
	<bean name="/form.do" class="org.springframework.web.servlet.mvc.ParameterizableViewController">
		<property name="viewName" value="form"/>
	</bean>
	
		<bean name="/form_ok.do" class="org.springframework.web.servlet.mvc.ParameterizableViewController">
		<property name="viewName" value="form_ok"/>
	</bean>
	 -->
	 
	 <bean name="/form.do" class="model2.Form" />
	 <bean name="/form_ok.do" class="model2.FormOk" />
		
	<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
		<property name="prefix" value="/WEB-INF/views"/>
		<property name="suffix" value=".jsp"/>
	</bean>
	
</beans>

```

---
데이터 보내고 받기 적용
===

**form.jsp**
```html
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>

form.jsp

<form action="form_ok.do" method="get">
데이터 <input type="text" name="data" />
<input type="submit" value="전송">
</form>

<form action="form_ok.do" method="post">
데이터 <input type="text" name="data" />
<input type="submit" value="전송">
</form>

</body>
</html>
```

**Form**
```java
package model2;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.springframework.web.servlet.ModelAndView;
import org.springframework.web.servlet.mvc.Controller;

public class Form implements Controller {

	@Override
	public ModelAndView handleRequest(HttpServletRequest request, HttpServletResponse response) throws Exception {
		// TODO Auto-generated method stub
		
		System.out.println("Form 호출");
		
		return new ModelAndView("/form");
	}

}

```

**form_ok.jsp**
```html
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>

formOk.jsp <br/><br/>
<hr/>


data : <%=(String)request.getAttribute("data") %>

</body>
</html>
```

_Spring방식과 기존 방식_
_차이는 return값을 받을때 객체로 받느냐 아니냐 이다_

**FormOk**
```java
package model2;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.springframework.web.servlet.ModelAndView;
import org.springframework.web.servlet.mvc.Controller;

public class FormOk implements Controller {

	@Override
	public ModelAndView handleRequest(HttpServletRequest request, HttpServletResponse response) throws Exception {
		// TODO Auto-generated method stub
		
		System.out.println("formok호출 : " + request.getParameter("data"));
		
		//전통방식 //기존 모델2
		//request.setAttribute("data", request.getParameter("data"));
		
		//Spring 방식
		ModelAndView modelAndView = new ModelAndView();
		
		modelAndView.setViewName("form_ok");
		modelAndView.addObject("data", request.getParameter("data"));
		
                //기존 방식 리턴
                //return new ModelAndView();
		return modelAndView;

	}

}

```
```



