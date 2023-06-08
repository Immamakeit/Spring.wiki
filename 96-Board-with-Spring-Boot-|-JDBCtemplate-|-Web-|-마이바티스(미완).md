Spring Boot/JDBC template/게시판
===
_세팅_

1. 프로젝트 생성 시 spring web, jdbc, dev tool, mariadb등을 체크하고 생성, 의존성 주입 확인 (패키지,아티팩트명은 소문자로 변환)
2. apache tomcat web 설정사항 pom.xml에 주입

pom.xml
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
_src -> main -> webapp -> WEB-INF -> views -> .jsp파일생성_

3. application.properties에 jsp파일 위치세팅, db연결 설정

application.properties
===
```
#MariaDB
spring.datasource.driver-class-name= org.mariadb.jdbc.Driver
spring.datasource.url= jdbc:mariadb://localhost:3306/board
spring.datasource.username= board
spring.datasource.password= 123456

#View pages
spring.mvc.view.prefix=/WEB-INF/views/
spring.mvc.view.suffix=.jsp

```
_모델2화된 jsp파일들 경로.
===

Begged Source -> OriginofBoard -> 새 폴더 (4)_

---


4. views폴더 안에 jsp파일 생성 (복붙). localhost8080실행시 바로 실행시키기 위해 index.jsp도 생성

**css,images폴더들 경로 맞추기**

_'./' 쓸거면 webapp에 폴더들 붙혀넣기_

**index1.jsp**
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
		<%
			response.sendRedirect( "list.do" );
		%>
</body>
</html>
```

5. model package, controller package생성 후 to,do,controller클래스 생성

6. Application.java에 패키지들 @ComponentScan으로 매핑하면서 코딩 시작.

Application.java
===
```java
package com.example.bootjtboard;

import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.ComponentScan;

@SpringBootApplication
@ComponentScan( basePackages = {"com.example.model1", "com.example.configcontroller", "com.example.bootjtboard"})
public class BootJtBoardApplication implements CommandLineRunner {

	public static void main(String[] args) {
		SpringApplication.run(BootJtBoardApplication.class, args);
	}

	@Override
	public void run(String... args) throws Exception {
		// TODO Auto-generated method stub
		
	}

}
```

BoardController
===
```java
package com.example.configcontroller;

import java.util.ArrayList;

import javax.servlet.http.HttpServletRequest;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.ModelAndView;

import com.example.model1.BoardDAO;
import com.example.model1.BoardTO;

@RestController
public class BoardController {
	
	@Autowired
	private BoardDAO dao;
	
	
	@RequestMapping("/")
	public ModelAndView root(HttpServletRequest request) {
		
		ModelAndView mav = new ModelAndView();
		
		mav.setViewName("board_index1");
		
		return mav;
	}
	
	//-----------------------------------------
	
	@RequestMapping("/list.do")
	public ModelAndView list(HttpServletRequest request) {
		
		ModelAndView mav = new ModelAndView();
		
		ArrayList<BoardTO> datas = dao.board_list();
		
		mav.setViewName("board_list1");
		mav.addObject("datas",datas);
		
		return mav;
	}
	
	//-----------------------------------------
	
	@RequestMapping("/write.do")
	public ModelAndView write(HttpServletRequest request) {
		
		ModelAndView mav = new ModelAndView();
		
		mav.setViewName("board_write1");
		
		return mav;
	}
	
	//-----------------------------------------
	
	@RequestMapping("/write_ok.do")
	public ModelAndView write_ok(HttpServletRequest request) {
		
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
		
		int flag = dao.write_ok(to);
		

		ModelAndView mav = new ModelAndView();
		mav.setViewName("board_write1_ok");
		mav.addObject("flag", flag);
		
		return mav;
	}
	 
	//-----------------------------------------
	
	@RequestMapping("/view.do")
	public ModelAndView view(HttpServletRequest request) {
		
		BoardTO to = new BoardTO();

		to.setSeq(request.getParameter("seq"));
		
		to = dao.board_view(to);
		
		ModelAndView mav = new ModelAndView();

		mav.setViewName("board_view1");
		mav.addObject("to",to);
		
		return mav;
	}
	
