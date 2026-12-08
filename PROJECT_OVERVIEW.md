# SpendWise API - Project Overview

## About the Project

SpendWise is a personal finance management RESTful API built with FastAPI. It allows users to track their income and expenses, calculate their balance, and manage their financial data securely. The API features JWT-based authentication to ensure that each user can only access their own financial data.

## Features

- **User Authentication**: Secure signup and login with JWT token-based authentication
- **Income Management**: Create, read, update, and delete income entries
- **Expense Management**: Create, read, update, and delete expense entries
- **Balance Calculation**: Automatically calculate total balance (income - expenses)
- **Filtering**: Filter income by source
- **Category Management**: Organize expenses by category
- **Recurring Transactions**: Mark income and expenses as recurring

## Technology Stack

- **Framework**: FastAPI (Python web framework)
- **Database**: SQLite with SQLAlchemy ORM
- **Authentication**: JWT (JSON Web Tokens) with python-jose
- **Password Hashing**: Bcrypt via passlib
- **Package Manager**: UV
- **Validation**: Pydantic schemas
- **API Documentation**: Auto-generated Swagger UI and ReDoc

## Project Architecture

### Database Models

The application uses three main database models:

**1. User Model (`DbUser`)**
- `id`: Integer (Primary Key)
- `username`: String (Unique)
- `hashed_password`: String
- Relationships: One-to-many with Income and Expense

**2. Income Model (`DbIncome`)**
- `id`: Integer (Primary Key)
- `amount`: Float
- `date`: Date
- `source`: String
- `is_recurring`: Boolean
- `user_id`: Integer (Foreign Key)

**3. Expense Model (`DbExpense`)**
- `id`: Integer (Primary Key)
- `amount`: Float
- `date`: Date
- `category`: String
- `is_recurring`: Boolean
- `user_id`: Integer (Foreign Key)

### Project Structure

```
SpendWise/
├── main.py                 # FastAPI application entry point
├── database.py             # Database configuration and session management
├── dependencies.py         # Authentication dependencies
├── auth_token.py          # JWT token creation and verification
├── auth_utils.py          # Password hashing utilities
├── models/                # SQLAlchemy database models
│   ├── user.py
│   ├── income.py
│   └── expense.py
├── schemas/               # Pydantic schemas for validation
│   ├── user.py
│   ├── income.py
│   └── expense.py
├── routers/               # API route handlers
│   ├── auth.py           # Authentication routes
│   ├── income.py         # Income management routes
│   ├── expense.py        # Expense management routes
│   └── balance.py        # Balance calculation routes
└── requirements.txt       # Project dependencies
```

## Authentication System

SpendWise uses JWT (JSON Web Tokens) for secure authentication:

1. **Signup**: Users create an account with a username and password
2. **Password Security**: Passwords are hashed using bcrypt before storage
3. **Login**: Users authenticate with credentials and receive a JWT token
4. **Protected Routes**: All financial data endpoints require a valid JWT token
5. **Token Validation**: The `get_current_user` dependency validates tokens on each request
6. **User Isolation**: Users can only access their own financial data

## API Endpoints

### Authentication Routes (`/auth`)

| Method | Endpoint | Description | Authentication |
|--------|----------|-------------|----------------|
| POST | `/auth/signup` | Create a new user account | No |
| POST | `/auth/login` | Login and receive JWT token | No |

### Income Routes (`/incomes`)

| Method | Endpoint | Description | Authentication |
|--------|----------|-------------|----------------|
| POST | `/incomes` | Create a new income entry | Required |
| GET | `/incomes` | Get all income entries (filterable by source) | Required |
| GET | `/incomes/total-income` | Get total income amount | Required |
| PATCH | `/incomes/{income_id}` | Update an income entry | Required |
| DELETE | `/incomes/{income_id}` | Delete an income entry | Required |

### Expense Routes (`/expenses`)

| Method | Endpoint | Description | Authentication |
|--------|----------|-------------|----------------|
| POST | `/expenses` | Create a new expense entry | Required |
| GET | `/expenses` | Get all expense entries | Required |
| GET | `/expenses/total-expense` | Get total expense amount | Required |
| PATCH | `/expenses/{category}` | Update all expenses in a category | Required |
| DELETE | `/expenses/{category}` | Delete all expenses in a category | Required |

### Balance Route (`/balance`)

