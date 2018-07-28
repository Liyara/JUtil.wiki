jutil.h is the primary include file for the entire library. It includes all of the other parts of the library itself.

Functions
-----
```C++
char         readCharacter();
```
<details>
Pause the console until a keypress is detected.<br />
<b>Return</b>: The key pressed.
</details>
<br />
<br />

```C++
void         cls(size_t t = 1);
```
<details>
Clear the console, then pause thread execution for (t) ms.
</details>
<br />
<br />

```C++
void         sleep(size_t t);
```
<details>
Pause thread execution for (t) ms.
</details>
<br />
<br />