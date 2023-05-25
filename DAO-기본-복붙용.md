__클래스명 매칭당연히 시켜주고__
```
import java.io.IOException;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;

import javax.naming.Context;
import javax.naming.InitialContext;
import javax.naming.NamingException;
import javax.sql.DataSource;


public class ZipcodeDAO {
	private DataSource dataSource;
	
	
	public ZipcodeDAO() {
		// TODO Auto-generated constructor stub
		try {
			Context initCtx = new InitialContext();
			Context envCtx = (Context) initCtx.lookup("java:comp/env");
			this.dataSource = (DataSource) envCtx.lookup("jdbc/mariadb3");
		} catch (NamingException e) {
			System.out.println("Error initializing DataSource: " + e.getMessage());
		}
	}
```

---

maven 에서 연결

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
		
		System.out.println("db연결 성공");
	}
```

---
```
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
```

---
mariadb dependecy 3.14
_dependecies안쪽으로 삽입_
```
<!-- https://mvnrepository.com/artifact/org.mariadb.jdbc/mariadb-java-client -->
<dependency>
<groupId>org.mariadb.jdbc</groupId>
<artifactId>mariadb-java-client</artifactId>
<version>3.1.4</version>
</dependency>
```