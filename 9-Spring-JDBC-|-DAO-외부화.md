DAO 외부
===

depandcies추가 사항 = mariadb,spring jdbc

---

pom.xml
===
_얘네를 밑에 추가_
```
<!-- https://mvnrepository.com/artifact/org.mariadb.jdbc/mariadb-java-client -->
	<dependency>
    	<groupId>org.mariadb.jdbc</groupId>
    	<artifactId>mariadb-java-client</artifactId>
    	<version>3.1.4</version>
	</dependency>
	
	
	<!-- Spring jdbc -->
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-jdbc</artifactId>
			<version>${spring-framework.version}</version>
		</dependency>
```
root-context.xml
===
_데이터베이스 연결사항_
```xml
<?xml version="1.0" encoding= "UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:context="http://www.springframework.org/schema/context"
	xsi:schemaLocation=
	"http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.3.xsd
	http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-4.3.xsd"
	>
	<bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">
		<property name="driverClassName" value="org.mariadb.jdbc.Driver"/>
		<property name="url" value="jdbc:mariadb://localhost:3306/board"/>
		<property name="username" value="root"/>
		<property name="password" value="123456"/>
	</bean>
</beans>
```
ConfigContoller에 인스턴스화 시켜놓기
===
_@Autowired_
```java
package controller;

import javax.sql.DataSource;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.servlet.ModelAndView;

@Controller
public class ConfigController {
	
	@Autowired
	private DataSource dataSource;
	
	@RequestMapping("/write1.do")
	public ModelAndView writeAction() {
		
		System.out.println(" writeAction() " + dataSource );
		
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName("writeview1");
		
		return modelAndView;
	}
}

```
ConfigController에 DAO적기
===
```java
package controller;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

import javax.sql.DataSource;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.servlet.ModelAndView;

@Controller
public class ConfigController {
	
	@Autowired
	private DataSource dataSource;
	
	@RequestMapping("/write1.do")
	public ModelAndView writeAction() {
		
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName("writeview1");

		
		Connection conn = null;
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		
		try {
			conn = dataSource.getConnection();
			
			String sql = "select now() as now";
			
			pstmt = conn.prepareStatement(sql);
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				System.out.println("시간 출력 : " +  rs.getString("now"));
			}
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} finally {
			if(rs!=null) try {rs.close();} catch(SQLException e) {}
			if(conn!=null) try {conn.close();} catch(SQLException e) {}
			if(pstmt!=null) try {pstmt.close();} catch(SQLException e) {}
		}
		
		
		//System.out.println(" writeAction() " + dataSource );
	
		return modelAndView;
	}
	
	
}

```


---

model1.DAO에서 가져오기
===

exampleDAO
===
_@repository, @autowired_
```java
package model1;

import java.util.ArrayList;

import javax.sql.DataSource;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Repository;

@Repository
public class ExampleDAO {
	
	@Autowired
	private DataSource dataSource;
	
	public ExampleDAO() {
		// TODO Auto-generated constructor stub
		
		System.out.println( "\n" +"ExampleDAO 호출 : " + dataSource  );
	}
	

}

```

ConfigController
===
_auto wrired 를 dao인스턴스에 걸음_
```java
package controller;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

import javax.sql.DataSource;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.servlet.ModelAndView;

import model1.ExampleDAO;

@Controller
public class ConfigController {
	
	@Autowired
	private ExampleDAO dao;
	
	@RequestMapping("/write1.do")
	public ModelAndView writeAction() {
		
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName("writeview1");

	
		System.out.println(" writeAction() " + dao );
	
		return modelAndView;
	}
	
	
}

```

servlet-context
===
_model1도 스캔목록에 추가_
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
	<context:component-scan base-package="model1"/>
	
	<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
		<property name="prefix" value="/WEB-INF/views/"/>
		<property name="suffix" value=".jsp"/>
	</bean>
	
</beans>

```
시간출력
===

exampledao
===
```java
package model1;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;

import javax.sql.DataSource;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Repository;

@Repository
public class ExampleDAO {
	
	@Autowired
	private DataSource dataSource;
	
	public ExampleDAO() {
		// TODO Auto-generated constructor stub
		
		System.out.println( "\n" +"ExampleDAO 호출  " );
	}
	
	public String selectNow() {
		
		Connection conn = null;
		ResultSet rs = null;
		PreparedStatement pstmt = null;
		String now = null;
		
		try {
			conn = dataSource.getConnection();
			
			String sql = "select now() as now";
			
			pstmt = conn.prepareStatement(sql);
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				now = rs.getString("now");
			}
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} finally {
			if(rs!=null) try {rs.close();} catch(SQLException e) {} 
			if(pstmt!=null) try {pstmt.close();} catch(SQLException e) {} 
			if(conn!=null) try {conn.close();} catch(SQLException e) {} 
		}
		
		
		
