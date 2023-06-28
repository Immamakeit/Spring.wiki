Spring with Mybatis
===

---
_설정 변경mybatis_
===

**Mybatis maven depandancy**

[마이바티스 depandancy](https://mvnrepository.com/search?q=mybatis)

__mybatis는 최신버전으로 해도 무관, mybatis spring은 2.0.7정도가 안정성이 높음__

1. _가져올때 인터넷 개판이면 실패할때도 있음_
2. _깨진 디펜던시는 지우고 새로고침한 상태로 이클립스 종료_
3. _인터넷 상태로 인해 깨져서 들어오면 m2폴더 들어가서 라이브러리 통째로 다지우고 이클립스 리로드_

---

dependancy추가사항 (mariadb, lomobk,jdbc,mybatis, mybatis Spring)
===
```xml
	<!-- https://mvnrepository.com/artifact/org.mybatis/mybatis -->
<dependency>
    <groupId>org.mybatis</groupId>
    <artifactId>mybatis</artifactId>
    <version>3.5.13</version>
</dependency>

	
	<!-- https://mvnrepository.com/artifact/org.mybatis/mybatis-spring -->
<dependency>
    <groupId>org.mybatis</groupId>
    <artifactId>mybatis-spring</artifactId>
    <version>2.0.7</version>
</dependency>

```

root-context.xml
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
	
	<!--  myBatis Config 파일하고 유사. -->
	<bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
		<property name="dataSource" ref="dataSource"/>
		<property name="mapperLocations" value="classpath:mappers.xml"/>
	</bean>
	
	<bean id="sqlSession" class="org.mybatis.spring.SqlSessionTemplate">
		<constructor-arg ref="sqlSessionFactory"/>
	</bean>
	
	<!-- 
	<bean id="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate">
		<constructor-arg ref="dataSource"/>
	</bean>
	 -->
</beans>
```


servlet-context
===
_설정 변경mybatis_
```xml
<?xml version="1.0" encoding= "UTF-8"?>
<beans:beans xmlns="http://www.springframework.org/schema/mvc"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:beans="http://www.springframework.org/schema/beans"
	xmlns:context="http://www.springframework.org/schema/context"
	xsi:schemaLocation=
	"http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc-4.3.xsd
	http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.3.xsd
	http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-4.3.xsd"
	>
	<!-- 
	<resources mapping="/resources/**" location="/resources/" />
	 -->

	<context:component-scan base-package="controller"/>
	<context:component-scan base-package="model1"/>
	
	<beans:bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
		<beans:property name="prefix" value="/WEB-INF/views/"/>
		<beans:property name="suffix" value=".jsp"/>
	</beans:bean>
	
</beans:beans>
```

mapper.xml
===
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="mybatis">
	
</mapper>
```

My batis | Annotation
===

root-context
===
```xml
<?xml version="1.0" encoding= "UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:context="http://www.springframework.org/schema/context"
	xmlns:mybatis="http://mybatis.org/schema/mybatis-spring"
	xsi:schemaLocation=
	"http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.3.xsd
	http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-4.3.xsd
	http://mybatis.org/schema/mybatis-spring
	http://mybatis.org/schema/mybatis-spring.xsd"
	>
	<bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">
		<property name="driverClassName" value="org.mariadb.jdbc.Driver"/>
		<property name="url" value="jdbc:mariadb://localhost:3306/sample"/>
		<property name="username" value="root"/>
		<property name="password" value="123456"/>
	</bean>
	
	<bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
		<property name="dataSource" ref="dataSource" />
	</bean>
	
	<mybatis:scan base-package="mapper"/>
</beans>
```

_mapper_ 패키지 생성

SqlMapperInterface < interface 생성>
===
```java
package mapper;

import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Select;

@Mapper
public interface SqlMapperInter {
	
	@Select("select now() as now")
	public abstract String selectNow();

}

```

ConfigController
===
```java
package controller;

import java.util.ArrayList;
import java.util.List;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.sql.DataSource;

import org.apache.ibatis.session.SqlSession;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jdbc.core.BeanPropertyRowMapper;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.servlet.ModelAndView;

import mapper.SqlMapperInter;
import model1.BoardDAO;
import model1.BoardTO;
import model1.ZipcodeDAO;
import model1.ZipcodeTO;

@Controller
public class ConfigController {
	
		@Autowired
		private SqlMapperInter mapper;
	
		///--------------------------------------------------------
		
		@RequestMapping("/jdbc1.do")
		public ModelAndView jdbc1() {
			
			System.out.println("jdbc1() 호출 : " + mapper);
			
			ModelAndView mav = new ModelAndView();
			
			String result = mapper.selectNow();
			System.out.println(" 결과 -> " + result);
			mav.setViewName("jdbc1");
			
			
			
			return mav;		
		}
		///--------------------------------------------------------
	
}

```
root-context에서 mapper package 찾는 거 빼고 싶을때
===

ConfigController( @MapperScan() )
===
```java
package controller;

import java.util.ArrayList;
import java.util.List;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.sql.DataSource;

import org.apache.ibatis.session.SqlSession;
import org.mybatis.spring.annotation.MapperScan;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jdbc.core.BeanPropertyRowMapper;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.servlet.ModelAndView;

import mapper.SqlMapperInter;
import model1.BoardDAO;
import model1.BoardTO;
import model1.ZipcodeDAO;
import model1.ZipcodeTO;

@Controller
@MapperScan( "mapper" )
public class ConfigController {
	
		@Autowired
		private SqlMapperInter mapper;
	
		///--------------------------------------------------------
		
		@RequestMapping("/jdbc1.do")
		public ModelAndView jdbc1() {
			
			System.out.println("jdbc1() 호출 : " + mapper);
			
			ModelAndView mav = new ModelAndView();
			
			String result = mapper.selectNow();
			System.out.println(" 결과 -> " + result);
			mav.setViewName("jdbc1");
			
			
			
			return mav;		
		}
		///--------------------------------------------------------
		
	
		

	
}


```
DAO로 분리 (@repository)
===

DAO
===
```java
package model1;

import org.mybatis.spring.annotation.MapperScan;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Repository;

import mapper.SqlMapperInter;

@Repository
@MapperScan("mapper")
public class jdbcDAO {
	
	@Autowired
	private SqlMapperInter mapper;

	
//	public String jdbc1() {
//		
//		String result = mapper.selectNow();
//		System.out.println("jdbc1() 호출 : " + mapper);
//		
//		
//		return result;
//	}
//	
	
	public String selectNow() {
		
		return mapper.selectNow();
	}
	
	

}

```

ConfigController
===
```java
package controller;

import java.util.ArrayList;
import java.util.List;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.sql.DataSource;

import org.apache.ibatis.session.SqlSession;
import org.mybatis.spring.annotation.MapperScan;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jdbc.core.BeanPropertyRowMapper;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.servlet.ModelAndView;

import mapper.SqlMapperInter;
import model1.BoardDAO;
import model1.BoardTO;
import model1.ZipcodeDAO;
import model1.ZipcodeTO;
import model1.jdbcDAO;

@Controller
public class ConfigController {
	
		@Autowired
		private jdbcDAO dao;
	
		///--------------------------------------------------------
		
		@RequestMapping("/jdbc1.do")
		public ModelAndView jdbc1() {
			
			String result = dao.selectNow();
			
			ModelAndView mav = new ModelAndView();

			System.out.println(" 결과 -> " + result);
			mav.setViewName("jdbc1");
			
			
			
			return mav;		
		}
		///--------------------------------------------------------
		
	
		

	
}

```

SqlMapperInterface(query 작성)
===
```java
package mapper;

import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Select;

@Mapper
public interface SqlMapperInter {
	
	@Select("select now() as now")
	public abstract String selectNow();

}

```

사원이름 검색
===

DAO
===
```java
package model1;

import java.util.List;
import java.util.Map;

import org.mybatis.spring.annotation.MapperScan;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Repository;

import mapper.SqlMapperInter;

@Repository
@MapperScan("mapper")
public class jdbcDAO {
	
	@Autowired
	private SqlMapperInter mapper;

	
//	public String jdbc1() {
//		
//		String result = mapper.selectNow();
//		System.out.println("jdbc1() 호출 : " + mapper);
//		
//		
//		return result;
//	}
//	
	
	public String selectNow() {
		
		return mapper.selectNow();
	}
	
	public List<Map<String, Object>> selectEmp(String data) {
		
	    return mapper.selectEmp(data);
	}


}

```
SqlMapperInterface
===
```java
package mapper;

import java.util.ArrayList;
import java.util.List;
import java.util.Map;

import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Param;
import org.apache.ibatis.annotations.Select;

@Mapper
public interface SqlMapperInter {
	
	@Select("select now() as now")
	public abstract String selectNow();
	
	@Select("SELECT empno, ename, job, mgr, hiredate, sal, comm, deptno "
	        + "FROM emp "
	        + "WHERE ename LIKE #{data}")
	public abstract List<Map<String, Object>> selectEmp(@Param("data") String data);


}


```

ConfigController
===
```java
package controller;

import java.util.ArrayList;
import java.util.List;
import java.util.Map;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.sql.DataSource;

import org.apache.ibatis.session.SqlSession;
import org.mybatis.spring.annotation.MapperScan;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jdbc.core.BeanPropertyRowMapper;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.servlet.ModelAndView;

import mapper.SqlMapperInter;
import model1.BoardDAO;
import model1.BoardTO;
import model1.ZipcodeDAO;
import model1.ZipcodeTO;
import model1.jdbcDAO;

@Controller
public class ConfigController {
	
		@Autowired
		private jdbcDAO dao;
	
		///--------------------------------------------------------
		
		@RequestMapping("/jdbc1.do")
		public ModelAndView jdbc1() {
			
			String result = dao.selectNow();
			
			ModelAndView mav = new ModelAndView();

			System.out.println(" 결과 -> " + result);
			mav.setViewName("jdbc1");
			
			return mav;		
		}
		///--------------------------------------------------------
		
		@RequestMapping("/jdbc2.do")
		public ModelAndView jdbc2(@RequestParam("data") String data) {
		    data = data + "%";
		    List<Map<String, Object>> result = dao.selectEmp(data);
		    ModelAndView mav = new ModelAndView();
		    mav.setViewName("jdbc2");
		    mav.addObject("data", result);
		    return mav;
		}

		

	
}

```