Spring Mail
===
_전제_

1. smtp.gmail.com에서 설정 다 해야함

2. project생성시 I/O에서 java mail sender선택 후 생성

3. web쓸거니까 apachetomcat세팅 및 올바른 경로에 파일생성

application.java
===
_base packing_ ->
```java
@ComponentScan( basePackages = {"com.example.bootmail", "com.example.controller"}) 

잘 걸자.
```

application.properties
===
_simple이랑 html포함해서 보내는 mime이랑 둘다 있음_
_username과 password는 내껄롣 대체_
```
#View pages
spring.mvc.view.prefix=/WEB-INF/views/
spring.mvc.view.suffix=.jsp

#Java Mail
spring.mail.properties.mail.smtp.starttls.enable=true
spring.mail.properties.mail.smtp.transfer.protocol=smtp
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.properties.mail.smtp.auth=true
spring.mail.username=jjong7632@gmail.com
spring.mail.password=nplvmprustnvxwcw
```
Controller
===
```java
package com.example.controller;

import java.io.UnsupportedEncodingException;
import java.util.Date;

import javax.mail.MessagingException;
import javax.mail.internet.InternetAddress;
import javax.mail.internet.MimeMessage;
import javax.mail.internet.MimeMessage.RecipientType;
import javax.servlet.http.HttpServletRequest;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.mail.SimpleMailMessage;
import org.springframework.mail.javamail.JavaMailSender;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.ModelAndView;

@RestController
public class Controller {

	@Autowired
	private JavaMailSender mailSender;
	
	@RequestMapping("/")
	public ModelAndView root(HttpServletRequest request) {
		
		ModelAndView mav = new ModelAndView();
		
		mav.setViewName("index");
		return mav;
		
	}
	
	@RequestMapping("/mail.do")
	public ModelAndView mail(HttpServletRequest request) {

		ModelAndView mav = new ModelAndView();
		
		mav.setViewName("mail");
		return mav;
		
	}
	
	@RequestMapping("/mail_ok.do")
	public ModelAndView mail_ok(HttpServletRequest request) {
		
		System.out.println(" 자바 메일 샌더 -> " + mailSender);
		
		String toEmail = "jjong7632@gmail.com";
		String toName = "ONYOURLEFT <table border='1'><tr><td>hihihihihhihihihhih</td></tr></table>";
		String subject = "!Warning!";
		String content = "<h1>IamHacker</h1>";
		
		//simple
		//this.mailSend(toEmail, toName, subject, content);
		
		//html포함mime
		this.mailSend2(toEmail, toName, subject, content);
		
		ModelAndView mav = new ModelAndView();
		
		mav.setViewName("mail_ok");
		return mav;
	}
	
	public void mailSend(String toEmail, String toName, String subject, String content) {
		
		
		//html  태그 반영 안됨. 간단하게만 보내짐
		
		SimpleMailMessage simpleMailMessage = new SimpleMailMessage();
		
		simpleMailMessage.setTo( toEmail );
		simpleMailMessage.setSubject( subject );
		simpleMailMessage.setText(content);
		simpleMailMessage.setSentDate( new Date() );
		
		mailSender.send( simpleMailMessage );
		
		System.out.println( " 전송 완료 ");
	}
	
	public void mailSend2(String toEmail, String toName, String subject, String content) {
		
		MimeMessage mime = mailSender.createMimeMessage();
		
		try {
			
			mime.addRecipient(
					RecipientType.TO, new InternetAddress( toEmail, toName, "utf-8")
					);
			
			mime.setSubject(subject, "utf-8");
			mime.setText( content, "utf-8", "html");
			mime.setSentDate( new Date() );
			
			mailSender.send(mime);
			
			System.out.println( " 전송 완료2 ");
			
		} catch (UnsupportedEncodingException e) {
			// TODO Auto-generated catch block
			System.out.println( " 에러 -> " + e.getMessage());
		} catch (MessagingException e) {
			// TODO Auto-generated catch block
			System.out.println( " 에러 -> " + e.getMessage());
		} 
		
	}
}


```

mail.jsp
===
```JSP
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
	mail <br> <br> <hr> <br> <br>
	
	<form action="mail_ok.do">
	메일 입력 =  <input type="text" name="mail" value="jjong7632@gmail.com"><br>
	이름 입력 =  <input type="text" name="name"><br>
	제목 입력 =  <input type="text" name="subject"><br>
	내용 입력 =  <input type="text" name="content"><br>
<input type="submit" value="입력">
	</form>
</body>
</html>
```

*데이터 웹에서 처리*
===
```java
	@RequestMapping("/mail_ok.do")
	public ModelAndView mail_ok(HttpServletRequest request) {
		
		System.out.println(" 자바 메일 샌더 -> " + mailSender);
		
		String toEmail = request.getParameter("mail");
		String toName = request.getParameter("name");
		String subject = request.getParameter("subject");
		String content = request.getParameter("content");
		
		//simple
		//this.mailSend(toEmail, toName, subject, content);
		
		//html포함mime
		this.mailSend2(toEmail, toName, subject, content);
		
		ModelAndView mav = new ModelAndView();
		
		mav.setViewName("mail_ok");
		return mav;
	}
```

---

BootUpload
===


UploadController
===
```java
package com.example.controller;

import java.io.File;
import java.io.IOException;

import javax.servlet.http.HttpServletRequest;

import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.multipart.MultipartFile;
import org.springframework.web.servlet.ModelAndView;

@RestController
public class UploadController {

	
	@RequestMapping("/")
	public ModelAndView root(HttpServletRequest request) {
		
		ModelAndView mav = new ModelAndView();
		
		mav.setViewName("index");
		return mav;
	}
	
	@RequestMapping("/form.do")
	public ModelAndView form(HttpServletRequest request) {
		
		ModelAndView mav = new ModelAndView();
		
		mav.setViewName("form");
		return mav;
	}
	
	@RequestMapping("/form_ok.do")
	public ModelAndView form_ok(MultipartFile upload) {

		try {
			System.out.println( " 업로드 파일 이름-> " + upload.getOriginalFilename());
			System.out.println( " 업로드 사이즈 -> " + upload.getSize());
			
			upload.transferTo(new File(upload.getOriginalFilename() ));
			
		} catch (IllegalStateException e) {
			// TODO Auto-generated catch block
			System.out.println(" 에러 -> " + e.getMessage());
		} catch (IOException e) {
			// TODO Auto-generated catch block
			System.out.println(" 에러 -> " + e.getMessage());
		}
		
		ModelAndView mav = new ModelAndView();
		mav.setViewName("form_ok");
		return mav;
	}
}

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
 파일 - <input type="file" name="upload">
 <input type="submit" value="업로드">
</form>

</body>
</html>
```
