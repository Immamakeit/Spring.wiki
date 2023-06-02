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