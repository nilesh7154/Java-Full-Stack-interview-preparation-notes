
# Module 1: Java Fundamentals

## Table of Contents

1. Introduction to Java
2. Features of Java
3. JDK, JRE and JVM
4. Java Architecture and Internal Working
5. Structure of Java Program
6. Variables
7. Data Types
8. Operators
9. Type Casting
10. Control Statements
11. Loops
12. Methods
13. Constructors
14. Static Keyword
15. Final Keyword
16. Wrapper Classes
17. Autoboxing and Unboxing
18. Memory Management
19. Garbage Collection
20. JIT Compiler
21. Access Modifiers
22. User Input
23. Pass by Value
24. Interview Questions and Answers
25. Revision Checklist

---

## 1. Introduction to Java

### Definition

Java is a high-level, class-based, object-oriented, strongly typed, general-purpose programming language designed to develop portable, secure and reliable applications.

Java was developed by James Gosling and his team at Sun Microsystems and was officially released in 1995.

Java follows the principle:

**Write Once, Run Anywhere (WORA)**

Java source code is compiled into platform-independent bytecode, which can execute on any operating system that provides a compatible Java Virtual Machine.

### Applications of Java

- Enterprise applications
- Web applications
- Backend development
- Banking applications
- Android applications
- Microservices
- Cloud applications
- Desktop applications
- E-commerce applications
- REST API development

### First Java Program

```java
public class Main {

    public static void main(String[] args) {

        System.out.println("Hello Java!");

    }
}
```

### Output

```text
Hello Java!
```

---

## 2. Features of Java

### 2.1 Simple

Java provides a relatively straightforward syntax and removes several complex features found in languages such as C++, including explicit pointer arithmetic and manual memory deallocation.

### 2.2 Object-Oriented

Java organizes application logic using classes and objects.

The four major principles of object-oriented programming are:

- Encapsulation
- Inheritance
- Polymorphism
- Abstraction

### 2.3 Platform Independent

Java source code is compiled into bytecode instead of directly into operating-system-specific machine code.

The same bytecode can run on different platforms using compatible JVM implementations.

### 2.4 Secure

Java provides security-related features such as:

- Bytecode verification
- Type checking
- Access modifiers
- Automatic memory management
- Cryptography APIs
- No explicit pointer arithmetic

However, Java applications still require secure coding practices.

### 2.5 Robust

Java supports reliable application development through:

- Exception handling
- Strong type checking
- Garbage collection
- Array bounds checking
- Memory management

### 2.6 Multithreaded

Java supports concurrent execution of multiple threads within a process.

It provides Thread, Runnable, ExecutorService and concurrency utilities.

### 2.7 Portable

Java defines consistent primitive data types and bytecode specifications across platforms.

### 2.8 High Performance

Java improves runtime performance using Just-In-Time compilation, runtime profiling and JVM optimizations.

### 2.9 Architecture Neutral

Java bytecode is not directly tied to a particular processor architecture.

### 2.10 Dynamic

Java supports runtime class loading, reflection and dynamic method dispatch.

---

## 3. JDK, JRE and JVM

### 3.1 JDK - Java Development Kit

#### Definition

JDK is a software development kit that provides the tools and runtime components required to develop, compile, debug and execute Java applications.

#### Components

- Java compiler: javac
- Java launcher: java
- Java debugger: jdb
- Documentation generator: javadoc
- Archive tool: jar
- JVM
- Java standard libraries

### 3.2 JRE - Java Runtime Environment

#### Definition

JRE is the runtime environment required to execute Java applications.

It conceptually contains the JVM and supporting runtime libraries.

Modern JDK distributions generally include runtime components without providing a separate traditional JRE installation.

### 3.3 JVM - Java Virtual Machine

#### Definition

JVM is an abstract computing machine that loads, verifies and executes Java bytecode.

#### Responsibilities

- Class loading
- Bytecode verification
- Memory allocation
- Bytecode execution
- Garbage collection
- Runtime optimization
- Exception handling support

### Difference Between JDK, JRE and JVM

| Feature | JDK | JRE | JVM |
|---|---|---|---|
| Full form | Java Development Kit | Java Runtime Environment | Java Virtual Machine |
| Purpose | Development and execution | Execution | Bytecode execution |
| Compiler | Yes | No | No |
| Runtime libraries | Yes | Yes | Not by itself |
| JVM included | Yes | Yes | Itself |
| Development tools | Yes | No | No |

### Conceptual Architecture

```text
JDK
 |
 +-- Development Tools
 |     +-- javac
 |     +-- jar
 |     +-- javadoc
 |
 +-- Runtime Environment
       +-- Java Libraries
       +-- JVM
```

---

## 4. Java Architecture and Internal Working

### Java Execution Process

```text
Java Source Code
      |
      v
   Main.java
      |
      v
 Java Compiler (javac)
      |
      v
   Main.class
      |
      v
 Java Bytecode
      |
      v
 Class Loader
      |
      v
 Bytecode Verification
      |
      v
 JVM Execution Engine
      |
      v
 Machine Instructions
      |
      v
 Program Output
```

### Step 1: Source Code

The developer writes Java code in a file with the `.java` extension.

### Step 2: Compilation

The Java compiler checks syntax and type correctness and converts source code into bytecode.

```bash
javac Main.java
```

### Step 3: Bytecode Generation

The compiler generates a `.class` file containing JVM instructions.

### Step 4: Class Loading

The JVM class loader loads required classes into memory.

Major class loaders include:

- Bootstrap ClassLoader
- Platform ClassLoader
- Application ClassLoader

### Step 5: Linking

Linking consists of:

- Verification
- Preparation
- Resolution

Verification checks bytecode validity.

Preparation creates static fields and assigns initial default values.

Resolution converts symbolic references into runtime references when required.

### Step 6: Initialization

Static field initializers and static initialization blocks execute during class initialization.

### Step 7: Execution

The execution engine executes bytecode using interpretation and JIT compilation.

```bash
java Main
```

### JVM Components

- Class Loader Subsystem
- Runtime Data Areas
- Execution Engine
- Java Native Interface
- Native Method Libraries

---

## 5. Structure of a Java Program

```java
package fundamentals;

import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        System.out.println("Welcome to Java");

    }
}
```

### package

Groups related classes and interfaces into a namespace.

### import

Allows types from other packages to be referenced using their simple names.

### class

Defines the structure and behavior of objects.

### public

An access modifier that allows access from other classes, subject to applicable module restrictions.

### static

Indicates that a member belongs to the class rather than an individual object.

### void

Indicates that a method does not return a value.

### main()

The traditional entry point of a Java application.

### String[] args

Stores command-line arguments supplied to the program.

### System.out.println()

Prints information to the standard output stream followed by a new line.

---

## 6. Variables in Java

### Definition

A variable is a named storage location that holds a value of a specified type.

### Syntax

```java
dataType variableName = value;
```

### Example

```java
int age = 23;
String name = "Nilesh";
double salary = 25000.0;
```

### Types of Variables

#### 6.1 Local Variable

A variable declared inside a method, constructor or block.

Local variables must be initialized before their values are read.

```java
public class Main {

    public static void main(String[] args) {

        int number = 100;

        System.out.println(number);
    }
}
```

#### 6.2 Instance Variable

A non-static field declared inside a class but outside methods.

Each object has its own instance field values.

```java
class Employee {

    String name;
    double salary;
}
```

#### 6.3 Static Variable

A variable declared using the static keyword.

It belongs to the class and is shared by its instances.

```java
class Employee {

    static String company = "ABC Technologies";

    String name;
}
```

### Comparison

| Feature | Local | Instance | Static |
|---|---|---|---|
| Declaration | Inside block or method | Inside class | Inside class with static |
| Ownership | Method/block execution | Object | Class |
| Default value | No | Yes | Yes |
| Lifetime | Execution scope | Object lifetime | Class lifetime |
| Shared | No | No | Yes |

---

## 7. Data Types in Java

### Definition

A data type specifies the kind of value a variable can hold and the operations that can be performed on it.

Java supports two major categories:

```text
Data Types
 |
 +-- Primitive Types
 |     +-- byte
 |     +-- short
 |     +-- int
 |     +-- long
 |     +-- float
 |     +-- double
 |     +-- char
 |     +-- boolean
 |
 +-- Reference Types
       +-- Classes
       +-- Interfaces
       +-- Arrays
       +-- String
```

### Primitive Data Types

| Type | Size | Example | Field Default |
|---|---|---|---|
| byte | 8 bits | 100 | 0 |
| short | 16 bits | 1000 | 0 |
| int | 32 bits | 50000 | 0 |
| long | 64 bits | 100000L | 0L |
| float | 32 bits | 10.5f | 0.0f |
| double | 64 bits | 99.99 | 0.0d |
| char | 16 bits | 'A' | '\u0000' |
| boolean | Not specified | true | false |

### Reference Data Types

Reference variables hold references to objects or null.

Examples:

```java
String name = "Java";

int[] numbers = {10, 20, 30};

Employee employee = new Employee();
```

### Primitive vs Reference Types

| Primitive | Reference |
|---|---|
| Holds primitive value | Holds object reference |
| Eight built-in types | Many possible types |
| Cannot contain null | Can contain null |
| No instance methods | Objects provide methods |
| Default depends on type | Field default is null |

### Complete Program

```java
public class DataTypesDemo {

    public static void main(String[] args) {

        byte a = 100;
        short b = 2000;
        int c = 50000;
        long d = 100000L;
        float e = 10.5f;
        double f = 99.99;
        char g = 'A';
        boolean h = true;

        System.out.println(a);
        System.out.println(b);
        System.out.println(c);
        System.out.println(d);
        System.out.println(e);
        System.out.println(f);
        System.out.println(g);
        System.out.println(h);
    }
}
```

---

## 8. Operators in Java

### Definition

An operator is a symbol that performs an operation on one or more operands.

### Types of Operators

| Category | Operators |
|---|---|
| Arithmetic | +, -, *, /, % |
| Relational | ==, !=, >, <, >=, <= |
| Logical | &&, \|\|, ! |
| Assignment | =, +=, -=, *=, /=, %= |
| Unary | ++, --, +, -, !, ~ |
| Bitwise | &, \|, ^, ~ |
| Shift | <<, >>, >>> |
| Ternary | ?: |
| Type checking | instanceof |

### Arithmetic Operators

```java
int a = 10;
int b = 3;

System.out.println(a + b); // 13
System.out.println(a - b); // 7
System.out.println(a * b); // 30
System.out.println(a / b); // 3
System.out.println(a % b); // 1
```

Integer division discards the fractional part.

### Relational Operators

```java
System.out.println(10 > 5);  // true
System.out.println(10 == 5); // false
System.out.println(10 != 5); // true
```

### Logical Operators

```java
int age = 23;

System.out.println(age >= 18 && age <= 60);
System.out.println(age < 18 || age > 60);
System.out.println(!(age == 23));
```

The && and || operators support short-circuit evaluation.

### Increment and Decrement

```java
int a = 10;

System.out.println(a++); // 10
System.out.println(a);   // 11

System.out.println(++a); // 12
```

### Ternary Operator

```java
int age = 23;

String result = age >= 18
        ? "Eligible"
        : "Not Eligible";

System.out.println(result);
```

### instanceof Operator

Checks whether an object is compatible with a specified reference type.

```java
Object value = "Java";

System.out.println(value instanceof String);
```

---

## 9. Type Casting

### Definition

Type casting is the conversion of a value from one data type into another compatible type.

### 9.1 Widening Casting

Converts a smaller-range numeric type into a wider numeric type.

Usually performed automatically.

```text
byte -> short -> int -> long -> float -> double
```

```java
int number = 100;

double result = number;

System.out.println(result); // 100.0
```

Some widening conversions, such as long to float, may lose precision.

### 9.2 Narrowing Casting

Converts a numeric value into a narrower type.

Requires an explicit cast.

```java
double number = 99.99;

int result = (int) number;

System.out.println(result); // 99
```

Narrowing may cause precision loss or overflow.

### Widening vs Narrowing

| Widening | Narrowing |
|---|---|
| Usually implicit | Explicit cast required |
| Wider numeric type | Narrower numeric type |
| May lose precision | May lose precision or range |
| int to long | double to int |

---

## 10. Control Statements

### Definition

Control statements determine the order in which program instructions execute.

### Types

- Decision-making statements
- Looping statements
- Jump statements

### 10.1 if Statement

```java
int age = 23;

if (age >= 18) {

    System.out.println("Eligible");
}
```

### 10.2 if-else Statement

```java
int number = 10;

if (number % 2 == 0) {

    System.out.println("Even");

} else {

    System.out.println("Odd");
}
```

### 10.3 else-if Ladder

```java
int marks = 85;

if (marks >= 90) {

    System.out.println("Grade A+");

} else if (marks >= 75) {

    System.out.println("Grade A");

} else if (marks >= 60) {

    System.out.println("Grade B");

} else {

    System.out.println("Grade C");
}
```

### 10.4 switch Statement

```java
int day = 2;

switch (day) {

    case 1:
        System.out.println("Monday");
        break;

    case 2:
        System.out.println("Tuesday");
        break;

    default:
        System.out.println("Invalid day");
}
```

### Modern Switch Expression

Available as a standard feature from Java 14.

```java
int day = 2;

String result = switch (day) {

    case 1 -> "Monday";
    case 2 -> "Tuesday";
    case 3 -> "Wednesday";
    default -> "Invalid day";
};

System.out.println(result);
```

---

## 11. Loops in Java

### Definition

A loop repeatedly executes a block of code while a specified condition is satisfied.

### 11.1 for Loop

Used when the number of iterations is known or controlled by a counter.

```java
for (int i = 1; i <= 5; i++) {

    System.out.println(i);
}
```

### 11.2 while Loop

Checks the condition before executing the loop body.

```java
int i = 1;

while (i <= 5) {

    System.out.println(i);

    i++;
}
```

### 11.3 do-while Loop

Executes the body at least once before checking the condition.

```java
int i = 1;

do {

    System.out.println(i);

    i++;

} while (i <= 5);
```

### 11.4 Enhanced for Loop

Used to traverse arrays and Iterable objects.

```java
int[] numbers = {10, 20, 30};

for (int number : numbers) {

    System.out.println(number);
}
```

### Comparison

| Loop | Condition Check | Minimum Executions |
|---|---|---|
| for | Before body | 0 |
| while | Before body | 0 |
| do-while | After body | 1 |
| Enhanced for | Iteration-based | 0 |

### break

Terminates the nearest enclosing loop or switch.

```java
for (int i = 1; i <= 10; i++) {

    if (i == 5) {
        break;
    }

    System.out.println(i);
}
```

### continue

Skips the remaining statements of the current loop iteration.

```java
for (int i = 1; i <= 5; i++) {

    if (i == 3) {
        continue;
    }

    System.out.println(i);
}
```

---

## 12. Methods in Java

### Definition

A method is a named block of code that performs a specific operation and can be invoked whenever required.

### Syntax

```java
accessModifier returnType methodName(parameters) {

    // Method body
}
```

### Advantages

- Code reusability
- Modularity
- Maintainability
- Readability
- Easier testing

### Static Method

Belongs to the class.

```java
public class MethodDemo {

    static int add(int a, int b) {

        return a + b;
    }

    public static void main(String[] args) {

        System.out.println(add(10, 20));
    }
}
```

### Instance Method

Invoked using an object reference.

```java
public class MethodDemo {

    void display() {

        System.out.println("Instance method");
    }

    public static void main(String[] args) {

        MethodDemo obj = new MethodDemo();

        obj.display();
    }
}
```

### Method Signature

A method signature includes the method name and parameter types, with additional rules for generic methods.

The return type alone is not sufficient to distinguish overloaded methods.

### Method Overloading

Multiple methods with the same name but different parameter lists.

```java
class Calculator {

    int add(int a, int b) {

        return a + b;
    }

    double add(double a, double b) {

        return a + b;
    }

    int add(int a, int b, int c) {

        return a + b + c;
    }
}
```

### Varargs

Allows a method to accept a variable number of arguments.

```java
static int sum(int... numbers) {

    int total = 0;

    for (int number : numbers) {

        total += number;
    }

    return total;
}
```

A varargs parameter must be the last parameter.

---

## 13. Constructors

### Definition

A constructor is a special class declaration used to initialize a newly created object.

### Characteristics

- Has the same name as the class.
- Does not declare a return type.
- Executes during object creation.
- Can be overloaded.
- Cannot be overridden.
- Is not inherited.

### 13.1 Default Constructor

A constructor automatically supplied by the compiler when no constructor is explicitly declared.

```java
class Employee {

    String name;
}
```

### 13.2 No-Argument Constructor

An explicitly declared constructor without parameters.

```java
class Employee {

    Employee() {

        System.out.println("Object created");
    }
}
```

### 13.3 Parameterized Constructor

Accepts arguments to initialize object state.

```java
class Employee {

    int id;
    String name;

    Employee(int id, String name) {

        this.id = id;
        this.name = name;
    }

    void display() {

        System.out.println(id + " " + name);
    }
}

public class Main {

    public static void main(String[] args) {

        Employee employee =
                new Employee(101, "Nilesh");

        employee.display();
    }
}
```

### 13.4 Copy Constructor

Java does not provide an automatic copy constructor, but developers can define one.

```java
class Employee {

    int id;
    String name;

    Employee(int id, String name) {

        this.id = id;
        this.name = name;
    }

    Employee(Employee other) {

        this.id = other.id;
        this.name = other.name;
    }
}
```

### Constructor vs Method

| Constructor | Method |
|---|---|
| Initializes object | Performs operation |
| Same name as class | Any valid method name |
| No return type | Declares return type |
| Cannot be overridden | Can be overridden if eligible |
| Can be overloaded | Can be overloaded |

---

## 14. static Keyword

### Definition

The static keyword declares a member associated with the class rather than an individual object.

### Uses

- Static variables
- Static methods
- Static initialization blocks
- Static nested classes

### Static Variable

```java
class Employee {

    static String company = "ABC Technologies";
}
```

### Static Method

```java
class Calculator {

    static int square(int number) {

        return number * number;
    }
}
```

### Static Block

Executes during class initialization.

```java
public class Main {

    static {

        System.out.println("Static block");
    }

    public static void main(String[] args) {

        System.out.println("Main method");
    }
}
```

### Output

```text
Static block
Main method
```

### Important Points

- Static methods do not have a current object.
- Static methods cannot directly access instance members without an object reference.
- Static methods can be overloaded.
- Static methods are hidden, not overridden.
- Static methods cannot use this or super directly.

---

## 15. final Keyword

### Definition

The final keyword restricts reassignment, method overriding or class inheritance depending on where it is applied.

### Final Variable

```java
final int MAX_USERS = 100;
```

The variable cannot be reassigned after initialization.

### Final Method

```java
class Parent {

    final void display() {

        System.out.println("Parent method");
    }
}
```

A final method cannot be overridden.

### Final Class

```java
final class SecurityUtils {

}
```

A final class cannot be extended.

### Final Reference

```java
final StringBuilder builder =
        new StringBuilder("Java");

builder.append(" Developer");
```

A final reference cannot be reassigned, but the referenced object may still be mutable.

### final vs finally vs finalize()

| Keyword/Method | Purpose |
|---|---|
| final | Restricts reassignment, overriding or inheritance |
| finally | Exception-handling cleanup block |
| finalize() | Deprecated finalization mechanism |

Do not use finalize() for resource cleanup. Prefer try-with-resources.

---

## 16. Wrapper Classes

### Definition

Wrapper classes provide object representations of primitive data types.

They allow primitive values to be used in APIs requiring objects, including generic collections.

### Wrapper Class Table

| Primitive | Wrapper |
|---|---|
| byte | Byte |
| short | Short |
| int | Integer |
| long | Long |
| float | Float |
| double | Double |
| char | Character |
| boolean | Boolean |

### Example

```java
int number = 100;

Integer value = Integer.valueOf(number);

System.out.println(value);
```

### Important Methods

```java
int a = Integer.parseInt("100");

Integer b = Integer.valueOf("200");

String c = Integer.toString(300);

int d = Integer.max(10, 20);

int e = Integer.min(10, 20);
```

### parseInt() vs valueOf()

| parseInt() | valueOf() |
|---|---|
| Returns primitive int | Returns Integer |
| Parses numeric string | Returns wrapper object |
| Cannot return null | Returns an object for valid input |

---

## 17. Autoboxing and Unboxing

### Autoboxing

Automatic conversion of a primitive value into its corresponding wrapper type.

```java
int number = 100;

Integer value = number;
```

### Unboxing

Automatic conversion of a wrapper object into its corresponding primitive value.

```java
Integer value = 100;

int number = value;
```

### Practical Example

```java
import java.util.ArrayList;

public class BoxingDemo {

    public static void main(String[] args) {

        ArrayList<Integer> numbers =
                new ArrayList<>();

        numbers.add(10);
        numbers.add(20);

        int number = numbers.get(0);

        System.out.println(number);
    }
}
```

### Null Unboxing Problem

```java
Integer number = null;

int value = number;
```

This throws NullPointerException.

### Integer Cache

```java
Integer a = 100;
Integer b = 100;

System.out.println(a == b); // true
```

Boxing integer constants between -128 and 127 guarantees shared identity.

Values outside that range may or may not be cached.

Use equals() for logical value comparison.

---

## 18. Java Memory Management

### Definition

Java memory management is the JVM process of allocating, organizing and reclaiming runtime memory.

### JVM Runtime Data Areas

```text
JVM Runtime Memory
 |
 +-- Heap
 +-- JVM Stacks
 +-- Method Area
 +-- PC Registers
 +-- Native Method Stacks
```

### 18.1 Heap Memory

The heap is a shared runtime memory area used for objects and arrays.

```java
Employee employee = new Employee();
```

Conceptually, the Employee object is allocated on the heap.

JVM optimizations may eliminate some physical allocations.

### 18.2 Stack Memory

Each JVM thread has its own stack containing method frames.

A frame contains:

- Local variables
- Operand stack
- Method execution information

### 18.3 Method Area

A shared JVM runtime area that stores per-class structures, method information and runtime constant pools.

HotSpot uses Metaspace for much of its class metadata.

### 18.4 PC Register

Tracks the current JVM instruction for a thread when executing a non-native method.

### 18.5 Native Method Stack

Supports native method execution where required by the JVM implementation.

### Stack vs Heap

| Stack | Heap |
|---|---|
| Per-thread | Shared |
| Method frames | Objects and arrays |
| Frames removed on method completion | Garbage-collected |
| StackOverflowError possible | OutOfMemoryError possible |

### Example

```java
public class MemoryDemo {

    public static void main(String[] args) {

        int number = 10;

        StringBuilder builder =
                new StringBuilder("Java");
    }
}
```

Conceptually:

- number is a local primitive value.
- builder is a local reference.
- The StringBuilder object is allocated on the heap.

---

## 19. Garbage Collection

### Definition

Garbage collection is the automatic process of reclaiming heap memory occupied by objects that are no longer reachable by the application.

### Example

```java
Employee employee = new Employee();

employee = null;
```

If no other reachable references exist, the object becomes eligible for garbage collection.

### Common Garbage Collectors

- Serial GC
- Parallel GC
- G1 GC
- ZGC
- Shenandoah GC, in supported distributions

### Important Points

- Garbage collection is automatic.
- Unreachable objects become eligible for collection.
- Collection timing is not guaranteed.
- Java applications can still have memory leaks.
- External resources must be closed explicitly.

### System.gc()

```java
System.gc();
```

Requests garbage collection but does not guarantee immediate execution.

### Memory Leak Example

```java
import java.util.ArrayList;
import java.util.List;

class Cache {

    static List<Object> data = new ArrayList<>();

    static void addData() {

        data.add(new Object());
    }
}
```

If the collection grows indefinitely, reachable objects remain in memory and may eventually cause OutOfMemoryError.

---

## 20. JIT Compiler

### Definition

JIT stands for Just-In-Time Compiler.

It is a runtime compilation mechanism that converts frequently executed bytecode into optimized native machine code.

### Internal Working

```text
Java Source Code
       |
       v
Java Compiler
       |
       v
Bytecode
       |
       v
JVM Interpreter
       |
       v
Runtime Profiling
       |
       v
JIT Compiler
       |
       v
Optimized Native Code
```

### Advantages

- Improves runtime performance
- Reduces repeated interpretation
- Optimizes frequently executed methods
- Uses runtime profiling information

### javac vs JIT

| javac | JIT |
|---|---|
| Compile-time compiler | Runtime compiler |
| Source code to bytecode | Bytecode to native code |
| Produces class files | Produces runtime machine code |
| Runs before application execution | Runs during execution |

---

## 21. Access Modifiers

### Definition

Access modifiers control the visibility and accessibility of classes, constructors, fields and methods.

### Types

- public
- protected
- package-private
- private

### Access Modifier Table

| Modifier | Same Class | Same Package | Subclass Outside Package | Other Package |
|---|---|---|---|---|
| private | Yes | No | No | No |
| package-private | Yes | Yes | No | No |
| protected | Yes | Yes | Yes, with restrictions | No |
| public | Yes | Yes | Yes | Yes |

### Example

```java
class Employee {

    private double salary;

    public String name;

    protected int id;

    String department;

    public double getSalary() {

        return salary;
    }

    public void setSalary(double salary) {

        if (salary >= 0) {

            this.salary = salary;
        }
    }
}
```

### Important Points

- Private fields support encapsulation.
- Package-private access uses no modifier.
- Top-level classes can be public or package-private.
- Protected access across packages has inheritance-related restrictions.

---

## 22. User Input in Java

### Scanner

Scanner is a utility class used to parse input from sources such as the console, files and strings.

### Important Methods

| Method | Description |
|---|---|
| next() | Reads next token |
| nextLine() | Reads remaining line |
| nextInt() | Reads integer |
| nextLong() | Reads long |
| nextDouble() | Reads double |
| nextFloat() | Reads float |
| nextBoolean() | Reads boolean |
| hasNextInt() | Checks for integer token |
| close() | Closes scanner |

### Complete Program

```java
import java.util.Scanner;

public class UserInputDemo {

    public static void main(String[] args) {

        try (Scanner scanner =
                     new Scanner(System.in)) {

            System.out.print("Enter name: ");
            String name = scanner.nextLine();

            System.out.print("Enter age: ");
            int age = scanner.nextInt();

            System.out.print("Enter salary: ");
            double salary = scanner.nextDouble();

            System.out.println("Name: " + name);
            System.out.println("Age: " + age);
            System.out.println("Salary: " + salary);
        }
    }
}
```

### Scanner nextInt() and nextLine() Problem

```java
int age = scanner.nextInt();

scanner.nextLine();

String name = scanner.nextLine();
```

nextInt() reads the integer token but may leave the newline in the input.

The additional nextLine() consumes the remainder of that line.

---

## 23. Pass by Value in Java

### Definition

Java always uses pass-by-value when passing arguments to methods.

For primitives, the primitive value is copied.

For objects, the reference value is copied.

### Primitive Example

```java
public class PassByValueDemo {

    static void change(int number) {

        number = 100;
    }

    public static void main(String[] args) {

        int number = 10;

        change(number);

        System.out.println(number);
    }
}
```

### Output

```text
10
```

### Object Example

```java
class Employee {

    String name;
}

public class Main {

    static void change(Employee employee) {

        employee.name = "Updated";
    }

    public static void main(String[] args) {

        Employee employee = new Employee();

        employee.name = "Original";

        change(employee);

        System.out.println(employee.name);
    }
}
```

### Output

```text
Updated
```

The copied reference points to the same object, allowing its mutable state to be modified.

Reassigning the parameter itself does not change the caller's reference.

---

## 24. Practical Coding Programs

### Program 1: Even or Odd

```java
public class EvenOdd {

    public static void main(String[] args) {

        int number = 15;

        if (number % 2 == 0) {

            System.out.println("Even");

        } else {

            System.out.println("Odd");
        }
    }
}
```

### Program 2: Largest of Three Numbers

```java
public class LargestNumber {

    public static void main(String[] args) {

        int a = 10;
        int b = 30;
        int c = 20;

        int largest = Math.max(a, Math.max(b, c));

        System.out.println(largest);
    }
}
```

### Program 3: Factorial

```java
public class Factorial {

    public static void main(String[] args) {

        int number = 5;

        long factorial = 1;

        for (int i = 1; i <= number; i++) {

            factorial *= i;
        }

        System.out.println(factorial);
    }
}
```

Time Complexity: O(n)

Space Complexity: O(1)

Note: Factorials above 20 exceed the range of long.

### Program 4: Prime Number

```java
public class PrimeNumber {

    public static void main(String[] args) {

        int number = 17;

        boolean prime = number >= 2;

        for (int i = 2;
             prime && i <= number / i;
             i++) {

            if (number % i == 0) {

                prime = false;
            }
        }

        System.out.println(
                prime ? "Prime" : "Not Prime"
        );
    }
}
```

Time Complexity: O(sqrt(n))

Space Complexity: O(1)

### Program 5: Fibonacci Series

```java
public class Fibonacci {

    public static void main(String[] args) {

        int a = 0;
        int b = 1;

        for (int i = 0; i < 10; i++) {

            System.out.print(a + " ");

            int next = a + b;

            a = b;
            b = next;
        }
    }
}
```

### Program 6: Reverse a Number

```java
public class ReverseNumber {

    public static void main(String[] args) {

        int number = 12345;

        long reverse = 0;

        while (number != 0) {

            int digit = number % 10;

            reverse = reverse * 10 + digit;

            number /= 10;
        }

        System.out.println(reverse);
    }
}
```

### Program 7: Palindrome Number

```java
public class Palindrome {

    public static void main(String[] args) {

        int number = 121;

        int original = number;

        long reverse = 0;

        while (number > 0) {

            reverse = reverse * 10 + number % 10;

            number /= 10;
        }

        System.out.println(
                original == reverse
                        ? "Palindrome"
                        : "Not Palindrome"
        );
    }
}
```

### Program 8: Sum of Digits

```java
public class SumOfDigits {

    public static void main(String[] args) {

        int number = 12345;

        int sum = 0;

        while (number != 0) {

            sum += number % 10;

            number /= 10;
        }

        System.out.println(sum);
    }
}
```

### Program 9: Multiplication Table

```java
public class MultiplicationTable {

    public static void main(String[] args) {

        int number = 5;

        for (int i = 1; i <= 10; i++) {

            System.out.println(
                    number + " x " + i
                            + " = " + number * i
            );
        }
    }
}
```

### Program 10: Armstrong Number

```java
public class ArmstrongNumber {

    public static void main(String[] args) {

        int number = 153;

        int original = number;

        int digits =
                String.valueOf(number).length();

        long sum = 0;

        while (number > 0) {

            int digit = number % 10;

            long power = 1;

            for (int i = 0; i < digits; i++) {

                power *= digit;
            }

            sum += power;

            number /= 10;
        }

        System.out.println(
                original == sum
                        ? "Armstrong"
                        : "Not Armstrong"
        );
    }
}
```

---

## 25. Java Fundamentals Interview Questions and Answers

### Q1. What is Java?

Java is a high-level, class-based, object-oriented and general-purpose programming language. Java source code is compiled into bytecode, which executes on a compatible JVM, providing platform independence.

### Q2. Why is Java platform independent?

Java compiles source code into platform-independent bytecode. The bytecode can execute on different operating systems using their respective compatible JVM implementations.

### Q3. Is Java completely object-oriented?

No. Java supports primitive data types such as int, char, boolean and double, which are not objects.

### Q4. What is JVM?

JVM stands for Java Virtual Machine. It loads, verifies and executes Java bytecode and manages runtime memory and garbage collection.

### Q5. What is JDK?

JDK stands for Java Development Kit. It provides development tools, including the Java compiler, and the runtime components required to execute Java applications.

### Q6. What is JRE?

JRE stands for Java Runtime Environment. It conceptually consists of the JVM and supporting libraries required to run Java applications.

### Q7. Is JVM platform independent?

The JVM specification is platform-neutral, but JVM implementations are built for specific operating systems and processor architectures.

### Q8. What is bytecode?

Bytecode is an intermediate instruction representation generated by the Java compiler and executed by the JVM.

### Q9. What is JIT?

JIT is a runtime compiler that converts frequently executed bytecode into optimized native machine instructions.

### Q10. What is a variable?

A variable is a named storage location that holds a value of a declared or inferred type.

### Q11. What are primitive data types?

Java has eight primitive types: byte, short, int, long, float, double, char and boolean.

### Q12. What is a reference variable?

A reference variable holds a reference to an object or null rather than directly containing the object itself.

### Q13. What is the default value of an int field?

The default value is 0.

### Q14. Do local variables have default values?

No. Local variables must be definitely assigned before they are read.

### Q15. What is the static keyword?

static declares a member that belongs to the class rather than an individual object.

### Q16. Why is the traditional main method static?

It allows the Java launcher to invoke the method without first creating an object of the class.

### Q17. Can we overload the main method?

Yes. However, an overloaded method is not automatically treated as the traditional application entry point.

### Q18. Can we override a static method?

No. A subclass can hide an accessible static method but cannot override it through runtime polymorphism.

### Q19. What is a static block?

A static block is an initialization block executed during class initialization.

### Q20. What is the final keyword?

final prevents variable reassignment, method overriding or class inheritance depending on its usage.

### Q21. Can a final object be modified?

A final reference cannot be reassigned, but the object it references may be modified if it is mutable.

### Q22. What is a constructor?

A constructor initializes an object during its creation. It has the same name as its class and does not declare a return type.

### Q23. Can a constructor be private?

Yes. Private constructors restrict object creation from outside the class and are useful in factory methods and singleton implementations.

### Q24. Can constructors be overloaded?

Yes. A class can define multiple constructors with different parameter lists.

### Q25. Can constructors be overridden?

No. Constructors are not inherited and therefore cannot be overridden.

### Q26. What is a default constructor?

A default constructor is automatically generated by the compiler when a class declares no constructor.

### Q27. What is type casting?

Type casting converts a value from one compatible type into another type.

### Q28. What is widening conversion?

Widening conversion converts a value into a wider numeric type and usually occurs automatically.

### Q29. What is narrowing conversion?

Narrowing conversion converts a numeric value into a narrower type and generally requires an explicit cast.

### Q30. What are wrapper classes?

Wrapper classes represent primitive values as objects. Examples include Integer, Double, Character and Boolean.

### Q31. What is autoboxing?

Autoboxing is the automatic conversion of a primitive value into its corresponding wrapper type.

### Q32. What is unboxing?

Unboxing is the automatic conversion of a wrapper value into its corresponding primitive type.

### Q33. What is garbage collection?

Garbage collection automatically reclaims heap memory occupied by unreachable objects.

### Q34. Can we force garbage collection?

No. System.gc() requests garbage collection but does not guarantee when or whether it occurs.

