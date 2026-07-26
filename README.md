# ChatHive 🐝

ChatHive is a real-time messaging application I built from scratch using the MERN stack (MongoDB, Express, React, Node.js). My goal was to create a fast, secure, and intuitive chat experience without overcomplicating things.

At its core, the app uses Socket.io to handle live conversations instantly without needing to refresh the page. I also integrated Cloudinary so you can easily upload and share images directly within your chats.

Security and user management were a big focus for me on this project. I set up secure user authentication using JSON Web Tokens (JWT) and made sure all passwords are safely hashed with bcrypt before hitting the database. I even wired up Resend to handle email notifications, and added Arcjet to keep the backend secure from bots and abuse. 

For the frontend, I wanted it to look clean and modern, so I built it with React 19 and Vite, and styled everything using TailwindCSS and DaisyUI. I used Zustand to keep the state management fast and straightforward across the app. 

## How to run it locally

If you want to try it out on your own machine, start by cloning the repo and navigating into the `ChatHive` folder.

You'll need to set up your environment variables before starting the servers. Go into the `backend` folder and create a `.env` file. You will need to add your own MongoDB connection string, a JWT secret, and your `CLIENT_URL` (which is usually `http://localhost:5173`). You'll also need to plug in your own Cloudinary keys to get the image sharing working.

Once your environment is set up, run `npm run build` from the root directory to install all the dependencies. After that, open two terminals. In the first one, `cd` into the backend folder and run `npm run dev`. In the second one, `cd` into the frontend folder and run `npm run dev`. The app should now be running locally on your browser!
