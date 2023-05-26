
_0525_

<span style="color: olive;">setter로 주입</span>

_property로 TO의setter들 값을 이름으로 지정하고 밸류로 값 부여_

```
<bean name="to" class="com.exam.spring02.BoardTO">
	<property name="seq" value="1"/>
	<property name="subject" value="제목1"/>
</bean>

<bean name="undefined" class="com.exam.spring02.undefined" scope="prototype"></bean>

</beans>

```
__App__
```
public class App2 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub

		

		GenericXmlApplicationContext ctx = new GenericXmlApplicationContext("classpath:com/exam/spring02/context.xml");
		
		BoardTO to = (BoardTO)ctx.getBean("to");
		System.out.println(to.getSeq());
		System.out.println(to.getSubject());
		
		to.setSeq(2);
		to.setSubject("제목2");
		System.out.println(to.getSeq());
		System.out.println(to.getSubject());
		
		ctx.close();
	}

}


```
__Setter를 건드리는 거임/BoardTO__
```
public class BoardTO {
	
	private int seq;

	private String subject;

	public int getSeq() {
		return seq;
	}

	public void setSeq(int seq) {
		System.out.println("setSeq호출");
		this.seq = seq;
	}

	public String getSubject() {
		return subject;
	}

	public void setSubject(String subject) {
		System.out.println("setSubject호출");
		this.subject = subject;
	}

}

```
_context_ 에서 to객체화 안시키고 클래스 안에다가 바로 to 가져다 쓰는 법

```
<bean name="writeAction2" class="com.exam.spring02.WriteAction" scope="prototype">
	<constructor-arg>
		<bean class="com.exam.spring02.BoardTO" scope="prototype">
			<property name="seq" value="2"/>
			<property name="subject" value="제목2"/>
		</bean>
	</constructor-arg>
</bean>

```

__context__ / property name / ref
```
<bean name="to" class="com.exam.spring02.BoardTO">
	<property name="seq" value="1"/>
	<property name="subject" value="제목1"/>
</bean>

<bean id="listAction" class="com.exam.spring02.ListAction" scope="prototype">
	<constructor-arg>
		<ref bean="to"/>
	</constructor-arg>
</bean>

<bean id="listAction2" class="com.exam.spring02.ListAction" scope="prototype">
	<constructor-arg>
		<bean class="com.exam.spring02.BoardTO" scope="prototype">
			<property name="seq" value="2"/>
			<property name="subject" value="제목2"/>
		</bean>
	</constructor-arg>
</bean>
```

__xmlns:p 이름구역에 선언하고 가져다 쓰기__

```
<?xml version="1.0" encoding= "UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	<!-- 여기 -->
	xmlns:p="http://www.springframework.org/schema/p"
	<!-- 여기 -->
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.3.xsd">
	
	<bean id="to1" class="com.exam.spring03.BoardTO" scope="prototype">
		<property name="seq" value="1"/>
		<property name="subject" value="제목1"/>
	</bean>
</beans>
```

이름구역 설정 후 to 가져오기
```
<!--나머지코드>
xmlns:p="http://www.springframework.org/schema/p"
<!--나머지코드>
<bean id="to2" class="com.exam.spring03.BoardTO" p:seq="2" p:subject="제목2" scope="prototype"/>
```

__BoardListTO__ 

```
public class BoardListTO {
	
	private ArrayList<String> userLists;
	
	
	public ArrayList<String> getUserLists() {
		return userLists;
	}

	public void setUserLists(ArrayList<String> userLists) {
		this.userLists = userLists;
	}


	
	
	
}

```
__App1__ context없이 java문법으로 부르기.
```
public class App {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		ArrayList<String> userList = new ArrayList();
		
		userList.add("홍길동");
		userList.add("박문수");
		
		BoardListTO listTO = new BoardListTO();
		listTO.setUserLists(userList);
		
		for(String user : listTO.getUserLists()) {
			System.out.println(user);
		}
		
		
	}

}

```
__Context__ /arraylist데이터 불러올때
```
	<bean id="listTO" class="com.exam.spring04.BoardListTO">
		<property name="userLists">
			<list>
				<value>홍길동</value>
				<value>박문수</value>
			</list>
		</property>
		
	</bean>
```

__App2__

