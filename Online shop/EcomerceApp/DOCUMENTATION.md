# Ecommerce System Documentation

This is a simple guide to understand how this Ecommerce system works.

## 1. What is this project?
This is a full-stack Ecommerce application. It has a mobile/web app for users and a backend server to manage data.

---

## 2. Main Features

### For Users (Customers)
*   **Search Products**: Find things you want to buy.
*   **Categories**: Look at products by groups (like clothes, electronics).
*   **Shopping Cart**: Save items you want to buy later.
*   **Orders**: Buy products and see your order history.
*   **Profile**: Manage your name, email, and password.

### For Admin (Owners)
*   **Manage Products**: Add, edit, or delete items.
*   **Manage Categories**: Create groups for products.
*   **Dashboard**: See stats like how many users and orders are in the system.

---

## 3. How it is built (The Tech)

### Frontend (User Interface)
*   **Built with**: Flutter
*   **Folder**: `EcomerceApp`
*   **Jobs**: Shows the screens, handles button clicks, and talks to the backend.

### Backend (The Brain)
*   **Built with**: Node.js and Express
*   **Folder**: `backend`
*   **Jobs**: Saves user information, handles payments, and manages the database.

### Database (The Storage)
*   **Database**: MongoDB
*   **Jobs**: Stores all product details, user accounts, and orders safely.

---

## 4. Folder Structure

### Backend Highlights
*   `server.js`: The entry point of the server.
*   `routes/`: Defines the API links (e.g., `/api/products`).
*   `controller/`: The logic for each feature.
*   `model/`: Defines how data looks (User, Product, Order).

### Frontend Highlights
*   `lib/main.dart`: The start of the app.
*   `lib/screens/`: All the pages (Login, Home, Cart, etc.).
*   `lib/models/`: How data is used in the app.
*   `lib/services/`: Functions that talk to the backend.

---

## 5. How to Run

1.  **Backend**:
    *   Go to the `backend` folder.
    *   Run `npm install`.
    *   Create a `.env` file with your MongoDB link.
    *   Run `npm start`.

2.  **Frontend**:
    *   Go to the `EcomerceApp` folder.
    *   Run `flutter pub get`.
    *   Run the app using `flutter run`.
