```c#
public class WaitForConditionMet : ICoroutineInfo, IConditionChecker
```
## Summary
Yield return in coroutines to wait until the given condition is met

## Constructor
```c#
public WaitForConditionMet(Func<bool> action, int timeoutMilliseconds = -1, int checkIntervalMilliseconds = -1)
```

## Inherits
- [ICoroutineInfo](ICoroutineInfo)
- [IConditionChecker](IConditionChecker)