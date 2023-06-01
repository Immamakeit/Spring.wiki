
ConfigController로 Data 받기.
===

_ConfigController에 바로 DAO호출도 가능_
*return타입 잘 매칭*
```java
package config;

import org.springframework.context.annotation.Configuration;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.servlet.ModelAndView;

@Controller
public class ConfigController4 {
	
	@RequestMapping("/form.do")
	public ModelAndView handleReqeust() {
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName("form");
	
		return modelAndView;
	}
	
	@RequestMapping( value="/form_ok.do", method=RequestMethod.GET )
	public ModelAndView form_ok_get() {
		
		System.out.println("form_ok_get() 호출");
		
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName("form_ok");
	
		return modelAndView;
	}
	
	@RequestMapping( value="/form_ok.do", method=RequestMethod.POST )
	public ModelAndView form_ok_post() {
		
		System.out.println("form_ok_post() 호출");
		
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName("form_ok");
	
		return modelAndView;
	}

}
```
+ _다른방식_

@GetMapping, @PostMapping
===

```java
package config;

import org.springframework.context.annotation.Configuration;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.servlet.ModelAndView;

@Controller
public class ConfigController4 {
	
	@RequestMapping("/form.do")
	public ModelAndView handleReqeust() {
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName("form");
	
		return modelAndView;
	}
	
	@GetMapping("/form_ok.do")
	//@RequestMapping( value="/form_ok.do", method=RequestMethod.GET )
	public ModelAndView form_ok_get() {
		
		System.out.println("form_ok_get() 호출");
		
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName("form_ok");
	
		return modelAndView;
	}
	
	@PostMapping("/form_ok.do")
	//@RequestMapping( value="/form_ok.do", method=RequestMethod.POST )
	public ModelAndView form_ok_post() {
		
		System.out.println("form_ok_post() 호출");
		
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName("form_ok");
	
		return modelAndView;
	}

}
```

**"보통 위에처럼 나눠쓰는경우보다 합쳐서 쓰는 경우가 보통."**

양쪽 합쳐서 씀 | 인자 가져오기.(request, response)
===
_쓰지 않는 인자는 생략가능_
```java
	@RequestMapping( value="/form_ok.do")
	public ModelAndView form_ok(HttpServletRequest request, HttpServletResponse response) {
		
		System.out.println("\n" + "form_ok() 호출" + request.getParameter("data") + "\n");
		
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName("form_ok");
	
		return modelAndView;
	}
```
request아니고, 지정인자(String data)
===
_결과 == same;_
```java
	@RequestMapping( value="/form_ok.do")
	public ModelAndView form_ok(String data) {
		
		System.out.println("\n" + "form_ok() 호출" + data + "\n");
		
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName("form_ok");
	
		return modelAndView;
	}
```
가장 복잡한 케이스 , 데이터 받는 처리와 주는 처리를 변수명을 다르게 하기
===
```java
	@RequestMapping( value="/form_ok.do")
	public ModelAndView form_ok(@RequestParam("data1") String pdata1) {
		
		//System.out.println("\n" + "form_ok() 호출" + data1 + "\n");
		System.out.println("\n" + "form_ok() 호출" + pdata1 + "\n");
		
		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName("form_ok");
	
		return modelAndView;
	}
```

_위에 예시를 통해 알 수 있듯이_

**"데이터 받는 형태가 상당히 자유로움."**

전통적인 데이터 넘기는 형태
===
_ConfigController4_
```java
	
	@RequestMapping( value="/form_ok.do")
	public String form_ok(HttpServletRequest request) {


		request.setAttribute("data1", request.getParameter("data1"));
	
		return "form_ok";
	}
```
ModelAndView 로뿌리기
===

```java
	@RequestMapping( value="/form_ok.do")
	public ModelAndView form_ok(HttpServletRequest request) {

		ModelAndView modelAndView = new ModelAndView();
		modelAndView.setViewName("form_ok");
		modelAndView.addObject("data1", request.getParameter("data1"));
	
		return modelAndView;
	}
```

Model 객체 이용
===
```java
	@RequestMapping( value="/form_ok.do")
	public String form_ok(HttpServletRequest request, Model model) {

		model.addAttribute("data1", request.getParameter("data1") );
		return "form_ok";
	}
```

_(공통)_
_받는 form_ok.jsp_
```html
데이터1 : <%= (String)request.getAttribute("data1")%>

```