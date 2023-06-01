JDBC template
===

_root-context설정추가_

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
		<property name="url" value="jdbc:mariadb://localhost:3306/sample"/>
		<property name="username" value="root"/>
		<property name="password" value="123456"/>
	</bean>
	
	<bean id="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate">
		<constructor-arg ref="dataSource"/>
	</bean>
</beans>
```
JDBC template 인스턴스화 
ConfigController에서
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
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.servlet.ModelAndView;

import model1.ExampleDAO;
import model1.zipcodeDAO;
import model1.zipcodeTO;

@Controller
public class ConfigController {
	
	@Autowired
	private JdbcTemplate jdbcTemplate;
	
	@RequestMapping("/view1.do")
	public ModelAndView view1(HttpServletRequest request) {
		
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName("view1");

		
		String result = jdbcTemplate.queryForObject(
				"select now() as now", String.class );
		
	
		System.out.println("결과 : " + result);
	
		return modelAndView;
	}

	
	
}


```

---
_//MyBatis와 유사_

//insert, update, delete => update메서드 안에서 처리

//select => select한 갯수에 따라서  단일 = queryFor'자료형' / queryForList()
```java

		String result = jdbcTemplate.queryForObject(
				"select now() as now", String.class );
		
```

---
DAO분리
===

ExampleDAO(라고 치고)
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
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;

@Repository
public class zipcodeDAO {
	
	@Autowired
	private JdbcTemplate jdbcTemplate;
	
	public String selectNow() {
		

		String result = jdbcTemplate.queryForObject(
				"select now() as now", String.class );
		
		
		return result;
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
import java.util.ArrayList;

import javax.servlet.http.HttpServletRequest;
import javax.sql.DataSource;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jdbc.core.JdbcTemplate;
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
	//private JdbcTemplate jdbcTemplate;
	
	@RequestMapping("/view1.do")
	public ModelAndView view1(HttpServletRequest request) {
		
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName("view1");
		
		System.out.println("  결과 :  " + dao.selectNow()); 

		return modelAndView;
	}

	
	
}

```

+ **return은 1행 1열**

---

DeptDAO
===
_to는 만들자_
```java
package model1;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;

import javax.sql.DataSource;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;

@Repository
public class DeptDAO {
	
	@Autowired
	private JdbcTemplate jdbcTemplate;
	
