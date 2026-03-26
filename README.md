# Device Inheritance Program (C++)

## Description

This program demonstrates basic **inheritance in C++** using electronic devices.

A base class `Device` is created to store common information like brand and model.
Two derived classes, `Smartphone` and `Laptop`, extend the base class by adding their own specific properties.

---

## Classes

### Device (Base Class)

* `brand` – device brand
* `model` – device model

### Smartphone (Derived Class)

* Inherits from `Device`
* Adds:

  * `os` – operating system
  * `screenSize` – screen size in inches
* Has a method to print smartphone details

### Laptop (Derived Class)

* Inherits from `Device`
* Adds:

  * `ram` – memory in GB
  * `cpu` – processor type
* Has a method to print laptop details

---

## How It Works

* Objects of `Smartphone` and `Laptop` are created in `main()`
* Each object calls its `print()` function to display details

---

## Example Output

Smartphone:
Apple iPhone 13
OS: iOS
Screen: 6.1 inches

Laptop:
Lenovo IdeaPad
RAM: 8 GB
CPU: Intel i5

---

## How to Run

1. Copy the code into a C++ compiler (e.g., OnlineGDB)
2. Click **Run**
3. View output in the console

---

## Concepts Used

* Classes and Objects
* Inheritance
* Constructors
* Function methods
