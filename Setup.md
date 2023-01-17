# Installation

* **Clone** this **repository** onto your computer.
* In your **ingame script project**, you need to **add** the **cloned project** to **your solution**. (Add/Existing project...)
* **Add** a **reference** to the **cloned project** (Add reference.../Shared Projects)
* Add this code at the beginning of your Scripts constructor `SEUtils.Setup(this);`
* Add this code at the beginning of your main method <br> ```c#
if (SEUtils.RuntimeUpdate(argument, updateSource))
{
   // your script code
}```
### Now the setup is completed. You can continue by creating your first [Coroutine](Coroutines)