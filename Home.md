To insert the data into h2 database using spring mvc :

Step 1:
	Set up the environment and add hibernate dependency in pom.xml 

POM.XML
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.musichub</groupId>
  <artifactId>MyProject</artifactId>
  <packaging>war</packaging>
  <version>0.0.1-SNAPSHOT</version>
  <name>MyProject Maven Webapp</name>
  <url>http://maven.apache.org</url>
  


  <properties>
<spring.version>4.0.1.RELEASE</spring.version>
<dbh2.version>1.4.187</dbh2.version>
</properties>
<dependencies>
 
<dependency>
<groupId>junit</groupId>
<artifactId>junit</artifactId>
<version>3.8.1</version>
<scope>test</scope>
</dependency>
 
<dependency>
   <groupId>javax.servlet</groupId>
   <artifactId>javax.servlet-api</artifactId>
   <version>3.0.1</version>
   <scope>provided</scope>
</dependency>
 
<dependency>
   <groupId>commons-dbcp</groupId>
   <artifactId>commons-dbcp</artifactId>
   <version>1.2.2</version>
</dependency>
 
<dependency>
<groupId>com.google.code.gson</groupId>
<artifactId>gson</artifactId>
<version>1.7.1</version>
</dependency>
 
<!-- Spring dependencies -->
<dependency>
<groupId>org.springframework</groupId>
<artifactId>spring-core</artifactId>
<version>${spring.version}</version>
</dependency>
 
<dependency>
<groupId>org.springframework</groupId>
<artifactId>spring-web</artifactId>
<version>${spring.version}</version>
</dependency>
 
<dependency>
<groupId>org.springframework</groupId>
<artifactId>spring-webmvc</artifactId>
<version>${spring.version}</version>
</dependency>
 
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-orm</artifactId>
    <version>4.0.1.RELEASE</version>
</dependency>

<dependency>
<groupId>org.hibernate</groupId>
<artifactId>hibernate-core</artifactId>
<version>4.0.1.Final</version>
</dependency>

<dependency>
<groupId>org.hibernate</groupId>
<artifactId>hibernate-entitymanager</artifactId>
<version>4.0.1.Final</version>
</dependency>

<dependency>
<groupId>org.hibernate.javax.persistence</groupId>
<artifactId>hibernate-jpa-2.0-api</artifactId>
<version>1.0.1.Final</version>
</dependency>



<dependency>
<groupId>com.h2database</groupId>
<artifactId>h2</artifactId>
<version>${dbh2.version}</version>
</dependency>


 
 <dependency>
<groupId>javax.servlet</groupId>
<artifactId>jstl</artifactId>
<version>1.2</version>
</dependency>
  </dependencies>
  <build>
    <finalName>MyProject</finalName>
  </build>
</project>


Step 2:
Create a ApplicationContext.xml
		Here we will specify the datasource driver name user name pwd etc and will add session factory
<?xml version="1.0" encoding="UTF-8"?>
<beans:beans xmlns="http://www.springframework.org/schema/mvc"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:beans="http://www.springframework.org/schema/beans"
    xmlns:context="http://www.springframework.org/schema/context"
    xmlns:tx="http://www.springframework.org/schema/tx"
    xsi:schemaLocation="http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc.xsd
        http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx-4.0.xsd">
    <beans:bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">
        <beans:property name="driverClassName" value="org.h2.Driver" />
        <beans:property name="url" value="jdbc:h2:tcp://localhost/~/test" />
        <beans:property name="username" value="sa" />
        <beans:property name="password" value="" />
    </beans:bean>
<context:component-scan base-package="com.musichub"/>
 <beans:bean id="sessionFactory"  class="org.springframework.orm.hibernate4.LocalSessionFactoryBean">
        <beans:property name="dataSource" ref="dataSource" />               
        <beans:property name="hibernateProperties">
            <beans:props>
                <beans:prop key="hibernate.dialect">org.hibernate.dialect.H2Dialect</beans:prop>
                <beans:prop key="hibernate.show_sql">true</beans:prop>
                <beans:prop key="hibernate.hbm2ddl.auto">update</beans:prop>               
            </beans:props>
        </beans:property>        
       <beans:property name="packagesToScan">
           <beans:list><beans:value>com.musichub</beans:value></beans:list>       
        </beans:property> 
    </beans:bean>
   <beans:bean id="transactionManager" class="org.springframework.orm.hibernate4.HibernateTransactionManager">
        <beans:property name="sessionFactory" ref="sessionFactory" />
    </beans:bean>
</beans:beans>
Step 3:
	Register the application context.xml in web.xml
<web-app>
  <display-name>Archetype Created Web Application</display-name>
  
  <servlet>
		<servlet-name>dispatcher</servlet-name>
		<servlet-class>
			org.springframework.web.servlet.DispatcherServlet
		</servlet-class>
		<load-on-startup>1</load-on-startup>
	</servlet>
 
	<servlet-mapping>
		<servlet-name>dispatcher</servlet-name>
		<url-pattern>/</url-pattern>
	</servlet-mapping>
 
	<context-param>
		<param-name>contextConfigLocation</param-name>
		<param-value>/WEB-INF/dispatcher-servlet.xml</param-value>
		<param-value>/WEB-INF/applicationcontext.xml</param-value>
	</context-param>
 
