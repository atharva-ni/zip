# Libra - Automated Library Management System

> **Context for AI Assistants**: This project is a full-stack automated library system connecting a React frontend, FastAPI backend, ML recommendation engine, and **physical hardware (Robots/Smart Bins)** for book management.

## 📖 Project Overview

Libra is an intelligent, automated library management solution. It goes beyond traditional management by integrating:
1.  **Robotic/Hardware Interface**: Smart bins and robots for automated book issuing and returning.
2.  **NFC Integration**: Physical interaction with books via NFC tags.
3.  **Machine Learning**: Content-based filtering for intelligent book recommendations.
4.  **Modern Web Interface**: A glassmorphism-styled React dashboard for students and admins.

## 🏗️ System Architecture

For analysis and context, the system is composed of three primary subsystems:

### 1. The Frontend (`Libra_Automated_Library/`)
-   **Tech**: React, Vite, Tailwind CSS.
-   **Role**: User interface for Students (search, request, dashboard) and Admins (inventory, robot status).
-   **Hardware Bridge**: Communicates with the simulated or actual hardware status endpoints.

### 2. The Backend (`Backend/`)
-   **Tech**: FastAPI (Python), Prisma ORM, SQLite/PostgreSQL.
-   **Role**: Central orchestration.
    -   **Auth**: JWT/OAuth2.
    -   **Hardware Logic**: Endpoints to trigger robot actions and read bin sensors.
    -   **Data**: Manages Users, Books, Allocations, and Hardware States.

### 3. The Recommendation Engine (`Recommendation_Model/`)
-   **Tech**: Scikit-learn, Pandas, TF-IDF.
-   **Role**: Analyzes book titles and metadata to suggest similar books.
-   **Integration**: Called by the Backend to fetch recommendations for students.

---

## 🤖 Hardware & Physical Interaction

This system is designed to interact with physical library infrastructure.

### Issuing a Book
1.  **Request**: Student requests a book via the Web Dashboard.
2.  **Allocation**: Backend allocates specific hardware (Bin/Robot) to retrieve the book.
3.  **Retrieval**: The physical robot navigates to the shelf.
4.  **Dispense**: The book is dispensed to the student.
5.  **NFC Scan**: The book's NFC tag is scanned at the counter to confirm checkout.

### Returning a Book
1.  **NFC Scan**: User scans the book at the "Return Station".
2.  **Validation**: System verifies the book identity via NFC.
3.  **Bin Assignment**: The Smart Bin opens to accept the book.
4.  **Inventory Update**: Backend updates the inventory status to "Available".

---

## 📂 Project Structure Map

```text
root/
├── Backend/                      # FastAPI Server
│   ├── app/
│   │   ├── main.py               # App entry point
│   │   ├── books.py              # Book CRUD operations
│   │   ├── student.py            # Student-specific logic
│   │   ├── allocations.py        # Hardware/Robot allocation logic
│   │   └── ml/                   # ML Model integration wrappers
│   ├── prisma/                   # Database Schema
│   └── seed_books.py             # Data population script
│
├── Libra_Automated_Library/      # React Frontend
│   ├── src/
│   │   ├── pages/                # UI Pages (StudentDashboard, AdminPanel)
│   │   ├── components/           # Reusable UI (Forms, Cards)
│   │   └── utils/api.js          # API Connector
│
└── Recommendation_Model/         # ML Research & Logic
    ├── recommender_system.py     # Core TF-IDF algorithm
    ├── main.py                   # CLI for testing models
    └── enhanced_library_data.csv # Training dataset
```

---

## 🚀 Setup & Installation

### 1. Backend (FastAPI)
```bash
cd Backend
# Install python dependencies
pip install -r requirements.txt
# Setup Database
prisma generate
prisma db push
# Run Server
uvicorn app.main:app --reload
```

### 2. Frontend (React)
```bash
cd Libra_Automated_Library
# Install node dependencies
npm install
# Run Dev Server
npm run dev
```

---

## 🧠 Developers / AI Context

If you are an AI assistant analyzing this code, please note:

-   **Data Flow**: Frontend -> REST API (FastAPI) -> Prisma/DB + ML Service.
-   **Hardware Abstraction**: The `allocations` module in the backend likely acts as the software twin for the physical robots. Look for strict state management here (e.g., `ALLOCATED`, `RETRIEVED`, `DISPENSED`).
-   **ML Pipeline**: The recommendation model computes similarity on the fly or pre-computes matrices. When debugging recommendations, check `Recommendation_Model/recommender_system.py` for logic and `Backend/app/ml/` for integration.
-   **Key Entities**:
    -   `User` (Student/Admin)
    -   `Book` (Physical asset)
    -   `Allocation` (The link between a User, a Book, and the Hardware action)

## 🔐 Default Credentials (Dev)
-   **Admin**: `admin@library.edu` / `admin123`
