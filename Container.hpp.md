class Container
===============

Container is an abstract class which acts as the base to all of the classes in the Container module. It declares several abstract methods which imply the behaviour of a container.

All Containers have an associative (key-value) structure.

Types
-----

**ValueType**: The type which is stored as values within the container.

**KeyType**: The type which is stored as keys within the container.

**DerivedType**: The type which is inheriting this class.

**DerivedIterator**: The iterator for the inheriting class.

**Type**: This type.

Methods
-----

All of the follow methods are pure virtual; they have no functionality in this class.  

```C++
DerivedType&        insert(const ValueType&, const KeyType&)
```

```C++
ValueType&          operator[](const KeyType&)                                             const-overload also available.  
```

```C++
DerivedType&        erase(const KeyType&)
```

```C++
const size_t        size() const
```

```C++
const bool          empty() const
```

```C++
DerivedIterator     begin()                                                                const-overload also available.  
```

```C++
DerivedIterator     end()                                                                  const-overload also available.  
```
  
  
```C++
DerivedType&        clear()
```