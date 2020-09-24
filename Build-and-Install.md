Instructions for installing and using the following software:
* Java Development Kit (JDK) - [JDK install](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* Development Environment (IDE) -[Spring Tool Suite Install (Built on Eclipse)](https://spring.io/tools/sts) - make sure to rename the folder after it unzips.  The default name will be too long. 
* Github - set up an account and make sure you have access to MQE 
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

Here are the MQE related repositories:
* [mqe-hl7-util](https://github.com/immregistries/dqa-hl7-util)
* [mqe-message-hub](https://github.com/immregistries/dqa-message-hub)
* [mqe-validator](https://github.com/immregistries/dqa-validator)
* [nist-validator-connector](https://github.com/immregistries/dqa-nist-validator-connector)
* [codebase-client](https://github.com/immregistries/dqa-codebase-client)

These are other repositories that are not required for MQE to function. 
* [codebase-util](https://github.com/immregistries/dqa-codebase-util)
* [codebase](https://github.com/immregistries/dqa-codebase)

These are older repositories, that are currently not being used by the MQE.
* [dqa-command-line](https://github.com/immregistries/dqa-command-line)
* [dqa-webui](https://github.com/immregistries/dqa-webui)
* [dqa-database](https://github.com/immregistries/dqa-database)

## Step 6: Install Sourcetree

Sourcetree will give you client access to Github. [Installation](https://www.sourcetreeapp.com/)

Notes that are useful during installation:
* Log in with Atlassian/Jira credentials
* At the "Atlassian Account" step of installation, choose "Git hub"
* Under "Authentication" choose "Basic"
* Enter Gibhub account credentials

Once installed you can download one of the repositories above by clicking on "Clone" within sourcetree and specifying the URL of one of the repositories above. You will need to specify a separate local folder for each repository you clone. Some of the projects depend on others, so you will probably find it best to clone them all. 

## Step 7: Install Maven

Installation site is here: [Maven.org](http://maven.apache.org/install.html)

For Windows users, you can also see instructions here: [mkyong.com](http://www.mkyong.com/maven/how-to-install-maven-in-windows/)

## Step 8: Prep project for Eclipse

This step adds the projects file to tell Eclipse where the dependencies are. This step will need to be run for every project you are working on or trying to build. IDE's often integrate Maven in and this same command can be done from with Eclipse or other IDE's. This instruction shows you how to do it from the Maven command line. 

For each project you will need to run the following command in the project folder where the pom.xml file is stored:
`mvn eclipse:eclipse`

## Step 9: Open project in Elipse

Create new project in Eclipse and give it the same name as the folder in your dev directory. This will trigger Eclipse to open the project and read the setup that maven created. 

# New Angular Setup

This section is not yet complete, creating to document steps taken to setup for moving MQE to angular 2. Team is moving from using Eclipse to Visual Studio for the Angular part of the programming. This is not absolutely required but using Visual Studio will make it easier to work as a team, having the same environment. 

## Step 1: Install Visual Studio: [https://code.visualstudio.com/](https://code.visualstudio.com/)

## Step 2: Install extensions in Visual Studio:
* Angular Language Service
* TSLint

## Step 3: Install Themes, go under File >> Preferences >> Extensions
* Oceanic

## Step 4: Install File Icon Theme, go under File >> Preferences >> File Icon Theme
* Material Icon Theme (you will have to click on Install Additional.. to add this

## Step 5: Install NPM [https://blog.npmjs.org/post/85484771375/how-to-install-npm](https://blog.npmjs.org/post/85484771375/how-to-install-npm)
* For Windows users need to make sure NPM is on the global path and not just local
* Once installed, restart Visual Studio, and press Ctrl-~, this will bring up the Terminal window
* run this on the terminal: `npm i -g @angular/cli`

