# CPP Module 01

This module is the "deep dive" into C++ memory management. It teaches you how to manage resources manually without `malloc`, the difference between references and pointers, and how to handle file manipulation in an object-oriented way.

## Table of Contents

* [Overview]()
* [Key Concepts]()
* [Exercises]()


---

## Overview

This module introduces:

* **Dynamic Memory:** Allocating memory on the Heap vs the Stack.
* **References:** A safer, cleaner alternative to pointers.
* **File Manipulation:** Reading and writing files using streams.
* **Switch Statement:** Replacing `if/else` chains.
* **Member Pointers:** Pointing to functions inside a class.

All exercises must be compiled with the **C++98 standard** using the flags: `-Wall -Wextra -Werror -std=c++98`.

---

## Key Concepts

### Memory Allocation: New vs Malloc

In C++, we strictly use `new` and `delete` instead of `malloc` and `free`.

* **`malloc`**: Allocates raw bytes. It does **NOT** call constructors.
* **`new`**: Allocates memory **AND** calls the constructor to initialize the object.
* **`delete`**: Calls the destructor and frees the memory.

**Stack vs Heap:**

* **Stack:** Variables declared inside functions (e.g., `Zombie z;`). They are destroyed automatically when the function ends. Fast and managed by the scope.
* **Heap:** Variables created with `new` (e.g., `Zombie *z = new Zombie();`). They persist until you explicitly call `delete`. If you forget, you get a **Memory Leak**.

### Pointers vs References

C++ introduces **References** (`&`), which are aliases for existing variables.

| Feature | Pointer (`*`) | Reference (`&`) |
| --- | --- | --- |
| **State** | Can be `NULL` (nullptr) | Must always refer to a valid object. |
| **Assignment** | Can point to different targets. | Cannot be reseated once initialized. |
| **Syntax** | Requires dereferencing (`->` or `*`). | Used like a normal variable. |
| **Address** | Has its own memory address. | Shares the address of the target. |

**Guideline:** Use references by default. Use pointers only when you need to handle `NULL` or reassign the target.

### File I/O Streams

Reading and writing files is handled by the `<fstream>` library.

* **`std::ifstream`**: Input file stream (Reading).
* **`std::ofstream`**: Output file stream (Writing).
* **`c_str()`**: When using C++98, file streams constructors expect C-style strings (`char*`), so we often need to convert `std::string` using `.c_str()`.

### Pointers to Member Functions

A pointer to a function *inside* a class is different from a regular C function pointer because it requires an object instance (`this`) to run.

**Syntax:**

```cpp
// Declaration
void (Harl::*ptr)(void) = &Harl::debug;

// Execution (on 'this' object)
(this->*ptr)();

```

This is useful for creating **Dispatch Tables**, allowing you to call different methods based on a key (like a string level) without a massive `if/else` chain.

---

## Exercises

### Exercise 00: BraiiiiiiinnnzzzZ

**Goal:** Understand the difference between Stack and Heap allocation.

You must create a `Zombie` class and two functions:

1. **`newZombie` (Heap):** Creates a zombie using `new` and returns it. This zombie survives outside the function.
2. **`randomChump` (Stack):** Creates a zombie locally. It announces itself and dies immediately when the function ends.

**Key Learning:** Destructors are called automatically for stack objects when they go out of scope.

### Exercise 01: Moar Brainz!

**Goal:** Handle array allocation.

You must create a `zombieHorde` function that allocates `N` zombies in a single allocation.

* **Allocation:** Use `new Zombie[N]`.
* **Deallocation:** You **MUST** use `delete[]` (with brackets) to free the array. Using simple `delete` causes undefined behavior.

### Exercise 02: HI THIS IS BRAIN

**Goal:** Demystify References syntax.

You create a string, a pointer to it, and a reference to it. Then, print the addresses and values of all three.

* **Address:** `&string`, `pointer`, `&reference` (all should be the same).
* **Value:** `string`, `*pointer`, `reference` (all should be the same).

### Exercise 03: Unnecessary Violence

**Goal:** Learn when to use Pointers vs References in class design.

You have two classes, `HumanA` and `HumanB`, that hold a `Weapon`.

* **`HumanA` (Reference):** Takes the weapon in the constructor. Since references *must* be initialized and cannot be null, HumanA is always armed.
* **`HumanB` (Pointer):** Does not take a weapon in the constructor. Since pointers *can* be null, HumanB can start unarmed and pick up a weapon later (`setWeapon`).

### Exercise 04: Sed is for Losers

**Goal:** Create a file replacement tool (like `sed`) using C++ file streams.

**Logic:**

1. Open input file. Check if valid.
2. Create output file (`filename.replace`).
3. Read content.
4. Find `s1` and replace with `s2` using `std::string` methods (`find`, `erase`, `insert` or `substr`).
5. Write to output.

**Constraint:** You cannot use `std::string::replace`. You must implement the logic manually.

### Exercise 05: Harl 2.0

**Goal:** Use Pointers to Member Functions to eliminate `if/else` chains.

Harl complains at 4 levels: `DEBUG`, `INFO`, `WARNING`, `ERROR`.
Instead of checking `if (level == "DEBUG")`, you should use an array of strings and an array of function pointers.

* Find the index of the level in the string array.
* Call the function at the corresponding index in the function pointer array.

---

**Project completed as part of the 42 School Common Core curriculum.**