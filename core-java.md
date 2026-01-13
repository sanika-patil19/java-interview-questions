
### 1. **What is Java?**

**Answer:**
Java is a **high-level, object-oriented, platform-independent programming language** developed by Sun Microsystems in 1995. It is designed to be **portable, secure, and robust**, making it widely used for building applications ranging from desktop to web to mobile.

Features:

* Object-oriented (supports classes, objects, inheritance, polymorphism, encapsulation, and abstraction)
* Platform-independent (write once, run anywhere)
* Strong memory management through garbage collection
* Multithreading and exception handling support

---

### 2. **Is Java platform-independent? How?**

**Answer:**
Yes, Java is **platform-independent at the source and bytecode level**. This means that Java code can run on **any operating system** without modification.

**How it works:**

1. Java source code (`.java`) is compiled into **bytecode** (`.class`) by the Java compiler.
2. Bytecode is **not OS-specific**.
3. The **JVM (Java Virtual Machine)** executes bytecode on the host machine. Every platform has its own JVM implementation, which allows the same bytecode to run anywhere.

Example explanation: You can write code on Windows, compile it, and the same `.class` file can run on Linux or Mac without any change.

---

### 3. **What is JVM, JRE, and JDK?**

**Answer:**

* **JVM (Java Virtual Machine):**
  It is a **runtime engine** that executes Java bytecode and provides a platform-independent environment.

  * Converts bytecode to machine code.
  * Handles memory management and garbage collection.

* **JRE (Java Runtime Environment):**
  It contains the **JVM and core libraries** required to run Java programs.

  * If you want to **run** Java programs, JRE is enough.

* **JDK (Java Development Kit):**
  It includes **JRE + development tools** (compiler `javac`, debugger, documentation tools).

  * If you want to **write, compile, and run** Java programs, you need the JDK.

---

### 4. **What is the difference between JVM, JRE, and JDK?**

**Answer:**

| Feature   | JVM                                | JRE                                       |JDK      
| Full Form | Java Virtual Machine               | Java Runtime Environment                  | Java Development Kit                            |
| Purpose   | Executes Java bytecode             | Provides environment to run Java programs | Provides tools to develop  and run Java programs |
| Includes  | Bytecode engine, memory management | JVM + libraries                           | JRE + compiler + debugger + tools               |
| Use       | Run                                | Run                                       | Develop + Run                                   |

 You can also:

> Think of JDK as **kitchen with all tools**, JRE as **cooking space**, JVM as **the stove** where the actual cooking (execution) happens.

---

### 5. **What is a class loader in Java?**

**Answer:**
A **class loader** is a part of the JVM responsible for **loading classes into memory at runtime**. Java supports **dynamic class loading**, which means classes are loaded **when needed** rather than at the start.

**Types of class loaders:**

1. **Bootstrap Class Loader:** Loads core Java classes (like `java.lang.*`).
2. **Extension Class Loader:** Loads classes from the `ext` directory or extensions.
3. **System / Application Class Loader:** Loads classes from the application's classpath.

**Use case:** Explains how Java supports **dynamic linking**, meaning you can load new classes at runtime without restarting the JVM.

---

### 6. **What is JIT (Just-In-Time) Compiler?**

**Answer:**
The **JIT compiler** is part of the JVM that **improves performance** by converting Java bytecode into **native machine code at runtime**.

* Normally, JVM interprets bytecode line by line, which is slower.
* JIT compiler **compiles frequently executed code (hot spots) into machine code**, making it **faster on repeated execution**.
* This is why Java can achieve performance close to compiled languages like C++.

* it’s a **runtime optimization technique**.

---

### 7. **What is the meaning of `public static void main(String[] args)`?**

**Answer:**
This is the **entry point of any Java program**. Let’s break it down:

* `public` → Accessible by JVM from anywhere.
* `static` → JVM can call this method **without creating an object** of the class.
* `void` → Does not return any value.
* `main` → Name of the method recognized by JVM as the starting point.
* `String[] args` → Array of command-line arguments passed when the program runs.

 **signature must be exact**; otherwise, JVM will not recognize it.

---

### 8. **Why is the main method static? What happens if it isn’t?**

**Answer:**

