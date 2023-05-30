0530
===

_Spring MVC 종류_

1. java project to Maven + Spring Framework + 기타 설정

2. STS(Spring Tool Suite)
    기존버전(x)
    새로운 버전( =>Spring Boot )

Spring Boot -> 유니콘

전자정부프레임워크 -> legacy spring mvc

Eclipse에서 lombok 설치
===

1. Help
2. Install new Software
3. search Lombok
4. maven repository 가서 project lombok depandancy 긁어부치기

---

Zipcode
===

web.xml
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
  	<url-pattern>*.daum</url-pattern>
  </filter-mapping>
  <servlet>
  	<servlet-name>appServlet</servlet-name>
  	<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
  	<init-param>
  		<param-name>contextConfigLocation</param-name>
  		<param-value>/WEB-INF/servlet-context3.xml</param-value>
  	</init-param>
  	<load-on-startup>1</load-on-startup>
  </servlet>
  <servlet-mapping>
  	<servlet-name>appServlet</servlet-name>
  	<url-pattern>*.daum</url-pattern>
  </servlet-mapping>
  
</web-app>
```
servlet-context3
===
```xml
<?xml version="1.0" encoding= "UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.3.xsd">
	

	<!--  가상 경로  -->

	 <bean name="/zipcode.daum" class="model2.ZipcodeAction" />
	 <bean name="/zipcode_ok.daum" class="model2.ZipcodeOkAction" />
		
	<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
		<property name="prefix" value="/WEB-INF/views/"/>
		<property name="suffix" value=".jsp"/>
	</bean>
	
</beans>
```

DAO
===
```java

package model1;

import java.sql.Connection;
import java.sql.DriverManager;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;

import javax.naming.Context;
import javax.naming.InitialContext;
import javax.naming.NamingException;
import javax.sql.DataSource;

public class ZipcodeDAO {
	
	private Connection conn;
	
	public ZipcodeDAO() {
		// TODO Auto-generated constructor stub
		
		String url = "jdbc:mariadb://localhost:3306/sample";
		String user = "root";
		String password ="123456";
		
		try {
			Class.forName("org.mariadb.jdbc.Driver");
			this.conn = DriverManager.getConnection(url, user, password);
			
		
		} catch (ClassNotFoundException e) {
			// TODO Auto-generated catch block
			System.out.println("에러1 " + e.getMessage());
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			System.out.println("에러2 " + e.getMessage());
		}
		
		System.out.println("db연결 성공");
	}

	
	public ArrayList<ZipcodeTO> zipcodeList(String strDong){
		
		ArrayList<ZipcodeTO> lists = new ArrayList<>();
	
		try {
			PreparedStatement pstmt = null;
			ResultSet rs = null;

			String sql = " select zipcode, sido, gugun, dong, ri, bunji from zipcode where dong like ?";
			pstmt = conn.prepareStatement(sql);
			pstmt.setString(1, strDong + "%");
			
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				ZipcodeTO to = new ZipcodeTO();
				
				to.setZipcode(rs.getString("zipcode"));
				to.setSido(rs.getString("sido"));
				to.setGugun(rs.getString("gugun"));
				to.setDong(rs.getString("dong"));
				to.setRi(rs.getString("ri"));
				to.setBunji(rs.getString("bunji"));
				lists.add(to);
			}
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			System.out.println("에러1 " + e.getMessage());
		}finally { 
			if (conn != null) try {conn.close();} catch (SQLException e) {}
		}

		return lists;
		
	}
	
}

```

TO
===

```java
package model1;

import lombok.Getter;
import lombok.Setter;

@Setter
@Getter
public class ZipcodeTO {

	
		private String zipcode;
		private String sido;
		private String gugun;
		private String dong;
		private String ri;
		private String bunji;
		private String seq;
		
		public String getZipcode() {
			return zipcode;
		}
		public void setZipcode(String zipcode) {
			this.zipcode = zipcode;
		}
		public String getSido() {
			return sido;
		}
		public void setSido(String sido) {
			this.sido = sido;
		}
		public String getGugun() {
			return gugun;
		}
		public void setGugun(String gugun) {
			this.gugun = gugun;
		}
		public String getDong() {
			return dong;
		}
		public void setDong(String dong) {
			this.dong = dong;
		}
		public String getRi() {
			return ri;
		}
		public void setRi(String ri) {
			this.ri = ri;
		}
		public String getBunji() {
			return bunji;
		}
		public void setBunji(String bunji) {
			this.bunji = bunji;
		}
		public String getSeq() {
			return seq;
		}
		public void setSeq(String seq) {
			this.seq = seq;
		}
	
		
		
}

