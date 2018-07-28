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
Remove the element at index (n). Does not shrink the allocated space.<br />
<b>Return</b>: A reference to the calling objects.
</details>

<br />
<br />


```c++
Type&        erase(X *it)
```
<details>
Remove the element ponted at by (it), if it is in the queue. Does not shrink the allocated space.<br />
<b>Return</b>: A reference to the calling objects.
</details>

<br />
<br />


```c++
Type&        insert(const ValueType &value)
```
<details>
Inserts an element at the end of the queue is the value (value).<br />
<b>Return</b>: A reference to the calling objects.
</details>

<br />
<br />


```c++
Type&        insert(const ValueType &value, const size_t &n) override
```
<details>
Inserts an element at index (n) with the value (value).<br />
<b>Return</b>: A reference to the calling objects.
</details>

<br />
<br />


```c++
Type&        insert(const Queue &q)
```
<details>
Inserts all of the elements of (q).<br />
<b>Return</b>: A reference to the calling objects.
</details>

<br />
<br />


```c++
Type&        insert(const Queue<U> &q, const size_t &n)
```
<details>
Inserts all of the elements of (q) starting at index (n).<br />
<b>Return</b>: A reference to the calling objects.
</details>

<br />
<br />


```c++
bool         find(const ValueType &value, size_t *p = nullptr) const
```
<details>
<b>Return</b>: whether or not any elements match the value of (value).<br />
If (p) is set, the location pointed to will be set as the index where (value) was found.
</details>

<br />
<br />


```c++
Queue<size_t> findAll(const ValueType &value) const
```
<details>
<b>Return</b>: A queue containing all indices where elements with the value (value) were found.
</details>

<br />
<br />


```c++
Type         reverse() const
```
<details>
<b>Return</b>: A queue identical to this queue but with all of its values in reverse order.
</details>

<br />
<br />


```c++
Type&        clear()
```
<details>
Destroy all elements and reallocate all reserved memory. Zero-fills all data.<br />
<b>Return</b>: A reference to the calling objects.
</details>

<br />
<br />


```c++
void         reallocate(size_t amount)
```
<details>
Forcibly change the number of elements allocated to (amount).
</details>

<br />
<br />


```c++
ValueType&   last()
```
<details>
<b>Return</b>: A reference to the last element.
</details>

<br />
<br />


```c++
ValueType&   first() {
```
<details>
<b>Return</b>: A reference to the first element.
</details>

<br />
<br />


```c++
Type&        operator=(const Type &q)
```
<details>
Assignment operator. deallocates the currently held memory block and inserts copies of each elements of (q).<br />
<b>Return</b>: A reference to the calling objects.
</details>

<br />
<br />


```c++
ValueType&   operator[](const size_t &n) override
```
<details>
Bracket operator.<br />
<b>Return</b>: A reference to the element at index (n).
</details>

<br />
<br />


```c++
const bool   operator==(const Type &other) const
```
<details>
Comparison operator.<br />
<b>Return</b>: Whether or not all elements of (other) are equal to the elements of this queue at each corresponding index.
</details>

<br />
<br />


```c++
constexpr bool operator!=(const Type &other) const
```
<details>
<b>Return</b>: Negation of [operator==(const Type &other) const]
</details>

Example
-----

```C++
#include <Core/jutil.h>

int main() {

    jutil::Queue<int> myQueue;
    myQueue.insert(5).insert(-10);

    jutil::out << myQueue.find(5) << jutil::endl;

    myQueue.clear();
    myQueue.insert({7, 7, 9, 14});

    jutil::out << myQueue.find(5) << jutil::endl;

    jutil::out << myQueue << jutil::endl;

    return 0;
}
```
<br />
**Output**<br />
```
True
False
{7, 7, 9, 14}
```