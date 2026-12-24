# 💰 SPENDLY – Java Expense Tracker

**SPENDLY** is a console-based expense management application developed using Java. It allows users to record, view, manage, and delete their daily expenses with persistent file storage.

The application uses Object-Oriented Programming concepts and Java serialization to store expense records so that data remains available even after the application is closed.

## 🚀 Features

- **Add Expenses:** Add new expenses with an ID, category, amount, description, and date.
- **View Expenses:** Display all recorded expenses.
- **Delete Expenses:** Remove an expense using its unique ID.
- **Persistent Storage:** Save and retrieve expense records using file handling.
- **Data Serialization:** Store Java objects using ObjectOutputStream and retrieve them using ObjectInputStream.
- **Console Interface:** Simple menu-driven application.

## 🛠️ Technologies Used

- Java
- Object-Oriented Programming (OOP)
- ArrayList
- Java Serialization
- File Handling
- Exception Handling

## 📂 Project Structure

```text
SPENDLY/
│
├── SPENDLY.jar
├── src/
│   ├── Spendly.java
│   ├── Expense.java
│   └── ExpenseFileManager.java
│
├── expenses.dat
└── README.md
```

*Note: The source filenames and folder structure above are illustrative. Adjust them to match your actual project.*

## ⚙️ Requirements

- Java Development Kit (JDK) 8 or above.
- Command Prompt or Terminal.
- Git (optional).

## ▶️ How to Run

### Method 1: Run using JAR file

1. Download or clone this repository.
2. Make sure Java is installed.
3. Open a terminal inside the project directory.
4. Execute:

```bash
java -jar SPENDLY.jar
```

### Method 2: Run using source code

Compile your Java source files:

```bash
javac -d out src/*.java
```

Run the application:

```bash
java -cp out Spendly
```

*Adjust the compilation command if your source files or package structure differ.*

## 💾 Data Storage

SPENDLY uses Java file handling and object serialization to maintain expense records.

- `FileOutputStream` – Writes data to a file.
- `ObjectOutputStream` – Serializes expense objects.
- `FileInputStream` – Reads stored data.
- `ObjectInputStream` – Deserializes expense objects.
- `Serializable` – Allows expense objects to be stored and retrieved.

Expense records are stored locally in `expenses.dat`.

## 🎯 Learning Objectives

This project demonstrates practical implementation of:

- Classes and Objects
- Constructors
- Encapsulation
- ArrayList Collections
- User-Defined Methods
- File Input and Output
- Object Serialization and Deserialization
- Exception Handling

## 🔮 Future Improvements

- Expense category-wise filtering.
- Monthly and yearly expense reports.
- Total expense calculation.
- Search expenses by ID.
- GUI-based interface.
- Database integration.

## 👨‍💻 Developer

**SPENDLY – Java Expense Tracker**

Developed as a Java programming project to practice Object-Oriented Programming, Collections, and File Handling.

---

⭐ If you find this project useful, feel free to explore the source code and try it yourself!