	public String selectNow() {
		

		String result = jdbcTemplate.queryForObject(
				"select now() as now", String.class );
		
		
		return result;
	}

}

```
ConfigController(statement)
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
import org.springframework.jdbc.core.BeanPropertyRowMapper;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.servlet.ModelAndView;

import model1.DeptTO;
import model1.ExampleDAO;
import model1.DeptDAO;
import model1.zipcodeTO;

@Controller
public class ConfigController {
	
	@Autowired
	private DeptDAO dao;
	
	@Autowired
	private JdbcTemplate jdbcTemplate;
	
	@RequestMapping("/view1.do")
	public ModelAndView view1(HttpServletRequest request) {
		
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName("view1");
		
		System.out.println("  결과 :  " + dao.selectNow()); 

		return modelAndView;
	}
	
	@RequestMapping("/view2.do")
	public ModelAndView view2() {
		
			//1행 = to
		
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName("view2");
		
		DeptTO to = jdbcTemplate.queryForObject(
				"select * from dept where deptno=10",
				new BeanPropertyRowMapper<DeptTO>(DeptTO.class));
		
		System.out.println(to.getDeptno()); 
		System.out.println(to.getDname()); 
		System.out.println(to.getLoc()); 
		
		return modelAndView;
	}

	
	
}

```
ConfigController(preparedstatement)
```java
		DeptTO to = jdbcTemplate.queryForObject(
				"select * from dept where deptno=?",
				new BeanPropertyRowMapper<DeptTO>(DeptTO.class),
				"20");
		
		System.out.println(to.getDeptno()); 
		System.out.println(to.getDname()); 
		System.out.println(to.getLoc()); 
```

배열형식 쿼리 지정 가능
```java
		DeptTO to = jdbcTemplate.queryForObject(
				"select * from dept where deptno=?",
				new Object[] {"30"},
				new BeanPropertyRowMapper<DeptTO>(DeptTO.class));
```

_rowMapper 익명함수,  mapRow 오버라이드로 가져오기_
```java
	DeptTO to = jdbcTemplate.queryForObject(
				"select * from dept where deptno=?",
				new Object[] {"30"},
				new RowMapper<DeptTO>() {
					
					@Override
					public DeptTO mapRow(ResultSet rs, int rowNum) throws SQLException {
						// TODO Auto-generated method stub
						DeptTO to = new DeptTO();
						
						to.setDeptno(rs.getString("deptno"));
						to.setDname(rs.getString("dname"));
						to.setLoc(rs.getString("loc"));
						
						return to;
					}
				});
```

_화살표 함수로 변환_
```java
		DeptTO result = jdbcTemplate.queryForObject(
			    "select * from dept where deptno=?",
			    new Object[] {"30"},
			    (ResultSet rs, int rowNum) -> {
			        DeptTO to = new DeptTO();
			        to.setDeptno(rs.getString("deptno"));
			        to.setDname(rs.getString("dname"));
			        to.setLoc(rs.getString("loc"));
			        return to;
			    }
			);

            	
		System.out.println(result.getDeptno()); 
		System.out.println(result.getDname()); 
		System.out.println(result.getLoc()); 
```

_List에 담아서 쓰기_
```java

			java.util.List<empTO> lists = jdbcTemplate.query(
				"select * from emp where deptno=? and job=?",
				new BeanPropertyRowMapper<empTO>(empTO.class),
				"30", "salesman" );
		
		for(empTO to : lists) {
			
			System.out.println(to.getEname()); 
			System.out.println(to.getEmpno()); 
		

		}
```
%
고치셈
```
	
		java.util.List<empTO> lists = jdbcTemplate.query(
				"select * from emp where ename like",
				new BeanPropertyRowMapper<empTO>(empTO.class),
				"%s" );
		
		for(empTO to : lists) {
			
			System.out.println(to.getEname()); 
			System.out.println(to.getEmpno()); 
		

		}
```
update구문
===
```java
	@RequestMapping("/view4.do")
	public ModelAndView view4(HttpServletRequest request) {
		
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName("view4");
		
		int result = jdbcTemplate.update(
				"insert into dept values (50, 'consulting', 'seoul')"
				);


		return modelAndView;
	}
```

**preparestatment버전**

```java
		int result = jdbcTemplate.update(
				"insert into dept values (?, ?, ?)",
				"12", "연구부", "서울"
				);
				
```

---
jdbcTemplate 응용
===

ZipcodeDAO
===
```java
package model1;

import java.util.List;

import javax.sql.DataSource;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jdbc.core.BeanPropertyRowMapper;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;

@Repository
public class ZipcodeDAO {
	
	@Autowired
	private JdbcTemplate jdbcTemplate;
	
	
	public List<ZipcodeTO> searchZipcode(String strDong){
		
		List<ZipcodeTO> lists = jdbcTemplate.query(
	            "SELECT zipcode, sido, gugun, dong, ri, bunji FROM zipcode WHERE dong LIKE ?",
	            new BeanPropertyRowMapper<>(ZipcodeTO.class),
	            "%" + strDong + "%"
	        );
		
		return lists;
	}

}

```
ConfigController
===
```
package controller;

import java.util.List;

import javax.servlet.http.HttpServletRequest;
import javax.sql.DataSource;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jdbc.core.BeanPropertyRowMapper;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.servlet.ModelAndView;

import model1.ZipcodeDAO;
import model1.ZipcodeTO;

@Controller
public class ConfigController {

	@Autowired
	private ZipcodeDAO dao;
	
	@Autowired
	private JdbcTemplate jdbcTemplate;
	
		@RequestMapping("/zipcode.do")
		public ModelAndView zipcode(HttpServletRequest request) {
		
			String strDong = request.getParameter("dong");
			
			System.out.println(strDong +"\n");
			
			ModelAndView mav = new ModelAndView();
			mav.setViewName("zipcode");
		
		
			return mav;		
		}
		
		@RequestMapping("/zipcode_ok.do")
		public ModelAndView zipcode_ok(HttpServletRequest request) {
			
			String strDong = request.getParameter("dong");
			ModelAndView mav = new ModelAndView();
			mav.setViewName("zipcode_ok");
			
		    List<ZipcodeTO> lists = dao.searchZipcode(strDong);
		    
			mav.addObject("lists",lists);
		
			return mav;		
		}
}

```
zipcode_ok.jsp
===
```jsp
<%@page import="model1.ZipcodeTO"%>
<%@page import="java.util.List"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
    
    <%
    	List<ZipcodeTO> lists = (List<ZipcodeTO>)request.getAttribute("lists");
    
    	StringBuilder sb = new StringBuilder();
    	
    	sb.append("<table border='1'>");
    	
    	for( ZipcodeTO to : lists){
    	sb.append("<tr>");
    	sb.append("<td>" + to.getZipcode()+ "<td>");
    	sb.append("<td>" + to.getSido()+ "<td>");
    	sb.append("<td>" + to.getGugun()+ "<td>");
    	sb.append("<td>" + to.getDong() + "<td>");
    	sb.append("<td>" + to.getRi()+ "<td>");
    	sb.append("<td>" + to.getBunji()+ "<td>");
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

---

jdbcTemplate 응용2
===

**zipcodeUpdate**
---


ZipcodeDAO
===
```java
package model1;

@Repository
public class ZipcodeDAO {
	