* `main` is static because **JVM calls it before any object is created**.
* If it’s **non-static**, JVM would need to create an object to call it, which is **not possible at startup**.
* If you remove `static`, you’ll get a runtime error:

```
Error: Main method is not static in class ClassName, please define the main method as:
public static void main(String[] args)
```

---

### 9. **What are packages in Java and why are they used?**

**Answer:**

* **Package:** A **namespace / folder structure** for organizing Java classes and interfaces.
* Types:

  1. **Built-in packages** → `java.util`, `java.io`
  2. **User-defined packages** → Custom packages for your project

**Why used:**

* Avoid class name conflicts
* Organize classes logically
* Easier maintenance
* Access control (public, protected, default)

Example: `java.util.ArrayList` → `ArrayList` belongs to the `java.util` package.

---

### 10. **Why is Java not considered 100% object-oriented?**

**Answer:**

* Java is **mostly object-oriented**, but **not 100%** because it uses **primitive data types** (`int`, `char`, `boolean`) which are **not objects**.
* In a **pure object-oriented language**, **everything is an object**.
* Additionally, static methods and variables belong to the class, not the object.

> “Java is strongly object-oriented but has some primitive types for performance reasons, so it’s not purely OOP.”

---
### 11. What happens when we compile and run a Java program?
**Answer:**  
When we compile a Java program using `javac`, the source code (`.java`) is converted into **bytecode** (`.class`).  
When we run the program using `java`, the following steps happen:
1. **Class Loader** loads the required classes into memory.
2. **Bytecode Verifier** checks the bytecode for security issues.
3. **JVM Execution Engine** executes the bytecode.
4. **JIT Compiler** may convert frequently executed bytecode into native machine code for better performance.

This process makes Java secure and platform-independent.

---

### 12. What is bytecode in Java?
**Answer:**  
Bytecode is an **intermediate code** generated after compiling Java source code.  
It is not specific to any operating system and can run on any machine that has a JVM.  

Bytecode enables Java’s principle:
> **Write Once, Run Anywhere (WORA)**

---

### 13. What is the difference between compile-time and runtime?
**Answer:**  
- **Compile-time:** Errors are detected while compiling the code (syntax errors, missing semicolons).
- **Runtime:** Errors occur while executing the program (exceptions like `NullPointerException`).

Example:
- Syntax error → compile-time  
- Division by zero → runtime  

---

### 14. What are access modifiers in Java?
**Answer:**  
Access modifiers control the **visibility** of classes, methods, and variables.

| Modifier | Scope                  |
|----------|------------------------|
| `public` | Accessible everywhere |
| `protected` | Same package + subclasses |
| `default` | Same package only |
| `private` | Same class only |

They help in **encapsulation and security**.

---

### 15. What is the difference between `==` and `.equals()`?
**Answer:**  
- `==` compares **references (memory locations)**.
- `.equals()` compares **content or values**.

Example:
```java
String a = new String("Java");
String b = new String("Java");

a == b        // false
a.equals(b)  // true
````

---

### 16. What is the `this` keyword in Java?

**Answer:**
`this` refers to the **current object** of the class.
It is used to:

* Differentiate instance variables from local variables
* Call another constructor in the same class
* Pass the current object as a parameter

Example:

```java
this.name = name;
```

---

### 17. What are constructors in Java?

**Answer:**
A constructor is a **special method** used to initialize objects.
Key points:

* Same name as class
* No return type
* Called automatically when object is created

Types:

* Default constructor
* Parameterized constructor

---

### 18. Can we overload the `main` method?

**Answer:**
Yes, the `main` method **can be overloaded**, but JVM will only call the method with the exact signature:

```java
public static void main(String[] args)
```

Other overloaded versions will not be executed automatically.

---

### 19. What is garbage collection in Java?

**Answer:**
Garbage Collection is an **automatic memory management process** in Java.
It removes unused objects from heap memory to free space and prevent memory leaks.

Java uses a background process called the **Garbage Collector**, so developers don’t need to manage memory manually.

---

### 20. Why is Java secure?

**Answer:**
Java is considered secure because:

* No direct pointer manipulation
* Bytecode verification
* ClassLoader security
* Security Manager
* Automatic memory management

These features prevent unauthorized memory access and malicious code execution.

```
### 21. What is the use of the `System.out.println()` method?
**Answer:**  
`System.out.println()` is used to **print output to the console**.

