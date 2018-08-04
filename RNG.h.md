# class RNG

This class provides pseudo-random number generation using a fast randomization algorithm based on bit shifts. The algorithm is seeded by the system time. Other sources of entropy are being considered but are not yet implemented.

Constructors
-----

```C++
        RNG()
```
<details>
Default constructor. Sets the floor and ceiling values of the RNG algorithm as the minum and maximum values of a <b>long double</b>.
</details>

<br />
<br />



```C++
        RNG(long double f, long double c)
```
<details>
Sets the floor value as (f) and the ceiling value as (c).
</details>

<br />
<br />


```C++
        RNG(const RNG &r)
```
<details>
Copy constructor. Copies (r)'s floor and ceiling values as well as the algorithm progress.
</details>

<br />
<br />

Methods
-----

```C++
void        get<typename T>(T *v)
```
<details>
Generates a random number and writes the result to (v).
</details>

<br />
<br />


```C++
T           get<typename T>()
```
<details>
<b>Return</b>: A newly generated random number.
</details>

<br />
<br />


```C++
void        setFloor(long double f)
```
<details>
Sets the floor (minimum) value of numbers to be generated.
</details>

<br />
<br />


```C++
void        setCeiling(long double c)
```
<details>
Sets the ceiling (maximum) value of numbers to be generated.
</details>

<br />
<br />