```
public class App2 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
			
		
		GenericXmlApplicationContext ctx
		= new GenericXmlApplicationContext("classpath:com/exam/spring04/context.xml");
		
		BoardListTO listTO = (BoardListTO)ctx.getBean("listTO");
		
		for(String user : listTO.getUserLists()) {
			System.out.println(user);
		}
		
		ctx.close();
		
	}

}

```

__BoardListTO 안에 BoardTO 를 arraylist로 객체화__

```
package com.exam.spring04;

import java.util.ArrayList;

public class BoardListTO {
	
	private ArrayList<String> userLists;
	
	private ArrayList<BoardTO> boardLists;
	
	
	public ArrayList<BoardTO> getBoardLists() {
		return boardLists;
	}

	public void setBoardLists(ArrayList<BoardTO> boardLists) {
		this.boardLists = boardLists;
	}

	public ArrayList<String> getUserLists() {
		return userLists;
	}

	public void setUserLists(ArrayList<String> userLists) {
		this.userLists = userLists;
	}

```
그에 맞춰서 __Context__
```
	<bean id="listTO" class="com.exam.spring04.BoardListTO">
		<property name="userLists">
			<list>
				<value>홍길동</value>
				<value>박문수</value>
			</list>
		</property>
		<property name="boardLists">
			<list>
				<bean class="com.exam.spring04.BoardTO" scope="prototype">
					<property name="seq" value="3" />
					<property name="subject" value="제목3" />
				</bean>
				<bean class="com.exam.spring04.BoardTO" scope="prototype">
					<property name="seq" value="4" />
					<property name="subject" value="제목4" />
				</bean>
			</list>
		</property>
	</bean>

```

__App3__
```
	public static void main(String[] args) {
		// TODO Auto-generated method stub
			
		
		GenericXmlApplicationContext ctx
		= new GenericXmlApplicationContext("classpath:com/exam/spring04/context.xml");
		
		BoardListTO listTO = (BoardListTO)ctx.getBean("listTO");
		
	
		for(String user : listTO.getUserLists()) {
			System.out.println(user);
		}
		
        <!-- 객체화된거 하나여서 거기서 가져오지만 스트링이 아니라 BoardTO형태를 맞춰야 함
         -->
		for(BoardTO to : listTO.getBoardLists()) {
			System.out.println(to.getSeq());
			System.out.println(to.getSubject());
		}
		
		ctx.close();
		
	}
```
__context__ 에서 bean id 직접줄때
```
<bean id="to1" class="com.exam.spring04.BoardTO" scope="prototype">
					<property name="seq" value="3" />
					<property name="subject" value="제목3" />
		</bean>
				
				
		<bean id="to2" class="com.exam.spring04.BoardTO" scope="prototype">
					<property name="seq" value="4" />
					<property name="subject" value="제목4" />
		</bean>
		
	<bean id="listTO2" class="com.exam.spring04.BoardListTO">
		<property name="userLists">
			<list>
				<value>홍길동</value>
				<value>박문수</value>
			</list>
		</property>
		<property name="boardLists">
			<list>
				<ref bean="to1"/>
				<ref bean="to2"/>
			</list>
		</property>
	</bean>
```

**BoardListTO** /  __HashMap사용__ /db  연결
```
package com.exam.spring04;

import java.util.ArrayList;
import java.util.HashMap;

public class BoardListTO {

	
	private HashMap<String, String> userMaps;
	
	private HashMap<String, BoardTO> boardMaps;

	public HashMap<String, String> getUserMaps() {
		return userMaps;
	}

	public void setUserMaps(HashMap<String, String> userMaps) {
		this.userMaps = userMaps;
	}

	public HashMap<String, BoardTO> getBoardMaps() {
		return boardMaps;
	}

	public void setBoardMaps(HashMap<String, BoardTO> boardMaps) {
		this.boardMaps = boardMaps;
	}

}

```
**HashMap 꺼내오는 App / To데이터까지**
```
	public class App6 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
			
		
		GenericXmlApplicationContext ctx
		= new GenericXmlApplicationContext("classpath:com/exam/spring04/context.xml");
		
		
		BoardListTO mapTO = (BoardListTO)ctx.getBean("mapTO");

		for ( String value : mapTO.getUserMaps().values() ) {
			System.out.println(value);
		}
		
		for ( BoardTO to : mapTO.getBoardMaps().values() ) {
			System.out.println(to.getSeq());
			System.out.println(to.getSubject());
		}
		
		ctx.close();
		
	}



```

