
# ** OOP Java Interview Questions**

**1. What is an object-oriented paradigm and what are the main concepts of OOP in Java?**

* **Paradigm:** A method or style of programming. Java supports multiple paradigms, including Object-Oriented Programming (OOP).
* **Object-Oriented Paradigm:** Uses **objects** as main entities. Objects can have **encapsulation, inheritance, and polymorphism** to build structured programs.

**Main OOP Concepts in Java:**

1. **Inheritance** – Objects can inherit properties and methods from other classes.
2. **Polymorphism** – Ability to take multiple forms (method overloading/overriding).
3. **Abstraction** – Hiding implementation details using abstract classes/interfaces.
4. **Encapsulation** – Wrapping data and methods together and controlling access using access modifiers.

---

**2. Difference between object-oriented and object-based programming languages**

| Feature          | Object-Oriented Programming Language                | Object-Based Programming Language    |
| ---------------- | --------------------------------------------------- | ------------------------------------ |
| Scope            | Covers inheritance, polymorphism, abstraction, etc. | Limited to objects and encapsulation |
| Built-in Objects | Supported                                           | Limited or not supported             |
| Examples         | Java, C#                                            | JavaScript, Visual Basic             |

---

**3. What are Classes in Java?**

* A **Class** is a blueprint/template for creating **objects**.
* Classes contain:

  * Fields / Variables (data of an object)
  * Methods (operations/functions)
  * Constructors
  * Nested classes
  * Blocks (static & instance)

**Example:**

```java
class Car {
    // fields
    String brand;
    int speed;

    // method
    void showDetails() {
        System.out.println(brand + " runs at " + speed + " km/h");
    }
}

class ABC {
    public static void main(String[] args) {
        Car c1 = new Car();
        c1.brand = "BMW";
        c1.speed = 200;
        c1.showDetails();
    }
}
```

**Output:**

```
BMW runs at 200 km/h
```

---

**4. What is an object?**

* An **object** is a real-life entity with properties and methods.
* In Java, an object is an **instance of a class**.

**Example:**

```java
class Dog {
    String name;
    void bark() {
        System.out.println(name + " is barking!");
    }
}

public class ABC {
    public static void main(String[] args) {
        Dog d1 = new Dog();   // object created
        d1.name = "Tommy";    // setting value
        d1.bark();            // calling method
    }
}
```

**Output:**

```
Tommy is barking!
```

---

**5. Different ways to create objects in Java**

1. Using `new` keyword
2. Using `newInstance()` method (reflection)
3. Using `clone()` method
4. Using deserialization
5. Using `Constructor.newInstance()` method

---

**6. Difference between `new` and `newInstance()`**

| Feature          | new Operator          | newInstance() method               |
| ---------------- | --------------------- | ---------------------------------- |
| Time of creation | Compile-time          | Runtime (reflection)               |
| Type known       | Yes                   | Decided dynamically                |
| Exceptions       | No checked exceptions | Can throw `InstantiationException` |
| Example          | `Car c = new Car();`  | `Car c = Car.class.newInstance();` |

---

**7. Difference between static (class) method and instance method**

| Feature        | Static Method      | Instance Method     |
| -------------- | ------------------ | ------------------- |
| Association    | Class              | Object              |
| Call           | ClassName.method() | object.method()     |
| Access `this`  | ❌ No               | ✅ Yes               |
| Access members | Only static        | Static & non-static |
| Overriding     | Cannot override    | Can override        |

---

**8. What is `this` keyword?**

* Refers to the **current object**.
* Used to distinguish **instance variables from local variables**.

---

**9. Advantages and disadvantages of object cloning**

**Advantages:**

* Creates a **new object copy**, unlike `=` which copies references.
* Reduces manual field copying.
* Useful for complex object replication.

**Disadvantages:**

* `clone()` is protected; must override and implement `Cloneable`.
* Performs **shallow copy** by default; deep copy requires custom code.
* Can be tricky with nested objects.

---

**10. Difference between shallow cloning and deep cloning**

| Type            | Description                                                         |
| --------------- | ------------------------------------------------------------------- |
| Shallow cloning | Copies only **top-level structure**, nested objects are shared      |
| Deep cloning    | Creates a **completely independent copy**, including nested objects |

---

**11. Access Specifiers in Java**

* **Purpose:** Restrict access to class members.
* **Types:**

  1. **Public** – accessible everywhere
  2. **Private** – accessible only within the class
  3. **Protected** – accessible within package and subclasses
  4. **Default (no modifier)** – accessible within the package

---

