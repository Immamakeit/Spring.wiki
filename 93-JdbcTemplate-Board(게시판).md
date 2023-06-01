JdbcTemplate게시판
===

pom.xml
===
```xml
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

	<!-- https://mvnrepository.com/artifact/org.mariadb.jdbc/mariadb-java-client -->
	<dependency>
    	<groupId>org.mariadb.jdbc</groupId>
   		<artifactId>mariadb-java-client</artifactId>
   	 	<version>3.1.4</version>
	</dependency>
	
	<!-- https://mvnrepository.com/artifact/org.projectlombok/lombok -->
	<dependency>
    	<groupId>org.projectlombok</groupId>
    	<artifactId>lombok</artifactId>
    	<version>1.18.28</version>
    	<scope>provided</scope>
	</dependency>
	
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

	</dependencies>	
  
  
  <build>
    <plugins>
      <plugin>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.8.1</version>
        <configuration>
          <release>17</release>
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

web.xml
===
```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://xmlns.jcp.org/xml/ns/javaee" xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_4_0.xsd" id="WebApp_ID" version="4.0">
  <display-name>Repeat0531</display-name>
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

servlet-context.xml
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
	<context:component-scan base-package="model1"/>
	
	<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
		<property name="prefix" value="/WEB-INF/views/"/>
		<property name="suffix" value=".jsp"/>
	</bean>
	
</beans>
```

root-context.xml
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
	<bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">
		<property name="driverClassName" value="org.mariadb.jdbc.Driver"/>
		<property name="url" value="jdbc:mariadb://localhost:3306/board"/>
		<property name="username" value="board"/>
		<property name="password" value="123456"/>
	</bean>
	
	<bean id="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate">
		<constructor-arg ref="dataSource"/>
	</bean>
</beans>
```

mode1.BoardDAO
===
```java
package model1;

import java.util.ArrayList;
import java.util.List;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jdbc.core.BeanPropertyRowMapper;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;
import org.springframework.ui.Model;

@Repository
public class BoardDAO {
	
		@Autowired
		private JdbcTemplate jdbcTemplate;
		
		///--------------------------------------------------------
		
		public ArrayList<BoardTO> board_list() {
			
		 ArrayList<BoardTO> lists = (ArrayList<BoardTO>)jdbcTemplate.query(
		            "select seq, subject, writer, mail, password, content, hit, wip, now() AS wdate from board1 order by seq desc",
		            new BeanPropertyRowMapper<>(BoardTO.class)
		            //"%" + strDong + "%"
		        );
			
			return lists;
		}
		
		///--------------------------------------------------------
		
		public BoardTO board_view(BoardTO to) {
			
			int result = jdbcTemplate.update(
					"update board1 set hit=hit+1 where seq",
					to.getSeq() );
			
			System.out.println(" to1 : " + to);
			System.out.println(" seq1 : " + to.getSeq());
			
			to = jdbcTemplate.queryForObject(
					"select seq, subject, writer, mail, wip, wdate, hit, content from board1 where seq=?",
					new BeanPropertyRowMapper<BoardTO>(BoardTO.class),
					to.getSeq() );
		
			System.out.println(" to2 : " + to);
			System.out.println(" seq2 : " + to.getSeq());
			
			return to;
		}
		
		///--------------------------------------------------------
		
		public int boardWriteOk(BoardTO to) {
			int flag = 1;
			
			int result = jdbcTemplate.update("INSERT INTO board1 (seq, subject, writer, mail, password, content, hit, wip, wdate) VALUES (0, ?, ?, ?, ?, ?, 0, ?, NOW())",
			        to.getSubject(), to.getWriter(), to.getMail(), to.getPassword(), to.getContent(), to.getWip()
			        );
			
			if(result == 1 ) {
				flag = 0;
			}else if(result == 0) {
				flag = 1;
			}
		
			return flag;
		}
		
		///--------------------------------------------------------
		
		public BoardTO boardDelete(BoardTO to) {
			
			to = jdbcTemplate.queryForObject("select seq, subject, writer from board1 where seq=?"
					, new BeanPropertyRowMapper<BoardTO>(BoardTO.class),
					to.getSeq() );
			
			return to;
		}

		
		///--------------------------------------------------------
		
		public int boardDeleteOk(BoardTO to) {
			int flag = 1;
			
			int result = jdbcTemplate.update("delete from board1 where seq=? and password=?",
			       to.getSeq(), to.getPassword()
			        );
			
			
			System.out.println(" delete OK result -> " + result);
			System.out.println(" delete OK password -> " + to.getPassword() );
					
			if(result==1){
				flag=0;
			}else if(result==0){
				flag=1;
			}
			
			return flag;
		}
		
		
		
		///--------------------------------------------------------
	public BoardTO boardModify(BoardTO to) {
			
			to = jdbcTemplate.queryForObject("select seq, subject, writer, content, mail from board1 where seq=?"
					, new BeanPropertyRowMapper<BoardTO>(BoardTO.class),
					to.getSeq() );
			
			return to;
		}
		
		
		
		///--------------------------------------------------------
	public int boardModifyOk(BoardTO to) {
		int flag = 2;
		
		int result = jdbcTemplate.update("UPDATE board1 SET writer=?, subject=?, content=?, mail=? WHERE seq=? AND password=?",
		        to.getWriter(), to.getSubject(), to.getContent(), to.getMail(), to.getSeq(), to.getPassword());

		
		System.out.println(" modify OK password -> " + to.getPassword() );
				
		if(result==1){
			flag=0;
		}else if(result==0){
			flag=1;
		}
		
		return flag;
	}
	
}

```

