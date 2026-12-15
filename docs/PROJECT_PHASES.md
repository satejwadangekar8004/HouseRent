HouseRent – Online House Rental Web Application

A full-stack MERN application connecting property owners, tenants, and administrators through an online house rental platform.

---

PHASE 1: PROJECT ARCHITECTURE

1.1 Problem Statement

Traditional house rental processes involve intermediaries, lack centralized property listings, and create communication gaps between house owners and prospective tenants.

HouseRent provides an online rental management platform where users can browse properties, owners can manage rental listings, and tenants can submit booking inquiries.

1.2 Project Objectives

- Develop an online house rental management system.
- Provide separate access for tenants, property owners, and administrators.
- Allow owners to manage their property listings.
- Allow tenants to search and view available properties.
- Simplify communication between property owners and tenants.
- Provide a centralized platform for managing rental inquiries.

1.3 User Roles and Responsibilities

Tenant / Renter

- Register and log in to the application.
- Browse available properties.
- Search properties using keywords, city, and category filters.
- View property details, pricing, images, and amenities.
- Submit booking inquiries.
- Track booking inquiry status.

Property Owner

- Register and log in as an owner.
- Add new property listings.
- Edit and manage existing properties.
- Upload property images.
- Manage incoming booking inquiries.
- Approve or reject booking requests.

Administrator

- Manage users.
- Monitor property listings.
- Verify property information.
- Maintain the overall application.

1.4 Technology Stack

Component| Technology
Frontend| React.js
Backend| Node.js
Server Framework| Express.js
Database| MongoDB
Database ODM| Mongoose
API Communication| Axios
Routing| React Router DOM
Authentication| JWT
Password Security| bcrypt
Deployment| Vercel and Render

1.5 Technical Architecture

HouseRent follows a client-server architecture.

The frontend is responsible for displaying the user interface and interacting with users. The backend handles application logic, authentication, and API requests. MongoDB stores application data.

Architecture Flow:

User → React Frontend → Axios → Express.js Backend → MongoDB Database

The backend returns responses to the frontend through RESTful APIs.

1.6 Main Features

1. User registration and login.
2. Role-based access.
3. Property listing management.
4. Property search and filtering.
5. Property details display.
6. Property image management.
7. Booking inquiry management.
8. Owner dashboard.
9. Renter dashboard.
10. Administrative management.

1.7 MVC Pattern

The application follows a structured separation of responsibilities:

- Model: Manages database schemas and data operations.
- View: Displays the frontend interface to users.
- Controller: Handles application logic and processes requests.

1.8 User Flow

1. User opens the HouseRent application.
2. User registers or logs in.
3. User accesses the appropriate dashboard.
4. Tenant searches and views properties.
5. Tenant submits a booking inquiry.
6. Owner receives the inquiry.
7. Owner updates the booking status.
8. Tenant can track the inquiry status.

---

PHASE 2: PROJECT SETUP AND CONFIGURATION

2.1 Project Folder Creation

Create a main project folder named:

"HouseRent"

Inside the main folder, maintain two separate folders:

- "frontend"
- "backend"

The frontend folder contains the React application, and the backend folder contains the Node.js and Express.js application.

2.2 Frontend Setup

The frontend is developed using React.js.

Setup activities:

1. Create the frontend folder.
2. Initialize the React application.
3. Install the required dependencies.
4. Configure the project structure.
5. Set up React Router DOM.
6. Configure Axios for API communication.
7. Prepare the application entry point.

2.3 Backend Setup

The backend is developed using Node.js and Express.js.

Setup activities:

1. Create the backend folder.
2. Initialize the Node.js project using npm.
3. Configure the package.json file.
4. Install Express.js and required dependencies.
5. Configure the server entry point.
6. Set up API routing.
7. Configure environment variables.

2.4 Required Dependencies

Frontend

- React
- React DOM
- React Router DOM
- Axios

Backend

- Express.js
- Mongoose
- bcrypt
- JSON Web Token
- CORS
- dotenv

Verify the installed dependencies against the respective package.json files.

