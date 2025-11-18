# 🍽️ SpiceRoute Restaurant — Menu Display API

## 1. About the Restaurant

**SpiceRoute** is a vibrant, cozy restaurant inspired by India’s rich coastal and continental flavors. Our dishes blend traditional spices with modern cooking styles to create a flavorful dining experience. From sizzling appetizers to hearty main courses and sweet desserts, SpiceRoute brings comfort and taste together on a single plate.

---

## 2. Project Description

This project is a **Restaurant Menu Display API** built using **Node.js** and **Express.js**, along with a simple frontend page created using **HTML, CSS, and JavaScript**.
The API provides menu data through three GET endpoints, and the frontend fetches and displays this information interactively using the Fetch API.

**Technologies Used:**

* Node.js
* Express.js
* HTML
* CSS
* JavaScript (Fetch API)

---

## 3. Menu Categories Available

This project includes the following menu categories:

* **Appetizer**
* **Main Course**
* **Dessert**

---

## 4. Project Structure

```
restaurant-menu-api/
├─ server.js
├─ package.json
├─ .gitignore
├─ README.md
└─ public/
   ├─ index.html
   └─ css/
      └─ styles.css
```

---

## 5. API Documentation

### **📌 GET /menu**

* **Method:** GET
* **URL:** `/menu`
* **Description:** Returns a list of all available menu items.
* **Sample Response:**

```json
[
  {
    "id": 1,
    "name": "Margherita Pizza",
    "category": "Main Course",
    "price": 350,
    "isVegetarian": true,
    "description": "Classic pizza with tomato, basil and mozzarella"
  },
  {
    "id": 2,
    "name": "Butter Chicken",
    "category": "Main Course",
    "price": 420,
    "isVegetarian": false,
    "description": "Creamy tomato gravy with tender chicken pieces"
  }
]
```

---

### **📌 GET /menu/vegetarian**

* **Method:** GET
* **URL:** `/menu/vegetarian`
* **Description:** Returns only vegetarian menu items where `isVegetarian` is `true`.
* **Sample Response:**

```json
[
  {
    "id": 1,
    "name": "Margherita Pizza",
    "category": "Main Course",
    "price": 350,
    "isVegetarian": true,
    "description": "Classic pizza with tomato, basil and mozzarella"
  }
]
```

---

### **📌 GET /menu/categories**

* **Method:** GET
* **URL:** `/menu/categories`
* **Description:** Returns all unique menu categories along with the number of items in each category.
* **Sample Response:**

```json
{
  "categories": [
    {
      "name": "Appetizer",
      "itemCount": 2
    },
    {
      "name": "Main Course",
      "itemCount": 3
    },
    {
      "name": "Dessert",
      "itemCount": 1
    }
  ]
}
```

---

## 6. Installation & Setup Instructions

### **Step 1 — Clone the Repository**

```bash
git clone https://github.com/<your-username>/<repo-name>.git
```

### **Step 2 — Navigate into the Project Folder**

```bash
cd <repo-name>
```

### **Step 3 — Install Dependencies**

```bash
npm install
```

### **Step 4 — Start the Server**

```bash
npm start
```

### **Step 5 — Access the Application**

#### **Frontend**

Open the following in your browser:

```
http://localhost:3000
```

#### **API Endpoints**

* Full Menu → `http://localhost:3000/menu`
* Vegetarian Menu → `http://localhost:3000/menu/vegetarian`
* Categories → `http://localhost:3000/menu/categories`

---

## 7. Features

* ✔️ Node.js + Express backend
* ✔️ Three fully functional API endpoints
* ✔️ Static frontend with interactive buttons
* ✔️ Fetch API integration
* ✔️ Vegetarian badge indicators
* ✔️ Category item count functionality
* ✔️ Basic CSS styling for user-friendly display
* ✔️ Clean project structure & documentation

---

## 8. GitHub Repository Link

👉 **Replace with your actual GitHub link:**


---

## 9. Author Information

**Your Name:** shaza


