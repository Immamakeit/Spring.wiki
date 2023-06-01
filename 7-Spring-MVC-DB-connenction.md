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

Board
===

DAO
===
```java
package model1;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;

public class BoardDAO {
	
	private Connection conn;
	
	public BoardDAO() {
		// TODO Auto-generated constructor stub
		
		String url = "jdbc:mariadb://localhost:3306/board";
		String user = "board";
		String password ="123456";
		
		try {
			Class.forName("org.mariadb.jdbc.Driver");
			this.conn = DriverManager.getConnection(url, user, password);
			
		
		} catch (ClassNotFoundException e) {
			// TODO Auto-generated catch block
			System.out.println("에러1 " + e.getMessage());
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			System.out.println("에러1 " + e.getMessage());
		}
		
		System.out.println("db연결 성공");
	}
	
	public ArrayList<BoardTO> boardList() {
		
		ArrayList<BoardTO> lists = new ArrayList<>();
		
		try {
			PreparedStatement pstmt = null;
			ResultSet rs = null;

			String sql = "select seq, subject, writer, mail, password, content, wip, now() from board1";
			pstmt = conn.prepareStatement(sql);
			
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				BoardTO to = new BoardTO();
				
				to.setSeq(rs.getString("seq"));
				to.setSubject(rs.getString("subject"));
				to.setWriter(rs.getString("writer"));
				to.setMail(rs.getString("mail"));
				to.setPassword(rs.getString("password"));
				to.setContent(rs.getString("content"));
				to.setWip(rs.getString("wip"));
				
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
	
	public int WriteOk(BoardTO to) {
		int flag =1;
		
		try {
			PreparedStatement pstmt = null;
			ResultSet rs = null;
													//seq subject writer mail password content hit wip now()
			String sql = "insert into board1 values (0, ?, ?, ?, ?, ?, 0, ?, now() );";
			pstmt = conn.prepareStatement(sql);

			pstmt.setString(1, to.getSubject());
			pstmt.setString(2, to.getWriter());
			pstmt.setString(3, to.getMail());
			pstmt.setString(4, to.getPassword());
			pstmt.setString(5, to.getContent());
			pstmt.setString(6, to.getWip());
			
			int result = pstmt.executeUpdate();
			
			if(result == 1) {
				flag = 0;
			}else if(result == 0) {
				flag = 1;
				System.out.println ("실패");
			}
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} finally {
			if (conn != null) try {conn.close();} catch(SQLException e) {}
		}
		
		return flag;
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
public class BoardTO {
	
	private	String seq;
	private	String subject;
	private	String content;
	private	String mail;
	private	String writer;
	private	String password;
	private	String hit;
	private	String wip;
	private	String wdate;
	
	
	public String getWdate() {
		return wdate;
	}
	public void setWip(String wip) {
		this.wip = wip;
	}
	public String getSeq() {
		return seq;
	}
	public void setSeq(String seq) {
		this.seq = seq;
	}
	public String getSubject() {
		return subject;
	}
	public void setSubject(String subject) {
		this.subject = subject;
	}
	public String getContent() {
		return content;
	}
	public void setContent(String content) {
		this.content = content;
	}
	public String getMail() {
		return mail;
	}
	public void setMail(String mail) {
		this.mail = mail;
	}
	public String getWriter() {
		return writer;
	}
	public void setWriter(String writer) {
		this.writer = writer;
	}
	public String getPassword() {
		return password;
	}
	public void setPassword(String password) {
		this.password = password;
	}
	public String getHit() {
		return hit;
	}
	public void setHit(String hit) {
		this.hit = hit;
	}
	public String getWip() {
		return wip;
	}

	public void setWdate(String wdate) {
		this.wdate = wdate;
	}
	
	
	

}

```

listAction
===
```java
package model2;

import java.util.ArrayList;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.springframework.web.servlet.ModelAndView;
import org.springframework.web.servlet.mvc.Controller;

import model1.BoardDAO;
import model1.BoardTO;

public class listAction implements Controller {

	@Override
	public ModelAndView handleRequest(HttpServletRequest request, HttpServletResponse response) throws Exception {
		// TODO Auto-generated method stub
		
		System.out.println("list 호출");
		
		BoardTO to = new BoardTO();
		
		BoardDAO dao = new BoardDAO();
		ArrayList<BoardTO> lists = dao.boardList();
		
		//System.out.println(lists.size());
		
		
		ModelAndView modelAndView = new ModelAndView();
		
		modelAndView.setViewName("board_list1");
		modelAndView.addObject("lists", lists);
		
		
		return modelAndView;
	}

}

```

