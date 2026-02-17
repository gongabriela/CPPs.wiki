# CPP Module 00

This is the very first module of the C++ curriculum. Its primary goal is to help you transition from the procedural paradigm of C to the **Object-Oriented Paradigm (OOP)** of C++.

You will learn to stop thinking in terms of "functions and structures" and start thinking in terms of "objects that interact with each other."

## Table of Contents

* [Overview](https://github.com/gongabriela/CPPs/wiki/_new#overview)
* [Key Concepts](https://github.com/gongabriela/CPPs/wiki/_new#key-concepts)
* [Exercises](https://github.com/gongabriela/CPPs/wiki/_new#exercises)



---

## Overview

This module introduces:

* **C++ Syntax:** The specific differences between C and C++.
* **Standard Input/Output:** Using the `<iostream>` library.
* **Classes:** The blueprint for creating objects.
* **Encapsulation:** Protecting data from unauthorized access.
* **Constructors:** How objects are initialized.

All exercises must be compiled with the **C++98 standard** using the flags: `-Wall -Wextra -Werror -std=c++98`.

---

## Key Concepts

### Namespaces

In C, if you have a function named `print` in two different libraries, you get a naming collision. C++ solves this with **Namespaces**. They create a "scope" for identifiers.

The standard library uses the `std` namespace. This is why we prefix standard functions with `std::`.

* **Correct:** `std::cout << "Hello";`
* **Avoid:** `using namespace std;` (This defeats the purpose of namespaces by dumping everything into the global scope, risking collisions).

### Input/Output Streams

Gone are `printf` and `scanf`. In C++, we treat input and output as "streams" of data.

* **`std::cout`**: Standard Output. We use the **insertion operator (`<<`)** to send data to the stream.
* **`std::cin`**: Standard Input. We use the **extraction operator (`>>`)** to pull data from the stream.
* **`std::endl`**: Inserts a newline character `\n` and flushes the stream buffer.

```cpp
int age;
std::cout << "Enter your age: ";
std::cin >> age;
std::cout << "You are " << age << " years old." << std::endl;

```

### Classes and Objects

A **Class** is a user-defined blueprint. It defines the attributes (variables) and behaviors (functions) that an entity possesses.
An **Object** is a specific instance of that class.

If `Car` is the class, then `myRedFerrari` is the object.

```cpp
class Employee {
    // Attributes and methods go here
};

```

### Access Modifiers

Access modifiers control "who" can see the members of a class.

1. **`private`**: Members are **only** accessible from within the class itself. This is the default in classes. We use this to hide sensitive data (Encapsulation).
2. **`public`**: Members are accessible from outside the class (e.g., in `main`). This is usually where we put methods that allow interaction with the object.
3. **`protected`**: Used in inheritance (Module 03). Accessible by the class and its children.

### Member Functions & The `this` Pointer

Functions defined inside a class are called **Member Functions** (or Methods). They describe the behavior of the object.

Inside every member function, there is a hidden pointer called `this`. It points to the specific object that called the function.

* If you call `objectA.func()`, inside `func`, `this` is the address of `objectA`.

---

## Exercises

### Exercise 00: Megaphone

**Goal:** Write a program that converts all arguments (`argv`) to uppercase and prints them.

**Key Learnings:**

* How to compile C++ code.
* Using `std::cout` for output.
* String manipulation: C++ strings are objects, but in Ex00 you usually deal with `char *` from argv. You can use `std::toupper` to convert characters.

**Example:**

```bash
$> ./megaphone "shhhhh... I think the students are asleep..."
SHHHHH... I THINK THE STUDENTS ARE ASLEEP...

```

---

### Exercise 01: My First Class (PhoneBook)

**Goal:** Create a specific "PhoneBook" program that behaves like a crappy 80s software. It must store up to 8 contacts.

**The Classes:**
You typically need two classes:

1. **`Contact`**: Represents a single person.
* Attributes: `firstName`, `lastName`, `nickname`, `phoneNumber`, `darkestSecret`.
* All attributes should be `private`! Use `public` "getters" and "setters" to access them.


2. **`PhoneBook`**: Represents the device.
* Attributes: An array of 8 `Contact` objects.



**The Loop (REPL):**
The program enters an infinite loop waiting for user input:

* **`ADD`**: Input a new contact.
* If the book is full (8 contacts), overwrite the oldest one.


* **`SEARCH`**: Display a list of saved contacts.
* Columns must be 10 characters wide, right-aligned, separated by pipes `|`.
* Text longer than 10 chars must be truncated and replaced with a dot (e.g., `Christopher` -> `Christophe.`).
* *Tip:* Use `<iomanip>` and `std::setw(10)`.


* **`EXIT`**: Quit the program and lose all data (since we don't use dynamic memory or files yet).

**Key Learnings:**

* **Static Arrays:** Managing a fixed array of objects `Contact contacts[8]`.
* **Input Handling:** Using `std::getline` to read strings with spaces.
* **Formatting:** Making the output look pretty with `std::setw`.
* **EOF handling:** What happens if the user presses `Ctrl+D`? The program should exit gracefully.

---

## Compilation

```bash
c++ -Wall -Wextra -Werror -std=c++98 megaphone.cpp -o megaphone
c++ -Wall -Wextra -Werror -std=c++98 main.cpp PhoneBook.cpp Contact.cpp -o phonebook

```

---

**Project completed as part of the 42 School Common Core curriculum.**