### Q35. What is heap memory?

Heap memory is the shared JVM runtime area used for allocating objects and arrays.

### Q36. What is stack memory?

Stack memory stores per-thread method frames, local variables and execution information.

### Q37. What is StackOverflowError?

It occurs when a thread requires more stack space than available, commonly because of excessively deep recursion.

### Q38. What is OutOfMemoryError?

It occurs when the JVM cannot allocate required memory and cannot satisfy the allocation through available memory management mechanisms.

### Q39. Is Java pass-by-value or pass-by-reference?

Java is always pass-by-value. Object references are also passed by copying their values.

### Q40. What are access modifiers?

Access modifiers control member and class visibility. Java provides public, protected, private and package-private access.

### Q41. What is a package?

A package is a namespace used to organize related classes and interfaces and help prevent naming conflicts.

### Q42. What is the difference between == and equals()?

For primitive values, == compares values. For references, == compares identity. equals() compares logical equality when appropriately overridden.

### Q43. What is the difference between break and continue?

break terminates the nearest applicable loop or switch, while continue skips the remaining statements of the current loop iteration.

### Q44. What is the difference between while and do-while?

while checks its condition before executing the body. do-while checks its condition afterward, ensuring at least one execution.

### Q45. What is method overloading?

Method overloading defines multiple methods with the same name but different parameter lists. Overload selection occurs at compile time.

### Q46. Can methods be overloaded by changing only the return type?

No. Changing only the return type does not create a distinct overload.

### Q47. What is an immutable object?

An immutable object is an object whose observable state cannot change after creation. String is a common example.

### Q48. What is the Object class?

Object is the root superclass of Java classes. It provides methods such as equals(), hashCode(), toString() and getClass().

### Q49. What is the difference between compiler and interpreter?

A compiler translates code into another representation before its execution. An interpreter executes instructions at runtime. JVM implementations commonly combine interpretation and JIT compilation.

### Q50. Why is Java widely used for backend development?

Java provides strong typing, concurrency support, memory management, mature libraries and enterprise frameworks such as Spring Boot, Hibernate and Spring Security.

---

## 26. Real-Time Project Applications

### Medi-Connect - Patient Appointment Management System

Java fundamentals can be applied to:

- Patient, Doctor and Appointment classes.
- Constructors for object initialization.
- Private fields for encapsulation.
- Methods for booking and cancellation.
- Conditional statements for availability validation.
- Constants for appointment status.
- Wrapper types for database identifiers.
- Access modifiers for service-layer design.

### Example: Appointment Validation

```java
public class AppointmentService {

    public String bookAppointment(
            boolean doctorAvailable) {

        if (!doctorAvailable) {

            return "Doctor is not available";
        }

        return "Appointment booked successfully";
    }
}
```

This is a simplified learning example. Production booking systems also require database constraints, transactions and concurrency protection.

### PeopleDesk - Employee Management System

Java fundamentals can be applied to:

- Employee and Department classes.
- Employee ID and salary fields.
- Constructors and getters/setters.
- Salary validation.
- Static constants.
- Service methods.
- DTO object creation.

### Example: Employee Salary Validation

```java
public class Employee {

    private Long id;

    private String name;

    private double salary;

    public Employee(
            Long id,
            String name,
            double salary) {

        this.id = id;
        this.name = name;

        setSalary(salary);
    }

    public double getSalary() {

        return salary;
    }

    public void setSalary(double salary) {

        if (!Double.isFinite(salary)
                || salary < 0) {

            throw new IllegalArgumentException(
                    "Invalid salary"
            );
        }

        this.salary = salary;
    }
}
```

Note: Production financial calculations should generally use BigDecimal instead of double.

---

## 27. Important Interview Tricky Questions

### Q1. What is the output?

```java
System.out.println(10 + 20 + "Java");
```

Answer:

```text
30Java
```

### Q2. What is the output?

```java
System.out.println("Java" + 10 + 20);
```

Answer:

```text
Java1020
```

### Q3. What is the output?

```java
int a = 10;

System.out.println(a++);

System.out.println(++a);
```

Answer:

```text
10
12
```

### Q4. What is the output?

```java
System.out.println(10 / 3);
```

Answer:

```text
3
```

### Q5. What is the output?

```java
System.out.println(10.0 / 3);
```

Answer:

```text
3.3333333333333335
```

### Q6. What happens here?

```java
int number;

System.out.println(number);
```

Answer: Compilation error because the local variable is not initialized.

### Q7. What happens here?

```java
final int number = 10;

number = 20;
```

Answer: Compilation error because a final variable cannot be reassigned.

### Q8. What happens here?

```java
Integer number = null;

int value = number;
```

Answer: NullPointerException during unboxing.

### Q9. What is the output?

```java
int number = Integer.MAX_VALUE;

System.out.println(number + 1);
```

Answer:

```text
-2147483648
```

Integer arithmetic overflows and wraps around.

### Q10. What happens here?

```java
System.out.println(10 / 0);
```

Answer: ArithmeticException because integer division by zero is invalid.

---

## 28. Revision Checklist

- [ ] Java definition and history
- [ ] Features of Java
- [ ] Platform independence
- [ ] JDK, JRE and JVM
- [ ] Java compilation process
- [ ] Bytecode
- [ ] Class loaders
- [ ] JVM architecture
- [ ] JIT compiler
- [ ] Java program structure
- [ ] Primitive data types
- [ ] Reference data types
- [ ] Local variables
- [ ] Instance variables
- [ ] Static variables
- [ ] Operators
- [ ] Type casting
- [ ] if-else statements
- [ ] Switch statements
- [ ] Switch expressions
- [ ] for loop
- [ ] while loop
- [ ] do-while loop
- [ ] Enhanced for loop
- [ ] break and continue
- [ ] Methods
- [ ] Method overloading
- [ ] Constructors
- [ ] static keyword
- [ ] final keyword
- [ ] Wrapper classes
- [ ] Autoboxing
- [ ] Unboxing
- [ ] Stack memory
- [ ] Heap memory
- [ ] Garbage collection
- [ ] Access modifiers
- [ ] Scanner class
- [ ] Pass by value
- [ ] 50 interview questions
- [ ] 10 tricky interview questions
- [ ] 10 practical coding programs
- [ ] Project-based explanations

---

## Module 1 Summary

Java fundamentals provide the foundation for advanced Java development, object-oriented programming, collections, multithreading, JDBC, Spring Boot and enterprise application development.

Interview Answer Strategy:

Definition -> Internal Working -> Example -> Project Application

---

## Next Module

Module 2: Object-Oriented Programming in Java

Topics:

- Classes and Objects
- Encapsulation
- Inheritance
- Polymorphism
- Abstraction
- Abstract Classes
- Interfaces
- this and super
- Method Overloading
- Method Overriding
- Association
- Aggregation
- Composition
- Object Class Methods
- SOLID Principles
- Coupling and Cohesion
- Immutable Classes
- Design Principles
- Practical Coding Programs
- Interview Questions and Answers

# Module 2: Object-Oriented Programming in Java

## Author: Nilesh Rathod

## Objective

Understand Object-Oriented Programming from beginner to advanced level and prepare for Java Developer, Java Backend Developer, Java Full Stack Developer and Software Developer interviews.

---

## Table of Contents

1. Introduction to OOP
2. Procedural Programming vs OOP
3. Class
4. Object
5. Object Creation and Internal Working
6. Four Pillars of OOP
7. Encapsulation
8. Inheritance
9. Types of Inheritance
10. Polymorphism
11. Method Overloading
12. Method Overriding
13. Static and Dynamic Binding
14. Abstraction
15. Abstract Class
16. Interface
17. Abstract Class vs Interface
18. this Keyword
19. super Keyword
20. Constructor Chaining
21. Association
22. Aggregation
23. Composition
24. IS-A and HAS-A Relationships
25. Object Class
26. equals() and hashCode()
27. Immutable Class
28. Shallow Copy and Deep Copy
29. Coupling and Cohesion
30. SOLID Principles
31. Important Design Principles
32. Nested and Inner Classes
33. Enum
34. Record Classes
35. Sealed Classes
36. Design Patterns
37. Practical Coding Programs
38. Spring Boot Project Applications
39. 100 Interview Questions and Answers
40. Revision Checklist

---

# 1. Introduction to Object-Oriented Programming

## Definition

Object-Oriented Programming (OOP) is a programming paradigm that organizes software around objects containing data and behavior rather than only functions and procedures.

An object represents a real-world or conceptual entity.

Each object generally contains:

- State: Data represented by fields.
- Behavior: Operations represented by methods.
- Identity: Distinguishes one object from another.

## Real-World Example

Consider a car.

State:

- Brand
- Color
- Model
- Speed

Behavior:

- Start
- Stop
- Accelerate
- Apply brakes

## Java Example

```java
class Car {

    String brand;
    String color;
    int speed;

    void start() {
        System.out.println("Car started");
    }

    void stop() {
        System.out.println("Car stopped");
    }
}
```

## Advantages of OOP

- Code reusability
- Data protection
- Modularity
- Maintainability
- Extensibility
- Loose coupling when designed correctly
- Easier testing
- Reduced code duplication
- Real-world modeling
- Scalability

## Disadvantages of OOP

- May require additional design effort.
- Can introduce unnecessary complexity.
- Objects may introduce memory overhead.
- Poor inheritance design can create tight coupling.
- Not every problem requires object-oriented modeling.

## Real-Time Applications

- Banking management systems
- Hospital management systems
- Employee management systems
- E-commerce applications
- Event ticket booking systems
- Spring Boot enterprise applications

---

# 2. Procedural Programming vs OOP

## Procedural Programming

Procedural programming organizes a program around procedures or functions that perform operations on data.

Examples include traditional C programs.

## Object-Oriented Programming

OOP organizes related data and behavior into objects.

Examples include Java and C++ applications.

## Comparison

| Feature | Procedural Programming | OOP |
|---|---|---|
| Main focus | Functions | Objects |
| Data protection | Usually separate mechanisms | Encapsulation |
| Reusability | Functions | Composition and inheritance |
| Approach | Often top-down | Often object-centered |
| Data and behavior | Often separate | Combined in objects |
| Maintainability | Depends on design | Depends on design |
| Polymorphism | Limited or manually implemented | Language-supported |
| Examples | C, Pascal | Java, C++ |

---

# 3. Class in Java

## Definition

A class is a user-defined reference type that describes the state and behavior of its objects.

A class acts as a blueprint for creating objects.

## Syntax

```java
class ClassName {

    // Fields

    // Constructors

    // Methods
}
```

## Components of a Class

- Instance variables
- Static variables
- Constructors
- Instance methods
- Static methods
- Initialization blocks
- Nested classes
- Nested interfaces

## Complete Example

```java
class Employee {

    int id;
    String name;
    double salary;

    Employee(int id, String name, double salary) {

        this.id = id;
        this.name = name;
        this.salary = salary;
    }

    void display() {

        System.out.println("ID: " + id);
        System.out.println("Name: " + name);
        System.out.println("Salary: " + salary);
    }
}

public class Main {

    public static void main(String[] args) {

        Employee employee =
                new Employee(101, "Nilesh", 25000);

        employee.display();
    }
}
```

## Output

```text
ID: 101
Name: Nilesh
Salary: 25000.0
```

## Types of Classes

| Class Type | Description |
|---|---|
| Concrete class | Can normally be instantiated |
| Abstract class | Cannot be directly instantiated |
| Final class | Cannot be extended |
| Nested class | Declared inside another class |
| Inner class | Non-static nested class |
| Anonymous class | Class without an explicit name |
| Local class | Declared inside a block |
| Record class | Concise data carrier |
| Sealed class | Restricts permitted subclasses |

---

# 4. Object in Java

## Definition

An object is a runtime instance of a class that contains state, behavior and identity.

## Syntax

```java
ClassName reference = new ClassName();
```

## Example

```java
class Student {

    String name;

    void study() {
        System.out.println("Student is studying");
    }
}

public class Main {

    public static void main(String[] args) {

        Student student = new Student();

        student.name = "Nilesh";

        student.study();
    }
}
```

## Object Components

```text
Object
 |
 +-- State
 |     +-- Fields
 |
 +-- Behavior
 |     +-- Methods
 |
 +-- Identity
       +-- Object identity
```

## Multiple Objects

```java
Student s1 = new Student();
Student s2 = new Student();

s1.name = "Nilesh";
s2.name = "Rahul";
```

Both objects belong to the same class but maintain separate instance state.

## Anonymous Object

An object created without assigning its reference to a named variable.

```java
new Student().study();
```

## Class vs Object

| Class | Object |
|---|---|
| Defines a type | Instance of a type |
| Blueprint | Runtime entity |
| Defines fields and methods | Contains instance state |
| Declared using class | Commonly created using new |
| One class can define many objects | Each object has its own identity |

---

# 5. Object Creation and Internal Working

## Object Creation Syntax

```java
Employee employee = new Employee();
```

## Explanation

- Employee: Reference type.
- employee: Reference variable.
- new: Creates a new object.
- Employee(): Constructor invocation.

## Internal Working

```text
Source Code
     |
     v
Class Loading and Initialization
     |
     v
Object Memory Allocation
     |
     v
Fields Receive Default Values
     |
     v
Superclass Initialization
     |
     v
Instance Field Initializers
and Initialization Blocks
     |
     v
Constructor Body Execution
     |
     v
Object Reference Returned
```

The precise initialization sequence depends on constructor chaining and inheritance.

## Memory Representation

```text
Thread Stack                 Heap

employee ------------------> Employee Object
                              id = 101
                              name = "Nilesh"
                              salary = 25000
```

Conceptually, local references are stored in method frames and objects are allocated on the heap.

The JVM may optimize physical allocation.

## Multiple References

```java
Employee e1 = new Employee();

Employee e2 = e1;
```

```text
e1 --------+
           |
           +-----> Employee Object
           |
e2 --------+
```

Both references point to the same object.

## Null Reference

```java
Employee employee = null;
```

The reference does not point to an object.

Accessing an instance member through it causes NullPointerException.

## Common Ways Objects Are Created

1. Using the new keyword.
2. Using reflection with Constructor.newInstance().
3. Using clone() for supported classes.
4. Using deserialization.
5. Using factory methods that create or return objects.

Factory methods do not necessarily allocate a new object every time.

---

# 6. Four Pillars of OOP

```text
Object-Oriented Programming
           |
           +-- Encapsulation
           |
           +-- Inheritance
           |
           +-- Polymorphism
           |
           +-- Abstraction
```

| Pillar | Definition | Java Mechanism |
|---|---|---|
| Encapsulation | Protects internal state and controls access | Classes, private fields, methods |
| Inheritance | Derives behavior from another type | extends |
| Polymorphism | Supports different implementations through a common operation | Overloading, overriding |
| Abstraction | Exposes essential behavior and hides implementation details | Interfaces, abstract classes |

---

# 7. Encapsulation

## Definition

Encapsulation is the process of combining data and related operations into a single unit while controlling access to the object's internal state.

It protects object invariants and prevents uncontrolled modification.

## How to Achieve Encapsulation

- Declare fields private.
- Provide appropriate public methods.
- Validate incoming values.
- Avoid exposing mutable internal objects directly.
- Expose only necessary behavior.

## Example Without Encapsulation

```java
class BankAccount {

    public double balance;
}
```

Problem:

```java
BankAccount account = new BankAccount();

account.balance = -50000;
```

The object allows invalid state.

## Example With Encapsulation

```java
class BankAccount {

    private double balance;

    public double getBalance() {
        return balance;
    }

    public void deposit(double amount) {

        if (!Double.isFinite(amount) || amount <= 0) {

            throw new IllegalArgumentException(
                    "Invalid deposit amount"
            );
        }

        balance += amount;
    }

    public void withdraw(double amount) {

        if (!Double.isFinite(amount)
                || amount <= 0
                || amount > balance) {

            throw new IllegalArgumentException(
                    "Invalid withdrawal"
            );
        }

        balance -= amount;
    }
}

public class Main {

    public static void main(String[] args) {

        BankAccount account = new BankAccount();

        account.deposit(10000);

        account.withdraw(2000);

        System.out.println(account.getBalance());
    }
}
```

## Output

```text
8000.0
```

This is a simplified example. Production financial applications should generally use BigDecimal and transactional persistence.

## Internal Working

The private field cannot be directly accessed by unrelated classes.

External code must use the exposed methods.

These methods validate operations before modifying internal state.

## Advantages

- Data protection
- Controlled access
- Validation
- Maintainability
- Reduced dependency on internal implementation
- Improved object consistency

## Encapsulation vs Data Hiding

| Encapsulation | Data Hiding |
|---|---|
| Combines state and behavior | Restricts direct access |
| Defines a controlled interface | Protects implementation details |
| Broader design concept | Technique supporting encapsulation |

## Spring Boot Application

Entity classes and DTOs frequently use private fields with controlled access.

Service classes encapsulate business rules.

For example, an appointment service validates booking conditions before changing appointment state.

---

# 8. Inheritance

## Definition

Inheritance is an OOP mechanism through which a subclass derives accessible fields and methods from a superclass.

It establishes an IS-A relationship between compatible types.

## Syntax

```java
class Parent {

    // Parent members
}

class Child extends Parent {

    // Child members
}
```

## Terminology

- Parent class
- Superclass
- Base class
- Child class
- Subclass
- Derived class

## Example

```java
class Employee {

    String name = "Nilesh";

    void work() {

        System.out.println("Employee is working");
    }
}

class Developer extends Employee {

    void writeCode() {

        System.out.println("Developer writes Java code");
    }
}

public class Main {

    public static void main(String[] args) {

        Developer developer = new Developer();

        System.out.println(developer.name);

        developer.work();

        developer.writeCode();
    }
}
```

## Output

```text
Nilesh
Employee is working
Developer writes Java code
```

## Advantages

- Code reuse
- Method overriding
- Extensibility
- Runtime polymorphism
- Shared behavior

## Important Rules

- Java supports single direct class inheritance.
- A class can implement multiple interfaces.
- Constructors are not inherited.
- Private members are not inherited as accessible members.
- Final classes cannot be extended.
- Final methods cannot be overridden.
- Every ordinary Java class ultimately derives from Object.

## Internal Working

When a subclass object is created, its superclass initialization executes before the subclass's own initialization completes.

The object contains state associated with its class and superclass hierarchy.

---

# 9. Types of Inheritance

## 9.1 Single Inheritance

One subclass extends one superclass.

```text
Animal
   |
  Dog
```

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
```

## 9.2 Multilevel Inheritance

A class extends another subclass.

```text
Animal
   |
  Dog
   |
 Puppy
```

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

    void play() {
        System.out.println("Playing");
    }
}
```

## 9.3 Hierarchical Inheritance

Multiple subclasses extend the same superclass.

```text
       Animal
       /    \
     Dog    Cat
```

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

class Cat extends Animal {

    void meow() {
        System.out.println("Meowing");
    }
}
```

## 9.4 Multiple Inheritance

A type inherits from multiple parent types.

Java does not allow a class to extend multiple classes directly.

Invalid:

```java
// Invalid Java syntax

class Child extends Parent1, Parent2 {

}
```

Java supports multiple interface implementation.

```java
interface Camera {

    void capture();
}

interface MusicPlayer {

    void playMusic();
}

class Smartphone implements Camera, MusicPlayer {

    public void capture() {

        System.out.println("Capturing photo");
    }

    public void playMusic() {

        System.out.println("Playing music");
    }
}
```

## 9.5 Hybrid Inheritance

A combination of multiple inheritance structures.

Java can model hybrid structures using classes and interfaces.

## Diamond Problem

The diamond problem occurs when a type inherits conflicting implementations of the same operation through multiple inheritance paths.

```text
       A
      / \
     B   C
      \ /
       D
```

Java avoids multiple class inheritance.

However, conflicting interface default methods must be resolved explicitly.

```java
interface A {

    default void show() {

        System.out.println("A");
    }
}

interface B {

    default void show() {

        System.out.println("B");
    }
}

class C implements A, B {

    @Override
    public void show() {

        A.super.show();
        B.super.show();
    }
}
```

---

# 10. Polymorphism

## Definition

Polymorphism means the ability of a common operation or reference type to represent multiple forms of behavior.

The word polymorphism means many forms.

## Types

```text
Polymorphism
     |
     +-- Compile-Time Polymorphism
     |       +-- Method Overloading
     |
     +-- Runtime Polymorphism
             +-- Method Overriding
```

Java also supports parametric polymorphism through generics.

## Real-World Example

A payment system supports:

- UPI payment
- Card payment
- Net banking payment

The payment operation is common, but its implementation differs.

```java
interface Payment {

    void pay();
}

class UpiPayment implements Payment {

    public void pay() {

        System.out.println("UPI payment");
    }
}

class CardPayment implements Payment {

    public void pay() {

        System.out.println("Card payment");
    }
}

public class Main {

    public static void main(String[] args) {

        Payment payment = new UpiPayment();

        payment.pay();

        payment = new CardPayment();

        payment.pay();
    }
}
```

## Output

```text
UPI payment
Card payment
```

---

# 11. Method Overloading

## Definition

Method overloading occurs when multiple methods have the same name but different parameter lists.

The compiler selects an applicable overload based on the compile-time argument types and method resolution rules.

## Ways to Overload Methods

- Different number of parameters.
- Different parameter types.
- Different parameter order.

## Example

```java
class Calculator {

    int add(int a, int b) {

        return a + b;
    }

    int add(int a, int b, int c) {

        return a + b + c;
    }

    double add(double a, double b) {

        return a + b;
    }
}

public class Main {

    public static void main(String[] args) {

        Calculator calculator = new Calculator();

        System.out.println(calculator.add(10, 20));

        System.out.println(calculator.add(10, 20, 30));

        System.out.println(calculator.add(10.5, 20.5));
    }
}
```

## Output

```text
30
60
31.0
```

## Overloading by Parameter Order

```java
void display(int id, String name) {

}

void display(String name, int id) {

}
```

## Invalid Overloading

```java
// Compilation error

int show() {
    return 10;
}

double show() {
    return 10.5;
}
```

Changing only the return type does not create a valid overload.

## Overload Resolution

The compiler generally considers:

1. Fixed-arity methods without boxing.
2. Fixed-arity methods allowing boxing and unboxing.
3. Variable-arity methods.

It then selects the most specific applicable method.

## Example

```java
class Demo {

    void show(long number) {

        System.out.println("long");
    }

    void show(Integer number) {

        System.out.println("Integer");
    }
}
```

Calling:

```java
new Demo().show(10);
```

Output:

```text
long
```

Primitive widening is considered before boxing in this example.

## Ambiguous Overloading

```java
class Demo {

    void show(String value) {

    }

    void show(Integer value) {

    }
}
```

Calling show(null) is ambiguous because neither parameter type is more specific than the other.

---

# 12. Method Overriding

## Definition

Method overriding occurs when a subclass provides a new implementation of an inherited instance method with an override-compatible signature.

It supports runtime polymorphism.

## Example

```java
class Animal {

    void sound() {

        System.out.println("Animal sound");
    }
}

class Dog extends Animal {

    @Override
    void sound() {

        System.out.println("Dog barks");
    }
}

class Cat extends Animal {

    @Override
    void sound() {

        System.out.println("Cat meows");
    }
}

public class Main {

    public static void main(String[] args) {

        Animal animal = new Dog();

        animal.sound();

        animal = new Cat();

        animal.sound();
    }
}
```

## Output

```text
Dog barks
Cat meows
```

## Rules of Method Overriding

- Method signatures must be override-compatible.
- Return types must be compatible.
- Covariant reference return types are allowed.
- Access cannot be more restrictive.
- Checked exceptions cannot be broader than allowed by the parent method.
- Final methods cannot be overridden.
- Private methods are not overridden.
- Static methods are hidden rather than overridden.
- Constructors cannot be overridden.

## Covariant Return Type

A subclass method can return a more specific reference type.

```java
class Animal {

    Animal create() {

        return new Animal();
    }
}

class Dog extends Animal {

    @Override
    Dog create() {

        return new Dog();
    }
}
```

## Overloading vs Overriding

| Feature | Overloading | Overriding |
|---|---|---|
| Binding | Compile time | Runtime dispatch |
| Parameters | Must differ | Override-compatible |
| Inheritance | Not required | Required |
| Return type | May differ with parameters | Compatible |
| Static methods | Can overload | Can hide, not override |
| Constructors | Can overload | Cannot override |
| Purpose | Multiple operation signatures | Specialized behavior |

---

# 13. Static and Dynamic Binding

## Binding Definition

Binding is the process of associating a method invocation with the method that will execute.

## Static Binding

The method target or overload is determined using compile-time information.

Common examples:

- Method overloading
- Static method calls
- Private method calls

## Dynamic Binding

The implementation of an overridable instance method is selected according to the actual runtime object.

## Example

```java
class Parent {

    void display() {

        System.out.println("Parent");
    }
}

class Child extends Parent {

    @Override
    void display() {

        System.out.println("Child");
    }
}

public class Main {

    public static void main(String[] args) {

        Parent reference = new Child();

        reference.display();
    }
}
```

## Output

```text
Child
```

## Internal Working

```text
Parent reference = new Child();
             |
             v
Compiler verifies Parent.display()
             |
             v
Runtime identifies Child object
             |
             v
Child.display() executes
```

JVM implementations may use method tables and runtime optimizations for dispatch.

## Static Method Hiding

```java
class Parent {

    static void show() {

        System.out.println("Parent");
    }
}

class Child extends Parent {

    static void show() {

        System.out.println("Child");
    }
}

public class Main {

    public static void main(String[] args) {

        Parent reference = new Child();

        reference.show();
    }
}
```

Output:

```text
Parent
```

Static method selection depends on the compile-time type.

Prefer calling static methods through the class name.

---

# 14. Abstraction

## Definition

Abstraction is the process of exposing essential operations while hiding unnecessary implementation details.

It focuses on what an object does rather than how it performs the operation.

## Real-World Example

An ATM exposes operations such as:

- Withdraw money
- Check balance
- Deposit money

Users do not need to understand the internal banking implementation.

## Abstraction in Java

Java supports abstraction using:

- Abstract classes
- Interfaces
- Public APIs
- Encapsulated implementation details

## Example

```java
interface NotificationService {

    void send(String message);
}

class EmailNotification implements NotificationService {

    @Override
    public void send(String message) {

        System.out.println("Email: " + message);
    }
}

class WhatsAppNotification implements NotificationService {

    @Override
    public void send(String message) {

        System.out.println("WhatsApp: " + message);
    }
}
```

The caller depends on the send() contract without needing to know the internal delivery implementation.

## Abstraction vs Encapsulation

| Abstraction | Encapsulation |
|---|---|
| Hides unnecessary complexity | Controls access to internal state |
| Focuses on what | Focuses on implementation protection |
| Interfaces and abstract classes | Classes and access modifiers |
| Defines contracts | Protects object invariants |

---

# 15. Abstract Class

## Definition

An abstract class is a class declared with the abstract keyword that cannot be directly instantiated.

It can define common state, implemented methods and abstract operations for subclasses.

## Syntax

```java
abstract class Shape {

    abstract double area();

    void display() {

        System.out.println("Shape");
    }
}
```

## Complete Example

```java
abstract class Shape {

    abstract double area();

    void display() {

        System.out.println("Area: " + area());
    }
}

class Circle extends Shape {

    private final double radius;

    Circle(double radius) {

        this.radius = radius;
    }

    @Override
    double area() {

        return Math.PI * radius * radius;
    }
}

class Rectangle extends Shape {

    private final double length;
    private final double width;

    Rectangle(double length, double width) {

        this.length = length;
        this.width = width;
    }

    @Override
    double area() {

        return length * width;
    }
}

public class Main {

    public static void main(String[] args) {

        Shape circle = new Circle(5);

        Shape rectangle = new Rectangle(10, 5);

        circle.display();

        rectangle.display();
    }
}
```

## Rules

- Cannot be directly instantiated.
- Can contain constructors.
- Can contain abstract methods.
- Can contain concrete methods.
- Can contain static methods.
- Can contain final concrete methods.
- Can contain instance variables.
- Can exist without abstract methods.
- Cannot be declared final.
- A concrete subclass must implement inherited abstract methods unless an implementation already exists.

## Abstract Method

An abstract method declares an operation without providing a method body.

```java
abstract void calculate();
```

An abstract method cannot be private, static or final.

---

# 16. Interface

## Definition

An interface is a reference type that defines a contract that implementing classes can fulfill.

Interfaces support abstraction, multiple type inheritance and loose coupling.

## Syntax

```java
interface Vehicle {

    void start();
}

class Car implements Vehicle {

    @Override
    public void start() {

        System.out.println("Car started");
    }
}
```

## Interface Members

| Member | Supported |
|---|---|
| Abstract methods | Yes |
| Default methods | Java 8+ |
| Static methods | Java 8+ |
| Private methods | Java 9+ |
| Constants | Yes |
| Constructors | No |
| Instance fields | No |

## Interface Constants

```java
interface Configuration {

    int MAX_USERS = 100;
}
```

Interface fields are implicitly:

```java
public static final
```

## Abstract Methods

Ordinary abstract interface methods are implicitly public and abstract.

```java
interface Payment {

    void pay();
}
```

Equivalent to:

```java
interface Payment {

    public abstract void pay();
}
```

## Default Methods

Introduced in Java 8.

They allow interfaces to provide inherited method implementations.

```java
interface Vehicle {

    default void stop() {

        System.out.println("Vehicle stopped");
    }
}
```

## Static Interface Methods

```java
interface Calculator {

    static int add(int a, int b) {

        return a + b;
    }
}
```

Calling:

```java
Calculator.add(10, 20);
```

Static interface methods are not inherited by implementing classes.

## Private Interface Methods

Introduced in Java 9.

They support reusable internal implementation within an interface.

```java
interface Logger {

    private void format(String message) {

        System.out.println("[LOG] " + message);
    }

    default void info(String message) {

        format(message);
    }
}
```

## Multiple Interface Implementation

```java
interface Printable {

    void print();
}

interface Scannable {

    void scan();
}

class Printer implements Printable, Scannable {

    public void print() {

        System.out.println("Printing");
    }

    public void scan() {

        System.out.println("Scanning");
    }
}
```

## Interface Extending Multiple Interfaces

```java
interface A {

    void methodA();
}

interface B {

    void methodB();
}

interface C extends A, B {

    void methodC();
}
```

## Marker Interface

A marker interface traditionally contains no methods and communicates special information about a type.

Examples:

- Serializable
- Cloneable
- RandomAccess

## Functional Interface

A functional interface has exactly one abstract method after applying the relevant inheritance and Object-method rules.

```java
@FunctionalInterface
interface Calculator {

    int calculate(int a, int b);
}
```

Using lambda:

```java
Calculator calculator = (a, b) -> a + b;

System.out.println(calculator.calculate(10, 20));
```

---

# 17. Abstract Class vs Interface

| Feature | Abstract Class | Interface |
|---|---|---|
| Keyword | abstract class | interface |
| Usage | extends | implements |
| Constructor | Allowed | Not allowed |
| Instance fields | Allowed | Not allowed |
| Abstract methods | Allowed | Allowed |
| Concrete methods | Allowed | Default, static, private |
| Multiple inheritance | One direct superclass | Multiple interfaces |
| Access modifiers | Various | Member-specific restrictions |
| Object creation | Not directly | Not directly |
| Main purpose | Shared state and behavior | Common contract |

## When to Use Abstract Class

Use an abstract class when:

- Related classes share instance state.
- Common constructor logic is required.
- Subclasses need shared implementation.
- A meaningful superclass relationship exists.

## When to Use Interface

Use an interface when:

- Different classes must follow the same contract.
- Multiple type inheritance is required.
- Loose coupling is important.
- Implementations may be replaced.
- Dependency injection is required.

---

# 18. this Keyword

## Definition

The this keyword refers to the current object inside an instance context.

## Uses

1. Access current object fields.
2. Resolve field and parameter naming conflicts.
3. Invoke current object methods.
4. Invoke another constructor using this().
5. Pass the current object as an argument.
6. Return the current object.

## Example

```java
class Employee {

    private int id;
    private String name;

    Employee(int id, String name) {

        this.id = id;
        this.name = name;
    }

    void display() {

        System.out.println(this.id);
        System.out.println(this.name);
    }
}
```

## Method Chaining

```java
class Student {

    private String name;
    private int age;

    Student setName(String name) {

        this.name = name;

        return this;
    }

    Student setAge(int age) {

        this.age = age;

        return this;
    }

    void display() {

        System.out.println(name + " " + age);
    }
}

public class Main {

    public static void main(String[] args) {

        new Student()
                .setName("Nilesh")
                .setAge(23)
                .display();
    }
}
```

## Important Rule

this cannot be used directly in a static context because static methods do not have a current object.

---

# 19. super Keyword

## Definition

The super keyword provides access to superclass members and constructors.

## Uses

- Access accessible superclass fields.
- Invoke superclass methods.
- Invoke superclass constructors.

## Example

```java
class Parent {

    String name = "Parent";

    void display() {

        System.out.println("Parent method");
    }
}

class Child extends Parent {

    String name = "Child";

    void show() {

        System.out.println(this.name);

        System.out.println(super.name);

        super.display();
    }
}

public class Main {

    public static void main(String[] args) {

        new Child().show();
    }
}
```

## Output

```text
Child
Parent
Parent method
```

## this vs super

| this | super |
|---|---|
| Current object | Superclass access |
| this.field | super.field |
| this.method() | super.method() |
| this() calls same-class constructor | super() calls parent constructor |
| Not available in static context | Not available in static context |

---

# 20. Constructor Chaining

## Definition

Constructor chaining is the process of invoking one constructor from another constructor during object initialization.

## Same-Class Constructor Chaining

```java
class Employee {

    Employee() {

        this(101);

        System.out.println("No-argument constructor");
    }

    Employee(int id) {

        System.out.println("ID: " + id);
    }
}

public class Main {

    public static void main(String[] args) {

        new Employee();
    }
}
```

Output:

```text
ID: 101
No-argument constructor
```

## Parent-Class Constructor Chaining

```java
class Parent {

    Parent() {

        System.out.println("Parent constructor");
    }
}

class Child extends Parent {

    Child() {

        super();

        System.out.println("Child constructor");
    }
}

public class Main {

    public static void main(String[] args) {

        new Child();
    }
}
```

Output:

```text
Parent constructor
Child constructor
```

## Rules for Java 21

- this() invokes another constructor in the same class.
- super() invokes a superclass constructor.
- An explicit constructor invocation must be the first statement.
- Both cannot appear as explicit invocations in the same constructor.
- Recursive constructor invocation is invalid.
- If neither is specified, the compiler normally inserts super().

If the superclass does not have an accessible no-argument constructor, an appropriate superclass constructor must be explicitly invoked.

---

# 21. Association

## Definition

Association represents a relationship between independent objects that interact with each other.

Neither object necessarily controls the other's lifecycle.

## Examples

- Doctor and Patient
- Teacher and Student
- Customer and Product

## Types

- One-to-one
- One-to-many
- Many-to-one
- Many-to-many

## Example

```java
class Doctor {