controller.ConfigController
===
```java
package controller;

import java.util.ArrayList;
import java.util.List;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.sql.DataSource;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jdbc.core.BeanPropertyRowMapper;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.servlet.ModelAndView;

import model1.BoardDAO;
import model1.BoardTO;
import model1.ZipcodeDAO;
import model1.ZipcodeTO;

@Controller
public class ConfigController {
	
		@Autowired
		private BoardDAO dao;
	
		@Autowired
		private JdbcTemplate jdbcTemplate;
		
		///--------------------------------------------------------
		
		@RequestMapping("/board_list1.do")
		public ModelAndView boardList(HttpServletRequest request, HttpServletResponse response, Model model) {
		
			ArrayList<BoardTO> lists = (ArrayList<BoardTO>)dao.board_list();
				
			ModelAndView mav = new ModelAndView();
			
			mav.setViewName("board_list1");
			
			mav.addObject("lists", lists);
			return mav;		
		}
		///--------------------------------------------------------
		
		@RequestMapping("/board_view1.do")
		public ModelAndView boardView(HttpServletRequest request, HttpServletResponse response, Model model) {
			
			BoardTO to = new BoardTO();
			
			to.setSeq(request.getParameter("seq"));
			
			System.out.println("\n controller -> " + to.getSeq() + "\n");
			
			to = dao.board_view(to);
			
			ModelAndView mav = new ModelAndView();
			mav.setViewName("board_view1");
			
			mav.addObject("to", to);
			return mav;		
		}
		
		///--------------------------------------------------------
		
		@RequestMapping("/board_write1.do")
		public ModelAndView boardWrite(HttpServletRequest request, HttpServletResponse response, Model model) {

			ModelAndView mav = new ModelAndView();
			
			mav.setViewName("board_write1");
			
			//mav.addObject();
			return mav;		
		}
		
		///--------------------------------------------------------
		
		@RequestMapping("/board_write1_ok.do")
		public ModelAndView boardWriteOk(HttpServletRequest request, HttpServletResponse response, Model model) {
			BoardTO to = new BoardTO();
			
			//to.setSeq(request.getParameter("seq"));
			to.setSubject(request.getParameter("subject"));
			to.setWriter(request.getParameter("writer"));
			to.setMail("");
			if(!request.getParameter("mail1").equals("") && !request.getParameter("mail2").equals("")) {
				to.setMail(request.getParameter("mail1") +"@"+ request.getParameter("mail2"));
			}
			to.setPassword(request.getParameter("password"));
			to.setContent(request.getParameter("content"));
			to.setWip(request.getRemoteAddr());
			
			
			int flag = dao.boardWriteOk(to);
				
			ModelAndView mav = new ModelAndView();
			
			mav.setViewName("board_write1_ok");
			
			mav.addObject("flag", flag);
			return mav;		
		}
		
		///--------------------------------------------------------
		
		@RequestMapping("/board_modify1.do")
		public ModelAndView boardModify(HttpServletRequest request, HttpServletResponse response, Model model) {
			
			BoardTO to = new BoardTO();
			
			to.setSeq(request.getParameter("seq"));
		
			ModelAndView mav = new ModelAndView();
			
			to = dao.boardModify(to);
			
			mav.setViewName("board_modify1");
			
			mav.addObject("to", to);
			return mav;		
		}
		
		///--------------------------------------------------------
		
		@RequestMapping("/board_modify1_ok.do")
		public ModelAndView boardModifyOk(HttpServletRequest request, HttpServletResponse response, Model model) {

			ModelAndView mav = new ModelAndView();

			BoardTO to = new BoardTO();
			to.setSeq(request.getParameter("seq"));
			to.setSubject(request.getParameter("subject"));
			to.setWriter(request.getParameter("writer"));
			to.setMail("");
			if(!request.getParameter("mail1").equals("") && !request.getParameter("mail2").equals("")) {
				to.setMail(request.getParameter("mail1") +"@"+ request.getParameter("mail2"));
			}
			to.setPassword(request.getParameter("password"));
			to.setContent(request.getParameter("content"));
			
			mav.setViewName("board_modify1_ok");
			int flag = dao.boardModifyOk(to);
			
			mav.addObject("to", to);
			mav.addObject("flag", flag);
			return mav;		
		}
		
		///--------------------------------------------------------
		
		@RequestMapping("/board_delete1.do")
		public ModelAndView boardDelete(HttpServletRequest request, HttpServletResponse response, Model model) {
			BoardTO to = new BoardTO();
			
			to.setSeq(request.getParameter("seq"));
		
			
			ModelAndView mav = new ModelAndView();
			
			to = dao.boardDelete(to);
			
			mav.setViewName("board_delete1");
			
			mav.addObject("to", to);
			return mav;		
		}
		
		///--------------------------------------------------------
		
		@RequestMapping("/board_delete1_ok.do")
		public ModelAndView boardDeleteOk(HttpServletRequest request, HttpServletResponse response, Model model) {
		
			
			ModelAndView mav = new ModelAndView();
			mav.setViewName("board_delete1_ok");
			
			BoardTO to = new BoardTO();
			
			to.setSeq(request.getParameter("seq"));
			to.setPassword(request.getParameter("password"));
			
			System.out.println(" Controller delete OK password -> " + to.getPassword() );

			int flag = dao.boardDeleteOk(to);

			mav.addObject("flag", flag);
			//mav.addObject("to", to);
			return mav;		
		}
		

	
}

```