```

index.jsp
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


	<a href="zipcode.daum">zipcode</a> <br><br>
	<a href="zipcode_ok.daum">zipcodeOk</a> <br><br>

</body>
</html>
```
zipcode.jsp
===
```html
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>동이름 검색</title>
</head>
<body>

<br><hr><br>

<form action="zipcode_ok.daum" method="post">
동이름 <input type="text" name="dong" />
<input type="submit" value="전송">
</form>

 
 
</body>
</html>
```

zipcode_ok.jsp
===
```html
<%@page import="org.hibernate.internal.build.AllowSysOut"%>
<%@page import="java.util.ArrayList"%>
<%@page import="model1.ZipcodeDAO"%>
<%@page import="model1.ZipcodeTO"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
    
    <%
    
    	String strDong = request.getParameter("dong");
    
    	System.out.println(strDong);
    
    	StringBuilder sb = new StringBuilder();
    	
    	
    	ZipcodeTO to = new ZipcodeTO();
    	ZipcodeDAO dao = new ZipcodeDAO();
    	
    	ArrayList<ZipcodeTO> lists = (ArrayList<ZipcodeTO>) request.getAttribute("lists");
	
    	sb.append("<table border='1'>");
    	
    	for(int i=0; i<lists.size(); i++){
    		
    	sb.append("<tr>");
    	sb.append("<td>"+ lists.get(i).getSido() +"</td>");
    	sb.append("<td>"+ lists.get(i).getGugun() +"</td>");
    	sb.append("<td>"+ lists.get(i).getDong() +"</td>");
    	sb.append("<td>"+ lists.get(i).getRi() +"</td>");
    	sb.append("<td>"+ lists.get(i).getBunji() +"</td>");
    	sb.append("</tr>");
    	
    	}
		sb.append("</table>");
    
    %>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
	

	<%= sb %>

</body>
</html>
```

---

__dependancy넣어줘야함__
```xml
		<!--JSTL-->
	<dependency>
    <groupId>javax.servlet</groupId>
    <artifactId>jstl</artifactId>
    <version>1.2</version>
	</dependency>
	
	<!--taglib-->
	<dependency>
    <groupId>taglibs</groupId>
    <artifactId>standard</artifactId>
    <version>1.1.2</version>
	</dependency>
```
__JSTL버전(!한글이깨짐!)__

__경로지정하는애들 다바꿔야함__

zipcode_ok2.jsp 
===
```html
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>

<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
    <table border="1">
        <c:forEach var="zipcode" items="${lists}">
            <tr>
                <td><c:out value="${zipcode.sido}" /></td>
                <td><c:out value="${zipcode.gugun}" /></td>
                <td><c:out value="${zipcode.dong}" /></td>
                <td><c:out value="${zipcode.ri}" /></td>
                <td><c:out value="${zipcode.bunji}" /></td>
            </tr>
        </c:forEach>
    </table>
</body>
</html>

```

ZipcodeAction
===
```java
package model2;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.springframework.web.servlet.ModelAndView;
import org.springframework.web.servlet.mvc.Controller;

public class ZipcodeAction implements Controller {

	@Override
	public ModelAndView handleRequest(HttpServletRequest request, HttpServletResponse response) throws Exception {
		// TODO Auto-generated method stub
		
		System.out.println("Zipcode 호출");
		
		
		ModelAndView modelAndView = new ModelAndView();
		
		modelAndView.setViewName("zipcode");
		
		return modelAndView;
	}

}

```
ZipcodeOkAction
===
```java
package model2;

import java.util.ArrayList;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.springframework.web.servlet.ModelAndView;
import org.springframework.web.servlet.mvc.Controller;

import model1.ZipcodeDAO;
import model1.ZipcodeTO;

public class ZipcodeOkAction implements Controller {

	@Override
	public ModelAndView handleRequest(HttpServletRequest request, HttpServletResponse response) throws Exception {
		// TODO Auto-generated method stub
		
		System.out.println("ZipcodeOk 호출");
		
		String strDong = request.getParameter("dong");
		
		//System.out.println(strDong);
		
		ZipcodeDAO dao = new ZipcodeDAO();
		ArrayList<ZipcodeTO> lists = dao.zipcodeList(strDong);
		
		//System.out.println(lists.size());
		
		
		ModelAndView modelAndView = new ModelAndView();
		
		modelAndView.setViewName("zipcode_ok");
		modelAndView.addObject("lists", lists);
		
		
		return modelAndView;
	}

}

```
===
```
```
