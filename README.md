# 🧩 Task Management Platform (MERN Stack)

A full-stack **Task Management Application** built using the **MERN stack** (MongoDB, Express.js, React.js, Node.js).  
It helps teams efficiently manage, track, and analyze their tasks with role-based access for **Admins** and **Users**.

---

## 🚀 Features

### 👑 Admin
- Login and manage all users.
- Create tasks and assign them to multiple members.
- Add or remove members/contributors even after assigning.
- Set task **priority** (Low, Medium, High) and **due date**.
- View task statistics:
  - Total tasks, Pending, In Progress, and Completed.
  - Interactive charts and graphs for visual insights.
- Manage assigned tasks via the **Manage Tasks** section.
- Download the **entire task report in Excel format**.

### 👤 Normal User
- Login and manage personal dashboard.
- View assigned tasks and their details.
- Update profile picture and personal details.
- Change task status (e.g., mark as completed or in progress).

---

## 🏗️ Tech Stack

**Frontend:** React.js, Axios, React Router, Chart.js  
**Backend:** Node.js, Express.js  
**Database:** MongoDB  
**Other Tools:** JWT Authentication, Multer (for profile uploads), XLSX (for Excel report)

---

## ⚙️ Setup Instructions

### 1. Clone the repository
```bash
git clone https://github.com/AyushSingh012/task-management-platform.git
cd task-management-platform
```

### 2. Install dependencies
Backend:
```bash
cd backend
npm install
```

Frontend:
```bash
cd ../frontend
npm install
```

### 3. Create .env files
In /backend/.env:
```bash
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
ADMIN_INVITE_TOKEN=your_invite_token
PORT=8000
```

### 4. Run the app
Backend:
```bash
cd backend
npm run dev
```

Frontend:
```bash
cd frontend
npm run dev
```

Your app will now run on:

Frontend → http://localhost:5173

Backend → http://localhost:8000

## 🏛️ Architecture Design

The application follows a **MERN stack architecture** with clear separation of concerns:

1. **Frontend (React.js)**
   - Handles the user interface and routing.
   - Communicates with backend APIs using Axios.
   - Manages state using Context API or Zustand.
   - Uses Chart.js for visual task statistics.

2. **Backend (Node.js + Express.js)**
   - Handles authentication, authorization, and business logic.
   - Exposes RESTful APIs for tasks and user management.
   - Implements JWT-based authentication for role-based access (Admin/User).
   - Uses Multer + Cloudinary for profile image uploads.
   - Generates Excel reports dynamically using XLSX.

3. **Database (MongoDB)**
   - Stores user data, task details, and assignments.
   - Follows a relational-like structure with references (users ↔ tasks).

4. **Other Considerations**
   - MVC pattern used in backend for modularity.
   - Environment variables stored in `.env` for sensitive information.
   - Separate folders for frontend and backend for maintainability.

> The architecture ensures scalability, easy deployment, and clear separation between frontend and backend responsibilities.