board_list1.jsp
===
```jsp
<%@page import="java.util.ArrayList"%>
<%@page import="model1.BoardTO"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
    
<%
	ArrayList<BoardTO> lists = (ArrayList)request.getAttribute("lists");
	
	int totalRecord = lists.size();
	
	StringBuilder sbHtml = new StringBuilder();
	
	for( BoardTO to : lists ) {
		String seq = to.getSeq();
		String subject = to.getSubject();
		String writer = to.getWriter();
		String wdate = to.getWdate();
		String hit = to.getHit();
		//int wgap = to.getWgap();
		
		String wip = request.getRemoteAddr();
			
		sbHtml.append( "<tr>" );
		sbHtml.append( "<td>&nbsp;</td>" );
		sbHtml.append( "<td>" + seq + "</td>" );
			
		sbHtml.append( "<td class='left'>" );
		sbHtml.append( "<a href='board_view1.do?seq=" + seq + "'>" + subject + "</a>" );
		//if( wgap == 0 ) { 
			//sbHtml.append( "&nbsp;<img src='./images/icon_new.gif' alt='NEW'>" );
		//}
		sbHtml.append( "</td>" );
			
		sbHtml.append( "<td>" + writer + "</td>" );
		sbHtml.append( "<td>" + wdate + "</td>" );
		sbHtml.append( "<td>" + hit + "</td>" );
		sbHtml.append( "<td>&nbsp;</td>" );
		sbHtml.append( "</tr>" );
	}
%>
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0,minimum-scale=1.0,maximum-scale=1.0">
<meta http-equiv="X-UA-Compatible" content="IE=edge" />
<title>Insert title here</title>
<link rel="stylesheet" type="text/css" href="./css/board.css">
</head>

<body>
<!-- 상단 디자인 -->
<div class="con_title">
	<h3>게시판</h3>
	<p>HOME &gt; 게시판 &gt; <strong>게시판</strong></p>
</div>
<div class="con_txt">
	<div class="contents_sub">
		<div class="board_top">
			<div class="bold">총 <span class="txt_orange"><%=totalRecord %></span>건</div>
		</div>

		<!--게시판-->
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

		<div class="btn_area">
			<div class="align_right">
				<input type="button" value="쓰기" class="btn_write btn_txt01" style="cursor: pointer;" onclick="location.href='board_write1.do'" />
			</div>
		</div>
		<!--//게시판-->
	</div>
</div>
<!--//하단 디자인 -->

</body>
</html>
```

