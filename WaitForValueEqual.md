```c#
public class WaitForValueEqual<T> : WaitForConditionMet, ICoroutineInfo, IConditionChecker where T : IComparable
```

Yield return in coroutines to wait until two values are equal