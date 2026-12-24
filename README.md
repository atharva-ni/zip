# Libra: Automated Library Management

The backend and recommendation engine of an automated college library: students request books, an admin approves, and borrowing
and returning are done by scanning a book's NFC tag.

## Features

- **Accounts**: student registration and login with JWT, and a separate admin role.
- **Book lifecycle**: available, requested, reserved, borrowed and returned, tracked per copy and shelf.
- **NFC borrow and return**: each book is identified by its tag.
- **History**: every allocation and transaction, with overdue books.
- **Recommendations**: similar titles found with TF-IDF and cosine similarity, and popular books per department. Departments are
  inferred from keywords in the title.

## Tech stack

Python, FastAPI, Prisma Client Python, MySQL, scikit-learn, pandas

## Getting started

Requires Python 3.10 or later and MySQL.

```bash
git clone https://github.com/atharva-ni/libra-library-system.git
cd libra-library-system/Backend
pip install -r requirements.txt
cp .env.example .env          # set DATABASE_URL and SECRET_KEY
prisma generate
prisma db push
python seed_books.py          # sample books
python create_admin_direct.py # admin account: set your own password in the script first
uvicorn app.main:app --reload # http://127.0.0.1:8000/docs
```

To try the recommender on its own:

```bash
cd Recommendation_Model
python main.py
```

## Project structure

```text
Backend/app/            API: authentication, books, allocations, students
Backend/prisma/         database schema and migrations
Recommendation_Model/   recommender and its dataset
```

The React front end and the robot and smart-bin hardware are not part of this repository.
