+ (maven (xml, eclipse), gradle(json, intellij{android}) )
Spring di + Spring aop => spring mvc (
							xml or
							annotation with jdbc/mybatis/lombok
							)

Spring boot
===
응용
 1. window application(cui, gui)
 2. web application

종류
  1.  Spring initializr [https://start.spring.io/]
	-> 프로젝트 구성을 웹에서 다운받아서 사용(VSC or Intellij를 활용해서 개발)

  2. Sprint Tool [https://spring.io/tools]
	-> eclipse + Sprint Tool4
	-> eclipse + sts(plug-in)

  3. 전자정부프레임워크
    -> eclipse + sts(plug-in) + 전자정부프레임워크

---

Eclipse + sts(plug-in)설정
===

1. 기존 workspace가 있다면, 새로 워크스페이스를 생성 (기본세팅 완료)

2. help -> eclipse market place -> find 'sts'

3. spring tools4 (aka Spring Tool Suite 4) 다운로드. 컨펌. 동의

4. show view로 progress열어서 다운로드 중 확인.

5. 설치 완료 후 위쪽에 Boot DashBoard 생성 확인.

6. file- new - spring boot - starter project

7. type = maven, java version

8. jdk 11 - spring 2점대 버전하고 호환, jdk 17 - spring 3점대 버전하고 호환,  
_맞춰서 설정_

9. language option
	
	java -> jsp
	
	kotlin -> android 개발자들은 이게 편함
	
	grooby

10. Jar(*) , War

11. project명은 소문자로 써주는게 좋음. (ex01) , group(com.example), package(com.example.ex01)

12. spring boot version 매칭 -> (2.7.12)

13. devloper tools -> Spring Boot DevTools, Lombok

14. project 옆에 보면 boot 라고 붙어서 나옴

15. pom.xml 들어가서 설정 확인.

16. package열면 Ex01Application이 있는데 여기에서 코딩 시작.

17. run as Boot App으로 실행, 방화벽 설정 확인.

18. console 에서 Spring mark 확인


---
기본시작 세팅 (Ex01Application)
===
_implements 하고 에러뜨면 클릭해보면 add있음 그렇게 세팅_
```java
package com.example.ex01;

import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class Ex01Application implements CommandLineRunner {

	public static void main(String[] args) {
		SpringApplication.run(Ex01Application.class, args);
		
		System.out.println("Spring111");
	
	}

	//window application 시작
	@Override
	public void run(String... args) throws Exception {
		// TODO Auto-generated method stub

		System.out.println("Spring222");
		
		for (String arg : args) {
			
			System.out.println(" arg -> " +arg);
		}
	}

}
```

__! run configuration 가서 arguments 가변인자 설정하고 출력 !__
---

---


기존프로젝트에 라이브러리 추가
===
+ 오른쪽 클릭 Spring -> Add Starters -> 추가할 라이브러리 선택 -> pom.xml
체크 후 finish. -> dependancy가서 확인

DB연동
===
+ project 생성시에 mariadb, jdbc, sql 원하는 라이브러리 선택하고 생성하면 끝

_직접 연결 형태_
```java
package com.example.ex02;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class Ex02Application implements CommandLineRunner {

	public static void main(String[] args) {
		SpringApplication.run(Ex02Application.class, args);
	}

	@Override
	public void run(String... args) throws Exception {
		// TODO Auto-generated method stub
		
		String url = "jdbc:mariadb://localhost:3306/sample";
		String user = "root";
		String password = "123456";
		
		Connection conn = null;
		ResultSet rs = null;
		PreparedStatement pstmt = null;
		
		try {
			Class.forName("org.mariadb.jdbc.Driver");
			conn = DriverManager.getConnection(url, user, password);
			
			System.out.println("db연결 성공");
			
		
		} catch (ClassNotFoundException e) {
			// TODO Auto-generated catch block
			System.out.println(" cnf 에러 " + e.getMessage());
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			System.out.println(" sql 에러 " + e.getMessage());
		} finally {
			if (rs!= null) try {rs.close();} catch (SQLException e) {}
			if (conn!= null) try {conn.close();} catch (SQLException e) {}
			if (pstmt!= null) try {pstmt.close();} catch (SQLException e) {}
			
		}
		
	
		
	}

}

```

---

스프링부트 환경 설정
===

+ resources -> application.properties

application.properties
===
```properties

#MariaDB
spring.datasource.driver-class-name= org.mariadb.jdbc.Driver
spring.datasource.url= jdbc:mariadb://localhost:3306/sample
spring.datasource.username= root
spring.datasource.password= 123456


```

JDBC 템플릿
===

**jdbc api들어가고 아무설정 안하고 run하면 에러 남, pulling 다 하고 실행**

+ properties 설정 완료 후 ->

Ex03Application.java (Easier way using jdbcT)
===
```java
package com.example.ex03;

import java.util.List;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.jdbc.core.JdbcTemplate;

@SpringBootApplication
public class Ex03Application implements CommandLineRunner {

	@Autowired
	private JdbcTemplate jdbcTemplate;
	
	public static void main(String[] args) {
		SpringApplication.run(Ex03Application.class, args);
	}

	@Override
	public void run(String... args) throws Exception {
		// TODO Auto-generated method stub

			System.out.println(" Hello SpringBoot jdbcT -> " + jdbcTemplate);
			
			String result
				= jdbcTemplate.queryForObject("select now() as now", String.class);
			
			System.out.println( " 현재 시간 -> " + result + "\n");
			
			
			List<String> databases = jdbcTemplate.queryForList("show databases", String.class);

			System.out.println(" DB 목록 ->");
			for (String database : databases) {
				System.out.println(database);
			}

			System.out.println("\n");
		
	}
	


}
```

Ex03Application.java (dataSource, original)
===
_* Hikari puling_

_dataSource_
```java
package com.example.ex03;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

import javax.sql.DataSource;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class Ex03Application implements CommandLineRunner {
	
	@Autowired
	private DataSource dataSource;

	public static void main(String[] args) {
		SpringApplication.run(Ex03Application.class, args);
	}

	@Override
	public void run(String... args) throws Exception {
		// TODO Auto-generated method stub
	
			System.out.println(" Hello SpringBoot dS -> " + dataSource);
			
			Connection conn = null;
			ResultSet rs = null;
			PreparedStatement pstmt = null;
			
			try {
		
				conn = this.dataSource.getConnection();
				
				System.out.println("db연결 성공");
				
				String sql = "select now() as now";
				
				pstmt = conn.prepareStatement(sql);
				
				rs = pstmt.executeQuery();
				
				if (rs.next()) {
				    System.out.println(" 현재 시간 : " + rs.getString("now"));
				}
			
			} catch (SQLException e) {
				// TODO Auto-generated catch block
				System.out.println(" sql 에러 " + e.getMessage());
			} finally {
				if (rs!= null) try {rs.close();} catch (SQLException e) {}
				if (conn!= null) try {conn.close();} catch (SQLException e) {}
				if (pstmt!= null) try {pstmt.close();} catch (SQLException e) {}
				
			}
	}
	


}

```

Zipcode(TO 없이 application에서만)
===
```java
package com.example.zipcodeBoot;


import java.util.ArrayList;
import java.util.List;
import java.util.Map;

import javax.sql.DataSource;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.jdbc.core.JdbcTemplate;

@SpringBootApplication
public class ZipcodeBootApplication implements CommandLineRunner {
	
	@Autowired
	private JdbcTemplate jdbcT;
	
	public static void main(String[] args) {
		SpringApplication.run(ZipcodeBootApplication.class, args);
	}

	@Override
	public void run(String... args) throws Exception {
		// TODO Auto-generated method stub
		

	    System.out.println("DB 연결");

	    List<Map<String, Object>> rows = jdbcT.queryForList("SELECT seq, zipcode, sido, gugun, dong, ri, bunji FROM zipcode LIMIT 0, 10");

	    for (Map<String, Object> row : rows) {
	        System.out.println(
	        		" 우편번호 : " + row.get("zipcode") +
	                " | 시도 : " + row.get("sido") +
	                " | 구군 : " + row.get("gugun") +
	                " | 동 : " + row.get("dong") +
	                " | 리 : " + row.get("ri") +
	                " | 번지 : " + row.get("bunji") +
	                " | seq : " + row.get("seq")
	                );
	    }

}
}

```

zipcode with TO,DAO
===
**실행파일에 @componentscan으로 package 훑게 해야함 패키지이름 그대로**

com.exam.zipcodeBoot.model1 의 DAO
===
```java
package com.exam.zipcodeBoot.model1;

import java.util.ArrayList;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.jdbc.core.BeanPropertyRowMapper;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;


@Repository
public class zipcodeDAO {
	
	@Autowired
	private JdbcTemplate jdbcT;
	
	public zipcodeDAO() {
		// TODO Auto-generated constructor stub
	
		System.out.println(" zipcodeDAO 호출 ");
	
	}

	
	public ArrayList<zipcodeTO> zList() {
		
		String strDong = "대치";

		String sql = "select zipcode, sido, gugun, dong, ri, bunji from zipcode where dong like ?";

		ArrayList<zipcodeTO> lists = (ArrayList<zipcodeTO>) jdbcT.query(sql,
				new BeanPropertyRowMapper<>(zipcodeTO.class), strDong + "%");

		return lists;
	}
}

```

ZipcodeBootApplication
===
```java
package com.example.zipcodeBoot;


import java.util.ArrayList;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.ComponentScan;
import com.exam.zipcodeBoot.model1.zipcodeDAO;
import com.exam.zipcodeBoot.model1.zipcodeTO;

@SpringBootApplication
@ComponentScan( {"com.exam.zipcodeBoot.model1"})
public class ZipcodeBootApplication implements CommandLineRunner {

	
	@Autowired
	private zipcodeDAO dao;
	
	public static void main(String[] args) {
		SpringApplication.run(ZipcodeBootApplication.class, args);
	}

	@Override
	public void run(String... args) throws Exception {
		// TODO Auto-generated method stub

		ArrayList<zipcodeTO> lists = dao.zList();
		
		System.out.println( "\n" );
		
		for (zipcodeTO to : lists) {
			System.out.println(to.getZipcode());
			System.out.println(to.getSido());
			System.out.println(to.getGugun());
			System.out.println(to.getDong());
			System.out.println(to.getRi());
			System.out.println(to.getBunji());
		}
	  
		System.out.println( "\n" );

	}
}


```

!Spring Web설정
===
- 생성 시에 Web-> Spring web체크 후 생성

_port in use가 뜨면_

- ㅁ를 눌러서 서버종료 application.java실행해서 서버 다시 킴
- 주소창에 직접 localhost:8080 친다.
- .jsp는 해석을 못해서 다운로드가 되어버림.

---

!Web환경 구성
===

- 직접 jsp실행은 원칙적으로 아님. 
- mvc형태로 controller를 통해서 실행이 _default_.


---

!web프로젝트로 생성시 pom.xml에 추가해야하는 사항.
===
```xml
		<dependency>
			<groupId>org.apache.tomcat.embed</groupId>
			<artifactId>tomcat-embed-jasper</artifactId>
			<scope>provided</scope>
		</dependency>
		
		<dependency>
			<groupId>javax.servlet</groupId>
			<artifactId>jstl</artifactId>
		</dependency>
```		


Application.java
===
_@Controller를 삽입_

_@RequestMapping(이렇게 검색되면) , @ResponseBody(내용에 해당)_
```java

package com.example.exWeb;

import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseBody;


@Controller
@SpringBootApplication
public class ExWebApplication {

	public static void main(String[] args) {
		SpringApplication.run(ExWebApplication.class, args);
	}

	@RequestMapping("/")
	@ResponseBody
	public String index() {
		
		return "Hello HTML";
	}
	
}

```

ConfigController에 분리가 원칙
===
```java
package com.example.exWeb;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseBody;

@Controller
public class ConfigController {
	

	@RequestMapping("/")
	@ResponseBody
	public String index() {
		
		return "Hello HTML";
	}


	@RequestMapping("/hello")
	@ResponseBody
	public String hello() {
		
		return "<h1>Hello HTML</h1>";
	}

}


```

@RestController는 Restbody생략가능
===
```java
package com.example.exWeb;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseBody;
import org.springframework.web.bind.annotation.RestController;

//@Controller
@RestController
public class ConfigController {
	

	@RequestMapping("/")
	public String index() {
		
		return "Hello HTML";
	}


	@RequestMapping("/hello")
	public String hello() {
		
		return "<h1>Hello HTML</h1>";
	}

}


```
__@RestController는 주로 REST API를 개발할 때 사용되며, JSON 또는 XML과 같은 데이터를 반환하는 경우에 유용합니다. 반면에, @Controller는 주로 View를 생성하고 렌더링하는 웹 애플리케이션 개발에 사용__

application.properties설정
===
```xml
#View pages
spring.mvc.view.prefix=/WEB-INF/views/
spring.mvc.view.suffix=.jsp

```
맞춰서 폴더 생성
===

- src -> main에 webapp생성 그 안에 WEB-INF생성 그안에 views폴도 생성 후 그 안에 jsp파일 생성

ConfigController도 맞춰서 변경
===
```java
package com.example.exWeb;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseBody;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.ModelAndView;


@RestController
public class ConfigController {


	@RequestMapping("/hello1")
	public ModelAndView hello() {
		
		ModelAndView mav = new ModelAndView();
		
		mav.setViewName("hello1");
		
		return mav;
	}

}

```

---

Zipcode 응용 (Boot version)
===

1. 프로젝트 생성 시 체크 mariadb랑jdbcTemplate, spring web체크

2. package model1 생성후 DAO, TO 생성
   application.java있는곳에 ConfigController생성

3. @어노테이션들 다 체크.

4. jsp페이지 올바른 경로에 생성

5. 어플리케이션 기본세팅 후, 서버 실행 후 도메인에 직접 쳐서 실행.

6. application.properties세팅 

application.properties세팅 
===
```
#View pages
spring.mvc.view.prefix=/WEB-INF/views/
spring.mvc.view.suffix=.jsp


#MariaDB
spring.datasource.driver-class-name= org.mariadb.jdbc.Driver
spring.datasource.url= jdbc:mariadb://localhost:3306/sample
spring.datasource.username= root
spring.datasource.password= 123456



```

Application.java
===
```java
package com.example.exWeb;

import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseBody;


@SpringBootApplication
public class ExWebApplication implements CommandLineRunner {

	public static void main(String[] args) {
		SpringApplication.run(ExWebApplication.class, args);
	}

	@Override
	public void run(String... args) throws Exception {
		// TODO Auto-generated method stub

	}

	
	
}

```

ConfigController
===
```java
package com.example.exWeb;

import java.util.ArrayList;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.sql.DataSource;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseBody;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.ModelAndView;

import com.example.model1.ZipcodeDAO;
import com.example.model1.ZipcodeTO;


@Controller
@ComponentScan( {"com.example.model1"})
public class ConfigController {
	
	@Autowired
	private ZipcodeDAO dao;


	@RequestMapping("/form.do")
	public ModelAndView form(HttpServletRequest request, HttpServletResponse response) {
		
		ModelAndView mav = new ModelAndView();
		
		mav.setViewName("form");
		
		return mav;
	}
	
	@RequestMapping("/form_ok.do")
	public ModelAndView form_ok(HttpServletRequest request, HttpServletResponse response) {
		
		String strDong = request.getParameter("dong");
		//String strDong = "대치";
		
		ArrayList<ZipcodeTO> lists = dao.zipcodeList(strDong);
		
		ModelAndView mav = new ModelAndView();
		
		mav.setViewName("form_ok");
		mav.addObject("lists", lists);
		
		return mav;
	}

}

```

ZipcodeDAO
===
```java
package com.example.model1;

import java.util.ArrayList;

import javax.servlet.http.HttpServletRequest;
import javax.sql.DataSource;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jdbc.core.BeanPropertyRowMapper;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;


@Repository
public class ZipcodeDAO {

	
	@Autowired
	private JdbcTemplate jdbcT;
	

	@Autowired
	private DataSource dataSource;
	
	public ArrayList<ZipcodeTO> zipcodeList(String strDong) {

		String sql = "select zipcode, sido, gugun, dong, ri, bunji from zipcode where dong like ?";
		
		ArrayList<ZipcodeTO> lists = (ArrayList<ZipcodeTO>)jdbcT.query(sql,
				new BeanPropertyRowMapper<>(ZipcodeTO.class),
				strDong + "%");
		
		return lists;
	}

}

```

form.do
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

<form action="form_ok.do">
	동 : <input type="text" name="dong" />
	<input type="submit" value="전송">
</form>
</body>
</html>
```

form_ok.do
===
```jsp
<%@page import="com.example.model1.ZipcodeTO"%>
<%@page import="java.util.ArrayList"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
    
    <%
    	ArrayList<ZipcodeTO> lists = (ArrayList<ZipcodeTO>)request.getAttribute("lists");
    
    	StringBuilder sb = new StringBuilder();
    	
    	sb.append("<table border='1'>");
    	for ( ZipcodeTO to : lists ){
    		
    		sb.append("<tr>");
    		sb.append("<td>" + to.getZipcode() + "</td>");
    		sb.append("<td>" + to.getSido() + "</td>");
    		sb.append("<td>" + to.getGugun() + "</td>");
    		sb.append("<td>" + to.getDong() + "</td>");
    		sb.append("<td>" + to.getBunji() + "</td>");
    		sb.append("<td>" + to.getRi() + "</td>");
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