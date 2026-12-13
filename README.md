# Complete Java Full Stack Developer Interview Preparation

## About This Repository

This repository contains comprehensive Java Full Stack
Development notes, technical interview questions and answers,
practical coding examples, and real-world project explanations.

## Technology Stack

- Core Java
- Object-Oriented Programming
- Java 8 and Java 21
- Collections Framework
- Data Structures and Algorithms
- HTML5, CSS3 and Tailwind CSS
- JavaScript and React.js
- MySQL and PostgreSQL
- JDBC, Servlet and JSP
- Hibernate and JPA
- Spring Framework
- Spring Boot
- Spring MVC
- Spring Data JPA
- Spring Security and JWT
- REST APIs
- Git, GitHub and Maven
- JUnit and Mockito
- Docker and Microservices

---

# Module 1: Java Fundamentals

## 1. What is Java?

Java is a high-level, class-based, object-oriented,
general-purpose programming language originally developed
by James Gosling at Sun Microsystems.

Java was officially released in 1995.

Java is widely used for:

- Enterprise applications
- Backend development
- Web applications
- Banking applications
- Distributed systems
- Microservices
- Android applications

Java follows the principle:

Write Once, Run Anywhere (WORA).

Java source code is compiled into bytecode, which can
execute on any platform with a compatible JVM.

## 2. Features of Java

### Platform Independence

Java programs are compiled into platform-independent
bytecode rather than directly into operating-system-specific
machine code.

### Object-Oriented

Java organizes programs using classes and objects.

It supports:

- Encapsulation
- Inheritance
- Polymorphism
- Abstraction

### Robust

Java provides exception handling, strong type checking
and automatic memory management.

### Secure

Java provides features such as bytecode verification,
access modifiers and security APIs.

### Multithreaded

Java supports concurrent execution of multiple threads
within a process.

### Portable

Java defines consistent primitive data type behavior
across supported platforms.

### High Performance

Java uses Just-In-Time compilation to optimize frequently
executed bytecode.

### Automatic Memory Management

Java uses garbage collection to reclaim memory occupied
by unreachable objects.

---

## 3. Explain JDK, JRE and JVM

### JDK - Java Development Kit

JDK provides tools required to develop, compile,
debug and execute Java applications.

Important tools:

- javac: Java compiler
- java: Java application launcher
- javadoc: Documentation generator
- jar: Java archive tool
- jdb: Java debugger

### JRE - Java Runtime Environment

JRE provides the environment required to execute Java
applications.

It includes the JVM and runtime libraries.

Modern Java distributions may provide runtime images
rather than a separately distributed JRE.

### JVM - Java Virtual Machine

JVM executes Java bytecode and manages runtime operations.

Responsibilities:

- Loading classes
- Verifying bytecode
- Executing bytecode
- Managing memory
- Garbage collection
- Runtime security checks

### Difference Between JDK, JRE and JVM

| JDK | JRE | JVM |
|-----|-----|-----|
| Development kit | Runtime environment | Virtual machine |
| Compiles and runs programs | Runs programs | Executes bytecode |
| Includes development tools | Includes runtime libraries | Manages execution |

### Java Execution Process

```mermaid
flowchart TD
    A[Java Source Code] --> B[Java Compiler]
    B --> C[Bytecode]
    C --> D[JVM]
    D --> E[Machine Code and Execution]
```

---

## 4. Explain JVM Architecture

The major components of JVM architecture are:

### Class Loader Subsystem

Responsible for loading class files into memory.

It performs:

1. Loading
2. Linking
3. Initialization

### Runtime Data Areas

- Heap
- Java Stack
- Method Area
- PC Register
- Native Method Stack

### Execution Engine

Responsible for executing bytecode.

It includes:

- Interpreter
- JIT Compiler
- Garbage Collector

### JNI

Java Native Interface allows Java applications to
interact with native code written in languages such
as C and C++.

---

## 5. Stack Memory vs Heap Memory

| Stack Memory | Heap Memory |
|--------------|-------------|
| Stores method frames | Stores objects and arrays |
| Each thread has its own stack | Shared among threads |
| Stores local variables and references | Stores object state |
| Frames removed when methods finish | Managed by garbage collection |

Example:

```java
class Employee {
    String name;
}

public class Main {
    public static void main(String[] args) {

        int salary = 25000;

        Employee emp = new Employee();
        emp.name = "Nilesh";
    }
}
```

Explanation:

- salary is a local primitive variable.
- emp is a local reference variable.
- The Employee object is conceptually stored on the heap.
- JVM optimizations may change physical allocation.

