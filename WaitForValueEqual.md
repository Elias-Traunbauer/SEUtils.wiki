```c#
public class WaitForValueEqual<T> : WaitForConditionMet, ICoroutineInfo, IConditionChecker where T : IComparable
```
## Summary
Yield return in coroutines to wait until the value, that is returned by a Func that you provide, is equal to another value


## Constructor:
```c#
public WaitForValueEqual(Func<T> action, T value, int timeoutMilliseconds = -1, int checkIntervalMilliseconds = -1)
 : base(() => { return action().Equals(value); }, timeoutMilliseconds, checkIntervalMilliseconds)
{

}
```

## Inherits
- [WaitForConditionMet](WaitForConditionMet)
- [ICoroutineInfo](ICoroutineInfo)
- [IConditionChecker](IConditionChecker)