	@Autowired
	private JdbcTemplate jdbcTemplate;

		public int updateZipcode(ZipcodeTO to) {
		int flag= 1;
		
		int result = jdbcTemplate.update(
				"INSERT INTO zipcode (zipcode, sido, gugun, dong, ri, bunji, seq ) VALUES (?, ?, ?, ?, ?, ?, 0 )",
				to.getZipcode(), to.getSido(), to.getGugun(), to.getDong(), to.getRi(), to.getBunji()
				);
		System.out.println(to.getSido() +"\n");
		
		if(result == 1) {
			flag=0;
		}else if (result == 0) {
			flag=1;
			System.out.println("    dao에서 실패  " );
		}
		
		return flag;
	}
}
```

ConfigController
===
```java
package controller;

@Controller
public class ConfigController {

	@Autowired
	private ZipcodeDAO dao;
	
	@Autowired
	private JdbcTemplate jdbcTemplate;
	

	@RequestMapping("/zipcode_update1.do")
		public ModelAndView zipcode_update1(HttpServletRequest request) {
			
			ZipcodeTO to = new ZipcodeTO();
					
			//int flagValue = dao.updateZipcode(to);
			
			ModelAndView mav = new ModelAndView();
			
			mav.setViewName("zipcode_update1");
			//mav.addObject("flagValue",flagValue);
			
			
			
			return mav;		
		}
		
		@RequestMapping("/zipcode_update2.do")
		public ModelAndView zipcode_update2(HttpServletRequest request) {
			
			ZipcodeTO to = new ZipcodeTO();
			
			
			to.setZipcode(request.getParameter("zipcode"));
			to.setSido(request.getParameter("sido"));
			to.setGugun(request.getParameter("gugun"));
			to.setDong(request.getParameter("dong"));
			to.setRi(request.getParameter("ri"));
			to.setBunji(request.getParameter("bunji"));

			System.out.println(to.getSido() +"\n");
			
			int flag = dao.updateZipcode(to);
			
			ModelAndView mav = new ModelAndView();
			
			mav.setViewName("zipcode_update2");
			mav.addObject("flag", flag);
		
		
			return mav;		
		}
```
zipcodeupdate1.jsp
===
```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
    

<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>

<script type="text/javascript">
    window.onload = function() {
        document.getElementById("submitBtn").onclick = function() {
            validateForm();
        };
    };

    function validateForm() {
        var zipcode = document.getElementById("zipcode").value;
        var sido = document.getElementById("sido").value;

        if (zipcode === "" || sido === "") {
            alert("우편번호와 시도는 필수 입력 사항입니다.");
            return false;
        }

        if (sido.length > 2) {
            alert("시도는 2글자 이내로 입력하세요.");
            return false;
        }

        document.getElementById("myForm").submit(); 

        return true;
    }
</script>
</head>
<body>
	<form action="zipcode_update2.do" id="myForm" method="post">	
		우편번호 -> <input type="text" name="zipcode" id="zipcode"/> <br>
		시도 -> <input type="text" name="sido" id="sido"/> <br>
		구군 -> <input type="text" name="gugun" id="gugun"/> <br>
		동 -> <input type="text" name="dong" id="dong"/> <br>
		리 -> <input type="text" name="ri" id="ri"/> <br>
		번지 -> <input type="text" name="bunji" id="bunji"/> <br>
	<input type="button" value="입력"  id="submitBtn">
	</form>

<br> <hr> <br>


</body>
</html>
```

zipcode_update2
===
```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
    
    <%
    	int flag = (Integer)request.getAttribute("flag");
    	System.out.println(flag);

    %>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>

   <% if (flag == 0) { %>
        <p>성공</p>
    <% } %>


</body>
</html>
```