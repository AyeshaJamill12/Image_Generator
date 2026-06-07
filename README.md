AI Image Generator

A full-stack web application that generates images using AI technology.

Features

-  Generate images from text descriptions
-  User authentication with JWT
-  Credit system for image generation
-  Razorpay payment integration
-  Responsive design with Tailwind CSS

Tech Stack

Frontend:
- React 19
- Vite
- Tailwind CSS
- Framer Motion

Backend:
- Node.js
- Express
- MongoDB
- JWT Authentication

Installation

Clone the repository
git clone https://github.com/AyeshaJamill12/Image_Generator.git

Install backend dependencies
cd server
npm install

Install frontend dependencies
cd ../client
npm install

Set up environment variables
Create a .env file in server folder with:
- MONGODB_URL
- JWT_SECRET
- RAZORPAY_KEY_ID
- RAZORPAY_KEY_SECRET

# Run the application
npm run dev
