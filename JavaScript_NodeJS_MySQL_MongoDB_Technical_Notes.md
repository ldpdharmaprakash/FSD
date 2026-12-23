# Technical Session Notes
## JavaScript Fundamentals, Node.js with MySQL and MongoDB

**Course coverage:** JavaScript, DOM, form validation, Node.js, Express.js, MySQL, MongoDB and two full-stack mini projects.

---

# Session 1: JavaScript Fundamentals and DOM

## 1. Introduction to JavaScript

JavaScript is a programming language used to make web pages interactive and dynamic.

### Uses of JavaScript

- Form validation.
- Handling button clicks and other user actions.
- Displaying and updating webpage content.
- Performing calculations.
- Manipulating HTML elements.
- Communicating with backend servers.
- Developing backend applications using Node.js.

### Web development technologies

| Technology | Purpose |
|---|---|
| HTML | Creates the structure of a webpage. |
| CSS | Defines the appearance and layout. |
| JavaScript | Adds functionality and interactivity. |
| Node.js | Executes JavaScript on the server side. |
| MySQL | Stores structured data in tables. |
| MongoDB | Stores data as flexible documents. |

## 2. Adding JavaScript to HTML

There are three ways to include JavaScript in an HTML document.

### 2.1 Inline JavaScript

```html
<button onclick="alert('Hello Students!')">Click Me</button>
```

### 2.2 Internal JavaScript

```html
<!DOCTYPE html>
<html>
<head>
    <title>Internal JavaScript</title>
</head>
<body>
    <button onclick="displayMessage()">Click Me</button>

    <script>
        function displayMessage() {
            alert("Welcome to JavaScript");
        }
    </script>
</body>
</html>
```

### 2.3 External JavaScript

**index.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>External JavaScript</title>
</head>
<body>
    <h2 id="message">Welcome</h2>
    <button onclick="changeMessage()">Click Me</button>

    <script src="script.js"></script>
</body>
</html>
```

**script.js**

```javascript
function changeMessage() {
    document.getElementById("message").textContent =
        "JavaScript is Working!";
}
```

External JavaScript is recommended for larger applications because it separates HTML and JavaScript code.

## 3. JavaScript Variables

Variables are used to store data. JavaScript provides three keywords to declare variables.

| Keyword | Description |
|---|---|
| `var` | Function-scoped. Can be redeclared and reassigned. |
| `let` | Block-scoped. Can be reassigned but cannot be redeclared in the same scope. |
| `const` | Block-scoped. Cannot be reassigned. |

### Example

```javascript
var name = "Arun";
let age = 20;
const college = "BCAS";

console.log(name);
console.log(age);
console.log(college);
```

### Reassigning a variable

```javascript
let marks = 75;
marks = 85;

console.log(marks); // 85
```

Use `let` when a value needs to change and `const` when the variable should not be reassigned. Prefer these over `var` in modern JavaScript.

## 4. JavaScript Data Types

A data type defines the kind of value stored in a variable.

### 4.1 Primitive data types

1. String
2. Number
3. Boolean
4. Undefined
5. Null
6. BigInt
7. Symbol

### Example

```javascript
let studentName = "Arun";
let age = 20;
let mark = 85.5;
let passed = true;
let address;
let phone = null;

console.log(typeof studentName); // string
console.log(typeof age);         // number
console.log(typeof mark);        // number
console.log(typeof passed);      // boolean
console.log(typeof address);     // undefined
console.log(typeof phone);       // object
```

**Note:** `typeof null` returns `"object"` because of a historical JavaScript behaviour.

### 4.2 Non-primitive data types

Common non-primitive values include arrays, objects and functions.

```javascript
let subjects = ["Java", "Python", "DBMS"];

let student = {
    name: "Arun",
    age: 20,
    department: "Computer Technology"
};

console.log(subjects);
console.log(student);
```

## 5. JavaScript Operators

Operators perform operations on values and variables.

### 5.1 Arithmetic operators

| Operator | Meaning | Example |
|---|---|---|
| `+` | Addition | `10 + 5` |
| `-` | Subtraction | `10 - 5` |
| `*` | Multiplication | `10 * 5` |
| `/` | Division | `10 / 5` |
| `%` | Remainder | `10 % 3` |
| `**` | Exponentiation | `2 ** 3` |

### 5.2 Comparison operators

| Operator | Meaning |
|---|---|
| `==` | Equal value |
| `===` | Equal value and equal type |
| `!=` | Not equal |
| `!==` | Not equal value or type |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |

Prefer `===` and `!==` when comparing values because they do not perform automatic type conversion.

### 5.3 Logical operators

| Operator | Meaning |
|---|---|
| `&&` | Logical AND |
| `||` | Logical OR |
| `!` | Logical NOT |

### Example

```javascript
let a = 10;
let b = 5;

