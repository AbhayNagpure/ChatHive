# 🐝 ChatHive

ChatHive is a modern, real-time chat application built with the MERN stack (MongoDB, Express, React, Node.js). It is designed to be fast, secure, and user-friendly, offering seamless real-time messaging, image sharing, and a beautiful UI. 

Whether you're looking to connect with friends or build communities, ChatHive provides a robust platform for instant communication.

## ✨ Features

- **Real-Time Messaging**: Lightning-fast instant messaging powered by WebSockets (`Socket.io`).
- **Secure Authentication**: User sign-up and login with JWT (JSON Web Tokens) and secure password hashing (`bcryptjs`).
- **Image Sharing**: Upload and share images effortlessly, powered by `Cloudinary`.
- **Email Notifications**: Seamless email integration for onboarding and alerts using `Resend`.
- **Modern UI/UX**: A beautiful, responsive, and accessible user interface styled with `TailwindCSS` and `DaisyUI`.
- **State Management**: Fast and scalable frontend state management using `Zustand`.
- **Security Built-In**: Advanced protection and security layers provided by `Arcjet`.

## 🛠️ Tech Stack

**Frontend:**
- React (v19)
- Vite
- TailwindCSS & DaisyUI
- Zustand (State Management)
- Socket.io-client
- React Router 
- Axios

**Backend:**
- Node.js & Express
- MongoDB & Mongoose
- Socket.io
- JSON Web Tokens (JWT)
- Cloudinary 
- Resend
- Arcjet

## 🚀 Getting Started

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) and [npm](https://www.npmjs.com/) installed on your machine. You will also need a MongoDB database (e.g., MongoDB Atlas).

### 1. Clone the repository
```bash
git clone https://github.com/AbhayNagpure/ChatHive.git
cd ChatHive
```

### 2. Setup Environment Variables
Navigate to the `backend` directory and create a `.env` file based on the required configurations:
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
NODE_ENV=development
CLIENT_URL=http://localhost:5173

# Cloudinary Setup
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Resend Email Setup
RESEND_API_KEY=your_resend_api_key
EMAIL_FROM=your_verified_email
EMAIL_FROM_NAME=ChatHive

# Arcjet Security Setup
ARCJET_ENV=development
ARCJET_KEY=your_arcjet_key
```

### 3. Install Dependencies
Install packages for both frontend and backend:
```bash
# In the root directory (using the build script)
npm run build
```
*(Alternatively, you can manually `cd` into both `frontend` and `backend` and run `npm install`)*

### 4. Run the Application
Start both the backend server and frontend development server.

**Start the Backend:**
```bash
cd backend
npm run dev
```

**Start the Frontend:**
```bash
cd frontend
npm run dev
```

Your frontend should now be running on `http://localhost:5173` and the backend on `http://localhost:5000`.

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/AbhayNagpure/ChatHive/issues).

## 📝 License
This project is licensed under the ISC License.
