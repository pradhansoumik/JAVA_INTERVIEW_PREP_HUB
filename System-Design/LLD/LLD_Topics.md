## LLD (Low-Level Design)

-  Software Design Principles
    - DRY
    - KISS
    - YAGNI
    - Curly Law
    - Premature Optimization
    - Boy Scout Rule
    - Code as a Maintainer
   
---

- UML Diagrams

    - Structural Diagrams
        - Class Diagram (IMP)
        - Object Diagram
        - Component Diagram
        - Deployment Diagram
        - Package Diagram
    - Behavioral Diagrams
        - Use Case Diagram
        - Sequence Diagram
        - State Machine Diagram
        - Activity Diagram
    - UML Class Diagram & Notations (IMP)
        - Class Representation
        - Visibility Markers
        - Attributes and Method System
        - Interface
        - Abstract Classes
        - Enumerations
    - Relationship Between Classes (IMP)
        - Association(USE-A)
        - Aggregation(HAS-A)
        - Composition(PART-OF/STRONG HAS-A)
        - Inheritance(IS-A)
        - Realization(IMPLEMENTS)
        - Dependency(DEPENDS-ON)

---

- SOLID Principles
    - S: Single Responsibility Principle (SRP)
    - O: Open/Closed Principle (OCP)
    - L: Liskov Substitution Principle (LSP)
    - I: Interface Segregation Principle (ISP)
    - D: Dependency Inversion Principle (DIP)

---

- Design Patterns
    - Creational Design Patterns
        - Singleton Pattern
        - Factory Method Pattern
        - Abstract Factory Pattern
        - Builder Pattern
        - Prototype Pattern
    - Structural Design Patterns
        - Adapter Pattern
        - Bridge Pattern
        - Composite Pattern
        - Decorator Pattern
        - Facade Pattern
        - Flyweight Pattern
        - Proxy Pattern
    - Behavioral Design Patterns
        - Observer Pattern
        - Strategy Pattern
        - Interpreter Pattern
        - Command Pattern
        - Chain of Responsibility
        - Mediator Pattern
        - State Pattern
        - Template Method
        - Visitor Pattern
        - Iterator Pattern
        - Memento Pattern

---

- Multithreading & Concurrency [Overall - Multithreading Chapter - Core Java]
  
  - Multithreading & Concurrency
    - Program, Process, and Thread
    - Cores in CPU
    - Context Switching
    - Multithreading
      - Concurrency vs Parallelism
      - Process vs Thread
      - Shared Memory vs Isolated Memory
      - Fault Tolerance & Isolation

  - Creating and Managing Threads
    - Implementing Multithreading - Different ways
      - Extending Thread Class, Runnable Interface, Callable Interface.
      - Runnable (direct, lambda)
      - Callable (Future, FutureTask)
    - Thread Life Cycle
      
  - Thread Pools & Executors
    - Executor Framework
    - Thread Starvation & Fairness
    - Thread Pooling
      - Fixed Thread Pool
      - Cached Thread Pool
      - Scheduled Thread Pool

  - Thread Safety and Synchronization
    - Thread Safety
    - Race Condition
    - Synchronization
      - Synchronized Block
      - Synchronized Method
    - Monitor Lock
    - Volatile Keyword
    - Atomic Variables

  - Locks & Synchronization Mechanisms
    - Locks & Mutex
    - Reentrant Locks
      - Cooperative Lock Expiry
      - tryLock() with Timeout
    - ReadWrite Locks
    - Semaphores

  - Deadlocks and Prevention techniques
    - Deadlock
    - Dining Philosophers Problem
    - Deadlock Prevention Techniques
    - Deadlock Handling Strategies
  - Producer-Consumer Problem

---

- Dependency Injection
  - Constructor Injection
  - Setter Injection
  - Interface Injection
  - Best Practices for Implementing Dependency Injection in Java
  - Framework Dependency Injection (DI) with Spring

---

- Exceptions & Error Handling
  - Exception Handling in Java
    - Types of Exceptions (Checked, Unchecked & Custom Exceptions)
    - Approaches to Handle Errors (Fail Fast & Fail Safe)
    
  - Building Resilient Systems
    - Robust System vs. Brittle System
    - Graceful Degradation Strategies
    - Retry Mechanisms (Possibility of DDoS due to Retry Mechanisms)
    - Circuit Breaker Pattern
    - Failover & Timeout Strategies

---

- Best Practices in LLD
  - All About APIs
    - API Design, Versioning, and Security
    - Advanced REST Principles
  - Database Design & Integration
    - ER Model
    - How to Design Tables from Requirements
    - DAO, Repository
  - How to Approach LLD Interview
    - Clarify Requirements
    - Identify Core Entities
    - Visualize Interaction Flow
    - Define Class Structures and Relationships
    - Define Core Use Cases and Methods
    - Apply Design Patterns
    - Handle Edge Cases
    - Class Diagram and Package Structure
    - Discuss Future Add-ons

---

- Common LLD Problems - Case Studies
  - Parking Lot System Design
  - Logging System Design
  - Pub/Sub System Design etc.