console.log(a + b);          // 15
console.log(a - b);          // 5
console.log(a * b);          // 50
console.log(a / b);          // 2
console.log(a % 3);          // 1
console.log(a > b);          // true
console.log(a === b);        // false
console.log(a > 5 && b < 10); // true
```

## 6. Conditional Statements

Conditional statements execute different blocks of code depending on whether a condition is true or false.

### 6.1 if statement

```javascript
let age = 20;

if (age >= 18) {
    console.log("Eligible to Vote");
}
```

### 6.2 if-else statement

```javascript
let mark = 45;

if (mark >= 40) {
    console.log("Pass");
} else {
    console.log("Fail");
}
```

### 6.3 else-if statement

```javascript
let mark = 85;

if (mark >= 90) {
    console.log("Grade A+");
} else if (mark >= 80) {
    console.log("Grade A");
} else if (mark >= 70) {
    console.log("Grade B");
} else if (mark >= 40) {
    console.log("Grade C");
} else {
    console.log("Fail");
}
```

### 6.4 switch statement

```javascript
let day = 2;

switch (day) {
    case 1:
        console.log("Monday");
        break;
    case 2:
        console.log("Tuesday");
        break;
    case 3:
        console.log("Wednesday");
        break;
    default:
        console.log("Invalid Day");
}
```

## 7. JavaScript Loops

Loops execute a block of code repeatedly.

### 7.1 for loop

```javascript
for (let i = 1; i <= 5; i++) {
    console.log(i);
}
```

Output:

```text
1
2
3
4
5
```

### 7.2 while loop

```javascript
let i = 1;

while (i <= 5) {
    console.log(i);
    i++;
}
```

### 7.3 do-while loop

A `do-while` loop executes its body at least once before checking the condition.

```javascript
let i = 1;

do {
    console.log(i);
    i++;
} while (i <= 5);
```

### 7.4 for...of loop

Used to iterate through values in an iterable, such as an array.

```javascript
let subjects = ["Java", "Python", "DBMS"];

for (let subject of subjects) {
    console.log(subject);
}
```

### 7.5 for...in loop

Used to iterate through the enumerable property keys of an object.

```javascript
let student = {
    name: "Arun",
    age: 20,
    department: "CT"
};

for (let key in student) {
    console.log(key, student[key]);
}
```

## 8. JavaScript Functions

A function is a reusable block of code designed to perform a particular task.

### 8.1 Function declaration

```javascript
function addition(a, b) {
    return a + b;
}

console.log(addition(10, 20)); // 30
```

### 8.2 Function without parameters

```javascript
function welcome() {
    console.log("Welcome to JavaScript");
}

welcome();
```

### 8.3 Arrow function

```javascript
const multiplication = (a, b) => {
    return a * b;
};

console.log(multiplication(5, 4)); // 20
```

### 8.4 Function with default parameter

```javascript
function greet(name = "Student") {
    console.log("Welcome " + name);
}

greet();
greet("Arun");
```

## 9. JavaScript Arrays

An array stores multiple values in a single variable. Array indexing starts from zero.

```javascript
let students = ["Arun", "Bala", "Kumar", "Ravi"];

console.log(students);
console.log(students[0]);   // Arun
console.log(students.length); // 4
```

### Important array methods

| Method | Description |
|---|---|
| `push()` | Adds an element at the end. |
| `pop()` | Removes the last element. |
| `unshift()` | Adds an element at the beginning. |
| `shift()` | Removes the first element. |
| `includes()` | Checks whether an element exists. |
| `indexOf()` | Returns the position of an element. |
| `sort()` | Sorts array elements. |
| `reverse()` | Reverses the array. |
| `map()` | Creates a new array by transforming elements. |
| `filter()` | Creates a new array containing matching elements. |

### Example

```javascript
let marks = [70, 80, 90, 60];

marks.push(85);
console.log(marks);

marks.pop();
console.log(marks);

let passedMarks = marks.filter(mark => mark >= 80);
console.log(passedMarks);

let updatedMarks = marks.map(mark => mark + 5);
console.log(updatedMarks);
```

## 10. JavaScript Objects

An object stores data in key-value pairs.

### Creating an object

```javascript
let student = {
    id: 101,
    name: "Arun",
    age: 20,
    department: "Computer Technology"
};

console.log(student.name);
console.log(student.age);
console.log(student.department);
```

### Adding and updating properties

```javascript
student.email = "arun@gmail.com";
student.age = 21;

console.log(student);
```

### Object with a method

```javascript
let studentDetails = {
    name: "Arun",
    mark: 85,

    display: function() {
        console.log(this.name);
        console.log(this.mark);
    }
};

