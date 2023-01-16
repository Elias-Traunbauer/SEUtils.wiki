```c#
public class WaitForValueEqual<T> : [WaitForConditionMet](WaitForConditionMet), [ICoroutineInfo](ICoroutineInfo), [IConditionChecker](IConditionChecker) where T : IComparable
```

Constructor:
```c#
public WaitForValueEqual(Func<T> action, T value, int timeoutMilliseconds = -1, int checkIntervalMilliseconds = -1) : base(() => { return action().Equals(value); }, timeoutMilliseconds, checkIntervalMilliseconds)
{

}
```

Yield return in coroutines to wait until two values are equal