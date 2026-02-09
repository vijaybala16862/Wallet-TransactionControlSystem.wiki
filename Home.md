Welcome to the Wallet-TransactionControlSystem wiki!
# Wallet Transaction Control System

This project is designed to control, validate, and process wallet-based transactions with
rule-driven logic such as limits, token usage, GST/TCS calculation, and role-based behavior.

---

## 🚀 Features
- Wallet-based transaction processing
- Token-based payment handling
- Rule engine driven validations
- GST & TCS calculation support
- Role-based margin & charge computation
- Modular and extensible architecture

---

## 🧱 Architecture Overview
The system follows a layered architecture:

- Controller Layer – Entry point for transaction requests
- Service Layer – Core business logic
- Rule Engine – Executes transaction rules
- Utility Layer – Common helpers & calculators

---

## 🔐 Token-Based Transaction Flow
1. User initiates a transaction
2. Token eligibility is validated
3. Token percentage is applied to transaction amount
4. Remaining amount follows normal payment flow
5. Rules validate limits, margins, and charges
6. Final payable amount is calculated

---

## 📊 GST & TCS Handling
- GST is applied only on charges
- TCS is calculated slab-wise
- Token amount is excluded from GST/TCS calculation
- Configurable via rule definitions

---

## 🛠 Technologies Used
- Java
- Spring Boot
- Rule Engine (Custom)
- BigDecimal for financial accuracy
- GitHub for version control

---

## 📁 Project Structure
src/main/java
├── controller
├── service
├── rules
├── util
└── model


---

## 🧪 Sample Use Case
- Wallet balance: ₹10,000
- Transaction amount: ₹5,000
- Token usage: 20%
- Token amount applied: ₹1,000
- Remaining ₹4,000 processed normally
- GST/TCS applied only on applicable charges

---

## 📌 Future Enhancements
- UI dashboard
- Database integration
- Audit & reporting module
- Configurable rule UI

---

## 👤 Maintainer
**Govindavasan**  
GitHub: https://github.com/vijaybala16862