studentDetails.display();
```

## 11. Introduction to DOM

DOM stands for **Document Object Model**. It represents an HTML document as a tree of objects. JavaScript uses the DOM to access, modify, add and remove HTML elements.

### Common DOM methods and properties

| Method or property | Purpose |
|---|---|
| `getElementById()` | Selects an element using its ID. |
| `getElementsByClassName()` | Selects elements using a class name. |
| `getElementsByTagName()` | Selects elements using a tag name. |
| `querySelector()` | Selects the first matching element. |
| `querySelectorAll()` | Selects all matching elements. |
| `createElement()` | Creates a new HTML element. |
| `appendChild()` | Adds an element inside another element. |
| `remove()` | Removes an element. |
| `textContent` | Gets or changes text content. |
| `innerHTML` | Gets or changes HTML content. |
| `value` | Gets or changes a form control's value. |

### 11.1 Changing HTML content

```html
<h2 id="title">Welcome</h2>
<button onclick="changeText()">Change</button>

<script>
function changeText() {
    document.getElementById("title").textContent =
        "Welcome to DOM Manipulation";
}
</script>
```

### 11.2 Changing CSS using JavaScript

```html
<p id="demo">JavaScript DOM</p>
<button onclick="changeStyle()">Change Style</button>

<script>
function changeStyle() {
    let element = document.getElementById("demo");
    element.style.color = "blue";
    element.style.fontSize = "25px";
}
</script>
```

### 11.3 Reading input values

```html
<input type="text" id="username">
<button onclick="displayName()">Submit</button>
<p id="result"></p>

<script>
function displayName() {
    let name = document.getElementById("username").value;
    document.getElementById("result").textContent = name;
}
</script>
```

## 12. JavaScript Event Handling

An event is an action performed by a user or the browser.

### Common events

| Event | Description |
|---|---|
| `click` | User clicks an element. |
| `change` | A form control's value is changed and committed. |
| `input` | The value of an input changes. |
| `mouseover` | Pointer moves over an element. |
| `mouseout` | Pointer moves away from an element. |
| `keyup` | A keyboard key is released. |
| `keydown` | A keyboard key is pressed. |
| `submit` | A form is submitted. |
| `load` | A resource or page finishes loading. |

### Button click event

```html
<button id="btn">Click Here</button>

<script>
document.getElementById("btn").addEventListener(
    "click",
    function() {
        alert("Button Clicked");
    }
);
</script>
```

### Input event

```html
<input type="text" id="name">
<p id="output"></p>

<script>
document.getElementById("name").addEventListener(
    "input",
    function() {
        document.getElementById("output").textContent =
            this.value;
    }
);
</script>
```

## 13. JavaScript Form Validation

Form validation checks whether information entered by the user is correct before the form is processed.

Common validation requirements:

- Name should not be empty.
- Email should have a valid format.
- Password should meet the minimum length.
- Phone number should contain 10 digits.
- Required fields must be filled.

### Complete form validation program

Create a file named `form.html`.

```html
<!DOCTYPE html>
<html>
<head>
    <title>Student Registration</title>
</head>
<body>
    <h2>Student Registration Form</h2>

    <form id="studentForm">
        <label>Name:</label>
        <input type="text" id="name">
        <br><br>

        <label>Email:</label>
        <input type="text" id="email">
        <br><br>

        <label>Password:</label>
        <input type="password" id="password">
        <br><br>

        <label>Phone:</label>
        <input type="text" id="phone">
        <br><br>

        <button type="submit">Register</button>
        <p id="result"></p>
    </form>

    <script>
        document.getElementById("studentForm")
        .addEventListener("submit", function(event) {
            event.preventDefault();

            let name = document.getElementById("name").value.trim();
            let email = document.getElementById("email").value.trim();
            let password = document.getElementById("password").value;
            let phone = document.getElementById("phone").value.trim();
            let result = document.getElementById("result");

            if (name === "") {
                result.textContent = "Please enter your name";
                return;
            }

            let emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

            if (!emailPattern.test(email)) {
                result.textContent = "Enter a valid email";
                return;
            }

            if (password.length < 6) {
                result.textContent =
                    "Password must contain at least 6 characters";
                return;
            }

            if (!/^[0-9]{10}$/.test(phone)) {
                result.textContent =
                    "Enter a valid 10-digit phone number";
                return;
            }

            result.textContent = "Registration Successful!";
            result.style.color = "green";
        });
    </script>