board_view1.jsp
===
```jsp
<%@page import="model1.BoardTO"%>
<%@page import="org.hibernate.internal.build.AllowSysOut"%>

<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>


<%
	BoardTO to =(BoardTO)request.getAttribute("to");
	
	System.out.println("\n jsp-> " + to.getSeq() + "\n");

	String seq = to.getSeq();
	String subject = to.getSubject();
	String writer = to.getWriter();
	String mail = to.getMail();
	String wip = to.getWip();
	String wdate = to.getWdate();
	String hit = to.getHit();
	String content = to.getContent().replaceAll( "\n", "<br />" );
%>
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0,minimum-scale=1.0,maximum-scale=1.0">
<meta http-equiv="X-UA-Compatible" content="IE=edge" />
<title>Insert title here</title>
<link rel="stylesheet" type="text/css" href="./css/board.css">
</head>

<body>
<!-- 상단 디자인 -->
<div class="con_title">
	<h3>게시판</h3>
	<p>HOME &gt; 게시판 &gt; <strong>게시판</strong></p>
</div>
<div class="con_txt">
	<div class="contents_sub">
		<!--게시판-->
		<div class="board_view">
			<table>
			<tr>
				<th width="10%">제목</th>
				<td width="60%"><%=subject %></td>
				<th width="10%">등록일</th>
				<td width="20%"><%=wdate %></td>
			</tr>
			<tr>
				<th>글쓴이</th>
				<td><%=writer %>(<%=mail %>)(<%=wip %>)</td>
				<th>조회</th>
				<td><%=hit %></td>
			</tr>
			<tr>
				<td colspan="4" height="200" valign="top" style="padding: 20px; line-height: 160%"><%=content %></td>
			</tr>
			</table>
		</div>

		<div class="btn_area">
			<div class="align_left">
				<input type="button" value="목록" class="btn_list btn_txt02" style="cursor: pointer;" onclick="location.href='board_list1.do'" />
			</div>
			<div class="align_right">
				<input type="button" value="수정" class="btn_list btn_txt02" style="cursor: pointer;" onclick="location.href='board_modify1.do?seq=<%=seq %>'" />
				<input type="button" value="삭제" class="btn_list btn_txt02" style="cursor: pointer;" onclick="location.href='board_delete1.do?seq=<%=seq %>'" />
				<input type="button" value="쓰기" class="btn_write btn_txt01" style="cursor: pointer;" onclick="location.href='board_write1.do'" />
			</div>
		</div>	
		<!--//게시판-->
	</div>
</div>
<!-- 하단 디자인 -->

</body>
</html>

```

