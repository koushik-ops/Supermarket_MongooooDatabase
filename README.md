# 🛒 Supermarket Management System using MongoDB

A simple and efficient Supermarket Management System developed using **MongoDB** to manage products, customers, orders, inventory, and billing operations. This project demonstrates practical database operations including CRUD functionality, aggregation queries, indexing, and data management in a supermarket environment.

## 📌 Features

* Product Management

  * Add new products
  * Update product details
  * Delete products
  * View available products

* Customer Management

  * Store customer information
  * Retrieve customer purchase history

* Inventory Management

  * Track product stock levels
  * Update inventory after sales
  * Monitor low stock items

* Billing and Orders

  * Generate customer bills
  * Record purchase transactions
  * Store order history

* Database Operations

  * Create, Read, Update, and Delete (CRUD)
  * Aggregation pipelines
  * Filtering and sorting
  * Data indexing for faster queries

## 🛠️ Technologies Used

* MongoDB
* Mongo Shell (mongosh)
* JSON Documents
* Command Line Interface

## 📂 Project Structure

```text
Supermarket_MongooooDatabase/
│
├── Products/
├── Customers/
├── Orders/
├── Inventory/
├── Outputs/
├── Queries/
├── README.md
└── Additional project files
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/koushik-ops/Supermarket_MongooooDatabase.git
cd Supermarket_MongooooDatabase
```

### 2. Start MongoDB Server

```bash
mongod
```

### 3. Open Mongo Shell

```bash
mongosh
```

### 4. Import or Execute Project Files

Run the provided MongoDB commands or import JSON data files into your database collections.

Example:

```javascript
use supermarket
db.products.find()
```

## 📊 Sample Collections

* products
* customers
* orders
* inventory
* suppliers

## 🎯 Learning Objectives

This project helps in understanding:

* NoSQL database concepts
* Document-oriented database design
* MongoDB CRUD operations
* Aggregation Framework
* Query optimization
* Real-world database implementation

## 🤝 Contributions

Contributions, suggestions, and improvements are welcome.

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Push the branch
5. Create a Pull Request

## 📜 License

This project is intended for educational and learning purposes.

## 👨‍💻 Author

**Koushik Deb**

GitHub: https://github.com/koushik-ops
