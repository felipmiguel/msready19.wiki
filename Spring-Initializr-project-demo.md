# App Creation using Spring Initializer
Spring Initializer allows to create a maven project that uses Spring Boot. This kind of projects are intented to work as microservices and doesn't require a Java Application Container. For this reason this kind of projects are packaged as JAR files.

To create Spring project:
1. Select command "Spring Initializr: Create Maven project"
![spring palette](images/palette-spring.png)
2. Specify project language ![spring language](./images/spring-language.png). Select Java
3. Input Group Id, in our sample *com.msready19.raist213*. ![spring groupId](./images/spring-groupid.png)
4. Input artifact id, in our case *demoseapp*. ![spring artifactId](./images/spring-artifactid.png)
5. Select destination folder
6. Select the libraries you want to reference. In this sample spring-boot-starter-web has been used. It adds the necessary references to easily create Rest APIs.

As a result it creates a basic Maven project with the basic structure and references in pom.xml file.
It creates an entry point class that can be used to start the application.
```java
package com.msready19.raist213.demoseapp;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

	public static void main(String[] args) {
		SpringApplication.run(DemoApplication.class, args);
	}
}
```

This application will discover all components using Spring framework mechanisms, such as class and method decorator and will setup the app for us.
Following Spring Boot approach it is possible to create a new Rest API just by create a class with @RestController decorator.
```java
package com.msready19.raist213.demoseapp;

import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class SampleApi {

    @RequestMapping(path = "/echo", method = RequestMethod.POST)
    String echo(@RequestBody String source) {
        return "Spring echo: " + source;
    }

    @RequestMapping(path= "/", method = RequestMethod.GET)
    String hello(){
        return "Hello Ready!";
    }
}
```
This demo is not intented to go deep into Spring framework, but I'll describe what is this code.
- This class creates a controller just by adding @RestController decorator
- The method echo is available thru a new endpoint '/echo using HTTP method POST, and it expect to retrieve a content in the HTTP request body.
- The method hello is available thru a new endpoint '/' using HTTP method GET.

## Debug
VSCode allows to run and debug this web application embedded in the environment.
![spring debug](./images/spring-debug.png)
What it does behind the scenes is launching an embedded Tomcat Server to debug the application.

## Test
Spring also allows to create integration tests that run an embedded Tomcat server to execute the tests. For that is necessary to decorate the test class with *@RunWith* and *@SpringBootTest* attributes.
For that purpose a test class has been created:
```java
package com.msready19.raist213.demoseapp;

import static org.junit.Assert.assertEquals;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.web.client.TestRestTemplate;
import org.springframework.boot.web.server.LocalServerPort;
import org.springframework.http.HttpEntity;
import org.springframework.http.HttpMethod;
import org.springframework.http.ResponseEntity;
import org.springframework.test.context.junit4.SpringRunner;

@RunWith(SpringRunner.class)
@SpringBootTest(classes = DemoApplication.class, webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
public class DemoApplicationTests {

	@LocalServerPort
	private int port;

	private String createURLWithPort(String uri) {
		return "http://localhost:" + port + uri;
	}

	TestRestTemplate restTemplate = new TestRestTemplate();

	@Test
	public void contextLoads() {
	}

	@Test
	public void testEcho() {
		String source = "Hello from ready!";
		HttpEntity<String> entity = new HttpEntity<String>(source);
		ResponseEntity<String> response = restTemplate.exchange(createURLWithPort("/echo"), HttpMethod.POST, entity,
				String.class);

		String expected = "Spring echo: " + source;

		assertEquals(expected, response.getBody());
	}

	@Test
	public void testHello() {
		ResponseEntity<String> response = restTemplate.exchange(createURLWithPort("/"), HttpMethod.GET, null,
				String.class);

		String expected = "Hello Ready!";

		assertEquals(expected, response.getBody());
	}
}

```
As usual those test can be executed into a Maven goal or the Test Explorer.