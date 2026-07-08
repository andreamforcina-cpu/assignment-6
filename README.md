# Restaurant Menu API

A RESTful API built with Node.js and Express for managing a restaurant menu. The project demonstrates API routing, request validation, JSON data management, and API documentation using Swagger.

The project includes:

- RESTful menu management API
- Request validation
- JSON-based data storage
- Interactive API documentation

## Features

- Retrieve all menu items
- Retrieve a menu item by ID
- Create new menu items
- Update existing menu items
- Delete menu items
- Request validation with Express Validator
- Modular route organization
- Interactive API documentation with Swagger
- JSON-based data storage

## Technologies Used

- Node.js
- JavaScript
- Express.js
- Express Validator
- Swagger UI
- Swagger JSDoc
- Git & GitHub

## 📂 Project Structure

```text
restaurant-menu-api
│
├── data
│   └── menu.json
│
├── middleware
│
├── routes
│   └── menuRoutes.js
│
├── node_modules
│
├── .gitignore
├── package.json
├── package-lock.json
├── server.js
└── README.md
```

## API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/api/menu` | Retrieve all menu items |
| GET | `/api/menu/:id` | Retrieve a menu item by ID |
| POST | `/api/menu` | Create a new menu item |
| PUT | `/api/menu/:id` | Update a menu item |
| DELETE | `/api/menu/:id` | Delete a menu item |

## About

A RESTful API built with Node.js and Express for managing restaurant menu items. The project demonstrates CRUD operations, request validation, modular routing, JSON data management, and interactive API documentation with Swagger.