**12. Initial value of an object reference (instance variable)**

* Default value: `null`

---

**13. What is a constructor?**

* A constructor is a **special method** used to **initialize objects**.
* Called automatically when an object is created.
* **Rules:**

  * Name must be the same as the class.
  * No return type.
  * Can be overloaded (multiple constructors with different parameters).

**Example:**

```java
class XYZ {
    private int val;

    // Constructor
    XYZ() {
        val = 0;
    }
}
```

---

**14. How many types of constructors are used in Java?**

1. **Default Constructor:** No parameters; used to set default values.
2. **Parameterized Constructor:** Accepts parameters to initialize instance variables.
3. **Copy Constructor:** Accepts another object to copy its data to a new object.
4. **Private Constructor:** Declared `private` to restrict object creation from outside.

---

**15. What happens if we don’t provide a constructor in a class?**

* The compiler automatically generates a **default constructor** with no arguments.

---

**16. What is the purpose of a default constructor?**

* Used to **initialize objects** with default values.
* Called automatically when the object is created.

---

**17. Where and how can you use a private constructor?**

* Private constructor prevents **external instantiation** and can be used for **Singleton pattern**.

**Example (Singleton):**

```java
class ABC {
    static ABC instance = null;
    public int x = 10;

    private ABC() {}

    static public ABC getInstance() {
        if (instance == null)
            instance = new ABC();
        return instance;
    }
}

class Main {
    public static void main(String args[]) {
        ABC a = ABC.getInstance();
        ABC b = ABC.getInstance();
        a.x = a.x + 10;
        System.out.println("Value of a.x = " + a.x);
        System.out.println("Value of b.x = " + b.x);
    }
}
```

**Output:**

```
Value of a.x = 20
Value of b.x = 20
```

---

**18. Differences between constructors and methods**

| Feature                      | Constructor                      | Method                          |
| ---------------------------- | -------------------------------- | ------------------------------- |
| Purpose                      | Creates/initializes an object    | Performs an action/operation    |
| Name                         | Same as class name               | Any valid name                  |
| Return Type                  | No return type                   | Has a return type (can be void) |
| Called when                  | Automatically on object creation | Manually when needed            |
| Default provided by compiler | Yes, if none defined             | No, must be explicitly defined  |

**Example:**

```java
public class Person {
    String name;

    // Constructor
    public Person(String personName) {
        name = personName;
        System.out.println("Constructor called: Object created");
    }

    // Method
    public void greet() {
        System.out.println("Hello, my name is " + name);
    }

    public static void main(String[] args) {
        Person p = new Person("Alice");  // calls constructor
        p.greet();                       // calls method
    }
}
```

---

**19. What do you mean by data encapsulation?**

* **Encapsulation** is the practice of **wrapping data (variables) and methods into a class**, restricting direct access to some components.

---

**20. Advantages of Encapsulation**

1. **Data Hiding:** Protects data by hiding implementation.
2. **Flexibility:** Variables can be read-only or write-only.
3. **Reusability:** Easy to maintain and reuse code.
4. **Testable:** Simplifies unit testing.

---

**21. How do you implement Encapsulation?**

* Steps:

  1. Declare class variables as `private`.
  2. Provide `public` getter and setter methods.

**Example:**

```java
class Person {
    private String name;
    private int age;

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }
}

class ABC {
    public static void main(String[] args) {
        Person p = new Person();
        p.setName("Rohan");
        p.setAge(29);
        System.out.println("Name is " + p.getName());
        System.out.println("Age is " + p.getAge());
    }
}
```

**Output:**

```
Name is Rohan
Age is 29
```

---

**22. What is the use of Getters and Setters?**

* **Getter:** Read private variables.
* **Setter:** Update private variables safely.

**Example:**

```java
emp.setAge(30);         // Setter
int age = emp.getAge(); // Getter
```

---
## **23. What is Inheritance in Java?**

Inheritance is one of the four fundamental principles of **Object-Oriented Programming (OOP)**.
It allows a **child class (subclass)** to acquire the **properties (fields) and behaviors (methods)** of a **parent class (superclass)**.

Inheritance in Java is implemented using the **`extends`** keyword.

**Interview Definition:**
Inheritance is a mechanism in Java where one class derives properties and behaviors from another class, enabling **code reusability**, **method overriding**, and **runtime polymorphism**.

---

## ** Why is Inheritance Required?**

Inheritance provides the following advantages:

* **Code Reusability:** Common logic is written once in the parent class.
* **Maintainability:** Changes in parent class affect all child classes.
* **Polymorphism:** Enables method overriding.
* **Extensibility:** New functionality can be added easily.