    private final String name;

    Doctor(String name) {

        this.name = name;
    }

    void consult(Patient patient) {

        System.out.println(
                name + " consults " + patient.getName()
        );
    }
}

class Patient {

    private final String name;

    Patient(String name) {

        this.name = name;
    }

    String getName() {

        return name;
    }
}

public class Main {

    public static void main(String[] args) {

        Doctor doctor = new Doctor("Dr. Sharma");

        Patient patient = new Patient("Patient A");

        doctor.consult(patient);
    }
}
```

Both objects can exist independently.

---

# 22. Aggregation

## Definition

Aggregation is a weak whole-part association in which the contained object can exist independently of the containing object.

It represents a HAS-A relationship.

## Example

A department contains employees, but employees may exist independently of a particular department.

```java
import java.util.List;

class Employee {

    private final String name;

    Employee(String name) {

        this.name = name;
    }

    String getName() {

        return name;
    }
}

class Department {

    private final List<Employee> employees;

    Department(List<Employee> employees) {

        this.employees = List.copyOf(employees);
    }

    void displayEmployees() {

        for (Employee employee : employees) {

            System.out.println(employee.getName());
        }
    }
}

public class Main {

    public static void main(String[] args) {

        Employee e1 = new Employee("Nilesh");

        Employee e2 = new Employee("Rahul");

        Department department =
                new Department(List.of(e1, e2));

        department.displayEmployees();
    }
}
```

The employees are created independently and passed to the department.

---

# 23. Composition

## Definition

Composition is a strong whole-part relationship in which the containing object conceptually owns its component objects and manages their lifecycle.

## Example

A car contains an engine.

```java
class Engine {

    void start() {

        System.out.println("Engine started");
    }
}

class Car {

    private final Engine engine = new Engine();

    void startCar() {

        engine.start();

        System.out.println("Car started");
    }
}

public class Main {

    public static void main(String[] args) {

        Car car = new Car();

        car.startCar();
    }
}
```

The Car creates and owns its Engine component.

Java does not automatically enforce UML composition lifecycles. Actual object reachability determines garbage collection.

## Association vs Aggregation vs Composition

| Feature | Association | Aggregation | Composition |
|---|---|---|---|
| Relationship | General interaction | Weak whole-part | Strong whole-part |
| Ownership | Not required | Weak | Strong |
| Lifecycle dependency | Not required | Independent | Conceptually dependent |
| Example | Doctor and Patient | Department and Employee | Order and OrderItem |
| UML notation | Line | Hollow diamond | Filled diamond |

---

# 24. IS-A and HAS-A Relationships

## IS-A Relationship

Represents inheritance or subtype compatibility.

```java
class Animal {

}

class Dog extends Animal {

}
```

Dog IS-A Animal.

## HAS-A Relationship

Represents one object containing or referencing another object.

```java
class Engine {

}

class Car {

    private Engine engine;
}
```

Car HAS-A Engine.

## Comparison

| IS-A | HAS-A |
|---|---|
| Inheritance | Composition or aggregation |
| extends or implements | Object reference |
| Subtype relationship | Containment or dependency |
| Dog IS-A Animal | Car HAS-A Engine |

## Prefer Composition Over Inheritance

Composition is often preferred when the goal is to reuse behavior without establishing a genuine subtype relationship.

Inheritance should be used when the subclass can correctly substitute for its superclass.

---

# 25. Object Class

## Definition

java.lang.Object is the root superclass of ordinary Java classes.

Every Java object inherits or supports methods defined by Object.

## Important Object Methods

| Method | Purpose |
|---|---|
| equals(Object obj) | Logical equality |
| hashCode() | Hash value used by hash-based structures |
| toString() | String representation |
| getClass() | Runtime class information |
| clone() | Protected object-copying mechanism |
| wait() | Waits on object monitor |
| notify() | Wakes one waiting thread |
| notifyAll() | Wakes all waiting threads |
| finalize() | Deprecated finalization mechanism |

## toString()

Returns a string representation of an object.

```java
class Employee {

    private final int id;
    private final String name;

    Employee(int id, String name) {

        this.id = id;
        this.name = name;
    }

    @Override
    public String toString() {

        return "Employee{id=" + id
                + ", name='" + name + "'}";
    }
}

public class Main {

    public static void main(String[] args) {

        Employee employee =
                new Employee(101, "Nilesh");

        System.out.println(employee);
    }
}
```

## Output

```text
Employee{id=101, name='Nilesh'}
```

## getClass()

Returns the runtime Class object.

```java
String name = "Java";

System.out.println(name.getClass().getName());
```

Output:

```text
java.lang.String
```

## wait(), notify() and notifyAll()

These methods support communication between threads using an object's monitor.

A thread must own the relevant monitor before invoking them.

They are covered in detail in the Multithreading module.

---

# 26. equals() and hashCode()

## equals() Definition

The equals() method determines whether two objects are logically equal according to their class's equality definition.

The default Object.equals() implementation compares object identity.

## hashCode() Definition

The hashCode() method returns an integer hash value used by hash-based collections such as HashMap and HashSet.

A hash code is not necessarily a unique identifier or memory address.

## equals() Contract

- Reflexive
- Symmetric
- Transitive
- Consistent
- Non-null objects are not equal to null.

## hashCode() Contract

- Equal objects must have equal hash codes.
- Unequal objects may have equal hash codes.
- Hash codes should remain consistent while equality-relevant state remains unchanged.

## Complete Example

```java
import java.util.Objects;
import java.util.HashSet;
import java.util.Set;

final class Employee {

    private final int id;
    private final String name;

    Employee(int id, String name) {

        this.id = id;
        this.name = name;
    }

    @Override
    public boolean equals(Object obj) {

        if (this == obj) {
            return true;
        }

        if (!(obj instanceof Employee other)) {
            return false;
        }

        return id == other.id;
    }

    @Override
    public int hashCode() {

        return Objects.hash(id);
    }

    @Override
    public String toString() {

        return id + " " + name;
    }
}

public class Main {

    public static void main(String[] args) {

        Employee e1 = new Employee(101, "Nilesh");

        Employee e2 = new Employee(101, "Nilesh");

        System.out.println(e1 == e2);

        System.out.println(e1.equals(e2));

        Set<Employee> employees = new HashSet<>();

        employees.add(e1);
        employees.add(e2);

        System.out.println(employees.size());
    }
}
```

## Output

```text
false
true
1
```

## Internal Working in HashSet

```text
Object added
     |
     v
Calculate hashCode()
     |
     v
Identify bucket
     |
     v
Compare candidate elements
using equals()
     |
     v
Add only if no equal element exists
```

## == vs equals()

| == | equals() |
|---|---|
| Operator | Method |
| Primitive value comparison | Object equality |
| Reference identity comparison | Logical equality when overridden |
| Cannot be overloaded | Can be overridden |

## Important Interview Point

Avoid changing equality-relevant fields of an object while it is being used as a HashMap key or HashSet element.

Doing so may prevent successful lookup.

For JPA entities, equality requires additional care because database-generated IDs and persistence lifecycle states may change.

---

# 27. Immutable Class

## Definition

An immutable class is a class whose objects cannot change their observable state after construction.

Examples:

- String
- Integer
- LocalDate
- BigDecimal

## Steps to Create an Immutable Class

1. Prevent uncontrolled subclassing.
2. Declare fields private and final.
3. Initialize fields in the constructor.
4. Do not provide mutating methods.
5. Make defensive copies of mutable inputs.
6. Avoid exposing mutable internal state.
7. Avoid leaking this during construction.

## Complete Example

```java
import java.util.List;

final class Student {

    private final int id;

    private final String name;

    private final List<String> subjects;

    Student(int id, String name, List<String> subjects) {

        this.id = id;

        this.name = name;

        this.subjects = List.copyOf(subjects);
    }

    public int getId() {

        return id;
    }

    public String getName() {

        return name;
    }

    public List<String> getSubjects() {

        return subjects;
    }
}

public class Main {

    public static void main(String[] args) {

        Student student = new Student(
                101,
                "Nilesh",
                List.of("Java", "SQL", "React")
        );

        System.out.println(student.getSubjects());
    }
}
```

List.copyOf() creates an unmodifiable list representation.

Because String elements are immutable, this example does not expose mutable element state.

## Advantages

- Easier thread-safe sharing
- Predictable behavior
- Reliable hashing
- Reduced accidental modification
- Easier reasoning and testing

## Mutable vs Immutable

| Mutable | Immutable |
|---|---|
| State can change | State cannot change |
| StringBuilder | String |
| ArrayList | Immutable value object |
| Requires care when shared | Generally easier to share safely |

---

# 28. Shallow Copy and Deep Copy

## Shallow Copy

A shallow copy creates a new outer object but may share references to nested mutable objects.

```text
Original Object -----> Address
Copied Object -------> Same Address
```

## Deep Copy

A deep copy creates independent copies of relevant nested mutable objects.

```text
Original Object -----> Address 1
Copied Object -------> Address 2
```

## Complete Example

```java
class Address {

    String city;

    Address(String city) {

        this.city = city;
    }

    Address(Address other) {

        this.city = other.city;
    }
}

class Employee {

    String name;

    Address address;

    Employee(String name, Address address) {

        this.name = name;
        this.address = address;
    }

    Employee shallowCopy() {

        return new Employee(name, address);
    }

    Employee deepCopy() {

        return new Employee(
                name,
                new Address(address)
        );
    }
}

public class Main {

    public static void main(String[] args) {

        Employee original = new Employee(
                "Nilesh",
                new Address("Mumbai")
        );

        Employee shallow = original.shallowCopy();

        Employee deep = original.deepCopy();

        original.address.city = "Pune";

        System.out.println(shallow.address.city);

        System.out.println(deep.address.city);
    }
}
```

## Output

```text
Pune
Mumbai
```

## Comparison

| Shallow Copy | Deep Copy |
|---|---|
| Shares nested references | Copies relevant nested state |
| Usually cheaper | Usually more expensive |
| Changes may affect both | Mutable state is independent |
| Suitable for immutable nested values | Useful for mutable nested values |

## clone()

Object.clone() normally performs a shallow field copy.

A class generally implements Cloneable to support Object.clone().

Copy constructors and factory methods are often easier to understand and control.

---

# 29. Coupling and Cohesion

## Coupling Definition

Coupling measures the degree of dependency between software components.

## Tight Coupling

One component directly depends on a specific implementation.

```java
class EmailService {

    void send() {

        System.out.println("Email sent");
    }
}

class AppointmentService {

    private final EmailService emailService =
            new EmailService();
}
```

AppointmentService directly creates EmailService.

Replacing it requires modifying AppointmentService.

## Loose Coupling

Components depend on stable abstractions rather than unnecessary implementation details.

```java
interface NotificationService {

    void send(String message);
}

class EmailService implements NotificationService {

    public void send(String message) {

        System.out.println("Email: " + message);
    }
}

class AppointmentService {

    private final NotificationService notificationService;

    AppointmentService(
            NotificationService notificationService) {

        this.notificationService = notificationService;
    }

    void bookAppointment() {

        notificationService.send("Appointment booked");
    }
}
```

The notification implementation can be replaced without changing the booking logic.

## Cohesion Definition

Cohesion measures how closely related the responsibilities within a component are.

## High Cohesion

A class contains closely related responsibilities.

Example:

EmployeeService manages employee business operations.

## Low Cohesion

A class contains unrelated responsibilities.

Example:

One class manages employees, sends emails, generates reports, handles payments and performs authentication.

## Comparison

| Coupling | Cohesion |
|---|---|
| Relationship between components | Relationship within a component |
| Low coupling is preferred | High cohesion is preferred |
| Measures dependencies | Measures responsibility alignment |

## Recommended Design

Low Coupling + High Cohesion

---

# 30. SOLID Principles

## Definition

SOLID is a collection of five object-oriented design principles that help developers create maintainable, flexible and testable software.

```text
S - Single Responsibility Principle
O - Open/Closed Principle
L - Liskov Substitution Principle
I - Interface Segregation Principle
D - Dependency Inversion Principle
```

---

## 30.1 Single Responsibility Principle (SRP)

### Definition

A class should have one primary reason to change.

Responsibilities that change for different reasons should generally be separated.

### Bad Example

```java
class EmployeeService {

    void saveEmployee() {

    }

    void sendEmail() {

    }

    void generatePdfReport() {

    }
}
```

This class combines persistence, notifications and reporting.

### Better Example

```java
class EmployeeService {

    void saveEmployee() {

    }
}

class EmailService {

    void sendEmail() {

    }
}

class ReportService {

    void generatePdfReport() {

    }
}
```

### Spring Boot Application

- Controller: HTTP request handling.
- Service: Business logic.
- Repository: Data access.
- NotificationService: Notification delivery.
- ReportService: Report generation.

### Benefits

- Easier maintenance
- Easier testing
- Reduced responsibility conflicts
- Improved readability

---

## 30.2 Open/Closed Principle (OCP)

### Definition

Software components should be open for extension but closed for unnecessary modification.

New behavior should be addable without repeatedly modifying stable existing logic.

### Bad Example

```java
class PaymentService {

    void pay(String type) {

        if (type.equals("UPI")) {

            System.out.println("UPI payment");

        } else if (type.equals("CARD")) {

            System.out.println("Card payment");
        }
    }
}
```

Every new payment type requires modifying this class.

### Better Example

```java
interface Payment {

    void pay();
}

class UpiPayment implements Payment {

    public void pay() {

        System.out.println("UPI payment");
    }
}

class CardPayment implements Payment {

    public void pay() {

        System.out.println("Card payment");
    }
}

class PaymentService {

    void process(Payment payment) {

        payment.pay();
    }
}
```

Adding a new payment implementation does not require modifying PaymentService.

### Benefits

- Extensibility
- Reduced regression risk
- Improved polymorphism
- Flexible architecture

---

## 30.3 Liskov Substitution Principle (LSP)

### Definition

Objects of a subtype should be usable wherever objects of the parent type are expected without violating the parent's behavioral contract.

### Bad Example

```java
class Bird {

    void fly() {

        System.out.println("Flying");
    }
}

class Penguin extends Bird {

    @Override
    void fly() {

        throw new UnsupportedOperationException(
                "Penguins cannot fly"
        );
    }
}
```

Penguin violates the expected flying behavior.

### Better Example

```java
interface Bird {

    void eat();
}

interface FlyingBird extends Bird {

    void fly();
}

class Sparrow implements FlyingBird {

    public void eat() {

        System.out.println("Eating");
    }

    public void fly() {

        System.out.println("Flying");
    }
}

class Penguin implements Bird {

    public void eat() {

        System.out.println("Eating");
    }
}
```

### Benefits

- Reliable subtype behavior
- Correct inheritance design
- Safe polymorphism
- Predictable contracts

---

## 30.4 Interface Segregation Principle (ISP)

### Definition

Clients should not be forced to depend on methods they do not need.

Large interfaces should be separated into smaller, focused contracts when appropriate.

### Bad Example

```java
interface Machine {

    void print();

    void scan();

    void fax();
}
```

A simple printer may not support scanning or faxing.

### Better Example

```java
interface Printable {

    void print();
}

interface Scannable {

    void scan();
}

interface Faxable {

    void fax();
}

class SimplePrinter implements Printable {

    public void print() {

        System.out.println("Printing");
    }
}

class MultiFunctionPrinter
        implements Printable, Scannable {

    public void print() {

        System.out.println("Printing");
    }

    public void scan() {

        System.out.println("Scanning");
    }
}
```

### Benefits

- Focused interfaces
- Fewer unnecessary dependencies
- Easier implementation
- Better flexibility

---

## 30.5 Dependency Inversion Principle (DIP)

### Definition

High-level modules should not depend directly on low-level implementation details.

Both should depend on appropriate abstractions.

Abstractions should not depend on implementation details; implementation details should depend on abstractions.

### Bad Example

```java
class MySqlRepository {

    void save() {

        System.out.println("Saved to MySQL");
    }
}

class EmployeeService {

    private final MySqlRepository repository =
            new MySqlRepository();
}
```

### Better Example

```java
interface EmployeeRepository {

    void save();
}

class MySqlRepository implements EmployeeRepository {

    public void save() {

        System.out.println("Saved to MySQL");
    }
}

class PostgreSqlRepository implements EmployeeRepository {

    public void save() {

        System.out.println("Saved to PostgreSQL");
    }
}

class EmployeeService {

    private final EmployeeRepository repository;

    EmployeeService(EmployeeRepository repository) {

        this.repository = repository;
    }

    void saveEmployee() {

        repository.save();
    }
}

public class Main {

    public static void main(String[] args) {

        EmployeeRepository repository =
                new PostgreSqlRepository();

        EmployeeService service =
                new EmployeeService(repository);

        service.saveEmployee();
    }
}
```

## DIP vs Dependency Injection

| Dependency Inversion | Dependency Injection |
|---|---|
| Design principle | Implementation technique |
| Depend on abstractions | Supply dependencies externally |
| Reduces implementation coupling | Supports flexible object construction |

Spring Framework uses dependency injection to help implement loosely coupled architectures.

## SOLID Summary

| Principle | Main Purpose |
|---|---|
| SRP | Separate responsibilities |
| OCP | Extend stable behavior |
| LSP | Preserve subtype contracts |
| ISP | Keep interfaces focused |
| DIP | Depend on abstractions |

---

# 31. Important Design Principles

## DRY

Don't Repeat Yourself.

Avoid duplicating the same knowledge or business rule across multiple locations.

Example:

Use a reusable validation method instead of duplicating employee email validation in every service.

## KISS

Keep It Simple, Stupid.

Prefer simple and understandable solutions over unnecessary complexity.

## YAGNI

You Aren't Gonna Need It.

Avoid implementing speculative functionality before it is required.

## Separation of Concerns

Separate software responsibilities into distinct components.

Example:

```text
Controller
    |
Service
    |
Repository
    |
Database
```

## Law of Demeter

A component should avoid unnecessary knowledge of the internal structure of other components.

## Composition Over Inheritance

Prefer assembling behavior using collaborating objects when a true subtype relationship is unnecessary.

## Program to an Interface

Depend on a contract rather than an unnecessarily specific implementation.

```java
List<String> names = new ArrayList<>();
```

The declared type is List rather than ArrayList.

---

# 32. Nested and Inner Classes

## Definition

A nested class is a class declared inside another class.

## Types

```text
Nested Classes
      |
      +-- Static Nested Class
      |
      +-- Inner Classes
             |
             +-- Member Inner Class
             +-- Local Class
             +-- Anonymous Class
```

## Static Nested Class

```java
class Outer {

    static class Nested {

        void display() {

            System.out.println("Static nested class");
        }
    }
}

public class Main {

    public static void main(String[] args) {

        Outer.Nested nested = new Outer.Nested();

        nested.display();
    }
}
```

A static nested class does not require an enclosing Outer instance.

## Member Inner Class

```java
class Outer {

    private int number = 100;

    class Inner {

        void display() {

            System.out.println(number);
        }
    }
}

public class Main {

    public static void main(String[] args) {

        Outer outer = new Outer();

        Outer.Inner inner = outer.new Inner();

        inner.display();
    }
}
```

## Local Class

A class declared inside a method or block.

```java
class Outer {

    void display() {

        class Local {

            void show() {

                System.out.println("Local class");
            }
        }

        new Local().show();
    }
}
```

## Anonymous Class

An unnamed class declared and instantiated in a single expression.

```java
interface Greeting {

    void greet();
}

public class Main {

    public static void main(String[] args) {

        Greeting greeting = new Greeting() {

            @Override
            public void greet() {

                System.out.println("Hello Java");
            }
        };

        greeting.greet();
    }
}
```

## Anonymous Class vs Lambda

| Anonymous Class | Lambda |
|---|---|
| Creates anonymous class implementation | Implements functional interface behavior |
| Can implement multiple abstract methods of one type | Requires functional interface |
| Has its own this context | Uses enclosing this context |
| Can declare additional members | More concise expression |

---

# 33. Enum in Java

## Definition

An enum is a special class type representing a fixed set of named constants.

## Example

```java
enum AppointmentStatus {

    PENDING,
    CONFIRMED,
    CANCELLED,
    COMPLETED
}
```

## Usage

```java
public class Main {

    public static void main(String[] args) {

        AppointmentStatus status =
                AppointmentStatus.CONFIRMED;

        System.out.println(status);
    }
}
```

## Important Methods

| Method | Description |
|---|---|
| values() | Returns enum constants |
| valueOf() | Converts exact constant name to enum |
| name() | Returns declared constant name |
| ordinal() | Returns zero-based declaration position |

Avoid storing ordinal values in a database when enum ordering may change.

## Enum With Fields and Constructor

```java
enum Role {

    ADMIN("Administrator"),
    DOCTOR("Doctor"),
    PATIENT("Patient");

    private final String description;

    Role(String description) {

        this.description = description;
    }

    public String getDescription() {

        return description;
    }
}
```

## Spring Data JPA Example

```java
@Enumerated(EnumType.STRING)
private AppointmentStatus status;
```

This stores enum names rather than ordinal positions.

---

# 34. Record Classes

## Definition

A record is a special Java class designed to represent data carriers with concise declarations.

Records became a standard feature in Java 16.

## Traditional Class

```java
final class EmployeeDto {

    private final Long id;

    private final String name;

    EmployeeDto(Long id, String name) {

        this.id = id;
        this.name = name;
    }

    public Long getId() {

        return id;
    }

    public String getName() {

        return name;
    }
}
```

## Record Example

```java
record EmployeeDto(Long id, String name) {

}
```

## Usage

```java
public class Main {

    public static void main(String[] args) {

        EmployeeDto employee =
                new EmployeeDto(101L, "Nilesh");

        System.out.println(employee.id());

        System.out.println(employee.name());

        System.out.println(employee);
    }
}
```

## Automatically Provided Members

- Private final component fields
- Canonical constructor
- Component accessor methods
- equals()
- hashCode()
- toString()

## Compact Constructor

```java
record EmployeeDto(Long id, String name) {

    EmployeeDto {

        if (name == null || name.isBlank()) {

            throw new IllegalArgumentException(
                    "Name is required"
            );
        }
    }
}
```

## Important Points

- Records are implicitly final.
- Records can implement interfaces.
- Records cannot extend arbitrary classes.
- Records extend java.lang.Record.
- Records provide shallow immutability.
- Mutable components still require defensive copying.
- Records are useful for DTOs and value carriers.

## Record vs Traditional Class

| Record | Traditional Class |
|---|---|
| Concise data declaration | Explicit implementation |
| Final component fields | Mutable or immutable fields |
| Implicitly final | Can support inheritance |
| Generated equality methods | Must implement if required |
| Useful for DTOs | Useful for broader domain behavior |

---

# 35. Sealed Classes

## Definition

A sealed class or interface restricts which types are permitted to directly extend or implement it.

Sealed classes became a standard feature in Java 17.

## Syntax

```java
sealed class Payment
        permits UpiPayment, CardPayment {

}

final class UpiPayment extends Payment {

}

final class CardPayment extends Payment {

}
```

## Permitted Subclass Modifiers

A permitted direct subclass normally declares one of:

- final
- sealed
- non-sealed

## Example

```java
sealed interface Shape permits Circle, Rectangle {

}

record Circle(double radius) implements Shape {

}

record Rectangle(double length, double width)
        implements Shape {

}
```

## Java 21 Pattern Matching for switch

```java
public class Main {

    static double calculateArea(Shape shape) {

        return switch (shape) {

            case Circle c ->
                    Math.PI * c.radius() * c.radius();

            case Rectangle r ->
                    r.length() * r.width();
        };
    }

    public static void main(String[] args) {

        System.out.println(
                calculateArea(new Circle(5))
        );
    }
}
```

The sealed hierarchy allows the compiler to verify that all permitted shapes are handled.

## Advantages

- Controlled inheritance
- Explicit domain models
- Exhaustive pattern matching
- Improved type safety

---

# 36. Important OOP Design Patterns

## Definition

A design pattern is a reusable general solution to a recurring software design problem.

## Categories

| Category | Examples |
|---|---|
| Creational | Singleton, Factory, Builder |
| Structural | Adapter, Decorator, Facade |
| Behavioral | Strategy, Observer, Template Method |

---

## 36.1 Singleton Pattern

### Definition

Ensures that a class provides a controlled single instance within its intended scope.

### Enum Singleton

```java
enum ApplicationConfig {

    INSTANCE;

    public void display() {

        System.out.println("Application configuration");
    }
}

public class Main {

    public static void main(String[] args) {

        ApplicationConfig.INSTANCE.display();
    }
}
```

Spring singleton bean scope normally means one bean instance per bean definition per application context, not one instance across every JVM or server.

---

## 36.2 Factory Pattern

### Definition

Encapsulates object creation and returns an object through a common abstraction.

```java
interface Notification {

    void send();
}

class EmailNotification implements Notification {

    public void send() {

        System.out.println("Email notification");
    }
}

class SmsNotification implements Notification {

    public void send() {

        System.out.println("SMS notification");
    }
}

class NotificationFactory {

    static Notification create(String type) {

        return switch (type) {

            case "EMAIL" -> new EmailNotification();

            case "SMS" -> new SmsNotification();

            default -> throw new IllegalArgumentException(
                    "Unsupported notification type"
            );
        };
    }
}

public class Main {

    public static void main(String[] args) {

        Notification notification =
                NotificationFactory.create("EMAIL");

        notification.send();
    }
}
```

---

## 36.3 Strategy Pattern

### Definition

Defines interchangeable algorithms or behaviors behind a common interface.

```java
interface DiscountStrategy {

    double apply(double price);
}

class RegularDiscount implements DiscountStrategy {

    public double apply(double price) {

        return price * 0.95;
    }
}

class PremiumDiscount implements DiscountStrategy {

    public double apply(double price) {

        return price * 0.80;
    }
}

class ShoppingCart {

    private final DiscountStrategy strategy;

    ShoppingCart(DiscountStrategy strategy) {

        this.strategy = strategy;
    }

    double calculatePrice(double price) {

        return strategy.apply(price);
    }
}

public class Main {

    public static void main(String[] args) {

        ShoppingCart cart =
                new ShoppingCart(new PremiumDiscount());

        System.out.println(cart.calculatePrice(1000));
    }
}
```

Output:

```text
800.0
```

---

## 36.4 Builder Pattern

### Definition

Separates the construction of a complex object from its final representation.

```java
final class Employee {

    private final String name;

    private final String department;

    private final double salary;

    private Employee(Builder builder) {

        this.name = builder.name;

        this.department = builder.department;

        this.salary = builder.salary;
    }

    static class Builder {

        private String name;

        private String department;

        private double salary;

        Builder name(String name) {

            this.name = name;

            return this;
        }

        Builder department(String department) {

            this.department = department;

            return this;
        }

        Builder salary(double salary) {

            this.salary = salary;

            return this;
        }

        Employee build() {

            if (name == null || name.isBlank()) {

                throw new IllegalArgumentException(
                        "Name is required"
                );
            }

            return new Employee(this);
        }
    }

    @Override
    public String toString() {

        return name + " " + department + " " + salary;
    }
}

public class Main {

    public static void main(String[] args) {

        Employee employee = new Employee.Builder()
                .name("Nilesh")
                .department("IT")
                .salary(25000)
                .build();

        System.out.println(employee);
    }
}
```

---

## 36.5 Other Important Patterns

| Pattern | Definition | Application |
|---|---|---|
| Observer | Notifies subscribers about events | Appointment notifications |
| Adapter | Converts one interface into another | External API integration |
| Facade | Provides a simplified subsystem interface | Booking service |
| Decorator | Adds behavior through wrapping | Logging and stream wrappers |
| Proxy | Controls access to another object | Spring AOP and transactions |
| Template Method | Defines algorithm structure with customizable steps | Shared processing workflows |
| Repository | Encapsulates persistence access | Spring Data repositories |
| MVC | Separates model, view and controller responsibilities | Web applications |

---

# 37. Practical OOP Coding Programs

Each program is independent. Save programs containing public class Main in separate Main.java files or separate packages.

---

## Program 1: Class and Object

```java
class Student {

    String name;

    int marks;

    void display() {

        System.out.println(name + ": " + marks);
    }
}

public class Main {

    public static void main(String[] args) {

        Student student = new Student();

        student.name = "Nilesh";

        student.marks = 85;

        student.display();
    }
}
```

---

## Program 2: Encapsulation

```java
class Student {

    private int marks;

    public void setMarks(int marks) {

        if (marks < 0 || marks > 100) {

            throw new IllegalArgumentException(
                    "Marks must be between 0 and 100"
            );
        }

        this.marks = marks;
    }

    public int getMarks() {

        return marks;
    }
}

public class Main {

    public static void main(String[] args) {

        Student student = new Student();

        student.setMarks(85);

        System.out.println(student.getMarks());
    }
}
```

---

## Program 3: Single Inheritance

```java
class Person {

    void displayName() {

        System.out.println("Person name");
    }
}

class Employee extends Person {

    void work() {

        System.out.println("Employee working");
    }
}

public class Main {

    public static void main(String[] args) {

        Employee employee = new Employee();

        employee.displayName();

        employee.work();
    }
}
```

---

## Program 4: Multilevel Inheritance

```java
class Person {

    void eat() {

        System.out.println("Eating");
    }
}

class Employee extends Person {

    void work() {

        System.out.println("Working");
    }
}

class Developer extends Employee {

    void code() {

        System.out.println("Coding");
    }
}

public class Main {

    public static void main(String[] args) {

        Developer developer = new Developer();

        developer.eat();

        developer.work();

        developer.code();
    }
}
```

---

## Program 5: Hierarchical Inheritance

```java
class Employee {

    void work() {

        System.out.println("Working");
    }
}

class Developer extends Employee {

    void code() {

        System.out.println("Writing code");
    }
}

class Tester extends Employee {

    void test() {

        System.out.println("Testing application");
    }
}

public class Main {

    public static void main(String[] args) {

        Developer developer = new Developer();

        Tester tester = new Tester();

        developer.work();

        developer.code();

        tester.work();

        tester.test();
    }
}
```

---

## Program 6: Method Overloading

```java
class Calculator {

    int multiply(int a, int b) {

        return a * b;
    }

    double multiply(double a, double b) {

        return a * b;
    }

    int multiply(int a, int b, int c) {

        return a * b * c;
    }
}

public class Main {

    public static void main(String[] args) {

        Calculator calculator = new Calculator();

        System.out.println(calculator.multiply(2, 3));

        System.out.println(calculator.multiply(2.5, 4.0));

        System.out.println(calculator.multiply(2, 3, 4));
    }
}
```

---

## Program 7: Method Overriding

```java
class Employee {

    double calculateBonus() {

        return 1000;
    }
}

class Developer extends Employee {

    @Override
    double calculateBonus() {

        return 5000;
    }
}

public class Main {

    public static void main(String[] args) {

        Employee employee = new Developer();

        System.out.println(employee.calculateBonus());
    }
}
```

---

## Program 8: Abstract Class

```java
abstract class Employee {

    abstract double calculateSalary();
}

class FullTimeEmployee extends Employee {

    @Override
    double calculateSalary() {

        return 25000;
    }
}

class PartTimeEmployee extends Employee {

    @Override
    double calculateSalary() {

        return 12000;
    }
}

public class Main {

    public static void main(String[] args) {

        Employee fullTime = new FullTimeEmployee();

        Employee partTime = new PartTimeEmployee();

        System.out.println(fullTime.calculateSalary());

        System.out.println(partTime.calculateSalary());
    }
}
```

---

## Program 9: Interface

```java
interface Payment {

    void pay(double amount);
}

class UpiPayment implements Payment {

    public void pay(double amount) {

        System.out.println("UPI payment: " + amount);
    }
}

public class Main {

    public static void main(String[] args) {

        Payment payment = new UpiPayment();

        payment.pay(500);
    }
}
```

---

## Program 10: Multiple Interfaces

```java
interface Developer {

    void develop();
}

interface Tester {

    void test();
}

class FullStackDeveloper implements Developer, Tester {

    public void develop() {

        System.out.println("Developing application");
    }

    public void test() {

        System.out.println("Testing application");
    }
}

public class Main {

    public static void main(String[] args) {

        FullStackDeveloper developer =
                new FullStackDeveloper();

        developer.develop();

        developer.test();
    }
}
```

---

## Program 11: Upcasting

### Definition

Upcasting converts a subclass reference into a compatible superclass or interface reference.

```java
class Animal {

    void sound() {

        System.out.println("Animal sound");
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

        Animal animal = new Dog();

        animal.sound();
    }
}
```

Upcasting is normally implicit and safe.

---

## Program 12: Downcasting

### Definition

Downcasting converts a superclass reference into a more specific compatible subtype reference.

```java
class Animal {

}

class Dog extends Animal {

    void bark() {

        System.out.println("Barking");
    }
}

public class Main {

    public static void main(String[] args) {

        Animal animal = new Dog();

        if (animal instanceof Dog dog) {

            dog.bark();
        }
    }
}
```

An invalid explicit downcast can cause ClassCastException.

Pattern matching for instanceof became standard in Java 16.

---

## Program 13: Constructor Overloading

```java
class Employee {

    int id;

    String name;

    Employee() {

        this(0, "Unknown");
    }

    Employee(int id) {

        this(id, "Unknown");
    }

    Employee(int id, String name) {

        this.id = id;

        this.name = name;
    }

    void display() {

        System.out.println(id + " " + name);
    }
}

public class Main {

    public static void main(String[] args) {

        new Employee().display();

        new Employee(101).display();

        new Employee(102, "Nilesh").display();
    }
}
```

---

## Program 14: Object Array and Polymorphism

```java
interface Shape {

    double area();
}

record Circle(double radius) implements Shape {

    public double area() {

        return Math.PI * radius * radius;
    }
}

record Rectangle(double length, double width)
        implements Shape {

    public double area() {

        return length * width;
    }
}

public class Main {

    public static void main(String[] args) {

        Shape[] shapes = {

                new Circle(5),

                new Rectangle(10, 5)
        };

        for (Shape shape : shapes) {

            System.out.println(shape.area());
        }
    }
}
```

---

## Program 15: Generic Class

### Definition

A generic class is a class parameterized by one or more types.

Generics provide compile-time type safety and reusable implementations.

```java
class Box<T> {

    private T value;

    public void setValue(T value) {

        this.value = value;
    }

    public T getValue() {

        return value;
    }
}

public class Main {

