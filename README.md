# React Router App

A simple and structured React application demonstrating client-side routing using React Router DOM (v6). The project includes multiple pages such as Home, About, Dashboard, and dynamic routes with parameters, along with a reusable navigation bar.

## Features

1. Single Page Application (SPA) using React Router

2. Reusable Navbar component across all routes

3. Nested Routing (Dashboard → Courses, Mock Tests, Reports)

4. Dynamic Routing with URL parameters (e.g., /student/:id)

5. Custom 404 Not Found page for unmatched routes

6. Component-based architecture for easy scalability


## Folder Structure

project-root/
│
├── src/
│   ├── components/
│   │   ├── About.jsx
│   │   ├── Courses.jsx
│   │   ├── Dashboard.jsx
│   │   ├── Home.jsx
│   │   ├── MockTest.jsx
│   │   ├── Navbar.jsx
│   │   ├── NotFound.jsx
│   │   ├── ParamsComp.jsx
│   │   └── Reports.jsx
│   │
│   ├── App.jsx
│   ├── App.css
│   └── main.jsx
│
├── package.json
└── README.md