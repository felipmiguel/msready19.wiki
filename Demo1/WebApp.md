# Web Application using WAR packaging
This web application has been created using a blank Maven archetype and adding the following dependencies in pom.xml file
```xml
<dependencies>
    <dependency>
      <groupId>org.jboss.resteasy</groupId>
      <artifactId>resteasy-jaxrs</artifactId>
      <version>3.8.0.Final</version>
    </dependency>
    <dependency>
      <groupId>org.jboss.resteasy</groupId>
      <artifactId>resteasy-jaxb-provider</artifactId>
      <version>3.8.0.Final</version>
    </dependency>
    <dependency>
      <groupId>org.jboss.resteasy</groupId>
      <artifactId>resteasy-servlet-initializer</artifactId>
      <version>3.8.0.Final</version>
    </dependency>
...
</dependencies>
```
Resteasy libraries allow to create Rest API libraries using Java Enterprise Edition JAX-RS definition.

Note also the this application is packaged as a WAR file. Later I'll show how to deploy to an application server such as Tomcat.

The steps to create the web application:
1. Create a class to be exposed as a Rest API. This class exposes the methods by decorating with attributes.
```java
package com.msready19.raist213;

import javax.ws.rs.FormParam;
import javax.ws.rs.POST;
import javax.ws.rs.Path;
import javax.ws.rs.Produces;

@Path("/tools")
public class ToolsService {
    
    public ToolsService() {
    }

    @POST
    @Path("echo")
    @Produces("text/plain")
    public String echo(@FormParam("source") String source) {
        return source;
    }
}
```
2. Create a class that extends from *Application* class (javax.ws.rs.core.Application). In Application class override the methods *getClasses* and *getSingletons* to provide the components that will be available for CDI (Dependency Injection)
```java
package com.msready19.raist213;

import java.util.HashSet;
import java.util.Set;

import javax.ws.rs.ApplicationPath;
import javax.ws.rs.core.Application;

@ApplicationPath("/api")
public class DemoApp extends Application {
    private Set<Object> singletons = new HashSet<Object>();
    private Set<Class<?>> classes = new HashSet<Class<?>>();

    public DemoApp() {
        singletons.add(new ToolsService());        
    }

    @Override
    public Set<Class<?>> getClasses() {
        return classes;
    }

    @Override
    public Set<Object> getSingletons() {
        return singletons;
    }
}
```
3. Configure resteasy servlet in main/webapp/WEB-INF/web.xml file
```xml
<!DOCTYPE web-app PUBLIC
 "-//Sun Microsystems, Inc.//DTD Web Application 2.3//EN"
 "http://java.sun.com/dtd/web-app_2_3.dtd" >

<web-app>
  <display-name>Archetype Created Web Application</display-name>
  <context-param>
        <param-name>resteasy.servlet.mapping.prefix</param-name>
        <param-value>/api</param-value>
    </context-param>

    <servlet>
        <servlet-name>Resteasy</servlet-name>
        <servlet-class>org.jboss.resteasy.plugins.server.servlet.HttpServlet30Dispatcher</servlet-class>
        <init-param>
            <param-name>javax.ws.rs.Application</param-name>
            <param-value>com.msready19.raist213.DemoApp</param-value>
        </init-param>
    </servlet>

    <servlet-mapping>
        <servlet-name>Resteasy</servlet-name>
        <url-pattern>/api/*</url-pattern>
    </servlet-mapping>
    
    <welcome-file-list>
		<welcome-file>index.jsp</welcome-file>
	</welcome-file-list>
</web-app>
```
4. For clarity, it has been created a demo page, *index.jsp*, that calls the Rest API just created.

## Deploy application
In this section the webapp created will be deployed to a Tomcat server locally.
First of all it is necessary to prepare the application to be deployed. This can be done with Maven goal *package*.
```bash
mvn package
```
That creates a .war file in ./target folder. 
Usually application servers allow to deploy the applications thru a web interface, or more easily in a predefined folder.
Tomcat allows to deploy war apps by just copying the war file into [tomcat installation path]/webapps.

## Debug the application
Usually Application servers like Tomcat or Web Logic can be launched in debugging mode with a special port open. That means that IDEs can attach to that port to debug the applications.
The port and protocol can be configued using environment variables. And Tomcat is started in debug mode by adding jpda parameter.
The easiest way to configure all settings is by modifying the startup.bat/startup.sh file.
```bash
set JPDA_ADDRESS=8000
set JPDA_TRANSPORT=dt_socket
call "%EXECUTABLE%" jpda start %CMD_LINE_ARGS%
```
Now it is necessary to configure VSCode to debug attaching to that port. This can be done by configuring launch.js file. This file is located under .vscode folder (./vscode/launch.js).
```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "type": "java",
            "name": "Attach Tomcat",
            "request": "attach",
            "hostName": "localhost",
            "port": 8000
        },
    ]
}
```
Then will appear as option in the debug view. ![Debug vscode](./images/debug-vscode.png)