2.5 Environment Configuration

Configure environment variables for:

- MongoDB connection string.
- Backend server port.
- JWT secret key.
- Frontend API base URL.

Sensitive credentials should be stored in environment files and not committed to the public GitHub repository.

2.6 Development Environment

The project is developed using:

- Visual Studio Code.
- Node.js.
- npm.
- MongoDB.
- Git and GitHub.

---

PHASE 3: BACKEND DEVELOPMENT

3.1 Introduction

The backend of HouseRent is developed using Node.js and Express.js.

It handles server-side operations, user authentication, property management, booking inquiries, and communication between the frontend and database.

3.2 Backend Architecture

The backend follows a modular structure to organize routes, controllers, models, and middleware.

Main responsibilities:

- Handle client requests.
- Process application logic.
- Authenticate users.
- Manage property information.
- Process booking inquiries.
- Communicate with MongoDB.
- Return API responses.

3.3 Authentication Module

The authentication module provides user registration and login functionality.

Main operations:

- User registration.
- User login.
- Password hashing using bcrypt.
- JWT-based authentication.
- Role-based access control.

3.4 Property Management Module

The property management module handles property-related operations.

Main operations:

- Add new properties.
- Retrieve property listings.
- View individual property details.
- Update property information.
- Manage owner properties.
- Handle property images.

3.5 Booking Management Module

The booking module manages rental inquiries submitted by tenants.

Main operations:

- Submit booking inquiries.
- Retrieve booking information.
- View owner booking requests.
- Update booking status.
- Approve or reject booking inquiries.

3.6 REST API Endpoints

Authentication APIs

Method| Endpoint| Purpose
POST| /api/auth/register| Register user
POST| /api/auth/login| User login

Property APIs

Method| Endpoint| Purpose
GET| /api/properties| Retrieve properties
POST| /api/properties| Add property
GET| /api/properties/my-properties?ownerId=:id| Retrieve owner properties

Booking APIs

Method| Endpoint| Purpose
POST| /api/bookings| Submit booking inquiry
GET| /api/bookings/owner-bookings?ownerId=:id| Retrieve owner inquiries
PATCH| /api/bookings/:id| Update booking status

The endpoints above are based on the existing project documentation. Confirm their implementation in the backend source code.

3.7 CORS Configuration

Cross-Origin Resource Sharing (CORS) is configured to allow communication between the frontend and backend.

The documented configuration includes local development origins and the deployed frontend origin.

Custom headers include:

- Authorization
- Content-Type
- x-user-id

---

PHASE 4: DATABASE DEVELOPMENT

4.1 Introduction

HouseRent uses MongoDB as its database management system.

MongoDB stores user information, property listings, and booking inquiries.

Mongoose is used as the Object Data Modeling (ODM) library for database operations.

4.2 Database Models

1. User Model

The User collection stores user account information.

Fields:

- Name
- Email
- Password
- Role
- Created timestamp
- Updated timestamp

Roles:

- User
- Owner
- Admin

Passwords are stored using secure password hashing.

2. Property Model

The Property collection stores rental property information.

Fields:

- Title
- Description
- Address
- Amount / Rent
- Property Type
- Advertisement Type
- Images
- Owner Reference
- Verification Status

Property types:

- Residential
- Commercial

Advertisement types:

- Rent
- Sale

3. Booking Model

The Booking collection stores booking inquiry information.

Fields:

- Property ID
- Tenant ID
- Owner ID
- Move-in Date
- Message
- Booking Status

Booking status:

- Pending
- Approved
- Rejected

4.3 Database Relationships

The database maintains relationships between users, properties, and bookings.

1. An owner can create multiple property listings.
2. A property is associated with its owner.
3. A tenant can submit booking inquiries.
4. A booking inquiry is associated with a property.
5. A booking connects the tenant, owner, and property.

4.4 Database Operations

The application uses database operations to:

- Insert user information.
- Retrieve user records.
- Store property information.
- Update property records.
- Retrieve property listings.
- Store booking inquiries.
- Update booking statuses.

