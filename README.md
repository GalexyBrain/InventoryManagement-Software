# Inventory Management Software (Java Swing + MySQL)

A small **Java Swing** desktop application to manage inventory stored in a **MySQL** database. It supports item master data, stock-in/stock-out transactions, price updates, simple item lookup, and printable-style reports.

> Entry points:
> - `LoginWindow` (recommended)
> - `Main_Window` (useful for first-time setup / bootstrapping)

---

## What you can do

- **Create database tables** from the UI
  - `Items` (item master + current quantity + price)
  - `Trans` (transaction history)
  - `Users` (login users)
- **User management**
  - Create new users
  - Login using the `Users` table
- **Inventory operations**
  - Add new items
  - Record transactions:
    - `p` = purchase (adds to stock)
    - `s` = sale (subtracts from stock)
  - Change an item’s price
- **Queries & Reports**
  - Item query by item number
  - Stock report (lists all items)
  - Transaction report (lists all transactions)

---

## Tech stack

- Java (Swing/AWT UI)
- JDBC
- MySQL
- MySQL Connector/J (JDBC driver)

---

## Project layout

```

InventoryManagement-Software-main/
Inventory_Management/
*.java                 # All sources (default package)
out/                      # IntelliJ build output (compiled classes)
*.iml / .idea/            # IntelliJ project files

````

There are **no Java packages** in this project (everything is in the *default package*), so keep the `.java` files together when compiling/running.

---

## Prerequisites

1. **JDK 8+**
2. **MySQL Server** running locally (or reachable over the network)
3. **MySQL Connector/J**
   - The IntelliJ module file references: `mysql-connector-java-8.0.19.jar`

---

## Database setup

### 1) Create the database

Create the `dbinv` database in MySQL:

```sql
CREATE DATABASE dbinv;
````

### 2) Create a MySQL user (or update the app credentials)

The code currently uses **hardcoded** connection details in multiple files:

```java
DriverManager.getConnection(
  "jdbc:mysql://localhost:3306/dbinv",
  "Thejus",
  "root"
);
```

You have two options:

* **Option A (recommended):** change the username/password in code to match your environment.
* **Option B:** create a matching MySQL user and grant permissions:

```sql
CREATE USER 'Thejus'@'localhost' IDENTIFIED BY 'root';
GRANT ALL PRIVILEGES ON dbinv.* TO 'Thejus'@'localhost';
FLUSH PRIVILEGES;
```

> If you’re using MySQL 8+ with different auth plugins, adjust as needed.

### 3) Create tables

You can create tables from the app (Main Menu → **Create Table**), or run SQL directly:

```sql
USE dbinv;

CREATE TABLE Items (
  itemno INT PRIMARY KEY,
  itemname VARCHAR(20) NOT NULL,
  grade CHAR(1),
  qty INT,
  price DOUBLE
);

CREATE TABLE Trans (
  Titemno INT NOT NULL,
  Ttype CHAR NOT NULL,
  Tdate VARCHAR(20),
  Tqty INT,
  Tprice DOUBLE
);

CREATE TABLE Users (
  username VARCHAR(20) PRIMARY KEY,
  password VARCHAR(20) NOT NULL
);
```

---

## How to run

### Option 1: IntelliJ IDEA (easiest)

1. Open the project folder in IntelliJ.
2. Add the **MySQL Connector/J** `.jar` to your project/module dependencies.

   * The project’s `.iml` references a local Windows path (example):

     * `C:/JDK_8 Installation/Java-SQL-Connector/mysql-connector-java-8.0.19.jar`
   * Replace that with your local jar path (or add it via *Project Structure → Libraries*).
3. Run one of these classes:

   * **First time:** `Main_Window` (create tables + create your first user)
   * **Normal use:** `LoginWindow`

### Option 2: Command line

1. Download **MySQL Connector/J** and place it somewhere, for example:

```
lib/mysql-connector-j-8.0.xx.jar
```

2. Compile and run (macOS/Linux):

```bash
cd Inventory_Management
javac -cp ".:../lib/mysql-connector-j-8.0.xx.jar" *.java
java  -cp ".:../lib/mysql-connector-j-8.0.xx.jar" LoginWindow
```

3. Compile and run (Windows PowerShell / cmd):

```bat
cd Inventory_Management
javac -cp ".;..\lib\mysql-connector-j-8.0.xx.jar" *.java
java  -cp ".;..\lib\mysql-connector-j-8.0.xx.jar" LoginWindow
```

> If you get a `No suitable driver` error, the connector jar is not on your runtime classpath.

---

## First-time usage flow

Because login requires an existing user, a simple bootstrap flow is:

1. Run `Main_Window`
2. **Create tables** (Items / Trans / Users)
3. Open **User Entry** and create your first user
4. Close the app
5. Run `LoginWindow` and login with the user you created

---

## Notes & limitations

* Passwords are stored in **plain text** in the `Users` table (no hashing).
* Database credentials are **hardcoded** in many classes (search for `DriverManager.getConnection(...)`).
* Date is stored as `VARCHAR(20)` in `Trans` (you can use `YYYY-MM-DD` or any format you want).
* UI and data validation is basic; inputs like overly long names may fail based on column limits.

---

## Suggested improvements

If you plan to continue this project, good next steps:

* Move DB settings into a single config file (or a `DBUtil` helper class)
* Use password hashing (e.g., BCrypt) instead of plain-text passwords
* Add a build tool (Maven/Gradle) and bundle the JDBC driver properly
* Convert the default package into real packages (e.g., `ui`, `db`, `models`)