writeAction
===
```java
package model2;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.springframework.web.servlet.ModelAndView;
import org.springframework.web.servlet.mvc.Controller;

public class writeAction implements Controller {

	@Override
	public ModelAndView handleRequest(HttpServletRequest request, HttpServletResponse response) throws Exception {
		// TODO Auto-generated method stub
		
		System.out.println("BoardList 호출");
		
		
		ModelAndView modelAndView = new ModelAndView();
		
		modelAndView.setViewName("board_write1");
		
		return modelAndView;
	}

}

```

**setViewname이 servlet이 찾을수 있게 도와주는 것. 여기이름을 반드시 파일명과 매칭 시키자**

writeOkAction
===
```java
package model2;

import java.util.ArrayList;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.springframework.web.servlet.ModelAndView;
import org.springframework.web.servlet.mvc.Controller;

import model1.BoardDAO;
import model1.BoardTO;

public class writeOkAction implements Controller {

	@Override
	public ModelAndView handleRequest(HttpServletRequest request, HttpServletResponse response) throws Exception {
		// TODO Auto-generated method stub
		
		System.out.println("list 호출");
		
		BoardTO to = new BoardTO();
		
		//String seq = request.getParameter(to.getSeq());
	
	
		to.setWriter(request.getParameter("writer"));
		to.setSubject(request.getParameter("subject"));
		
		to.setMail(request.getParameter("mail"));
		
		to.setPassword(request.getParameter("password"));
		to.setContent( request.getParameter("content"));
		
		to.setWip(request.getRemoteAddr());
		

		
		BoardDAO dao = new BoardDAO();
		int flag = dao.WriteOk(to);
		
		//System.out.println(lists.size());
		
		
		ModelAndView modelAndView = new ModelAndView();
		
		modelAndView.setViewName("board_write1_ok");
		modelAndView.addObject("flag", flag);
		
		
		return modelAndView;
	}

}

```


servlet-context
===
```xml
<?xml version="1.0" encoding= "UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.3.xsd">
	

	<!--  가상 경로  -->

	 <bean name="/board_list1.daum" class="model2.listAction" />
	 <bean name="/board_write1.daum" class="model2.writeAction" />
	 <bean name="/board_write1_ok.daum" class="model2.writeOkAction" />
	 	
	<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
		<property name="prefix" value="/WEB-INF/views/"/>
		<property name="suffix" value=".jsp"/>
	</bean>
	
</beans>
```

board_list1.jsp
===
```html
<%
	ArrayList<BoardTO> datas = (ArrayList)request.getAttribute("lists");
	
	int totalRecord = datas.size();
	
	StringBuilder sbHtml = new StringBuilder();
	
	for( BoardTO to : datas ) {
		String seq = to.getSeq();
		String subject = to.getSubject();
		String writer = to.getWriter();
		String wdate = to.getWdate();
		String hit = to.getHit();
		String wip = to.getWip();
			
		sbHtml.append( "<tr>" );
		sbHtml.append( "<td>&nbsp;</td>" );
		sbHtml.append( "<td>" + seq + "</td>" );
			
		sbHtml.append( "<td class='left'>" );
		sbHtml.append( "<a href='view.do?seq=" + seq + "'>" + subject + "</a>" );

		sbHtml.append( "</td>" );
			
		sbHtml.append( "<td>" + writer + "</td>" );
		sbHtml.append( "<td>" + wdate + "</td>" );
		sbHtml.append( "<td>" + hit + "</td>" );
		sbHtml.append( "<td>&nbsp;</td>" );
		sbHtml.append( "</tr>" );
	}
%>

		<div class="board">
			<table>
			<tr>
				<th width="3%">&nbsp;</th>
				<th width="5%">번호</th>
				<th>제목</th>
				<th width="10%">글쓴이</th>
				<th width="17%">등록일</th>
				<th width="5%">조회</th>
				<th width="3%">&nbsp;</th>
			</tr>
			<!-- 내용시작 -->	
			<%=sbHtml %>
			<!-- 내용 끝 -->
			</table>
		</div>	
```