board_write1.jsp
===
```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0,minimum-scale=1.0,maximum-scale=1.0">
<meta http-equiv="X-UA-Compatible" content="IE=edge" />
<title>Insert title here</title>
<link rel="stylesheet" type="text/css" href="./css/board.css">
<script type="text/javascript">
	window.onload = function(){
		document.getElementById('wbtn').onclick = function(){
			//alert('click');
			if(document.wfrm.info.checked == false){
				alert("동의하셔야 합니다");
				return false;
			}
			if(document.wfrm.writer.value.trim()==''){
				alert('글쓴이를 입력하셔야 합니다');
				return false;
			}
			if(document.wfrm.subject.value.trim()==''){
				alert('제목을 입력하셔야 합니다');
				return false;
			}
			if(document.wfrm.password.value.trim()==''){
				alert('비밀번호를 입력하셔야 합니다');
				return false;
			}
			document.wfrm.submit();
		}
		
	}
</script>
</head>

<body>
<!-- 상단 디자인 -->
<div class="con_title">
	<h3>게시판</h3>
	<p>HOME &gt; 게시판 &gt; <strong>게시판</strong></p>
</div>
<div class="con_menu"></div>
<div class="con_txt">
	<form action="board_write1_ok.do" method="post" name="wfrm">
		<div class="contents_sub">	
			<!--게시판-->
			<div class="board_write">
				<table>
				<tr>
					<th class="top">글쓴이</th>
					<td class="top"><input type="text" name="writer" value="" class="board_view_input_mail" maxlength="5" /></td>
				</tr>
				<tr>
					<th>제목</th>
					<td><input type="text" name="subject" value="" class="board_view_input" /></td>
				</tr>
				<tr>
					<th>비밀번호</th>
					<td><input type="password" name="password" value="" class="board_view_input_mail"/></td>
				</tr>
				<tr>
					<th>내용</th>
					<td><textarea name="content" class="board_editor_area"></textarea></td>
				</tr>
				<tr>
					<th>이메일</th>
					<td><input type="text" name="mail1" value="" class="board_view_input_mail"/> @ <input type="text" name="mail2" value="" class="board_view_input_mail"/></td>
				</tr>
				</table>
				
				<table>
				<tr>
					<br />
					<td style="text-align:left;border:1px solid #e0e0e0;background-color:f9f9f9;padding:5px">
						<div style="padding-top:7px;padding-bottom:5px;font-weight:bold;padding-left:7px;font-family: Gulim,Tahoma,verdana;">※ 개인정보 수집 및 이용에 관한 안내</div>
						<div style="padding-left:10px;">
							<div style="width:97%;height:95px;font-size:11px;letter-spacing: -0.1em;border:1px solid #c5c5c5;background-color:#fff;padding-left:14px;padding-top:7px;">
								1. 수집 개인정보 항목 : 회사명, 담당자명, 메일 주소, 전화번호, 홈페이지 주소, 팩스번호, 주소 <br />
								2. 개인정보의 수집 및 이용목적 : 제휴신청에 따른 본인확인 및 원활한 의사소통 경로 확보 <br />
								3. 개인정보의 이용기간 : 모든 검토가 완료된 후 3개월간 이용자의 조회를 위하여 보관하며, 이후 해당정보를 지체 없이 파기합니다. <br />
								4. 그 밖의 사항은 개인정보취급방침을 준수합니다.
							</div>
						</div>
						<div style="padding-top:7px;padding-left:5px;padding-bottom:7px;font-family: Gulim,Tahoma,verdana;">
							<input type="checkbox" name="info" value="1" class="input_radio"> 개인정보 수집 및 이용에 대해 동의합니다.
						</div>
					</td>
				</tr>
				</table>
			</div>
			
			<div class="btn_area">
				<div class="align_left">
					<input type="button" value="목록" class="btn_list btn_txt02" style="cursor: pointer;" onclick="location.href='board_list1.do'" />
				</div>
				<div class="align_right">
					<input type="button" value="쓰기" id="wbtn" class="btn_write btn_txt01" style="cursor: pointer;" />
				</div>
			</div>
			<!--//게시판-->
		</div>
	</form>
</div>
<!-- 하단 디자인 -->

</body>
</html>
```

