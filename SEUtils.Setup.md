```c#
public static void Setup(MyGridProgram scriptBaseClass, UpdateFrequency updateFrequency = UpdateFrequency.Update10, bool statusDisplay = true, string scriptName = "Script")
```

## Summary
Performs the setup for SEUtils.
## Parameters
- `scriptBaseClass`: your script class (referenced by `this`)
- `updateFrequency`: the update frequency you want to use
- `statusDisplay`: whether SEUtils should display general status on the PB's screen
- `scriptName`: your script's display name to use for the status display (makes only sense if `statusDisplay` is true)