</body>
</html>
```

### Explanation

1. `preventDefault()` prevents the browser from submitting the form immediately.
2. `value` retrieves the input field value.
3. `trim()` removes leading and trailing spaces.
4. Regular expressions check email and phone number formats.
5. Conditional statements check each input.
6. `textContent` displays the validation result.

**Note:** Client-side validation improves user experience, but the backend must also validate all incoming data.

---

# Session 2: Node.js with MySQL

## 1. Introduction to Node.js

Node.js is a JavaScript runtime environment that allows JavaScript code to execute outside a web browser.

It is commonly used to develop backend applications, APIs and database-connected applications.

### Applications of Node.js

- Backend web development.
- REST API development.
- Database connectivity.
- Real-time applications.
- Server-side programming.

### Basic application architecture

```text
Client / Browser
       |
       | HTTP Request
       v
Node.js Server
       |
       | SQL Query
       v
MySQL Database
       |
       | Database Result
       v
Node.js Server
       |
       | HTTP Response
       v
Client / Browser
```

## 2. Installing Node.js

1. Download Node.js from https://nodejs.org/.
2. Install Node.js.
3. Open Command Prompt or the VS Code terminal.
4. Check the installed versions.

```bash
node -v
npm -v
```

Node.js executes JavaScript programs. npm is the package manager used to install Node.js libraries.

## 3. Creating a Node.js project

Create a project folder and open it in the terminal.

```bash
mkdir student-mysql
cd student-mysql
npm init -y
```

Install the required packages.

```bash
npm install express mysql2 cors
```

### Packages used

| Package | Purpose |
|---|---|
| `express` | Creates the web server and API routes. |
| `mysql2` | Connects Node.js with MySQL. |
| `cors` | Allows cross-origin browser requests. |

## 4. Creating a MySQL database

Open MySQL Workbench or phpMyAdmin and execute the following SQL commands.

### Create database

```sql
CREATE DATABASE studentdb;
```

### Select database

```sql
USE studentdb;
```

### Create student table

```sql
CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL,
    department VARCHAR(100),
    age INT
);
```

### Insert sample records

```sql
INSERT INTO students (name, email, department, age)
VALUES
('Arun', 'arun@gmail.com', 'CT', 20),
('Bala', 'bala@gmail.com', 'CT', 21),
('Kumar', 'kumar@gmail.com', 'BCA', 20);
```

### Display records

```sql
SELECT * FROM students;
```

## 5. Connecting Node.js with MySQL

Create a file named `db.js`.

```javascript
const mysql = require("mysql2");

const db = mysql.createConnection({
    host: "localhost",
    user: "root",
    password: "YOUR_MYSQL_PASSWORD",
    database: "studentdb"
});

db.connect(function(err) {
    if (err) {
        console.log("Database Connection Failed");
        console.log(err);
        return;
    }

    console.log("MySQL Connected Successfully");
});

module.exports = db;
```

Replace `YOUR_MYSQL_PASSWORD` with the actual MySQL password. If the local MySQL account has no password, use an empty string.

**Security note:** For real applications, store database credentials in environment variables instead of committing them to source code.

## 6. Creating a Node.js server

Create `server.js`.

```javascript
const express = require("express");
const cors = require("cors");
const db = require("./db");

const app = express();

app.use(cors());
app.use(express.json());
app.use(express.static("public"));

app.listen(3000, function() {
    console.log("Server running at http://localhost:3000");
});
```

Run the application.

```bash
node server.js
```

The server listens on port `3000`.

## 7. CRUD operations using Node.js and MySQL

CRUD stands for Create, Read, Update and Delete.

| Operation | Meaning | SQL command | HTTP method |
|---|---|---|---|
| Create | Insert a record | `INSERT` | POST |
| Read | Retrieve records | `SELECT` | GET |
| Update | Modify a record | `UPDATE` | PUT |
| Delete | Remove a record | `DELETE` | DELETE |

### 7.1 CREATE – Insert a student record

Add this route to `server.js`.

```javascript
app.post("/students", function(req, res) {
    const { name, email, department, age } = req.body;

    const sql = `
        INSERT INTO students (name, email, department, age)
        VALUES (?, ?, ?, ?)
    `;

    db.query(sql, [name, email, department, age], function(err, result) {
        if (err) {
            return res.status(500).json({ error: err.message });
        }

        res.status(201).json({
            message: "Student Added Successfully",
            id: result.insertId
        });
    });
});
```

### 7.2 READ – Display student records

```javascript
app.get("/students", function(req, res) {
    const sql = "SELECT * FROM students";

    db.query(sql, function(err, result) {
        if (err) {
            return res.status(500).json({ error: err.message });
        }

        res.json(result);
    });
});
```

### 7.3 UPDATE – Modify a student record

```javascript
app.put("/students/:id", function(req, res) {
    const { name, email, department, age } = req.body;

    const sql = `
        UPDATE students
        SET name = ?, email = ?, department = ?, age = ?
        WHERE id = ?
    `;

    db.query(
        sql,
        [name, email, department, age, req.params.id],
        function(err, result) {
            if (err) {
                return res.status(500).json({ error: err.message });
            }

            if (result.affectedRows === 0) {
                return res.status(404).json({
                    message: "Student Not Found"
                });
            }

            res.json({ message: "Student Updated Successfully" });
        }
    );
});
```

### 7.4 DELETE – Remove a student record

```javascript
app.delete("/students/:id", function(req, res) {
    const sql = "DELETE FROM students WHERE id = ?";

    db.query(sql, [req.params.id], function(err, result) {
        if (err) {
            return res.status(500).json({ error: err.message });
        }

        if (result.affectedRows === 0) {
            return res.status(404).json({
                message: "Student Not Found"
            });
        }

        res.json({ message: "Student Deleted Successfully" });
    });
});
```

**Important:** The `?` placeholders are used for parameterized queries. They help prevent SQL injection.

## 8. Connecting HTML, CSS and JavaScript with Node.js and MySQL

### Project structure

```text
student-mysql/
│
├── db.js
├── server.js
├── package.json
│
└── public/
    ├── index.html
    ├── style.css
    └── script.js