    public static void main(String[] args) {

        Box<Integer> number = new Box<>();

        number.setValue(100);

        Box<String> text = new Box<>();

        text.setValue("Java");

        System.out.println(number.getValue());

        System.out.println(text.getValue());
    }
}
```

---

## Program 16: Employee Management Using OOP

```java
import java.util.ArrayList;
import java.util.List;

class Employee {

    private final int id;

    private final String name;

    private double salary;

    Employee(int id, String name, double salary) {

        this.id = id;

        this.name = name;

        setSalary(salary);
    }

    int getId() {

        return id;
    }

    void setSalary(double salary) {

        if (!Double.isFinite(salary) || salary < 0) {

            throw new IllegalArgumentException(
                    "Invalid salary"
            );
        }

        this.salary = salary;
    }

    @Override
    public String toString() {

        return id + " " + name + " " + salary;
    }
}

class EmployeeService {

    private final List<Employee> employees =
            new ArrayList<>();

    void add(Employee employee) {

        if (employees.stream().anyMatch(
                e -> e.getId() == employee.getId())) {

            throw new IllegalArgumentException(
                    "Employee already exists"
            );
        }

        employees.add(employee);
    }

    void displayAll() {

        employees.forEach(System.out::println);
    }

    void delete(int id) {

        employees.removeIf(e -> e.getId() == id);
    }

    Employee findById(int id) {

        return employees.stream()
                .filter(e -> e.getId() == id)
                .findFirst()
                .orElseThrow(() ->
                        new IllegalArgumentException(
                                "Employee not found"
                        ));
    }
}

public class Main {

    public static void main(String[] args) {

        EmployeeService service = new EmployeeService();

        service.add(
                new Employee(101, "Nilesh", 25000)
        );

        service.add(
                new Employee(102, "Rahul", 30000)
        );

        service.findById(101).setSalary(28000);

        service.displayAll();

        service.delete(102);

        service.displayAll();
    }
}
```

Concepts covered:

- Class and object
- Encapsulation
- Constructors
- Composition
- Collections
- Stream API
- Exception handling
- Separation of concerns

---

# 38. Spring Boot Project Applications

These examples demonstrate how OOP concepts can be applied to Medi-Connect, PeopleDesk and an Event Ticket Booking System.

They are illustrative designs, not verified extracts from existing repositories.

---

## 38.1 Medi-Connect Architecture

```text
React Frontend
      |
      v
AppointmentController
      |
      v
AppointmentService
      |
      +----> NotificationService
      |          |
      |          +-- EmailNotification
      |          +-- WhatsAppNotification
      |
      v
AppointmentRepository
      |
      v
PostgreSQL
```

## OOP Concepts Used

| Concept | Application |
|---|---|
| Class | Patient, Doctor, Appointment |
| Object | Individual patient or appointment |
| Encapsulation | Private fields and business validation |
| Abstraction | Repository and notification contracts |
| Inheritance | Shared base types when appropriate |
| Polymorphism | Different notification implementations |
| Association | Doctor and Patient |
| Aggregation | Department and Doctors |
| Composition | Appointment-owned value objects |
| SRP | Separate controller, service and repository |
| DIP | Constructor injection |
| Enum | Appointment status |
| Record | Request and response DTOs |

## Notification Abstraction

```java
public interface NotificationService {

    void send(String recipient, String message);
}
```

## WhatsApp Implementation

```java
import org.springframework.stereotype.Service;

@Service("whatsappNotification")
public class WhatsAppNotificationService
        implements NotificationService {

    @Override
    public void send(String recipient, String message) {

        // Integrate Twilio client here.
        // Validate recipient and approved template.
        // Record delivery status and provider errors.

        System.out.println(
                "WhatsApp notification requested"
        );
    }
}
```

This is a placeholder implementation. Printing a message does not deliver a WhatsApp notification.

## Email Implementation

```java
import org.springframework.stereotype.Service;

@Service("emailNotification")
public class EmailNotificationService
        implements NotificationService {

    @Override
    public void send(String recipient, String message) {

        // Integrate an email delivery provider here.

        System.out.println(
                "Email notification requested"
        );
    }
}
```

## Constructor Dependency Injection

```java
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;

@Service
public class AppointmentService {

    private final NotificationService notificationService;

    public AppointmentService(
            @Qualifier("whatsappNotification")
            NotificationService notificationService) {

        this.notificationService = notificationService;
    }

    public void notifyBooking(String phoneNumber) {

        notificationService.send(
                phoneNumber,
                "Your appointment has been booked"
        );
    }
}
```

## Interview Explanation

In Medi-Connect, notification abstraction can separate appointment business logic from external notification providers.

The appointment service depends on a NotificationService interface.

Different implementations can support WhatsApp, email or SMS.

This demonstrates abstraction, runtime polymorphism, loose coupling, dependency injection and the Dependency Inversion Principle.

Production systems should send confirmation notifications only after a successful booking transaction and track actual delivery results.

---

## 38.2 PeopleDesk Employee Management System

### Entity Encapsulation

```java
import jakarta.persistence.*;
import java.math.BigDecimal;

@Entity
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    @Column(nullable = false)
    private BigDecimal salary;

    protected Employee() {

    }

    public Employee(String name, BigDecimal salary) {

        this.name = name;

        changeSalary(salary);
    }

    public Long getId() {

        return id;
    }

    public String getName() {

        return name;
    }

    public BigDecimal getSalary() {

        return salary;
    }

    public void changeSalary(BigDecimal salary) {

        if (salary == null || salary.signum() < 0) {

            throw new IllegalArgumentException(
                    "Invalid salary"
            );
        }

        this.salary = salary;
    }
}
```

### Repository Abstraction

```java
import org.springframework.data.jpa.repository.JpaRepository;

public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

}
```

### Service Layer

```java
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {

        this.repository = repository;
    }

    @Transactional
    public Employee create(Employee employee) {

        return repository.save(employee);
    }
}
```

### DTO Using Record

```java
import java.math.BigDecimal;

public record EmployeeResponse(
        Long id,
        String name,
        BigDecimal salary
) {

}
```

### OOP Explanation

- Employee encapsulates its state.
- EmployeeRepository defines persistence operations.
- Spring Data provides a repository implementation at runtime.
- EmployeeService encapsulates business operations.
- Constructor injection reduces coupling.
- EmployeeResponse separates API data from persistence entities.

---

## 38.3 Event Ticket Booking System

### Possible Domain Model

```text
User
Event
Ticket
Booking
Payment
BookingService
PaymentService
NotificationService
```

### Booking Status Enum

```java
public enum BookingStatus {

    PENDING,
    CONFIRMED,
    CANCELLED
}
```

### Booking State Encapsulation

```java
public class Booking {

    private BookingStatus status =
            BookingStatus.PENDING;

    public BookingStatus getStatus() {

        return status;
    }

    public void confirm() {

        if (status != BookingStatus.PENDING) {

            throw new IllegalStateException(
                    "Only pending bookings can be confirmed"
            );
        }

        status = BookingStatus.CONFIRMED;
    }

    public void cancel() {

        if (status == BookingStatus.CANCELLED) {

            throw new IllegalStateException(
                    "Booking is already cancelled"
            );
        }

        status = BookingStatus.CANCELLED;
    }
}
```

This demonstrates encapsulation and controlled state transitions.

A production ticket booking system must also enforce ticket availability, payment rules, database transactions and concurrency protection.

---

# 39. Top 100 OOP Interview Questions and Answers

---

## Basic OOP Questions (1-20)

### Q1. What is OOP?

Object-Oriented Programming is a programming paradigm that organizes related data and behavior into objects. It improves modularity, reusability and maintainability through concepts such as encapsulation, inheritance, polymorphism and abstraction.

### Q2. What are the four pillars of OOP?

The four pillars are encapsulation, inheritance, polymorphism and abstraction. Encapsulation controls state access, inheritance supports subtype relationships, polymorphism supports multiple behaviors and abstraction hides unnecessary implementation details.

### Q3. What is a class?

A class is a user-defined reference type that defines fields, methods, constructors and other members. It describes the structure and behavior of its instances.

### Q4. What is an object?

An object is a runtime instance of a class. It contains state, behavior and identity.

### Q5. What is the difference between a class and an object?

A class defines a type and acts as a blueprint. An object is an actual runtime instance created from that type.

### Q6. How do you create an object in Java?

The most common approach is using the new keyword followed by a constructor invocation.

Example:

Employee employee = new Employee();

### Q7. What is an anonymous object?

An anonymous object is an object whose reference is not assigned to a named variable.

Example:

new Employee().display();

### Q8. What is object state?

Object state represents the current values of its fields.

For example, an employee's name, salary and department represent its state.

### Q9. What is object behavior?

Object behavior represents the operations an object can perform, usually through methods.

### Q10. What is object identity?

Object identity distinguishes one object instance from another, even when both objects contain identical field values.

### Q11. Is Java a purely object-oriented language?

No. Java supports primitive data types such as int, char and boolean, which are not objects.

### Q12. What are the advantages of OOP?

OOP supports modularity, code reuse, controlled state access, maintainability, extensibility and testability when applied appropriately.

### Q13. What is encapsulation?

Encapsulation combines data and related behavior within a class and controls access to internal state.

### Q14. How do you achieve encapsulation?

Declare fields private and expose appropriate methods that validate and control access. Avoid exposing mutable internal state unnecessarily.

### Q15. What is data hiding?

Data hiding restricts direct access to implementation details or internal state, commonly using private access modifiers.

### Q16. What is abstraction?

Abstraction exposes essential operations while hiding unnecessary implementation complexity.

### Q17. How is abstraction achieved in Java?

Java supports abstraction through interfaces, abstract classes and carefully designed public APIs.

### Q18. What is the difference between abstraction and encapsulation?

Abstraction focuses on exposing essential behavior. Encapsulation focuses on controlling access to internal state and implementation.

### Q19. What is inheritance?

Inheritance allows a subclass to derive accessible behavior and members from a superclass and establishes a subtype relationship.

### Q20. What is polymorphism?

Polymorphism allows a common operation or reference type to represent multiple forms of behavior.

---

## Inheritance Questions (21-35)

### Q21. What types of inheritance does Java support?

Java supports single, multilevel and hierarchical class inheritance. Multiple and hybrid inheritance structures can be modeled using interfaces.

### Q22. Why does Java not support multiple class inheritance?

Java avoids the complexity and ambiguity that can arise from inheriting implementation and state from multiple direct superclasses.

### Q23. What is the diamond problem?

The diamond problem occurs when a type inherits conflicting implementations through multiple inheritance paths.

### Q24. Can Java achieve multiple inheritance?

Yes, Java supports multiple interface inheritance and implementation, but a class cannot directly extend multiple classes.

### Q25. Are constructors inherited?

No. Constructors belong to their declaring classes and are invoked through constructor chaining.

### Q26. Are private methods inherited?

Private methods are not inherited as accessible subclass members and cannot be overridden.

### Q27. Can a final class be inherited?

No. A final class cannot be extended.

### Q28. Can an abstract class be inherited?

Yes. Abstract classes are designed to be extended, although a subclass may itself remain abstract.

### Q29. Can a subclass access private superclass fields?

Not directly as inherited accessible fields. It can use accessible superclass methods that expose appropriate operations.

### Q30. What is the IS-A relationship?

An IS-A relationship represents subtype compatibility.

For example, Dog IS-A Animal.

### Q31. What is the HAS-A relationship?

A HAS-A relationship represents containment or collaboration.

For example, Car HAS-A Engine.

### Q32. What is upcasting?

Upcasting converts a subtype reference into a compatible superclass or interface reference.

It normally occurs implicitly.

### Q33. What is downcasting?

Downcasting converts a superclass or interface reference into a more specific subtype reference. The runtime object must be compatible.

### Q34. What is ClassCastException?

ClassCastException occurs when a runtime reference is explicitly cast to an incompatible type.

### Q35. What is instanceof?

instanceof checks whether a non-null reference refers to an object compatible with a specified reference type. Modern Java also supports pattern matching with instanceof.

---

## Polymorphism Questions (36-55)

### Q36. What are the types of polymorphism in Java?

Common interview categories are compile-time polymorphism through method overloading and runtime polymorphism through method overriding. Generics also provide parametric polymorphism.

### Q37. What is method overloading?

Method overloading defines multiple methods with the same name but different parameter lists.

### Q38. What is method overriding?

Method overriding provides a subclass implementation of an inherited instance method with an override-compatible signature.

### Q39. What is the difference between overloading and overriding?

Overloading uses different parameter lists and compile-time resolution. Overriding specializes inherited behavior through runtime dispatch.

### Q40. Can we overload methods by changing only the return type?

No. The return type alone does not distinguish overloaded methods.

### Q41. Can static methods be overloaded?

Yes. Static methods can have the same name with different parameter lists.

### Q42. Can static methods be overridden?

No. Static methods can be hidden by subclass static methods.

### Q43. Can private methods be overridden?

No. Private methods are not inherited as overridable methods.

### Q44. Can final methods be overridden?

No. The final modifier prevents method overriding.

### Q45. Can final methods be overloaded?

Yes. final prevents overriding, not overloading.

### Q46. Can constructors be overloaded?

Yes. Multiple constructors can be declared with different parameter lists.

### Q47. Can constructors be overridden?

No. Constructors are not inherited.

### Q48. What is runtime polymorphism?

Runtime polymorphism selects the appropriate overridden instance method according to the actual runtime object.

### Q49. What is dynamic method dispatch?

Dynamic method dispatch is the runtime selection of an overridden method implementation based on the receiver object's actual type.

### Q50. What is static binding?

Static binding resolves a method selection using compile-time information, such as overload resolution and static method selection.

### Q51. What is dynamic binding?

Dynamic binding selects an overridable instance method implementation at runtime.

### Q52. What is a covariant return type?

A covariant return type allows an overriding method to return a more specific reference type than the overridden method.

### Q53. Can an overriding method reduce access visibility?

No. An overriding method cannot use a more restrictive access level than the overridden method permits.

### Q54. Can an overriding method throw checked exceptions?

Yes, but it cannot introduce broader or incompatible checked exceptions beyond those permitted by the overridden method.

### Q55. What is the purpose of @Override?

@Override tells the compiler that a method is intended to override or implement an inherited method. It helps detect incorrect signatures and other mistakes.

---

## Abstract Class and Interface Questions (56-70)

### Q56. What is an abstract class?

An abstract class is a class declared with abstract that cannot be directly instantiated. It may contain abstract methods, concrete methods, constructors and fields.

### Q57. What is an abstract method?

An abstract method declares an operation without providing its implementation body.

### Q58. Can an abstract class have a constructor?

Yes. Its constructor initializes superclass state when a concrete subclass object is created.

### Q59. Can an abstract class have no abstract methods?

Yes. A class may be declared abstract solely to prevent direct instantiation or represent an incomplete conceptual type.

### Q60. Can an abstract class be final?

No. abstract requires possible subclass completion, while final prohibits subclassing.

### Q61. Can an abstract method be private?

No. A private abstract method cannot be implemented through subclass overriding.

### Q62. Can an abstract method be static?

No. Static methods are not overridden through runtime instance polymorphism.

### Q63. What is an interface?

An interface defines a reference type and a contract that implementing classes can fulfill.

### Q64. Can an interface have a constructor?

No. Interfaces do not have constructors because they do not directly create instances or maintain instance fields.

### Q65. Can an interface have variables?

Yes. Interface fields are implicitly public, static and final.

### Q66. Can an interface have implemented methods?

Yes. Java supports default and static interface methods from Java 8 and private interface methods from Java 9.

### Q67. What is a default method?

A default method is an interface instance method with an implementation that implementing classes may inherit or override.

### Q68. What is a marker interface?

A marker interface traditionally contains no methods and communicates information about a type. Serializable and Cloneable are examples.

### Q69. What is a functional interface?

A functional interface has one abstract method after applicable inheritance and Object-method rules. It can be implemented using a lambda expression.

### Q70. What is the difference between an abstract class and an interface?

An abstract class can maintain instance state and constructors and provide shared implementation. An interface defines a contract and supports multiple implementation inheritance.

---

## Constructors and Keywords (71-80)

### Q71. What is a constructor?

A constructor initializes a newly created object. It has the same name as its class and declares no return type.

### Q72. What is a default constructor?

A default constructor is automatically supplied by the compiler when no constructor is explicitly declared.

### Q73. What is a parameterized constructor?

A parameterized constructor accepts arguments to initialize object state.

### Q74. Can a constructor be private?

Yes. Private constructors can restrict object creation and support factories, utility classes and singleton designs.

### Q75. What is constructor chaining?

Constructor chaining invokes another constructor in the same class or superclass during object initialization.

### Q76. What is this?

this refers to the current object in an instance context.

### Q77. What is super?

super provides access to accessible superclass members and superclass constructors.

### Q78. What is the difference between this() and super()?

this() invokes another constructor in the same class. super() invokes a superclass constructor.

### Q79. Can this() and super() be used in the same constructor?

In Java 21, both cannot appear as explicit constructor invocations in the same constructor. A this() chain eventually reaches superclass initialization.

### Q80. What is the object initialization order?

After class initialization when necessary, memory is allocated and fields receive default values. Superclass construction occurs before the subclass's instance initializers and constructor body complete.

---

## Object Relationships and Object Class (81-90)

### Q81. What is association?

Association is a general relationship in which independent objects interact or reference one another.

### Q82. What is aggregation?

Aggregation is a weak whole-part relationship in which component objects can exist independently of the containing object.

### Q83. What is composition?

Composition is a strong whole-part relationship in which the containing object conceptually owns its components.

### Q84. What is the difference between aggregation and composition?

Aggregation represents weak ownership and independent component lifecycles. Composition represents stronger ownership and conceptual lifecycle dependency.

### Q85. What is the Object class?

Object is the root superclass of ordinary Java classes and defines fundamental methods such as equals(), hashCode(), toString() and getClass().

### Q86. What is the difference between == and equals()?

For reference types, == checks whether two references identify the same object. equals() checks logical equality when appropriately overridden.

### Q87. Why should equals() and hashCode() be overridden together?

Hash-based collections require equal objects to produce equal hash codes. Overriding equals() without a compatible hashCode() can cause incorrect lookup and duplicate detection behavior.

### Q88. Can two unequal objects have the same hash code?

Yes. Hash collisions are allowed. equals() distinguishes logically unequal objects.

### Q89. What is an immutable class?

An immutable class produces objects whose observable state cannot change after construction. String and LocalDate are examples.

### Q90. What is the difference between shallow copy and deep copy?

A shallow copy may share nested mutable references. A deep copy creates independent copies of relevant nested mutable state.

---

## Advanced OOP and SOLID Questions (91-100)

### Q91. What is coupling?

Coupling measures the degree of dependency between software components. Loose coupling reduces unnecessary dependency on implementation details.

### Q92. What is cohesion?

Cohesion measures how closely related the responsibilities inside a component are. High cohesion is generally preferred.

### Q93. What are SOLID principles?

SOLID stands for Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation and Dependency Inversion. These principles support maintainable object-oriented design.

### Q94. What is the Single Responsibility Principle?

A class should have one primary reason to change. Unrelated responsibilities should be separated into appropriate components.

### Q95. What is the Open/Closed Principle?

Software should support extension without requiring repeated modifications to stable existing logic.

### Q96. What is the Liskov Substitution Principle?

Subtype objects must be usable wherever their parent type is expected without violating its behavioral contract.

### Q97. What is the Interface Segregation Principle?

Clients should not be forced to depend on operations they do not require. Interfaces should be appropriately focused.

### Q98. What is the Dependency Inversion Principle?

High-level and low-level modules should depend on appropriate abstractions rather than unnecessary concrete implementation details.

### Q99. What is dependency injection?

Dependency injection supplies an object's dependencies externally rather than requiring the object to create them itself. Spring commonly uses constructor injection.

### Q100. How have you used OOP in your projects?

In my Java full-stack projects, I use classes and objects to represent domain entities such as employees, patients, doctors and appointments.

Encapsulation protects internal fields and supports validation. Abstraction is used through repository and service contracts. Polymorphism allows different implementations of common operations.

I use layered architecture and constructor dependency injection to separate responsibilities and reduce coupling.

In Medi-Connect, notification abstraction can support WhatsApp and email implementations. In PeopleDesk, Spring Data repository interfaces and service classes separate database access from business logic.

These concepts help make applications modular, maintainable and easier to test.

---

# 40. Tricky OOP Interview Questions

## Question 1: Field Hiding

```java
class Parent {

    int number = 10;
}

class Child extends Parent {

    int number = 20;
}

public class Main {

    public static void main(String[] args) {

        Parent reference = new Child();

        System.out.println(reference.number);
    }
}
```

Output:

```text
10
```

Explanation:

Fields are selected using the compile-time reference type. They are not dynamically overridden.

---

## Question 2: Runtime Method Dispatch

```java
class Parent {

    void show() {

        System.out.println("Parent");
    }
}

class Child extends Parent {

    @Override
    void show() {

        System.out.println("Child");
    }
}

public class Main {

    public static void main(String[] args) {

        Parent reference = new Child();

        reference.show();
    }
}
```

Output:

```text
Child
```

Explanation:

The overridden instance method is selected according to the runtime object.

---

## Question 3: Static Method Hiding

```java
class Parent {

    static void show() {

        System.out.println("Parent");
    }
}

class Child extends Parent {

    static void show() {

        System.out.println("Child");
    }
}

public class Main {

    public static void main(String[] args) {

        Parent reference = new Child();

        reference.show();
    }
}
```

Output:

```text
Parent
```

Explanation:

Static methods are hidden, not overridden.

---

## Question 4: Constructor Execution

```java
class Parent {

    Parent() {

        System.out.println("Parent");
    }
}

class Child extends Parent {

    Child() {

        System.out.println("Child");
    }
}

public class Main {

    public static void main(String[] args) {

        new Child();
    }
}
```

Output:

```text
Parent
Child
```

---

## Question 5: Reference Equality

```java
class Employee {

}

public class Main {

    public static void main(String[] args) {

        Employee e1 = new Employee();

        Employee e2 = new Employee();

        System.out.println(e1 == e2);

        System.out.println(e1.equals(e2));
    }
}
```

Output:

```text
false
false
```

Explanation:

Employee does not override equals(), so Object.equals() compares identity.

---

## Question 6: Multiple References

```java
class Student {

    int marks;
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student();

        s1.marks = 80;

        Student s2 = s1;

        s2.marks = 90;

        System.out.println(s1.marks);
    }
}
```

Output:

```text
90
```

Both references point to the same object.

---

## Question 7: Overloading With null

```java
class Demo {

    void show(Object obj) {

        System.out.println("Object");
    }

    void show(String str) {

        System.out.println("String");
    }
}

public class Main {

    public static void main(String[] args) {

        new Demo().show(null);
    }
}
```

Output:

```text
String
```

String is more specific than Object.

---

## Question 8: Invalid Downcasting

```java
class Animal {

}

class Dog extends Animal {

}

class Cat extends Animal {

}

public class Main {

    public static void main(String[] args) {

        Animal animal = new Cat();

        Dog dog = (Dog) animal;
    }
}
```

Result:

```text
ClassCastException
```

The actual object is a Cat, not a Dog.

---

## Question 9: Final Reference

```java
final StringBuilder builder =
        new StringBuilder("Java");

builder.append(" Developer");

System.out.println(builder);
```

Output:

```text
Java Developer
```

final prevents reference reassignment, not mutation of the referenced object.

---

## Question 10: Calling Overridden Methods From Constructors

```java
class Parent {

    Parent() {

        show();
    }

    void show() {

    }
}

class Child extends Parent {

    private int number = 100;

    @Override
    void show() {

        System.out.println(number);
    }
}

public class Main {

    public static void main(String[] args) {

        new Child();
    }
}
```

Output:

```text
0
```

Explanation:

The superclass constructor invokes the overridden Child method before the Child field initializer assigns 100.

Avoid calling overridable methods from constructors because subclass state may not be initialized.

---

# 41. Java OOP Important Keywords

| Keyword | Purpose |
|---|---|
| class | Declares a class |
| new | Creates an object |
| extends | Establishes class inheritance or interface extension |
| implements | Implements interface contracts |
| abstract | Declares abstract classes or methods |
| interface | Declares an interface |
| this | Current object reference |
| super | Superclass access |
| static | Class-level member |
| final | Restricts reassignment, overriding or inheritance |
| private | Restricted member access |
| protected | Package and inheritance-related access |
| public | Broad access |
| instanceof | Runtime type compatibility check |
| enum | Declares an enumeration |
| record | Declares a record class |
| sealed | Restricts permitted subtypes |
| permits | Lists permitted direct subtypes |
| non-sealed | Removes sealed restrictions from a subtype |
| default | Provides interface default method implementation |

---

# 42. Important Java Version Features

| Java Version | OOP-Related Feature |
|---|---|
| Java 5 | Generics, enums |
| Java 8 | Default methods, static interface methods, lambdas |
| Java 9 | Private interface methods |
| Java 10 | Local variable type inference with var |
| Java 14 | Standard switch expressions |
| Java 16 | Records and instanceof pattern matching |
| Java 17 | Sealed classes and interfaces |
| Java 21 | Pattern matching for switch and record patterns |

---

# 43. Practice Assignments

## Beginner Level

1. Create a Student class with private fields.
2. Create an Employee class with overloaded constructors.
3. Implement a BankAccount using encapsulation.
4. Create an Animal superclass with Dog and Cat subclasses.
5. Implement method overloading in a Calculator.
6. Implement method overriding for employee salary.
7. Create an abstract Shape class.
8. Create a Payment interface.
9. Demonstrate this and super.
10. Demonstrate constructor chaining.

## Intermediate Level

11. Implement employee and department aggregation.
12. Implement car and engine composition.
13. Override equals(), hashCode() and toString().
14. Create an immutable Employee class.
15. Demonstrate shallow and deep copying.
16. Implement a generic Box class.
17. Implement an appointment status enum.
18. Create DTOs using records.
19. Demonstrate sealed classes.
20. Implement safe downcasting.

## Advanced Level

21. Design an employee management system using SOLID.
22. Implement a notification factory.
23. Implement the strategy design pattern.
24. Implement the builder design pattern.
25. Design a payment abstraction.
26. Design a hospital appointment domain model.
27. Implement booking status transitions.
28. Create loosely coupled repository and service classes.
29. Write unit tests for encapsulated business rules.
30. Refactor a tightly coupled application using dependency injection.

---

# 44. Self-Assessment: 100 Marks

| Section | Marks |
|---|---:|
| OOP definitions | 10 |
| Classes and objects | 10 |
| Encapsulation | 10 |
| Inheritance | 10 |
| Polymorphism | 10 |
| Abstraction and interfaces | 10 |
| Constructors and keywords | 10 |
| SOLID principles | 10 |
| Coding programs | 15 |
| Project explanation | 5 |
| Total | 100 |

## Performance Targets

| Score | Level |
|---|---|
| 90-100 | Excellent preparation |
| 75-89 | Strong understanding |
| 60-74 | Intermediate understanding |
| 40-59 | Needs additional revision |
| Below 40 | Revisit fundamentals |

---

# 45. Revision Checklist

## OOP Fundamentals

- [ ] OOP definition
- [ ] Advantages and disadvantages
- [ ] Procedural programming vs OOP
- [ ] Class definition
- [ ] Object definition
- [ ] Object state, behavior and identity
- [ ] Object creation
- [ ] Object memory representation
- [ ] Anonymous objects
- [ ] Multiple object references

## Four Pillars

- [ ] Encapsulation
- [ ] Data hiding
- [ ] Inheritance
- [ ] Polymorphism
- [ ] Abstraction
- [ ] Encapsulation vs abstraction

## Inheritance

- [ ] Single inheritance
- [ ] Multilevel inheritance
- [ ] Hierarchical inheritance
- [ ] Multiple interface inheritance
- [ ] Hybrid inheritance
- [ ] Diamond problem
- [ ] IS-A relationship
- [ ] HAS-A relationship
- [ ] Upcasting
- [ ] Downcasting
- [ ] instanceof

## Polymorphism

- [ ] Method overloading
- [ ] Method overriding
- [ ] Compile-time polymorphism
- [ ] Runtime polymorphism
- [ ] Static binding
- [ ] Dynamic binding
- [ ] Static method hiding
- [ ] Field hiding
- [ ] Covariant return types
- [ ] Overload resolution

## Abstraction

- [ ] Abstract classes
- [ ] Abstract methods
- [ ] Interfaces
- [ ] Interface constants
- [ ] Default methods
- [ ] Static interface methods
- [ ] Private interface methods
- [ ] Marker interfaces
- [ ] Functional interfaces
- [ ] Abstract class vs interface

## Constructors

- [ ] Default constructor
- [ ] No-argument constructor
- [ ] Parameterized constructor
- [ ] Constructor overloading
- [ ] Copy constructor
- [ ] Constructor chaining
- [ ] this keyword
- [ ] super keyword
- [ ] Object initialization order

## Object Relationships

- [ ] Association
- [ ] Aggregation
- [ ] Composition
- [ ] Composition over inheritance

## Advanced Concepts

- [ ] Object class
- [ ] equals()
- [ ] hashCode()
- [ ] toString()
- [ ] getClass()
- [ ] Immutable classes
- [ ] Shallow copy
- [ ] Deep copy
- [ ] Coupling
- [ ] Cohesion
- [ ] Nested classes
- [ ] Inner classes
- [ ] Anonymous classes
- [ ] Enum
- [ ] Records
- [ ] Sealed classes
- [ ] Java 21 pattern matching

## SOLID Principles

- [ ] Single Responsibility Principle
- [ ] Open/Closed Principle
- [ ] Liskov Substitution Principle
- [ ] Interface Segregation Principle
- [ ] Dependency Inversion Principle
- [ ] Dependency injection
- [ ] DRY
- [ ] KISS
- [ ] YAGNI
- [ ] Separation of concerns

## Design Patterns

- [ ] Singleton
- [ ] Factory
- [ ] Strategy
- [ ] Builder
- [ ] Observer
- [ ] Adapter
- [ ] Facade
- [ ] Proxy
- [ ] Decorator
- [ ] Repository
- [ ] MVC

## Practical Preparation

- [ ] Complete all 16 standalone coding programs
- [ ] Complete 30 practice assignments
- [ ] Revise 100 interview questions
- [ ] Solve 10 tricky output questions
- [ ] Explain OOP in Medi-Connect
- [ ] Explain OOP in PeopleDesk
- [ ] Explain OOP in Event Ticket Booking System
- [ ] Complete 100-mark self-assessment

---

# 46. Module Summary

Object-Oriented Programming is a fundamental concept in Java development.

The four major pillars are:

1. Encapsulation
2. Inheritance
3. Polymorphism
4. Abstraction

Advanced OOP design includes object relationships, immutable objects, equality contracts, loose coupling, high cohesion, SOLID principles and design patterns.

Modern Java features such as records, sealed classes and pattern matching provide additional tools for creating expressive and maintainable domain models.

OOP concepts are essential for understanding:

- Java Collections Framework
- JDBC
- Hibernate
- Spring Framework
- Spring Boot
- Spring Data JPA
- Spring Security
- Microservices
- REST API development
- Software architecture
- Unit testing

---

# Interview Answer Strategy

Whenever an interviewer asks an OOP question, explain:

1. Definition
2. Purpose
3. Internal working
4. Java example
5. Real-time application
6. Project implementation

Example:

Question: What is encapsulation?

Answer:

Encapsulation is an OOP principle that combines data and behavior inside a class while controlling access to internal state.

In Java, we commonly implement encapsulation using private fields and public methods that validate operations.

For example, an Employee class can have a private salary field and a changeSalary() method that rejects invalid salary values.

In an employee management system, encapsulation helps maintain valid employee state and prevents uncontrolled modifications.

---

# Module 2 Completed

- Detailed OOP definitions
- Four pillars of OOP
- Internal working
- All major inheritance structures
- Method overloading and overriding
- Abstract classes and interfaces
- Object relationships
- Object class methods
- SOLID principles
- Modern Java OOP features
- Important design patterns
- 100 interview questions and answers
- 10 tricky interview questions
- 16 standalone coding programs
- 30 practice assignments
- Spring Boot project examples
- 100-mark self-assessment
- Complete revision checklist

---

# Next Module

Module 3: Strings and Arrays in Java

Topics:

- String class
- String immutability
- String Constant Pool
- String memory management
- String methods
- StringBuilder
- StringBuffer
- StringTokenizer
- Regular expressions
- Arrays
- Multidimensional arrays
- Jagged arrays
- Arrays utility class
- Searching
- Sorting
- Two-pointer technique
- Sliding window technique
- String coding programs
- Array coding programs
- Interview questions and answers

---

# Module 3: Strings and Arrays in Java

## Author: Nilesh Rathod

## Objective

Understand Strings and Arrays in Java from beginner to advanced level, including memory management, internal implementation, important methods, data structures, algorithms, coding problems and real-world Spring Boot applications.

---

# Table of Contents

1. Introduction to String
2. String Creation
3. String Memory Management
4. String Constant Pool
5. String Immutability
6. String Internal Working
7. String Comparison
8. String Class Methods
9. StringBuilder
10. StringBuffer
11. String vs StringBuilder vs StringBuffer
12. StringTokenizer
13. StringJoiner
14. Regular Expressions
15. String Formatting
16. Text Blocks
17. Introduction to Arrays
18. Array Declaration and Initialization
19. Array Memory Management
20. Types of Arrays
21. Multidimensional Arrays
22. Jagged Arrays
23. Arrays Utility Class
24. Array Copying
25. Arrays vs Collections
26. Searching Algorithms
27. Sorting Algorithms
28. Two Pointer Technique
29. Sliding Window Technique
30. Prefix Sum Technique
31. Kadane's Algorithm
32. Hashing Technique
33. Time and Space Complexity
34. 50 Coding Programs
35. Spring Boot Project Examples
36. 100 Interview Questions and Answers
37. Revision Checklist

---

# PART 1: STRINGS IN JAVA

---

# 1. Introduction to String

## Definition

A String in Java is an immutable object that represents a sequence of characters.

The String class belongs to the java.lang package and is automatically available in every Java program.

A String can contain letters, numbers, spaces, symbols and Unicode characters.

## Example

```java
String name = "Nilesh Rathod";
String language = "Java";
String message = "Welcome to Java Development";
```

## String Class Declaration

Conceptually:

```java
public final class String
        implements java.io.Serializable,
                   Comparable<String>,
                   CharSequence {

    // Internal fields and methods
}
```

Modern Java also implements Constable and ConstantDesc.

## Important Characteristics

- String is a reference type.
- String is immutable.
- String is a final class.
- String objects support Unicode text.
- String literals can be shared through the String Constant Pool.
- String implements Comparable.
- String implements CharSequence.
- String supports logical equality through equals().
- String objects can be safely shared because their contents cannot change.
- String provides numerous text-processing methods.

## Real-World Applications

- Usernames
- Password input
- Email addresses
- Mobile numbers
- JWT tokens
- JSON data
- Database queries
- REST API responses
- File paths
- Search functionality
- Form validation
- Notification messages

---

# 2. String Creation

Java provides several ways to create Strings.

## 2.1 Using String Literal

```java
String s1 = "Java";
String s2 = "Java";
```

String literals are interned.

Both references normally point to the same canonical String object.

```java
System.out.println(s1 == s2);
```

Output:

```text
true
```

## 2.2 Using new Keyword

```java
String s1 = new String("Java");
String s2 = new String("Java");
```

Each new expression creates a distinct String object.

```java
System.out.println(s1 == s2);
System.out.println(s1.equals(s2));
```

Output:

```text
false
true
```

## 2.3 Using Character Array

```java
char[] characters = {'J', 'a', 'v', 'a'};

