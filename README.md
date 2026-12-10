
# 🌍 TravelMate – Travel Planning & Destination Discovery Platform

<p align="center">
  <img src="Travelmate.png" alt="TravelMate Application Preview" width="100%">
</p>

<p align="center">
  <strong>Discover. Explore. Compare. Plan Your Journey.</strong>
</p>

<p align="center">
  A full-stack web application for discovering destinations across Sri Lanka and organizing personalized travel experiences.
</p>

---

## 📌 Overview

**TravelMate** is a full-stack travel planning and destination discovery platform developed to make exploring Sri Lanka easier and more convenient.

The platform allows users to discover tourist destinations, explore destination information, search and filter places based on their interests, compare destinations, and create personalized travel itineraries.

TravelMate brings essential travel discovery and planning features together in one user-friendly web application.

## ✨ Key Features

### 🗺️ Destination Discovery

### 🔍 Search & Filtering

### ⚖️ Destination Comparison

### 📅 Personalized Itinerary Management

### 🔐 User Authentication

### 📱 User Interface



## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| JavaScript | Application functionality |
| CSS | Styling and responsive layouts |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MySQL | Relational database management |
| REST APIs | Frontend and backend communication |
| Git & GitHub | Version control and project management |

## 🏗️ System Architecture

TravelMate follows a client-server architecture.

```text
        USER
          |
          v
   REACT.JS FRONTEND
          |
          | HTTP Requests
          v
   EXPRESS.JS REST APIs
          |
          v
     NODE.JS BACKEND
          |
          v
      MYSQL DATABASE
```

The React frontend communicates with the Express backend through REST APIs. The backend handles application logic, authentication, destination data, and itinerary operations, while MySQL stores the application's data.

## 📂 Project Structure

```text
TravelMate/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── routes/
│   ├── middleware/
│   ├── package.json
│   └── server.js
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── main.jsx
│   └── package.json
│
├── .gitignore
├── README.md
└── Travelmate.png
```

*Note: This structure shows the main project files and folders. Additional files may be present in the actual implementation.*

## 🗄️ Database

TravelMate uses **MySQL** as its relational database.

The database manages information such as:

- User accounts
- Tourist destinations
- Destination details
- Travel itineraries
- Itinerary and destination relationships

## 🎯 Project Objectives

- Simplify the process of discovering tourist destinations.
- Provide accessible information about Sri Lankan travel destinations.
- Help users compare destinations before planning trips.
- Make itinerary creation and management easier.
- Demonstrate full-stack web development using modern technologies.

## 🚀 Future Enhancements

- Weather information for destinations.
- More destination photographs and travel guides.
- Advanced itinerary recommendations.

## 👩‍💻 Author

**Kavithma Herath**

TravelMate – Travel Planning & Destination Discovery Platform

---

<p align="center">
  <strong>TravelMate – Discover Sri Lanka, One Destination at a Time.</strong>
</p>