```

The line below in `server.js` makes the files in the `public` folder available to the browser.

```javascript
app.use(express.static("public"));
```

### 8.1 index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>Student Management System</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h2>Student Management System</h2>

    <form id="studentForm">
        <input type="hidden" id="studentId">

        <input type="text" id="name"
               placeholder="Student Name" required>

        <input type="email" id="email"
               placeholder="Email" required>

        <input type="text" id="department"
               placeholder="Department" required>

        <input type="number" id="age"
               placeholder="Age" required>

        <button type="submit">Save Student</button>
    </form>

    <h3>Student Records</h3>

    <table border="1">
        <thead>
            <tr>
                <th>ID</th>
                <th>Name</th>
                <th>Email</th>
                <th>Department</th>
                <th>Age</th>
                <th>Actions</th>
            </tr>
        </thead>
        <tbody id="studentList"></tbody>
    </table>

    <script src="script.js"></script>
</body>
</html>
```

### 8.2 style.css

```css
body {
    font-family: Arial, sans-serif;
    margin: 30px;
    background: #f2f2f2;
}

h2, h3 {
    text-align: center;
}

form {
    width: 350px;
    margin: 20px auto;
    padding: 20px;
    background: white;
}

input {
    width: 95%;
    padding: 10px;
    margin-bottom: 10px;
}

button {
    padding: 10px;
    cursor: pointer;
}

table {
    width: 100%;
    border-collapse: collapse;
    background: white;
}

th, td {
    padding: 10px;
    text-align: center;
}
```

### 8.3 script.js

```javascript
const API = "/students";

const form = document.getElementById("studentForm");

async function loadStudents() {
    const response = await fetch(API);
    const students = await response.json();

    const list = document.getElementById("studentList");
    list.innerHTML = "";

    students.forEach(student => {
        const row = document.createElement("tr");

        // Use textContent to display database values safely.
        [
            student.id,
            student.name,
            student.email,
            student.department,
            student.age
        ].forEach(value => {
            const cell = document.createElement("td");
            cell.textContent = value ?? "";
            row.appendChild(cell);
        });

        const actions = document.createElement("td");

        const editButton = document.createElement("button");
        editButton.textContent = "Edit";
        editButton.addEventListener("click", () => editStudent(student.id));

        const deleteButton = document.createElement("button");
        deleteButton.textContent = "Delete";
        deleteButton.addEventListener("click", () => deleteStudent(student.id));

        actions.append(editButton, deleteButton);
        row.appendChild(actions);
        list.appendChild(row);
    });
}

form.addEventListener("submit", async function(event) {
    event.preventDefault();

    const id = document.getElementById("studentId").value;

    const student = {
        name: document.getElementById("name").value.trim(),
        email: document.getElementById("email").value.trim(),
        department: document.getElementById("department").value.trim(),
        age: Number(document.getElementById("age").value)
    };

    const url = id ? `${API}/${id}` : API;
    const method = id ? "PUT" : "POST";

    const response = await fetch(url, {
        method: method,
        headers: {
            "Content-Type": "application/json"
        },
        body: JSON.stringify(student)
    });

    const result = await response.json();

    if (!response.ok) {
        alert(result.error || result.message || "Request failed");
        return;
    }

    alert(result.message);
    form.reset();
    document.getElementById("studentId").value = "";

    loadStudents();
});

async function editStudent(id) {
    const response = await fetch(API);
    const students = await response.json();

    const student = students.find(s => s.id === id);

    if (!student) {
        alert("Student not found");
        return;
    }

    document.getElementById("studentId").value = student.id;
    document.getElementById("name").value = student.name;
    document.getElementById("email").value = student.email;
    document.getElementById("department").value = student.department;
    document.getElementById("age").value = student.age;
}

async function deleteStudent(id) {
    if (!confirm("Are you sure you want to delete?")) {
        return;
    }

    const response = await fetch(`${API}/${id}`, {
        method: "DELETE"
    });

    const result = await response.json();

    if (!response.ok) {
        alert(result.error || result.message || "Delete failed");
        return;
    }

    alert(result.message);
    loadStudents();
}

loadStudents();
```

