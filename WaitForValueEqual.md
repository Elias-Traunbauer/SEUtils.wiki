```c#
public class WaitForValueEqual<T> : WaitForConditionMet, ICoroutineInfo, IConditionChecker where T : IComparable
```

## Inherits
- [WaitForConditionMet](WaitForConditionMet)
- [ICoroutineInfo](ICoroutineInfo)
- [IConditionChecker](IConditionChecker)

Constructor:
```c#
public WaitForValueEqual(Func<T> action, T value, int timeoutMilliseconds = -1, int checkIntervalMilliseconds = -1)
 : base(() => { return action().Equals(value); }, timeoutMilliseconds, checkIntervalMilliseconds)
{

}
```

Yield return in coroutines to wait until two values are equal