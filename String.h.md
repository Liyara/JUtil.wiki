# class String
**inherits**: [Queue <char>](https://github.com/Liyara/JUtil/wiki/Queue.hpp)

Strings represent a dynamic array of characters. Allows easy conversion to and from most primitive types in C++. Only characters within the range ```0x00 - 0x7f``` are supported.

Types
-----
**Primitive**: Used specifically for the purposes of this documentation. Accepts any of the following types:  
```bool```  
```long long```  
```unsigned long long```  
```long```  
```unsigned long```  
```int```  
```unsigned int```  
```short```  
```unsigned short```  
```double```  
```long double```  
```float```  

Constructors
-----

```c++
                String() noexcept
```
<details>
Default constructor. The string is blank, and comparison to "" should be true.
</details>

<br />
<br />

```c++
explicit        String(Primitive value) noexcept
```
<details>
Construct a string containing the string representation of the given Primitive (value). Floating point values are represented at up to 6 decimal places. Booleans are represented by the strings "True" or "False".
</details>

<br />
<br />

```c++
                String(const char &c[length])
```
<details>
Construct a string from an array of characters; As Strings do not null terminate, any null termination characters will be excluded.
</details>

<br />
<br />

```c++
explicit        String(const char *c, size_t length = 0)
```
<details>
Construct a string from a char pointer, with size (length).
</details>

<br />
<br />

```c++
                String(const Queue<char> &q)
```
<details>
Construct a string from a queue of characters.
</details>

<br />
<br />

```c++
                String(const String &str)
```
<details>
Copy constructor. Allocates space for all of (str)'s characters and inserts copies of them.
</details>

<br />
<br />

Methods
-----

```c++
String         substr(int start, int end) const noexcept
String         substr(int start) const noexcept
```
<details>
Retrieve a segment of the string.  <br />
<br />
If the overload with only one argument is called, the returned string will be the string after and including the character at index (start).  <br />
<br />
If the overload with two arguments is called, the returned string will be the string starting at index (start) and ending at index (end).  <br />
<br />
Negative inputs are supported. Negative input will be treated as referencing indices from the back. For example, <b>-1</b> would be the same as <b>size() - 1</b> and so forth.
</details>

<br />
<br />

```c++
String&        ltrim()
```
<details>
Trim any whitespace from the left side of the string.<br />
<b>Return</b>: A reference to the calling object.
</details>

<br />
<br />

```c++
String&        rtrim()
```
<details>
Trim any whitespace from the right side of the string.<br />
<b>Return</b>: A reference to the calling object.
</details>

<br />
<br />

```c++
String&         trim()
```
<details>
Trim any whitespace from both sides of the string.<br />
<b>Return</b>: A reference to the calling object.
</details>

<br />
<br />

```c++
String          upperCase() const noexcept
```
<details>
<b>Return</b>: A string the same as the calling string but with all characters converted to their upper-case equivalents.
</details>

<br />
<br />

```c++
String          lowerCase() const noexcept
```
<details>
<b>Return</b>: A string the same as the calling string but with all characters converted to their lower-case equivalents.
</details>

<br />
<br />

```c++
String          toggleCase() const noexcept
```
<details>
<b>Return</b>: A string the same as the calling string but with all of its character's case's toggled. (i.e.) lower-case characters become upper-case and upper-case characters become lower-case.)
</details>

<br />
<br />

```c++
void            array(char cArr[]) const noexcept
```
<details>
Writes all characters to the given char array (cArr). Null terminates the array as well.
</details>

<br />
<br />

```c++
explicit        operator Primitive() const noexcept
```
<details>
Cast operator for all primitive types.
</details>

<br />
<br />