### 8.4 Running the MySQL project

1. Start the MySQL server.
2. Create the `studentdb` database and `students` table.
3. Open the project folder in VS Code.
4. Install the packages:

```bash
npm install
```

5. Check the MySQL connection settings in `db.js`.
6. Start the Node.js server:

```bash
node server.js
```

7. Open the browser:

```text
http://localhost:3000
```

Students can now add, view, edit and delete student records.

---

# Session 3: Node.js with MongoDB

## 1. Introduction to MongoDB

MongoDB is a NoSQL database management system used to store data in flexible, JSON-like documents.

Unlike MySQL, MongoDB does not store data in traditional relational tables.

### MySQL and MongoDB comparison

| MySQL | MongoDB |
|---|---|
| Relational database | NoSQL database |
| Stores data in tables | Stores data in collections |
| Uses rows and columns | Uses documents and fields |
| Uses SQL | Uses MongoDB query operations |
| Uses table schemas | Supports flexible document structures |
| Uses primary keys | Uses the `_id` field |

### MongoDB structure

```text
Database
   |
   └── Collection
          |
          ├── Document 1
          ├── Document 2
          └── Document 3
```

### Example MongoDB document

```json
{
    "_id": "unique_id",
    "name": "Arun",
    "email": "arun@gmail.com",
    "department": "CT",
    "age": 20
}
```

## 2. Installing MongoDB

MongoDB can be used through the following tools:

1. **MongoDB Community Server:** Local database server.
2. **MongoDB Atlas:** Cloud database service.
3. **MongoDB Compass:** Graphical database management tool.

Official websites:

- MongoDB Community Server: https://www.mongodb.com/try/download/community
- MongoDB Compass: https://www.mongodb.com/products/tools/compass
- MongoDB Atlas: https://www.mongodb.com/cloud/atlas

For classroom practical sessions, students can use MongoDB Community Server with MongoDB Compass or MongoDB Atlas.

## 3. Creating a Node.js MongoDB project

Create a folder and initialize the project.

```bash
mkdir student-mongodb
cd student-mongodb
npm init -y
```

Install the required packages.

```bash
npm install express mongoose cors
```

### Packages used

| Package | Purpose |
|---|---|
| `express` | Creates the backend server. |
| `mongoose` | Connects Node.js with MongoDB and provides schema-based data modelling. |
| `cors` | Enables cross-origin requests. |

## 4. Connecting Node.js with MongoDB

Create a file named `server.js`.

```javascript
const express = require("express");
const mongoose = require("mongoose");
const cors = require("cors");

const app = express();

app.use(cors());
app.use(express.json());
app.use(express.static("public"));

mongoose.connect("mongodb://127.0.0.1:27017/studentdb")
    .then(() => {
        console.log("MongoDB Connected Successfully");
    })
    .catch(err => {
        console.log("Database Connection Error", err);
    });

app.listen(3000, function() {
    console.log("Server running on port 3000");
});
```

### Explanation

- `mongoose.connect()` establishes the database connection.
- `127.0.0.1` represents the local computer.
- `27017` is MongoDB's default port.
- `studentdb` is the database name.
- Mongoose can create the database when data is first written.

For MongoDB Atlas, replace the local connection string with the connection URI provided by Atlas. Keep credentials in environment variables.

## 5. Creating a MongoDB schema and model

A schema defines the structure and validation rules for documents managed through a Mongoose model.

Add the following code after creating the Express application.

```javascript
const studentSchema = new mongoose.Schema({
    name: {
        type: String,
        required: true
    },

    email: {
        type: String,
        required: true
    },

    department: {
        type: String,
        required: true
    },

    age: {
        type: Number,
        required: true
    }
});

const Student = mongoose.model("Student", studentSchema);
```

### Explanation

- `mongoose.Schema()` defines the document structure.
- `type` defines the data type.
- `required` makes a field mandatory.
- `mongoose.model()` creates a model to interact with the collection.

The default collection name generated from the `Student` model is `students`.

## 6. CRUD operations using Node.js and MongoDB

### 6.1 CREATE – Insert a student record

```javascript
app.post("/students", async function(req, res) {
    try {
        const student = await Student.create(req.body);

        res.status(201).json({
            message: "Student Added Successfully",
            student: student
        });
    } catch (err) {
        res.status(400).json({ error: err.message });
    }
});
```

