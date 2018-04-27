Index.jsp
<%
	String serverName = "missing";
	try{
		Context context = new InitialContext();
		serverName = (String) context.lookup("java:/comp/env/serverName");
	}catch(Exception e){
		e.printStackTrace();
	}
%>

/********************************************************************************/
web.xml[of project]
<web-app>	
	...
	...
	...
	<resource-env-ref>
		<resource-env-ref-name>serverName</resource-env-ref-name>
		<resource-env-ref-type>java.lang.String</resource-env-ref-type>
	</resource-env-ref>
</web-app>	
/********************************************************************************/
Server.xml[of tomcat]

  <GlobalNamingResources>
    
    ....
	...
    
    <Environment name = "serverName_localhost" value="http://parkash:8080" type="java.lang.String" overriden="false"/>
    
  </GlobalNamingResources>
  
  <Host>
	...
	...
	...
	  <Context docBase="TestProject" path="/TestProject" reloadable="true" source="org.eclipse.jst.jee.server:TestProject">
			<ResourceLink name = "serverName" global = "serverName_localhost" type="java.lang.String" />
	  </Context>
  </Host>

https://connect.boundlessgeo.com/docs/suite/enterprise/latest/geoserver/tutorials/tomcat-jndi/tomcat-jndi.html
https://www.journaldev.com/2513/tomcat-datasource-jndi-example-java