**context HashMap**
```
<bean id="mapTO" class="com.exam.spring04.BoardListTO">
		<property name="userMaps">
			<map>
				<entry key="key1">
					<value>홍길동동</value>
				</entry>
				<entry key="key2">
					<value>박문수수</value>
				</entry>
			</map>
		</property>
	    <property name="boardMaps">
        <map>
            <entry key="key3">
                <bean class="com.exam.spring04.BoardTO">
                    <property name="seq" value="1" />
                    <property name="subject" value="제목1" />
				 </bean>
            </entry>
            <entry key="key4">
                <bean class="com.exam.spring04.BoardTO">
                    <property name="seq" value="2" />
                    <property name="subject" value="제목2" />
                  
                </bean>
            </entry>
        </map>
    </property>
	</bean>
```
**Properties**
```
public class App2 {
	public static void main(String[] args) {

		
		GenericXmlApplicationContext ctx 
		= new GenericXmlApplicationContext("classpath:com/exam/spring05/context.xml");
	
		BoardProperties configTO = (BoardProperties)ctx.getBean("configTO");
		
		Properties newConfigs = configTO.getConfigs();
		
		configTO.setConfigs(newConfigs);
		
		System.out.println(newConfigs.getProperty("server"));
		System.out.println(newConfigs.getProperty("connectionTime"));
		ctx.close();
		
	}

```

**PropertiesTO**
```
public class BoardProperties {
	
	public Properties getConfigs() {
		return configs;
	}

	public void setConfigs(Properties configs) {
		this.configs = configs;
	}

	private Properties configs;

}
```
**Context**properties
```
<bean id="configTO" class="com.exam.spring05.BoardProperties">
		<property name="configs">
			<props>
				<prop key="server">192.168.0.1</prop>
				<prop key="connectionTime">5000</prop>
			</props>
		</property>
	
	</bean>

```
---
**ex03/DB연결**

_#maven repository에서 dependancy로 mariadb 가져오기_

__BoardDAO__
```
public class BoardDAO {
	
	private Connection conn;
	
	public BoardDAO() {
		// TODO Auto-generated constructor stub
		
		String url = "jdbc:mariadb://localhost:3306/board";
		String user = "root";
		String password ="123456";
		
		try {
			Class.forName("org.mariadb.jdbc.Driver");
			this.conn = DriverManager.getConnection(url, user, password);
			
		
		} catch (ClassNotFoundException e) {
			// TODO Auto-generated catch block
			System.out.println("에러1 " + e.getMessage());
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			System.out.println("에러1 " + e.getMessage());
		}
		
		//System.out.println("db연결 성공");
	}
	
	
	public ArrayList<String> boardList() {
		
		ArrayList<String>lists = new ArrayList();
		
		PreparedStatement pstmt = null;
		ResultSet rs = null;

		
		try {

			String sql = "select * from board1 limit 0,5";
			pstmt = conn.prepareStatement(sql);
			
			rs = pstmt.executeQuery();
			
			while (rs.next()) {
				String data = String.format("%s [%s] %s", 
						rs.getString("seq"), rs.getString("writer"), rs.getString("subject"));
				
				lists.add(data);
			}
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}finally {
			if(rs!=null) try {rs.close();} catch(SQLException e) {}
			if(pstmt!=null) try {pstmt.close();} catch(SQLException e) {}
			if(conn!=null) try {conn.close();} catch(SQLException e) {}
			
		}
		
		return lists;
		
	}
	

}
```
__Action__
```
public interface Action {
	void execute();
	//HttpRequest request, HttpResponse response
}

```
__listAction__
```
public class listAction implements Action {
	private BoardDAO dao;
	
	//-------------------------------------------------------------
	
	public listAction(BoardDAO dao) {
		// TODO Auto-generated constructor stub
		System.out.println("listAction 호출");
		this.dao = dao;
	}
	
//-------------------------------------------------------------	

	@Override
	public void execute() {
		// TODO Auto-generated method stub
		
		ArrayList<String> lists = dao.boardList();
		
		for(String data : lists) {
			System.out.println(data);
		}

	}

//-------------------------------------------------------------	
}

```
__App__
```
public class App2 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub

		
		GenericXmlApplicationContext ctx
		= new GenericXmlApplicationContext("classpath:com/exam/spring/context.xml");

		Action action = (Action)ctx.getBean("action");
		action.execute();
		
		ctx.close();
	}

}

```
__Context__
```

	<bean id="dao" class="com.exam.spring.model1.BoardDAO" scope="prototype"/>
	<bean id="action" class="com.exam.spring.model2.listAction">
		<constructor-arg ref="dao"/>
	</bean>
	
```
---
**Annotation**

