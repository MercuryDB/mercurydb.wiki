# Importing Example Projects 

This appendix will explain how to import and deploy/run our example projects in the two popular Java IDEs, IntelliJ IDEA and Eclipse.

Remember, Gradle is required in order to build and execute any of the projects. All phases in this document are found in the hgdb-example repo, which can be found at:

<https://github.com/MercuryDB/hgdb-example>

You can either clone the repository using that url or download it as a zip from the webpage. 

## Command Line
On a Unix machine, building and running the project is simple from the command line. After getting a local copy of hgdb-example, go to the installed folder and run “gradle run”. This will execute the “run” task of the build script which builds and runs all of the phases in the tutorial.

## IntelliJ IDEA
Importing the project into IntelliJ can be done by going to 

_File -> Import Project_

and then selecting the location where the hgdb-example folder resides. 

### Import Options
IntelliJ should then ask you how to create the project. Make sure the “Import project from external model” is selected and make sure the gradle option is selected in the menu below. Then press “Next”. 

### Gradle Options
You then need to configure what distribution of gradle IntelliJ will use. It is recommended to use the default gradle wrapper so that IntelliJ can manage the build and execution processes implemented in the build files. So select “Use default gradle wrapper” and press “Finish”.

### Indexing Maven Repositories
MercuryDB depends on a number of repositories in Maven. After importing the project, a list of notifications might notify you that IntelliJ has not updated its index for the Maven Central repository. If this occurs, click on the “Open Repositories List” in the notification or go to IntelliJ -> Preferences -> Build, Execution, Deployment -> Build Tools -> Maven -> Repositories. Click on the maven central repository (http://repo1.maven.org/maven2) and press “Update” on the right hand side of the dialog. Then press “ok”. The repositories will continue being indexed in the background.

### Using Gradle to Build and Run 
Because the project depends on a specific order of operations for the build process, we cannot simply execute the code in the Main class of each phase in the tutorial. IntelliJ will simply use the calculated classpaths from the build files and build without inserting the bytecode hooks which add elements into the database. 

_Go to View -> Tool Windows -> Gradle_ and the hgdb-example tasks should come up as well as the tasks for each phase of the project. Next double-click “run” from hgdb-example or a specific phase you want to run. This should build and run the project. This will also add that task as a run configuration in the run/debug configuration menu in the toolbar of IntelliJ. You can then select the run button next to it going forward.

## Eclipse
Importing the project in Eclipse can be done in 2 ways. First, there is a task available from the gradle build script that will generate the necessary files for an eclipse project. However, the project cannot be built from within Eclipse if this option is chosen because the set of build tasks is too complex for the Eclipse build system (however, you can still build from the command line). The second option (recommended) is to install the Gradle plugin for Eclipse and import the project as a Gradle Project. 

### Option 1: No Gradle Support
This is a good option for those that just want to view or modify the source code with the proper classpath present. This method, combined with building and running from the command line can be a good option.
Run “gradle eclipse” from the root of the project
_File -> Import Project -> Existing Projects into Workspace _
Browse -> find and select hgdb-example folder
Finish

### Option 2: With Gradle Support
This option requires the Gradle Plugin for eclipse. If you have the gradle plugin you can skip to step 4. There may be more steps required in installing gradle involving setting the gradle path in eclipse. 

_Help -> Eclipse Marketplace_

Search for “gradle”.

Install the option by Nodeclipse/Enide, EPL is the best one typically. 

_File -> Import Project -> Gradle Project_

Press “Browse” and find the hgdb-example project.

Press Build Model

Select the phases of the project you want to import

Finish

You can now run all the phases by right clicking the build.gradle in the root of the project and selecting “gradle run”