board_write1.jsp
===
```html
	<form action="board_write1_ok.daum" method="post" name="wfrm">
		<div class="contents_sub">	
			<!--게시판-->
			<div class="board_write">
```

board_write1_ok.jsp
===
```html
<%@page import="org.hibernate.internal.build.AllowSysOut"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>

<%
	int flag = (Integer)request.getAttribute("flag");

	out.println( "<script type='text/javascript'>" );
	if( flag == 0 ) {
		out.println( "alert('글쓰기에 성공');" );
		out.println( "location.href='board_list1.daum';" );
	} else {
		out.println( "alert('글쓰기에 실패');" );
		out.println( "history.back();" );
	}
	out.println( "</script>" );
%>

```
---

Spring MVC Annotaion (POJO)
===

1. config 패키지 생성
2. ConfigController1생성
3. 기본구조 [notion]: https://www.notion.so/MVC-60e3126a94d848018c7a382a37872cd5

ConfigController1
===
```java
package config;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;

@Controller
public class ConfigController1 {
	
	@RequestMapping("/list1.do")
	public String handleRequest1() {
		System.out.println("handleRequest1() 호출");
		
		return "listview1";
	}
}
```
+ ModelAndView에 리턴담아보내기(데이터 보낼 때)
```java
	@RequestMapping("/list3.do")
	public ModelAndView handleRequest3() {
		System.out.println("handleRequest1() 호출");
		
		ModelAndView modelAndView = new ModelAndView();
		
		modelAndView.setViewName("listview3");
		
		
		return modelAndView;
	}

```
**servlet context에 등록**

servlet-context
===
```xml
<?xml version="1.0" encoding= "UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.3.xsd">
	

	<!--  가상 경로  -->

<!--   <bean name="/board_list1.daum" class="model2.listAction" />-->

	<bean class="config.ConfigController1" />

	<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
		<property name="prefix" value="/WEB-INF/views/"/>
		<property name="suffix" value=".jsp"/>
	</bean>
	
</beans>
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

	<a href="list1.do">list1.do</a>
		
</body>
</html>

```
ConfigController들 자동등록
===
_xml바꾸기_ namespace context정의
_config라는 패키지 안을 서치하게 만듬._
```xml
<?xml version="1.0" encoding= "UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:context="http://www.springframework.org/schema/context"
	xsi:schemaLocation=
	"http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.3.xsd
	http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-4.3.xsd"
	>
<!--  
	<bean class="config.ConfigController1" />
	<bean class="config.ConfigController2" />
-->
	<context:component-scan base-package="config"/>
	
	<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
		<property name="prefix" value="/WEB-INF/views/"/>
		<property name="suffix" value=".jsp"/>
	</bean>
	
</beans>

```
가상경로 ConfigController
===
__controller__임
```java
package config;

import org.springframework.context.annotation.Configuration;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;

@Controller
public class ConfigController3 {
    
    @RequestMapping("/board/list1.do")
    public String handleRequest1() {
        return "listview1";
    }
    
    @RequestMapping("/board/list2.do")
    public String handleRequest2() {
        return "listview2";
    }
}
```
+위의 응용(가상경로 미리 선언 후 사용)
```java
package config;

import org.springframework.context.annotation.Configuration;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;

@Controller
@RequestMapping("/board")
public class ConfigController3 {
    
    @RequestMapping("/list1.do")
    public String handleRequest1() {
        return "listview1";
    }
    
    @RequestMapping("/list2.do")
    public String handleRequest2() {
        return "listview2";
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

	<a href="list1.do">list1.do</a>	<br><br>

	<a href="list2.do">list2.do</a>	<br><br>
	<a href="list3.do">list3.do</a>	<br><br>
	<a href="list4.do">list4.do</a>	<br><br>
	
		<a href="board/list1.do">list11.do</a>	<br><br>
			<a href="board/list2.do">list22.do</a>	<br><br>
		
	

</body>
</html>

```

