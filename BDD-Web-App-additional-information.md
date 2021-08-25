Here you will find additional information on the testing framework.

# Browser support

The default for BDD-Web-App is Google Chrome. 
If you don't want to use a different browser you can you the VM-argument: "-Dbrowser={browser}".
Supported and tested browsers are:
* chrome
* firefox
* htmlunit

## Requirements

### JDK

BDD-Web-App requires the Java-JDK in Version 11. The recommended JDK for BDD-web-app is the OpenJDK 11. You can download it here: https://github.com/ojdkbuild/ojdkbuild.

### IDE

The recommended IDE for BDD-Web-App and the demo project is IntelliJ. 
For Cucumber you can start directly. For JBehave this Plugin is recommended: JBehave Support (https://plugins.jetbrains.com/plugin/7268-jbehave-support).

If you use another IDE like Eclipse, you probably need plugins for Lombok and JBehave too. Please let me know which plugins work fine for you.

### Build automation

BDD-web-app uses Maven for build automation by default. If you use the latest IntelliJ version, you can use the integrated Maven.

If you just want to integrate the test framework into your test project, you can use many other build automation tools like Gradle. You can get a look at the different BDD-web-app-artifacts for the different build automation tools here: https://search.maven.org/artifact/de.telekom.test/bdd-web-app/2.0/jar

# Special features