### 6.2 READ – Display student records

```javascript
app.get("/students", async function(req, res) {
    try {
        const students = await Student.find();
        res.json(students);
    } catch (err) {
        res.status(500).json({ error: err.message });
    }
});
```

### 6.3 UPDATE – Modify a student record

```javascript
app.put("/students/:id", async function(req, res) {
    try {
        const student = await Student.findByIdAndUpdate(
            req.params.id,
            req.body,
            { new: true, runValidators: true }
        );

        if (!student) {
            return res.status(404).json({
                message: "Student Not Found"
            });
        }

        res.json({
            message: "Student Updated Successfully",
            student: student
        });
    } catch (err) {
        res.status(400).json({ error: err.message });
    }
});
```

### 6.4 DELETE – Remove a student record

```javascript
app.delete("/students/:id", async function(req, res) {
    try {
        const student = await Student.findByIdAndDelete(req.params.id);

        if (!student) {
            return res.status(404).json({
                message: "Student Not Found"
            });
        }

        res.json({
            message: "Student Deleted Successfully"
        });
    } catch (err) {
        res.status(400).json({ error: err.message });
    }
});
```

## 7. Complete MongoDB project structure

```text
student-mongodb/
│
├── server.js
├── package.json
│
└── public/
    ├── index.html
    ├── style.css
    └── script.js
```

The frontend files can use the same HTML, CSS and JavaScript structure explained in Session 2. The frontend sends requests to the Node.js API.

### MongoDB API endpoints

| HTTP method | Endpoint | Operation |
|---|---|---|
| POST | `/students` | Insert student |
| GET | `/students` | Display students |
| PUT | `/students/:id` | Update student |
| DELETE | `/students/:id` | Delete student |

## 8. Important MongoDB methods

| Method | Description |
|---|---|
| `create()` | Inserts a document. |
| `find()` | Retrieves multiple documents. |
| `findById()` | Retrieves a document using its ID. |
| `findOne()` | Retrieves one matching document. |
| `findByIdAndUpdate()` | Updates a document using its ID. |
| `findByIdAndDelete()` | Deletes a document using its ID. |
| `countDocuments()` | Counts matching documents. |

---

# Session 4: Mini Project Development

## Mini Project 1: Student Management System Using MySQL

### 1. Project title

**Student Management System Using HTML, CSS, JavaScript, Node.js and MySQL**

### 2. Project objective

To develop a web-based application that allows users to manage student information using CRUD operations.

### 3. Technologies used

| Technology | Usage |
|---|---|
| HTML | Frontend structure |
| CSS | Frontend design |
| JavaScript | Client-side functionality |
| Node.js | Backend development |
| Express.js | API development |
| MySQL | Database storage |
| mysql2 | Database connectivity |

### 4. Project modules

#### Module 1: Student Registration

- Enter student name.
- Enter email address.
- Enter department.
- Enter age.
- Save student details.

#### Module 2: Student Record Display

- Retrieve records from MySQL.
- Display records in an HTML table.
- Show student information.

#### Module 3: Student Record Update

- Select an existing student.
- Retrieve the student's information.
- Modify the details.
- Save updated information.

#### Module 4: Student Record Deletion

- Select the student record.
- Confirm deletion.
- Delete the record from MySQL.

### 5. Database design

**Database name:** `studentdb`

**Table name:** `students`

| Field | Data type | Description |
|---|---|---|
| id | INT | Primary key |
| name | VARCHAR(100) | Student name |
| email | VARCHAR(100) | Student email |
| department | VARCHAR(100) | Department |
| age | INT | Student age |

### 6. Expected output

The application should provide:

1. Student registration form.
2. Student details table.
3. Edit button for every student.
4. Delete button for every student.
5. Success and error messages.

### 7. Project workflow

```text
Start
  |
  v
Open Student Management Website
  |
  v
Enter Student Details
  |
  v
JavaScript Form Validation
  |
  v
Send Data to Node.js
  |
  v
Execute MySQL Query
  |
  v
Store Student Record
  |
  v
Display Student Details
  |
  v
Edit / Delete Records
  |
  v
End
```

---

## Mini Project 2: Student Management System Using MongoDB

### 1. Project title

**Student Management System Using HTML, CSS, JavaScript, Node.js and MongoDB**

### 2. Project objective

To develop a student management application using MongoDB as the database and Node.js as the backend.

### 3. Technologies used

| Technology | Usage |
|---|---|
| HTML | Frontend structure |
| CSS | Frontend design |
| JavaScript | Frontend functionality |
| Node.js | Backend |
| Express.js | API development |
| MongoDB | Database |
| Mongoose | Database connectivity |

### 4. Project modules

#### Module 1: Student Registration

- Enter student information.
- Validate input fields.
- Store information in MongoDB.