<listener>
   <listener-class>
      org.springframework.web.context.ContextLoaderListener
   </listener-class>
</listener>



</web-app>

Dispatcher Servlet.xml:
	Add mvc and transaction annotation and specify the package where we want to scan for model classes and controller
<beans xmlns="http://www.springframework.org/schema/beans"
xmlns:context="http://www.springframework.org/schema/context"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:mvc="http://www.springframework.org/schema/mvc"
xmlns:tx="http://www.springframework.org/schema/tx"
xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.0.xsd http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc.xsd
http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-3.0.xsd http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx-4.0.xsd">

<bean id="us" class="com.musichub.dao.UserService"/>
<bean id="up" class="com.musichub.dao.UserImpl"/>
<context:component-scan base-package="com.musichub"/> 
<mvc:annotation-driven/>
<tx:annotation-driven/>
<mvc:resources mapping="/resources/**" location="/resources/"/>
<mvc:default-servlet-handler/>
 
<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
	<property name="prefix">
		<value>/WEB-INF/views/</value>
	</property>
	<property name="suffix">
		<value>.jsp</value>
	</property>
</bean>
</beans>

Index.jsp:	
Used Spring Form Because It automatically binds with model class

<%@ page language="java" contentType="text/html; charset=ISO-8859-1"
    pageEncoding="ISO-8859-1"%>
     <%@taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
 <%@taglib uri="http://www.springframework.org/tags/form" prefix="form" %>
    
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">
<title>Insert title here</title>
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.0/jquery.min.js"></script>
 


  
   <link href="<c:url value="/resources/bootstrap-3.3.6-dist/css/bootstrap.min.css"/>" rel="stylesheet">
    <script src="<c:url value="/resources/bootstrap-3.3.6/js/bootstrap.min.js" />"></script>

</head>
<body>
<form:form commandName="user" cssClass="form-horizontal" action="Register" method="POST">

<div class="form-group">
<label for="name" class="col-sm-2 control-label" > Name:</label>
<div class="col-sm-10">
<form:input path="name" cssClass="form-control"/>

</div>
 
</div>
<div class="form-group">
<label for="name" class="col-sm-2 control-label"> Password:</label>
<div class="col-sm-10">
<form:password path="password" cssClass="form-control"/>

</div>

</div>

<div class="form-group">
<label for="number" class="col-sm-2 control-label"> Number:</label>
<div class="col-sm-10">
<form:input path="number" cssClass="form-control"/>

</div>

</div>
<div class="form-group">
<div class="col-sm-2">
<input type="submit" value="save" class="btn btn-primary"/>

</div>
<div class="col-sm-2">
<input type="submit" value="Update" class="btn btn-primary"/>

</div>


</div>

</form:form>


</body>
</html>

In Controller (HomeController)
@Controller
public class HomeController {
	@Autowired
private UserService us;//use the bean which we created in dispatcher servlet.xml
	public HomeController() {
		// TODO Auto-generated constructor stub
	}
	
@RequestMapping("/")
public String index()
{
	return "index";
}


@ModelAttribute("user")//This refers to command name which we gave 
public User2 create()
{
System.out.println("inside modelattribute");
return new User2();//creating a model object
}
@RequestMapping(value="/Register",method=RequestMethod.POST)
public String Register(@ModelAttribute("user") User2 user)
{
	
us.save1(user);//calls service method

return "Register";
}


}

Model:
User2.java
package com.musichub.model;

import java.io.Serializable;

import javax.persistence.Entity;
import javax.persistence.Id;
@Entity
public class User2 implements Serializable  {
	@Id
private String name;
	private String password,number;
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
	public String getPassword() {
		return password;
	}
	public void setPassword(String password) {
		this.password = password;
	}
	public String getNumber() {
		return number;
	}
	public void setNumber(String number) {
		this.number = number;
	}

}

Dao :
Interface:
package com.musichub.dao;

import com.musichub.model.User2;

public interface UserInter {
public void save1(User2 u);
}


UserImpl.java
package com.musichub.dao;

import org.hibernate.Session;
import org.hibernate.SessionFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Repository;

import com.musichub.model.User2;

//import com.musichub.model.User1;

@Repository
public class UserImpl implements UserInter {
	  @Autowired
      private SessionFactory sf;
    

	@Override
	public void save1(User2 u) {
		// TODO Auto-generated method stub
		System.out.println("In save");
		Session s=sf.getCurrentSession();
		System.out.println("After current");
		s.save(u);
		
		s.flush();
	}
	
	
	
}


UserService.java

package com.musichub.dao;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

//import com.musichub.model.User1;
import com.musichub.model.User2;

@Service     
@Transactional
public class UserService {
@Autowired
private UserImpl up;
public void save1(User2 u) {
	up.save1(u);
}
}

Flow:
 

For Update and delete:
Follow the same steps but add a method for update and delete instead of save()
s.update();
s.delete();
and call this in controller through service bean