---

## 6. Data Types in Java

Java data types are divided into two categories:

1. Primitive data types
2. Reference data types

### Primitive Data Types

| Type | Size | Example |
|------|------|---------|
| byte | 8 bits | 10 |
| short | 16 bits | 1000 |
| int | 32 bits | 50000 |
| long | 64 bits | 100000L |
| float | 32 bits | 10.5f |
| double | 64 bits | 99.99 |
| char | 16 bits | 'A' |
| boolean | Not specified | true |

### Reference Data Types

- String
- Arrays
- Classes
- Interfaces
- Enums
- Records

Example:

```java
public class DataTypes {
    public static void main(String[] args) {

        int age = 23;
        double salary = 25000.50;
        char grade = 'A';
        boolean employed = false;
        String name = "Nilesh";

        System.out.println(name);
        System.out.println(age);
        System.out.println(salary);
        System.out.println(grade);
        System.out.println(employed);
    }
}
```

---

## 7. Types of Variables

### Local Variable

Declared inside a method, constructor or block.

Local variables must be initialized before use.

### Instance Variable

Declared inside a class but outside methods.

Each object has its own instance variables.

### Static Variable

Declared using the static keyword.

It belongs to the class and is shared by its objects.

```java
public class VariableExample {

    int instanceVariable = 10;

    static int staticVariable = 20;

    public void display() {

        int localVariable = 30;

        System.out.println(instanceVariable);
        System.out.println(staticVariable);
        System.out.println(localVariable);
    }

    public static void main(String[] args) {

        VariableExample obj = new VariableExample();
        obj.display();
    }
}
```

---

## 8. Operators in Java

### Arithmetic Operators

| Operator | Description |
|----------|-------------|
| + | Addition |
| - | Subtraction |
| * | Multiplication |
| / | Division |
| % | Modulus |

### Relational Operators

- ==
- !=
- >
- <
- >=
- <=

### Logical Operators

- && : Logical AND
- || : Logical OR
- ! : Logical NOT

### Assignment Operators

- =
- +=
- -=
- *=
- /=
- %=

### Unary Operators

- ++
- --
- +
- -
- !

### Bitwise Operators

- &
- |
- ^
- ~
- <<
- >>
- >>>

### Ternary Operator

```java
int age = 23;

String result = age >= 18
        ? "Eligible"
        : "Not Eligible";

System.out.println(result);
```

---

## 9. Control Statements

Control statements control the execution flow
of a Java program.

### Decision-Making Statements

- if
- if-else
- else-if
- nested if
- switch

Example:

```java
int marks = 80;

if (marks >= 75) {
    System.out.println("Distinction");
} else if (marks >= 60) {
    System.out.println("First Class");
} else if (marks >= 40) {
    System.out.println("Pass");
} else {
    System.out.println("Fail");
}
```

### Switch Statement

```java
int day = 1;

switch (day) {
    case 1:
        System.out.println("Monday");
        break;

    case 2:
        System.out.println("Tuesday");
        break;

    default:
        System.out.println("Invalid Day");
}
```

---

## 10. Loops in Java

Loops execute a block of code repeatedly.

### For Loop

```java
for (int i = 1; i <= 5; i++) {
    System.out.println(i);
}
```

### While Loop

```java
int i = 1;

while (i <= 5) {
    System.out.println(i);
    i++;
}
```

### Do-While Loop

```java
int i = 1;

do {
    System.out.println(i);
    i++;
} while (i <= 5);
```

### Enhanced For Loop

```java
int[] numbers = {10, 20, 30};

for (int number : numbers) {
    System.out.println(number);
}
```

### Difference Between Loops

| For | While | Do-While |
|-----|-------|----------|
| Useful for known iterations | Useful for condition-based loops | Executes at least once |
| Entry controlled | Entry controlled | Exit controlled |

---

## 11. Type Casting

Type casting converts a value from one data type
into another.

### Widening Casting

Automatically converts compatible smaller numeric
types into wider types.

```java
int number = 100;
double result = number;

System.out.println(result);
```

### Narrowing Casting

Explicitly converts a wider numeric type into
a narrower type.

```java
double number = 99.99;
int result = (int) number;

System.out.println(result);
```

Output:

```text
99
```

Narrowing may result in loss of precision or overflow.

---

## 12. Wrapper Classes

Wrapper classes represent primitive values as objects.

| Primitive | Wrapper |
|-----------|---------|
| byte | Byte |
| short | Short |
| int | Integer |
| long | Long |
| float | Float |
| double | Double |
| char | Character |
| boolean | Boolean |