		return now;
	}
	

}

```
ConfigController
===
```java
package controller;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

import javax.sql.DataSource;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.servlet.ModelAndView;

import model1.ExampleDAO;

@Controller
public class ConfigController {
	
	@Autowired
	private ExampleDAO dao;
	
	@RequestMapping("/write1.do")
	public ModelAndView writeAction() {
		
		String now = dao.selectNow();
		
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName("writeview1");
		modelAndView.addObject("now", now);

	
		return modelAndView;
	}
	
	
}

```
writeview
===
```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>

<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>

writeview1 <br><hr><br>

현재시간 : <%= request.getAttribute("now")%>
</body>
</html>
```
---



응용(Zipcode)
===
_web.xml, pom.xml, servlet-context, root-context는 그대로라는 가정._

index.jsp
===
```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>

	<a href="zipcode.do">Zipcode검색</a><br><br>


</body>
</html>
```

zipcode.jsp
===
```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>

<form action="zipcode_ok.do">
동이름 : <input type="text" name="dong">
<input type="submit" value="검색">
</form>

</body>
</html>
```

zipcode_ok.jsp
===
```jsp
<%@page import="model1.zipcodeTO"%>
<%@page import="java.util.ArrayList"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
    
    <%
		StringBuilder sb = new StringBuilder();
		
   		ArrayList<zipcodeTO> lists = (ArrayList<zipcodeTO>) request.getAttribute("lists");

	
		sb.append("<table border='1'>");
		
		for( zipcodeTO to : lists){
		sb.append("<tr>");
		sb.append("<td>" + to.getZipcode() + "</td>");
		sb.append("<td>" + to.getSido() + "</td>");
		sb.append("<td>" + to.getGugun() + "</td>");
		sb.append("<td>" + to.getDong() + "</td>");
		sb.append("<td>" + to.getRi() + "</td>");
		sb.append("<td>" + to.getBunji() + "</td>");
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

	<%=sb %>

</body>
</html>
```
ConfigController
===
```java
package controller;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;

import javax.servlet.http.HttpServletRequest;
import javax.sql.DataSource;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.servlet.ModelAndView;

import model1.ExampleDAO;
import model1.zipcodeDAO;
import model1.zipcodeTO;

@Controller
public class ConfigController {
	
	@Autowired
	private zipcodeDAO dao;
	
	
	@RequestMapping("/zipcode.do")
	public ModelAndView zipcode(HttpServletRequest request) {

		String strDong = request.getParameter("dong");
		
		System.out.println( "\n"+strDong + "\n");
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName("zipcode");
		modelAndView.addObject("strDong", strDong);

	
		return modelAndView;
	}
	
	@RequestMapping("/zipcode_ok.do")
	public ModelAndView zipcode_ok(HttpServletRequest request) {
		
		String strDong = request.getParameter("dong");
		
		ArrayList<zipcodeTO> lists = dao.zipcodeSearch(strDong);
		
		ModelAndView modelAndView = new ModelAndView();
		
		//System.out.println( \n"+ lists.size() + "\n");
		System.out.println( "\n"+ strDong + "\n");
		
		modelAndView.setViewName("zipcode_ok");
		modelAndView.addObject("lists", lists);

	
		return modelAndView;
	}
	
	
}

```
zipcodeDAO
===
```
package model1;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;

import javax.sql.DataSource;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Repository;

@Repository
public class zipcodeDAO {
	
	@Autowired
	private DataSource dataSource;
	
	public zipcodeDAO() {
		// TODO Auto-generated constructor stub
		
		System.out.println( "\n" +"zipcodeDAO() 호출  " );
	}
	
	public ArrayList<zipcodeTO> zipcodeSearch(String strDong){
		
		ArrayList<zipcodeTO> lists = new ArrayList<>();
		
		Connection conn = null;
		ResultSet rs = null;
		PreparedStatement pstmt = null;
		
		try {
			conn = dataSource.getConnection();
			
			String sql = "select zipcode,sido,gugun,dong,ri,bunji from zipcode where dong like ?";

			pstmt = conn.prepareStatement(sql);
			pstmt.setString(1, "%" + strDong + "%");
			
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				
				zipcodeTO to = new zipcodeTO();
				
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
			e.printStackTrace();
		} finally {
			if(rs!=null) try {rs.close();} catch(SQLException e) {} 
			if(pstmt!=null) try {pstmt.close();} catch(SQLException e) {} 
			if(conn!=null) try {conn.close();} catch(SQLException e) {} 
		}
		
		
		return lists;
	}

}


```

