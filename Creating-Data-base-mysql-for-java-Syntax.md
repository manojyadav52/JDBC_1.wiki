WE are Creating Jdbc Concept of mysql database  and properly we need to mysql query 



package m.a.n;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.Statement;
public class Dfirst {
	
	static final String JDBC_Driver="com.mysql.jdbc.Driver";
	static final String DB_URL="jdbc:mysql://localhost/Emp";
	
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
	    
	    String sql="create Table emp_table"+
	                "( ID INTEGER not null,"+
	    		     "firstName varchar(100),"+
	                  "lastName varchar(100),"+
	    		       "age integer,"+
	    		       "primary key (id))";
	    stmt.execute(sql);
	    System.out.println("Table base has been created");
	    
	    

	}

}
