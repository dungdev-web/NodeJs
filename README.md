# Node.js Full-stack Web Application

[![GitHub language count](https://img.shields.io/github/languages/count/dungdev-web/NodeJs?style=flat-square)](https://github.com/dungdev-web/NodeJs/)
[![GitHub top language](https://img.shields.io/github/languages/top/dungdev-web/NodeJs?style=flat-square)](https://github.com/dungdev-web/NodeJs/)
[![GitHub stars](https://img.shields.io/github/stars/dungdev-web/NodeJs?style=flat-square&color=brightgreen)](https://github.com/dungdev-web/NodeJs/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/dungdev-web/NodeJs?style=flat-square&color=blue)](https://github.com/dungdev-web/NodeJs/network/members)
[![GitHub issues](https://img.shields.io/github/issues/dungdev-web/NodeJs?style=flat-square&color=orange)](https://github.com/dungdev-web/NodeJs/issues)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

A comprehensive full-stack web application built with Node.js, featuring a user-friendly client interface and a robust admin dashboard for seamless management.

---

## Overview

This project is a boilerplate for a full-stack web application, demonstrating a clear separation of concerns between the client-facing frontend, an administrative dashboard, and a powerful Node.js backend API. It's designed to be a flexible foundation for various web applications, such as e-commerce platforms, content management systems, or service portals.

The application is structured into three main parts:
1.  **Client-side Frontend**: The public-facing web interface for users to interact with the application.
2.  **Admin Dashboard**: A secure panel for administrators to manage application data and settings.
3.  **Backend API**: A Node.js server that provides data and business logic to both frontends, interacting with a MongoDB database.

## Key Features

### Client-side Frontend
*   **User Authentication**: Secure user registration, login, and password reset functionalities.
*   **Product Catalog**: Browse products with detailed views. (Inferred from `product.html`, `product-detail.html`)
*   **Shopping Cart**: Add, view, and manage items in a persistent shopping cart. (Inferred from `cart.html`)
*   **Checkout Process**: Streamlined checkout flow for purchasing products/services. (Inferred from `checkout.html`)
*   **User Account Management**: View and update user profile information. (Inferred from `account.html`)
*   **Responsive Design**: Adapts to various screen sizes for optimal user experience.

### Admin Dashboard
*   **Dashboard Overview**: A central hub for key metrics and quick insights.
*   **Category Management**: Add, edit, and delete product categories. (Inferred from `category.html`, `addcategory.html`, `editcate.html`)
*   **Product Management**: Create, update, and remove products with details like images and descriptions. (Inferred from `addproduct.html`, `editpro.html`)
*   **User Management**: View and manage registered users. (Inferred from `user.html`)
*   **Modern UI**: Built with `Light Bootstrap Dashboard` for a clean and intuitive experience.

### Backend API
*   **RESTful API**: Well-defined endpoints for seamless communication with frontends.
*   **MongoDB Integration**: Persistent data storage using MongoDB.
*   **CORS Support**: Configured for cross-origin resource sharing.
*   **Asynchronous Operations**: Efficient handling of I/O operations using the `async` library.

## Table of Contents

*   [Overview](#-overview)
*   [Key Features](#-key-features)
*   [Table of Contents](#-table-of-contents)
*   [Technologies Used](#️-technologies-used)
*   [Project Structure](#-project-structure)
*   [Getting Started](#-getting-started)
    *   [Prerequisites](#prerequisites)
    *   [Installation](#installation)
    *   [Running the Application](#running-the-application)
*   [Usage](#-usage)
    *   [Client Frontend](#client-frontend)
    *   [Admin Dashboard](#admin-dashboard)
*   [API Documentation](#-api-documentation)
*   [Contributing](#-contributing)
*   [License](#-license)
*   [Acknowledgments](#-acknowledgments)

---

## Technologies Used

### Backend
*   **Node.js**: JavaScript runtime environment.
*   **Express.js** (Inferred): Web application framework for Node.js.
*   **MongoDB**: NoSQL database for data storage.
*   **Mongoose** (Likely): ODM for MongoDB.
*   **CORS**: Middleware for enabling Cross-Origin Resource Sharing.
*   **Async**: Utility module for handling asynchronous JavaScript.
*   **Busboy**: For parsing incoming HTML form data, especially file uploads.

### Frontend (Client)
*   **HTML5**: Structure of the web pages.
*   **CSS3**: Styling of the web pages.
*   **JavaScript**: Client-side interactivity.
*   **jQuery**: Fast, small, and feature-rich JavaScript library.
*   **Bootstrap** (Inferred): Frontend component library for responsive design.

### Frontend (Admin Dashboard)
*   **HTML5**: Structure of the dashboard pages.
*   **CSS3**: Styling of the dashboard.
*   **JavaScript**: Client-side interactivity.
*   **jQuery**: JavaScript library for DOM manipulation.
*   **Light Bootstrap Dashboard**: A beautiful and responsive Bootstrap 4 admin dashboard template.

---

## Project Structure

The repository is organized into distinct directories for the backend API, the client-side frontend, and the admin dashboard:

```
.
├── .github/                            # GitHub Actions workflows
├── .vscode/                            # VS Code settings
├── README.md                           # This README file
├── admin_layout/                       # Admin Dashboard frontend files
│   ├── public/                         # Static assets (CSS, JS, fonts, images)
│   ├── addcategory.html                # Add category page
│   ├── addproduct.html                 # Add product page
│   ├── category.html                   # Category listing page
│   ├── editcate.html                   # Edit category page
│   ├── editpro.html                    # Edit product page
│   ├── index.js                        # Admin-specific JavaScript logic
│   ├── user.html                       # User management page
│   └── webadmin.html                   # Main admin dashboard layout
├── client/                             # Client-side Frontend files
│   ├── public/                         # Static assets (CSS, JS, fonts, images)
│   ├── cart/                           # Shopping cart specific files
│   │   └── cart.js
│   ├── product/                        # Product specific files
│   │   ├── detail.js
│   │   └── product.js
│   ├── user/                           # User specific files
│   │   └── user.js
│   ├── voucher/                        # Voucher specific files
│   │   └── voucher.js
│   ├── account.html                    # User account page
│   ├── cart.html                       # Shopping cart page
│   ├── checkout.html                   # Checkout page
│   ├── dangky.html                     # Registration page
│   ├── dangnhap.html                   # Login page
│   ├── index.html                      # Main homepage
│   ├── index.js                        # Client-specific JavaScript logic
│   ├── product-detail.html             # Product detail page
│   ├── product.html                    # Product listing page
│   ├── reset-password.html             # Password reset page
│   └── spthuonghieu.html               # Brand/trademark page
└── webapi/                             # Node.js Backend API
    ├── node_modules/                   # Node.js dependencies
    └── app.js                          # Main backend application entry point
```

---

## Getting Started

Follow these instructions to set up and run the project locally.

### Prerequisites

Before you begin, ensure you have the following installed on your machine:

*   **Node.js**: [Download & Install Node.js](https://nodejs.org/en/download/) (LTS version recommended)
*   **npm** (Node Package Manager): Comes bundled with Node.js.
*   **MongoDB**: [Install MongoDB](https://docs.mongodb.com/manual/installation/) and ensure it's running.

### Installation

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/dungdev-web/NodeJs.git
    cd NodeJs
    ```

2.  **Install Backend Dependencies**:
    Navigate into the `webapi` directory and install the necessary Node.js packages.
    ```bash
    cd webapi
    npm install
    ```

3.  **MongoDB Setup**:
    Ensure your MongoDB instance is running. The `webapi/app.js` file will likely connect to a local MongoDB instance by default. You might need to configure the MongoDB connection string in `app.js` or an environment file if your setup is different.

    > **Tip**: If you're running MongoDB locally, the default connection string is often `mongodb://localhost:27017/your_database_name`. You'll want to replace `your_database_name` with a suitable name for your project.

### Running the Application

After installation, you can start the backend server:

1.  **Start the Backend Server**:
    From the `webapi` directory:
    ```bash
    npm start
    # or
    node app.js
    ```
    The backend server should now be running, typically on `http://localhost:3000` (check `app.js` for the exact port).

2.  **Access the Frontends**:
    Since the `client/` and `admin_