| Method | Endpoint | Description | Authentication |
|--------|----------|-------------|----------------|
| GET | `/balance/` | Calculate current balance (income - expenses) | Required |

## How It Works

### 1. User Registration and Login

```
User Signs Up → Password Hashed → User Created in Database
User Logs In → Credentials Verified → JWT Token Issued
```

### 2. Making Authenticated Requests

```
Client → Request with JWT Token → Token Validated → User Identified → Data Retrieved
```

### 3. Data Flow

```
Request → Route Handler → Schema Validation → Database Query → Response
```

### 4. Balance Calculation

```
GET /balance → Query All Income → Query All Expenses → Calculate (Total Income - Total Expenses) → Return Balance
```

## CORS Configuration

The API is configured with CORS middleware to allow cross-origin requests, making it suitable for integration with frontend applications.

## Explore the API

### 🌐 Deployed Application
Visit the live API: [Add your deployment URL here]

### 📚 API Documentation
The API comes with auto-generated interactive documentation:

- **Swagger UI**: `/docs` - Interactive API documentation with a "Try it out" feature
- **ReDoc**: `/redoc` - Alternative API documentation with a clean interface

### How to Use the Documentation

1. Navigate to the `/docs` endpoint
2. Explore available endpoints organized by tags
3. Click "Try it out" to test endpoints directly
4. For protected routes:
   - First, use `/auth/signup` to create an account
   - Then use `/auth/login` to get your JWT token
   - Click "Authorize" button and paste your token
   - Now you can test all protected endpoints

## Example Workflow

### Step 1: Create an Account
```
POST /auth/signup
Body: {"username": "john_doe", "password": "secure123"}
Response: {"access_token": "...", "token_type": "bearer"}
```

### Step 2: Add Income
```
POST /incomes
Headers: Authorization: Bearer <your_token>
Body: {"amount": 5000, "date": "2024-01-15", "source": "Salary", "is_recurring": true}
```

### Step 3: Add Expenses
```
POST /expenses
Headers: Authorization: Bearer <your_token>
Body: {"amount": 1200, "date": "2024-01-16", "category": "Rent", "is_recurring": true}
```

### Step 4: Check Balance
```
GET /balance/
Headers: Authorization: Bearer <your_token>
Response: {"balance": 3800}
```

## Key Concepts for Students

### 1. RESTful API Design
- Uses standard HTTP methods (GET, POST, PATCH, DELETE)
- Resource-based URLs (`/incomes`, `/expenses`)
- Stateless authentication with JWT

### 2. Authentication & Authorization
- JWT tokens for stateless authentication
- Password hashing for security
- User-specific data isolation

### 3. Database Relationships
- One-to-many relationships (User → Incomes, User → Expenses)
- Foreign key constraints
- SQLAlchemy ORM for database operations

### 4. Data Validation
- Pydantic schemas for request/response validation
- Type checking and data serialization
- Automatic API documentation generation

### 5. Dependency Injection
- FastAPI's dependency system for code reuse
- Database session management
- Authentication dependencies

## Learning Path

This project is designed as a learning journey through 10 milestones:

1. FastAPI setup and basic routing
2. Database configuration
3. Database models (User, Income, Expense)
4. Pydantic schemas for validation
5. Password hashing utilities
6. JWT token management
7. Authentication dependencies
8. Authentication routes (signup/login)
9. Income management routes
10. Expense and balance routes with final integration

Each milestone builds upon the previous one, teaching fundamental concepts of backend API development.

## Best Practices Demonstrated

- **Security**: Password hashing, JWT authentication, user data isolation
- **Code Organization**: Modular structure with routers, models, schemas
- **Validation**: Pydantic for request/response validation
- **Documentation**: Auto-generated API docs
- **Error Handling**: Proper HTTP status codes and error messages
- **Database Design**: Normalized tables with proper relationships

## Deployment

The application is deployment-ready and can be hosted on platforms like:
- Railway
- Render
- Heroku
- DigitalOcean
- AWS

## Support and Documentation

- **FastAPI Documentation**: https://fastapi.tiangolo.com/
- **SQLAlchemy Documentation**: https://docs.sqlalchemy.org/
- **Pydantic Documentation**: https://docs.pydantic.dev/
- **JWT Documentation**: https://jwt.io/

---

**Note**: This is an educational project designed to teach backend API development with FastAPI. It demonstrates industry-standard practices for building secure, scalable REST APIs.

