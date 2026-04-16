# 🚗 Gestion d’un Parc de Véhicules

![C++](https://img.shields.io/badge/C++-17-blue?logo=c%2B%2B)
![License](https://img.shields.io/badge/License-MIT-green)
![Build](https://img.shields.io/badge/Build-Passing-brightgreen)
![Tests](https://img.shields.io/badge/Tests-100%25_Passing-success)
![Code Style](https://img.shields.io/badge/Code%20Style-Modern%20C%2B%2B-orange)
![Status](https://img.shields.io/badge/Status-Production--Ready-success)
![Version](https://img.shields.io/badge/Version-1.0.0-blue)

> 💡 **Enterprise-grade Vehicle Fleet Management System built in C++ with advanced OOP, intelligent reservation engine, and production-level architecture**

---

# 🧭 Project Overview

This project is a **fully interactive fleet management system** developed in **modern C++**, simulating a real-world enterprise application.

It allows:

- 🚘 Managing vehicles (Cars, Trucks, Motorcycles)
- 👤 Managing clients
- 📅 Handling reservations with conflict detection
- 📊 Generating statistics and insights

---

# 🎯 Problem Solved

Fleet management is complex:
- Reservation conflicts
- Availability tracking
- Client management
- Operational visibility

👉 This system solves all of these with a **robust, scalable architecture**

---

# 🏗️ System Architecture

## Core Classes

### 🚘 Vehicule (Abstract Class)
- Defines common attributes
- Virtual function:
```cpp
virtual void afficherDetails() = 0;
```

### 🚗 Derived Classes
- Voiture
- Camion
- Moto

👉 Uses **polymorphism for flexibility**

---

### 👤 Client
- Stores client data
- Unique identification

---

### 📅 Reservation
- Links client + vehicle + dates
- Handles booking lifecycle

---

### 🧠 ParcVehicules (Core Engine)
- Central management system
- Handles:
  - Vehicles
  - Clients
  - Reservations

---

# ⚙️ Core Functionalities

## 🚘 Vehicle Management
- Add new vehicles dynamically
- Type-specific attributes
- Availability tracking

---

## 📅 Reservation System

### createReservation()
- Checks availability
- Prevents conflicts
- Throws exception if invalid

### confirm()
- Locks vehicle (not available)

---

## 🔍 Search System

- Search available vehicles
- Filter by type
- Find by registration

---

## 👤 Client Management

- Add new client
- Retrieve existing client

---

## 📊 Statistics

- Available vehicles
- Total reservations
- Revenue estimation

---

## ❌ Cancellation

- Delete reservation
- Automatically free vehicle

---

## 📆 Date Handling

- Custom class: DateReservation
- Duration calculation
- Pricing base

---

## ⚠️ Exception Handling

Handles:
- Invalid input
- Booking conflicts
- Logical errors

---

# 🧠 Advanced Concepts

- OOP (Encapsulation, Inheritance, Polymorphism)
- Smart pointers (shared_ptr)
- Dynamic casting
- Exception handling
- Modular architecture

---

# 🖥️ CLI Interface

- Interactive menu
- Secure input handling
- User-friendly navigation

---

# 🚀 Installation

## Compile

```bash
g++ -std=c++17 GestionParcVehicules.cpp -o gestion_parc
```

## Run

```bash
./gestion_parc
```

---

# 🐳 Docker

## Build

```bash
docker build -t gestion-parc .
```

## Run

```bash
docker run -it gestion-parc
```

---

# 📂 Project Structure

```
📁 gestion-parc-vehicules/
├── GestionParcVehicules.cpp
├── README.md
├── Dockerfile
├── tests/
└── docs/
```

---

# 🔥 Why This Project Is Impressive

## 🚀 Full Pipeline System
Input → Processing → Validation → Output

---

## 🏗️ Production Architecture
- Clean design
- Scalable system
- Extendable modules

---

## 🧠 Intelligent System
- Conflict resolution
- Real-time state management
- Decision logic

---

## 🤖 AI-Ready
Future extensions:
- Prediction models
- Optimization algorithms
- Smart pricing

---

# 📈 Future Improvements

- Web interface
- Database integration
- REST API
- Authentication system
- AI analytics

---

# 👤 Author

Khalid Morjane  
AI & Data Science Student  

---

# 📄 License

MIT License

---

# ⭐ Final Statement

> This project demonstrates **high-level software engineering skills**, combining **C++ expertise, system design, and real-world application logic**.
