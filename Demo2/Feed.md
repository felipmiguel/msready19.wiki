# Using Azure DevOps private feeds
Azure DevOps allows Java developers to use private artifact repositories using different dependency managers, such as NuGet, Maven, Gradle or NPM.
In this exercise the [reverser library][reverser] component created in first demo will be published in the created feed and used in the [web application][webapp].

The summarized steps to achieve it are:
1. Create the Feed.
2. Modify the [library][reverser] and [webapp][webapp] pom.xml files to use the new created feed.
3. Modify maven goals to execute ***deploy*** instead of *package*.
   1. In Azure DevOps build will need to configure maven authentication parameter.
   2. In developer workstations will be necessary to configure the credentials in .m2/settings.xml file
4. Modify [webapp][webapp] to include the library as a dependency.

Now the detailed steps.

## Create a new Feed in Azure DevOps
Go to *Artifacts* in Azure DevOps and click *New Feed*.
[[/Demo2/images/feed-new.png]]
Configure the name, the visibility and the usage of public sources as you need.
[[/Demo2/images/feed-newparams.png]]

## Modify pom.xml to use the new Feed source
From the Feed page in Azure DevOps click *Connect to feed* to get the instructions to configure your pom.xml file
[[/Demo2/images/feed-connect.png]]

Go to maven section and then copy the xml snippet in the clipboard as it will be used to configure the pom.xml files.
[[/Demo2/images/feed-connect-pomsel.png]]

Open [library][reverser] pom.xml file and create *repositories* and *distributionManagement* elements if they don't exist yet.
```xml
...
<project xmlns="http://maven.apache.org/POM/4.0.0" 
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    <modelVersion>4.0.0</modelVersion>
    ...
<dependencies>
...
</dependencies>
    <repositories>
        <repository>
            <id>dev-azure-com-msblox-03-ready19livedemo</id>
            <url>https://pkgs.dev.azure.com/msblox-03/_packaging/ready19livedemo/maven/v1</url>
            <releases>
                <enabled>true</enabled>
            </releases>
            <snapshots>
                <enabled>true</enabled>
            </snapshots>
        </repository>
    </repositories>
    <distributionManagement>
        <repository>
            <id>dev-azure-com-msblox-03-ready19livedemo</id>
            <url>https://pkgs.dev.azure.com/msblox-03/_packaging/ready19livedemo/maven/v1</url>
            <releases>
                <enabled>true</enabled>
            </releases>
            <snapshots>
                <enabled>true</enabled>
            </snapshots>
        </repository>
    </distributionManagement>
    <build>
    ...
    </build>
...
</project>
```

At this point if you try to build the project in your local environment you will get a non authorized error when accessing to the repository. 

To fix it in your local environment it is necessary to generate the credentials for Maven and configure maven settings file. 
[[/Demo2/images/feed-connect-credentials.png]]
The global settings file is located by default at *UserHome*/.m2/settings.xml. 
[[/Demo2/images/feed-mavensettings.png]]
In that file it is necessary to set the credentials to access to the feed.
```XML
<settings xmlns="http://maven.apache.org/SETTINGS/1.1.0" 
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.1.0 http://maven.apache.org/xsd/settings-1.1.0.xsd">
    <localRepository/>
    <interactiveMode/>
    <usePluginRegistry/>
    <offline/>

    <servers>
        <server>
            <id>dev-azure-com-msblox-03-ready19livedemo</id>
            <username>ready19livedemo</username>
            <!-- Treat this auth token like a password. Do not share it with anyone, including Microsoft support. -->
            <!-- The generated token expires on or before 10/10/2019 -->
            <password>SUPERSECRET</password>
        </server>

    </servers>
</settings>
```
Now it should work in the local developer workstation. To configure Azure DevOps builds see next section.

## Configure Azure DevOps builds to use new Feed
The Azure DevOps builds show configure the Maven tasks that use the feed to be authenticate to the feed, that can be done just settings the parameter **mavenAuthenticateFeed** to true.
The [library][reverser] build should use **deploy** goal instead of *package*. So the maven task should look like this now:
```yml
- task: Maven@3
  name: 'testutilities'
  displayName: 'Build superutilities'  
  inputs:    
    mavenPomFile: 'reverser/pom.xml'
    mavenOptions: '-Xmx3072m'
    mavenAuthenticateFeed: true
    javaHomeOption: 'JDKVersion'
    jdkVersionOption: '1.8'
    jdkArchitectureOption: 'x64'
    publishJUnitResults: false
    testResultsFiles: '**/surefire-reports/TEST-*.xml'
    goals: 'deploy'
    codeCoverageToolOption: JaCoCo
    checkStyleRunAnalysis: true
    findBugsRunAnalysis: true
    pmdRunAnalysis: true
```
And the [webapp][webapp] build should look like this:
[[/Demo2/images/feed-build-auth.png]]

Everytime the [library build][reverser] is executed it is published the new version in the private Feed.
[[/Demo2/images/feed-build-publish.png]]

## Using the private Feed
To use the new published library it is necessary to include the dependency in the project that consumes it.
The first step is to use the Feed as described in this [page](#modify-pomxml-to-use-the-new-feed-source) and then include the reference to the package.
```xml
<dependency>
    <groupId>com.msready19.raist213</groupId>
    <artifactId>reverser</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
```
Now it is possible to use the referenced libraries in the code. To exemply the usage the RestController has been modified.

```java
package com.msready19.raist213;

import javax.ws.rs.FormParam;
import javax.ws.rs.POST;
import javax.ws.rs.Path;
import javax.ws.rs.Produces;

@Path("/tools")
public class ToolsService {

    private SuperUtilities _tools;

    
    public ToolsService(SuperUtilities tools) {
        _tools = tools;
    }

 ...
    @POST
    @Path("reverse")
    @Produces("text/plain")
    public String reverse(@FormParam("source") String source) {
        return _tools.doReverse(source);
    }

}
```

[reverser]: https://github.com/felipmiguel/msready19/wiki/Library-project-demo
[webapp]: https://github.com/felipmiguel/msready19/wiki/WebApp