👨‍💼 Employee Management System — MERN Full Stack Web Application

Created by: Sachin Bodare

This Employee Management System is a full-stack web application built using the MERN stack (MongoDB, Express.js, React, Node.js). It includes full CRUD operations to manage employee data efficiently. The UI is designed using Tailwind CSS, the backend uses Express & Mongoose, and the database is hosted on MongoDB Atlas for high scalability.

🚀 Features

Add, Edit, View & Delete Employees

Full CRUD Operations

Responsive UI using TailwindCSS

Secure API handling with CORS

MongoDB Atlas for cloud database

Mongoose for structured data modeling

🛠 Tech Stack
Client: React.js, React Router, Tailwind CSS
<p> <img height="50" src="https://user-images.githubusercontent.com/25181517/183897015-94a058a6-b86e-4e42-a37f-bf92061753e5.png"> <img height="50" src="https://user-images.githubusercontent.com/25181517/187896150-cc1dcb12-d490-445c-8e4d-1275cd2388d6.png"> <img height="50" src="https://user-images.githubusercontent.com/25181517/202896760-337261ed-ee92-4979-84c4-d4b829c7355d.png"> </p>
Server: Node.js, Express.js, MongoDB Atlas, Mongoose
<p> <img height="50" src="https://user-images.githubusercontent.com/25181517/183568594-85e280a7-0d7e-4d1a-9028-c8c2209e073c.png"> <img height="50" src="https://user-images.githubusercontent.com/25181517/183859966-a3462d8d-1bc7-4880-b353-e2cbed900ed6.png"> <img height="50" src="https://user-images.githubusercontent.com/25181517/182884177-d48a8579-2cd0-447a-b9a6-ffc7cb02560e.png"> </p>
📥 Installation Guide
Prerequisites

Node.js

npm

MongoDB

React

📌 Clone the Repository
git clone https://github.com/Sachinbodare07/Employee-Management-System-MERN.git

🔧 Setup the Server
cd server
npm install express mongodb mongoose cors

Create a config.env file:
ATLAS_URI = mongodb+srv://<username>:<password>@cluster.mongodb.net/<dbname>

🎨 Setup the Client
npm create vite@latest client --template react
cd client
npm install
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
npm install react-router-dom

▶️ Run the Project
Start backend:
node --env-file=config.env server

Start frontend:
npm run dev

📸 Screenshots
MongoDB Atlas
<img src="https://raw.githubusercontent.com/rohitkadu/Employee-Management-System-MERN-Full-Stack-Web-Application/main/outputSS/db%20screenshot.png">
Create & Update Screen
<img src="https://raw.githubusercontent.com/rohitkadu/Employee-Management-System-MERN-Full-Stack-Web-Application/main/outputSS/Create%20Update%20Screenshot.png">
Read, Update & Delete Screen
<img src="https://raw.githubusercontent.com/rohitkadu/Employee-Management-System-MERN-Full-Stack-Web-Application/main/outputSS/Read%20Delete%20Upadate%20Screenshot.png">
🔗 Connect With Me
🌐 Portfolio

https://sachinbodare-portfolio.netlify.app/

💼 LinkedIn

https://www.linkedin.com/in/sachinbodare

🖥 GitHub

https://github.com/Sachinbodare07