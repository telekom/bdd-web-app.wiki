This section describes the customizing functions of bdd-web-app. 
Examples can be found in the demo project "taxi-test-customizing"

All default customizing can be configured in the same way. Either global, by type or by annotation.
When customizing annotations, please note that these are not inherited.

If you wan't you can write your own story customizing by using the 'customizingStories' and the 'currentStory' bean.
The customizing stories bean remember all stories that has to be executed.
The current story bean returns the current story being executed.
You can refer to this information about the spring context and then use JBehave annotations like @BeforeScenario for Customizing.

# Api only

If you have pure api stories that does not need any frontend you can disable the driver update and the browser start.
With this feature api only stories can run faster than stories with frontend interaction.
There are several ways to configure ApiOnly.

**Disable frontend interaction for all stories**
``` 
CustomizingStories customizingStories = applicationContext.getBean(CustomizingStories.class);
storyClasses.setApiOnlyForAllStories(true); 
```

**Disable frontend interaction for story base types**
``` 
CustomizingStories customizingStories = applicationContext.getBean(CustomizingStories.class);
customizingStories.setApiOnlyBaseType(YourAbstractApiOnlyStory.class);
```

**Disable frontend interaction for single story**
``` 
@ApiOnly
public class YourStory extends YourAbstractStory {
}
```

# Restart browser before scenario

By default, the browser is restarted before each story.
This should then delete all cookies so that the stories do not overlap there.

Within a story, you can write a step that restart the browser.
But if you want to restart always before a scenario, this can be also configured by bdd-web-app.
For that there are different possibilities.

**Restart browser before scenario for all stories**
``` 
CustomizingStories customizingStories = applicationContext.getBean(CustomizingStories.class);
storyClasses.setRestartBrowserBeforeScenarioForAllStories(true); 
```

**Restart browser before scenario for story base types**
``` 
CustomizingStories customizingStories = applicationContext.getBean(CustomizingStories.class);
customizingStories.setRestartBrowserBeforeScenarioBaseType(YourAbstractRestartBeforeEachScenarioStory.class);
```

**Restart browser before scenario for single story**
``` 
@RestartBrowserBeforeScenario
public class YourStory extends YourAbstractStory {
}
```