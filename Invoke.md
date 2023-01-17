# Invoke Methods

**InvokeTime Method**
```c#
InvokeTime(Action code, int milliseconds)
```
Executes the code after the specified milliseconds passed. <br>
Example: <br>
```c#
SEUtils.Invoke(() => { Echo("This is a test"); }, 1000);
```

---

**InvokeNextUpdate Method**
```c#
InvokeTime(Action code)
```
Executes the code in the next runtime update. <br>
Example: <br>
![image](https://user-images.githubusercontent.com/59607758/212621710-1d3e3729-f3dc-4156-81b5-35594151d906.png)