Let’s break it down:

- **System** → A predefined class present in `java.lang` package.
- **out** → A `static` object of `PrintStream` class.
- **println()** → A method used to print a message and move the cursor to a new line.

Example:
```java
System.out.println("Hello Java");


## 22. What is a Variable in Java?

A variable is a container that stores data, which can be used and manipulated by a program.

- A variable has a **name**, **data type**, and **value**
- Variables are stored in memory during program execution

```java
int age = 25;
String name = "Vishnu";
````

---

## 23. Differentiate between Instance and Local Variables

| Instance Variable        | Local Variable           |
| ------------------------ | ------------------------ |
| Declared outside methods | Declared inside a method |
| Has default value        | No default value         |
| Scope is entire class    | Scope limited to method  |
| Stored in heap memory    | Stored in stack memory   |

---

## 24. What are the default values assigned to variables and instances in Java?

If instance variables are not initialized, the JVM assigns **default values** based on data type.

### Default Values:

* Numeric types (`byte`, `short`, `int`, `long`, `float`, `double`) → `0`
* `boolean` → `false`
* Object references → `null`
* `char` → `'\u0000'`

---

##25. What is a Class Variable?

A **class variable** (static variable) is declared using the `static` keyword.

* Belongs to the **class**, not to objects
* Shared among all instances
* Only one copy exists in memory

---

## 26. What is the default value stored in Local Variables?

Local variables **do not have default values**.

* They must be initialized before use
* Otherwise, compiler throws an error

---

##27. Difference between Instance Variable and Class Variable

### Instance Variable

* Declared without `static`
* Each object has its own copy

```java
class ABC {
    private String name;

    public void setName(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }

    public static void main(String[] args) {
        ABC obj = new ABC();
        obj.setName("John");
        System.out.println("Name " + obj.getName());
    }
}
```

### Class Variable

* Declared using `static`
* Shared among all objects

```java
class ABC {
    private static final double PI = 3.14159;
    private double radius;

    public GFG(double radius) {
        this.radius = radius;
    }

    public double getArea() {
        return PI * radius * radius;
    }

    public static void main(String[] args) {
        ABC obj = new ABC(5.0);
        System.out.println("Area of circle: " + obj.getArea());
    }
}
```

---

## 28. What is a Static Variable?

A static variable belongs to the **class** rather than an object.

* Declared using `static`
* Memory allocated once
* Shared across all instances

---

## 29. Difference between System.out, System.err, and System.in

| Feature | System.out             | System.err             | System.in            |
| ------- | ---------------------- | ---------------------- | -------------------- |
| Purpose | Normal output          | Error messages         | User input           |
| Type    | PrintStream            | PrintStream            | InputStream          |
| Example | `System.out.println()` | `System.err.println()` | `Scanner(System.in)` |

---

## 30. What is Java String Pool?

The **Java String Pool** is a memory area inside the heap where string literals are stored.

* JVM checks the pool before creating new string
* Existing reference is reused if string exists
* Improves memory efficiency

---

## 31. What do you understand by an I/O Stream?

Java I/O Streams are used to perform **input and output operations**.

* Supports files, network, memory, etc.
* Can handle bytes and characters
* Provided by `java.io` package

---

## 32 Difference between Reader/Writer and InputStream/OutputStream

| Feature   | Reader / Writer | InputStream / OutputStream |
| --------- | --------------- | -------------------------- |
| Data Type | Characters      | Bytes                      |
| Use Case  | Text data       | Binary data                |
| Encoding  | Supported       | Not supported              |

### Example:

```java
OutputStream os = new FileOutputStream("data.bin");
InputStream is = new FileInputStream("data.bin");
```

---

## 33. What are the super-most classes for all streams?

Top-level classes in Java I/O:

* `InputStream` – byte input streams
* `OutputStream` – byte output streams
* `Reader` – character input streams
* `Writer` – character output streams


## **34. What are FileInputStream and FileOutputStream?**

In Java, **FileInputStream** and **FileOutputStream** are byte-oriented streams used to read from and write to files.

* `FileInputStream` reads data **byte by byte** from a file.
* `FileOutputStream` writes data **byte by byte** into a file.
* Mostly used for **binary data** like images, audio, video, etc.

**Example:**

