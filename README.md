
# 📘 Interview Questions Bank

A **community-driven collection of interview questions** for:

- **Java**
- **Spring & Spring Boot**
- **Microservices**
- **Databases & SQL**
- **DevOps & Cloud**
- **Security (JWT)**
- **Concurrency & Multithreading**
- **Coding & Programs**
- **Difference-Based Questions**

This repository is intended for **interview preparation**, **revision**, and **real-world scenario discussions**.

---

## 📑 Table of Contents

1. [Java Core & Advanced](#java-core--advanced)
2. [Java 8, 11 & 17 Features](#java-8-11--17-features)
3. [Java Streams & Collections](#java-streams--collections)
4. [Concurrency & Multithreading](#concurrency--multithreading)
5. [Spring & Spring Boot](#spring--spring-boot)
6. [JPA & Hibernate](#jpa--hibernate)
7. [Microservices & Design Patterns](#microservices--design-patterns)
8. [Security – JWT & Spring Security](#security--jwt--spring-security)
9. [REST & API Design](#rest--api-design)
10. [Databases & SQL](#databases--sql)
11. [DevOps & Cloud](#devops--cloud)
12. [SOLID Principles](#solid-principles)
13. [Difference-Based Questions](#difference-based-questions)
14. [Coding Questions](#coding-questions)
15. [Programs / Hands-on Problems](#programs--hands-on-problems)
16. [Project & Scenario-Based Questions](#project--scenario-based-questions)
17. [Frontend / React (Basics)](#frontend--react-basics)

---

## Java Core & Advanced

1. What is a functional interface?
2. Can one functional interface extend another functional interface?
3. Methods inside a functional interface.
4. Difference between method overloading and method overriding.
5. What is ThreadLocal?
6. What is immutable class?
7. How to make a class immutable if it contains a Map?
8. Why do we need `equals()` and `hashCode()`?
9. What happens if we use a mutable object as a key in HashMap?
10. Can we override a null key in HashMap?
11. What is deep cloning and shallow cloning?
12. Can we use two `main()` methods in one class?
13. How to create a singleton class other than enum?
14. If a singleton object needs to be sent over the network, how to maintain singleton behavior?
15. What is memory leak? How to detect and resolve it?
16. What is metaspace in Java 8?
17. What is try-with-resources?
18. What is AutoCloseable?
19. Internal working of HashMap.
20. Hash collision in HashMap.
21. What exactly changed in HashMap in Java 8 (treeified buckets)?
22. How ConcurrentHashMap works internally?
23. What is persistence context?
24. What is CascadingType?
25. What is JPQL?
26. What is Data JPA?

---

## Java 8, 11 & 17 Features

1. What are Java 8 features?
2. In-memory optimizations introduced in Java 8.
3. What evolved in Java 11 related to Garbage Collector?
4. Internal working of G1 Garbage Collector.
5. What are Java 17 features?

---

## Java Streams & Collections

1. Difference between `map()` and `flatMap()`.
2. Difference between `reduce()` and `collect()`.
3. Reverse a string using Stream API.
4. Count occurrence of each character using streams.
5. Find duplicate characters using streams.
6. Find 3rd maximum salary using streams.
7. Traverse two lists without loops.
8. Find vowels count from a string.
9. Find even and odd numbers and return two lists.
10. Find second largest number in an array.
11. Fibonacci series program.
12. Count occurrence of numbers in an array.
13. Remove duplicates from ArrayList.

---

## Concurrency & Multithreading

1. Difference between synchronization and locking.
2. What is synchronized and Lock?
3. Difference between Callable and Runnable.
4. If 4 threads access the same file at the same time, what happens?
5. How to collect responses using threads?
6. How to execute multiple APIs within a fixed time limit?
7. Difference between CompletableFuture and WebClient.

---

## Spring & Spring Boot

1. What are the features of Spring Boot?
2. Difference between `@Autowired` and `@Bean`.
3. Difference between Bean and Object.
4. How Spring Boot reads configuration from `application.properties`.
5. How to read configuration from an external properties file.
6. What is `@PropertySource`?
7. What is `@Conditional` and when to use it?
8. What are `@Primary` and `@Qualifier`?
9. What is Spring Boot Actuator and how to implement it?
10. What is caching in Spring Boot?
11. How to handle global exception in Spring Boot?
12. What is `@CrossOrigin`?
13. Spring Profiles and use cases.
14. How Spring handles circular dependency?
15. Prototype bean injected into singleton – what happens?
16. How to use prototype bean inside singleton?
17. What is singleton scope in Spring Boot?

---

## JPA & Hibernate

1. Hibernate caching.
2. Lazy loading (O2O, M2M mappings).
3. LazyInitializationException and how to resolve it.
4. Transaction management in Spring Boot.
5. How to manage transactions in production.
6. Scenario 1: Two tables in one database.
7. Scenario 2: Two tables in two databases.

---

## Microservices & Design Patterns

1. What is microservices architecture?
2. How microservices communicate with each other?
3. What is Circuit Breaker?
4. Circuit Breaker states (Open, Closed, Half-Open).
5. How to configure Circuit Breaker using Resilience4j.
6. What is Fault Tolerance?
7. What is Saga design pattern?
8. Difference between stateless and stateful services.
9. How to handle service failure in microservices?
10. How to track requests from Service A to Service C?
11. If Service B cannot communicate with Service C, how to debug?
12. Difference between synchronous and asynchronous communication.

---

## Security – JWT & Spring Security

1. What is JWT?
2. How to implement JWT token?
3. How to validate JWT token?
4. Minimum and maximum expiration time in JWT.
5. Where is expiration stored in JWT?
6. What is refresh token?
7. How to invalidate JWT token?
8. How third-party APIs generate and validate JWT?
9. Difference between authentication and authorization.
10. How to restrict application access from multiple browsers/sessions?
11. How to implement security in Spring Boot?

---

## REST & API Design

1. What are HTTP headers?
2. Difference between PUT and PATCH.
3. Can POST be used for update? Why PUT exists?
4. Difference between `@PathVariable`, `@RequestParam`, `@PathParam`, `@QueryParam`.
5. How to convert JSON ↔ XML in REST.
6. How to write delete mapping.
7. How to call APIs from JavaScript.
8. How to call external APIs from Java.
9. How to apply rate limiting on API or API Gateway.

---

## Databases & SQL

1. For each department, find highest paid employee.
2. Find second highest salary.
3. SQL LIKE query example (Rita%).
4. Display records from 100 to 200 without WHERE clause.

---

## DevOps & Cloud

1. DevOps role in your project.
2. Cloud usage (Azure / Terraform).
3. How to debug production issues.
4. Logging and monitoring strategies.

---

## SOLID Principles

1. Explain SOLID principles with real-time Java examples.
2. Default method in interface – purpose and SOLID principle mapping.

---

## Difference-Based Questions

- Callable vs Runnable  
- Comparator vs Comparable  
- HashMap vs ConcurrentHashMap  
- SynchronizedMap vs ConcurrentHashMap  
- map() vs flatMap()  
- reduce() vs collect()  
- PUT vs PATCH  
- Stateless vs Stateful services  
- Synchronization vs Lock  
- @Autowired vs @Bean  
- Bean vs Object  
- Authentication vs Authorization  

---

## Coding Questions

1. First non-repeated character in a string.
2. All combinations of string input "abc".
3. Domain Driven Design.
4. Difference between join point and pointcut.
5. If(Boolean) vs Boolean.TRUE.equals().
6. Production transaction failure debugging.
7. Show students with max marks per class (Java only).

---

## Programs / Hands-on Problems


1. Find duplicate characters using streams
2. Find vowels count
3. Traverse two lists without loops
4. Find 3rd highest number from list.
5. Top 2 employees by highest salary per department.
6. Sort employees by salary from Map<String, Employee>.
7. Remove duplicates from ArrayList.
8. Find Anagram strings.


## Project & Scenario-Based Questions

1. Explain your current project.
2. End-to-end development responsibility.
3. No-DB project explanation.
4. High-performance UI for Employee–Course (M2M).
5. Client interaction experience.
6. Why this role suits your profile?
7. Joining availability and total experience.

Frontend / React (Basics)

1. How form validation is performed in React.
2. How DOM elements are rendered.
3. How APIs are called from UI
