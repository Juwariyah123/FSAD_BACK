# Smart City Backend - Node.js + Express + MySQL

This is a separate backend folder for your Smart City React frontend.

## 1. Open backend folder in VS Code

```bash
cd smartcity-mysql-backend
```

## 2. Install packages

```bash
npm install
```

## 3. Create MySQL database and tables

Open MySQL Workbench / phpMyAdmin / terminal and run:

```sql
source sql/schema.sql;
```

Or copy-paste everything from `sql/schema.sql` and run it.

## 4. Create `.env` file

Copy `.env.example` and rename it to `.env`.

Update your MySQL password:

```env
PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=smartcity
```

## 5. Run backend

```bash
npm run dev
```

Backend runs on:

```text
http://localhost:5000
```

## API URLs for your frontend

### Signup
POST `http://localhost:5000/api/auth/signup`

Body:
```json
{
  "name": "Juwariyah",
  "email": "test@gmail.com",
  "password": "12345"
}
```

### Login
POST `http://localhost:5000/api/auth/login`

Body:
```json
{
  "email": "user@gmail.com",
  "password": "user123",
  "role": "user"
}
```

Admin:
```json
{
  "email": "admin@gmail.com",
  "password": "admin123",
  "role": "admin"
}
```

### Cities
GET `http://localhost:5000/api/cities`

POST `http://localhost:5000/api/cities`

### Issues
GET `http://localhost:5000/api/issues`

POST `http://localhost:5000/api/issues`

PUT `http://localhost:5000/api/issues/:id/status`

### Feedback
GET `http://localhost:5000/api/feedback`

POST `http://localhost:5000/api/feedback`

### Admin summary cards
GET `http://localhost:5000/api/admin/summary`

## Important frontend change

Your current frontend uses `localStorage`. To connect to MySQL, replace localStorage code with `fetch()` calls to these backend APIs.
