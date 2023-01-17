# Code reference

<table>
<tbody>
<tr>
<td><a href="#iconditionchecker">IConditionChecker</a></td>
<td><a href="#waitforconditionmet">WaitForConditionMet</a></td>
</tr>
<tr>
<td><a href="#waitformilliseconds">WaitForMilliseconds</a></td>
<td><a href="#waitfornexttick">WaitForNextTick</a></td>
</tr>
<tr>
<td><a href="#waitforvalueequal\`1">WaitForValueEqual\`1</a></td>
</tr>
</tbody>
</table>


## IConditionChecker

Interface for all Wait-actions for coroutines that check a condition

### IngameScript.Program.SEUtils.CurrentCubeGrid

The CubeGrid the CurrentProgrammableBlock is located in

### IngameScript.Program.SEUtils.CurrentProgrammableBlock

The PB that is executing this script

### IngameScript.Program.SEUtils.Invoke(action, milliseconds)

Invokes the given action to be executed after the given milliseconds passed

| Name | Description |
| ---- | ----------- |
| action | *System.Action*<br>Action to execute |
| milliseconds | *System.Int32*<br>Milliseconds to wait |

### IngameScript.Program.SEUtils.InvokeNextTick(action)

Invokes the given action to be executed in the next game tick

| Name | Description |
| ---- | ----------- |
| action | *System.Action*<br>Action to invoke |

### IngameScript.Program.SEUtils.IsInGrid(block)

Checks if the given block is on the same grid as the current PB

| Name | Description |
| ---- | ----------- |
| block | *Sandbox.ModAPI.Ingame.IMyTerminalBlock*<br>Block to check the grid on |

#### Returns

if the block is on the same grid as the current PB

### IngameScript.Program.SEUtils.RuntimeUpdate(argument, updateSource)

It is necessary that you call this method in your Main method at the beginning. Only execute your script's code if this method returns true.

| Name | Description |
| ---- | ----------- |
| argument | *System.String*<br>The parameter 'argument' that is passed to your Main method |
| updateSource | *Sandbox.ModAPI.Ingame.UpdateType*<br>The parameter 'updateSource' that is passed to your Main method |

#### Returns

If you should execute your code

### IngameScript.Program.SEUtils.Setup(scriptBaseClass, updateFrequency, statusDisplay, scriptName)

Performs the setup, that is required for SEUtils to work

| Name | Description |
| ---- | ----------- |
| scriptBaseClass | *Sandbox.ModAPI.Ingame.MyGridProgram*<br>Your script class |
| updateFrequency | *Sandbox.ModAPI.Ingame.UpdateFrequency*<br>Your desired update frequency |
| statusDisplay | *System.Boolean*<br>Whether SEUtils should display a simple status on the PB's screen |
| scriptName | *System.String*<br>The name of your script |

### IngameScript.Program.SEUtils.StartCoroutine(coroutine)

Starts the given coroutine and returns the id of the coroutine's instance

| Name | Description |
| ---- | ----------- |
| coroutine | *System.Collections.IEnumerator*<br>Coroutine to start |

#### Returns

Id of the coroutine's instance

### IngameScript.Program.SEUtils.StopCoroutine(coroutineInstanceId)

Stops a coroutine-instance if present and returns if the instance was found and stopping was successful

| Name | Description |
| ---- | ----------- |
| coroutineInstanceId | *System.Int32*<br>The coroutine to stop |

#### Returns

if the instance was found and stopping was successful


## WaitForConditionMet

Waits at least for the next game tick, after that waits for the given condition to be true

### Constructor(action, timeoutMilliseconds, checkIntervalMilliseconds)



| Name | Description |
| ---- | ----------- |
| action | *System.Func{System.Boolean}*<br>Action that evaluates your condition |
| timeoutMilliseconds | *System.Int32*<br>Timeout; -1 for none. Coroutine continues after timeout has passed |
| checkIntervalMilliseconds | *System.Int32*<br>Delay to wait between the condition checks; -1 for none |


## WaitForMilliseconds

Waits for the given milliseconds to pass


## WaitForNextTick

Waits for the next game tick and continues the coroutine


## WaitForValueEqual\`1

Waits for the returned value of a Func and another value to be equal

#### Type Parameters

- T - Type of the values that are compared

### Constructor(action, value, timeoutMilliseconds, checkIntervalMilliseconds)



| Name | Description |
| ---- | ----------- |
| action | *System.Func{\`0}*<br>Action that returns the value to compare |
| value | *\`0*<br>Value to compare to |
| timeoutMilliseconds | *System.Int32*<br>Timeout; -1 for none. Coroutine continues after timeout has passed |
| checkIntervalMilliseconds | *System.Int32*<br>Delay to wait between the condition checks; -1 for none |