---

## **. Syntax of Inheritance in Java**

```java
class Parent {
    // fields and methods
}

class Child extends Parent {
    // additional fields and methods
}
```

---

## ** Simple Practical Example**

```java
class Animal {
    void eat() {
        System.out.println("Animal eats food");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Dog barks");
    }
}

public class Main {
    public static void main(String[] args) {
        Dog d = new Dog();
        d.eat();   // inherited method
        d.bark();  // child class method
    }
}
```

**Output:**

```
Animal eats food
Dog barks
```

---

## **. Types of Inheritance in Java**

Java supports **four types of inheritance using classes** and **multiple inheritance using interfaces**.

---

## ** Single Inheritance**

A child class inherits from **only one parent class**.

### **Diagram**

```
Parent
  |
Child
```

### **Example**

```java
class Vehicle {
    void run() {
        System.out.println("Vehicle is running");
    }
}

class Bike extends Vehicle {
    void speed() {
        System.out.println("Bike speed is 80 km/h");
    }
}

public class Main {
    public static void main(String[] args) {
        Bike b = new Bike();
        b.run();
        b.speed();
    }
}
```

**Output:**

```
Vehicle is running
Bike speed is 80 km/h
```

---

## ** Multilevel Inheritance**

A class inherits from a child class, forming a **chain of inheritance**.

### **Diagram**

```
Grandparent
     |
  Parent
     |
   Child
```

### **Example**

```java
class Animal {
    void eat() {
        System.out.println("Eating");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Barking");
    }
}

class Puppy extends Dog {
    void weep() {
        System.out.println("Weeping");
    }
}

public class Main {
    public static void main(String[] args) {
        Puppy p = new Puppy();
        p.eat();
        p.bark();
        p.weep();
    }
}
```

**Output:**

```
Eating
Barking
Weeping
```

---

## ** Hierarchical Inheritance**

Multiple child classes inherit from the **same parent class**.

### **Diagram**

```
       Parent
      /      \
   Child1   Child2
```

### **Example**

```java
class Shape {
    void draw() {
        System.out.println("Drawing shape");
    }
}

class Circle extends Shape {
    void area() {
        System.out.println("Area of Circle");
    }
}

class Rectangle extends Shape {
    void area() {
        System.out.println("Area of Rectangle");
    }
}

public class Main {
    public static void main(String[] args) {
        Circle c = new Circle();
        Rectangle r = new Rectangle();

        c.draw();
        c.area();

        r.draw();
        r.area();
    }
}
```

---

## ** Multiple Inheritance (Not Supported Using Classes)**

Java **does not support multiple inheritance using classes** to avoid ambiguity.

### **Reason (Diamond Problem)**

If two parent classes have the same method, the JVM cannot decide which one to execute.

---

## ** Multiple Inheritance Using Interfaces (Supported)**

Java supports multiple inheritance **through interfaces**.

### **Example**

```java
interface Animal {
    void eat();
}

interface Mammal {
    void drink();
}

class Dog implements Animal, Mammal {
    public void eat() {
        System.out.println("Eating");
    }

    public void drink() {
        System.out.println("Drinking");
    }
}

public class Main {
    public static void main(String[] args) {
        Dog d = new Dog();
        d.eat();
        d.drink();
    }
}
```

---

## ** Method Overriding in Inheritance**

When a child class provides a **specific implementation** of a method already defined in the parent class, it is called **method overriding**.

### **Rules**

* Method name must be the same
* Parameters must be the same
* Must follow IS-A relationship

### **Example**

```java
class Animal {
    void sound() {
        System.out.println("Animal makes sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();
        a.sound();   // Runtime polymorphism
    }
}
```

**Output:**

```
Dog barks
```

---

## ** Important  Questions on Inheritance**

**Q1. Which keyword is used to achieve inheritance in Java?**
➡️ `extends`

**Q2. Can constructors be inherited?**
➡️ No, constructors are not inherited.

**Q3. Can private members be inherited?**
➡️ No, private members are not accessible in child classes.

**Q4. Does Java support multiple inheritance?**
➡️ No with classes, Yes with interfaces.

**Q5. What relationship does inheritance represent?**
➡️ IS-A relationship

---

## **. Real-Life Example of Inheritance**

```java
class Employee {
    double salary = 50000;
}

class Developer extends Employee {
    double bonus = 10000;

    public static void main(String[] args) {
        Developer d = new Developer();
        System.out.println(d.salary + d.bonus);
    }
}
```
---

## **24. Is there any limitation to using Inheritance?**

