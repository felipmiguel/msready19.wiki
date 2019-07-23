# Build pipeline using YAML
In this demo it will be shown how to create a build using YAML files. 
The main advantage of using YAML files is the fact of using files :smile:. 
The build pipeline files are treated as any other file in your repository so it is possible to control changes. Azure DevOps editor provides Intellisense and assistance to add new tasks.
Instead, the classic editor is more graphical but as it doesn't manage files it is not possible to integrate in your changes control repository.

In this demo it will be configured a build pipeline for the [library project][libprojectdemo]. The build will be prepared to execute *package* goal. As this goal includes also test goal the build pipeline will be configured to analyze the code coverage. The results of both test and code coverage are shown in the build pipeline results summary page.

## Create New Build Pipeline
1. Go to Pipelines/Builds
   [[/Demo2/images/pipelines-build.png|alt=Pipelines Build]]
2. Create a new build pipeline 
   [[/Demo2/images/pipelines-build-new.png|alt=New Build Pipeline]]
3. As the code is being hosted in github.com, select *GitHub YAML*
   [[/Demo2/images/build-yaml.png|alt=Select GitHub YAML]]
4. Select the repository in GitHub
5. Configure the pipeline. Select **Maven** template. This template is used instead of *Maven package Java project Web App to Linux on Azure*. The reason is that several webapps will be deployed in the same release pipeline and it will depend on several build results. If you only have one project and you want to release it directly everytime you commit it could be better to use that template. 
   [[/Demo2/images/build-maven.png|alt=Maven build template]]
6. Review. It creates a sample build definition file (.yml). It is possible to modify the build and finally it only allows to *save and run*.
   [[/Demo2/images/build-reviewyml.png]]

The previous template asumes that only one root pom.xml file exists in your repository. In the previous demo 3 maven project has been created. So the first change is to modify the parameter *mavenPomFile* to use the library project, **reverser/pom.xml**. 
It is required to analyze the code coverage of tests, for that it is necessary to set the parameter *codeCoverageToolOption* with one of the supported tools in Azure DevOps, it has been configured JaCoCo. 
Additionaly it has been configured tools to check the style of code (*checkStyleRunAnalysis*), find bugs (*findBugsRunAnalysis*) and security issues (*pmdRunAnalysis*). The resulting build task should look like this:
```yml
- task: Maven@3
  name: 'testutilities'
  displayName: 'Build superutilities'  
  inputs:    
    mavenPomFile: 'reverser/pom.xml'
    mavenOptions: '-Xmx3072m'
    javaHomeOption: 'JDKVersion'
    jdkVersionOption: '1.8'
    jdkArchitectureOption: 'x64'
    publishJUnitResults: false
    testResultsFiles: '**/surefire-reports/TEST-*.xml'
    goals: 'package'
    codeCoverageToolOption: JaCoCo
    checkStyleRunAnalysis: true
    findBugsRunAnalysis: true
    pmdRunAnalysis: true
```
Some other common tasks should be configured:
* Copy the resulting of the build task to the staging results folder
* Publish the staged artifacts. These artifacts can be used for instance in a release pipeline.
* Publish the test results.

Optionally it could be necessary to install the appropriate JDK to ensure that the build agent is able to use the desired version of the JDK. If the managed build agent is used this task can be skipped.

Here the final result of the build pipeline:
```yml
# Maven
# Build your Java project and run tests with Apache Maven.
# Add steps that analyze code, save build artifacts, deploy, and more:
# https://docs.microsoft.com/azure/devops/pipelines/languages/java

# A custom build agent pool is used
pool:
  name: Ready19 Pool

# this build is triggered everytime a new change is performed in the master branch and the changes are under path reverser
trigger:
  branches:
    include:
    - master
  paths:
    include:
    - reverser/*

steps:
# first step: enusre the java version installed. This step usually can be skipped when using managed build agents
- task: JavaToolInstaller@0
  inputs:
    versionSpec: '8'
    jdkArchitectureOption: 'x64'
    jdkSourceOption: 'LocalDirectory'
    jdkFile: '/home/fmiguel/java8/source/java8.tar.gz'
    jdkDestinationDirectory: '/home/fmiguel/java8/installation'
    cleanDestinationDirectory: true

# build code. Pay attention to goals (package) and codeCoverageToolOption to perform code coverage analysis
- task: Maven@3
  name: 'testutilities'
  displayName: 'Build superutilities'  
  inputs:    
    mavenPomFile: 'reverser/pom.xml'
    mavenOptions: '-Xmx3072m'
    javaHomeOption: 'JDKVersion'
    jdkVersionOption: '1.8'
    jdkArchitectureOption: 'x64'
    publishJUnitResults: false
    testResultsFiles: '**/surefire-reports/TEST-*.xml'
    goals: 'package'
    codeCoverageToolOption: JaCoCo
    checkStyleRunAnalysis: true
    findBugsRunAnalysis: true
    pmdRunAnalysis: true

# Copy resulting artifact (*.jar) to staging directory
- task: CopyFiles@2
  inputs:    
    contents: 'reverser/target/*.jar'
    targetFolder: '$(Build.ArtifactStagingDirectory)'

# Publish resulting artifact.
- task: PublishBuildArtifacts@1
  displayName: 'Publish Build Artifacts'
  inputs:    
    pathtoPublish: '$(Build.ArtifactStagingDirectory)' 
    artifactName: 'jar' 
    publishLocation: 'Container'
# Publish test result
- task: PublishTestResults@2
  inputs:
    testResultsFormat: JUnit
    testResultsFiles: '**/surefire-reports/TEST-*.xml'

```
As a result this build 1 test is executed and it possible to see the code coverage. Also 3 artifacts has been generated.
[[/Demo2/images/build-resultsyml.png]]

See **Test** results
[[/Demo2/images/build-testresults.png]]

And **Code Coverage** results
[[/Demo2/images/build-coverageresults.png]]

[libprojectdemo]: https://github.com/felipmiguel/msready19/wiki/Library-project-demo

