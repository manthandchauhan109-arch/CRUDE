# 🗄️ Schoolmanthan with MySQL (CRUD App)

A **Create, Read, Update, and Delete (CRUD)** web application built with Python, [Streamlit](https://streamlit.io/), and MySQL (`mysql-connector-python`).

## Features

- **Database Connection & Auto-Table Setup**: Connects to the `schoolmanthan` MySQL database and automatically creates the `users` table (`id`, `name`) if it does not exist.
- **Sidebar CRUD Navigation**:
  - **Create**: Add a new user record with empty-input validation.
  - **Read**: View all records stored in the `users` table.
  - **Update**: Update an existing user's name by their `id`.
  - **Delete**: Remove a user record by their `id`.

## Project Structure

```text
CRUDE/
├── main.py           # Main Streamlit CRUD application
├── requirements.txt  # Python dependencies
├── .gitignore        # Git ignore rules
└── README.md         # Project documentation
```

## Prerequisites

- Python 3.8+
- MySQL Server running on `localhost`
- `streamlit`
- `mysql-connector-python`

## Database Setup

Create the database in MySQL before running the app (the `users` table is created automatically on startup):

```sql
CREATE DATABASE IF NOT EXISTS schoolmanthan;
```

> **Note:** Update `host`, `user`, `password`, and `database` in `main.py` to match your local MySQL credentials.

## Installation & Running Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/manthandchauhan109-arch/CRUDE.git
   cd CRUDE
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Streamlit app**
   ```bash
   streamlit run main.py
   ```

4. Open the local URL shown in your terminal (usually `http://localhost:8501`) in a browser.

## Code Overview (`main.py`)

- **Database setup**: Connects via `mysql.connector.connect(...)` and executes `CREATE TABLE IF NOT EXISTS users (...)`.
- **`main()`**: Renders the Streamlit title and sidebar selectbox (`Create`, `Read`, `Update`, `Delete`) to execute parameterized SQL queries against `users`.