Yes, inheritance has certain limitations in Java.

* A subclass inherits **all accessible properties and behaviors** of the superclass, even those it may not need.
* This can make the subclass **tightly coupled**, **overly complex**, and sometimes **error-prone**.
* Excessive inheritance can reduce flexibility, especially when **method overriding** is used incorrectly.
* Changes in the superclass may unintentionally affect all subclasses.

** Tip:**
Prefer **composition over inheritance** when the relationship is not strictly an *IS-A* relationship.

---

## **25. What is the ‘IS-A’ relationship in OOPs Java?**

The **IS-A relationship** represents inheritance in Java.

If one class **inherits** another class, then the subclass *IS-A* type of the superclass.

### **Example**

```java
class Animal { }

class Dog extends Animal { }
```

Here:

* Dog **IS-A** Animal

---

## **26. What is HAS-A relationship in OOP (Aggregation / Composition)?**

The **HAS-A relationship** means that one class **contains** another class as a member.

It represents **association**, **aggregation**, or **composition**.

### **Example**

```java
class Engine {
    void start() {
        System.out.println("Engine started");
    }
}

class Car {
    private Engine engine = new Engine(); // Car HAS-A Engine

    void startCar() {
        engine.start();
    }
}
```

---

### **Aggregation vs Composition (HAS-A)**

* **Aggregation:** Contained object can exist independently
* **Composition:** Contained object cannot exist without the container

---

## **27. What do you mean by Aggregation?**

Aggregation is a **HAS-A relationship** where:

* One class contains a reference to another class
* Both objects can exist **independently**
* It represents a **weak association**

### **Example**

A **Department** has **Employees**, but Employees can exist without a Department.

---

## **28. What is an Association?**

Association is a relationship between **two separate classes** established through their objects.

* It represents a general **HAS-A relationship**
* It does **not imply ownership**

### **Example**

A **Teacher** teaches a **Student**

---

## **29. What is Composition in Java? State the difference between Composition and Aggregation**

**Composition** is a strong form of **HAS-A relationship** where:

* The child object **cannot exist independently**
* The parent object controls the lifecycle of the child

### **Real-life Example**

A **Human has a Heart**, but a Heart cannot exist without a Human.

---

### **Difference Between Aggregation and Composition**

| Aggregation                     | Composition                       |
| ------------------------------- | --------------------------------- |
| Weak HAS-A relationship         | Strong HAS-A relationship         |
| Objects are independent         | Objects are dependent             |
| Uses empty diamond (UML)        | Uses filled diamond (UML)         |
| Child has independent lifecycle | Child depends on parent lifecycle |

---

## **30. What is Polymorphism?**

Polymorphism is an OOP concept where **one method or object behaves differently in different situations**.

**Meaning:**

* *Poly* = many
* *Morph* = forms

Polymorphism improves:

* Flexibility
* Reusability
* Maintainability

### **Example**

```java
class Animal {
    void sound() {
        System.out.println("Some animal sound");
    }
}

class Dog extends Animal {
    void sound() {
        System.out.println("Bark");
    }
}

class Cat extends Animal {
    void sound() {
        System.out.println("Meow");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal a;

        a = new Dog();
        a.sound(); // Bark

        a = new Cat();
        a.sound(); // Meow
    }
}
```

---

## **31. How many types of Polymorphism are there in Java?**

Java supports **two types of polymorphism**:

1. Compile-time (Static) Polymorphism
2. Runtime (Dynamic) Polymorphism

---

## **32. What is Compile-time (Static) Polymorphism?**

Compile-time polymorphism is achieved using **method overloading**.

* Same method name
* Different parameter list
* Decided at **compile time**

### **Example: Method Overloading**

```java
class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }
}

public class Main {
    public static void main(String[] args) {
        Calculator calc = new Calculator();
        System.out.println(calc.add(5, 10));     // 15
        System.out.println(calc.add(5.5, 3.2));  // 8.7
    }
}
```

---

## **33. What is Runtime (Dynamic) Polymorphism?**

Runtime polymorphism is achieved using **method overriding**.

* Method call is resolved at **runtime**
* Also called **Dynamic Method Dispatch**

### **Example: Method Overriding**

```java
class Animal {
    void sound() {
        System.out.println("Some animal sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Bark");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();
        a.sound(); // Bark (decided at runtime)
    }
}
```

---

## **34. What is Method Overloading and Method Overriding?**

### **Method Overloading**

* Same method name
* Different parameters
* Compile-time polymorphism

### **Method Overriding**

