# Hospital Management System (HMS)

A comprehensive, full-stack Hospital Management System designed to streamline hospital operations, enhance clinical workflows, and improve administrative efficiency. This platform features tailored dashboards for different roles and integrates various hospital modules including Pharmacy, Reception, Laboratory, and Billing.

## 🌟 Key Features & Modules

- **Authentication**: Patient signup, login, forgot-password OTP flow, and password reset.
- **Admin Module**: Create staff accounts, toggle staff status, and view revenue/user summaries.
- **Doctor Dashboard**: Review schedules, mark appointments complete, create consultations, issue prescriptions, order lab tests, and view rooms/medicines.
- **Patient Portal**: Browse doctors, check availability, book appointments, view history/reports/bills/prescriptions, and pay final bills.
- **Receptionist Dashboard**: View appointments by date, inspect available rooms, and allocate rooms to patients.
- **Laboratory Module**: Track lab requests, update test status, and upload reports with Cloudinary or base64 PDF fallback.
- **Pharmacy System**: Review approved prescriptions, dispense medicines, and manage inventory stock.
- **Billing System**: Calculate partial and final bills, record payments, generate invoice data, and deallocate rooms on discharge.
- **Notifications and Media**: Send emails through Nodemailer and upload avatars/report files through Cloudinary.

## 🛠️ Technology Stack

### Frontend
- **Framework**: React 19 with Vite for ultra-fast performance.
- **Styling**: Tailwind CSS 4 for a modern, responsive, and highly customizable UI.
- **Routing**: React Router DOM for seamless navigation.
- **Document Generation**: jsPDF and xlsx for robust reporting and data exports.

### Backend
- **Runtime Environment**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB (with Mongoose ORM)
- **Security & Authentication**: bcrypt & JSON Web Tokens (JWT)
- **File Storage**: Cloudinary integration for scalable medi/PDF uploads.
- **Email Service**: Nodemailer for automated system notifications.
- **File Uploads**: Multer middleware.

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/en/) (v18+ recommended)
- [MongoDB](https://www.mongodb.com/) (Local or Atlas URL)
- Cloudinary Account (for report uploads)

### 1. Database Configuration
The application uses MongoDB as the primary database. Have your connection URI handy. By default, the connection URI might be configured inside `backend/server.js` or via your `.env` file.

### 1.1 Environment Files
- Copy `backend/.env.example` to `backend/.env` and fill in the real backend values.
- Copy `frontend/.env.example` to `frontend/.env` if you want to override the frontend API base URL.
- The frontend defaults to `http://localhost:8080` and the backend defaults to `http://localhost:5173` for CORS.

### 2. Backend Setup
1. Open a terminal and navigate to the `backend` directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Set up environment variables (`.env`) in the `backend` directory (example):
   ```env
   PORT=8080
   CORS_ORIGIN=http://localhost:5173
   MONGODB_URI=...
   JWT_SECRET=...
   SMTP_HOST=...
   SMTP_PORT=587
   SMTP_USER=...
   SMTP_PASS=...
   FROM_EMAIL=...
   CLOUDINARY_CLOUD_NAME=...
   CLOUDINARY_API_KEY=...
   CLOUDINARY_API_SECRET=...
   ```
4. Seed the database with initial mock data (optional but recommended):
   ```bash
   node seed_demo.js   # or node seed.js / node seed_medicines.js
   ```
5. Start the backend server:
   ```bash
   node server.js
   ```
   *The server typically runs on `http://localhost:8080`.*

### 3. Frontend Setup
1. Open a new terminal and navigate to the `frontend` directory:
   ```bash
   cd frontend
   ```
2. Install frontend dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
   *The client application typically runs on `http://localhost:5173`.*

## 🏗️ Architecture & Workflow Integration

The HMS features event-driven architecture directly connecting the ecosystem:
- **Prescription to Pharmacy:** When a doctor prescribes medication, the pharmacy dashboard is instantly updated with deduction logs.
- **Lab to Doctor/Patient:** Uploading a lab output immediately syncs to the assigned doctor's clinical review and the patient's individual portal.
- **Centralized Authentication:** Security protocols evaluate the `role` upon login and forcefully route the user to their corresponding protected dashboard.

---
*Developed as part of the Software Engineering coursework.*
