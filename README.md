# 📝 To_Do_List Project (PostgreSQL)

A simple **to-do list web application** built using **Node.js, Express, EJS, and PostgreSQL**.  
Users can add, edit, and delete tasks with persistent storage using a database.

---

## 🚀 Features

- Add new tasks
- Edit existing tasks
- Delete tasks
- Persistent storage using PostgreSQL
- Clean RESTful routes
- Environment variable support using dotenv

---

## 🛠️ Tech Stack

- **Backend:** Node.js, Express
- **Database:** PostgreSQL
- **Templating Engine:** EJS 
- **ORM/Client:** pg
- **Other Tools:** dotenv, nodemon

---

## 📂 Project Structure

```
TO_DO_LIST PROJECT/
│
├── public/
│ ├── assets/
│ │ └── icons/
│ │ ├── check-solid.svg
│ │ └── pencil-solid.svg
│ └── styles/
│ └── main.css
│
├── views/
│ ├── partials/
│ │ ├── header.ejs
│ │ └── footer.ejs
│ └── index.ejs
│
├── .env # Environment variables (ignored by Git)
├── .gitignore
├── index.js # Main server file
├── package.json
├── package-lock.json
└── queries.sql # SQL queries & table creation
```