* Same method name and parameters
* Different implementation in subclass
* Runtime polymorphism

---

## **35. Can we override a static method?**

❌ **No**

Static methods belong to the **class**, not the object.
They cannot be overridden, only **hidden**.

---

## **36. Can we change the scope of an overridden method in the subclass?**

✅ **Yes**, but only to **increase visibility**.

### **Rules**

* `public` → must remain `public`
* `protected` → can be `protected` or `public`
* default → can be default, protected, or public
* `private` methods **cannot be overridden**

---

## **37. What is Abstraction?**

Abstraction is the process of **hiding implementation details** and showing only **essential features**.

* Focuses on **what**, not **how**
* Achieved using **abstract classes** and **interfaces**

---

## **38. How many ways to achieve Abstraction in Java?**

Java provides **two ways**:

1. **Abstract Classes** (Partial Abstraction)
2. **Interfaces** (100% Abstraction)


---

## **39. What is an Abstract Class?**

An **abstract class** in Java is a class declared using the `abstract` keyword.

* An abstract class **cannot be instantiated** (object cannot be created).
* It **may or may not contain abstract methods**.
* If a class contains **at least one abstract method**, it **must** be declared abstract.
* Abstract classes are used to provide a **base class** with common functionality while leaving implementation details to subclasses.

### **Why Abstract Methods are Used?**

Abstract methods are used when:

* The parent class knows **what** needs to be done
* But lets the child class decide **how** it should be done

---

### **Example: Abstract Class with Abstract Method**

```java
// Abstract class
abstract class Fruits {
    abstract void taste();
}

// Child class
class Apple extends Fruits {

    @Override
    void taste() {
        System.out.println("Apple tastes sweet");
    }

    public static void main(String[] args) {
        Fruits obj = new Apple();
        obj.taste();
    }
}
```

### **Output**

```
Apple tastes sweet
```

---

## **40. What is an Interface?**

An **interface** in Java is a **fully abstract blueprint** of a class that defines a contract.

* It contains **abstract methods** and **static final variables**
* It specifies **what a class should do**, not **how it should do it**
* A class that implements an interface **must implement all its methods**

### **Key Points**

* Supports **multiple inheritance**
* Helps achieve **100% abstraction**
* Used to achieve **loose coupling**

---

### **Syntax of Interface**

```java
interface InterfaceName {
    // static final variables
    // abstract methods
}
```

---

### **Example: Interface Implementation**

```java
interface Shape {
    double getArea();
    double getPerimeter();
}

class Circle implements Shape {

    private double radius;

    public Circle(double radius) {
        this.radius = radius;
    }

    public double getArea() {
        return Math.PI * radius * radius;
    }

    public double getPerimeter() {
        return 2 * Math.PI * radius;
    }

    public static void main(String[] args) {
        Circle circle = new Circle(5.0);
        System.out.println("Area of circle is " + circle.getArea());
        System.out.println("Perimeter of circle is " + circle.getPerimeter());
    }
}
```

### **Output**

```
Area of circle is 78.53981633974483
Perimeter of circle is 31.41592653589793
```

---

## **41. What are the features of an Interface?**

Features of Interface in Java:

* Provides **100% abstraction**
* Supports **multiple inheritance**
* A class can implement **multiple interfaces**
* All variables are **public static final** by default
* All methods are **public and abstract** by default
* Used to achieve **loose coupling**
* Helps in **API design**

---

## **42. What is a Marker Interface?**

A **Marker Interface** is an interface **without any methods or fields**.

* It is used to **mark** a class
* JVM or frameworks use this marker to perform special operations

### **Examples**

* `Serializable`
* `Cloneable`
* `RandomAccess`
* `Remote`

### **Example**

```java
class Student implements Serializable {
    int id;
    String name;
}
```

Here, `Serializable` tells JVM that the object can be converted into a byte stream.

---

## **43. What are the differences between Abstract Class and Interface?**

| Abstract Class                                       | Interface                                                                   |
| ---------------------------------------------------- | --------------------------------------------------------------------------- |
| Can have abstract and non-abstract methods           | Can have abstract, default, static (Java 8+), and private methods (Java 9+) |
| Supports final methods                               | Does NOT support final methods                                              |
| Does NOT support multiple inheritance                | Supports multiple inheritance                                               |
| Declared using `abstract` keyword                    | Declared using `interface` keyword                                          |
| Uses `extends` keyword                               | Uses `implements` keyword                                                   |
| Can have access modifiers (private, protected, etc.) | All members are public by default                                           |
| Can have constructors                                | Cannot have constructors                                                    |

---