String text = new String(characters);

System.out.println(text);
```

Output:

```text
Java
```

## 2.4 Using Byte Array

```java
import java.nio.charset.StandardCharsets;

public class Main {

    public static void main(String[] args) {

        byte[] bytes = {74, 97, 118, 97};

        String text = new String(
                bytes,
                StandardCharsets.UTF_8
        );

        System.out.println(text);
    }
}
```

Output:

```text
Java
```

Always specify the character encoding when converting external byte data into text.

## 2.5 Using StringBuilder

```java
StringBuilder builder = new StringBuilder("Java");

String text = builder.toString();
```

## 2.6 Using StringBuffer

```java
StringBuffer buffer = new StringBuffer("Java");

String text = buffer.toString();
```

## 2.7 Using valueOf()

```java
String number = String.valueOf(100);

String result = String.valueOf(true);

String decimal = String.valueOf(10.5);
```

## 2.8 Using join()

```java
String skills = String.join(
        ", ",
        "Java",
        "Spring Boot",
        "React"
);

System.out.println(skills);
```

Output:

```text
Java, Spring Boot, React
```

---

# 3. String Memory Management

## Definition

String memory management refers to how String objects, their internal data and references are allocated, shared and reclaimed by the JVM.

## JVM Memory Areas

| Memory Area | Purpose |
|---|---|
| Heap | Stores objects and arrays |
| JVM Stack | Stores method frames and local variables |
| Metaspace | Stores class metadata in HotSpot |
| String Constant Pool | Maintains canonical interned String references |
| PC Register | Tracks thread instruction execution |
| Native Method Stack | Supports native method execution |

## Example

```java
String name = "Java";
```

Conceptual representation:

```text
Method Frame                  Heap

name -----------------------> String Object
                               "Java"
                               Interned
```

## Example With new

```java
String s1 = "Java";
String s2 = new String("Java");
```

```text
References                   Heap

s1 ------------------------> Interned String
                             "Java"

s2 ------------------------> Distinct String
                             "Java"
```

The two String objects may share internal immutable storage depending on the implementation.

## Important Notes

- String objects are stored in the heap.
- Local reference variables belong conceptually to method frames.
- The String pool is not a separate JVM runtime memory area.
- In modern HotSpot JVMs, interned String objects reside in the heap.
- JVM optimizations can change physical allocation details.
- Unreachable String objects can become eligible for garbage collection.
- Interning does not necessarily keep every String alive forever.

---

# 4. String Constant Pool

## Definition

The String Constant Pool, also called the String Intern Pool, is a JVM-managed mechanism that maintains canonical String objects for equal interned String values.

Its main purpose is to support String sharing and reduce unnecessary duplication.

## Internal Working

```text
String literal encountered
          |
          v
Resolve canonical String
          |
          +-- Already interned?
          |       |
          |       +-- Yes: Use existing reference
          |
          +-- No: Establish canonical String
                  |
                  v
             Return reference
```

## Example

```java
public class Main {

    public static void main(String[] args) {

        String s1 = "Java";
        String s2 = "Java";
        String s3 = "Spring";

        System.out.println(s1 == s2);
        System.out.println(s1 == s3);
    }
}
```

Output:

```text
true
false
```

## String Pool With new Keyword

```java
String s1 = "Java";

String s2 = new String("Java");

System.out.println(s1 == s2);

System.out.println(s1.equals(s2));
```

Output:

```text
false
true
```

## How Many Objects Are Created?

```java
String s = new String("Java");
```

The new expression creates one distinct String object.

If the literal "Java" has not already been resolved and interned, a canonical String may also need to be established.

Therefore, the exact number of newly allocated objects depends on the existing runtime state and implementation.

## intern() Method

### Definition

The intern() method returns the canonical interned representation of a String.

If an equal String is already interned, its reference is returned.

Otherwise, the String is added to the intern pool according to the intern() contract.

## Syntax

```java
String canonical = text.intern();
```

## Example

```java
public class Main {

    public static void main(String[] args) {

        String s1 = new String("Java");

        String s2 = s1.intern();

        String s3 = "Java";

        System.out.println(s1 == s2);
        System.out.println(s2 == s3);
    }
}
```

Output:

```text
false
true
```

## Compile-Time String Concatenation

```java
String s1 = "Java";

String s2 = "Ja" + "va";

System.out.println(s1 == s2);
```

Output:

```text
true
```

The compiler evaluates the constant expression "Ja" + "va" at compile time.

## Runtime String Concatenation

```java
String first = "Ja";

String second = "va";

String s1 = "Java";

String s2 = first + second;

System.out.println(s1 == s2);

System.out.println(s1.equals(s2));
```

Output:

```text
false
true
```

## Concatenation With final Constants

```java
final String first = "Ja";

final String second = "va";

String s1 = "Java";

String s2 = first + second;

System.out.println(s1 == s2);
```

Output:

```text
true
```

The final variables are compile-time constants in this example.

Not every final variable is a compile-time constant.

## Advantages of String Pool

- Reduces duplication of interned Strings.
- Supports canonical references.
- Improves memory efficiency for repeated literals.
- Allows safe sharing because Strings are immutable.

## Important Interview Point

Never use == for normal String content comparison.

Always use equals() or another appropriate content comparison method.

---

# 5. String Immutability

## Definition

Immutability means that the observable state of an object cannot change after its construction.

String is immutable because its character sequence cannot be modified after the String object has been created.

## Example

```java
public class Main {

    public static void main(String[] args) {

        String text = "Java";

        text.concat(" Developer");

        System.out.println(text);
    }
}
```

Output:

```text
Java
```

The concat() method returns a String representing the concatenated content.

It does not modify the original String.

## Correct Approach

```java
String text = "Java";

text = text.concat(" Developer");

System.out.println(text);
```

Output:

```text
Java Developer
```

## Internal Representation

Before concatenation:

```text
text ------> "Java"
```

After reassignment:

```text
              "Java"

text ------> "Java Developer"
```

The original String remains unchanged.

## Why Is String Immutable?

### 1. Security

Strings are commonly used for:

- Database connection URLs
- File paths
- Class names
- Network addresses
- Authentication-related values

Immutable content prevents accidental or unauthorized modification of a shared String object.

However, immutability does not encrypt or hide sensitive information.

### 2. String Constant Pool

Multiple references can safely share the same String object.

If String objects were mutable, changing one reference's object could affect unrelated code.

### 3. Thread Safety

Immutable String contents can be safely shared across multiple threads.

No synchronization is required to protect the character sequence from modification.

### 4. Hashing

String is commonly used as a key in HashMap.

Its stable content ensures that its hash code remains consistent.

### 5. Predictability

Methods cannot unexpectedly modify the original String's contents.

## How Java Maintains String Immutability

- String is declared final.
- Internal character storage is private.
- Public methods do not expose mutable internal storage.
- String operations return results without modifying the original content.
- Mutable constructor inputs are copied when necessary.

## final Reference vs Immutable Object

```java
final StringBuilder builder =
        new StringBuilder("Java");

builder.append(" Developer");
```

This is valid because final prevents reassignment of the reference, not mutation of the referenced object.

## Comparison

| final Reference | Immutable Object |
|---|---|
| Reference cannot be reassigned | Object state cannot change |
| Object may still be mutable | Observable content is fixed |
| final StringBuilder | String |
| Variable-level restriction | Object-level property |

---

# 6. Internal Working of String

## Java 8 Internal Representation

Java 8 commonly used a char array internally.

Simplified representation:

```java
private final char[] value;
```

A Java char represents a UTF-16 code unit.

## Java 9+ Compact Strings

Java 9 introduced Compact Strings in OpenJDK.

Modern implementations commonly use:

```java
private final byte[] value;

private final byte coder;
```

This is an implementation detail, not a required public API representation.

## Coder

The coder indicates the internal representation.

Common representations:

- LATIN1
- UTF16

## LATIN1

Characters representable using ISO-8859-1 can generally be stored using one byte per UTF-16 code unit.

Example:

```java
String text = "Java";
```

## UTF16

Text containing characters outside the Latin-1 range generally requires UTF-16 storage.

Example:

```java
String text = "नमस्कार";
```

## Compact String Benefits

- Reduced memory consumption for Latin-1 text.
- Better memory efficiency.
- Potentially improved cache utilization.

## Java 8 vs Modern Java

| Feature | Java 8 | Java 9+ OpenJDK |
|---|---|---|
| Common internal storage | char[] | byte[] |
| Latin-1 storage | Two bytes per code unit | One byte per code unit |
| Other UTF-16 storage | Two bytes per code unit | Two bytes per code unit |
| Compact Strings | No | Yes |

Actual object size also includes object headers, array headers, alignment and implementation-specific fields.

## Unicode and UTF-16

Java String methods such as length() and charAt() operate on UTF-16 code units.

A Unicode code point may require one or two UTF-16 code units.

```java
String text = "😀";

System.out.println(text.length());

System.out.println(
        text.codePointCount(0, text.length())
);
```

Output:

```text
2
1
```

## Important Unicode Methods

| Method | Purpose |
|---|---|
| length() | Number of UTF-16 code units |
| charAt() | UTF-16 code unit at index |
| codePointAt() | Unicode code point at index |
| codePointBefore() | Code point before index |
| codePointCount() | Number of code points in range |
| codePoints() | Stream of Unicode code points |
| chars() | Stream of UTF-16 code units |

A user-perceived character can contain multiple Unicode code points.

---

# 7. String Comparison

Java provides multiple ways to compare Strings.

## 7.1 == Operator

Compares reference identity.

```java
String s1 = new String("Java");

String s2 = new String("Java");

System.out.println(s1 == s2);
```

Output:

```text
false
```

## 7.2 equals()

Compares String content.

```java
String s1 = new String("Java");

String s2 = new String("Java");

System.out.println(s1.equals(s2));
```

Output:

```text
true
```

## 7.3 equalsIgnoreCase()

Compares String content without case distinctions according to Java's case-insensitive comparison rules.

```java
System.out.println(
        "JAVA".equalsIgnoreCase("java")
);
```

Output:

```text
true
```

It is not a complete locale-sensitive text comparison mechanism.

## 7.4 compareTo()

Compares Strings lexicographically using UTF-16 code unit values.

```java
System.out.println("Apple".compareTo("Banana"));

System.out.println("Java".compareTo("Java"));

System.out.println("Zebra".compareTo("Apple"));
```

Output:

```text
-1
0
25
```

## Return Values

- Negative: First String precedes the second.
- Zero: Strings are equal.
- Positive: First String follows the second.

Do not assume compareTo() returns only -1, 0 or 1.

## 7.5 compareToIgnoreCase()

Performs lexicographic comparison while ignoring case according to Java's rules.

```java
System.out.println(
        "JAVA".compareToIgnoreCase("java")
);
```

Output:

```text
0
```

## 7.6 contentEquals()

Compares String content with a CharSequence or StringBuffer.

```java
String text = "Java";

StringBuilder builder = new StringBuilder("Java");

System.out.println(text.contentEquals(builder));
```

Output:

```text
true
```

## 7.7 Objects.equals()

Provides null-safe equality comparison.

```java
import java.util.Objects;

String s1 = null;

String s2 = "Java";

System.out.println(Objects.equals(s1, s2));
```

Output:

```text
false
```

## Comparison Table

| Method | Purpose | Case Sensitive |
|---|---|---|
| == | Reference identity | Not applicable |
| equals() | Content equality | Yes |
| equalsIgnoreCase() | Content equality | No |
| compareTo() | Lexicographic ordering | Yes |
| compareToIgnoreCase() | Lexicographic ordering | No |
| contentEquals() | CharSequence content comparison | Yes |
| Objects.equals() | Null-safe equality | Depends on equals() |

---

# 8. Important String Class Methods

## 8.1 length()

Returns the number of UTF-16 code units.

```java
String text = "Java";

System.out.println(text.length());
```

Output:

```text
4
```

## 8.2 charAt()

Returns the UTF-16 code unit at a specified index.

```java
System.out.println("Java".charAt(2));
```

Output:

```text
v
```

Invalid indexes cause IndexOutOfBoundsException.

## 8.3 substring(int beginIndex)

Returns a String containing the portion from the specified index to the end.

```java
System.out.println("Java Developer".substring(5));
```

Output:

```text
Developer
```

## 8.4 substring(int beginIndex, int endIndex)

Returns a portion of the String.

The beginning index is inclusive.

The ending index is exclusive.

```java
System.out.println("Java Developer".substring(0, 4));
```

Output:

```text
Java
```

## 8.5 subSequence()

Returns a CharSequence representing the specified range.

```java
CharSequence result = "Java Developer".subSequence(0, 4);

System.out.println(result);
```

Output:

```text
Java
```

## 8.6 concat()

Concatenates two Strings.

```java
System.out.println("Java".concat(" Developer"));
```

Output:

```text
Java Developer
```

## 8.7 contains()

Checks whether the specified character sequence exists.

```java
System.out.println(
        "Java Developer".contains("Java")
);
```

Output:

```text
true
```

## 8.8 startsWith()

Checks whether a String starts with a specified prefix.

```java
System.out.println(
        "Spring Boot".startsWith("Spring")
);
```

Output:

```text
true
```

An overload also accepts a starting offset.

## 8.9 endsWith()

Checks whether a String ends with a specified suffix.

```java
System.out.println(
        "Resume.pdf".endsWith(".pdf")
);
```

Output:

```text
true
```

## 8.10 indexOf()

Returns the first matching index.

Returns -1 when no match exists.

```java
System.out.println("Java".indexOf('a'));
```

Output:

```text
1
```

## 8.11 lastIndexOf()

Returns the last matching index.

```java
System.out.println("Java".lastIndexOf('a'));
```

Output:

```text
3
```

## 8.12 toUpperCase()

Converts text to uppercase.

```java
import java.util.Locale;

String text = "java";

System.out.println(
        text.toUpperCase(Locale.ROOT)
);
```

Output:

```text
JAVA
```

## 8.13 toLowerCase()

Converts text to lowercase.

```java
System.out.println(
        "JAVA".toLowerCase(java.util.Locale.ROOT)
);
```

Output:

```text
java
```

Locale.ROOT is useful for locale-independent identifiers and technical text.

## 8.14 trim()

Removes leading and trailing characters whose values are at most U+0020.

```java
System.out.println("   Java   ".trim());
```

Output:

```text
Java
```

## 8.15 strip()

Introduced in Java 11.

Removes leading and trailing whitespace according to Character.isWhitespace().

```java
System.out.println("   Java   ".strip());
```

Output:

```text
Java
```

## 8.16 stripLeading()

Removes leading whitespace.

```java
String result = "   Java   ".stripLeading();
```

## 8.17 stripTrailing()

Removes trailing whitespace.

```java
String result = "   Java   ".stripTrailing();
```

## 8.18 isEmpty()

Returns true when the String length is zero.

```java
System.out.println("".isEmpty());

System.out.println(" ".isEmpty());
```

Output:

```text
true
false
```

## 8.19 isBlank()

Introduced in Java 11.

Returns true when a String is empty or contains only whitespace as defined by Character.isWhitespace().

```java
System.out.println("".isBlank());

System.out.println("   ".isBlank());

System.out.println("Java".isBlank());
```

Output:

```text
true
true
false
```

## 8.20 replace()

Replaces matching characters or literal character sequences.

```java
String text = "Java Java";

System.out.println(
        text.replace("Java", "Python")
);
```

Output:

```text
Python Python
```

## 8.21 replaceAll()

Replaces every substring matching a regular expression.

```java
String text = "Java123Spring456";

System.out.println(
        text.replaceAll("\\d", "")
);
```

Output:

```text
JavaSpring
```

## 8.22 replaceFirst()

Replaces the first substring matching a regular expression.

```java
System.out.println(
        "Java Java".replaceFirst("Java", "Python")
);
```

Output:

```text
Python Java
```

## 8.23 split()

Splits a String using a regular expression.

```java
String text = "Java,Spring,React";

String[] skills = text.split(",");

for (String skill : skills) {

    System.out.println(skill);
}
```

Output:

```text
Java
Spring
React
```

## split() With Limit

```java
String text = "A,B,C";

String[] result = text.split(",", 2);
```

Result:

```text
[A, B,C]
```

A negative limit preserves trailing empty elements.

```java
String[] result = "A,B,".split(",", -1);
```

Result:

```text
[A, B, ]
```

## 8.24 matches()

Checks whether the entire String matches a regular expression.

```java
System.out.println(
        "12345".matches("\\d+")
);
```

Output:

```text
true
```

## 8.25 toCharArray()

Returns a new character array containing the String's UTF-16 code units.

```java
char[] characters = "Java".toCharArray();

for (char character : characters) {

    System.out.println(character);
}
```

## 8.26 getBytes()

Encodes the String into a byte array.

```java
import java.nio.charset.StandardCharsets;

byte[] bytes =
        "Java".getBytes(StandardCharsets.UTF_8);
```

## 8.27 getChars()

Copies a range of String characters into an existing character array.

```java
String text = "Java";

char[] destination = new char[4];

text.getChars(0, 4, destination, 0);
```

## 8.28 valueOf()

Converts supported values into Strings.

```java
String a = String.valueOf(100);

String b = String.valueOf(10.5);

String c = String.valueOf(true);
```

## 8.29 copyValueOf()

Creates a String from a character array.

```java
char[] data = {'J', 'a', 'v', 'a'};

String text = String.copyValueOf(data);
```

## 8.30 join()

Joins character sequences using a delimiter.

```java
String text = String.join(
        "-",
        "Java",
        "Spring",
        "React"
);

System.out.println(text);
```

Output:

```text
Java-Spring-React
```

## 8.31 repeat()

Introduced in Java 11.

Repeats a String a specified number of times.

```java
System.out.println("Java ".repeat(3));
```

Output:

```text
Java Java Java
```

## 8.32 lines()

Introduced in Java 11.

Returns a Stream of lines separated by supported line terminators.

```java
String text = "Java\nSpring\nReact";

text.lines().forEach(System.out::println);
```

## 8.33 chars()

Returns an IntStream of UTF-16 code units.

```java
"Java".chars().forEach(System.out::println);
```

Output:

```text
74
97
118
97
```

## 8.34 codePoints()

Returns an IntStream of Unicode code points.

```java
"Java".codePoints().forEach(System.out::println);
```

## 8.35 hashCode()

Returns the String hash code.

The hash code is defined using the following formula:

```text
s[0] * 31^(n-1)
+ s[1] * 31^(n-2)
+ ...
+ s[n-1]
```

Calculations use Java int arithmetic.

Equivalent implementation:

```java
int hash = 0;

for (int i = 0; i < text.length(); i++) {

    hash = 31 * hash + text.charAt(i);
}
```

## 8.36 intern()

Returns the canonical interned String.

```java
String text = new String("Java");

String canonical = text.intern();
```

## 8.37 format()

Creates a formatted String.

```java
String result = String.format(
        java.util.Locale.ROOT,
        "Name: %s, Salary: %.2f",
        "Nilesh",
        25000.0
);
```

## 8.38 formatted()

Introduced in Java 15.

```java
String result =
        "Name: %s, Age: %d".formatted("Nilesh", 23);
```

## 8.39 regionMatches()

Compares specified regions of two Strings.

```java
boolean result = "Java Developer".regionMatches(
        0,
        "Java Backend",
        0,
        4
);

System.out.println(result);
```

Output:

```text
true
```

## 8.40 transform()

Introduced in Java 12.

Applies a function to a String and returns its result.

```java
int length = "Java".transform(String::length);
```

## 8.41 indent()

Introduced in Java 12.

Adjusts the indentation of lines and normalizes line terminators.

```java
String text = "Java\nSpring";

System.out.print(text.indent(4));
```

## 8.42 stripIndent()

Introduced in Java 15.

Removes incidental indentation from multiline text.

```java
String text = "    Java\n    Spring";

System.out.println(text.stripIndent());
```

## 8.43 translateEscapes()

Introduced in Java 15.

Translates supported Java escape sequences in String content.

```java
String text = "Java\\nSpring";

System.out.println(text.translateEscapes());
```

Output:

```text
Java
Spring
```

## 8.44 isEmpty() vs isBlank() vs null

| Value | isEmpty() | isBlank() |
|---|---|---|
| "" | true | true |
| " " | false | true |
| "Java" | false | false |
| null | Exception | Exception |

## Null-Safe Validation

```java
if (text == null || text.isBlank()) {

    throw new IllegalArgumentException(
            "Text is required"
    );
}
```

---

# 9. Complete String Methods Program

```java
import java.util.Arrays;
import java.util.Locale;
import java.nio.charset.StandardCharsets;

public class String_Method {

    public static void main(String[] args) {

        String text = "Java Developer";

        String another = "java developer";

        System.out.println("Original: " + text);

        System.out.println("Length: " + text.length());

        System.out.println("Character: " + text.charAt(2));

        System.out.println("Substring: " + text.substring(5));

        System.out.println("Range: " + text.substring(0, 4));

        System.out.println("Subsequence: " + text.subSequence(0, 4));

        System.out.println("Concat: " + text.concat(" Fresher"));

        System.out.println("Equals: " + text.equals(another));

        System.out.println("Ignore case: "
                + text.equalsIgnoreCase(another));

        System.out.println("Compare: "
                + text.compareTo(another));

        System.out.println("Compare ignore case: "
                + text.compareToIgnoreCase(another));

        System.out.println("Contains: "
                + text.contains("Java"));

        System.out.println("Starts with: "
                + text.startsWith("Java"));

        System.out.println("Ends with: "
                + text.endsWith("Developer"));

        System.out.println("Index: "
                + text.indexOf('a'));

        System.out.println("Last index: "
                + text.lastIndexOf('a'));

        System.out.println("Uppercase: "
                + text.toUpperCase(Locale.ROOT));

        System.out.println("Lowercase: "
                + text.toLowerCase(Locale.ROOT));

        System.out.println("Trim: "
                + " Java ".trim());

        System.out.println("Strip: "
                + " Java ".strip());

        System.out.println("Strip leading: "
                + " Java ".stripLeading());

        System.out.println("Strip trailing: "
                + " Java ".stripTrailing());

        System.out.println("Empty: "
                + "".isEmpty());

        System.out.println("Blank: "
                + " ".isBlank());

        System.out.println("Replace: "
                + text.replace("Java", "Python"));

        System.out.println("Replace all: "
                + "Java123".replaceAll("\\d", ""));

        System.out.println("Replace first: "
                + "Java Java".replaceFirst("Java", "Python"));

        System.out.println("Split: "
                + Arrays.toString(text.split(" ")));

        System.out.println("Matches: "
                + "12345".matches("\\d+"));

        System.out.println("Character array: "
                + Arrays.toString(text.toCharArray()));

        System.out.println("Bytes: "
                + Arrays.toString(
                        text.getBytes(StandardCharsets.UTF_8)
                ));

        System.out.println("Value of: "
                + String.valueOf(100));

        System.out.println("Join: "
                + String.join(", ", "Java", "SQL", "React"));

        System.out.println("Repeat: "
                + "Java ".repeat(3));

        System.out.println("Hash code: "
                + text.hashCode());

        System.out.println("Intern: "
                + text.intern());

        System.out.println("Formatted: "
                + "Name: %s".formatted("Nilesh"));

        System.out.println("Transform: "
                + text.transform(String::length));

        System.out.println("Content equals: "
                + text.contentEquals(
                        new StringBuilder(text)
                ));

        System.out.println("Lines:");

        "Java\nSpring\nReact"
                .lines()
                .forEach(System.out::println);
    }
}
```

---

# 10. StringBuilder

## Definition

StringBuilder is a mutable sequence of characters used to construct and modify text efficiently.

It belongs to the java.lang package.

Unlike String, StringBuilder allows modifications to its existing character sequence.

StringBuilder does not provide synchronization for concurrent modification.

## Syntax

```java
StringBuilder builder = new StringBuilder();
```

## Constructors

```java
StringBuilder b1 = new StringBuilder();

StringBuilder b2 = new StringBuilder(50);

StringBuilder b3 = new StringBuilder("Java");

StringBuilder b4 =
        new StringBuilder((CharSequence) "Spring");
```

## Default Capacity

The default initial capacity is 16 characters.

```java
StringBuilder builder = new StringBuilder();

System.out.println(builder.capacity());
```

Output:

```text
16
```

## Capacity With String Constructor

```java
StringBuilder builder = new StringBuilder("Java");

System.out.println(builder.capacity());
```

Output:

```text
20
```

The initial capacity is the String length plus 16.

## Internal Working

StringBuilder uses expandable internal storage.

Conceptually:

```text
StringBuilder
     |
     +-- Internal storage
     +-- Current length
     +-- Capacity
```

When additional space is required, a larger internal storage area may be allocated and existing contents copied.

## Capacity Growth

A commonly used growth rule is:

```text
New capacity = Old capacity * 2 + 2
```

The implementation also considers the required minimum capacity and maximum supported size.

## length() vs capacity()

| length() | capacity() |
|---|---|
| Current character count | Available character capacity |
| Changes with content | Changes when storage expands |
| Actual logical size | Storage allocation limit before growth |

## Important StringBuilder Methods

| Method | Definition |
|---|---|
| append() | Adds content at the end |
| insert() | Inserts content at a specified position |
| replace() | Replaces a range of characters |
| delete() | Removes a range |
| deleteCharAt() | Removes a character |
| reverse() | Reverses the sequence |
| length() | Returns current length |
| capacity() | Returns current capacity |
| ensureCapacity() | Ensures minimum capacity |
| trimToSize() | Attempts to reduce unused capacity |
| charAt() | Retrieves a character |
| setCharAt() | Updates a character |
| setLength() | Changes logical length |
| substring() | Returns a String from a range |
| subSequence() | Returns a CharSequence from a range |
| indexOf() | Returns first matching index |
| lastIndexOf() | Returns last matching index |
| getChars() | Copies characters into an array |
| codePointAt() | Returns Unicode code point |
| appendCodePoint() | Appends a Unicode code point |
| compareTo() | Compares builders lexicographically |
| toString() | Returns a String representation |
| repeat() | Appends repeated content, Java 21+ |

## append()

```java
StringBuilder builder = new StringBuilder("Java");

builder.append(" Developer");

System.out.println(builder);
```

Output:

```text
Java Developer
```

## insert()

```java
StringBuilder builder = new StringBuilder("Java");

builder.insert(0, "Core ");

System.out.println(builder);
```

Output:

```text
Core Java
```

## replace()

```java
StringBuilder builder = new StringBuilder("Java");

builder.replace(0, 4, "Python");

System.out.println(builder);
```

Output:

```text
Python
```

## delete()

```java
StringBuilder builder =
        new StringBuilder("Java Developer");

builder.delete(4, builder.length());

System.out.println(builder);
```

Output:

```text
Java
```

## deleteCharAt()

```java
StringBuilder builder = new StringBuilder("Java");

builder.deleteCharAt(0);

System.out.println(builder);
```

Output:

```text
ava
```

## reverse()

```java
StringBuilder builder = new StringBuilder("Java");

builder.reverse();

System.out.println(builder);
```

Output:

```text
avaJ
```

## setCharAt()

```java
StringBuilder builder = new StringBuilder("Java");

builder.setCharAt(0, 'L');

System.out.println(builder);
```

Output:

```text
Lava
```

## setLength()

```java
StringBuilder builder =
        new StringBuilder("Java Developer");

builder.setLength(4);

System.out.println(builder);
```

Output:

```text
Java
```

Increasing the length adds null characters, U+0000.

## ensureCapacity()

```java
StringBuilder builder = new StringBuilder();

builder.ensureCapacity(100);
```

Ensures the capacity is at least the specified minimum when possible.

## trimToSize()

```java
builder.trimToSize();
```

Attempts to reduce storage used for the character sequence.

## Java 21 repeat()

```java
StringBuilder builder = new StringBuilder();

builder.repeat("Java ", 3);

System.out.println(builder);
```

Output:

```text
Java Java Java
```

## Method Chaining

```java
String result = new StringBuilder()
        .append("Java")
        .append(" ")
        .append("Developer")
        .toString();
```

## StringBuilder Complete Program

```java
public class StringBuilder_Method {

    public static void main(String[] args) {

        StringBuilder builder =
                new StringBuilder("Java");

        System.out.println("Original: " + builder);

        builder.append(" Developer");

        System.out.println("Append: " + builder);

        builder.insert(0, "Core ");

        System.out.println("Insert: " + builder);

        builder.replace(0, 4, "Advanced");

        System.out.println("Replace: " + builder);

        builder.delete(0, 9);

        System.out.println("Delete: " + builder);

        builder.deleteCharAt(0);

        System.out.println("Delete character: " + builder);

        builder.reverse();

        System.out.println("Reverse: " + builder);

        builder.reverse();

        builder.setCharAt(0, 'J');

        System.out.println("Set character: " + builder);

        System.out.println("Character: "
                + builder.charAt(0));

        System.out.println("Length: "
                + builder.length());

        System.out.println("Capacity: "
                + builder.capacity());

        builder.ensureCapacity(100);

        System.out.println("New capacity: "
                + builder.capacity());

        builder.trimToSize();

        System.out.println("Trimmed capacity: "
                + builder.capacity());

        System.out.println("Substring: "
                + builder.substring(0, 4));

        System.out.println("Subsequence: "
                + builder.subSequence(0, 4));

        System.out.println("Index: "
                + builder.indexOf("Java"));

        System.out.println("Last index: "
                + builder.lastIndexOf("a"));

        builder.setLength(4);

        System.out.println("Set length: " + builder);

        builder.appendCodePoint(33);

        System.out.println("Append code point: " + builder);

        builder.repeat("!", 3);

        System.out.println("Repeat: " + builder);

        String result = builder.toString();

        System.out.println("Final String: " + result);
    }
}
```

---

# 11. StringBuffer

## Definition

StringBuffer is a mutable sequence of characters that provides synchronization for its operations.

It is useful when a mutable text buffer must be shared across multiple threads.

## Syntax

```java
StringBuffer buffer = new StringBuffer();
```

## Constructors

```java
StringBuffer b1 = new StringBuffer();

StringBuffer b2 = new StringBuffer(50);

StringBuffer b3 = new StringBuffer("Java");
```

## Default Capacity

16 characters.

## Internal Working

StringBuffer maintains expandable internal storage similar to StringBuilder.

Its operations provide synchronization as specified by the API.

Synchronization helps prevent simultaneous operations from corrupting the buffer.

However, multiple separate operations do not automatically become one atomic transaction.

## Example

```java
StringBuffer buffer = new StringBuffer("Java");

buffer.append(" Developer");

buffer.reverse();

System.out.println(buffer);
```

## Important Methods

| Method | Purpose |
|---|---|
| append() | Adds content |
| insert() | Inserts content |
| delete() | Removes a range |
| deleteCharAt() | Removes a character |
| replace() | Replaces a range |
| reverse() | Reverses content |
| length() | Returns current length |
| capacity() | Returns capacity |
| ensureCapacity() | Ensures minimum capacity |
| trimToSize() | Attempts to reduce unused capacity |
| setCharAt() | Changes character |
| charAt() | Retrieves character |
| setLength() | Changes length |
| substring() | Extracts a String |
| subSequence() | Extracts a character sequence |
| indexOf() | Searches first occurrence |
| lastIndexOf() | Searches last occurrence |
| appendCodePoint() | Appends Unicode code point |
| repeat() | Appends repeated content, Java 21+ |
| toString() | Converts to String |

## Complete StringBuffer Program

```java
public class StringBuffer_Method {

    public static void main(String[] args) {

        StringBuffer buffer =
                new StringBuffer("Java");

        System.out.println("Original: " + buffer);

        buffer.append(" Developer");

        System.out.println("Append: " + buffer);

        buffer.insert(0, "Core ");

        System.out.println("Insert: " + buffer);

        buffer.replace(0, 4, "Advanced");

        System.out.println("Replace: " + buffer);

        buffer.delete(0, 9);

        System.out.println("Delete: " + buffer);

        buffer.deleteCharAt(0);

        System.out.println("Delete character: " + buffer);

        buffer.reverse();

        System.out.println("Reverse: " + buffer);

        buffer.reverse();

        buffer.setCharAt(0, 'J');

        System.out.println("Set character: " + buffer);

        System.out.println("Character: "
                + buffer.charAt(0));

        System.out.println("Length: "
                + buffer.length());

        System.out.println("Capacity: "
                + buffer.capacity());

        buffer.ensureCapacity(100);

        System.out.println("New capacity: "
                + buffer.capacity());

        buffer.trimToSize();

        System.out.println("Substring: "
                + buffer.substring(0, 4));

        System.out.println("Subsequence: "
                + buffer.subSequence(0, 4));

        System.out.println("Index: "
                + buffer.indexOf("Java"));

        System.out.println("Last index: "
                + buffer.lastIndexOf("a"));

        buffer.setLength(4);

        buffer.repeat("!", 3);

        System.out.println("Final: " + buffer.toString());
    }
}
```

## Multithreading Example

```java
public class Main {

    public static void main(String[] args)
            throws InterruptedException {

        StringBuffer buffer = new StringBuffer();

        Runnable task = () -> {

            for (int i = 0; i < 1000; i++) {

                buffer.append("A");
            }
        };

        Thread t1 = new Thread(task);

        Thread t2 = new Thread(task);

        t1.start();

        t2.start();

        t1.join();

        t2.join();

        System.out.println(buffer.length());
    }
}
```

Output:

```text
2000
```

---

# 12. String vs StringBuilder vs StringBuffer

| Feature | String | StringBuilder | StringBuffer |
|---|---|---|---|
| Mutability | Immutable | Mutable | Mutable |
| Synchronization | Not needed for content | No | Yes |
| Repeated modification | Often inefficient | Usually efficient | Usually efficient |
| Thread sharing | Safe immutable content | Requires coordination | Synchronized operations |
| String pool | Supports interning | No | No |
| equals() | Content equality | Identity equality | Identity equality |
| Default capacity | Not applicable | 16 | 16 |
| Introduced | Java 1.0 | Java 5 | Java 1.0 |
| Package | java.lang | java.lang | java.lang |
| Best use | Fixed text | Local text construction | Shared mutable buffer |

## Performance Example

```java
String result = "";