```java
FileInputStream fis = new FileInputStream("input.txt");
FileOutputStream fos = new FileOutputStream("output.txt");
```

---

## **35. What is the purpose of BufferedInputStream and BufferedOutputStream?**

Buffered streams improve **I/O performance** by reducing the number of direct disk or OS calls.

* They store data in a **temporary buffer**
* Data is read/written in **large chunks instead of byte-by-byte**
* This makes programs **faster and more efficient**

**Example:**

```java
BufferedInputStream bis = new BufferedInputStream(new FileInputStream("file.txt"));
BufferedOutputStream bos = new BufferedOutputStream(new FileOutputStream("file.txt"));
```

---

## **36. What are Filter Streams in Java?**

Filter Streams are streams that **modify or enhance** the functionality of another stream.

* They do not work alone
* They are connected to an existing stream
* Examples include buffering, data type conversion, etc.

**Example:**

```java
FileInputStream fis = new FileInputStream("file.txt");
BufferedInputStream bis = new BufferedInputStream(fis);
```

---

## **37. What is an I/O Filter?**

An I/O filter is an object that reads data from one stream and processes it before passing it to another stream.

* Used for **data transformation**
* Part of the `java.io` package
* Helps in improving efficiency or adding features like buffering

---

## **38. How many ways can we take input from the console in Java?**

There are **four common ways** to take input from the console:

1. **Command Line Arguments**
2. **Scanner Class**
3. **BufferedReader Class**
4. **Console Class**

**Scanner Example:**

```java
Scanner sc = new Scanner(System.in);
String name = sc.nextLine();
```

**BufferedReader Example:**

```java
BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
String name = br.readLine();
```

---

## **39. Difference between print(), println(), and printf()**

| Method    | Description                          | New Line        |
| --------- | ------------------------------------ | --------------- |
| print()   | Prints output on same line           | ❌               |
| println() | Prints output and moves to next line | ✅               |
| printf()  | Prints formatted output              | ❌ (unless `%n`) |

**Example:**

```java
System.out.print("Hello ");
System.out.println("World");
System.out.printf("Age: %d%n", 22);
```

---

## **40. What are Operators in Java?**

Operators are **special symbols** used to perform operations on variables and values.

They help in:

* Arithmetic calculations
* Logical comparisons
* Assignment of values
* Bit-level operations

Example:

```java
int sum = a + b;
```

---

## **41. How many types of operators are available in Java?**

Java supports the following types of operators:

1. Arithmetic Operators
2. Unary Operators
3. Assignment Operator
4. Relational Operators
5. Logical Operators
6. Ternary Operator
7. Bitwise Operators
8. Shift Operators
9. `instanceof` Operator

## 42. Explain the difference between `>>` and `>>>` operators

Both `>>` and `>>>` are **right shift operators**, but they behave differently for **negative numbers**.

- `>>` → **Signed right shift**
  - Preserves the sign bit (MSB)
  - Fills leftmost bits with **sign bit (0 or 1)**

- `>>>` → **Unsigned right shift**
  - Does not preserve sign
  - Fills leftmost bits with **0**