board_write1_ok.jsp
===
```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>

<%
	int flag = (Integer)request.getAttribute("flag");
	
	out.println( "<script type='text/javascript'>" );
	if( flag == 0 ) {
		out.println( "alert('글쓰기에 성공');" );
		out.println( "location.href='board_list1.do';" );
	} else {
		out.println( "alert('글쓰기에 실패');" );
		out.println( "history.back();" );
	}
	out.println( "</script>" );
%>

```

board_delete1.jsp
===
```jsp

<%@page import="model1.BoardTO"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>


<%
	BoardTO to = (BoardTO)request.getAttribute("to");
	
	String seq = to.getSeq();
	String subject = to.getSubject();
	String writer = to.getWriter();

	System.out.println( "\n" + subject + "\n");
	System.out.println( "\n" + writer + "\n");
%>
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0,minimum-scale=1.0,maximum-scale=1.0">
<meta http-equiv="X-UA-Compatible" content="IE=edge" />
<title>Insert title here</title>
<link rel="stylesheet" type="text/css" href="./css/board.css">
<script type="text/javascript">
	window.onload = function(){
		document.getElementById('dbtn').onclick = function(){
			if(document.dfrm.password.value.trim()==''){
				alert('비밀번호를 입력하셔야 합니다.')
				return false;
			}
			document.dfrm.submit();
		}
	}
</script>
</head>

<body>
<!-- 상단 디자인 -->
<div class="con_title">
	<h3>게시판</h3>
	<p>HOME &gt; 게시판 &gt; <strong>게시판</strong></p>
</div>
<div class="con_txt">
	<form action="board_delete1_ok.do" method="post" name="dfrm">
		<input type="hidden" name="seq" value="<%=seq %>"/> 
		<div class="contents_sub">	
			<!--게시판-->
			<div class="board_write">
				<table>
				<tr>
					<th class="top">글쓴이</th>
					<td class="top"><input type="text" name="writer" value="<%=writer %>" class="board_view_input_mail" maxlength="5" readonly/></td>
				</tr>
				<tr>
					<th>제목</th>
					<td><input type="text" name="subject" value="<%=subject %>" class="board_view_input" readonly/></td>
				</tr>
				<tr>
					<th>비밀번호</th>
					<td><input type="password" name="password" value="" class="board_view_input_mail"/></td>
				</tr>
				</table>
			</div>
			
			<div class="btn_area">
				<div class="align_left">
					<input type="button" value="목록" class="btn_list btn_txt02" style="cursor: pointer;" onclick="location.href='board_list1.do'" />
					<input type="button" value="보기" class="btn_list btn_txt02" style="cursor: pointer;" onclick="location.href='board_view1.do?seq=<%=seq %>'" />
				</div>
				<div class="align_right">
					<input type="button" id="dbtn" value="삭제" class="btn_write btn_txt01" style="cursor: pointer;" />
				</div>
			</div>
			<!--//게시판-->
		</div>
	</form>
</div>
<!-- 하단 디자인 -->

</body>
</html>

```

board_delete1_ok.jsp
===
```jsp
<%@page import="model1.BoardTO"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>

<%
	//BoardTO to = (BoardTO)request.getAttribute("to");

	int flag = (Integer)request.getAttribute("flag");
	
	System.out.println(" flag at .jsp -> " +  flag);

	
	out.println("<script typr='text/javascript'>");
	if(flag == 0){
		out.println("alert('글삭제에 성공');");
		out.println("location.href='board_list1.do';");
	}else if(flag==1){
		out.println("alert('비밀번호 오류');");
		out.println("history.back();");
	}else{
		out.println("alert('글삭제에 실패');");
		out.println("history.back();");
	}
	out.println("</script>");
	
%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>

</body>
</html>
```

