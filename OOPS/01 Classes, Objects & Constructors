# Classes, Objects and Constructors in Java

## 1. Class

A **class** is a blueprint or template used to create objects. It defines the data (variables) and behaviour (methods) that objects can have.

### Syntax

```java
class Student {
    String name;
    int rollNumber;

    void study() {
        System.out.println(name + " is studying");
    }
}
```

### Important Points

- A class is declared using the `class` keyword.
- Instance variables represent an object's state.
- Instance methods define an object's behaviour.
- Defining a class does not create individual objects.

## 2. Object

An **object** is an instance of a class. It has state and behaviour and is used to access the class's instance members.

### Object Creation

```java
Student s1 = new Student();
```

| Component | Meaning |
|---|---|
| `Student` | Reference variable type |
| `s1` | Reference variable |
| `new` | Creates a new object |
| `Student()` | Constructor invocation |

### Example

```java
class Student {
    String name;
    int rollNumber;

    void display() {
        System.out.println(name + " " + rollNumber);
    }
}

public class Main {
    public static void main(String[] args) {
        Student s1 = new Student();

        s1.name = "Malik";
        s1.rollNumber = 101;

        s1.display();
    }
}
```

**Output**

```text
Malik 101
```

### Multiple Objects

```java
Student s1 = new Student();
Student s2 = new Student();

s1.name = "Malik";
s2.name = "Rahul";
```

Each object has its own copy of instance variables. Changing `s1.name` does not change `s2.name`.

### Default Values of Instance Variables

| Data Type | Default Value |
|---|---|
| `byte`, `short`, `int`, `long` | `0` |
| `float`, `double` | `0.0` |
| `char` | `'\u0000'` |
| `boolean` | `false` |
| Reference types, such as `String` | `null` |

**Note:** These defaults apply to instance variables and static fields, not to local variables.

## 3. Constructor

A **constructor** is a special class member used to initialize an object when it is created.

### Rules of Constructors

- The constructor name must match the class name.
- A constructor has no return type, not even `void`.
- It is invoked during object creation.
- Constructors can be overloaded.
- Constructors are not inherited and cannot be overridden.
- A constructor can have access modifiers such as `public`, `protected`, or `private`.

### Example

```java
class Student {
    String name;

    Student() {
        name = "Unknown";
    }
}
```

```java
Student s1 = new Student();
System.out.println(s1.name);
```

**Output**

```text
Unknown
```

## 4. Types of Constructors

### A. Default Constructor

If a class declares no constructor, the Java compiler provides a default no-argument constructor.

```java
class Student {
    String name;
}
```

```java
Student s1 = new Student();
```

The `name` field is initialized to `null`.

**Important:** If you declare any constructor yourself, the compiler does not automatically provide the default constructor.

### B. No-Argument Constructor

A constructor explicitly defined by the programmer without parameters.

```java
class Student {
    String name;

    Student() {
        name = "Malik";
    }
}
```

### C. Parameterized Constructor

A constructor that accepts parameters to initialize object data.

```java
class Student {
    String name;
    int rollNumber;

    Student(String name, int rollNumber) {
        this.name = name;
        this.rollNumber = rollNumber;
    }
}
```

```java
Student s1 = new Student("Malik", 101);
```

## 5. `this` Keyword

The `this` keyword refers to the current object.

It is commonly used to distinguish instance variables from constructor parameters with the same name.

```java
class Student {
    String name;

    Student(String name) {
        this.name = name;
    }
}
```

- `this.name` refers to the instance variable.
- `name` refers to the constructor parameter.

### What Happens Without `this`?

```java
Student(String name) {
    name = name;
}
```

Both references point to the parameter. The instance variable remains unchanged and retains its default value, `null`.

## 6. Constructor Overloading

Constructor overloading means defining multiple constructors in the same class with different parameter lists.

```java
class Student {
    String name;
    int age;

    Student() {
        this("Unknown", 0);
    }

    Student(String name) {
        this(name, 0);
    }

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

```java
Student s1 = new Student();
Student s2 = new Student("Malik");
Student s3 = new Student("Rahul", 21);
```

### Rules

- Parameter count, parameter types, or parameter order can differ.
- Changing only parameter names does not create a new overload.
- Constructors cannot be overloaded by return type because constructors have no return type.

## 7. Constructor Chaining

Constructor chaining means calling one constructor from another.

### A. Using `this()`

Calls another constructor in the same class.

```java
class Student {
    Student() {
        this("Malik");
        System.out.println("Default");
    }

    Student(String name) {
        System.out.println(name);
    }
}
```

**Output**

```text
Malik
Default
```

The parameterized constructor executes first. Then execution returns to the no-argument constructor.

### B. Using `super()`

Calls a constructor of the direct parent class.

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
```

**Output**

```text
Parent constructor
Child constructor
```

### Constructor Chaining Rules

- Traditionally, `this()` or `super()` must be the first statement in a constructor.
- You cannot explicitly call both `this()` and `super()` in the same constructor.
- If neither is explicitly used, Java generally inserts an implicit `super()` call when applicable.
- The selected parent constructor must be accessible and available.

## 8. Constructor vs Method

| Constructor | Method |
|---|---|
| Initializes an object | Performs an operation |
| Name matches the class name | Can have any valid method name |
| Has no return type | Declares a return type, including `void` |
| Invoked during object creation or through constructor chaining | Called through a method invocation |
| Cannot be overridden | Instance methods can be overridden |

### Important Example

```java
class Student {
    Student() {
        System.out.println("Constructor");
    }

    void Student() {
        System.out.println("Method");
    }
}
```

`Student()` is the constructor, whereas `void Student()` is a method.

## 9. Important Interview Questions

1. What is a class in Java?
2. What is an object?
3. What is the difference between a class and an object?
4. What is a constructor?
5. What is the difference between a default constructor and a no-argument constructor?
6. When does the compiler provide a default constructor?
7. Can constructors be overloaded?
8. Can constructors be overridden?
9. Why does a constructor have no return type?
10. What is the difference between `this` and `this()`?
11. What is the difference between `this()` and `super()`?
12. Can a constructor be private?
13. What happens when a constructor is not defined?
14. What is constructor chaining?
15. What happens if `this()` is used after another statement?

## 10. Key Takeaways

- A class is a blueprint; an object is its instance.
- Instance variables store the state of each object.
- Constructors initialize objects.
- The compiler provides a default constructor only when no constructor is declared.
- `this` refers to the current object.
- `this()` calls another constructor in the same class.
- `super()` calls a parent-class constructor.
- Constructor overloading requires different parameter lists.

## Language

Java

## Objective

Build a strong foundation in Java classes, objects, and constructors for advanced OOP concepts, Spring Boot development, and technical interviews.