#### Module 2: Student Details

- Retrieve student documents.
- Display student records.
- Show student information in a table.

#### Module 3: Update Student

- Select the student.
- Retrieve existing details.
- Update student information.

#### Module 4: Delete Student

- Select a student.
- Confirm deletion.
- Remove the document from MongoDB.

### 5. Database design

**Database name:** `studentdb`

**Collection name:** `students`

Example document:

```json
{
    "name": "Arun",
    "email": "arun@gmail.com",
    "department": "Computer Technology",
    "age": 20
}
```

MongoDB automatically generates an `_id` field for each document.

### 6. Expected output

The application should provide:

1. Student registration form.
2. Student record display.
3. Edit student option.
4. Delete student option.
5. Database operations using MongoDB.

### 7. Project workflow

```text
Start
  |
  v
Open Student Management Website
  |
  v
Enter Student Details
  |
  v
JavaScript Validation
  |
  v
Send Request to Node.js
  |
  v
Mongoose Model
  |
  v
MongoDB Collection
  |
  v
Store Student Document
  |
  v
Display Student Records
  |
  v
Edit / Delete Documents
  |
  v
End
```

---

# Additional Practical Exercises

## Exercise 1: JavaScript Fundamentals

1. Write a JavaScript program to add two numbers.
2. Write a program to check whether a number is even or odd.
3. Write a program to find the largest of three numbers.
4. Write a program to display numbers from 1 to 100.
5. Write a program to calculate the factorial of a number.
6. Write a program to reverse a string.
7. Write a program to find the largest element in an array.
8. Write a program to display student information using an object.
9. Create a webpage that changes text when a button is clicked.
10. Develop a student registration form with JavaScript validation.

## Exercise 2: Node.js with MySQL

1. Create a MySQL database named `college`.
2. Create a table named `students`.
3. Insert five student records.
4. Connect Node.js with MySQL.
5. Retrieve all student records.
6. Insert a new student using an HTML form.
7. Update an existing student record.
8. Delete a student record.
9. Display all records in an HTML table.
10. Develop a complete CRUD application.

## Exercise 3: Node.js with MongoDB

1. Create a MongoDB database named `college`.
2. Create a collection named `students`.
3. Insert five student documents.
4. Connect Node.js with MongoDB.
5. Retrieve all student documents.
6. Insert a new student document.
7. Update an existing student document.
8. Delete a student document.
9. Display documents in an HTML table.
10. Develop a complete CRUD application.

## Exercise 4: Mini Project Enhancements

Enhance both mini projects by implementing:

1. Search student by name.
2. Search student by department.
3. Display total student count.
4. Validate email and phone number.
5. Prevent duplicate email registration.
6. Display appropriate success and error messages.
7. Add Bootstrap for responsive design.
8. Add a navigation bar.
9. Add a dashboard.
10. Implement basic login authentication as an additional module.

---

# Important Concepts to Remember

| Concept | Explanation |
|---|---|
| JavaScript | Programming language for web interactivity. |
| DOM | Represents HTML documents as objects. |
| Event handling | Responds to user or browser actions. |
| Form validation | Checks user input before processing. |
| Node.js | Executes JavaScript outside the browser. |
| Express.js | Framework for developing web servers and APIs. |
| API | Interface for communication between applications. |
| CRUD | Create, Read, Update and Delete. |
| MySQL | Relational database management system. |
| MongoDB | NoSQL document-oriented database. |
| Mongoose | Object Data Modeling library for MongoDB. |
| HTTP methods | GET, POST, PUT and DELETE. |

# Final Learning Outcomes

After completing these technical sessions, students will be able to:

1. Develop interactive web pages using JavaScript.
2. Apply JavaScript conditions, loops, functions, arrays and objects.
3. Manipulate HTML elements using DOM methods.
4. Implement client-side form validation and event handling.
5. Create backend applications using Node.js and Express.js.
6. Connect Node.js applications with MySQL databases.
7. Connect Node.js applications with MongoDB databases.
8. Implement CRUD operations using both database systems.
9. Integrate HTML, CSS, JavaScript and Node.js into full-stack applications.
10. Develop two database-driven Student Management System mini projects.

---

## Recommended Teaching Sequence

| Session | Practical activity | Expected result |
|---|---|---|
| 1 | JavaScript programs and registration form validation | Interactive webpage |
| 2 | MySQL connection and CRUD implementation | MySQL-based student application |
| 3 | MongoDB connection and CRUD implementation | MongoDB-based student application |
| 4 | Complete both mini projects | Two working full-stack applications |

**Implementation note:** Students should run the backend server separately from the browser, keep database credentials on the server side, and use the frontend only to communicate with backend APIs. Client-side validation should always be supported by backend validation.
