# 🚀 Digital Agency — MERN Stack Internship Project

A modern and fully responsive MERN Stack landing page built as part of an internship assignment.

This project demonstrates:

* Modern frontend UI design
* Responsive layouts
* Smooth animations
* REST API integration
* MongoDB database connectivity
* Full-stack MERN architecture
* Admin dashboard for submitted contact inquiries

---

# 📌 Features

## 🌐 Frontend Features

* Modern glassmorphism navbar
* Responsive Hero Section
* Services showcase section
* Dynamic Technology Stack tabs
* Contact form with validation
* Toast notifications
* Framer Motion animations
* Fully responsive design
* Dark modern UI

---

## ⚙️ Backend Features

* Express.js REST APIs
* MongoDB Atlas integration
* Contact form data storage
* Data validation
* Fetch all contact inquiries API

---

## 📊 Admin Dashboard

A dedicated admin route:

```txt
/admin
```

Features:

* Fetches all submitted contact data
* Displays inquiries in a responsive table
* Sorted by latest submissions

---

# 🛠️ Tech Stack

## Frontend

* React.js
* Vite
* Tailwind CSS
* Framer Motion
* React Icons
* React Toastify
* Axios

---

## Backend

* Node.js
* Express.js
* MongoDB Atlas
* Mongoose
* dotenv
* cors

---

# 📂 Project Structure

```txt
PROJECT/
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── .gitignore
│   ├── package.json
│   └── server.js
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   │
│   ├── .gitignore
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

---

# 🔗 API Endpoints

## POST Contact Form

```http
POST /api/contact
```

### Request Body

```json
{
  "fullName": "John Doe",
  "email": "john@example.com",
  "description": "Need a business website"
}
```

---

## GET All Contact Data

```http
GET /api/contact/getContactInfo
```

Returns all stored contact inquiries.

---

# 📦 Installation & Setup

## 1️⃣ Clone Repository

```bash
git clone <your-repository-link>
```

---

# Backend Setup

## 2️⃣ Navigate To Backend

```bash
cd backend
```

## 3️⃣ Install Dependencies

```bash
npm install
```

## 4️⃣ Create .env File
PORT=5000
MONGO_URI=mongodb+srv://nar345982_db_user:vGkJ162o6kXLO0jN@userdataquery.tgbsg53.mongodb.net/?appName=userdataquery

## 5️⃣ Run Backend

```bash
npm run dev
```

---

# Frontend Setup

## 6️⃣ Navigate To Frontend

```bash
cd frontend
```

## 7️⃣ Install Dependencies

```bash
npm install
```

## 8️⃣ Run Frontend

```bash
npm run dev
```

---

# 📸 Screenshots

## Hero Section

![Hero Section](./screenshots/Hero.png)


---

## Services Section

![Services](./screenshots/services.png)

---

## Technology Stack Section

![Technology](./screenshots/Tech.png)
---

## Contact Section

![Cintact](./screenshots/Contact.png)

---

## Admin Dashboard

![Admin Dashboard](./screenshots/admin.png)


---

## MongoDB Database

![MongoDB Database](./screenshots/MongoDB.png)

---

# 🌍 Deployment

## Frontend Deployment

Vercel

## Backend Deployment

Render

## Database

MongoDB Atlas

---

# 👨‍💻 Author

**Arnav Pareek**

B.Tech CSE Student | MERN Stack Learner

---

# 📜 License

This project was built for internship assignment and educational purposes.
