# Browser

The default for BDD-Web-App is Google Chrome. You can download it here: https://www.google.de/chrome/.

If you don't want to install Chrome, you can use another common Browser or use the integrated Headless-Browser. 
Please have a look at [Additional-Configuration](https://github.com/telekom/bdd-web-app/wiki/Additional-Configuration ) how you can configure this.

# JDK

BDD-Web-App requires the Java-JDK in Version 1.8.
The recommended JDK for BDD-web-app is the OpenJdk 1.8. You can download it here: https://github.com/ojdkbuild/ojdkbuild.

# IDE

The re commented IDE for BDD-web-app and the demo-project is IntelliJ.
If you want to work with this IDE, please ensure that these plugins are installed:
- IntelliJ Lombok plugin (https://plugins.jetbrains.com/plugin/6317-lombok)
- JBehave Support (https://plugins.jetbrains.com/plugin/7268-jbehave-support)

If you use another IDE like Eclipse, you probably need plugins for Lombok and JBehave too. 
Please let met know which plugins work fine four you.

# Build automation

BDD-web-app uses Maven for build automation. Maven in Version 3.3 was the minimum tested version. 
If you use IntelliJ, you can use the integrated Maven version. Maven is only necessary if you want to build the test-framework or the demo-project.

If you just want to integrate the test-framework into you test-project, you can use many other build automation tools like Gradle.
You can get a look about the different BDD-web-app-artifacts for the different build automation tools here:
https://search.maven.org/artifact/de.telekom.test/bdd-web-app/1.2/jar