### Example:
```java
class Abc {
    public static void main(String[] args) {
        int a = -16;

        // Signed right shift
        System.out.println(a >> 1);

        // Unsigned right shift
        System.out.println(a >>> 1);
    }
}
````
### Output:

```
-8
2147483639
```

---

## 43. Which Java operator is right associative?

The **assignment operator (`=`)** is the only **right-associative operator** in Java.

Example:

```java
a = b = c = 10;
```

Here, assignment happens from **right to left**.

---

## 44. What is the Dot (`.`) operator?

The **dot operator** is used to:

* Access **instance variables**
* Call **methods of objects**
* Access **classes and sub-packages**

Example:

```java
obj.method();
System.out.println();
```

---

## 45. What are Data Types in Java?

Data types define:

* What kind of data a variable can store
* How much memory is allocated
* What operations can be performed

They help the compiler enforce **type safety**.

---

## 46. Explain different data types in Java

Java has **two types of data types**:

### 1. Primitive Data Types

Primitive data types store **single simple values**.

* `boolean` – true or false
* `byte` – 8-bit signed integer
* `char` – 16-bit Unicode character
* `short` – 16-bit integer
* `int` – 32-bit integer
* `long` – 64-bit integer
* `float` – 32-bit decimal
* `double` – 64-bit decimal

---

### 47. Non-Primitive Data Types

They store **references (memory addresses)**.

Examples:

* String
* Array
* Class
* Object
* Interface

---

## 48. When is the `byte` datatype used?

* `byte` is an **8-bit signed integer**
* Range: **-128 to 127**
* Used when:

  * Memory optimization is important
  * Values fall within the byte range

---

## 49. What is the default value of `byte` datatype in Java?

The default value of `byte` datatype is:

```
0
```

(Only for **instance/static variables**, not local variables)

---

## 50. What is the default value of `float` and `double` datatype in Java?

* `float` → `0.0f`
* `double` → `0.0d`

---

## 51. What is a Wrapper Class in Java?

A **Wrapper Class** converts a **primitive data type into an object**.

This is required when working with:

* Collections
* Generics
* Framework APIs

### Primitive → Wrapper Mapping:

| Primitive | Wrapper   |
| --------- | --------- |
| byte      | Byte      |
| short     | Short     |
| int       | Integer   |
| long      | Long      |
| float     | Float     |
| double    | Double    |
| char      | Character |
| boolean   | Boolean   |

---

## 52. Why do we need Wrapper Classes?

Wrapper classes are needed because:

* Collections work with **objects only**
* Wrapper classes are **final and immutable**
* Provide utility methods like:

  * `valueOf()`
  * `parseInt()`
* Support **autoboxing and unboxing**

---

## 53. What is Autoboxing and Unboxing?

### Autoboxing

Automatic conversion of **primitive → wrapper object**

```java
int num = 10;
Integer boxedNum = num; // Autoboxing
```

Before Java 5:

```java
Integer boxedNum = Integer.valueOf(num);
```

---

### Unboxing

Automatic conversion of **wrapper object → primitive**

```java
List<Integer> numbers = new ArrayList<>();
numbers.add(5);        // Autoboxing
int n = numbers.get(0); // Unboxing
```

Autoboxing and unboxing reduce **boilerplate code** and improve readability.
```

**54. What is `covariant return type` in Java?**
In Java, **covariant return type** allows an overriding method in a subclass to return a type that is a **subclass of the return type declared in the parent class**.

**Key Points:**

* Introduced in **Java 5**.
* Makes overriding more flexible.
* Only applies to **reference types**, not primitives.

**Example:**

```java
class Animal {
    Animal getAnimal() {
        return new Animal();
    }
}

class Dog extends Animal {
    @Override
    Dog getAnimal() { // Covariant return type: Dog is a subclass of Animal
        return new Dog();
    }
}
```

**Use Case:**

* Helps in returning a more specific type without casting in subclass methods.

---

**55. What is the `transient` keyword?**
The `transient` keyword is used during **serialization** to indicate that a field **should not be persisted**.

**Key Points:**

* Serialization is the process of converting an object into a byte stream.
* Fields marked `transient` will **not be saved** to the file or transmitted over the network.
* During deserialization, these fields get the **default value** for their type (0, false, null).

**Example:**

```java
import java.io.*;

class User implements Serializable {
    String username;
    transient String password; // Will not be serialized

    User(String u, String p) {
        username = u;
        password = p;
    }
}

public class TestTransient {
    public static void main(String[] args) throws Exception {
        User user = new User("Sanika", "12345");
        ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("user.dat"));
        oos.writeObject(user);
        oos.close();
        
        ObjectInputStream ois = new ObjectInputStream(new FileInputStream("user.dat"));
        User deserializedUser = (User) ois.readObject();
        System.out.println(deserializedUser.username); // Sanika
        System.out.println(deserializedUser.password); // null
    }
}
```

---

**56. What is a `String` in Java?**
A **String** is an **object** that represents a **sequence of characters**.

**Key Points:**

* Immutable: cannot change after creation.
* Stored in **String Pool** for memory efficiency.
* Common operations: concatenation, comparison, substring, etc.

**Example:**

```java
String s = "Hello"; // Stored in String Pool
```

---

**57. Why are Strings immutable in Java?**
Once a String object is created, **it cannot be modified**. Any operation that seems to modify a String actually **creates a new object**.

**Example:**