for (int i = 0; i < 10000; i++) {

    result += i;
}
```

Repeated concatenation may repeatedly copy growing text.

Better approach:

```java
StringBuilder builder = new StringBuilder();

for (int i = 0; i < 10000; i++) {

    builder.append(i);
}

String result = builder.toString();
```

## String Concatenation Internal Working

Before Java 9, javac commonly translated nonconstant concatenation into StringBuilder-based bytecode.

Java 9 introduced invokedynamic-based String concatenation using StringConcatFactory.

Therefore, modern Java does not necessarily translate every + operation into an explicit StringBuilder.

For repeated concatenation inside loops, StringBuilder is generally the appropriate choice.

---

# 13. StringTokenizer

## Definition

StringTokenizer is a legacy utility class used to divide a String into tokens based on delimiter characters.

Package:

```java
java.util.StringTokenizer
```

## Example

```java
import java.util.StringTokenizer;

public class Main {

    public static void main(String[] args) {

        StringTokenizer tokenizer =
                new StringTokenizer("Java Spring React");

        while (tokenizer.hasMoreTokens()) {

            System.out.println(tokenizer.nextToken());
        }
    }
}
```

Output:

```text
Java
Spring
React
```

## Important Methods

| Method | Purpose |
|---|---|
| hasMoreTokens() | Checks for remaining tokens |
| nextToken() | Returns next token |
| nextToken(String) | Changes delimiters and returns token |
| countTokens() | Counts remaining tokens |
| hasMoreElements() | Enumeration-compatible check |
| nextElement() | Enumeration-compatible retrieval |

## Custom Delimiter

```java
StringTokenizer tokenizer =
        new StringTokenizer("Java,Spring,React", ",");
```

## StringTokenizer vs split()

| StringTokenizer | split() |
|---|---|
| Legacy class | String method |
| Delimiter characters | Regular expression |
| Returns tokens incrementally | Returns String array |
| Usually skips empty tokens | Can preserve empty tokens |
| Limited pattern support | Supports regex |

For new applications, split(), Pattern or other appropriate parsing APIs are generally preferred.

---

# 14. StringJoiner

## Definition

StringJoiner constructs a sequence of Strings separated by a delimiter and optionally surrounded by a prefix and suffix.

Introduced in Java 8.

## Example

```java
import java.util.StringJoiner;

public class Main {

    public static void main(String[] args) {

        StringJoiner joiner =
                new StringJoiner(", ", "[", "]");

        joiner.add("Java");

        joiner.add("Spring Boot");

        joiner.add("React");

        System.out.println(joiner);
    }
}
```

Output:

```text
[Java, Spring Boot, React]
```

## Important Methods

| Method | Purpose |
|---|---|
| add() | Adds an element |
| merge() | Merges another joiner |
| length() | Returns resulting String length |
| setEmptyValue() | Sets representation for empty joiner |
| toString() | Returns joined String |

## Collectors.joining()

```java
import java.util.List;
import java.util.stream.Collectors;

String result = List.of("Java", "SQL", "React")
        .stream()
        .collect(Collectors.joining(", "));
```

---

# 15. Regular Expressions

## Definition

A regular expression, commonly called regex, is a pattern used to search, validate, split or replace text.

Java provides regex support through:

```java
java.util.regex.Pattern

java.util.regex.Matcher
```

## Important Regex Symbols

| Symbol | Meaning |
|---|---|
| . | Any character except line terminators by default |
| \\d | Digit |
| \\D | Non-digit |
| \\w | Word character |
| \\W | Non-word character |
| \\s | Whitespace |
| \\S | Non-whitespace |
| * | Zero or more repetitions |
| + | One or more repetitions |
| ? | Zero or one repetition |
| {n} | Exactly n repetitions |
| {n,m} | Between n and m repetitions |
| ^ | Beginning anchor |
| $ | Ending anchor |
| [abc] | One character from the set |
| [^abc] | Character outside the set |
| [a-z] | Lowercase ASCII range |
| [A-Z] | Uppercase ASCII range |
| [0-9] | ASCII digit range |
| () | Capturing group |
| (?:) | Noncapturing group |
| \\b | Word boundary |

Java String literals require escaping backslashes.

Example:

Regex pattern:

```text
\d+
```

Java String:

```java
"\\d+"
```

## Pattern Class

Represents a compiled regular expression.

```java
Pattern pattern = Pattern.compile("\\d+");
```

## Matcher Class

Performs matching operations against input text.

```java
Matcher matcher = pattern.matcher("Java123");
```

## Important Matcher Methods

| Method | Purpose |
|---|---|
| matches() | Matches entire input |
| find() | Finds next matching subsequence |
| lookingAt() | Matches from beginning |
| group() | Returns matched text |
| group(int) | Returns specified capturing group |
| start() | Returns match start index |
| end() | Returns exclusive end index |
| replaceAll() | Replaces all matches |
| replaceFirst() | Replaces first match |
| reset() | Resets matcher state |

## Complete Regex Example

```java
import java.util.regex.Pattern;
import java.util.regex.Matcher;

public class Main {

    public static void main(String[] args) {

        Pattern pattern = Pattern.compile("\\d+");

        Matcher matcher =
                pattern.matcher("Java123Spring456");

        while (matcher.find()) {

            System.out.println(matcher.group());

            System.out.println("Start: " + matcher.start());

            System.out.println("End: " + matcher.end());
        }
    }
}
```

## Mobile Number Validation

Example for a basic 10-digit Indian mobile-number format:

```java
String mobile = "9876543210";

boolean valid = mobile.matches("[6-9][0-9]{9}");
```

This checks format only, not whether the number exists.

## Basic Email Validation

```java
String email = "user@example.com";

boolean valid = email.matches(
        "^[^\\s@]+@[^\\s@]+\\.[^\\s@]+$"
);
```

This is a simplified format check, not a complete email specification validator.

## Password Format Validation

```java
String password = "Java@123";

boolean valid = password.matches(
        "^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)"
        + "(?=.*[^a-zA-Z0-9\\s])\\S{8,}$"
);
```

Production password policies should also support sufficiently long passwords and reject compromised passwords where appropriate.

Never store plaintext passwords.

## Escaping Literal Regex Characters

```java
String[] parts = "Java.Spring.React".split("\\.");
```

Alternatively:

```java
String[] parts = "Java.Spring.React"
        .split(Pattern.quote("."));
```

---

# 16. String Formatting

## Definition

String formatting creates text by inserting values into a predefined format.

## Common Format Specifiers

| Specifier | Purpose |
|---|---|
| %s | String representation |
| %d | Decimal integer |
| %f | Floating-point number |
| %.2f | Floating-point with two decimal places |
| %c | Character |
| %b | Boolean representation |
| %x | Hexadecimal integer |
| %n | Platform-specific line separator |
| %% | Literal percent sign |

## Example

```java
String result = String.format(
        java.util.Locale.ROOT,
        "Name: %s, Salary: %.2f",
        "Nilesh",
        25000.0
);

System.out.println(result);
```

Output:

```text
Name: Nilesh, Salary: 25000.00
```

## Padding

```java
System.out.printf("%05d%n", 25);
```

Output:

```text
00025
```

## Alignment

```java
System.out.printf("%-15s %10d%n", "Java", 100);
```

---

# 17. Text Blocks

## Definition

Text blocks are multiline String literals that improve readability when representing multiline text.

Text blocks became a standard Java feature in Java 15.

## JSON Example

```java
String json = """
        {
            "name": "Nilesh",
            "role": "Developer"
        }
        """;

System.out.println(json);
```

## SQL Example

```java
String sql = """
        SELECT id, name, salary
        FROM employees
        WHERE department_id = ?
        ORDER BY salary DESC
        """;
```

## Advantages

- Easier multiline String creation.
- Reduced escaping.
- Improved JSON readability.
- Improved SQL readability.
- Useful for HTML and test data.

Always use parameterized SQL queries for external input.

---

# PART 2: ARRAYS IN JAVA

---

# 18. Introduction to Arrays

## Definition

An array is a fixed-length object that stores multiple values of the same declared component type.

Array elements are accessed using zero-based indexes.

Arrays can store primitive values or object references.

## Example

```java
int[] numbers = {10, 20, 30, 40, 50};
```

## Array Representation

```text
Index:     0    1    2    3    4

Value:    10   20   30   40   50
```

## Characteristics

- Fixed length after creation.
- Zero-based indexing.
- Stores elements of a declared component type.
- Supports primitive and reference types.
- Provides constant-time indexed access.
- Arrays are objects.
- Supports multidimensional structures.
- Elements receive default values.
- Array length is available through the length field.

## Advantages

- Fast indexed access.
- Simple data representation.
- Efficient primitive storage.
- Useful for sorting and searching.
- Useful for matrices and algorithms.

## Disadvantages

- Fixed length.
- Insertion in the middle requires shifting.
- Deletion usually requires shifting or a new array.
- No built-in dynamic resizing.
- Reference array covariance can cause runtime type errors.

---

# 19. Array Declaration and Initialization

## Declaration

```java
int[] numbers;

String[] names;

double[] salaries;
```

Alternative syntax:

```java
int numbers[];
```

Preferred Java style:

```java
int[] numbers;
```

## Allocation

```java
numbers = new int[5];
```

## Declaration With Allocation

```java
int[] numbers = new int[5];
```

## Initialization

```java
numbers[0] = 10;

numbers[1] = 20;

numbers[2] = 30;
```

## Array Literal

```java
int[] numbers = {10, 20, 30, 40, 50};
```

## Anonymous Array

```java
int[] numbers = new int[]{10, 20, 30};
```

## Passing Anonymous Array

```java
display(new int[]{10, 20, 30});
```

## Array Length

```java
System.out.println(numbers.length);
```

Important:

Array uses length, not length().

String uses length().

Collections generally use size().

## Default Values

| Component Type | Default Value |
|---|---|
| byte | 0 |
| short | 0 |
| int | 0 |
| long | 0L |
| float | 0.0f |
| double | 0.0d |
| char | U+0000 |
| boolean | false |
| Reference type | null |

## Example

```java
import java.util.Arrays;

public class Main {

    public static void main(String[] args) {

        int[] numbers = new int[5];

        String[] names = new String[3];

        System.out.println(Arrays.toString(numbers));

        System.out.println(Arrays.toString(names));
    }
}
```

Output:

```text
[0, 0, 0, 0, 0]
[null, null, null]
```

---

# 20. Array Memory Management

## Internal Working

When an array is created:

1. The array length is evaluated.
2. Negative lengths cause NegativeArraySizeException.
3. Memory is allocated for the array object.
4. Array elements receive default values.
5. The array reference is returned.
6. Explicit initialization values are assigned when applicable.

## Primitive Array

```java
int[] numbers = {10, 20, 30};
```

Conceptually:

```text
Method Frame              Heap

numbers ----------------> int[] Object
                           length = 3

                           [10][20][30]
```

## Reference Array

```java
String[] names = {"Java", "Spring", "React"};
```

```text
names --------> String[] Object
                  |
                  +-- [0] ---> "Java"
                  |
                  +-- [1] ---> "Spring"
                  |
                  +-- [2] ---> "React"
```

The array stores references, not the complete String objects inline.

## Indexed Access

Array access is O(1).

Conceptually, an implementation can calculate an element location using:

```text
Base location + index * element storage size
```

The JVM specification does not require a particular physical object layout.

## Array Bounds Checking

```java
int[] numbers = new int[3];

System.out.println(numbers[3]);
```

Result:

```text
ArrayIndexOutOfBoundsException
```

Valid indexes:

```text
0 to length - 1
```

## Negative Array Size

```java
int[] numbers = new int[-5];
```

Result:

```text
NegativeArraySizeException
```

## Zero-Length Array

```java
int[] numbers = new int[0];
```

This is valid.

## Array Reference Assignment

```java
int[] a = {10, 20, 30};

int[] b = a;

b[0] = 100;

System.out.println(a[0]);
```

Output:

```text
100
```

Both references point to the same array.

---

# 21. Types of Arrays

## 21.1 One-Dimensional Array

Stores elements using a single index.

```java
int[] numbers = {10, 20, 30};
```

## 21.2 Two-Dimensional Array

An array whose elements are references to arrays.

```java
int[][] matrix = {

        {1, 2, 3},

        {4, 5, 6}
};
```

## 21.3 Multidimensional Array

An array containing arrays across multiple dimensions.

```java
int[][][] data = new int[2][3][4];
```

## 21.4 Jagged Array

An array of arrays in which rows may have different lengths.

```java
int[][] data = {

        {1, 2},

        {3, 4, 5},

        {6}
};
```

## 21.5 Object Array

Stores references to objects.

```java
Employee[] employees = new Employee[5];
```

The array initially contains null references.

It does not automatically create five Employee objects.

---

# 22. Array Traversal

## Using for Loop

```java
int[] numbers = {10, 20, 30};

for (int i = 0; i < numbers.length; i++) {

    System.out.println(numbers[i]);
}
```

## Using Enhanced for Loop

```java
for (int number : numbers) {

    System.out.println(number);
}
```

## Using while Loop

```java
int i = 0;

while (i < numbers.length) {

    System.out.println(numbers[i]);

    i++;
}
```

## Using Stream API

```java
java.util.Arrays.stream(numbers)
        .forEach(System.out::println);
```

## Important Interview Point

Changing an enhanced for-loop variable does not replace the corresponding array element.

```java
for (int number : numbers) {

    number = number * 2;
}
```

To update array elements:

```java
for (int i = 0; i < numbers.length; i++) {

    numbers[i] *= 2;
}
```

---

# 23. Multidimensional Arrays

## Definition

A multidimensional array is an array whose component type is itself an array type.

## Two-Dimensional Array

```java
int[][] matrix = new int[2][3];
```

Representation:

```text
       Column 0  Column 1  Column 2

Row 0      0         0         0

Row 1      0         0         0
```

## Initialization

```java
int[][] matrix = {

        {10, 20, 30},

        {40, 50, 60}
};
```

## Traversal

```java
for (int i = 0; i < matrix.length; i++) {

    for (int j = 0; j < matrix[i].length; j++) {

        System.out.print(matrix[i][j] + " ");
    }

    System.out.println();
}
```

## Enhanced for Loop

```java
for (int[] row : matrix) {

    for (int value : row) {

        System.out.print(value + " ");
    }

    System.out.println();
}
```

## Internal Working

```text
matrix ---> Outer Array
                |
                +-- Row 0 ---> [10, 20, 30]
                |
                +-- Row 1 ---> [40, 50, 60]
```

Java multidimensional arrays are arrays of arrays.

Rows are separate array objects and do not need to have equal lengths.

---

# 24. Jagged Arrays

## Definition

A jagged array is a multidimensional array whose inner arrays can have different lengths.

## Example

```java
public class Main {

    public static void main(String[] args) {

        int[][] data = new int[3][];

        data[0] = new int[]{1, 2};

        data[1] = new int[]{3, 4, 5};

        data[2] = new int[]{6};

        for (int[] row : data) {

            for (int value : row) {

                System.out.print(value + " ");
            }

            System.out.println();
        }
    }
}
```

Output:

```text
1 2
3 4 5
6
```

## Applications

- Variable-length student subject lists.
- Different numbers of employees per department.
- Graph adjacency representations.
- Triangular matrices.
- Irregular tabular data.

---

# 25. Object Arrays

## Definition

An object array stores references to objects of a compatible reference type.

## Example

```java
class Employee {

    private final int id;

    private final String name;

    Employee(int id, String name) {

        this.id = id;

        this.name = name;
    }

    @Override
    public String toString() {

        return id + " " + name;
    }
}

public class Main {

    public static void main(String[] args) {

        Employee[] employees = {

                new Employee(101, "Nilesh"),

                new Employee(102, "Rahul")
        };

        for (Employee employee : employees) {

            System.out.println(employee);
        }
    }
}
```

## Array Covariance

Java reference arrays are covariant.

```java
Object[] values = new String[3];

values[0] = "Java";
```

The following compiles but fails at runtime:

```java
values[1] = 100;
```

Result:

```text
ArrayStoreException
```

The actual array is a String array and cannot store an Integer.

---

# 26. Arrays Utility Class

## Definition

java.util.Arrays is a utility class containing static methods for sorting, searching, comparing, copying, filling and processing arrays.

## Import

```java
import java.util.Arrays;
```

## Important Methods

| Method | Purpose |
|---|---|
| sort() | Sorts an array |
| parallelSort() | Sorts using a parallel-capable algorithm |
| binarySearch() | Searches sorted array |
| equals() | Compares corresponding elements |
| deepEquals() | Recursively compares nested arrays |
| compare() | Lexicographically compares arrays |
| compareUnsigned() | Compares supported unsigned primitive values |
| mismatch() | Returns first differing index |
| fill() | Assigns values to elements |
| copyOf() | Copies array with specified length |
| copyOfRange() | Copies specified range |
| toString() | Converts array contents into text |
| deepToString() | Converts nested arrays into text |
| hashCode() | Calculates content-based hash |
| deepHashCode() | Calculates nested content hash |
| asList() | Returns fixed-size List view |
| stream() | Creates supported array stream |
| spliterator() | Creates Spliterator |
| setAll() | Generates values for array elements |
| parallelSetAll() | Generates values in parallel |
| parallelPrefix() | Performs cumulative operations |

## 26.1 sort()

```java
int[] numbers = {50, 10, 40, 20};

Arrays.sort(numbers);

System.out.println(Arrays.toString(numbers));
```

Output:

```text
[10, 20, 40, 50]
```

## Sorting a Range

```java
Arrays.sort(numbers, 1, 3);
```

The starting index is inclusive.

The ending index is exclusive.

## Descending Sorting

```java
Integer[] numbers = {10, 50, 20, 40};

Arrays.sort(numbers, java.util.Comparator.reverseOrder());
```

Comparator-based sorting requires reference arrays.

## Internal Sorting Algorithms

In modern OpenJDK:

- Primitive array sorting uses specialized algorithms, commonly including dual-pivot quicksort and other optimized techniques.
- Object array sorting is stable and commonly uses TimSort or related implementation paths.

The exact implementation depends on Java version, array type and input characteristics.

## 26.2 parallelSort()

```java
int[] numbers = {50, 20, 10, 40};

Arrays.parallelSort(numbers);
```

May use parallel sorting for sufficiently large arrays.

It is not guaranteed to be faster for small arrays.

## 26.3 binarySearch()

```java
int[] numbers = {10, 20, 30, 40};

int index = Arrays.binarySearch(numbers, 30);

System.out.println(index);
```

Output:

```text
2
```

The array must already be sorted according to the appropriate ordering.

## When Element Is Not Found

```java
int[] numbers = {10, 20, 30, 40};

System.out.println(Arrays.binarySearch(numbers, 25));
```

Output:

```text
-3
```

Formula:

```text
Return value = -(insertion point) - 1
```

## 26.4 equals()

```java
int[] a = {1, 2, 3};

int[] b = {1, 2, 3};

System.out.println(Arrays.equals(a, b));
```

Output:

```text
true
```

## 26.5 deepEquals()

```java
int[][] a = {{1, 2}, {3, 4}};

int[][] b = {{1, 2}, {3, 4}};

System.out.println(Arrays.deepEquals(a, b));
```

Output:

```text
true
```

## 26.6 fill()

```java
int[] numbers = new int[5];

Arrays.fill(numbers, 100);

System.out.println(Arrays.toString(numbers));
```

Output:

```text
[100, 100, 100, 100, 100]
```

## 26.7 copyOf()

```java
int[] original = {10, 20, 30};

int[] copy = Arrays.copyOf(original, 5);
```

Result:

```text
[10, 20, 30, 0, 0]
```

## 26.8 copyOfRange()

```java
int[] numbers = {10, 20, 30, 40, 50};

int[] result = Arrays.copyOfRange(numbers, 1, 4);
```

Result:

```text
[20, 30, 40]
```

## 26.9 toString()

```java
System.out.println(
        Arrays.toString(new int[]{1, 2, 3})
);
```

Output:

```text
[1, 2, 3]
```

## 26.10 deepToString()

```java
int[][] matrix = {{1, 2}, {3, 4}};

System.out.println(Arrays.deepToString(matrix));
```

Output:

```text
[[1, 2], [3, 4]]
```

## 26.11 asList()

```java
String[] names = {"Java", "Spring", "React"};

java.util.List<String> list = Arrays.asList(names);
```

The returned List is fixed-size and backed by the original array.

```java
list.set(0, "Python");

System.out.println(names[0]);
```

Output:

```text
Python
```

Adding or removing elements through this List is unsupported.

## Primitive Array Problem

```java
int[] numbers = {1, 2, 3};

var list = Arrays.asList(numbers);

System.out.println(list.size());
```

Output:

```text
1
```

The entire int array is treated as one reference element.

Correct conversion:

```java
var list = Arrays.stream(numbers)
        .boxed()
        .toList();
```

## 26.12 stream()

```java
int[] numbers = {10, 20, 30};

int sum = Arrays.stream(numbers).sum();
```

## 26.13 compare()

```java
int[] a = {1, 2, 3};

int[] b = {1, 2, 4};

System.out.println(Arrays.compare(a, b));
```

Output:

```text
-1
```

## 26.14 mismatch()

```java
int[] a = {1, 2, 3};

int[] b = {1, 5, 3};

System.out.println(Arrays.mismatch(a, b));
```

Output:

```text
1
```

Returns -1 when arrays are equal.

## 26.15 setAll()

```java
int[] numbers = new int[5];

Arrays.setAll(numbers, i -> i * 10);
```

Result:

```text
[0, 10, 20, 30, 40]
```

## 26.16 parallelSetAll()

```java
int[] numbers = new int[5];

Arrays.parallelSetAll(numbers, i -> i * i);
```

Result:

```text
[0, 1, 4, 9, 16]
```

## 26.17 parallelPrefix()

```java
int[] numbers = {1, 2, 3, 4};

Arrays.parallelPrefix(numbers, Integer::sum);
```

Result:

```text
[1, 3, 6, 10]
```

The operation should be associative and side-effect-free.

## Complete Arrays Methods Program

```java
import java.util.Arrays;
import java.util.List;

public class Arrays_Method {

    public static void main(String[] args) {

        int[] numbers = {50, 10, 30, 20, 40};

        System.out.println("Original: "
                + Arrays.toString(numbers));

        Arrays.sort(numbers);

        System.out.println("Sorted: "
                + Arrays.toString(numbers));

        Arrays.parallelSort(numbers);

        System.out.println("Parallel sorted: "
                + Arrays.toString(numbers));

        System.out.println("Search: "
                + Arrays.binarySearch(numbers, 30));

        int[] copy = Arrays.copyOf(numbers, numbers.length);

        System.out.println("Equals: "
                + Arrays.equals(numbers, copy));

        System.out.println("Compare: "
                + Arrays.compare(numbers, copy));

        System.out.println("Mismatch: "
                + Arrays.mismatch(numbers, copy));

        System.out.println("Hash code: "
                + Arrays.hashCode(numbers));

        System.out.println("Copy: "
                + Arrays.toString(copy));

        System.out.println("Copy range: "
                + Arrays.toString(
                        Arrays.copyOfRange(numbers, 1, 4)
                ));

        int[] filled = new int[5];

        Arrays.fill(filled, 100);

        System.out.println("Filled: "
                + Arrays.toString(filled));

        Arrays.setAll(filled, i -> i * 10);

        System.out.println("Set all: "
                + Arrays.toString(filled));

        Arrays.parallelSetAll(filled, i -> i * i);

        System.out.println("Parallel set all: "
                + Arrays.toString(filled));

        int[] prefix = {1, 2, 3, 4};

        Arrays.parallelPrefix(prefix, Integer::sum);

        System.out.println("Prefix: "
                + Arrays.toString(prefix));

        int[][] matrix = {{1, 2}, {3, 4}};

        int[][] matrix2 = {{1, 2}, {3, 4}};

        System.out.println("Deep equals: "
                + Arrays.deepEquals(matrix, matrix2));

        System.out.println("Deep hash: "
                + Arrays.deepHashCode(matrix));

        System.out.println("Deep String: "
                + Arrays.deepToString(matrix));

        List<String> skills =
                Arrays.asList("Java", "SQL", "React");

        System.out.println("List: " + skills);

        System.out.println("Sum: "
                + Arrays.stream(numbers).sum());

        System.out.println("Average: "
                + Arrays.stream(numbers).average().orElse(0));

        System.out.println("Maximum: "
                + Arrays.stream(numbers).max().orElse(0));

        System.out.println("Minimum: "
                + Arrays.stream(numbers).min().orElse(0));
    }
}
```

---

# 27. Array Copying

## Reference Assignment

```java
int[] a = {1, 2, 3};

int[] b = a;
```

No new array is created.

## clone()

```java
int[] b = a.clone();
```

Creates a new array with copied elements.

## Arrays.copyOf()

```java
int[] b = Arrays.copyOf(a, a.length);
```

## System.arraycopy()

```java
int[] source = {10, 20, 30};

int[] destination = new int[3];

System.arraycopy(
        source,
        0,
        destination,
        0,
        source.length
);
```

## Parameters

```text
source
source starting index
destination
destination starting index
number of elements
```

## Shallow Copy

For reference arrays, copying elements copies references.

```java
int[][] original = {{1, 2}, {3, 4}};

int[][] copy = original.clone();

copy[0][0] = 100;

System.out.println(original[0][0]);
```

Output:

```text
100
```

The inner arrays are shared.

## Deep Copy of Two-Dimensional Array

```java
int[][] original = {{1, 2}, {3, 4}};

int[][] copy = new int[original.length][];

for (int i = 0; i < original.length; i++) {

    copy[i] = original[i].clone();
}
```

## Comparison

| Method | New Array | Changes Length | Nested Deep Copy |
|---|---|---|---|
| Assignment | No | No | No |
| clone() | Yes | No | No |
| Arrays.copyOf() | Yes | Yes | No |
| Arrays.copyOfRange() | Yes | Yes | No |
| System.arraycopy() | No, destination supplied | No | No |
| Manual recursive copy | Yes | Possible | Possible |

---

# 28. Array vs ArrayList

| Feature | Array | ArrayList |
|---|---|---|
| Size | Fixed | Dynamic |
| Primitive storage | Yes | Uses wrapper types |
| Access | O(1) | O(1) |
| Append | Requires available slot | Amortized O(1) |
| Middle insertion | O(n) shifting | O(n) shifting |
| Length method | length | size() |
| Type system | Covariant reference arrays | Invariant generics |
| Package | Language feature | java.util |
| Multidimensional support | Arrays of arrays | Nested Lists |
| Memory | Often lower overhead | Additional storage overhead |

## Array to ArrayList

```java
String[] skills = {"Java", "SQL", "React"};

java.util.ArrayList<String> list =
        new java.util.ArrayList<>(
                Arrays.asList(skills)
        );
```

## ArrayList to Array

```java
String[] result = list.toArray(String[]::new);
```

---

# PART 3: SEARCHING AND SORTING

---

# 29. Searching Algorithms

## Definition

Searching is the process of finding a target element within a data structure.

Major searching algorithms:

- Linear Search
- Binary Search

## 29.1 Linear Search

### Definition

Linear search examines elements sequentially until the target is found or all elements have been checked.

### Algorithm

1. Start at index zero.
2. Compare current element with target.
3. Return index if matched.
4. Otherwise continue.
5. Return -1 if not found.

### Program

```java
public class LinearSearch {

    static int search(int[] arr, int target) {

        for (int i = 0; i < arr.length; i++) {

            if (arr[i] == target) {

                return i;
            }
        }

        return -1;
    }

    public static void main(String[] args) {

        int[] arr = {40, 10, 30, 20};

        System.out.println(search(arr, 30));
    }
}
```

Output:

```text
2
```

### Complexity

| Case | Time |
|---|---|
| Best | O(1) |
| Average | O(n) |
| Worst | O(n) |
| Auxiliary space | O(1) |

## 29.2 Binary Search

### Definition

Binary search finds a target in sorted data by repeatedly dividing the search range into two halves.

### Internal Working

```text
Array: [10, 20, 30, 40, 50, 60, 70]

Target: 60

Step 1:

Middle = 40

60 > 40

Search right half.

Step 2:

Right half = [50, 60, 70]

Middle = 60

Target found.
```

### Program

```java
public class BinarySearch {

    static int search(int[] arr, int target) {

        int low = 0;

        int high = arr.length - 1;

        while (low <= high) {

            int mid = low + (high - low) / 2;

            if (arr[mid] == target) {

                return mid;
            }

            if (arr[mid] < target) {

                low = mid + 1;

            } else {

                high = mid - 1;
            }
        }

        return -1;
    }

    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 40, 50};

        System.out.println(search(arr, 40));
    }
}
```

Output:

```text
3
```

### Why Use Safe Middle Calculation?

```java
int mid = low + (high - low) / 2;
```

Avoids potential integer overflow from:

```java
int mid = (low + high) / 2;
```

### Complexity

| Case | Time |
|---|---|
| Best | O(1) |
| Average | O(log n) |
| Worst | O(log n) |
| Iterative auxiliary space | O(1) |
| Recursive auxiliary space | O(log n) |

## Linear Search vs Binary Search

| Feature | Linear Search | Binary Search |
|---|---|---|
| Sorted data required | No | Yes |
| Worst time | O(n) | O(log n) |
| Approach | Sequential | Divide search range |
| Implementation | Simple | Moderate |
| Suitable for | Unsorted or small data | Sorted searchable data |

---

# 30. Sorting Algorithms

## Definition

Sorting is the process of arranging elements according to a specified order.

Common orders:

- Ascending
- Descending
- Lexicographic
- Custom comparator ordering

## Stable Sorting

A stable sorting algorithm preserves the original relative order of elements with equal sorting keys.

## In-Place Sorting

An in-place algorithm uses little additional memory, typically excluding or separately accounting for recursion stack usage.

---

## 30.1 Bubble Sort

### Definition

Bubble sort repeatedly compares adjacent elements and swaps them when they are in the wrong order.

### Internal Working

```text
Initial: [5, 3, 2, 4]

Pass 1:

[3, 5, 2, 4]

[3, 2, 5, 4]

[3, 2, 4, 5]

Pass 2:

[2, 3, 4, 5]
```

### Program

```java
import java.util.Arrays;

public class BubbleSort {

    static void sort(int[] arr) {

        for (int i = 0; i < arr.length - 1; i++) {

            boolean swapped = false;

            for (int j = 0; j < arr.length - i - 1; j++) {

                if (arr[j] > arr[j + 1]) {

                    int temp = arr[j];

                    arr[j] = arr[j + 1];

                    arr[j + 1] = temp;

                    swapped = true;
                }
            }

            if (!swapped) {

                break;
            }
        }
    }

    public static void main(String[] args) {

        int[] arr = {5, 3, 2, 4};

        sort(arr);

        System.out.println(Arrays.toString(arr));
    }
}
```

Complexity:

- Best: O(n), with early termination.
- Average: O(n²).
- Worst: O(n²).
- Auxiliary space: O(1).
- Stable: Yes, with strict comparison.

---

## 30.2 Selection Sort

### Definition

Selection sort repeatedly finds the smallest element in the unsorted portion and places it at the beginning of that portion.

### Program

```java
import java.util.Arrays;

public class SelectionSort {

    static void sort(int[] arr) {

        for (int i = 0; i < arr.length - 1; i++) {

            int minIndex = i;

            for (int j = i + 1; j < arr.length; j++) {

                if (arr[j] < arr[minIndex]) {

                    minIndex = j;
                }
            }

            int temp = arr[i];

            arr[i] = arr[minIndex];

            arr[minIndex] = temp;
        }
    }

    public static void main(String[] args) {

        int[] arr = {64, 25, 12, 22, 11};

        sort(arr);

        System.out.println(Arrays.toString(arr));
    }
}
```

Complexity:

- Best: O(n²).
- Average: O(n²).
- Worst: O(n²).
- Auxiliary space: O(1).
- Stable: No, for the standard swap-based implementation.

---

## 30.3 Insertion Sort

### Definition

Insertion sort builds a sorted portion of the array by inserting each next element into its correct position.

### Program

```java
import java.util.Arrays;

public class InsertionSort {

    static void sort(int[] arr) {

        for (int i = 1; i < arr.length; i++) {

            int key = arr[i];

            int j = i - 1;

            while (j >= 0 && arr[j] > key) {

                arr[j + 1] = arr[j];

                j--;
            }

            arr[j + 1] = key;
        }
    }

    public static void main(String[] args) {

        int[] arr = {5, 2, 4, 6, 1, 3};

        sort(arr);

        System.out.println(Arrays.toString(arr));
    }
}
```

Complexity:

- Best: O(n).
- Average: O(n²).
- Worst: O(n²).
- Auxiliary space: O(1).
- Stable: Yes, with strict comparison.

---

## 30.4 Merge Sort

### Definition

Merge sort is a divide-and-conquer algorithm that recursively divides an array into smaller parts, sorts them and merges the sorted parts.

### Internal Working

```text
          [8, 3, 5, 2]
              |
       +------+------+
       |             |
     [8, 3]        [5, 2]
       |             |
    [8] [3]       [5] [2]
       |             |
     [3, 8]        [2, 5]
       |             |
       +------+------+
              |
        [2, 3, 5, 8]
```

### Program

```java
import java.util.Arrays;

public class MergeSort {

    static void sort(int[] arr, int left, int right) {

        if (left >= right) {

            return;
        }

        int mid = left + (right - left) / 2;

        sort(arr, left, mid);

        sort(arr, mid + 1, right);

        merge(arr, left, mid, right);
    }

    static void merge(
            int[] arr,
            int left,
            int mid,
            int right) {

        int[] temp = new int[right - left + 1];

        int i = left;

        int j = mid + 1;

        int k = 0;

        while (i <= mid && j <= right) {

            if (arr[i] <= arr[j]) {

                temp[k++] = arr[i++];

            } else {

                temp[k++] = arr[j++];
            }
        }

        while (i <= mid) {

            temp[k++] = arr[i++];
        }

        while (j <= right) {

            temp[k++] = arr[j++];
        }

        System.arraycopy(
                temp, 0, arr, left, temp.length
        );
    }

    public static void main(String[] args) {

        int[] arr = {8, 3, 5, 2};

        sort(arr, 0, arr.length - 1);

        System.out.println(Arrays.toString(arr));
    }
}
```

Complexity:

- Best: O(n log n).
- Average: O(n log n).
- Worst: O(n log n).
- Auxiliary space: O(n).
- Stable: Yes.

---

## 30.5 Quick Sort

### Definition

Quick sort is a divide-and-conquer algorithm that selects a pivot and partitions elements around it before recursively sorting the partitions.

### Program

```java
import java.util.Arrays;