Wrapper classes are useful in:

- Collections
- Generics
- Object-based APIs
- Data conversion

### Autoboxing

Automatic conversion from primitive to wrapper object.

```java
Integer number = 100;
```

### Unboxing

Automatic conversion from wrapper object to primitive.

```java
Integer number = 100;
int value = number;
```

Unboxing a null wrapper reference throws
NullPointerException.

---

## 13. Static Keyword

The static keyword associates members with a class
rather than an individual object.

It can be used with:

- Variables
- Methods
- Initialization blocks
- Nested classes

```java
public class StaticExample {

    static String company = "ABC Technologies";

    static void display() {
        System.out.println(company);
    }

    public static void main(String[] args) {
        StaticExample.display();
    }
}
```

A static method cannot directly access instance
members without an object reference.

---

## 14. Final Keyword

### Final Variable

Cannot be reassigned after initialization.

```java
final int MAX_USERS = 100;
```

### Final Method

Cannot be overridden by subclasses.

```java
class Parent {
    final void display() {
        System.out.println("Parent");
    }
}
```

### Final Class

Cannot be extended.

```java
final class SecurityUtility {
}
```

A final object reference cannot be reassigned,
but the referenced object may still be mutable.

---

## 15. Access Modifiers

Access modifiers control the visibility of
classes, methods, constructors and variables.

| Modifier | Same Class | Same Package | Outside Package Subclass | Everywhere |
|----------|------------|--------------|--------------------------|------------|
| private | Yes | No | No | No |
| default | Yes | Yes | No | No |
| protected | Yes | Yes | Restricted | No |
| public | Yes | Yes | Yes | Yes |

Default access is also called package-private access.

---

## 16. Garbage Collection

Garbage collection is the automatic process of
reclaiming memory occupied by unreachable objects.

Example:

```java
Employee employee = new Employee();

employee = null;
```

If no reachable reference points to the object,
it becomes eligible for garbage collection.

Important points:

- Garbage collection is managed by JVM.
- Developers cannot guarantee its execution time.
- System.gc() only requests garbage collection.
- Garbage collection does not replace explicit
  closing of files or database connections.

---

## 17. Input and Output in Java

Scanner is commonly used to accept console input.

```java
import java.util.Scanner;

public class UserInput {

    public static void main(String[] args) {

        try (Scanner scanner = new Scanner(System.in)) {

            System.out.print("Enter your name: ");
            String name = scanner.nextLine();

            System.out.print("Enter your age: ");
            int age = scanner.nextInt();

            System.out.println("Name: " + name);
            System.out.println("Age: " + age);
        }
    }
}
```

Important Scanner methods:

| Method | Description |
|--------|-------------|
| nextInt() | Reads integer |
| nextLong() | Reads long |
| nextDouble() | Reads double |
| nextFloat() | Reads float |
| next() | Reads next token |
| nextLine() | Reads remaining line |
| nextBoolean() | Reads boolean |
| hasNext() | Checks next token |
| close() | Closes scanner |

---

## 18. Java Fundamentals Interview Questions

### Is Java completely object-oriented?

No. Java supports primitive data types that are
not objects.

### Is Java pass-by-value or pass-by-reference?

Java is always pass-by-value.

For objects, a copy of the reference is passed
to the method.

### Can we overload the main method?

Yes. The main method can be overloaded.
However, the traditional Java launcher entry point
uses the recognized main method signature.

### Can we execute a static method without an object?

Yes. Static methods belong to the class.

### Can a final variable be initialized later?

Yes. A blank final variable can be initialized
once in an appropriate initialization context.

### What is the default value of an instance variable?

| Data Type | Default Value |
|-----------|---------------|
| int | 0 |
| long | 0L |
| float | 0.0f |
| double | 0.0 |
| boolean | false |
| char | Null character |
| Reference | null |

Local variables do not receive automatic
default values.

### What is the difference between break and continue?

break terminates the current loop or switch.

continue skips the remaining statements in the
current loop iteration.

### What is JIT Compiler?

Just-In-Time Compiler converts frequently executed
bytecode into optimized native machine code.

### What is bytecode?

Bytecode is an intermediate instruction format
generated by the Java compiler and executed by JVM.

### What is a package?

A package groups related Java types and provides
namespace organization and access control.

Example:

```java
package com.example.employee;
```

### What is the difference between import and package?

package declares the package of the current type.

import allows types or static members from other
packages or classes to be referenced conveniently.

---
