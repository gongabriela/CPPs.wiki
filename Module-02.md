# CPP Module 02

Welcome to **CPP 02**! In this module, we move beyond basic syntax to explore robust class design. We will learn about **Fixed-Point Numbers**, **Ad-hoc Polymorphism (Operator Overloading)**, and the **Orthodox Canonical Form**.

## Table of Contents

1. [Orthodox Canonical Form](https://github.com/gongabriela/CPPs/wiki/CPP02/_edit#orthodox-canonical-form)
2. [Fixed Point Numbers](https://github.com/gongabriela/CPPs/wiki/CPP02/_edit#fixed-point-numbers)
3. [Ad-hoc Polymorphism & Overloading](https://github.com/gongabriela/CPPs/wiki/CPP02/_edit#ad-hoc-polymorphism--overloading)
4. [Exercises Walkthrough](https://github.com/gongabriela/CPPs/wiki/CPP02/_edit#exercises-walkthrough)

---

## Orthodox Canonical Form

When we create a class in C++, we are essentially creating a new data type. Like built-in types (`int`, `char`, etc.), the compiler needs to know how this new type behaves when it comes to creation, copying, and destruction.

The **Orthodox Canonical Form (OCF)** is a strict convention consisting of four specific member functions. If you do not define these manually, the compiler will generate them for you. However, the compiler's default versions are often not "smart" enough to handle complex classes, especially those involving memory allocation.

### 1. Default Constructor

**Signature:** `Fixed::Fixed()`
Decides what happens when you declare an object without arguments (e.g., `Fixed a;`). Its job is to initialize the object in a valid, standard state.

* *In Ex00 context:* We set the `_fixedPointValue` to 0.

### 2. Copy Constructor

**Signature:** `Fixed::Fixed(const Fixed& src)`
Decides what happens when you create a new object as a clone of an existing one (e.g., `Fixed b(a);`).

* **Shallow Copy (Compiler Default):** Copies values bit-by-bit. If your class has a pointer, both objects point to the same memory address. If one is deleted, the other points to garbage (Double Free error).
* **Deep Copy (Manual Implementation):** We assume control to ensure data is copied correctly (e.g., allocating new memory for the copy).

### 3. Copy Assignment Operator

**Signature:** `Fixed& Fixed::operator=(const Fixed& rhs)`
Decides what happens when you update an *existing* object with the values of another (e.g., `c = b;`).

* **RHS:** Right-Hand Side (the source).
* **LHS:** Left-Hand Side (the object being updated).
* It must handle **self-assignment** (`a = a`) to prevent errors.
* It must return a reference to itself (`*this`) to allow **chaining** (`a = b = c`).

### 4. Destructor

**Signature:** `Fixed::~Fixed()`
Called automatically when the object goes out of scope. It is crucial for cleaning up resources (closing files, freeing memory with `delete`).

---

## Fixed Point Numbers

Fixed-point arithmetic is a numerical representation that treats a number as an integer but reserves a specific number of bits for the fractional part.

**Analogy:** Imagine dealing with money. You want to store `$1.50`. Instead of storing `1.50` as a `float`, you store `150` (integers) and agree that the last two digits always represent cents.

### Why not just use `float`?

Floating-point numbers (IEEE 754) allow for huge ranges but suffer from **precision issues** and slower performance.

* *Float:* `1.0` might actually be stored as `0.9999999`.
* *Fixed-Point:* Offers exact precision and faster performance (since the CPU treats them as integers), which is critical in graphics, physics engines, and embedded systems.

### The Bit Structure

For this module, we assume a 32-bit integer:

* **24 bits** for the Integer part.
* **8 bits** for the Fractional part.

### The Arithmetic (Bit Shifting)

Computers use Base 2 (Binary). Each time we shift a bit to the left (`<< 1`), we multiply the value by 2.
Since we reserved **8 bits** for the fraction, shifting an integer 8 times to the left (`<< 8`) is equivalent to multiplying by  (256).

**Conversion Formula (Float to Fixed):**

`FixedValue = roundf(floatValue x 256)`

*Example:* To store `0.5`:

1. 0.5 x (1 << 8)
2. 0.5 x 256 = 128
3. Stored value is `128`.

---

## Ad-hoc Polymorphism & Overloading

Ad-hoc polymorphism allows functions or operators to act differently depending on the types of arguments they receive.

### Function Overloading

Defining multiple functions with the same name but different signatures (parameter types or counts). The compiler decides which one to call at compile-time (Static Resolution).

### Operator Overloading

This allows standard symbols (`+`, `-`, `*`, `=`, `<<`) to define custom behaviors for your classes.

* **Syntax:** `RetType operatorSymbol(Parameters)`
* *Example:* Defining `+` for the `Fixed` class allows the compiler to understand what `Fixed a + Fixed b` means.

---

## Exercises Walkthrough

### Ex 00: The Foundation

**Goal:** Create the basic structure of the `Fixed` class using OCF.

In this exercise, we create the "box" that will hold our number. We don't perform meaningful conversions yet; we just store raw bits.

**Requirements:**

1. **Private Attributes:**
* `int _fixedPointValue`: Stores the raw integer value.
* `static const int _fractionalBits = 8`: Defines the scale.
* *Note:* The `_` prefix is a common convention to denote private member variables.


2. **Public Methods:**
* `int getRawBits(void) const`: Returns the raw value stored.
* `void setRawBits(int const raw)`: Manually sets the raw value.


3. **OCF:** Implement the Constructor, Copy Constructor, Assignment Operator, and Destructor with debug messages (e.g., "Default constructor called") to trace the object lifecycle.

---

### Ex 01: Useful Conversions

**Goal:** Transform the class into a useful "Translator" between `int`/`float` and `Fixed Point`.

In Ex00, we could only store raw bits. Now, we give life to the class by implementing logic to convert human-readable numbers into fixed-point format and vice-versa.

**New Constructors:**

1. **`Fixed(const int n)`**: Converts an integer to fixed-point.
* Logic: `n << _fractionalBits` (Multiply by 256).


2. **`Fixed(const float n)`**: Converts a float to fixed-point.
* Logic: `roundf(n * (1 << _fractionalBits))` (Multiply by 256 and round).



**New Methods:**

* **`float toFloat(void) const`**: Converts back to float.
* Logic: `(float)_fixedPointValue / (1 << _fractionalBits)`. *Note: We must cast to float before dividing to preserve decimals.*


* **`int toInt(void) const`**: Converts back to int.
* Logic: `_fixedPointValue >> _fractionalBits` (Divide by 256, discarding fractions).



**The Insertion Operator (`<<`):**
We overload `<<` to print our object directly (`std::cout << a`).

* **Why outside the class?** The left operand is `std::cout` (type `std::ostream`), not `Fixed`.
* **Logic:** It should print the **floating-point representation** of our fixed number (call `toFloat()`).

---

### Ex 02: Operator Overloading

**Goal:** Implement arithmetic, comparison, and increment operators.

Now that we can convert numbers, we need to be able to do math with them.

**1. Comparison Operators (`>`, `<`, `>=`, `<=`, `==`, `!=`)**

* Simple logic: Compare the `_fixedPointValue` of the two objects.

**2. Arithmetic Operators (`+`, `-`, `*`, `/`)**

* `+` and `-`: Simply add/subtract the raw bits.
* `*` (Multiplication):  results in a number scaled by . We must divide by 256 (shift right) to correct the scale.
* `/` (Division): Dividing removes the scale. We must multiply the numerator by 256 (shift left) *before* dividing to keep the precision.

**3. Increment/Decrement (`++`, `--`)**

* **Pre-increment (`++i`):** Increment value, return `*this` (reference).
* **Post-increment (`i++`):**
1. Create a copy of the current object.
2. Increment the original.
3. Return the copy (old value).


* *Note:* The `int` parameter in `operator++(int)` is a "dummy" parameter used solely to distinguish post-increment from pre-increment.



**4. Min/Max Functions**

* Static member functions that take two references and return the smaller/larger one.