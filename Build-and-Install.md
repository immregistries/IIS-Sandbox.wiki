Instructions for installing and using the following software:
* Java Development Kit (JDK) - [JDK install](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* Development Environment (IDE) -[Spring Tool Suite Install (Built on Eclipse)](https://spring.io/tools/sts) - make sure to rename the folder after it unzips.  The default name will be too long. 
* Github - set up an account and make sure you have access to this project
* Sourcetree  [Source Tree Git Client Install](https://www.atlassian.com/software/sourcetree)
* Maven [Maven Install](https://maven.apache.org/)

Not all the software listed above must be installed, and alternatives exists. You are free to use a different but equivalent tool than one listed above but if you are unsure it is recommended to choose the recommended tool. If you have problems it will be easier for you to find help from someone else in the project. 

# Build Environment Setup

## Step 1: Create a local development folders
For example:
`C:\dev\`

## Step 2: Install Java JDK
Follow the instructions and install a JDK 1.7 or newer: [Oracle JDK 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

## Step 3: Install latest version of Eclipse
Follow the instructions here: http://www.eclipse.org/downloads/
* Click "download packages"
* Select "Eclipse IDE for Java EE Developers, 64 bit"
* Point workspace to local directory (e.g. "C:\dev\DQA")
* (Alternatively, download Spring Tool Suite [https://spring.io/tools/sts](https://spring.io/tools/sts), a special build of Eclipse pre-packaged with spring tools, and skip Step 5 below)

## Step 4: Import Common Codestyles
* file > preferences > java > codestyle > formatter > 
* Import Codestyle XML: [mqe codestyle](https://github.com/immregistries/mqe/blob/master/mqe_codestyle_eclipse.xml)

## Step 5: Install Spring IDE
Find installation within "Eclipse Marketplace" in Eclipse "Help" menu

## Step 5: Join Github repository

Process:
* Create account (or use existing account)
* Contact project team and given them your account and ask to be added to project
* Wait to be invited to join the repositories

While you wait to join the repository you can continue the rest of the steps. You can check out any project as long as you have a Github account. You only need to be added to the project when you are ready to commit changes. 

## Step 6: Install Sourcetree

Sourcetree is a client for Github. [Installation](https://www.sourcetreeapp.com/) There are many other clients out there, you are free to use whichever you would like. The instructions here are only for Sourcetree. 

Notes that are useful during installation:
* Log in with Atlassian/Jira credentials
* At the "Atlassian Account" step of installation, choose "Git hub"
* Under "Authentication" choose "Basic"
* Enter Github account credentials

Once installed you can download one of the repositories above by clicking on "Clone" within sourcetree and specifying the URL of one of the repositories above. You will need to specify a separate local folder for each repository you clone. Some of the projects depend on others, so you will probably find it best to clone them all. 

## Step 7: Install Maven

Installation site is here: [Maven.org](http://maven.apache.org/install.html)

For Windows users, you can also see instructions here: [mkyong.com](http://www.mkyong.com/maven/how-to-install-maven-in-windows/)

## Step 8: Prep project for Eclipse

This step adds the projects file to tell Eclipse where the dependencies are. This step will need to be run for every project you are working on or trying to build. IDE's often integrate Maven in and this same command can be done from with Eclipse or other IDE's. This instruction shows you how to do it from the Maven command line. 

For each project you will need to run the following command in the project folder where the pom.xml file is stored:
`mvn eclipse:eclipse`

## Step 9: Open project in Eclipse

Create new project in Eclipse and give it the same name as the folder in your dev directory. This will trigger Eclipse to open the project and read the setup that maven created. 

# MySQL Database

## Step 1: Install MySQL Database

## Step 2: Create IIS Sandbox Database

Login to the MySQL Database using any client you would like. Run this script: https://github.com/immregistries/IIS-Sandbox/blob/master/src/database/create-database.sql

This will create the default database, user and tables needed for the IIS Sandbox. 

# Deploy on Tomcat

## Step 1: Build using maven

Navigate to the IIS Sandbox base folder where the pom.xml file is and execute this command: 

`mvn clean install -Dmaven.test.skip=true'

## Step 2: Deploy under tomcat

Copy the IIS Sandbox war file under the /target directory to the /webapps directory of Tomcat. Start Tomcat and it will be expanded and started. Then go to http://localhost:8080/iis-sandbox to login. 