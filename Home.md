# Welcome to the SEUtils wiki!

Here you can find all the things you can do with SEUtils.

## Features

**InvokeTime Method**
```c#
InvokeTime(Action code, int milliseconds)
```


SEUtils has two methods to invoke code:
`InvokeNextUpdate` and `InvokeTime`
InvokeNextUpdate judt executes the code that you pass to it, the next time a RuntimeUpdate runs. 
<br>
Example:
<br>
InvokeTime waits the specified milliseconds that you pass to the method as the 2nd parameter and then executes your code.
<br>
Example: