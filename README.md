# E-Commerce Application

A full-stack e-commerce application built with Spring Boot backend and React frontend.

## Features

- Product catalog with search functionality
- Shopping cart management
- Product categories filtering
- Add, update, and delete products (admin functionality)
- Responsive design with dark/light theme toggle
- RESTful API for product management

## Tech Stack

### Backend
- Java 17+
- Spring Boot
- Spring Data JPA
- H2 Database (for development)
- Maven

### Frontend
- React 18
- Vite
- Axios for API calls
- Bootstrap for styling
- React Router for navigation

## Prerequisites

- Java 17 or higher
- Node.js 16 or higher
- npm or yarn
- Maven

## Installation and Setup

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd ecom-backend
   ```

2. Build the project:
   ```bash
   mvn clean install
   ```

3. Run the application:
   ```bash
   mvn spring-boot:run
   ```

The backend will start on `http://localhost:8080`

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd ecom-frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

The frontend will start on `http://localhost:5173`

## API Endpoints

### Products
- `GET /api/products` - Get all products
- `GET /api/products/{id}` - Get product by ID
- `GET /api/products/search?keyword={keyword}` - Search products by keyword
- `POST /api/products` - Add new product
- `PUT /api/products/{id}` - Update product
- `DELETE /api/products/{id}` - Delete product

## Usage

1. Start the backend server
2. Start the frontend development server
3. Open `http://localhost:5173` in your browser
4. Browse products, add to cart, and manage your e-commerce store

## Project Structure

```
Ecom-main/
├── ecom-backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/ecom/ecom/
│   │   │   │   ├── EcomApplication.java
│   │   │   │   ├── controller/
│   │   │   │   ├── model/
│   │   │   │   ├── repository/
│   │   │   │   └── service/
│   │   │   └── resources/
│   │   └── test/
│   └── pom.xml
└── ecom-frontend/
    ├── src/
    │   ├── components/
    │   ├── Context/
    │   └── ...
    ├── public/
    └── package.json
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## License

This project is licensed under the MIT License.
