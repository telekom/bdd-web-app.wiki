Here you will find additional technical information and special features on the testing framework.

# Requirements

## JDK

BDD-Web-App requires the Java-JDK in Version 11. The recommended JDK for BDD-web-app is the OpenJDK 11. You can download it here: https://github.com/ojdkbuild/ojdkbuild.

## IDE

The recommended IDE for BDD-Web-App and the demo project is IntelliJ. 
For Cucumber, you can start directly. For JBehave, this Plugin is recommended: JBehave Support (https://plugins.jetbrains.com/plugin/7268-jbehave-support).

If you use another IDE like Eclipse, you probably need plugins for Lombok and JBehave too. Please let me know which plugins work fine for you.

## Build automation

BDD-web-app uses Maven for build automation by default. If you use the latest IntelliJ version, you can use the integrated Maven.

If you want to integrate the test framework into your test project, you can use many other build automation tools like Gradle. You can get a look at the different BDD-web-app artifacts for the different build automation tools here: https://search.maven.org/artifact/de.telekom.test/bdd-web-app/2.0/jar.

# Special features

## Restart browser before the scenario execution

By default, the browser is restarted before each story. Caused by this behavior, all cookies will be deleted so that the stories do not overlap there.

Within a story, you can write a step that restarts the browser. But if you want to restart always before a scenario, this can also be configured in three different ways.

### Restart browser before scenario for all features or stories

```
CustomizingStories customizingStories = applicationContext.getBean(CustomizingStories.class);
storyClasses.setRestartBrowserBeforeScenarioForAllStories(true); 
```

### Restart browser before scenario for features or single story

**Solution in Cucumber**

```
@restartBrowserBeforeScenario
Feature: Clean session before scenario
  As a framework user
  I would like to write test steps for every test level
  to reuse test steps on different environments

  Scenario: Successful login
    Given registered user as user
    And the opened login page
    When the user logs in with $user.username $user.password
    Then the reservation page is shown
```

**Solution in JBehave**

```
@RestartBrowserBeforeScenario
public class YourStory extends YourAbstractStory {
}
```

### Restart browser before scenario for story base types (JBehave only)

```
CustomizingStories customizingStories = applicationContext.getBean(CustomizingStories.class);
customizingStories.setRestartBrowserBeforeScenarioBaseType(YourAbstractRestartBeforeEachScenarioStory.class);
```

## Test levels: Execute a subset of the test in a higher environment

**Solution in Cucumber**

Cucumber supports by default the execution of subsets in different environments with tags: https://cucumber.io/docs/cucumber/api/#tags.

**Solution in Cucumber**

For JBehave there is a specific solution in bdd-web-app. Just check this page: https://github.com/telekom/bdd-web-app/wiki/Test-level-for-JBehave.