	//-----------------------------------------
	
	@RequestMapping("/delete.do")
	public ModelAndView delete(HttpServletRequest request) {
		
		BoardTO to = new BoardTO();
		to.setSeq(request.getParameter("seq"));
		
		
		to = dao.board_delete(to);
		
		ModelAndView mav = new ModelAndView();
		mav.setViewName("board_delete1");
		mav.addObject("to", to);
		
		return mav;
	}
	
	//-----------------------------------------
	
	@RequestMapping("/delete_ok.do")
	public ModelAndView delete_ok(HttpServletRequest request) {
		
		BoardTO to = new BoardTO();
		
		to.setSeq(request.getParameter("seq"));
		to.setPassword(request.getParameter("password"));
		
		int flag = dao.delete_ok(to);
		
		ModelAndView mav = new ModelAndView();
		mav.setViewName("board_delete1_ok");
		mav.addObject("flag",flag);
		
		return mav;
	}
	
	//-----------------------------------------
	
	@RequestMapping("/modify.do")
	public ModelAndView modify(HttpServletRequest request) {
		
		BoardTO to = new BoardTO();
		to.setSeq(request.getParameter("seq"));
		
		to = dao.board_modify(to);
		
		ModelAndView mav = new ModelAndView();
		mav.setViewName("board_modify1");
		mav.addObject("to",to);
		
		return mav;
	}

	//-----------------------------------------
	
	@RequestMapping("/modify_ok.do")
	public ModelAndView modify_ok(HttpServletRequest request) {
		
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

		int flag = dao.modify_ok(to);
		
		ModelAndView mav = new ModelAndView();
		mav.setViewName("board_modify1_ok");
		mav.addObject("flag", flag);
		mav.addObject("to", to);
		
		return mav;
	}
	
	//-----------------------------------------
	
}
```
DAO
===
```java
package com.example.model1;

import java.util.ArrayList;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jdbc.core.BeanPropertyRowMapper;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;

@Repository
public class BoardDAO {
	
	@Autowired
	private JdbcTemplate jdbcT;
	
	//-----------------------------------------------------------------------------------------------------
	
	public ArrayList<BoardTO> board_list(){
		
		String sql= "select seq, subject, writer, mail, password, content, hit, wip, now() AS wdate from board1 order by seq desc";
		
		ArrayList<BoardTO> lists = (ArrayList<BoardTO>)jdbcT.query(
				sql,
				new BeanPropertyRowMapper<BoardTO>(BoardTO.class));		
		
		return lists;
	}
	
	//-----------------------------------------------------------------------------------------------------
	
	public int write_ok(BoardTO to) {
		
		int flag =1;
		
		String sql= "INSERT INTO board1 (seq, subject, writer, mail, password, content, hit, wip, wdate) VALUES (0, ?, ?, ?, ?, ?, 0, ?, NOW())";
		
		int result = jdbcT.update(
				sql,
		        to.getSubject(), to.getWriter(), to.getMail(), to.getPassword(), to.getContent(), to.getWip()
		        );
		
		if(result == 1 ) {
			flag = 0;
		} else if (result == 0) {
			flag = 1;
		}
		return flag;
	}
	
	//-----------------------------------------------------------------------------------------------------
	
	public BoardTO board_view(BoardTO to) {

		String sql="update board1 set hit=hit+1 where seq";

		int result = jdbcT.update(
				sql,
				to.getSeq() );
		
		String sql_v="select seq, subject, writer, mail, wip, wdate, hit, content from board1 where seq=?";
		
		to = jdbcT.queryForObject(
				sql_v,
				new BeanPropertyRowMapper<BoardTO>(BoardTO.class),
				to.getSeq() );
		
		return to;
		
		
	}
	//-----------------------------------------------------------------------------------------------------
	
