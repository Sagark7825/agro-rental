# 🌾 Agro Rental Platform

A full-stack web application that enables **farmers to rent agricultural equipment from owners**, with an **admin verification system** to ensure trust and security.

---

## 📌 Overview

Agro Rental solves the problem of expensive farming machinery by creating a **rental marketplace**:

* 🚜 Owners list their equipment
* 🌱 Farmers rent equipment when needed
* 🛡 Admin verifies users to maintain authenticity

---

## 👥 User Roles

### 🛡 Admin

* Verifies Farmers and Owners
* Approves or rejects registrations
* Manages users and equipment
* Monitors bookings and system activity

### 🚜 Owner

* Adds and manages equipment
* Updates or deletes listings
* Views booking requests
* Manages availability

### 🌱 Farmer

* Browses equipment
* Books equipment
* Views booking history
* Interacts with verified owners

---

## 🚀 Features

* Role-based authentication (Admin / Owner / Farmer)
* Equipment listing & management
* Booking system
* Admin verification system
* Secure login & signup
* Image upload support (equipment images)

---

## 🧱 Tech Stack

### 🌐 Frontend

* React.js
* HTML5
* CSS3
* JavaScript (ES6+)

### ⚙ Backend

* Node.js
* Express.js

### 🗄 Database

* MongoDB

### 🔐 Authentication & Security

* JWT (JSON Web Tokens)
* bcrypt (password hashing)
* dotenv (environment variables)

### 📦 Libraries & Tools

* Axios
* Mongoose

---

## 📂 Project Structure

```bash
agri-rental/
│
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   ├── adminController.js
│   │   ├── authController.js
│   │   ├── bookingController.js
│   │   ├── equipmentController.js
│   │   └── reviewController.js
│   ├── middleware/
│   │   └── authMiddleware.js
│   ├── models/
│   │   ├── Booking.js
│   │   ├── Equipment.js
│   │   ├── Review.js
│   │   └── User.js
│   ├── routes/
│   │   ├── adminRoutes.js
│   │   ├── authRoutes.js
│   │   ├── bookingRoutes.js
│   │   ├── equipmentRoutes.js
│   │   └── reviewRoutes.js
│   ├── uploads/
│   ├── .env
│   ├── package.json
│   └── server.js
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── EquipmentCard.jsx
│   │   │   ├── EquipmentCard.css
│   │   │   ├── Navbar.jsx
│   │   │   └── Navbar.css
│   │   ├── context/
│   │   │   └── AuthContext.jsx
│   │   ├── pages/
│   │   │   ├── admin/
│   │   │   ├── farmer/
│   │   │   ├── owner/
│   │   │   ├── Home.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── Home.css
│   │   │   └── Auth.css
│   │   ├── utils/
│   │   │   └── api.js
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── index.js
│   ├── package.json
│
├── .gitignore
├── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone Repository

```bash
git clone https://github.com/Sagark7825/agro-rental.git
cd agro-rental
```

---

### 2️⃣ Install Dependencies

#### Backend

```bash
cd backend
npm install
```

#### Frontend

```bash
cd frontend
npm install
```

---

### 3️⃣ Setup Environment Variables

Create a `.env` file inside **backend/**:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

---

## ▶️ Run the Project

### 🔹 Start Backend (Development Mode)

```bash
cd backend
npm run dev
```

### 🔹 Start Frontend

```bash
cd frontend
npm run dev
```

---

## 🌐 API Overview

| Method | Endpoint           | Description             |
| ------ | ------------------ | ----------------------- |
| POST   | /api/auth/register | Register user           |
| POST   | /api/auth/login    | Login                   |
| GET    | /api/equipment     | Get equipment           |
| POST   | /api/equipment     | Add equipment (Owner)   |
| POST   | /api/bookings      | Book equipment (Farmer) |
| GET    | /api/admin         | Admin operations        |

---

## 🔐 Security Practices

* Passwords hashed using bcrypt
* JWT-based authentication
* Role-based authorization
* `.env` used for sensitive data
* `.env` excluded via `.gitignore`

---

## 📸 Screenshots

*Add screenshots of your UI here*

---

## 🧪 Future Improvements

* 💳 Payment integration (Razorpay / Stripe)
* ⭐ Ratings & Reviews system
* 📱 Mobile responsiveness
* 🔔 Notifications system

---

## 👨‍💻 Author

**Sagar Khandagale**
GitHub: https://github.com/Sagark7825

---

## ⭐ Contributing

Contributions are welcome! Feel free to fork this repository and submit a pull request.

---

## 📜 License

This project is licensed under the MIT License.
