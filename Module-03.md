# CPP Module 03

**Welcome to Module 03: Inheritance.**

If **Module 02** was about *mathematical precision and bits*, **Module 03** is about **Code Architecture and Reusability**.

Here, you stop "copy-pasting" code and start designing intelligent class hierarchies. The theme is fun: you will create a family of robots (the "Traps" from the game *Borderlands*).

## Table of Contents

* [Overview]()
* [Key Concepts]()
* [Exercises Walkthrough]()

---

## Overview

This module is divided into exercises that tell an evolutionary story:

1. **Ex00 (ClapTrap):** The base class. Focuses on strict encapsulation and resource logic.
2. **Ex01 (ScavTrap):** The first heir. Introduces `protected`, constructor chaining, and the vital **Virtual Destructor**.
3. **Ex02 (FragTrap):** The second heir. Focuses on hierarchy consolidation and specialization.

---

## Key Concepts

### The Great Mental Leap

In C so far, every struct/class was an isolated island.

* **Before:** If you wanted a `SuperRobot` that did everything `Robot` did but better, you had to copy-paste all the code.
* **Now:** You simply say: "The `SuperRobot` **IS A** `Robot`". It inherits everything automatically.

### Access Modifiers: Protected

In Ex00, we used `private`. In Ex01, we discover that `private` is too restrictive for inheritance.

* **`private`**: "Only I (the class) can touch this."
* **`protected`**: "I and my children (derived classes) can touch this."
* **`public`**: "Everyone can touch this."

By changing attributes to `protected`, derived classes like `ScavTrap` can directly modify inherited stats (HP, Damage) without needing public setters.

### Construction & Destruction Chain

C++ follows a strict order to ensure memory is managed correctly. Imagine building a house:

* **Construction (Parent to Child):**
When you create a `ScavTrap`, C++ first builds the foundation (`ClapTrap`) and only then builds the extension (`ScavTrap`).
* *Order:* `ClapTrap()`  `ScavTrap()`


* **Destruction (Child to Parent):**
When the object dies, the process is reversed. First, we demolish the extension (`~ScavTrap`), then the foundation (`~ClapTrap`).
* *Order:* `~ScavTrap()`  `~ClapTrap()`



### Virtual Destructors

This is the most critical concept for memory safety in this module.

* **The Scenario:** You have a pointer to the *Base* class pointing to a *Derived* object.
```cpp
ClapTrap* ptr = new ScavTrap();
delete ptr;

```


* **Without `virtual`:** The compiler sees a `ClapTrap` pointer. It calls `~ClapTrap()` and **ignores** `~ScavTrap()`. The child's resources are never freed (Memory Leak).
* **With `virtual`:** The compiler checks the *actual* type of the object at runtime. It calls `~ScavTrap()` first, then `~ClapTrap()`.

### Shadowing

A common pitfall is redeclaring variables in the child class.

* **The Error:** Declaring `std::string _name;` inside `ScavTrap.hpp` when `ClapTrap` already has it.
* **The Result:** The child has a *new* variable that "shadows" (hides) the parent's variable. The parent initializes its own `_name`, but the child tries to read the empty new one.
* **The Fix:** Never redeclare inherited attributes. Use the ones already provided by the parent.

---

## Exercises Walkthrough

### Ex 00: ClapTrap (The Ancestor)

**Goal:** Create the base class with strict encapsulation.

* **Logic Constraints:** Actions (`attack`, `repair`) cost 1 Energy Point. If HP or Energy is 0, the robot cannot act.
* **The `unsigned int` Trap:** Attributes are `unsigned`, meaning they cannot be negative.
* *Problem:* If you have 5 HP and take 10 damage, `5 - 10` results in a huge number (4 billion+) due to underflow.
* *Solution:* Manual check in `takeDamage`:
```cpp
if (amount >= _hitPoints) _hitPoints = 0;
else _hitPoints -= amount;

```

* **Abstraction:** The `attack` method receives a string target, not an object. It describes the action but doesn't mechanically reduce the target's HP (that's the `main`'s job).

### Ex 01: ScavTrap (The Guardian)

**Goal:** Create the first derived class.

* **Inheritance:** `class ScavTrap : public ClapTrap`.
* **Specialization:**
* It starts with different stats: **100 HP, 50 Energy, 20 Damage**.
* It has a unique mode: `guardGate()`.


* **Implementation:**
* **Copy Constructor:** Must invoke the Base Copy Constructor in the initialization list.
* **Assignment Operator:** Must invoke the Base Assignment Operator explicitly (`ClapTrap::operator=(rhs)`).



### Ex 02: FragTrap (The Party Sibling)

**Goal:** Create a "sibling" class to ScavTrap.

* **Hierarchy:** Both `ScavTrap` and `FragTrap` inherit from `ClapTrap`, but they are independent of each other.
* **Specialization:**
* **Stats:** 100 HP, 100 Energy, 30 Damage.
* **Unique Ability:** `highFivesGuys()`.


* **Static Binding (Why "ClapTrap attacks"?):**
* In Ex02, `FragTrap` does **not** override the `attack()` function.
* When you call `frag.attack()`, the compiler uses the parent's implementation.
* *Result:* The message says "ClapTrap attacks", but the **damage value** used is 30 (because the FragTrap constructor updated the shared `_attackDamage` variable).


---
 
**Project completed as part of the 42 School Common Core curriculum.**