board_modify1.jsp
===
```jsp

<%@page import="model1.BoardTO"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>


<%
	BoardTO to = (BoardTO)request.getAttribute("to");
	
	String seq = to.getSeq();
	String subject = to.getSubject();
	String writer = to.getWriter();
	 String mail[] = null;
	    if (to.getMail() == null || to.getMail().equals("")) {
	        mail = new String[]{"", ""};
	    } else {
	        mail = to.getMail().split("@");
	    }
	String content = to.getContent();
	
%>
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0,minimum-scale=1.0,maximum-scale=1.0">
<meta http-equiv="X-UA-Compatible" content="IE=edge" />
<title>Insert title here</title>
<link rel="stylesheet" type="text/css" href="./css/board.css">
<script type="text/javascript">
	window.onload = function(){
		document.getElementById('mbtn').onclick = function(){
			if(document.mfrm.subject.value.trim()==''){
				alert('제목을 입력하셔야 합니다.');
				return false;
			}
			if(document.mfrm.password.value.trim()==''){
				alert('비밀번호를 입력하셔야 합니다.');
				return false;
			}
			document.mfrm.submit();	
		}
	}
</script>
</head>

<body>
<!-- 상단 디자인 -->
<div class="con_title">
	<h3>게시판</h3>
	<p>HOME &gt; 게시판 &gt; <strong>게시판</strong></p>
</div>
<div class="con_txt">
	<form action="board_modify1_ok.do" method="post" name="mfrm">
		<input type="hidden" name="seq" value="<%=seq %>"/>
		<div class="contents_sub">	
			<!--게시판-->
			<div class="board_write">
				<table>
				<tr>
					<th class="top">글쓴이</th>
					<td class="top"><input type="text" name="writer" value="<%=writer %>" class="board_view_input_mail" maxlength="5" readonly/></td>
				</tr>
				<tr>
					<th>제목</th>
					<td><input type="text" name="subject" value="<%=subject %>" class="board_view_input" /></td>
				</tr>
				<tr>
					<th>비밀번호</th>
					<td><input type="password" name="password" value="" class="board_view_input_mail"/></td>
				</tr>
				<tr>
					<th>내용</th>
					<td><textarea name="content" class="board_editor_area"><%=content %></textarea></td>
				</tr>
				<tr>
					<th>이메일</th>
					<td><input type="text" name="mail1" value="<%=mail[0] %>" class="board_view_input_mail"/> @ <input type="text" name="mail2" value=<%=mail[1]%> class="board_view_input_mail"/></td>
				</tr>
				</table>
			</div>
			
			<div class="btn_area">
				<div class="align_left">
					<input type="button" value="목록" class="btn_list btn_txt02" style="cursor: pointer;" onclick="location.href='board_list1.do'" />
					<input type="button" value="보기" class="btn_list btn_txt02" style="cursor: pointer;" onclick="location.href='board_view1.do?seq=<%=seq %>'" />
				</div>
				<div class="align_right">
					<input type="button" id="mbtn" value="수정" class="btn_write btn_txt01" style="cursor: pointer;" />
				</div>
			</div>
			<!--//게시판-->
		</div>
	</form>
</div>
<!-- 하단 디자인 -->

</body>
</html>

```

board_modify1_ok.jsp
===
```jsp
<%@page import="model1.BoardTO"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>


<%
	int flag = (Integer)request.getAttribute("flag");	
	
	BoardTO to = (BoardTO)request.getAttribute("to");
	
	String seq = to.getSeq();

	out.println( "<script type='text/javascript'>" );
	if( flag == 0 ) {
		out.println( "alert('글수정에 성공');" );
		out.println( "location.href='board_view1.do?seq=" + to.getSeq() + "';" );
	} else if( flag == 1 ) {
		out.println( "alert('비밀번호 오류');" );
		out.println( "history.back();" );
	} else {
		out.println( "alert('글수정에 실패');" );
		out.println( "history.back();" );
	}
	out.println( "</script>" );
%>

```