public class QuickSort {

    static void sort(int[] arr, int low, int high) {

        if (low < high) {

            int pivotIndex = partition(arr, low, high);

            sort(arr, low, pivotIndex - 1);

            sort(arr, pivotIndex + 1, high);
        }
    }

    static int partition(int[] arr, int low, int high) {

        int pivot = arr[high];

        int i = low - 1;

        for (int j = low; j < high; j++) {

            if (arr[j] <= pivot) {

                i++;

                swap(arr, i, j);
            }
        }

        swap(arr, i + 1, high);

        return i + 1;
    }

    static void swap(int[] arr, int i, int j) {

        int temp = arr[i];

        arr[i] = arr[j];

        arr[j] = temp;
    }

    public static void main(String[] args) {

        int[] arr = {10, 7, 8, 9, 1, 5};

        sort(arr, 0, arr.length - 1);

        System.out.println(Arrays.toString(arr));
    }
}
```

Complexity:

- Best: O(n log n).
- Average: O(n log n).
- Worst: O(n²).
- Average recursion space: O(log n).
- Worst recursion space: O(n).
- Stable: No, for this implementation.

---

## 30.6 Counting Sort

### Definition

Counting sort sorts integer values by counting their occurrences rather than directly comparing elements.

It is useful when the value range is reasonably small.

### Program

```java
import java.util.Arrays;

public class CountingSort {

    static void sort(int[] arr, int maxValue) {

        int[] count = new int[maxValue + 1];

        for (int value : arr) {

            count[value]++;
        }

        int index = 0;

        for (int i = 0; i < count.length; i++) {

            while (count[i] > 0) {

                arr[index++] = i;

                count[i]--;
            }
        }
    }

    public static void main(String[] args) {

        int[] arr = {4, 2, 2, 8, 3, 3, 1};

        sort(arr, 8);

        System.out.println(Arrays.toString(arr));
    }
}
```

This implementation assumes nonnegative values within the supplied maximum.

Complexity:

- Time: O(n + k).
- Auxiliary space: O(k).
- k represents the supported value range.

---

# 31. Sorting Algorithm Comparison

| Algorithm | Best | Average | Worst | Auxiliary Space | Stable |
|---|---|---|---|---|---|
| Bubble | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | No |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) average stack | No |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) iterative | No |
| Counting | O(n+k) | O(n+k) | O(n+k) | O(k) or O(n+k) | Depends on implementation |

---

# PART 4: IMPORTANT DSA TECHNIQUES

---

# 32. Two Pointer Technique

## Definition

The two pointer technique uses two indexes to traverse or process a sequence efficiently.

It often reduces nested-loop solutions from O(n²) to O(n).

## Common Types

- Opposite-direction pointers.
- Same-direction pointers.
- Fast and slow pointers.

## Opposite-Direction Example

```text
Array: [1, 2, 3, 4, 5]

        L           R

Move pointers according to the condition.
```

## Applications

- Reverse array.
- Palindrome checking.
- Pair sum in sorted array.
- Remove duplicates from sorted array.
- Move zeros.
- Merge sorted arrays.
- Container With Most Water.

## Pair Sum in Sorted Array

```java
public class Main {

    static boolean hasPair(int[] arr, int target) {

        int left = 0;

        int right = arr.length - 1;

        while (left < right) {

            long sum = (long) arr[left] + arr[right];

            if (sum == target) {

                return true;
            }

            if (sum < target) {

                left++;

            } else {

                right--;
            }
        }

        return false;
    }

    public static void main(String[] args) {

        int[] arr = {1, 2, 3, 4, 5};

        System.out.println(hasPair(arr, 7));
    }
}
```

Time: O(n).

Auxiliary space: O(1).

---

# 33. Sliding Window Technique

## Definition

Sliding window maintains a contiguous range of elements and updates the range as it moves through a sequence.

It avoids recalculating overlapping subarrays or substrings.

## Types

### Fixed-Size Window

The window length remains constant.

Example:

Find the maximum sum of any subarray of size k.

### Variable-Size Window

The window expands and contracts according to a condition.

Example:

Find the longest substring without repeated characters.

## Fixed-Size Window Example

```text
Array: [2, 1, 5, 1, 3, 2]

k = 3

Window 1: [2, 1, 5] = 8

Window 2: [1, 5, 1] = 7

Window 3: [5, 1, 3] = 9

Window 4: [1, 3, 2] = 6

Maximum = 9
```

## Program

```java
public class Main {

    static long maxSum(int[] arr, int k) {

        if (k <= 0 || k > arr.length) {

            throw new IllegalArgumentException(
                    "Invalid window size"
            );
        }

        long windowSum = 0;

        for (int i = 0; i < k; i++) {

            windowSum += arr[i];
        }

        long max = windowSum;

        for (int i = k; i < arr.length; i++) {

            windowSum += (long) arr[i] - arr[i - k];

            max = Math.max(max, windowSum);
        }

        return max;
    }

    public static void main(String[] args) {

        int[] arr = {2, 1, 5, 1, 3, 2};

        System.out.println(maxSum(arr, 3));
    }
}
```

Output:

```text
9
```

Time: O(n).

Auxiliary space: O(1).

## Variable-Size Window Example

Longest substring without repeating characters:

```java
import java.util.HashMap;
import java.util.Map;

public class Main {

    static int longestSubstring(String text) {

        Map<Character, Integer> lastSeen =
                new HashMap<>();

        int left = 0;

        int maxLength = 0;

        for (int right = 0; right < text.length(); right++) {

            char ch = text.charAt(right);

            if (lastSeen.containsKey(ch)) {

                left = Math.max(
                        left,
                        lastSeen.get(ch) + 1
                );
            }

            lastSeen.put(ch, right);

            maxLength = Math.max(
                    maxLength,
                    right - left + 1
            );
        }

        return maxLength;
    }

    public static void main(String[] args) {

        System.out.println(
                longestSubstring("abcabcbb")
        );
    }
}
```

Output:

```text
3
```

Time: Expected O(n).

Auxiliary space: O(k), where k is the number of distinct code units.

---

# 34. Prefix Sum Technique

## Definition

Prefix sum precomputes cumulative sums so that range-sum queries can be answered efficiently.

## Example

```text
Array:       [2, 4, 6, 8]

Prefix:   [0, 2, 6, 12, 20]
```

## Formula

```text
prefix[i + 1] = prefix[i] + arr[i]
```

For an inclusive range from left to right:

```text
Range sum = prefix[right + 1] - prefix[left]
```

## Program

```java
public class Main {

    public static void main(String[] args) {

        int[] arr = {2, 4, 6, 8};

        long[] prefix = new long[arr.length + 1];

        for (int i = 0; i < arr.length; i++) {

            prefix[i + 1] = prefix[i] + arr[i];
        }

        int left = 1;

        int right = 3;

        System.out.println(
                prefix[right + 1] - prefix[left]
        );
    }
}
```

Output:

```text
18
```

Complexity:

- Preprocessing: O(n).
- Each range query: O(1).
- Auxiliary space: O(n).

---

# 35. Kadane's Algorithm

## Definition

Kadane's algorithm finds the maximum sum of a nonempty contiguous subarray in linear time.

## Internal Working

At each element, decide whether to:

- Extend the previous subarray.
- Start a new subarray.

Formula:

```text
current = max(arr[i], current + arr[i])

best = max(best, current)
```

## Program

```java
public class Main {

    static long maxSubarraySum(int[] arr) {

        if (arr.length == 0) {

            throw new IllegalArgumentException(
                    "Array cannot be empty"
            );
        }

        long current = arr[0];

        long best = arr[0];

        for (int i = 1; i < arr.length; i++) {

            current = Math.max(
                    arr[i],
                    current + arr[i]
            );

            best = Math.max(best, current);
        }

        return best;
    }

    public static void main(String[] args) {

        int[] arr = {-2, 1, -3, 4, -1, 2, 1, -5, 4};

        System.out.println(maxSubarraySum(arr));
    }
}
```

Output:

```text
6
```

Maximum subarray:

```text
[4, -1, 2, 1]
```

Time: O(n).

Auxiliary space: O(1).

---

# 36. Hashing Technique

## Definition

Hashing uses hash-based data structures to store and retrieve information efficiently.

Common Java structures:

- HashMap
- HashSet
- LinkedHashMap
- LinkedHashSet

## Applications

- Character frequency.
- Duplicate detection.
- Two Sum.
- Anagram checking.
- First non-repeating character.
- Intersection of arrays.

## Frequency Example

```java
import java.util.HashMap;
import java.util.Map;

public class Main {

    public static void main(String[] args) {

        String text = "banana";

        Map<Character, Integer> frequency =
                new HashMap<>();

        for (char ch : text.toCharArray()) {

            frequency.merge(ch, 1, Integer::sum);
        }

        System.out.println(frequency);
    }
}
```

HashMap does not guarantee iteration order.

Expected counts:

```text
b = 1

a = 3

n = 2
```

Expected time: O(n).

Auxiliary space: O(k).

---

# 37. Time Complexity of String Operations

Typical complexity for modern Java implementations.

| Operation | Time Complexity |
|---|---|
| length() | O(1) |
| charAt() | O(1) |
| equals() | O(n) worst case |
| compareTo() | O(min(n,m)) worst case |
| concat() | O(n+m) generally |
| substring() | O(k) for a copied substring |
| toCharArray() | O(n) |
| toUpperCase() | O(n) generally |
| toLowerCase() | O(n) generally |
| trim() | O(n) worst case |
| hashCode() | O(n) initially, commonly cached |
| contains() | Depends on search implementation |
| split() | Depends on pattern and input |
| replaceAll() | Depends on regex complexity |
| StringBuilder append(char) | Amortized O(1) |
| StringBuilder insert() | O(n) worst case |
| StringBuilder delete() | O(n) worst case |
| StringBuilder reverse() | O(n) |
| StringBuilder toString() | O(n) generally |

---

# 38. Time Complexity of Array Operations

| Operation | Time Complexity |
|---|---|
| Access by index | O(1) |
| Update by index | O(1) |
| Traversal | O(n) |
| Linear search | O(n) |
| Binary search | O(log n) |
| Copy | O(n) |
| Insert with shifting | O(n) |
| Delete with shifting | O(n) |
| Reverse | O(n) |
| Find minimum | O(n) |
| Find maximum | O(n) |
| Comparison | O(n) worst case |
| Merge two sorted arrays | O(n+m) |
| Prefix sum preprocessing | O(n) |
| Prefix range query | O(1) |

---

# PART 5: 50 IMPORTANT CODING PROGRAMS

## Instructions

Each program is independent.

Save each program in a separate Java file matching its public class name.

Most String interview programs below assume ordinary ASCII or UTF-16 code-unit input unless otherwise specified.

For fully Unicode-aware text processing, use codePoints() and appropriate Unicode normalization or grapheme segmentation.

---

# STRING CODING PROGRAMS

---

## Program 1: Reverse a String

```java
public class Program01 {

    public static void main(String[] args) {

        String text = "Java";

        String reversed =
                new StringBuilder(text).reverse().toString();

        System.out.println(reversed);
    }
}
```

Output: avaJ

Time: O(n).

Space: O(n).

---

## Program 2: Reverse String Without reverse()

```java
public class Program02 {

    public static void main(String[] args) {

        char[] arr = "Java".toCharArray();

        int left = 0;

        int right = arr.length - 1;

        while (left < right) {

            char temp = arr[left];

            arr[left++] = arr[right];

            arr[right--] = temp;
        }

        System.out.println(new String(arr));
    }
}
```

Output: avaJ

Time: O(n).

Space: O(n), including character array.

---

## Program 3: Palindrome String

```java
public class Program03 {

    public static void main(String[] args) {

        String text = "madam";

        int left = 0;

        int right = text.length() - 1;

        boolean palindrome = true;

        while (left < right) {

            if (text.charAt(left++)
                    != text.charAt(right--)) {

                palindrome = false;

                break;
            }
        }

        System.out.println(palindrome);
    }
}
```

Output: true

Time: O(n).

Space: O(1).

---

## Program 4: Count Vowels and Consonants

```java
public class Program04 {

    public static void main(String[] args) {

        String text = "Java Developer"
                .toLowerCase(java.util.Locale.ROOT);

        int vowels = 0;

        int consonants = 0;

        for (char ch : text.toCharArray()) {

            if (ch >= 'a' && ch <= 'z') {

                if ("aeiou".indexOf(ch) >= 0) {

                    vowels++;

                } else {

                    consonants++;
                }
            }
        }

        System.out.println("Vowels: " + vowels);

        System.out.println("Consonants: " + consonants);
    }
}
```

Output:

```text
Vowels: 6
Consonants: 7
```

Time: O(n).

---

## Program 5: Count Words

```java
public class Program05 {

    public static void main(String[] args) {

        String text = "Java is a programming language";

        int count = text.isBlank()
                ? 0
                : text.strip().split("\\s+").length;

        System.out.println(count);
    }
}
```

Output: 5

---

## Program 6: Character Frequency

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class Program06 {

    public static void main(String[] args) {

        String text = "banana";

        Map<Character, Integer> map =
                new LinkedHashMap<>();

        for (char ch : text.toCharArray()) {

            map.merge(ch, 1, Integer::sum);
        }

        System.out.println(map);
    }
}
```

Output: {b=1, a=3, n=2}

Expected time: O(n).

---

## Program 7: Duplicate Characters

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class Program07 {

    public static void main(String[] args) {

        Map<Character, Integer> map =
                new LinkedHashMap<>();

        for (char ch : "programming".toCharArray()) {

            map.merge(ch, 1, Integer::sum);
        }

        map.forEach((ch, count) -> {

            if (count > 1) {

                System.out.println(ch + ": " + count);
            }
        });
    }
}
```

Output:

```text
r: 2
g: 2
m: 2
```

---

## Program 8: Remove Duplicate Characters

```java
import java.util.HashSet;
import java.util.Set;

public class Program08 {

    public static void main(String[] args) {

        Set<Character> seen = new HashSet<>();

        StringBuilder result = new StringBuilder();

        for (char ch : "programming".toCharArray()) {

            if (seen.add(ch)) {

                result.append(ch);
            }
        }

        System.out.println(result);
    }
}
```

Output: progamin

---

## Program 9: First Non-Repeating Character

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class Program09 {

    public static void main(String[] args) {

        Map<Character, Integer> map =
                new LinkedHashMap<>();

        for (char ch : "swiss".toCharArray()) {

            map.merge(ch, 1, Integer::sum);
        }

        for (var entry : map.entrySet()) {

            if (entry.getValue() == 1) {

                System.out.println(entry.getKey());

                return;
            }
        }

        System.out.println("No unique character");
    }
}
```

Output: w

---

## Program 10: First Repeating Character

Find the first character whose second occurrence is encountered.

```java
import java.util.HashSet;
import java.util.Set;

public class Program10 {

    public static void main(String[] args) {

        Set<Character> seen = new HashSet<>();

        for (char ch : "programming".toCharArray()) {

            if (!seen.add(ch)) {

                System.out.println(ch);

                return;
            }
        }

        System.out.println("No repeating character");
    }
}
```

Output: r

---

## Program 11: Check Anagram

```java
import java.util.Arrays;
import java.util.Locale;

public class Program11 {

    public static void main(String[] args) {

        char[] a = "Listen"
                .toLowerCase(Locale.ROOT)
                .toCharArray();

        char[] b = "Silent"
                .toLowerCase(Locale.ROOT)
                .toCharArray();

        Arrays.sort(a);

        Arrays.sort(b);

        System.out.println(Arrays.equals(a, b));
    }
}
```

Output: true

Time: O(n log n + m log m).

---

## Program 12: Anagram Using Frequency Array

Assumes lowercase English letters.

```java
public class Program12 {

    static boolean isAnagram(String a, String b) {

        if (a.length() != b.length()) {

            return false;
        }

        int[] frequency = new int[26];

        for (int i = 0; i < a.length(); i++) {

            frequency[a.charAt(i) - 'a']++;

            frequency[b.charAt(i) - 'a']--;
        }

        for (int count : frequency) {

            if (count != 0) {

                return false;
            }
        }

        return true;
    }

    public static void main(String[] args) {

        System.out.println(
                isAnagram("listen", "silent")
        );
    }
}
```

Output: true

Time: O(n).

Space: O(1) for fixed alphabet.

---

## Program 13: Count Uppercase, Lowercase, Digits and Symbols

```java
public class Program13 {

    public static void main(String[] args) {

        String text = "Java@123";

        int upper = 0;

        int lower = 0;

        int digits = 0;

        int symbols = 0;

        for (char ch : text.toCharArray()) {

            if (Character.isUpperCase(ch)) {

                upper++;

            } else if (Character.isLowerCase(ch)) {

                lower++;

            } else if (Character.isDigit(ch)) {

                digits++;

            } else {

                symbols++;
            }
        }

        System.out.println("Uppercase: " + upper);

        System.out.println("Lowercase: " + lower);

        System.out.println("Digits: " + digits);

        System.out.println("Other characters: " + symbols);
    }
}
```

---

## Program 14: Remove Whitespace

```java
public class Program14 {

    public static void main(String[] args) {

        String text = "Java Full Stack Developer";

        System.out.println(
                text.replaceAll("\\s+", "")
        );
    }
}
```

Output: JavaFullStackDeveloper

---

## Program 15: Reverse Words in a Sentence

```java
public class Program15 {

    public static void main(String[] args) {

        String[] words =
                "Java is powerful".split("\\s+");

        StringBuilder result = new StringBuilder();

        for (int i = words.length - 1; i >= 0; i--) {

            if (result.length() > 0) {

                result.append(" ");
            }

            result.append(words[i]);
        }

        System.out.println(result);
    }
}
```

Output: powerful is Java

---

## Program 16: Reverse Each Word

```java
public class Program16 {

    public static void main(String[] args) {

        String[] words = "Java Spring Boot".split(" ");

        StringBuilder result = new StringBuilder();

        for (String word : words) {

            if (result.length() > 0) {

                result.append(" ");
            }

            result.append(
                    new StringBuilder(word).reverse()
            );
        }

        System.out.println(result);
    }
}
```

Output: avaJ gnirpS tooB

---

## Program 17: Find Longest Word

```java
public class Program17 {

    public static void main(String[] args) {

        String longest = "";

        for (String word :
                "Java Spring Development".split("\\s+")) {

            if (word.length() > longest.length()) {

                longest = word;
            }
        }

        System.out.println(longest);
    }
}
```

Output: Development

---

## Program 18: Count Substring Occurrences

Counts non-overlapping occurrences.

```java
public class Program18 {

    static int count(String text, String target) {

        if (target.isEmpty()) {

            throw new IllegalArgumentException(
                    "Target cannot be empty"
            );
        }

        int count = 0;

        int index = 0;

        while ((index = text.indexOf(target, index)) >= 0) {

            count++;

            index += target.length();
        }

        return count;
    }

    public static void main(String[] args) {

        System.out.println(
                count("Java Java Spring Java", "Java")
        );
    }
}
```

Output: 3

---

## Program 19: Check String Rotation

```java
public class Program19 {

    public static void main(String[] args) {

        String a = "ABCD";

        String b = "CDAB";

        boolean rotation = a.length() == b.length()
                && (a + a).contains(b);

        System.out.println(rotation);
    }
}
```

Output: true

---

## Program 20: String Compression

Run-length encoding demonstration.

```java
public class Program20 {

    static String compress(String text) {

        if (text.isEmpty()) {

            return "";
        }

        StringBuilder result = new StringBuilder();

        int count = 1;

        for (int i = 1; i < text.length(); i++) {

            if (text.charAt(i) == text.charAt(i - 1)) {

                count++;

            } else {

                result.append(text.charAt(i - 1))
                        .append(count);

                count = 1;
            }
        }

        result.append(text.charAt(text.length() - 1))
                .append(count);

        return result.toString();
    }

    public static void main(String[] args) {

        System.out.println(compress("aaabbcccc"));
    }
}
```

Output: a3b2c4

Time: O(n).

---

## Program 21: Longest Substring Without Repetition

```java
import java.util.HashMap;
import java.util.Map;

public class Program21 {

    public static void main(String[] args) {

        String text = "abcabcbb";

        Map<Character, Integer> map = new HashMap<>();

        int left = 0;

        int best = 0;

        for (int right = 0; right < text.length(); right++) {

            char ch = text.charAt(right);

            left = Math.max(
                    left,
                    map.getOrDefault(ch, -1) + 1
            );

            map.put(ch, right);

            best = Math.max(best, right - left + 1);
        }

        System.out.println(best);
    }
}
```

Output: 3

Expected time: O(n).

---

## Program 22: Longest Common Prefix

```java
public class Program22 {

    static String prefix(String[] words) {

        if (words.length == 0) {

            return "";
        }

        int length = words[0].length();

        for (int i = 1; i < words.length; i++) {

            length = Math.min(length, words[i].length());

            int j = 0;

            while (j < length
                    && words[0].charAt(j)
                    == words[i].charAt(j)) {

                j++;
            }

            length = j;
        }

        return words[0].substring(0, length);
    }

    public static void main(String[] args) {

        String[] words = {"flower", "flow", "flight"};

        System.out.println(prefix(words));
    }
}
```

Output: fl

---

## Program 23: Longest Palindromic Substring

```java
public class Program23 {

    static int expand(String s, int left, int right) {

        while (left >= 0
                && right < s.length()
                && s.charAt(left) == s.charAt(right)) {

            left--;

            right++;
        }

        return right - left - 1;
    }

    static String longestPalindrome(String s) {

        if (s.isEmpty()) {

            return "";
        }

        int start = 0;

        int end = 0;

        for (int i = 0; i < s.length(); i++) {

            int length = Math.max(
                    expand(s, i, i),
                    expand(s, i, i + 1)
            );

            if (length > end - start + 1) {

                start = i - (length - 1) / 2;

                end = i + length / 2;
            }
        }

        return s.substring(start, end + 1);
    }

    public static void main(String[] args) {

        System.out.println(
                longestPalindrome("babad")
        );
    }
}
```

Output: bab

Time: O(n²).

Auxiliary space: O(1), excluding result.

---

## Program 24: Valid Parentheses

Assumes input contains only bracket characters.

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Program24 {

    static boolean valid(String text) {

        Deque<Character> stack = new ArrayDeque<>();

        for (char ch : text.toCharArray()) {

            switch (ch) {

                case '(' -> stack.push(')');

                case '[' -> stack.push(']');

                case '{' -> stack.push('}');

                case ')', ']', '}' -> {

                    if (stack.isEmpty()
                            || stack.pop() != ch) {

                        return false;
                    }
                }

                default -> {

                    return false;
                }
            }
        }

        return stack.isEmpty();
    }

    public static void main(String[] args) {

        System.out.println(valid("{[()]}"));
    }
}
```

Output: true

Time: O(n).

Space: O(n).

---

## Program 25: Generate String Permutations

```java
public class Program25 {

    static void permute(String remaining, String result) {

        if (remaining.isEmpty()) {

            System.out.println(result);

            return;
        }

        for (int i = 0; i < remaining.length(); i++) {

            char ch = remaining.charAt(i);

            String next = remaining.substring(0, i)
                    + remaining.substring(i + 1);

            permute(next, result + ch);
        }
    }

    public static void main(String[] args) {

        permute("ABC", "");
    }
}
```

Output:

```text
ABC
ACB
BAC
BCA
CAB
CBA
```

There are n! positional permutations.

Repeated input characters may produce duplicate results.

---

# ARRAY CODING PROGRAMS

---

## Program 26: Find Sum and Average

```java
public class Program26 {

    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 40, 50};

        long sum = 0;

        for (int value : arr) {

            sum += value;
        }

        double average = (double) sum / arr.length;

        System.out.println("Sum: " + sum);

        System.out.println("Average: " + average);
    }
}
```

Output:

```text
Sum: 150
Average: 30.0
```

---

## Program 27: Find Maximum and Minimum

```java
public class Program27 {

    public static void main(String[] args) {

        int[] arr = {50, 10, 80, 20};

        int min = arr[0];

        int max = arr[0];

        for (int value : arr) {

            min = Math.min(min, value);

            max = Math.max(max, value);
        }

        System.out.println("Minimum: " + min);

        System.out.println("Maximum: " + max);
    }
}
```

Output:

```text
Minimum: 10
Maximum: 80
```

Time: O(n).

---

## Program 28: Second Largest Distinct Element

```java
public class Program28 {

    public static void main(String[] args) {

        int[] arr = {10, 50, 20, 50, 40};

        Integer largest = null;

        Integer second = null;

        for (int value : arr) {

            if (largest == null || value > largest) {

                second = largest;

                largest = value;

            } else if (value < largest
                    && (second == null || value > second)) {

                second = value;
            }
        }

        System.out.println(
                second == null
                        ? "No second largest"
                        : second
        );
    }
}
```

Output: 40

Time: O(n).

Space: O(1).

---

## Program 29: Second Smallest Distinct Element

```java
public class Program29 {

    public static void main(String[] args) {

        int[] arr = {10, 5, 20, 5, 8};

        Integer smallest = null;

        Integer second = null;

        for (int value : arr) {

            if (smallest == null || value < smallest) {

                second = smallest;

                smallest = value;

            } else if (value > smallest
                    && (second == null || value < second)) {

                second = value;
            }
        }

        System.out.println(
                second == null
                        ? "No second smallest"
                        : second
        );
    }
}
```

Output: 8

---

## Program 30: Reverse Array

```java
import java.util.Arrays;

public class Program30 {

    public static void main(String[] args) {

        int[] arr = {1, 2, 3, 4, 5};

        int left = 0;

        int right = arr.length - 1;

        while (left < right) {

            int temp = arr[left];

            arr[left++] = arr[right];

            arr[right--] = temp;
        }

        System.out.println(Arrays.toString(arr));
    }
}
```

Output: [5, 4, 3, 2, 1]

Time: O(n).

Space: O(1).

---

## Program 31: Check Whether Array Is Sorted

```java
public class Program31 {

    static boolean isSorted(int[] arr) {

        for (int i = 1; i < arr.length; i++) {

            if (arr[i] < arr[i - 1]) {

                return false;
            }
        }

        return true;
    }

    public static void main(String[] args) {

        System.out.println(
                isSorted(new int[]{1, 2, 3, 4})
        );
    }
}
```

Output: true

---

## Program 32: Find Duplicate Elements

```java
import java.util.HashSet;
import java.util.LinkedHashSet;
import java.util.Set;

public class Program32 {

    public static void main(String[] args) {

        int[] arr = {1, 2, 3, 2, 4, 1, 2};

        Set<Integer> seen = new HashSet<>();

        Set<Integer> duplicates = new LinkedHashSet<>();

        for (int value : arr) {

            if (!seen.add(value)) {

                duplicates.add(value);
            }
        }

        System.out.println(duplicates);
    }
}
```

Output: [2, 1]

---

## Program 33: Remove Duplicates From Sorted Array

```java
import java.util.Arrays;

public class Program33 {

    static int removeDuplicates(int[] arr) {

        if (arr.length == 0) {

            return 0;
        }

        int write = 1;

        for (int read = 1; read < arr.length; read++) {

            if (arr[read] != arr[write - 1]) {

                arr[write++] = arr[read];
            }
        }

        return write;
    }

    public static void main(String[] args) {

        int[] arr = {1, 1, 2, 2, 3};

        int length = removeDuplicates(arr);

        System.out.println(
                Arrays.toString(Arrays.copyOf(arr, length))
        );
    }
}
```

Output: [1, 2, 3]

Time: O(n).

Algorithm auxiliary space: O(1).

---

## Program 34: Find Missing Number

Assumes distinct numbers from 1 to n with exactly one missing.

```java
public class Program34 {

    public static void main(String[] args) {

        int[] arr = {1, 2, 4, 5};

        long n = arr.length + 1L;

        long expected = n * (n + 1) / 2;

        long actual = 0;

        for (int value : arr) {

            actual += value;
        }

        System.out.println(expected - actual);
    }
}
```

Output: 3

---

## Program 35: Move Zeros to End

```java
import java.util.Arrays;

public class Program35 {

    public static void main(String[] args) {

        int[] arr = {0, 1, 0, 3, 12};

        int write = 0;

        for (int value : arr) {

            if (value != 0) {

                arr[write++] = value;
            }
        }

        while (write < arr.length) {

            arr[write++] = 0;
        }

        System.out.println(Arrays.toString(arr));
    }
}
```

Output: [1, 3, 12, 0, 0]

Time: O(n).

Space: O(1).

---

## Program 36: Rotate Array Left by One

```java
import java.util.Arrays;

public class Program36 {

    public static void main(String[] args) {

        int[] arr = {1, 2, 3, 4, 5};

        if (arr.length > 0) {

            int first = arr[0];

            for (int i = 1; i < arr.length; i++) {

                arr[i - 1] = arr[i];
            }

            arr[arr.length - 1] = first;
        }

        System.out.println(Arrays.toString(arr));
    }
}
```

Output: [2, 3, 4, 5, 1]

---

## Program 37: Rotate Array Right by K Positions

```java
import java.util.Arrays;

public class Program37 {

    static void reverse(int[] arr, int left, int right) {

        while (left < right) {

            int temp = arr[left];

            arr[left++] = arr[right];

            arr[right--] = temp;
        }
    }

    static void rotate(int[] arr, int k) {

        if (arr.length == 0) {

            return;
        }

        k = Math.floorMod(k, arr.length);

        reverse(arr, 0, arr.length - 1);

        reverse(arr, 0, k - 1);

        reverse(arr, k, arr.length - 1);
    }

    public static void main(String[] args) {

        int[] arr = {1, 2, 3, 4, 5};

        rotate(arr, 2);

        System.out.println(Arrays.toString(arr));
    }
}
```

Output: [4, 5, 1, 2, 3]

Time: O(n).

Space: O(1).

---

## Program 38: Merge Two Sorted Arrays

```java
import java.util.Arrays;

public class Program38 {

    public static void main(String[] args) {

        int[] a = {1, 3, 5};

        int[] b = {2, 4, 6};

        int[] result = new int[a.length + b.length];

        int i = 0;

        int j = 0;

        int k = 0;

        while (i < a.length && j < b.length) {

            result[k++] = a[i] <= b[j]
                    ? a[i++]
                    : b[j++];
        }

        while (i < a.length) {

            result[k++] = a[i++];
        }

        while (j < b.length) {

            result[k++] = b[j++];
        }

        System.out.println(Arrays.toString(result));
    }
}
```

Output: [1, 2, 3, 4, 5, 6]

Time: O(n+m).

---

## Program 39: Intersection of Two Arrays

Returns unique common elements.

```java
import java.util.HashSet;
import java.util.LinkedHashSet;
import java.util.Set;

public class Program39 {

    public static void main(String[] args) {

        int[] a = {1, 2, 3, 4};

        int[] b = {3, 4, 5, 6};

        Set<Integer> first = new HashSet<>();

        Set<Integer> result = new LinkedHashSet<>();

        for (int value : a) {

            first.add(value);
        }

        for (int value : b) {

            if (first.contains(value)) {

                result.add(value);
            }
        }

        System.out.println(result);
    }
}
```

Output: [3, 4]

---

## Program 40: Union of Two Arrays

```java
import java.util.LinkedHashSet;
import java.util.Set;

public class Program40 {

    public static void main(String[] args) {

        int[] a = {1, 2, 3};

        int[] b = {3, 4, 5};

        Set<Integer> result = new LinkedHashSet<>();

        for (int value : a) {

            result.add(value);
        }

        for (int value : b) {

            result.add(value);
        }

        System.out.println(result);
    }
}
```

Output: [1, 2, 3, 4, 5]

---

## Program 41: Two Sum Using HashMap

```java
import java.util.Arrays;
import java.util.HashMap;
import java.util.Map;

public class Program41 {

    static int[] twoSum(int[] arr, int target) {

        Map<Long, Integer> map = new HashMap<>();

        for (int i = 0; i < arr.length; i++) {

            long required = (long) target - arr[i];

            if (map.containsKey(required)) {

                return new int[]{map.get(required), i};
            }

            map.put((long) arr[i], i);
        }

        return new int[]{-1, -1};
    }

    public static void main(String[] args) {

        int[] arr = {2, 7, 11, 15};

        System.out.println(
                Arrays.toString(twoSum(arr, 9))
        );
    }
}
```

Output: [0, 1]

Expected time: O(n).

Space: O(n).

---

## Program 42: Maximum Subarray Sum

```java
public class Program42 {

    public static void main(String[] args) {

        int[] arr = {-2, 1, -3, 4, -1, 2, 1, -5, 4};

        long current = arr[0];

        long max = arr[0];

        for (int i = 1; i < arr.length; i++) {

            current = Math.max(
                    arr[i],
                    current + arr[i]
            );

            max = Math.max(max, current);
        }

        System.out.println(max);
    }
}
```

Output: 6

---

## Program 43: Maximum Sum of Subarray of Size K

```java
public class Program43 {

    public static void main(String[] args) {

        int[] arr = {2, 1, 5, 1, 3, 2};

        int k = 3;

        if (k <= 0 || k > arr.length) {

            throw new IllegalArgumentException();
        }

        long sum = 0;

        for (int i = 0; i < k; i++) {

            sum += arr[i];
        }

        long max = sum;

        for (int i = k; i < arr.length; i++) {

            sum += (long) arr[i] - arr[i - k];

            max = Math.max(max, sum);
        }

        System.out.println(max);
    }
}
```

Output: 9

---

## Program 44: Majority Element

Boyer-Moore voting algorithm with verification.

```java
public class Program44 {

    public static void main(String[] args) {

        int[] arr = {2, 2, 1, 1, 2, 2, 2};

        int candidate = 0;

        int count = 0;

        for (int value : arr) {

            if (count == 0) {

                candidate = value;
            }

            count += value == candidate ? 1 : -1;
        }

        count = 0;

        for (int value : arr) {

            if (value == candidate) {

                count++;
            }
        }

        if (count > arr.length / 2) {

            System.out.println(candidate);

        } else {

            System.out.println("No majority element");
        }
    }
}
```

Output: 2

Time: O(n).

Space: O(1).

---

## Program 45: Find Single Non-Repeating Number

Assumes every other number appears exactly twice.

```java
public class Program45 {

    public static void main(String[] args) {

        int[] arr = {4, 1, 2, 1, 2};

        int result = 0;

        for (int value : arr) {

            result ^= value;
        }

        System.out.println(result);
    }
}
```

Output: 4

XOR properties:

```text
a XOR a = 0

a XOR 0 = a
```

Time: O(n).

Space: O(1).

---

## Program 46: Sort Array of 0s, 1s and 2s

Dutch National Flag algorithm.

```java
import java.util.Arrays;

