# class NonContiguousContainer

**Inherits**: [Container](https://github.com/Liyara/JUtil/wiki/Container.hpp)  

NonContiguousContainer is an abstract class which acts as the base for all memory-non-contiguous containers in JUtil. These containers have a key-value (associative) design pattern. Values are stored using a linked-list style node class (see: [class Node](#class-__noncontiguouscontainerinternalnode)).

Types
-----
**KeyType**: The type of keys used by the nodes.  

**ValueType**: The type of values used by the nodes.  

**DerivedType**: The inheriting class.  

**Iterator**: The type used to iterator through the container; should be derivative of __NonContiguousContainerInternalIterator.  

**Type**: The current form of NonContiguousContainer.

Constructors
-----

```C++
NonContiguousContainer()
```
<details>
The default constructor. Allocates space for nodes.
</details>

<br />
<br />

Methods
-----

```C++
const size_t        size() const override
```
<details>
<b>Return</b> the number of nodes linked in the container.
</details>

<br />
<br />

```C++
const bool          empty() const override
```
<details>
<b>Return</b> True if the number of elements in the container is zero. False otherwise.
</details>

<br />
<br />

```C++
DerivedType&        insert(const ValueType &value, const KeyType &key) override
```
<details>
Link a node to the container with the given key (key) and value (value).<br />
<b>Return</b> A reference to the calling object.
</details>

<br />
<br />

```C++
ValueType&          operator[](const KeyType &key) override
```
<details>
Searches the container for a node with a matching key to (key).<br />
<b>Return</b> A reference to the value of the resulting node.
</details>

<br />
<br />

```C++
DerivedType&        erase(const KeyType &key) override
```
<details>
Removes the node from the container with a key matching (key).<br />
<b>Return</b> A reference to the calling object.
</details>

<br />
<br />

```C++
DerivedType&        fillArray(ValueType arr[]) const
```
<details>
Fill the array (arr) with the values from nodes in the container.<br />
<b>Return</b> A reference to the calling object.
</details>

<br />
<br />

```C++
DerivedType&        clear() override
```
<details>
Destroys all nodes in the container.<br />
<b>Return</b> A reference to the calling object.
</details>

<br />
<br />

```C++
Iterator            begin() override
```
<details>
<b>Return</b> An iterator to the first node in the container.
</details>

<br />
<br />

```C++
Iterator            end() override
```
<details>
<b>Return</b> An iterator to the last node in the container.
</details>

<br />
<br />

# class __NonContiguousContainerInternalNode

Serves as the nodes for NonContiguousContainer.

Types
-----
**ContainerType**: The particular form of NonContiguousContainer this node belongs to.  

**Type**: The current form of Node.  

**KeyType**: The type of the key stored by this node.  

**ValueType**: The type of value stored by this node.  

Constructors
-----
```C++
constexpr __NonContiguousContainerInternalNode(ContainerType * const c, Type *p, Type *n, const ValueType &v, const KeyType &k, unsigned char &&f  = 0x00) noexcept
```
<details>
Construct a Node.<br />
c: a pointer to the container which this node is linked to.<br />
p: A pointer to the previous node in the container. NULL if this node is at the beginning of the container.<br />
n: A pointer to the next node in the container. NULL if this node is at the end of the container.<br />
v: The value to be stored in this node.<br />
k: The key of this node.<br />
f: Flags for the node. Determines if the node is the end node.
</details>

# class __NonContiguousContainerInternalIterator

The iterator type used by NonContiguousContainer.

Types
-----
**DerivedType**: The iterator inheriting this class.  

**Type**: The current form iterator.

Constructors
-----

```C++
__NonContiguousContainerInternalIterator()
```
<details>
Default constructor. NULL element.
</details>

<br />
<br />

```C++
__NonContiguousContainerInternalIterator(Node *n)
```
<details>
Constructs an iterator with it's element as (n).
</details>

<br />
<br />

```C++
__NonContiguousContainerInternalIterator(const Type &it)
```
<details>
Copy constructor. Copies the element pointer.
</details>

<br />
<br />


Methods
-----

```C++
DerivedType&        operator++() override
```
<details>
Increment operator. Changes the referenced element to the next node in the container. Reallocates the current elements memory if it has been removed from the container.<br />
<b>Return</b>: A reference to the calling object.
</details>

<br />
<br />


```C++
DerivedType&        operator--() override
```
<details>
Decrement operator. Changes the referenced element to the previous node in the container. Reallocates the current elements memory if it has been removed from the container.<br />
<b>Return</b>: A reference to the calling object.
</details>

<br />
<br />


```C++
DerivedType&        operator+(size_t s) const override
```
<details>
Increments (s) number of times.<br />
<b>Return</b>: A reference to the calling object.
</details>

<br />
<br />


```C++
DerivedType&        operator-(size_t s) const override
```
<details>
Decrements (s) number of times.<br />
<b>Return</b>: A reference to the calling object.
</details>

<br />
<br />


```C++
bool                operator==(const Type &i) const override
```
<details>
Comparison operator. Tests if both iterators point at the same node.
</details>

<br />
<br />


```C++
bool                operator!=(const Type &i) const override
```
<details>
Negation of the comparison operator.
</details>