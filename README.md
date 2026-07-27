# 📚 Library Management System

A console-based **Library Management System** developed in **Python** using **Object-Oriented Programming (OOP)** principles. The application allows librarians to manage books and members, issue and return books, search records, and store data persistently using JSON.

---

## 🚀 Features

- ➕ Add new books
- 📖 View all books
- 👤 Register new members
- 👥 View registered members
- 📕 Issue books
- 📗 Return books
- 🔍 Search books by ID, title, or author
- 💾 Save library data to a JSON file
- 📂 Automatically load saved data on startup
- ❌ Exit the application

---

## 🛠 Technologies Used

- **Programming Language:** Python 3
- **Programming Paradigm:** Object-Oriented Programming (OOP)
- **Data Storage:** JSON
- **Application Type:** Console-Based

---

## 📂 Project Structure

```
LibraryManagementSystem/
│
├── main.py
├── library.py
├── book.py
├── member.py
├── library_item.py
├── library.json
├── README.md
├── flowchart.png
├── class_diagram.png
│
├── screenshots/
│   ├── code.png
│   ├── output.png
│   └── json.png
│
└── .gitignore
```

---

## 🧩 OOP Concepts Implemented

### ✅ Abstraction
- `LibraryItem` is implemented as an Abstract Base Class (ABC).
- It defines the abstract `display()` method for derived classes.

### ✅ Encapsulation
- Private attributes are used in `Book` and `Member` classes.
- Data is accessed and modified through class methods.

### ✅ Inheritance
- The `Book` class inherits from `LibraryItem`.
- Common functionality is reused through inheritance.

### ✅ Polymorphism
- The `display()` method is implemented differently in child classes.

---

## 📖 Main Classes

### 📘 LibraryItem (Abstract Class)
- Defines the common interface for library items.

### 📗 Book
- Stores book information.
- Handles issuing and returning books.

### 👤 Member
- Stores member details.

### 🏛 Library
- Manages books and members.
- Performs all library operations.

---

## 💾 Data Persistence

The application stores all books and member information in a **library.json** file. Data is automatically loaded when the program starts and can be saved at any time.

---

## ▶️ How to Run

1. Clone the repository:

```bash
git clone https://github.com/your-username/LibraryManagementSystem.git
```

2. Navigate to the project folder:

```bash
cd LibraryManagementSystem
```

3. Run the application:

```bash
python main.py
```

---

## 📋 Main Menu

```
=========================
LIBRARY MANAGEMENT SYSTEM
=========================

1. Add Book
2. View Books
3. Register Member
4. View Members
5. Issue Book
6. Return Book
7. Search Book
8. Save Data
9. Exit
```

---

## 📸 Screenshots

Add screenshots inside the `screenshots/` folder:

- Code Screenshot
- Program Output
- JSON Data

---

## 🔮 Future Improvements

- Graphical User Interface (GUI)
- User Authentication
- Book Categories
- Due Dates and Fine Management
- Database Integration (MySQL/SQLite)
- Report Generation

---

## 👨‍💻 Developer

**Islam Miya**

---

## 📄 License

This project is created for educational purposes and learning Object-Oriented Programming in Python.
