# 🚗 Parking Lot System in Java

## 📌 Overview
This project simulates a **Parking Lot System** in Java, demonstrating **OOP concepts** such as **Encapsulation, Inheritance, Polymorphism, and Abstraction**.  
The parking lot has limited slots, supports multiple vehicle types, calculates parking charges, and tracks total revenue.

## 🛠 Features
- Limited parking slots (fixed capacity).
- Supports **Car, Bike, and Truck** vehicle types.
- Each vehicle has different **parking charges**.
- Only one vehicle per slot.
- Tracks:
  - Parked vehicle information
  - Available slots
  - Total revenue collected
- Uses **arrays/custom logic** instead of built-in collections.
- Demonstrates **core OOP principles**:
  - **Encapsulation** → Data hiding with getters and setters.
  - **Inheritance** → Vehicle as base class, Car/Bike/Truck as subclasses.
  - **Polymorphism** → Different parking charges based on vehicle type.
  - **Abstraction** → Abstract `Vehicle` class defining shared properties.

## 🏗 Design
- **Vehicle (Abstract Class)** → Base class for all vehicle types.
- **Car, Bike, Truck (Subclasses)** → Extend Vehicle and define charges.
- **ParkingLot** → Manages slots, parking, leaving, and revenue.
- **Main (Simulation Class)** → Runs the parking lot system with test cases.

## 📚 OOP Concepts Used
- **Encapsulation** → Private fields for vehicle details and slot management.
- **Inheritance** → Car, Bike, and Truck extend Vehicle.
- **Polymorphism** → Different charges via overridden methods.
- **Abstraction** → Abstract Vehicle class defines structure for all vehicles.