```java
String s1 = "Hello";
String s2 = s1.concat(" World"); 
System.out.println(s1); // Hello
System.out.println(s2); // Hello World
```

**Benefits:**

* Thread-safe.
* Safe for use in **hash-based collections** (like `HashMap`).
* Efficient memory management with **String Pool**.

---

**58. Differences between `String` and `StringBuffer`**

| Feature       | String                          | StringBuffer                             |
| ------------- | ------------------------------- | ---------------------------------------- |
| Mutability    | Immutable                       | Mutable (modifiable)                     |
| Thread-safety | No                              | Yes (synchronized)                       |
| Operations    | Fewer operations (concat, etc.) | Many operations (append, insert, delete) |
| Memory        | Stored in String Pool           | Stored in Heap                           |

---

**59. Differences between `StringBuffer` and `StringBuilder`**

| Feature       | StringBuffer                  | StringBuilder                    |
| ------------- | ----------------------------- | -------------------------------- |
| Mutability    | Mutable                       | Mutable                          |
| Thread-safety | Synchronized (Thread-safe)    | Not synchronized (faster)        |
| Performance   | Slower due to synchronization | Faster due to no synchronization |

**Example:**

```java
StringBuilder sb = new StringBuilder("Hello");
sb.append(" World");
System.out.println(sb); // Hello World
```

---

**60. Why is `StringBuffer` called mutable?**
`StringBuffer` objects can **change their contents** without creating a new object. This is why it’s called mutable.

**Example:**

```java
StringBuffer s = new StringBuffer();
s.append("Geeks");
s.append("for");
s.append("Geeks");
System.out.println(s.toString()); // GeeksforGeeks
```

---

**61. Difference between creating a String using `new()` vs literal**

| Aspect          | Literal (`"ABC"`)           | Using `new String("ABC")`   |
| --------------- | --------------------------- | --------------------------- |
| Memory          | Stored in **String Pool**   | Stored in **Heap**          |
| Object creation | Only if not already in pool | Always creates a new object |
| Performance     | Faster                      | Slower                      |

**Example:**

```java
String s1 = "ABC";         // Pool
String s2 = new String("ABC"); // Heap
```

---

**62. Difference between `==` and `.equals()` for Strings**

* `==` : compares **references** (memory addresses).
* `.equals()` : compares **content** of strings.

**Example:**

```java
String s1 = "Hello";
String s2 = "Hello";
String s3 = new String("Hello");

System.out.println(s1 == s2);      // true (same pool object)
System.out.println(s1 == s3);      // false (different heap object)
System.out.println(s1.equals(s3)); // true (same content)
```

---

**63. What is an array in Java?**
An **array** is a **fixed-size data structure** that stores **elements of the same type**.

* Accessed via **index** starting from 0.
* Can be **single-dimensional** or **multi-dimensional**.

**Example:**

```java
int[] numbers = {1, 2, 3, 4, 5};
System.out.println(numbers[0]); // 1
```

---

**64. On which memory are arrays created in Java?**

* All arrays are created in the **Heap memory**, regardless of:

  * Local variables
  * Instance variables
  * Static variables

---

**65. Types of arrays**

1. **Single-Dimensional Array**

```java
int[] arr = new int[5];
```

2. **Multi-Dimensional Array**

```java
int[][] matrix = new int[3][3];
```

---

**66. Why does the Java array index start with 0?**
Array index represents **distance from the start of the array**.

* The first element has **0 distance**, hence index = 0.

**Formula:**

```
Address of element = Base Address + (Index * Size of Element)
```

---

**67. Difference between `int array[]` and `int[] array`**

* `int array[]` → C-style syntax
* `int[] array` → Java-style syntax (recommended for readability)

**Example:**

```java
int[] arr1; // Java style
int arr2[]; // C style
```

---
**68. How to copy an array in Java?**

In Java, there are multiple ways to copy an array based on requirements:

**1. `clone()` Method (Shallow Copy)**

* Creates a new array with its own memory.
* For **primitive arrays**, it behaves like a deep copy.
* For **object arrays**, it copies **references** (shallow copy).

```java
int[] arr = {1, 2, 3, 5, 0};
int[] tempArr = arr.clone();
```

**2. `System.arraycopy()` Method (Deep Copy)**