	public BoardTO board_delete(BoardTO to) {
		
		String sql="select seq, subject, writer from board1 where seq=?";
		
		to = jdbcT.queryForObject(
				sql,
				new BeanPropertyRowMapper<BoardTO>(BoardTO.class),
				to.getSeq() );
		
		return to;
	
	}
	//-----------------------------------------------------------------------------------------------------
	
	public int delete_ok (BoardTO to) {
		
		int flag = 1;
		
		String sql = "delete from board1 where seq=? and password=?";
		
		int result = jdbcT.update(
				sql,
			    to.getSeq(), to.getPassword()
		        );
		
		if(result==1){
			flag=0;
		}else if(result==0){
			flag=1;
		}
		
		return flag;
	}
	//-----------------------------------------------------------------------------------------------------
	
	public BoardTO board_modify(BoardTO to) {
		
		String sql = "select seq, subject, writer, content, mail from board1 where seq=?";
		
		to = jdbcT.queryForObject(
				sql
				, new BeanPropertyRowMapper<BoardTO>(BoardTO.class),
				to.getSeq() );
		
		return to;
	
	}
	
	//-----------------------------------------------------------------------------------------------------
	
	public int modify_ok (BoardTO to) {
		
		int flag = 2;
		
		String sql = "UPDATE board1 SET writer=?, subject=?, content=?, mail=? WHERE seq=? AND password=?";
		
		int result = jdbcT.update(
				sql,
		        to.getWriter(), to.getSubject(), to.getContent(), to.getMail(), to.getSeq(), to.getPassword());

		if(result==1){
			flag=0;
		}else if(result==0){
			flag=1;
		}
		
		return flag;
	}
}

```
---

MyBatis Board
===
_설정_
1. config, model package 생성 
2. src/main/resources 에 mappers폴더 생성 board.xml을 그안에 생성

---

application.properties
===
```
# MariaDB
spring.datasource.driver-class-name=org.mariadb.jdbc.Driver
spring.datasource.url=jdbc:mariadb://localhost:3306/board
spring.datasource.username=board
spring.datasource.password=123456

# View Pages
spring.mvc.view.prefix=/WEB-INF/views/
spring.mvc.view.suffix=.jsp

