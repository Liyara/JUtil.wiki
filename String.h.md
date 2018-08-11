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
explicit        String(Primitive value) noexcept
```
<details>
Construct a string containing the string representation of the given Primitive (value). Floating point values are represented at up to 6 decimal places. Booleans are represented by the strings "True" or "False".
</details>

<br />
<br />

