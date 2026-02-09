# Wallet Transaction Control System

This repository contains a Java-based system designed to control and process
wallet transactions using a structured and extensible rule execution approach.

The project currently focuses on **transaction flow control and validation**
and does not include token-based, role-based, or tax calculation logic.

---

## 🚀 Current Features
- Wallet transaction request handling
- Rule-based transaction validation framework
- Modular and extensible design
- Clear separation of responsibilities
- Utility helpers for transaction processing

---

## 🧱 Architecture Overview
The system follows a simple layered design:

- **Controller / Entry Layer**
  - Accepts transaction input
- **Service Layer**
  - Coordinates transaction processing
- **Rule Layer**
  - Executes validation and control rules
- **Utility Layer**
  - Common reusable logic

---

## ⚙️ Rule Execution Flow
1. Transaction request is received
2. Input data is validated
3. Applicable rules are executed sequentially
4. Each rule decides whether processing can continue
5. Final transaction status is returned

---

## 📦 Project Structure
src/main/java
├── controller
├── service
├── rules
├── util
└── model


---

## 🧪 Example Scenario
- User initiates a wallet transaction
- System validates the transaction data
- Control rules are applied
- Transaction is either accepted or rejected
- Response is returned to the caller

---

## 🛠 Technologies Used
- Java
- Object-Oriented Design
- Custom Rule Execution Pattern
- BigDecimal for monetary handling

---

## 📌 Current Scope
This project **does not currently implement**:
- Token-based payments
- Role-based pricing or margin logic
- GST or TCS calculation
- Database persistence
- User interface

These may be added in future versions.

---

## 👤 Maintainer
**Govindavasan R**  
GitHub: https://github.com/vijaybala16862
