class Queue
===============

**Inherits**: [ContiguousContainer](https://github.com/Liyara/JUtil/wiki/ContiguousContainer.hpp)

Queue is an indexed memory-contiguous container. It stores values in a dynamically allocated c-array, and allows access to elements of this array by index.

Types
-----

**BaseType**: The inherited form of [ContiguousContainer](https://github.com/Liyara/JUtil/wiki/ContiguousContainer.hpp).  

**ValueType**: The type of keys stored in the container.  

**Iterator**: A pointer to a ValueType.  

**Type**: This type.

Constructors
-----

```c++
constexpr        Queue() noexcept
```
<details>
Default constructor. zero-fills all data.
</details>

<br />
<br />

```c++
                 Queue(const Type &q)
```
<details>
Copy constructor. Inserts copies of all of (q)'s elements into this queue.
</details>

<br />
<br />


```c++
                 Queue(const ValueType &v)
```
<details>
Constructs the queue with one value (v) in the memory block.
</details>

<br />
<br />


```c++
                 Queue(const ValueType &v, size_t num)
```
<details>
Constructs the queue with (num) number of elements in the memeory block, all with the value (v).
</details>

Methods
-----

```c++
Type&        reserve(size_t c)
```
<details>
Reserve enough memory for (c) number of elements. Will not downsize.<br />
<b>Return</b>: A reference to the calling objects.
</details>

<br />
<br />


```c++
Type&        erase(const size_t &n) override
```
<details>
<br />
<b>Return</b>: A reference to the calling objects.
</details>

<br />
<br />


```c++
Type&        erase(X *it)
```
<details>
<br />
<b>Return</b>: A reference to the calling objects.
</details>

<br />
<br />


```c++
Type&        insert(const ValueType &value)
```
<details>
<br />
<b>Return</b>: A reference to the calling objects.
</details>

<br />
<br />


```c++
Type&        insert(const ValueType &value, const size_t &n) override
```
<details>
<br />
<b>Return</b>: A reference to the calling objects.
</details>

<br />
<br />


```c++
Type&        insert(const Queue<U> &q)
```
<details>
<br />
<b>Return</b>: A reference to the calling objects.
</details>

<br />
<br />


```c++
Type&        insert(const Queue<U> &q, const size_t &n)
```
<details>
<br />
<b>Return</b>: A reference to the calling objects.
</details>

<br />
<br />


```c++
bool         find(const ValueType &value, size_t *p = nullptr) const
```
<details>

</details>

<br />
<br />


```c++
Queue<size_t> findAll(const ValueType &value) const
```
<details>

</details>

<br />
<br />


```c++
Type         reverse() const
```
<details>

</details>

<br />
<br />


```c++
Type&        clear()
```
<details>
<br />
<b>Return</b>: A reference to the calling objects.
</details>

<br />
<br />


```c++
void         reallocate(size_t amount)
```
<details>

</details>

<br />
<br />


```c++
ValueType&   last()
```
<details>

</details>

<br />
<br />


```c++
ValueType&   first() {
```
<details>

</details>

<br />
<br />


```c++
Type&        operator=(const Type &q)
```
<details>
<br />
<b>Return</b>: A reference to the calling objects.
</details>

<br />
<br />


```c++
ValueType&   operator[](const size_t &n) override
```
<details>

</details>

<br />
<br />


```c++
const ValueType& operator[](const size_t &n) const override
```
<details>

</details>

<br />
<br />


```c++
const bool   operator==(const Type &other) const
```
<details>

</details>

<br />
<br />


```c++
constexpr bool operator!=(const Type &other) const
```
<details>

</details>

<br />
<br />


```c++
void         free() override
```
<details>

</details>

<br />
<br />

