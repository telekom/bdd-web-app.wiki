This feature is probably the most important for large projects with distributed systems.
During development, external systems usually need to be simulated. Only by this way, faults or unimplemented functions can be set in external system with reasonable effort.
In later development, all systems must be operated together. Here then an integrative test is necessary to ensure the perfect cooperation of the systems.

In distributed projects, test automation often results in duplicate work. 
The development teams test their software in simulated environments and a separate test team setup the integration tests, both with their own implementations.

This framework offers the possibility to reuse steps in integration test from development and overwrite if necessary.
For the integrative test then only test steps must be written that are absolutely necessary.
Examples can be found in the demo project "taxi-test-customizing"

# Setup

If you wan't to use it, you have to setup another resolvers for steps and stories first. 
Your AbstractStory need the test level step resolver.
```
public abstract class AbstractTestLevelStory extends AbstractStory {
    @Override
    public ApplicationContext getApplicationContext() {
        return ApplicationContextProvider.getApplicationContext();
    }
    @Override
    public InjectableStepsFactory stepsFactory() {
        return testLevelStepsFactory(getTestLevel());
    }
}
```

Your RunAllStories class needs the test level step resolver and the test level story resolver.

```
public class RunAllTestlevel0TaxiStories extends RunAllStories {
    @Override
    public ApplicationContext getApplicationContext() {
        return ApplicationContextProvider.getApplicationContext();
    }
    @Override
    public InjectableStepsFactory stepsFactory() {
        return testLevelStepsFactory(getTestLevel());
    }
    @Override
    public List<String> storyPaths() {
        return testLevelStoryPaths(getTestLevel());
    }
}
```

By default, the test level ist set by system property 'testLevel'. 
You can overwrite the getTestLevel() method or just set the test level directly in if you want.

# Story Configuration

Stories can be configured on which test levels they should run. If no test level is set, this is 0 by default.
Otherwise it must always be set explicitly on which test levels the story should run.

```
@TestLevel(testLevels = {0, 1})
public class LoginTestLevel0And1 extends AbstractTestLevelStory {
...
}
```

### Steps Configuration

If you do not specify a test level in steps, the default is 0. 
These steps can be used at any higher test level. If necessary, they can also be overwritten.

```
@Steps(testLevel = 1)
public class RegistrationStepsTestLevel extends RegistrationSteps {
...
}
```

Of course it is also possible to define test steps that require a minimum test level.

```
@Steps(testLevel = 1)
public class MinTestLevel1Step {
...
}
```