* Copies elements from the original array to a new array.
* Supports **partial copying** using offset and length.

```java
int[] arr = {1, 2, 7, 9, 8};
int[] tempArr = new int[arr.length];
System.arraycopy(arr, 0, tempArr, 0, arr.length);
```

**3. `Arrays.copyOf()` Method (Creates New Array)**

```java
import java.util.Arrays;

int[] arr = {1, 2, 4, 8};
int[] tempArr = Arrays.copyOf(arr, arr.length);
```

**4. `Arrays.copyOfRange()` Method (Copying a Subset)**

```java
import java.util.Arrays;

int[] arr = {1, 2, 4, 8};
int[] tempArr = Arrays.copyOfRange(arr, 0, arr.length);
```

---

**69. What do you understand by a jagged array?**

A **jagged array** (or **ragged array**) is an **array of arrays** where **inner arrays can have different lengths**.

**Example:**

```java
int[][] Arr = {
    {1, 2, 8},       // 3 elements
    {7, 5},          // 2 elements
    {6, 7, 2, 6}     // 4 elements
};
```

**Key Points:**

* More memory-efficient than rectangular arrays if row sizes vary.
* Often used for irregular data structures like **triangular matrices**.

---

**70. What are the advantages and disadvantages of arrays?**

**Advantages:**

1. **Fast access:** O(1) access time using an index.
2. **Memory efficiency:** Stored in contiguous memory locations.
3. **Quick traversal:** Contiguous storage improves cache performance.

**Disadvantages:**

1. **Fixed size:** Cannot be resized dynamically.
2. **Memory wastage:** Unused space if array isn’t fully filled.
3. **Limited flexibility:** Operations like insert/delete in the middle are costly.

---

**71. What is a two-dimensional array in Java?**

A **two-dimensional (2D) array** is an array of arrays where elements are arranged in **rows and columns**.

**Example:**

```java
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};
System.out.println(matrix[0][1]); // 2
```

**Key Points:**

* Indexing: `matrix[row][column]`.
* Can be **rectangular** or **jagged**.

---

**72. What is the difference between `==` and `.equals()` for arrays?**

| Operator/Method       | What it compares               | Example                         |
| --------------------- | ------------------------------ | ------------------------------- |
| `==`                  | References (memory address)    | `arr1 == arr2` → true/false     |
| `Arrays.equals()`     | Element-by-element comparison  | `Arrays.equals(arr1, arr2)`     |
| `Arrays.deepEquals()` | For nested arrays (2D or more) | `Arrays.deepEquals(arr1, arr2)` |

**Example:**

```java
int[] arr1 = {1, 2, 3};
int[] arr2 = {1, 2, 3};
System.out.println(arr1 == arr2); // false
System.out.println(Arrays.equals(arr1, arr2)); // true
```

---

**73. What is a String in Java?**

A **String** is an **immutable object** that represents a sequence of characters.

**Key Points:**

* Stored in **String Pool**.
* Immutable → operations create a **new object**.
* Common methods: `length()`, `charAt()`, `substring()`, `concat()`, `equals()`.

**Example:**

```java
String s = "Hello";
String s2 = s.concat(" World");
System.out.println(s);  // Hello
System.out.println(s2); // Hello World
```

---

**74. Why are Strings immutable in Java?**

* Once a String is created, it **cannot be changed**.
* **Benefits:**

  * Thread-safe
  * Safe for **HashMap/HashSet**
  * Efficient memory usage with **String Pool**

**Example:**

```java
String s1 = "Hello";
String s2 = s1.concat(" World");
System.out.println(s1); // Hello
System.out.println(s2); // Hello World
```

---

**75. Differences between `String`, `StringBuffer`, and `StringBuilder`**

| Feature       | String                  | StringBuffer                  | StringBuilder              |
| ------------- | ----------------------- | ----------------------------- | -------------------------- |
| Mutability    | Immutable               | Mutable                       | Mutable                    |
| Thread Safety | No                      | Yes (synchronized)            | No                         |
| Performance   | Slower for modification | Slower due to synchronization | Faster                     |
| Use case      | Fixed string            | Multi-thread modification     | Single-thread modification |

**Example:**

```java
StringBuffer sb = new StringBuffer("Hello");
sb.append(" World"); 
System.out.println(sb); // Hello World
```


