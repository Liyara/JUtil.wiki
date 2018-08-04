# class Pair
**Inherits**: [Tuple](https://github.com/Liyara/JUtil/wiki/Tuple.hpp)

Pair defines a container-style class which contains two values of two arbitrary template types.

Types
-----

**TypeA**: The 0th type specified.  

**TypeB**: The 1st type specified.  

**Type**: The current form of Pair being used.  

Constructors
-----

```C++
        Pair(TypeA &&a, TypeB &&b)
```
<details>
Create a pair with the specified values (a) and (b).
</details>

Methods
-----

```C++
TypeA&        first() noexcept
```
<details>
<b>Return</b>: A reference to the 0th value in the pair.
</details>

<br />
<br />


```C++
TypeB&        second() noexcept
```
<details>
<b>Return</b>: A reference to the 1st value in the pair.
</details>

<br />
<br />


```C++
bool          operator==(const Type &p) const
```
<details>
<b>Return</b>: Whether this pair is equivalent to (p). Calls this operator on both of the pairs stored values; if you intend to store custom types within a pair, you should implement a comparison operator for those types.
</details>

<br />
<br />


```C++
bool          operator!=(const Type &p) const
```
<details>
<b>Return</b>: Negation of operator==(const Type&).
</details>

<br />
<br />


```C++
Type&         clear() noexcept
```
<details>
Sets both stored values to their default values; undefined for custom types which have no default constructor.<br />
<b>Return</b>: A reference to the calling object.
</details>

<br />
<br />

