# 🏥 MedX Hospital

**A Modern Full-Stack Hospital Management Web Application**



MedX Hospital is a full-stack hospital management web application designed to simplify patient management and online appointment booking. It provides a responsive interface where patients can register, log in, manage their profiles, book appointments, and track or cancel their appointments.



🌐 **Live Demo:** [https://medxhospital.netlify.app/](https://medxhospital.netlify.app/)

---

## ✨ Features

### Patient Authentication

- Patient Registration
- Secure Patient Login
- JWT-Based Authentication
- Password Hashing using bcrypt.js
- Protected API Routes

### Patient Dashboard

- Personalized Patient Dashboard
- Patient Profile Management
- View Patient Information
- Appointment Statistics

### Appointment Management

- Book Doctor Appointments
- View All Booked Appointments
- Track Appointment Status
- Update Appointments
- Cancel Appointments

### User Interface

- Modern and Clean Design
- Responsive Layout
- Easy Navigation
- User-Friendly Dashboard

---

## 🛠️ Tech Stack

| Technology | Purpose                       |
| ---------- | ----------------------------- |
| HTML5      | Website Structure             |
| CSS3       | Styling and Responsive Design |
| JavaScript | Frontend Functionality        |
| Node.js    | Backend Runtime               |
| Express.js | REST API Development          |
| MongoDB    | Database                      |
| Mongoose   | Database Management           |
| JWT        | Authentication                |
| bcrypt.js  | Password Security             |
| Netlify    | Frontend Deployment           |
| Render     | Backend Deployment            |

---

## 📂 Project Structure
```
MedX-Hospital/
│
├── Login/
│   ├── login.html
│   ├── login.css
│   └── login.js
│
├── Signup/
│
├── Dashboard/
│   ├── dashboard.html
│   ├── dashboard.css
│   └── dashboard.js
│
├── css/
├── js/
├── images/
├── index.html
│
└── Backend/
    ├── models/
    ├── middleware/
    ├── server.js
    ├── package.json
    └── .env
```

---

## 🔗 API Endpoints

| Method | Endpoint                       | Description              |
| ------ | ------------------------------ | ------------------------ |
| POST   | `/api/auth/signup`             | Patient Registration     |
| POST   | `/api/auth/login`              | Patient Login            |
| GET    | `/api/patient/profile`         | Get Patient Profile      |
| POST   | `/api/appointments`            | Book Appointment         |
| GET    | `/api/appointments`            | Get Patient Appointments |
| PATCH  | `/api/appointments/:id`        | Update Appointment       |
| PATCH  | `/api/appointments/:id/cancel` | Cancel Appointment       |

Protected endpoints require JWT authentication.

---

## ⚙️ Installation & Setup

### 1. Clone Repository
```
git clone https://github.com/aashuyadavv/MedX-Hospital.git
```

### 2. Open Backend Folder
```
cd MedX-Hospital/Backend
```

### 3. Install Dependencies
```
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the Backend folder:
```
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
JWT_EXPIRES_IN=1d
```

### 5. Start Backend Server
```
npm run dev
```

Backend runs at:
```
http://localhost:5000
```

Open `index.html` using Live Server to run the frontend.

---

## 🔐 Security

- Passwords are hashed before database storage.
- JWT authentication protects private routes.
- Patient data is retrieved using authenticated requests.
- Environment variables are used for sensitive configuration.

---

## 🚀 Deployment

- **Frontend:** Netlify
- **Backend:** Render
- **Backend URL:** https://medx-hospital.onrender.com
- **Database:** MongoDB Atlas

---

## 👨‍💻 Developer

**Aashish Yadav**

- GitHub: [https://github.com/aashuyadavv](https://github.com/aashuyadavv)
- LinkedIn: [https://linkedin.com/in/aashish-yadav-54b68b2a7/](https://linkedin.com/in/aashish-yadav-54b68b2a7/)
- Portfolio Project: MedX Hospital

---

## 📌 Future Improvements

- Admin Dashboard
- Doctor Management
- Online Payment Integration
- Email Notifications
- Medical Records Management
- Appointment Reminders

---

⭐ If you find this project interesting, consider giving the repository a star!



**Built with ❤️ by Aashish Yadav**