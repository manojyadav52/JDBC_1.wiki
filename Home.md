Welcome to the JDBC_1 wiki!

We have Created java JDBC Connectivity with Data base using MYSQL


package m.a.n;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.Statement;
public class Dfirst {
	
	static final String JDBC_Driver="com.mysql.jdbc.Driver";
	static final String DB_URL="jdbc:mysql://localhost/";
	
	static final String user="root";
	static final String pass="";
	

	public static void main(String[] args) throws ClassNotFoundException, SQLException {
		
		Connection conn=null;
	    Statement stmt=null;
	    
	    Class.forName(JDBC_Driver);
	    
	    System.out.println("connceting data base");
	    
	    conn=DriverManager.getConnection(DB_URL,user,pass);
	    System.out.println("creating data base");
	    
	    stmt=conn.createStatement();
	    
	    String sql="create database Emp";
	    stmt.execute(sql);
	    System.out.println("Data base has been created");
	    
	    

	}

}

