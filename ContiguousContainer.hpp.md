class ContiguousContainer
===============
**Inherits**: [Container](https://github.com/Liyara/JUtil/wiki/Container.hpp)

ContiguousContainer is an abstract class which acts as the base for all memory-contiguous containers in JUtil. These containers use an associative (key-value) design pattern, and values are stored in a dynamically allocated c-array.


Types
-----

**KeyType**: The type of keys stored in the container.  

**ValueType**: The type of values stored in the container.  

**Iterator**: A pointer to a ValueType.  

**DerivedType**: The type which is inheriting this class.  

Constructors
-----

```c++
constexpr ContiguousContainer() noexcept
```
<details>
The default constructor. The memory block is initialized as NULL and the size is initialized to 0.
</details>

Methods
-----

```c++
DerivedType&        fillArray(ValueType arr[]) const 
```
<details>
Fills the array (arr) with the values stored the memory block.<br />
<b>Return</b>: A reference to an object of the inheriting type.
</details>

<br />
<br />

```c++
const size_t        size() const noexcept
```
<details>
<b>Return</b>: The number of elements in the memory block.
</details>

<br />
<br />

```c++
const bool          empty() const noexcept
```
<details>
<b>Return</b>: Whether or not the number of elements is zero.
</details>

<br />
<br />

```c++
Iterator            begin() noexcept
```
<details>
<b>Return</b>: A pointer to the first element in the memory block.
</details>

<br />
<br />

```c++
Iterator            end() noexcept
```
<details>
<b>Return</b>: A pointer to the last element in the memory block.
</details>