fileupload
===



COS dependancy 가져오기
===
_servlets.com 이라고 되어있는거_

pom.xml에 추가
```xml
		<!-- https://mvnrepository.com/artifact/servlets.com/cos -->
	<dependency>
    	<groupId>servlets.com</groupId>
    	<artifactId>cos</artifactId>
    	<version>05Nov2002</version>
	</dependency>


```
form.jsp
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

<form action="form_ok.do" method="post" enctype="multipart/form-data">

	파일 : <input type="file" name = "upload" /> <br><br>
	<input type="submit" value="파일전송">
	
</form>

</body>
</html>
```

__upload path는 upload폴더 properties들어가서 location따오면 됨 -> 백슬래시 2개 슬래시1개로 처리해주는게 보편적__

_결과 확인 할때 upload 리프레시 하기._

Controller
===
```java
package controller;

import java.io.IOException;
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

import com.oreilly.servlet.MultipartRequest;
import com.oreilly.servlet.multipart.DefaultFileRenamePolicy;

import model1.BoardDAO;
import model1.BoardTO;


@Controller
public class ConfigController {

		
		///--------------------------------------------------------
		
		@RequestMapping("/form.do")
		public ModelAndView form(HttpServletRequest request, HttpServletResponse response, Model model) {
			ModelAndView mav = new ModelAndView();
			
			mav.setViewName("form");
			
			//mav.addObject("lists", lists);
			return mav;		
		}
		///--------------------------------------------------------
	
		
		@RequestMapping("/form_ok.do")
		public ModelAndView formOk(HttpServletRequest request, HttpServletResponse response, Model model) {
			ModelAndView mav = new ModelAndView();
			
			String uploadPath = "C:/java/Spring-workspace/Fileupload/src/main/webapp/upload";
			int maxFileSize = 1024 * 1024 * 2;
			String encType = "utf-8";
			
			MultipartRequest multi = null;
			
			try {
				
				 multi = new MultipartRequest(request, uploadPath, maxFileSize, encType, new DefaultFileRenamePolicy());
				 
				 System.out.println(multi.getOriginalFileName("upload"));
				 System.out.println(multi.getFilesystemName("upload"));
				 
			} catch (IOException e) {
				// TODO Auto-generated catch block
				System.out.println(" 에러 " + e.getMessage() );
			} 
			
			mav.setViewName("form_ok");
			
			//mav.addObject("lists", lists);
			return mav;		
		}
		

	
}

```
---

*0601*

---
File Upload


_Apache common fileupload(Spring)_

(url)[https://commons.apache.org/proper/commons-fileupload/]

---

(api, default설정확인)[https://m.blog.naver.com/javaking75/140203390797]

---

**dependancy**

_fileupload_

(dependancy)[https://mvnrepository.com/artifact/commons-fileupload/commons-fileupload]

_io_

(dependancy)[https://mvnrepository.com/artifact/commons-io/commons-io/2.8.0]


---

pom.xml
```xml
	
	<!-- https://mvnrepository.com/artifact/commons-fileupload/commons-fileupload -->
	<dependency>
   		 <groupId>commons-fileupload</groupId>
   		 <artifactId>commons-fileupload</artifactId>
    	<version>1.4</version>
	</dependency>
	
	<!-- https://mvnrepository.com/artifact/commons-io/commons-io -->
	<dependency>
    	<groupId>commons-io</groupId>
    	<artifactId>commons-io</artifactId>
    	<version>2.8.0</version>
	</dependency>
```

servlet-context
===
_환경설정 추가_
(default값들은 위에, _default설정 들어가서 가져오기_)
```xml
		<!-- fileupload 환경설정 -->
	<bean id="multipartResolver" class="org.springframework.web.multipart.commons.CommonsMultipartResolver">
		<property name="defaultEncoding" value="utf-8"/>
		<property name="maxUploadSize" value="2000000"/>
	</bean>

```


form.jsp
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

<form action="form_ok.do" method="post" enctype="multipart/form-data">

	파일 : <input type="file" name = "upload" /> <br><br>
	<input type="submit" value="파일전송">
	
</form>

</body>
</html>
```


ConfigController
===
```java
package controller;

import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.IOException;
import java.sql.SQLException;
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
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.multipart.MultipartFile;
import org.springframework.web.servlet.ModelAndView;

import com.oreilly.servlet.MultipartRequest;
import com.oreilly.servlet.multipart.DefaultFileRenamePolicy;

import model1.BoardDAO;
import model1.BoardTO;


@Controller
public class ConfigController {

		
		///--------------------------------------------------------

		@RequestMapping("/form.do")
		public ModelAndView form(HttpServletRequest request, HttpServletResponse response, Model model) {
			ModelAndView mav = new ModelAndView();
			
			mav.setViewName("form");
			
			//mav.addObject("lists", lists);
			return mav;		
		}
		///--------------------------------------------------------
	
		//post 방식만 받음.
		@RequestMapping("/form_ok.do")
		public ModelAndView formOk(@RequestParam("upload") MultipartFile multipartFile) {
			
			ModelAndView mav = new ModelAndView();
			
			String uploadPath = "C:/java/Spring-workspace/Fileupload/src/main/webapp/upload";
			
			//확인구문
//			System.out.println( " 파일명1 : " + multipartFile.getName() );
//			System.out.println( " 파일명2 : " + multipartFile.getOriginalFilename() );
//			System.out.println( " 파일명3 : " + multipartFile.getSize() );
			//----------------
			
			FileOutputStream fos = null;
			
			try {
				
				fos = new FileOutputStream( uploadPath + "/" + multipartFile.getOriginalFilename() );
				fos.write( multipartFile.getBytes() );
				
			} catch (FileNotFoundException e) {
				// TODO Auto-generated catch block
				System.out.println("에러 " + e.getMessage());
				
			} catch (IOException e) {
				// TODO Auto-generated catch block
				System.out.println("에러 " + e.getMessage());
				
			} finally {
				if(fos!=null) try {fos.close();} catch(IOException e) {}
			}
			
			mav.setViewName("form_ok");
			
			//mav.addObject("lists", lists);
			return mav;		
		}
		

	
}

```

_변수명과 경로이름이 같다면 생략가능 ex)upload_

_parameter이름이랑 매칭되면 됨,파리미터 내장_

===
```java
	
		//post 방식만 받음.
		@RequestMapping("/form_ok2.do")
		public ModelAndView formOk2(MultipartFile upload, String data) {
			
			ModelAndView mav = new ModelAndView();

			//확인구문
			System.out.println( " 파일명1 : " + upload.getName() );
			System.out.println( " 파일명2 : " + upload.getOriginalFilename() );
			System.out.println( " 파일명3 : " + upload.getSize() );

			System.out.println( " 데이터명 : " + data );
			//----------------

			mav.setViewName("form_ok");
			
			//mav.addObject("lists", lists);
			return mav;		
		}
```

===
```
```

===
```
```



