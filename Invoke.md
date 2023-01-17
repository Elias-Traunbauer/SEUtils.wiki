# Invoke Methods

**InvokeTime Method**
```c#
Invoke(Action code, int milliseconds)
```
Executes the code after the specified milliseconds passed. <br>
Example: <br>
```c#
SEUtils.Invoke(() => { Echo("This is a test"); }, 1000);
```

---

**InvokeNextTick Method**
```c#
InvokeNextTick(Action code)
```
Executes the code in the next runtime update. <br>
Example: <br>
```c#
SEUtils.InvokeNextTick(() => { Echo("This is another test"); });
```