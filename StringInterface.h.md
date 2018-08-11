# class StringInterface

Abstract class defining necessary functionality for any inheriting class to printable by ```out```, or conmvertible to a ```String``` in general.

Methods
-----

```c++
virtual        operator String() = 0
virtual        operator const String() const = 0;
```
<details>
const and non-const String conversion operators. Pure virtual.
</details>