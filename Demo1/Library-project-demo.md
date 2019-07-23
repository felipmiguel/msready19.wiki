# Library project creation with maven archetipe
In this demo a new simple library project is created using maven archetype.

You can use *Maven Projects* Explorer
Or you can execute the maven command directly
```bash
mvn archetype:generate -DarchetypeArtifactId="archetype-quickstart-jdk8" -DarchetypeGroupId="com.github.ngeor" -DgroupId="com.msready19.raist213" -DartifactId="reverser" -Dversion="1.0-SNAPSHOT" -Dpackage="com.msready19.raist213"
```
As a result it creates a *Hello World* application with a simple test.

![hello world app](images/archetype-sampleapp.png)
[[/Demo1/images/archetype-sampleapp.png|alt=hello world app]]

This application can be built by executing *package* maven goal.
```bash
mvn package
``` 
This command generated a jar file into ./target folder. It can be executed using java runtime with following command:
```bash
java -cp .\target\reverser-1.0-SNAPSHOT.jar com.msready19.raist213.App
```
![hello world](images/archetype-runapp.png)

For this sample I removed the useless generated classes and I added a new class SuperUtilities with a *doReverse* method. This method reverse a String.
```java
package com.msready19.raist213;

public class SuperUtilities {
    public String doReverse(String source) {
        int length = source.length();
        char[] tmpResult = new char[length];
        for (int i = 0; i < length; i++) {
            tmpResult[i] = source.charAt(length - i - 1);
        }
        return new String(tmpResult);
    }
}
```
With its corresponding test
```java
package com.msready19.raist213;

import static org.junit.Assert.assertEquals;

import org.junit.Test;

public class SuperUtilitiesTest {

    @Test
    public void doReverse() {
        String source = "abcde";
        String expected = "edcba";
        SuperUtilities r = new SuperUtilities();
        String actual = r.doReverse(source);
        assertEquals(expected, actual);
    }
}
```
You can execute the tests from:
- *Test Explorer*
![Test Explorer](images/test-explorer.png)
- From the code editor. ![Test code editor](images/test-code.png)
- From Maven. In maven the tests will be executed in the following standard goals:
  - test 
  - package, and all the goals that include package, such as deploy.
```bash
$ mvn package
[INFO] Nothing to compile - all classes are up to date
[INFO]
[INFO] --- maven-surefire-plugin:2.12.4:test (default-test) @ reverser ---
[INFO] Surefire report directory: C:\repos\msready19\live\reverser\target\surefire-reports

-------------------------------------------------------
 T E S T S
-------------------------------------------------------
Running com.msready19.raist213.SuperUtilitiesTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.07 sec

Results :

Tests run: 1, Failures: 0, Errors: 0, Skipped: 0

[INFO]
[INFO] --- maven-jar-plugin:2.4:jar (default-jar) @ reverser ---
[INFO] Building jar: C:\repos\msready19\live\reverser\target\reverser-1.0-SNAPSHOT.jar
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  4.178 s
[INFO] Finished at: 2019-07-23T11:24:18+02:00
[INFO] ------------------------------------------------------------------------
```