# Coroutines with SEUtils

Coroutines enable you to wait for conditions, time and the next update.
Lets say you want to extend a piston and when it is fully extended, you want to retract it.
This can be easily done with coroutines: <br>
```c#
IEnumerator<ICoroutineInfo> PistonTest()
{
    IMyPistonBase piston = GridTerminalSystem.GetBlockWithName("Piston") as IMyPistonBase;

    piston.Velocity = piston.MaxVelocity;

    yield return new WaitForConditionMet(() => piston.CurrentPosition == piston.MaxLimit);
    yield return new WaitForMilliseconds(1000);

    piston.Velocity = piston.MaxVelocity;
}
```
The code above defines a coroutine.
In order to execute this code you need to call
```c#
SEUtils.StartCoroutine(PistonTest());
```
Now, the piston should extend, then after one second, it should retract. 

## Delay types

All the available ways to "delay" a coroutine include:
![image](https://user-images.githubusercontent.com/59607758/212630684-97140a3a-2c59-4b91-902c-1be459cef8a7.png)

`WaitForConditionMet` and `WaitForValueEqual` have two optional parameters which are used to define a timeout (if the timeout time is reached the coroutine continues) and the checkInterval (the delay between the checks if the condition is true)

## Stopping coroutines

```c#
StopCoroutine(int coroutineId)
```
The `StartCoroutine` method returns an id that you can use to stop that coroutine.