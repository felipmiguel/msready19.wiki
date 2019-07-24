# Release Pipeline to deploy Java web apps to Azure
In this it will be shown how to deploy the Java web apps created in the previous demo ([Java EE][webapp], [Java SE][webseapp]) using the results of the [Build Pipeline][buildclassic] previously created.
In this demo:
* The web application based on [Java EE][webapp] will be deployed to a Tomcat container in Azure App Services and also to Wildfly, a Java EE container. Then the [Java EE][webapp] will be deployed twice.
* The web application based in [Java SE/Spring framework][webseapp] will be deployed as a Java SE application in Azure App Services.

## Release Pipeline
### Prerequistes
- **Azure App Services**. To simplify this guideline the Azure App Services should be created previously. They can be created automatically in a Release Pipeline by using an ARM template. As mentioned it is intended to keep this guideline as simple as possible.
The App Services should look like this:
[[/Demo2/images/azure-appservices.png]]
- **Azure subscription connection**. To be able to deploy to an Azure Subscription it is necessary to configure a connection in Azure DevOps. That can be done in *Project Settings/Pipelines/Service Connections*.
  [[/Demo2/images/settings-pipeline-connection.png]]
  It is necessary to create a new service connection of type *Azure Resource Manager*.


### Pipeline definition
The Release pipeline definition will take the results of the builds created using [the Classic Editor][buildclassic] to deploy 3 web applications:
- Tomcat. This Azure App Service will contain the results of build that uses [WAR packaging][buildwar].
- Wildfly. This Azure App Service will contain the results of build that uses [WAR packaging][buildwar].
- Java SE. This Azure App Service will contain the results of build that uses [JAR packaging][buildjar].

The resulting pipeline will contain 2 Artifact sources ([WAR][buildwar] and [JAR][buildjar]) and 3 stages to deploy to Tomcat, Wildfly and Java SE.

To create a Release pipeline that uses the build results follow these steps:
1. Go to Pipelines/Releases
2. Create New Pipeline
3. Select *Deploy a Java app to Azure App Service* template.
   [[/Demo2/images/release-template.png]]
4. Modify the name of the stage to "Deploy Tomcat" (Optional)
5. Add the source Artifacts
   1. Select *Build* as source type and the [WAR build][buildwar] as *Source (build pipeline)*.
   [[/Demo2/images/release-addartifact2.png]]
   2. Configure *Continuous deployment trigger*
   [[/Demo2/images/release-cd.png]]
   3. Add another artifact, select *Build* as source tipe and [JAR build][buildjar] as *Source (build pipeline)*. Configure *Continuous deployment trigger*.
6. Configure the "Deploy Tomcat" stage tasks:
   1. Configure the Azure subscription. Select the one configured as indicated in the [prerequistes](#prerequistes).
   2. Select the App Type. In this example *Web App on Linux*.
   3. Select *App service name", in this stage the app service where it is required deploy Tomcat. In this case raist213tomcat.
   [[/Demo2/images/release-stage-main.png]]
   4. Configure "Deploy War to Azure App Service" task.
      1. Select the war package file from the source artifacts
      [[/Demo2/images/release-deploywarpackage.png]]
      2. Select *Runtime Stack*. In this stage select **Tomcat 9.0 (TOMCAT|9.0-jre8)**
      3. In the *Application and Configuration Settings* section set the following parameter in the *App Settings*: *-JAVA_OPTS "-Dserver.port=80"*. This setting indicates to the Java Runtime the port where it should listen for requests, even if the application is protected using SSL.
      [[/Demo2/images/release-deploywartask.png]]
   5. (Optional) If anything else is done it will deploy the web application in an azure website in this way: https://appservicename.azurewebsites.net/warfilename/, then in this sample https://raist213tomcat.azurewebsites.net/demowebapp. If you prefer to deploy without the *warfilename* part it is necessary to deploy a war file named *ROOT.war*. This can be done by creating an additional task before the "Deploy War to Azure App Service" task, that executes a PowerShell to rename or copy the war file to ROOT.war
   [[/Demo2/images/release-powershellcpwar.png]]
7. Configure the "Deploy Wildlfy" stage tasks:
   1. Configure the Azure subscription. Select the one configured as indicated in the [prerequistes](#prerequistes).
   2. Select the App Type. In this example *Web App on Linux*.
   3. Select *App service name", in this stage the app service where it is required deploy Wildfly. raist213wildfly.
   [[/Demo2/images/release-stage-mainwildfly.png]]
   4. Configure "Deploy War to Azure App Service" task.
      1. Select the war package file from the source artifacts
      [[/Demo2/images/release-deploywarpackage.png]]
      2. Select *Runtime Stack*. In this stage select **WildFly 14 - Preview (WILDFLY|14-jre8)**
      3. In the *Application and Configuration Settings* section set the following parameter in the *App Settings*: *-JAVA_OPTS "-Dserver.port=80"*. This setting indicates to the Java Runtime the port where it should listen for requests, even if the application is protected using SSL.
      [[/Demo2/images/release-deploywartaskwildfly.png]]
   5. (Optional) If anything else is done it will deploy the web application in an azure website in this way: https://appservicename.azurewebsites.net/warfilename/, then in this sample https://raist213wildfly.azurewebsites.net/demowebapp. If you prefer to deploy without the *warfilename* part it is necessary to deploy a war file named *ROOT.war*. This can be done by creating an additional task before the "Deploy War to Azure App Service" task, that executes a PowerShell to rename or copy the war file to ROOT.war
   [[/Demo2/images/release-powershellcpwar.png]]
8. Configure "Deploy Java SE" stage tasks:
   1. Configure the Azure subscription. Select the one configured as indicated in the [prerequistes](#prerequistes).
   2. Select the App Type. In this example *Web App on Linux*.
   3. Select *App service name", in this stage the app service where it is required deploy Wildfly. raist213javase.
   [[/Demo2/images/release-stage-mainjavase.png]]
   4. Configure "Deploy Jar to Azure App Service" task. Enable this task and disable/delete "Deploy War to Azure App Service".
      1. Select the jar package file from the source artifacts
      2. Select *Runtime Stack*. In this stage select **Java SE (JAVA|8-jre8)**
      3. In the *Application and Configuration Settings* section set the following parameter in the *App Settings*: *-JAVA_OPTS "-Dserver.port=80"*. This setting indicates to the Java Runtime the port where it should listen for requests, even if the application is protected using SSL.
      [[/Demo2/images/release-deployjarpackage.png]]
   5. (Optional) If anything else is done it will deploy the web application in an azure website in this way: https://appservicename.azurewebsites.net/warfilename/, then in this sample https://raist213wildfly.azurewebsites.net/demowebapp. If you prefer to deploy without the *warfilename* part it is necessary to deploy a war file named *ROOT.war*. This can be done by creating an additional task before the "Deploy War to Azure App Service" task, that executes a PowerShell to rename or copy the war file to ROOT.war
   [[/Demo2/images/release-powershellcpwar.png]]


Following previous steps it is possible to deploy to azure everytime there is a new version of any of the web apps.

[webapp]: https://github.com/felipmiguel/msready19/wiki/WebApp
[webseapp]: https://github.com/felipmiguel/msready19/wiki/Spring-Initializr-project-demo
[buildclassic]: https://github.com/felipmiguel/msready19/wiki/Build-Classic
[buildjar]: https://github.com/felipmiguel/msready19/wiki/Build-Classic#build-pipeline-for-project-using-jar-packaging
[buildwar]: https://github.com/felipmiguel/msready19/wiki/Build-Classic#build-pipeline-for-projects-using-war-packaging