public class Program46 {

    static void swap(int[] arr, int a, int b) {

        int temp = arr[a];

        arr[a] = arr[b];

        arr[b] = temp;
    }

    public static void main(String[] args) {

        int[] arr = {2, 0, 2, 1, 1, 0};

        int low = 0;

        int mid = 0;

        int high = arr.length - 1;

        while (mid <= high) {

            switch (arr[mid]) {

                case 0 -> swap(arr, low++, mid++);

                case 1 -> mid++;

                case 2 -> swap(arr, mid, high--);

                default -> throw new IllegalArgumentException();
            }
        }

        System.out.println(Arrays.toString(arr));
    }
}
```

Output: [0, 0, 1, 1, 2, 2]

Time: O(n).

Space: O(1).

---

## Program 47: Matrix Addition

```java
import java.util.Arrays;

public class Program47 {

    public static void main(String[] args) {

        int[][] a = {{1, 2}, {3, 4}};

        int[][] b = {{5, 6}, {7, 8}};

        int[][] result = new int[2][2];

        for (int i = 0; i < 2; i++) {

            for (int j = 0; j < 2; j++) {

                result[i][j] = a[i][j] + b[i][j];
            }
        }

        System.out.println(Arrays.deepToString(result));
    }
}
```

Output: [[6, 8], [10, 12]]

Time: O(rows × columns).

---

## Program 48: Matrix Multiplication

```java
import java.util.Arrays;

public class Program48 {

    public static void main(String[] args) {

        int[][] a = {{1, 2}, {3, 4}};

        int[][] b = {{5, 6}, {7, 8}};

        int[][] result = new int[2][2];

        for (int i = 0; i < 2; i++) {

            for (int j = 0; j < 2; j++) {

                for (int k = 0; k < 2; k++) {

                    result[i][j] += a[i][k] * b[k][j];
                }
            }
        }

        System.out.println(Arrays.deepToString(result));
    }
}
```

Output: [[19, 22], [43, 50]]

General time: O(r × k × c).

---

## Program 49: Transpose Matrix

```java
import java.util.Arrays;

public class Program49 {

    public static void main(String[] args) {

        int[][] matrix = {

                {1, 2, 3},

                {4, 5, 6}
        };

        int rows = matrix.length;

        int columns = matrix[0].length;

        int[][] transpose = new int[columns][rows];

        for (int i = 0; i < rows; i++) {

            for (int j = 0; j < columns; j++) {

                transpose[j][i] = matrix[i][j];
            }
        }

        System.out.println(
                Arrays.deepToString(transpose)
        );
    }
}
```

Output: [[1, 4], [2, 5], [3, 6]]

---

## Program 50: Best Time to Buy and Sell Stock

Find the maximum profit from one buy followed by one sell.

```java
public class Program50 {

    static long maxProfit(int[] prices) {

        if (prices.length == 0) {

            return 0;
        }

        int minPrice = prices[0];

        long profit = 0;

        for (int price : prices) {

            minPrice = Math.min(minPrice, price);

            profit = Math.max(
                    profit,
                    (long) price - minPrice
            );
        }

        return profit;
    }

    public static void main(String[] args) {

        int[] prices = {7, 1, 5, 3, 6, 4};

        System.out.println(maxProfit(prices));
    }
}
```

Output: 5

Time: O(n).

Space: O(1).

---

# PART 6: SPRING BOOT PROJECT APPLICATIONS

---

# 39. Medi-Connect Project Examples

## Application of Strings

- Patient name validation.
- Doctor specialization.
- Email addresses.
- Mobile numbers.
- JWT token processing.
- WhatsApp notification messages.
- Appointment confirmation messages.
- Search functionality.

## Patient Registration DTO

```java
import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Pattern;

public record PatientRegistrationRequest(

        @NotBlank
        String name,

        @NotBlank
        @Email
        String email,

        @NotBlank
        @Pattern(regexp = "[6-9][0-9]{9}")
        String mobileNumber

) {

}
```

## Name Normalization

```java
public String normalizeName(String name) {

    if (name == null || name.isBlank()) {

        throw new IllegalArgumentException(
                "Name is required"
        );
    }

    return name.strip().replaceAll("\\s+", " ");
}
```

## Appointment Notification Formatting

```java
public String createMessage(
        String patientName,
        String doctorName,
        String appointmentDate) {

    return """
            Hello %s,

            Your appointment has been confirmed.

            Doctor: %s

            Date: %s

            Thank you for using Medi-Connect.
            """.formatted(
                    patientName,
                    doctorName,
                    appointmentDate
            );
}
```

This method constructs notification text only.

Actual WhatsApp delivery requires a configured provider, appropriate templates and delivery-status handling.

## Search Normalization

```java
public String normalizeSearch(String search) {

    return search == null
            ? ""
            : search.strip()
                    .toLowerCase(java.util.Locale.ROOT);
}
```

For large database-backed datasets, use appropriate database queries and indexes rather than loading all records into arrays.

---

# 40. PeopleDesk Employee Management System

## Applications

- Employee name validation.
- Department filtering.
- Email validation.
- Employee search.
- Salary calculations.
- CSV report generation.
- Employee DTO processing.

## Employee Response DTO

```java
import java.math.BigDecimal;

public record EmployeeResponse(

        Long id,

        String name,

        String department,

        BigDecimal salary

) {

}
```

## Search Repository

```java
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.List;

public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

    List<Employee> findByNameContainingIgnoreCase(
            String name
    );
}
```

## Search Service

```java
public List<Employee> searchEmployees(String keyword) {

    if (keyword == null || keyword.isBlank()) {

        throw new IllegalArgumentException(
                "Search keyword is required"
        );
    }

    return repository.findByNameContainingIgnoreCase(
            keyword.strip()
    );
}
```

## Employee Salary Statistics

```java
import java.math.BigDecimal;
import java.util.Arrays;

BigDecimal[] salaries = {

        new BigDecimal("25000.00"),

        new BigDecimal("30000.00"),

        new BigDecimal("40000.00")
};

BigDecimal total = Arrays.stream(salaries)
        .reduce(BigDecimal.ZERO, BigDecimal::add);
```

Use BigDecimal rather than double for production monetary calculations.

## Report Generation Using StringBuilder

```java
StringBuilder report = new StringBuilder();

report.append("Employee Report\n");

report.append("================\n");

for (EmployeeResponse employee : employees) {

    report.append(employee.id())
            .append(" | ")
            .append(employee.name())
            .append(" | ")
            .append(employee.department())
            .append("\n");
}

String result = report.toString();
```

---

# 41. Event Ticket Booking System

## Applications

- Event name search.
- Booking reference generation.
- Seat identifiers.
- Ticket categories.
- Booking confirmation messages.
- Seat availability representations.

## Seat Identifier Array

```java
String[] seats = {

        "A1",

        "A2",

        "A3",

        "A4"
};
```

## Seat Availability Demonstration

```java
boolean[] booked = new boolean[10];

booked[2] = true;

booked[5] = true;

for (int i = 0; i < booked.length; i++) {

    if (!booked[i]) {

        System.out.println(
                "Available seat: " + (i + 1)
        );
    }
}
```

This is an educational in-memory representation.

Production booking systems require persistent seat records, transactions and concurrency protection to prevent double booking.

## Booking Reference

```java
import java.util.UUID;

String reference = "BOOK-" + UUID.randomUUID();
```

## Booking Confirmation Message

```java
String message = """
        Booking confirmed!

        Booking ID: %s

        Event: %s

        Tickets: %d
        """.formatted(
                reference,
                "Java Conference",
                2
        );
```

## Interview Explanation

In my Java full-stack projects, Strings are used to represent user information, API data, validation inputs, search keywords and notification messages.

I use String methods such as equals(), strip(), isBlank(), contains() and formatting methods for text processing.

StringBuilder is useful for constructing larger reports or dynamic text.

Arrays are useful for fixed-size data, temporary processing, algorithm implementation and primitive values.

For dynamic application data, I generally use Collections and database-backed persistence.

---

# PART 7: 100 INTERVIEW QUESTIONS AND ANSWERS

---

# Basic String Questions (1-20)

## Q1. What is String in Java?

String is an immutable reference type representing a sequence of characters. It belongs to the java.lang package.

## Q2. Is String a primitive data type?

No. String is a class and therefore a reference type.

## Q3. Why is String immutable?

Immutability supports safe sharing, predictable behavior, String interning, stable hashing and thread-safe access to its contents.

## Q4. Why is String declared final?

Declaring String final prevents subclasses from changing its expected behavior or violating its immutability guarantees.

## Q5. How can you create a String?

Using literals, constructors, character arrays, byte arrays, StringBuilder, StringBuffer and factory methods such as valueOf().

## Q6. What is the String Constant Pool?

It is a JVM-managed mechanism that maintains canonical interned String objects for equal String values.

## Q7. Where is the String pool stored?

In modern HotSpot JVMs, interned String objects are stored in the heap. The pool itself is a JVM-managed lookup mechanism.

## Q8. What is the difference between a literal and new String()?

A literal refers to an interned String. A new String() expression creates a distinct String object.

## Q9. What does intern() do?

It returns the canonical interned String corresponding to the current String's content.

## Q10. What is the difference between == and equals()?

For Strings, == compares reference identity, while equals() compares character content.

## Q11. What is the difference between null and an empty String?

null means no object is referenced. An empty String is a valid String object with length zero.

## Q12. What is a blank String?

A blank String is empty or contains only whitespace according to isBlank().

## Q13. What is the difference between isEmpty() and isBlank()?

isEmpty() checks whether length is zero. isBlank() also accepts Strings containing only recognized whitespace.

## Q14. Can String contain numbers?

Yes. String can represent digits and other characters, but numeric calculations require appropriate conversion.

## Q15. Can String contain Unicode?

Yes. Java Strings represent Unicode text using UTF-16 code-unit semantics.

## Q16. What is the return type of length()?

int.

## Q17. Does length() always return the number of visible characters?

No. It returns UTF-16 code units. A Unicode code point or visible grapheme may require multiple code units.

## Q18. Can we modify a String?

No. Operations produce results without modifying the original String's character sequence.

## Q19. What happens when we concatenate Strings?

A concatenation result is produced. Compile-time constant expressions may be folded and interned.

## Q20. Is String thread-safe?

Its immutable contents can safely be shared between threads. Reassigning a shared variable still requires appropriate concurrency handling.

---

# String Internal Working Questions (21-35)

## Q21. How was String commonly stored internally in Java 8?

Using a private char array in OpenJDK.

## Q22. What are Compact Strings?

A Java 9 optimization that commonly stores String contents in a byte array with a representation indicator.

## Q23. What is the advantage of Compact Strings?

They reduce memory consumption for text representable using Latin-1.

## Q24. What is LATIN1 representation?

An internal representation that can store characters within the Latin-1 range using one byte per code unit.

## Q25. What is UTF-16?

A Unicode encoding form that represents code points using one or two 16-bit code units.

## Q26. How is String hashCode() calculated?

By repeatedly multiplying the accumulated hash by 31 and adding the next UTF-16 code unit using int arithmetic.

## Q27. Why is String a good HashMap key?

Its immutable content, logical equality and stable hash code make it suitable for hash-based lookup.

## Q28. Can different Strings have the same hash code?

Yes. Hash collisions are possible.

For example, "FB" and "Ea" have equal String hash codes.

## Q29. Does equal hashCode mean equal Strings?

No. Equal Strings must have equal hash codes, but equal hash codes do not guarantee equal Strings.

## Q30. What is compile-time String concatenation?

Concatenation of compile-time constant expressions that the compiler can evaluate before execution.

## Q31. What is runtime String concatenation?

Concatenation involving values that are determined during execution.

## Q32. How does modern Java implement String concatenation?

Modern javac commonly uses invokedynamic and StringConcatFactory for nonconstant concatenation.

## Q33. Are all String objects automatically interned?

No. String literals and constant String expressions are interned, while ordinary dynamically created Strings are not necessarily interned.

## Q34. Can String objects be garbage collected?

Yes. Unreachable String objects can be reclaimed according to JVM garbage-collection behavior.

## Q35. Is substring() always O(1)?

No. Modern Java implementations generally copy the selected content, making a proper substring O(k), where k is its length.

---

# String Methods Questions (36-50)

## Q36. What does charAt() do?

It returns the UTF-16 code unit at a specified index.

## Q37. What does substring() do?

It returns a String containing a selected portion of the original String.

## Q38. Is the substring ending index inclusive?

No. The beginning index is inclusive and the ending index is exclusive.

## Q39. What does compareTo() return?

A negative integer, zero or a positive integer based on lexicographic ordering.

## Q40. What is the difference between equals() and equalsIgnoreCase()?

equals() performs case-sensitive equality. equalsIgnoreCase() performs case-insensitive equality according to Java's comparison rules.

## Q41. What is the difference between trim() and strip()?

trim() removes characters with values at most U+0020 from the ends. strip() uses Character.isWhitespace().

## Q42. What is the difference between replace() and replaceAll()?

replace() performs literal replacement. replaceAll() uses regular-expression matching.

## Q43. What does replaceFirst() do?

It replaces the first substring matching a regular expression.

## Q44. What does split() do?

It divides a String into an array using a regular-expression delimiter.

## Q45. Why does split(".") not split only on periods?

A period is a regex metacharacter. Use split("\\.") or Pattern.quote(".").

## Q46. What does contains() do?

It checks whether the specified character sequence occurs within the String.

## Q47. What does indexOf() return if a match is absent?

-1.

## Q48. What does String.valueOf() do?

It converts supported values into String representations.

## Q49. What is the difference between toCharArray() and getBytes()?

toCharArray() returns UTF-16 code units. getBytes() encodes the String into bytes using a character encoding.

## Q50. What are text blocks?

Text blocks are multiline String literals introduced as a standard feature in Java 15.

---

# StringBuilder and StringBuffer Questions (51-65)

## Q51. What is StringBuilder?

StringBuilder is a mutable character sequence designed for efficient text construction and modification.

## Q52. What is StringBuffer?

StringBuffer is a mutable character sequence that provides synchronized operations.

## Q53. What is the difference between String and StringBuilder?

String is immutable. StringBuilder is mutable and can modify its existing character sequence.

## Q54. What is the difference between StringBuilder and StringBuffer?

StringBuilder does not provide synchronization. StringBuffer provides synchronized operations.

## Q55. Which is generally faster, StringBuilder or StringBuffer?

StringBuilder is generally preferred for local text construction because synchronization is unnecessary. Actual performance depends on workload and JVM optimizations.

## Q56. What is the default capacity of StringBuilder?

16 characters.

## Q57. What is the default capacity of StringBuffer?

16 characters.

## Q58. What is the difference between length() and capacity()?

length() returns the current number of characters. capacity() returns the available character capacity before further growth is required.

## Q59. How does StringBuilder increase its capacity?

A commonly used growth rule is old capacity multiplied by two plus two, adjusted for required size and implementation limits.

## Q60. What does append() do?

It adds content at the end of a mutable character sequence.

## Q61. What does insert() do?

It inserts content at a specified position.

## Q62. What does reverse() do?

It reverses the character sequence, with handling for valid surrogate pairs as specified by the API.

## Q63. Does StringBuilder override equals() for content comparison?

No. StringBuilder uses identity-based equals() inherited from Object.

## Q64. How can two StringBuilder contents be compared?

Convert them to Strings and use equals(), use String.contentEquals(), or use compareTo() when lexicographic comparison is appropriate.

## Q65. When should StringBuilder be used?

When constructing or modifying text repeatedly, particularly inside loops and local methods.

---

# Arrays Interview Questions (66-85)

## Q66. What is an array?

An array is a fixed-length object containing elements of the same declared component type.

## Q67. Is an array an object in Java?

Yes. Arrays are objects and inherit Object methods.

## Q68. Where are arrays stored?

Arrays are conceptually allocated in the heap, subject to JVM optimization.

## Q69. Can an array store primitive values?

Yes. Java supports arrays such as int[], double[] and boolean[].

## Q70. Can an array store objects?

Reference arrays store references to compatible objects.

## Q71. Can array length change after creation?

No. A new array must be created to obtain a different length.

## Q72. What is the default value of an int array element?

0.

## Q73. What is the default value of a boolean array element?

false.

## Q74. What is the default value of an object array element?

null.

## Q75. Can we create a zero-length array?

Yes.

Example:

int[] arr = new int[0];

## Q76. What happens when we access an invalid array index?

ArrayIndexOutOfBoundsException is thrown.

## Q77. What happens when we create an array with negative length?

NegativeArraySizeException is thrown.

## Q78. What is a multidimensional array?

An array whose component type is another array type.

## Q79. What is a jagged array?

An array of arrays with potentially different inner array lengths.

## Q80. What is array covariance?

A reference array of a subtype can be assigned to an array reference of a compatible supertype.

## Q81. What is ArrayStoreException?

It occurs when an incompatible reference is stored into an array based on the array's actual runtime component type.

## Q82. What is the difference between array and ArrayList?

An array has fixed length and can directly store primitives. ArrayList is resizable and uses reference-type elements.

## Q83. What is the difference between length, length() and size()?

Arrays use length. Strings use length(). Collections generally use size().

## Q84. Does assigning one array to another copy its contents?

No. Reference assignment makes both variables refer to the same array.

## Q85. Does clone() perform a deep copy of multidimensional arrays?

No. It copies the outer array while sharing inner array references.

---

# Arrays Utility and Algorithms Questions (86-100)

## Q86. What is the Arrays class?

java.util.Arrays is a utility class providing static methods for common array operations.

## Q87. What is the difference between Arrays.equals() and deepEquals()?

equals() compares corresponding elements at one level. deepEquals() recursively compares nested arrays.

## Q88. What is the difference between Arrays.toString() and deepToString()?

toString() displays one-dimensional array contents. deepToString() recursively represents nested arrays.

## Q89. What is the difference between Arrays.copyOf() and System.arraycopy()?

copyOf() creates a new array. System.arraycopy() copies elements into an existing destination array.

## Q90. What is Arrays.asList()?

It returns a fixed-size List backed by the supplied reference array.

## Q91. Why does Arrays.asList(intArray) return a List with one element?

Because int[] is treated as one reference element rather than a sequence of Integer objects.

## Q92. What is linear search?

A sequential search that examines elements until the target is found or all elements are checked.

Worst-case time: O(n).

## Q93. What is binary search?

A search algorithm that repeatedly halves a sorted search range.

Worst-case time: O(log n).

## Q94. Can binary search be used on an unsorted array?

Not reliably. Standard binary search requires data sorted according to the search ordering.

## Q95. What is stable sorting?

Sorting that preserves the relative order of elements with equal sorting keys.

## Q96. What is the difference between merge sort and quick sort?

Merge sort divides and merges sorted portions, typically using O(n) auxiliary space. Quick sort partitions around a pivot and can have O(n²) worst-case time.

## Q97. What is the two pointer technique?

An algorithmic technique using two indexes to process a sequence efficiently.

## Q98. What is sliding window?

A technique that maintains and updates a contiguous range instead of recalculating overlapping ranges.

## Q99. What is Kadane's algorithm?

A linear-time algorithm for finding the maximum sum of a nonempty contiguous subarray.

## Q100. How have you used Strings and Arrays in your projects?

In Java full-stack applications, I use Strings for user input, search, validation, JSON data, authentication-related values and notification messages.

I use StringBuilder for repeated text construction.

Arrays are useful for fixed-size data and algorithmic processing.

In Medi-Connect, Strings can be used to construct appointment notifications and validate patient information.

In PeopleDesk, Strings support employee searching and report generation.

For dynamic business data, I use Collections and database-backed persistence rather than relying on fixed-size arrays.

---

# PART 8: TRICKY OUTPUT-BASED INTERVIEW QUESTIONS

---

## Question 1

```java
String a = "Java";

String b = "Java";

System.out.println(a == b);
```

Output: true

Explanation: Both literals refer to the canonical interned String.

---

## Question 2

```java
String a = new String("Java");

String b = new String("Java");

System.out.println(a == b);

System.out.println(a.equals(b));
```

Output:

```text
false
true
```

---

## Question 3

```java
String text = "Java";

text.concat(" Developer");

System.out.println(text);
```

Output: Java

Explanation: String is immutable.

---

## Question 4

```java
String a = "Java";

String b = "Ja" + "va";

System.out.println(a == b);
```

Output: true

Explanation: Constant concatenation is evaluated at compile time.

---

## Question 5

```java
String a = "Ja";

String b = "va";

System.out.println((a + b) == "Java");
```

Output: false

Explanation: Runtime concatenation produces a distinct String.

---

## Question 6

```java
String a = new String("Java");

System.out.println(a.intern() == "Java");
```

Output: true

---

## Question 7

```java
StringBuilder a = new StringBuilder("Java");

StringBuilder b = new StringBuilder("Java");

System.out.println(a.equals(b));
```

Output: false

Explanation: StringBuilder uses identity equality.

---

## Question 8

```java
StringBuilder builder = new StringBuilder();

System.out.println(builder.capacity());

builder.append("12345678901234567");

System.out.println(builder.capacity());
```

Typical OpenJDK output:

```text
16
34
```

---

## Question 9

```java
String text = "Java";

System.out.println(text.substring(1, 3));
```

Output: av

---

## Question 10

```java
System.out.println("".isEmpty());

System.out.println(" ".isBlank());
```

Output:

```text
true
true
```

---

## Question 11

```java
int[] a = {1, 2, 3};

int[] b = a;

b[0] = 100;

System.out.println(a[0]);
```

Output: 100

---

## Question 12

```java
int[] a = {1, 2, 3};

int[] b = a.clone();

b[0] = 100;

System.out.println(a[0]);
```

Output: 1

---

## Question 13

```java
int[] a = {1, 2};

int[] b = {1, 2};

System.out.println(a.equals(b));

System.out.println(java.util.Arrays.equals(a, b));
```

Output:

```text
false
true
```

---

## Question 14

```java
int[] arr = new int[3];

System.out.println(arr[3]);
```

Result: ArrayIndexOutOfBoundsException.

---

## Question 15

```java
Object[] arr = new String[2];

arr[0] = 100;
```

Result: ArrayStoreException.

---

## Question 16

```java
int[][] a = {{1, 2}, {3, 4}};

int[][] b = a.clone();

b[0][0] = 100;

System.out.println(a[0][0]);
```

Output: 100

Explanation: Outer array copying is shallow.

---

## Question 17

```java
int[] arr = {10, 20, 30};

for (int value : arr) {

    value *= 2;
}

System.out.println(java.util.Arrays.toString(arr));
```

Output: [10, 20, 30]

---

## Question 18

```java
int[] arr = {10, 20, 30};

System.out.println(
        java.util.Arrays.binarySearch(arr, 25)
);
```

Output: -3

---

## Question 19

```java
int[] arr = {1, 2, 3};

System.out.println(
        java.util.Arrays.asList(arr).size()
);
```

Output: 1

---

## Question 20

```java
String text = "😀";

System.out.println(text.length());

System.out.println(
        text.codePointCount(0, text.length())
);
```

Output:

```text
2
1
```

---

# PART 9: COMMON MISTAKES AND BEST PRACTICES

| Common Mistake | Correct Approach |
|---|---|
| Comparing Strings using == | Use equals() |
| Calling equals() on null | Use Objects.equals() or null checks |
| Ignoring String method return value | Assign or use the returned result |
| Repeated String concatenation in loops | Use StringBuilder |
| Using StringBuffer unnecessarily | Use local StringBuilder |
| Assuming char equals visible character | Understand Unicode code points |
| Using unspecified byte encoding | Specify StandardCharsets.UTF_8 |
| Using split(".") for literal periods | Use split("\\.") |
| Assuming split preserves trailing empty values | Use a negative limit |
| Accessing arr[arr.length] | Use indexes below length |
| Calling arr.length() | Use arr.length |
| Assuming array assignment copies data | Use clone() or copyOf() |
| Assuming multidimensional clone is deep | Copy each relevant inner array |
| Binary search on unsorted data | Sort first |
| Using Arrays.asList(int[]) for boxing | Use Arrays.stream().boxed() |
| Ignoring empty arrays | Validate input before accessing arr[0] |
| Using int for potentially large sums | Use long where appropriate |
| Using double for money | Use BigDecimal |
| Building SQL with untrusted String concatenation | Use parameterized queries |
| Storing plaintext passwords | Use secure password hashing |

---

# PART 10: JAVA VERSION FEATURES

| Java Version | String and Array Related Features |
|---|---|
| Java 1.0 | String, StringBuffer, arrays |
| Java 5 | StringBuilder, enhanced for loop |
| Java 7 | String support in switch |
| Java 8 | StringJoiner, String.join(), streams |
| Java 9 | Compact Strings, Arrays.compare(), Arrays.mismatch(), invokedynamic concatenation |
| Java 11 | isBlank(), strip(), lines(), repeat() |
| Java 12 | indent(), transform(), StringBuilder.compareTo() |
| Java 15 | Text blocks, formatted(), stripIndent(), translateEscapes() |
| Java 21 | StringBuilder.repeat(), StringBuffer.repeat(), additional String search and splitting overloads |

---

# PART 11: PRACTICE ASSIGNMENTS

## Beginner Level

1. Reverse a String.
2. Check palindrome.
3. Count vowels and consonants.
4. Count digits in a String.
5. Remove whitespace.
6. Find character frequency.
7. Find maximum array element.
8. Find minimum array element.
9. Calculate array sum.
10. Reverse an array.

## Intermediate Level

11. Check anagram.
12. Find duplicate characters.
13. Find first non-repeating character.
14. Reverse sentence words.
15. Find longest common prefix.
16. Find second largest element.
17. Remove array duplicates.
18. Merge sorted arrays.
19. Implement binary search.
20. Rotate array by K positions.

## Advanced Level

21. Longest substring without repeating characters.
22. Longest palindromic substring.
23. Minimum window substring.
24. Group anagrams.
25. Implement KMP substring searching.
26. Maximum subarray sum.
27. Product of array except self.
28. Three Sum.
29. Trapping Rain Water.
30. Merge overlapping intervals.
31. Search in rotated sorted array.
32. Find median of two sorted arrays.
33. Implement heap sort.
34. Implement radix sort.
35. Maximum product subarray.
36. Find subarray sum equal to K.
37. Container With Most Water.
38. Rotate matrix by 90 degrees.
39. Spiral matrix traversal.
40. Set matrix zeros.

---

# PART 12: SELF-ASSESSMENT (100 MARKS)

| Section | Marks |
|---|---:|
| String fundamentals | 10 |
| String memory and immutability | 10 |
| String methods | 10 |
| StringBuilder and StringBuffer | 10 |
| Regex and text processing | 5 |
| Array fundamentals | 10 |
| Arrays utility methods | 10 |
| Searching and sorting | 10 |
| DSA techniques | 10 |
| Practical coding | 10 |
| Project-based explanation | 5 |
| Total | 100 |

## Performance Levels

| Score | Preparation Level |
|---|---|
| 90-100 | Excellent |
| 75-89 | Strong |
| 60-74 | Intermediate |
| 40-59 | Needs revision |
| Below 40 | Revisit fundamentals |

---

# PART 13: REVISION CHECKLIST

## String Fundamentals

- [ ] String definition
- [ ] String characteristics
- [ ] String creation methods
- [ ] String literal
- [ ] new String()
- [ ] String Constant Pool
- [ ] intern()
- [ ] String immutability
- [ ] String memory management
- [ ] Compact Strings
- [ ] UTF-16 and Unicode
- [ ] String hashCode()
- [ ] Compile-time concatenation
- [ ] Runtime concatenation

## String Comparison

- [ ] ==
- [ ] equals()
- [ ] equalsIgnoreCase()
- [ ] compareTo()
- [ ] compareToIgnoreCase()
- [ ] contentEquals()
- [ ] Objects.equals()

## String Methods

- [ ] length()
- [ ] charAt()
- [ ] substring()
- [ ] subSequence()
- [ ] concat()
- [ ] contains()
- [ ] startsWith()
- [ ] endsWith()
- [ ] indexOf()
- [ ] lastIndexOf()
- [ ] toUpperCase()
- [ ] toLowerCase()
- [ ] trim()
- [ ] strip()
- [ ] stripLeading()
- [ ] stripTrailing()
- [ ] isEmpty()
- [ ] isBlank()
- [ ] replace()
- [ ] replaceAll()
- [ ] replaceFirst()
- [ ] split()
- [ ] matches()
- [ ] toCharArray()
- [ ] getBytes()
- [ ] getChars()
- [ ] valueOf()
- [ ] copyValueOf()
- [ ] join()
- [ ] repeat()
- [ ] lines()
- [ ] chars()
- [ ] codePoints()
- [ ] codePointAt()
- [ ] codePointCount()
- [ ] hashCode()
- [ ] intern()
- [ ] format()
- [ ] formatted()
- [ ] regionMatches()
- [ ] transform()
- [ ] indent()
- [ ] stripIndent()
- [ ] translateEscapes()

## StringBuilder and StringBuffer

- [ ] Mutable character sequences
- [ ] Constructors
- [ ] Default capacity
- [ ] Capacity growth
- [ ] length() vs capacity()
- [ ] append()
- [ ] insert()
- [ ] replace()
- [ ] delete()
- [ ] deleteCharAt()
- [ ] reverse()
- [ ] setCharAt()
- [ ] setLength()
- [ ] ensureCapacity()
- [ ] trimToSize()
- [ ] substring()
- [ ] indexOf()
- [ ] lastIndexOf()
- [ ] appendCodePoint()
- [ ] repeat()
- [ ] toString()
- [ ] Thread safety
- [ ] String vs StringBuilder vs StringBuffer

## Text Processing

- [ ] StringTokenizer
- [ ] StringJoiner
- [ ] Collectors.joining()
- [ ] Regular expressions
- [ ] Pattern class
- [ ] Matcher class
- [ ] Email format validation
- [ ] Mobile format validation
- [ ] String formatting
- [ ] Text blocks

## Array Fundamentals

- [ ] Array definition
- [ ] Declaration
- [ ] Initialization
- [ ] Default values
- [ ] Array memory management
- [ ] Primitive arrays
- [ ] Reference arrays
- [ ] One-dimensional arrays
- [ ] Two-dimensional arrays
- [ ] Multidimensional arrays
- [ ] Jagged arrays
- [ ] Object arrays
- [ ] Array traversal
- [ ] Array covariance
- [ ] ArrayStoreException
- [ ] ArrayIndexOutOfBoundsException
- [ ] NegativeArraySizeException

## Array Copying

- [ ] Reference assignment
- [ ] clone()
- [ ] Arrays.copyOf()
- [ ] Arrays.copyOfRange()
- [ ] System.arraycopy()
- [ ] Shallow copy
- [ ] Deep copy

## Arrays Utility Class

- [ ] sort()
- [ ] parallelSort()
- [ ] binarySearch()
- [ ] equals()
- [ ] deepEquals()
- [ ] compare()
- [ ] compareUnsigned()
- [ ] mismatch()
- [ ] fill()
- [ ] copyOf()
- [ ] copyOfRange()
- [ ] toString()
- [ ] deepToString()
- [ ] hashCode()
- [ ] deepHashCode()
- [ ] asList()
- [ ] stream()
- [ ] spliterator()
- [ ] setAll()
- [ ] parallelSetAll()
- [ ] parallelPrefix()

## Searching and Sorting

- [ ] Linear search
- [ ] Binary search
- [ ] Bubble sort
- [ ] Selection sort
- [ ] Insertion sort
- [ ] Merge sort
- [ ] Quick sort
- [ ] Counting sort
- [ ] Heap sort concepts
- [ ] Stable sorting
- [ ] In-place sorting
- [ ] Time complexity
- [ ] Space complexity

## DSA Techniques

- [ ] Two pointers
- [ ] Fixed sliding window
- [ ] Variable sliding window
- [ ] Prefix sum
- [ ] Kadane's algorithm
- [ ] Hashing
- [ ] Boyer-Moore voting
- [ ] Dutch National Flag algorithm
- [ ] XOR technique
- [ ] Matrix operations

## Interview Preparation

- [ ] Complete all 50 coding programs
- [ ] Practice searching and sorting implementations
- [ ] Revise all 100 interview questions
- [ ] Solve 20 tricky output questions
- [ ] Complete 40 practice assignments
- [ ] Explain time and space complexity
- [ ] Explain Strings in Medi-Connect
- [ ] Explain Strings in PeopleDesk
- [ ] Explain arrays in Event Ticket Booking System
- [ ] Complete 100-mark self-assessment

---

# Interview Answer Strategy

For every technical question, explain:

1. Definition
2. Purpose
3. Internal working
4. Syntax
5. Practical Java example
6. Advantages and limitations
7. Time and space complexity, where relevant
8. Real-world project application

## Sample Interview Answer

Question: What is the difference between String, StringBuilder and StringBuffer?

Answer:

String is an immutable class used to represent fixed text. Its contents cannot change after creation.

StringBuilder is a mutable character sequence used for efficient text construction, especially when performing repeated modifications.

StringBuffer is also mutable but provides synchronization for its operations.

In my Java full-stack projects, I use String for user information, search keywords and API data. I use StringBuilder when constructing larger reports or dynamic messages.

StringBuffer is useful when a mutable character buffer genuinely needs to be shared between threads.

---

# Module 3 Summary

This module covers:

- String fundamentals
- String internal working
- String Constant Pool
- String immutability
- String memory management
- Important String methods
- StringBuilder
- StringBuffer
- StringTokenizer
- StringJoiner
- Regular expressions
- String formatting
- Text blocks
- Array fundamentals
- Array internal working
- Multidimensional arrays
- Jagged arrays
- Arrays utility methods
- Searching algorithms
- Sorting algorithms
- Two pointer technique
- Sliding window technique
- Prefix sum
- Kadane's algorithm
- Hashing
- 50 standalone coding programs
- 100 interview questions and answers
- 20 tricky output-based questions
- 40 practice assignments
- Spring Boot project examples
- Complete revision checklist

---

# Next Module

## Module 4: Exception Handling in Java

Upcoming Topics:

- Introduction to exceptions
- Exception hierarchy
- Throwable class
- Error vs Exception
- Checked exceptions
- Unchecked exceptions
- RuntimeException
- try keyword
- catch keyword
- finally keyword
- throw keyword
- throws keyword
- Multiple catch blocks
- Multi-catch
- Nested try blocks
- Exception propagation
- Custom exceptions
- Try-with-resources
- Suppressed exceptions
- Exception chaining
- Exception handling best practices
- Spring Boot global exception handling
- @ControllerAdvice
- @RestControllerAdvice
- @ExceptionHandler
- ResponseEntity
- ProblemDetail
- REST API error responses
- Practical coding programs
- 100 interview questions and answers
- Project-based examples
- Revision checklist

---

# End of Module 3
