---
tags:
  - cheat-sheet
  - php
  - basics
---
# 🐘 PHP Cheat Sheet

---

## 📌 1. Basic Syntax

```php
<?php
// Single-line comment
/* Multi-line
   comment */

// Output
echo "Hello, World!";
print "Hi";

// Variables
$name = "Ali";
$age = 25;
$is_active = true;

// Constants
define("PI", 3.1416);
const SITE = "example.com";

// Data types: int, float, string, bool, array, object, NULL
```

---

## 📌 2. Strings

```php
$txt = "PHP";

// Concatenation
echo "I love " . $txt;

// Interpolation (double quotes only)
echo "I love $txt";

// String functions
echo strlen("Hello");    // 5
echo strrev("PHP");      // PHP reversed
echo strpos("Hello", "o"); // 4
echo strtoupper("php");  // PHP
```

---

## 📌 3. Arrays

```php
// Indexed array
$colors = ["red", "green", "blue"];
echo $colors[0]; // red

// Associative array
$person = ["name" => "Ali", "age" => 25];
echo $person["name"];

// Multidimensional
$matrix = [[1,2],[3,4]];
echo $matrix[1][0]; // 3

// Array functions
array_push($colors, "yellow");
echo count($colors);
print_r($colors);
```

---

## 📌 4. Operators

```php
// Arithmetic: + - * / % **
// Comparison: == === != !== > < >= <=
// Logical: and, or, &&, ||, !
// String: . (concat)
// Increment/Decrement: ++ --
```

---

## 📌 5. Control Flow

```php
// If / Else
if ($age > 18) {
    echo "Adult";
} elseif ($age == 18) {
    echo "Just turned adult";
} else {
    echo "Minor";
}

// Switch
switch ($name) {
    case "Ali": echo "Welcome Ali"; break;
    default: echo "Who are you?";
}

// Loops
for ($i = 0; $i < 5; $i++) echo $i;
while ($age < 30) { echo $age; $age++; }
foreach ($colors as $c) echo $c;
```

---

## 📌 6. Functions

```php
function greet($name = "World") {
    return "Hello, $name!";
}

echo greet("Ali");  // Hello, Ali
echo greet();       // Hello, World

// Anonymous function
$square = function($n) { return $n * $n; };
echo $square(5);
```

---

## 📌 7. Forms & Superglobals

```php
// $_GET, $_POST, $_REQUEST, $_SESSION, $_COOKIE, $_SERVER
echo $_SERVER['PHP_SELF'];   // current file
echo $_SERVER['SERVER_NAME'];

// Example form
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $name = $_POST['name'];
    echo "Hello $name";
}
```

---

## 📌 8. File Handling

```php
// Write
$file = fopen("test.txt", "w");
fwrite($file, "Hello World");
fclose($file);

// Read
$file = fopen("test.txt", "r");
echo fread($file, filesize("test.txt"));
fclose($file);

// Read line by line
$file = fopen("test.txt", "r");
while (!feof($file)) {
    echo fgets($file);
}
fclose($file);
```

---

## 📌 9. OOP

```php
class Person {
    public $name;
    public $age;

    function __construct($name, $age) {
        $this->name = $name;
        $this->age = $age;
    }

    function greet() {
        return "Hi, I'm $this->name!";
    }
}

$p = new Person("Ali", 25);
echo $p->greet();
```

---

## 📌 10. Database (MySQL with PDO)

```php
try {
    $pdo = new PDO("mysql:host=localhost;dbname=test", "root", "");
    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

    // Insert
    $stmt = $pdo->prepare("INSERT INTO users (name, age) VALUES (?, ?)");
    $stmt->execute(["Ali", 25]);

    // Select
    $stmt = $pdo->query("SELECT * FROM users");
    foreach ($stmt as $row) {
        echo $row["name"];
    }
} catch (PDOException $e) {
    echo "Error: " . $e->getMessage();
}
```

---

## 📌 11. Sessions & Cookies

```php
// Session
session_start();
$_SESSION["user"] = "Ali";
echo $_SESSION["user"];

// Cookie
setcookie("username", "Ali", time() + 3600, "/");
echo $_COOKIE["username"];
```

---

## 📌 12. Error Handling

```php
try {
    throw new Exception("Something went wrong!");
} catch (Exception $e) {
    echo "Caught: " . $e->getMessage();
}
```

---

## 📌 13. Common Functions

```php
date_default_timezone_set("Africa/Algiers");
echo date("Y-m-d H:i:s");

var_dump($person);   // Debug
isset($name);        // true if set
empty($var);         // true if empty
```

---

## 📌 14. Modern PHP (7+ / 8+ features)

```php
// Type declarations
function add(int $a, int $b): int {
    return $a + $b;
}

// Null coalescing operator
$username = $_GET['user'] ?? 'Guest';

// Arrow functions
$square = fn($n) => $n * $n;
```

---