4.5 Database Security

- Store hashed passwords.
- Protect sensitive database credentials.
- Validate user information.
- Restrict unauthorized database operations.
- Use appropriate access permissions.

---

PHASE 5: FRONTEND DEVELOPMENT

5.1 Introduction

The frontend of HouseRent is developed using React.js.

It provides an interactive and responsive interface for tenants, property owners, and administrators.

5.2 Frontend Architecture

The frontend uses reusable React components to organize the application.

Main components documented in the project:

- App.jsx
- Home.jsx
- OwnerDashboard.jsx
- RenterDashboard.jsx
- api.js

5.3 Home Page

The home page provides:

- Property listings.
- Search functionality.
- Property category filters.
- Property information.
- Navigation to other sections.

5.4 Owner Dashboard

The owner dashboard allows property owners to:

- Add new properties.
- View existing properties.
- Edit property details.
- Manage property listings.
- View incoming booking inquiries.
- Update booking statuses.

5.5 Renter Dashboard

The renter dashboard allows tenants to:

- View their booking inquiries.
- Track booking statuses.
- Access rental property information.
- Manage their rental activities.

5.6 API Integration

Axios is used for communication between the frontend and backend.

The documented API integration includes:

- Configured API base URL.
- HTTP request handling.
- Authorization headers.
- User identification headers.
- Backend response handling.

5.7 State Management

React state hooks are used to manage application data and user interface updates.

The useEffect hook is used for handling data-fetching operations and synchronizing application data.

5.8 User Interface

The frontend uses responsive CSS and the documented Bootstrap and Material UI components to provide a user-friendly interface.

The design supports navigation between different application sections and dashboards.

---

PHASE 6: PROJECT EXECUTION

6.1 Introduction

Project execution involves running the frontend and backend applications, integrating the database, and verifying the major application functionalities.

6.2 Application Execution

Backend Execution

1. Open the backend folder.
2. Install the required dependencies.
3. Configure the environment variables.
4. Start the backend server using the configured npm script.

Frontend Execution

1. Open the frontend folder.
2. Install the required dependencies.
3. Configure the backend API URL.
4. Start the React development server using the configured npm script.

6.3 Testing

The following functionalities should be verified before final submission:

Test Case| Expected Result
User Registration| User account is created
User Login| User can authenticate
Property Listing| Available properties are displayed
Property Search| Matching properties are displayed
Add Property| Owner can create a listing
Booking Inquiry| Tenant can submit an inquiry
Booking Management| Owner can update inquiry status
Dashboard| Appropriate dashboard is displayed

Record the actual results of each test before marking it as passed.

6.4 Issue Resolution

The original project documentation describes the following development issues and resolutions:

ES Module Configuration

CommonJS syntax was migrated to ES Module import/export syntax to align with the configured Node.js module system.

CORS Configuration

Custom request headers were enabled in the CORS configuration to support frontend-backend communication.

Environment Configuration

Local development API endpoints were replaced with the configured cloud backend endpoint for production integration.

6.5 Cloud Deployment

The original project documentation identifies the following deployment platforms:

Frontend: Vercel

Backend: Render

Database: MongoDB Atlas

Documented deployment URLs:

- Frontend: https://house-rent-jaydip18.vercel.app
- Backend: https://houserent-ayjz.onrender.com

Verify that these URLs are the current working deployment URLs before final submission.

6.6 GitHub Repository

The project source code and documentation are maintained in GitHub.

Repository:

https://github.com/satejwadangekar8004/HouseRent

GitHub provides version control and source code management for the project.

6.7 Final Project Outcome

HouseRent provides an online platform for managing rental property listings and booking inquiries.

The application brings tenants and property owners together through a centralized web application.

It demonstrates the use of MERN stack technologies, RESTful APIs, database management, frontend development, and cloud deployment.

---

END OF PROJECT DOCUMENTATION

Project Name: HouseRent – Online House Rental Web Application

Technology: MERN Stack

Repository: https://github.com/satejwadangekar8004/HouseRent