```

board.xml
===
```
<?xml version="1.0" encoding="utf-8" ?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd" >
<mapper namespace="com.example.bootmybatisboard">
	<select id="list" resultType="com.example.model.BoardTO">
		select seq, subject, writer, date_format(wdate, '%Y-%m-%d') wdate, hit, datediff(now(), wdate) wgap
		from board1
		order by seq desc
	</select>
	
	<select id="view" parameterType="com.example.model.BoardTO" resultType="com.example.model.BoardTO">
		select seq, subject, writer, mail, wip, wdate, hit, content
		from board1
		where seq=#{seq}
	</select>
	
	<update id="view_hit" parameterType="com.example.model.BoardTO">
		update board1
		set hit=hit+1
		where seq=#{seq}
	</update>
	    
	<insert id="write_ok" parameterType="com.example.model.BoardTO">
		insert into board1
		values ( 0, #{subject}, #{writer}, #{mail}, #{password}, #{content}, 0, #{wip}, now() )
	</insert>
        
	<select id="modify" parameterType="com.example.model.BoardTO" resultType="com.example.model.BoardTO">
		select seq, subject, writer, mail, content
		from board1
		where seq=#{seq}
	</select>
    
	<update id="modify_ok" parameterType="com.example.model.BoardTO">
		update board1
		set subject=#{subject}, mail=#{mail}, content=#{content}
		where password=#{password} and seq=#{seq}
	</update >
    
	<select id="delete" parameterType="com.example.model.BoardTO" resultType="com.example.model.BoardTO">
		select seq, subject, writer
		from board1
		where seq=#{seq}
	</select>
    
	<delete id="delete_ok" parameterType="com.example.model.BoardTO">
		delete from board1
		where password=#{password} and seq=#{seq}
</delete>
</mapper>
```

DAO
===
```
package com.example.model;

import java.util.ArrayList;

import org.apache.ibatis.session.SqlSession;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Repository;

@Repository
public class BoardDAO {

	@Autowired
	private SqlSession sqlSession;
	
	public ArrayList<BoardTO> boardList() {
		ArrayList<BoardTO> lists = (ArrayList)sqlSession.selectList( "list" );
	
		return lists;
	}
	
	public int boardWriteOk(BoardTO to) {
		int flag = 1;
		
		int result = sqlSession.insert( "write_ok", to );
		
		if( result == 1 ) {
			flag = 0;
		}
       
		return flag;
	}
}

```

Controller
===
```
package com.example.controller;

import java.util.ArrayList;

import javax.servlet.http.HttpServletRequest;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Repository;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.ModelAndView;

import com.example.model.BoardDAO;
import com.example.model.BoardTO;

@RestController
public class BoardController {

	@Autowired
	private BoardDAO dao;
	
	@RequestMapping( "/" )
	public ModelAndView root(HttpServletRequest request) {
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName( "board_index1" );
		
		return modelAndView;
	}
	
	@RequestMapping( "/list.do" )
	public ModelAndView list(HttpServletRequest request) {
		
		ArrayList<BoardTO> lists = dao.boardList();
		
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName( "board_list1" );
		modelAndView.addObject( "lists", lists );
		
		return modelAndView;
	}
	
	@RequestMapping( "/write.do" )
	public ModelAndView write(HttpServletRequest request) {
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName( "board_write1" );
		return modelAndView;
	}
	
	@RequestMapping( "/write_ok.do" )
	public ModelAndView write_ok(HttpServletRequest request) {
		
		BoardTO to = new BoardTO();
		to.setSubject( request.getParameter( "subject" ) );
		to.setWriter( request.getParameter( "writer" ) );
		
		String mail = "";
		if( !request.getParameter( "mail1" ).equals("") && !request.getParameter( "mail2" ).equals("") ) {
			mail = request.getParameter( "mail1" ) + "@" + request.getParameter( "mail2" );	
		}
		to.setMail( mail );
		to.setPassword( request.getParameter( "password" ) );
		to.setContent( request.getParameter( "content" ) );
		to.setWip( request.getRemoteAddr() );
		
		int flag = dao.boardWriteOk( to );
		
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName( "board_write1_ok" );
		modelAndView.addObject( "flag", flag );
		
		return modelAndView;
	}
}

```
application.java
===
```java
package com.example.bootmybatisboard;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.ComponentScan;

@SpringBootApplication
@ComponentScan(basePackages = { "com.example.bootmybatisboard", "com.example.config", "com.example.controller", "com.example.model"} )
public class BootMyBatisBoardApplication {

	public static void main(String[] args) {
		SpringApplication.run(BootMyBatisBoardApplication.class, args);
	}

}

```
DataBaseConfiguration
===
_클래스패스 이름 매칭_
```java
package com.example.config;

import javax.sql.DataSource;

import org.apache.ibatis.session.SqlSessionFactory;
import org.mybatis.spring.SqlSessionFactoryBean;
import org.mybatis.spring.SqlSessionTemplate;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class DatabaseConfiguration {

	@Autowired
	private ApplicationContext applicationContext;
	
	@Bean
	public SqlSessionFactory sqlSessionFactory(DataSource dataSource) throws Exception {
		SqlSessionFactoryBean sqlSessionFactoryBean = new SqlSessionFactoryBean();
		sqlSessionFactoryBean.setDataSource( dataSource );
		sqlSessionFactoryBean.setMapperLocations( applicationContext.getResources( "classpath:/mappers/board.xml" ) );
		
		return sqlSessionFactoryBean.getObject();
	}

	@Bean
	public SqlSessionTemplate sqlSessionTemplate(SqlSessionFactory sqlSessionFactory) {
		return new SqlSessionTemplate( sqlSessionFactory );
	}
}


```