__컨트롤 에프 annotation__

[노션 참고 패키지 위치](https://www.notion.so/e8d4a4c3978142ca8f2ccb286e0e9c66)

*App*
```
package com.exam.spring01;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;

import com.exam.spring01.model.Hello;
import com.exam.spring01.model.HelloBean1;
import com.exam.spring01.model.HelloBean2;
import com.exam.spring02.config.BeanConfig;

public class App {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		AnnotationConfigApplicationContext ctx
		= new AnnotationConfigApplicationContext(BeanConfig.class);
		
		HelloBean1 helloBean1 = (HelloBean1)ctx.getBean("helloBean1");
		helloBean1.sayHello("임금");
		
		HelloBean2 helloBean2 = (HelloBean2)ctx.getBean("helloBean2");
		helloBean2.sayHello("이도");

        //binconfig에서 이름 바꿔서
		HelloBean2 helloBean2 = (HelloBean2)ctx.getBean("helloBean");
		helloBean2.sayHello("이도");
		
		
		//다형성의 원리
		Hello hello = (Hello)ctx.getBean("helloBean1");
		hello.sayHello("왕");

        		Hello hello1 = (Hello)ctx.getBean("hello1");
		hello1.sayHello("왕1");
		
		Hello hello2 = (Hello)ctx.getBean("hello2");
		hello2.sayHello("왕2");

        ----------------

        //다형성의 원리//이렇게도 가능
		Hello hello = (Hello)ctx.getBean("helloBean1");
		hello.sayHello("왕");
		
		hello = (Hello)ctx.getBean("hello1");
		hello.sayHello("왕1");
		
		hello = (Hello)ctx.getBean("hello2");
		hello.sayHello("왕2");
		

		ctx.close();
	}

}
```
*Interface-Hello*
```
package com.exam.spring01.model;

public interface Hello {
	
	void sayHello(String name);

}
```
*BeanConfig*
```
@Configuration
public class BeanConfig {
	
	@Bean
	@Scope("prototype")
	public HelloBean1 helloBean1() {
	
		return new HelloBean1();
				
	}
    <!-- 이름 지정-- >
	@Bean( "helloBean" )
	@Scope("prototype")
	public HelloBean2 helloBean2() {
	
		return new HelloBean2();
				
	}
    <!--다형성 -->
    @Bean
	public Hello hello1() {
		
		return new HelloBean1();
	}
	
	@Bean
	public Hello hello2() {
		
		return new HelloBean2();
	}

}

```
*HelloBean1*
```
package com.exam.spring01.model;

public class HelloBean1 implements Hello {

	public HelloBean1() {
		// TODO Auto-generated constructor stub
		System.out.println("helloBean호출");
	}
	
	@Override
	public void sayHello(String name) {
		// TODO Auto-generated method stub
		System.out.println( name + "님 안녕하세요");
		
	}
}

```
*HelloBean2*
```
package com.exam.spring01.model;

public class HelloBean2 implements Hello {
	
	public HelloBean2() {
		// TODO Auto-generated constructor stub
		
		System.out.println("helloBean2 호출");
	}

	@Override
	public void sayHello(String name) {
		// TODO Auto-generated method stub
		System.out.println("Hello ~ " +  name);
	}

}

```

**Annotation** _TO_

BeanConfig
```
@Configuration
@Scope("prototype")
public class BeanConfig {
	
	@Bean
	public BoardTO boardTO() {
		return new BoardTO();
	}
	
	@Bean
	public WriteAction writeAction1() {
		
		
		return new WriteAction();
	}
	
	@Bean
	public WriteAction writeAction2() {
		return new WriteAction( boardTO());
	}

}
```

WriteAction
```
package com.exam.spring07;

public class WriteAction {
	private BoardTO to;
	
	public WriteAction() {
		// TODO Auto-generated constructor stub
	
		System.out.println("WirteAciton 호출");
		this.to = new BoardTO();

	}
	
	public WriteAction(BoardTO to) {
		// TODO Auto-generated constructor stub
	
		System.out.println("WirteAction(to) 호출");
		to.getName();
		to.getSeq();
		this.to = to;

	}
	
	
	public void execute() {
		System.out.println("execute 호출" + to);
	}
}

```
**setter주입/ 어노테이션**

_BeanConfig_
```
package com.exam.spring04.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Scope;

import com.exam.spring04.model.BoardTO;

@Configuration
@Scope("prototype")
public class BeanConfig {
	
	//setter주입
	@Bean
	public BoardTO boardTO() {
		BoardTO to = new BoardTO();
		to.setSeq(1);
		to.setSubject("제목1");
		
		return to;
	}
	
	

}

```
_BoardTO_
```
package com.exam.spring04.model;

public class BoardTO {
	
	private int seq;
	private String subject;
	
	public int getSeq() {
		return seq;
	}
	public void setSeq(int seq) {
		this.seq = seq;
	}
	public String getSubject() {
		return subject;
	}
	public void setSubject(String subject) {
		this.subject = subject;
	}
}

```
*App*

_*pacakage여러개일때 import시키고 패키지명 확인_
_이름 있다고 패키지 안나오면, 클래스 만들때 패키지에서 생성_
```
package com.exam.spring04;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;

import com.exam.spring04.config.BeanConfig;
import com.exam.spring04.model.BoardTO;

public class App {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		AnnotationConfigApplicationContext ctx
		= new AnnotationConfigApplicationContext(BeanConfig.class);
		
		BoardTO to = (BoardTO)ctx.getBean("boardTO");
	
		System.out.println(to.getSeq());
		System.out.println(to.getSubject());
		
		
		ctx.close();
	
	}

}
```

---

__0526__

**lifecycle** = 객체의 관리 흐름

_Interface_ 알아두어야 하는 것들
_노션에 있음_
[lifecycle검색]: https://www.notion.so/e8d4a4c3978142ca8f2ccb286e0e9c66

_Annotation_
_BeanConfig_ import시키기

**HelloBean1,2**
```
package com.exam.spring01.model;

public class HelloBean1 {
	
	
	public void sayHello(String name) {
		System.out.println( name + "님 안녕하세요");
	}
}

package com.exam.spring01.model;

public class HelloBean2 {

	
	public void sayHello(String name) {
		System.out.println("Hello " + name);
	}
}


```

**BeanConfig 1,2**
```
package com.exam.spring01.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import com.exam.spring01.model.HelloBean1;

@Configuration
public class BeanConfig1 {
	
	@Bean
	public HelloBean1 helloBean1() {
		return new HelloBean1();
	}
	

}


package com.exam.spring01.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import com.exam.spring01.model.HelloBean2;

@Configuration
public class BeanConfig2 {
	
	@Bean
	public HelloBean2 helloBean2() {
		return new HelloBean2();
	}

}


```

**BeanConfig import용**
```
package com.exam.spring01.config;

import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Import;

@Configuration
@Import( {BeanConfig1.class, BeanConfig2.class } )
public class BeanConfig {

	
}

```

**App** importing
```
package com.exam.spring01;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;

import com.exam.spring01.config.BeanConfig;
import com.exam.spring01.config.BeanConfig1;
import com.exam.spring01.config.BeanConfig2;
import com.exam.spring01.model.HelloBean1;
import com.exam.spring01.model.HelloBean2;

public class App {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		
		AnnotationConfigApplicationContext ctx
		= new AnnotationConfigApplicationContext(BeanConfig.class);
		
		HelloBean1 helloBean1 = (HelloBean1)ctx.getBean("helloBean1");
		helloBean1.sayHello("왕");
		
		HelloBean2 helloBean2 = (HelloBean2)ctx.getBean("helloBean2");
		helloBean2.sayHello("이름");
		
		
		ctx.close();

	}

}

```
_여기까지가 DI 의존성 주입._
---

