
**0531**

---

_*view폴더 만들고 webapp직접 index파일 생성*_

_package 따로 안만들어 되지만, 맵핑할때 잘 매칭시키기_

_controller_ 패키지 안 ConfigController, ShareClass

ConfigController
===
_(@Autowired로 연결)_
```java
package controller;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.servlet.ModelAndView;

@Controller
public class ConfigController {
	
	@Autowired
	private ShareClass shareClass;
	
	@RequestMapping("/list1.do")
	public ModelAndView ListAction1() {
	
		System.out.println("list1 " + shareClass );
		System.out.println("list1 " + shareClass.getShareData() );
		
		//shareClass.setShareData("list1에서 변경된자료");
		ModelAndView modelAndView = new ModelAndView();
		
		
		modelAndView.setViewName("listview1");
		
		return modelAndView;
	}

	@RequestMapping("/list2.do")
	public ModelAndView ListAction2() {
		
		System.out.println("list2 " + shareClass );
		System.out.println("list2 " + shareClass.getShareData() );
		
		shareClass.setShareData("list2에서 변경된자료");
		
		ModelAndView modelAndView = new ModelAndView();
		
		
		modelAndView.setViewName("listview2");
		
		return modelAndView;
	}
}

```
ShareClass
===
```java
package controller;

public class ShareClass {
	
	private String shareData;
	
	public ShareClass() {
		// TODO Auto-generated constructor stub
		System.out.println("ShareClass 호출");
	
	}

	
	public String getShareData() {
		
		System.out.println(" getter1 호출 ");
		return shareData;
	}



	public void setShareData(String shareData) {
		System.out.println(" getter2 호출 ");
		this.shareData = shareData;
	}


}


```
servlet-context
===
```xml
<?xml version="1.0" encoding= "UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:context="http://www.springframework.org/schema/context"
	xsi:schemaLocation=
	"http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.3.xsd
	http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-4.3.xsd"
	>
	

	
	<context:component-scan base-package="controller"/>
	
	<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
		<property name="prefix" value="/WEB-INF/views/"/>
		<property name="suffix" value=".jsp"/>
	</bean>
	
</beans>
```
root-context
===
(sharedata value등록)
```xml
<?xml version="1.0" encoding= "UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:context="http://www.springframework.org/schema/context"
	xsi:schemaLocation=
	"http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.3.xsd
	http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-4.3.xsd"
	>

	<bean id="shareClass" class="controller.ShareClass">
		
		<property name="shareData" value="난 공유자료임"></property>
	</bean>
</beans>
```
web.xml
===
(root-context등록)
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
  
<!-- shareData  -->
  <context-param>
  	<param-name>contextConfigLocation</param-name>
  	<param-value>/WEB-INF/root-context.xml</param-value>
  </context-param>
  
  <listener>
  	<listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
  </listener>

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
  		<param-value>
  			/WEB-INF/servlet-context.xml
  		</param-value>
  	</init-param>
  	<load-on-startup>1</load-on-startup>
  </servlet>
  <servlet-mapping>
  	<servlet-name>appServlet</servlet-name>
  	<url-pattern>*.do</url-pattern>
  </servlet-mapping>
  
</web-app>
```

