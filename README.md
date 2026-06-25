# MediQueue

> 📌 **Project Status:** Temporarily paused. Main focus has shifted to a time-sensitive seminar project. Updates will resume soon.

MediQueue is a backend application for managing medical appointments between doctors and patients. It is designed to simulate a real-world scheduling system, focusing on clean architecture, secure access, and scalable API design.

---

## 🎯 Project Goals

* **Structured System:** Provide a structured system for managing doctor–patient appointments.
* **RESTful APIs:** Implement RESTful APIs following best practices.
* **Core CRUD:** Handle core operations such as creating, updating, and deleting appointments.
* **Security First:** Ensure secure access through authentication and authorization.
* **Real-world Modeling:** Model real-world relationships between users and appointments.

---

## ⚙️ Features

* **Appointment Management:** Create, update, and delete appointments (CRUD operations).
* **Role-Based Access:** Distinct capabilities for different user types (e.g., doctors and patients).
* **Scheduling:** Efficient appointment scheduling and management.
* **Robustness:** Input validation and comprehensive error handling.
* **Scalability:** Built with a scalable backend structure.

---

## 🛠️ Tech Stack

* **Language:** Java 21
* **Framework:** Spring Boot
* **Security:** Spring Security
* **Database:** PostgreSQL
* **Build Tool:** Maven

---

## 🧱 Architecture Overview

The application follows a standard layered architecture pattern:

* 🌐 **Controller Layer** – Handles HTTP requests and responses.
* ⚙️ **Service Layer** – Contains core business logic.
* 🗄️ **Repository Layer** – Handles database interactions.
* 📦 **Entity Layer** – Defines core data models.

---

## 🔐 Security

* Authentication implemented using **Spring Security**.
* Role-based authorization (**Doctor / Patient**).
* Protected API endpoints based on user roles.

---

## 🚀 Future Improvements

* [ ] Support for remote consultations (video calls).
* [ ] Integration with frontend client (full-stack version).
* [ ] Notification system for appointment reminders.
* [ ] Advanced filtering and search (by date, doctor, etc.).

---

## 🔗 Repository

* **GitHub:** [haris-p-dev/MediQueue](https://github.com/haris-p-dev/MediQueue)