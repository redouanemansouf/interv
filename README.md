1. Java & Multithreading
1. Can you introduce yourself and briefly describe your recent project?
2. Why is multithreading critical in banking applications?
3. Which Java concurrency features have helped you in your recent projects?
4. What is the difference between HashMap and ConcurrentHashMap?
5. How does ConcurrentHashMap work before and after Java 8?
6. Can we make a HashMap thread-safe?
7. Why would you use ConcurrentHashMap instead of Collections.synchronizedMap()?
2. REST API & Exception Handling
8. An insurance application catches every exception and returns HTTP 200 with an error field in the response body. The monitoring dashboard always looks green. What is wrong with this approach, and how would you fix it?
9. A client submits an insurance claim in a valid format, but the insurance policy has already expired. Would you return HTTP 400, 422, or another status code?
10. When a request hits a Spring Boot REST API, many things happen before the controller method runs. Can you explain the complete flow from the incoming request to the JSON response?
11. A customer API uses @Valid on the request body. The customer contains an Address object, and the city field has @NotBlank. If the city is empty, will validation fail?
12. What is the purpose of ResponseEntity?
13. What is the difference between returning an object directly and returning it using ResponseEntity?
14. A service has 50 endpoints, and each controller catches its own exceptions and builds its own error response. How would you centralize exception handling?
15. Which Spring annotations would you use to implement global exception handling?
3. Microservices & Resilience
16. Your flight booking service calls a third-party airline API. One day, that API stops responding, and within minutes your entire service becomes unavailable, including endpoints that never call the airline API. What could be the reason, and how would you fix it?
17. Nowadays, many teams choose microservices by default. When would you recommend staying with a monolithic or modular monolithic architecture?
18. Twelve other teams consume your customer API. You need to replace the existing mobileNumber field with a new contact object containing countryCode and number. How would you introduce this change without breaking existing consumers?
4. JPA, Hibernate & Database
19. Your controller returns an Order JPA entity directly. The order contains a list of items, and each item has a reference back to the order. What happens when the order is converted to JSON?
20. How does Spring Boot convert a Java object into JSON when returning an API response?
21. A telecom application displays a customer's recharge history using page number and page size. Page 1 loads in 50 milliseconds, but page 5000 takes 8 seconds. What could be the reason, and how would you fix it?
22. You have implemented your REST controller and service classes. How would you implement the repository layer and communicate with the database?
23. When would you use built-in Spring Data JPA methods instead of writing custom queries?
5. Clean Code, SOLID & OOP
24. An e-commerce application has an OrderService class containing more than 3,000 lines of code. It validates orders, calculates prices, saves data, sends emails, and generates invoices. Every change breaks something else, and there are hardly any tests. How would you refactor this class?
25. Which SOLID principles are violated in this scenario?
26. Abstraction and encapsulation both seem to be about hiding something. What is the difference between them? Explain using a payment module example.
6. Maven & Gradle
27. Have you worked with Maven, Gradle, or both?
28. Which build tool do you prefer, and why?
29. What are the advantages and disadvantages of Maven and Gradle?
30. Does Maven provide any features that Gradle does not support?
7. AI-Assisted Development
31. How much do you use artificial intelligence in your daily development work?
32. How have you used AI to solve technical problems in your projects?
33. Do you write your code yourself, or do you mainly provide prompts to AI to generate the code?

2. Core Java
3. Can you explain the contract between equals() and hashCode()?
4. What happens if you override equals() but not hashCode()?
5. How does a HashSet determine which bucket to use?
6. Can a class containing a List field still be immutable?
7. How can you protect a mutable list inside an immutable class?
8. What is defensive copying?
9. If a List field is declared final, can you still modify its contents?
10. What are Java Records?
3. Multithreading & Concurrency
11. How does ExecutorService work internally?
12. How have you used ExecutorService in your project?
13. Within a single request, you need to call three independent services. How would you execute these calls in parallel?
14. When using CompletableFuture.supplyAsync() without providing an executor, which threads execute the tasks?
15. What is ForkJoinPool, and how does it work?
16. A Spring service contains a HashMap field and writes into it on every incoming request. Is this a good approach? Why?
17. How can you determine how many threads your Spring Boot application uses to serve HTTP requests?
4. Spring Boot & Dependency Injection
18. Do you prefer field injection or constructor injection? Why?
19. What are the advantages of constructor injection?
20. Two Spring beans of the same type match a single injection point. What happens during application startup?
21. How would you resolve ambiguity between two beans of the same type?
22. Two Spring beans depend on each other through constructor injection. How would you resolve this circular dependency without using @Lazy?
23. Can the service layer throw both checked and unchecked exceptions?
5. REST API & Performance
24. Your application calls three APIs in parallel, and each API takes 500 milliseconds. You want to release version V2 with better performance. How would you improve the response time?
25. How would you introduce a new version of an existing REST API?
26. What is caching, and how does it improve application performance?
27. How can Redis reduce database calls?
28. What is a read timeout in RestTemplate?
29. What happens if no read timeout is configured in RestTemplate?
30. What are the benefits of using RestTemplate?
6. Spring Data JPA & Database Optimization
31. What is the difference between CrudRepository, JpaRepository, and PagingAndSortingRepository?
32. What techniques would you use to optimize database queries in Spring Data JPA?
33. How would you implement pagination and sorting using Spring Data JPA?
34. What is database indexing, and how does it improve query performance?
35. A database table contains hundreds of millions of records. How would you implement indexing to improve search performance?
7. Microservices & Design Patterns
36. An Order Service must save an order in its database and publish a Kafka event reliably. Which design pattern would you use?
37. What is the Transactional Outbox Pattern?
38. What is the difference between the Saga Pattern and the Transactional Outbox Pattern?
39. Which microservices design patterns have you used in your projects?
40. What are the best practices for implementing retries?
41. How would you determine the appropriate maximum number of retries?
42. How would you implement a retry mechanism in Spring Boot?
43. In an e-commerce application, an order has been placed, payment has succeeded, and inventory has been deducted. However, the notification service fails to send emails to the customer and seller. How would you handle this situation?
44. Would you use the Saga Pattern when only the notification service fails after a successful payment and inventory update?
8. Java Stream API – Coding Questions
45. Given a list of integers, find the third-largest distinct number using the Java Stream API.
46. Given a list of integers containing duplicates, find all numbers whose frequency of occurrence is even.

2. Core Java
3. Can you explain the contract between equals() and hashCode()?
4. What happens if you override equals() but not hashCode()?
5. How does a HashSet determine which bucket to use?
6. Can a class containing a List field still be immutable?
7. How can you protect a mutable list inside an immutable class?
8. What is defensive copying?
9. If a List field is declared final, can you still modify its contents?
10. What are Java Records?
3. Multithreading & Concurrency
11. How does ExecutorService work internally?
12. How have you used ExecutorService in your project?
13. Within a single request, you need to call three independent services. How would you execute these calls in parallel?
14. When using CompletableFuture.supplyAsync() without providing an executor, which threads execute the tasks?
15. What is ForkJoinPool, and how does it work?
16. A Spring service contains a HashMap field and writes into it on every incoming request. Is this a good approach? Why?
17. How can you determine how many threads your Spring Boot application uses to serve HTTP requests?
4. Spring Boot & Dependency Injection
18. Do you prefer field injection or constructor injection? Why?
19. What are the advantages of constructor injection?
20. Two Spring beans of the same type match a single injection point. What happens during application startup?
21. How would you resolve ambiguity between two beans of the same type?
22. Two Spring beans depend on each other through constructor injection. How would you resolve this circular dependency without using @Lazy?
23. Can the service layer throw both checked and unchecked exceptions?
5. REST API & Performance
24. Your application calls three APIs in parallel, and each API takes 500 milliseconds. You want to release version V2 with better performance. How would you improve the response time?
25. How would you introduce a new version of an existing REST API?
26. What is caching, and how does it improve application performance?
27. How can Redis reduce database calls?
28. What is a read timeout in RestTemplate?
29. What happens if no read timeout is configured in RestTemplate?
30. What are the benefits of using RestTemplate?
6. Spring Data JPA & Database Optimization
31. What is the difference between CrudRepository, JpaRepository, and PagingAndSortingRepository?
32. What techniques would you use to optimize database queries in Spring Data JPA?
33. How would you implement pagination and sorting using Spring Data JPA?
34. What is database indexing, and how does it improve query performance?
35. A database table contains hundreds of millions of records. How would you implement indexing to improve search performance?
7. Microservices & Design Patterns
36. An Order Service must save an order in its database and publish a Kafka event reliably. Which design pattern would you use?
37. What is the Transactional Outbox Pattern?
38. What is the difference between the Saga Pattern and the Transactional Outbox Pattern?
39. Which microservices design patterns have you used in your projects?
40. What are the best practices for implementing retries?
41. How would you determine the appropriate maximum number of retries?
42. How would you implement a retry mechanism in Spring Boot?
43. In an e-commerce application, an order has been placed, payment has succeeded, and inventory has been deducted. However, the notification service fails to send emails to the customer and seller. How would you handle this situation?
44. Would you use the Saga Pattern when only the notification service fails after a successful payment and inventory update?
8. Java Stream API – Coding Questions
45. Given a list of integers, find the third-largest distinct number using the Java Stream API.
46. Given a list of integers containing duplicates, find all numbers whose frequency of occurrence is even.

Pasted text(20261222-183837).txtDocument
Java, Spring Boot & Microservices – Interview Questions
1. Project Experience
1. Can you introduce yourself and briefly describe your recent project?
2. Which design patterns are you using in your e-commerce project?
3. Which microservices design patterns have you implemented?
4. Can you explain a real-world use case of the Saga Pattern in your project?
2. Spring Boot
5. Do you use @Value or @ConfigurationProperties to read configuration values in your project?
6. How does Spring Boot auto-configuration work?
7. How does Spring Boot decide which beans to create and which ones to skip?
8. How can you disable a specific auto-configuration?
9. What is the purpose of the spring.autoconfigure.exclude property?
10. You want to use Jetty instead of Tomcat. You add the Spring Boot Starter Jetty dependency but forget to exclude Tomcat. Which server will start?
11. What is the difference between returning a plain object and returning a ResponseEntity from a REST controller?
12. A banking application fails to start because two beans have the same name. A teammate fixes the issue by setting spring.main.allow-bean-definition-overriding=true. Would you approve this pull request? Why?
13. Why do we use @Transactional?
14. What is the difference between @Transactional and the Saga Pattern?
3. Java Design Patterns
15. What is the Singleton Design Pattern?
16. What are the different ways to implement the Singleton Pattern in Java?
17. Which Singleton implementation would you recommend and why?
18. What are the real-world use cases of the Singleton Pattern?
19. What is the Builder Design Pattern?
20. When should you use the Builder Pattern?
4. Java Multithreading & Collections
21. What is the difference between StringBuffer and StringBuilder?
22. Two threads are building a shared message. Would replacing StringBuilder with StringBuffer guarantee that the final message is correct?
23. What is the difference between HashMap and ConcurrentHashMap?
24. How does ConcurrentHashMap achieve thread safety internally?
25. How can you make an ArrayList thread-safe?
26. What is CopyOnWriteArrayList?
27. How can you make a HashMap thread-safe?
28. Why would you use ConcurrentHashMap instead of Collections.synchronizedMap()?
5. Microservices Architecture
29. A team migrates a monolithic application into 12 microservices. However, every release still requires all 12 services to be deployed together, and a single change affects five services. What went wrong?
30. Microservice A depends on B, and B depends on C. Microservice C becomes unavailable. How would you handle this situation?
31. When should you use synchronous communication between microservices?
32. When should you use asynchronous communication between microservices?
33. Can you provide real-world examples of synchronous communication using Feign Client and asynchronous communication using Kafka?
34. In a food delivery application, a payment success event is processed twice, and the restaurant receives the same order twice. How would you prevent duplicate processing?
6. SOLID Principles & Best Practices
35. Can you explain the five SOLID principles with practical examples from your projects?
36. How have you applied the Single Responsibility Principle in your project?
37. How have you applied the Open/Closed Principle in your project?
38. How have you applied the Liskov Substitution Principle in your project?
39. How have you applied the Interface Segregation Principle in your project?
40. How have you applied the Dependency Inversion Principle in your project?
41. Apart from SOLID principles, what Java and Spring Boot development best practices do you follow?
7. Spring Security, JWT & OAuth 2.0
42. You have a REST API without any security. How would you secure it from scratch?
43. How would you implement JWT authentication in a Spring Boot application?
44. What is a JWT token?
45. What are the three components of a JWT token?
46. What does Bearer mean in the HTTP Authorization header?
47. What is OAuth 2.0?
48. How have you used Keycloak in your project?
49. You need to build a backend application with user registration and login functionality. How would you design and implement it from scratch?
50. How would you securely store user passwords in a database?
51. How would you authenticate users during login?
8. Docker, Kubernetes & CI/CD
52. How would you deploy a Spring Boot application from scratch?
53. How would you scale your application to support a large number of users?
54. How do you use Docker and Kubernetes in your deployment process?
55. How does your CI/CD pipeline work?
56. How do you use Argo CD in your deployment process?
9. Git & AI-Assisted Development
57. How do you resolve Git merge conflicts?
58. Do you use AI tools to help resolve Git conflicts?
10. Performance Optimization & Troubleshooting
59. Your REST endpoints initially responded in 5–10 milliseconds. Suddenly, they take 5–10 seconds. How would you investigate and resolve this performance issue?
60. How would you identify whether a performance issue comes from the database, application code, or external services?
61. Which monitoring tools and techniques would you use to investigate slow API responses?
11. Spring Cache & Redis
62. Your Spring Boot application does not currently use caching. How would you implement caching from scratch?
63. How would you integrate Redis with Spring Boot?
64. An e-commerce application caches a product's price of €1,000. The price is updated in the database to €1,500. How would you ensure customers do not receive the outdated cached price?
65. How would you keep the cache consistent with the database?
66. How would you use @CachePut to update cached data?

1. Exception Handling
1. Can you introduce yourself and briefly describe your recent project?
2. What is the difference between checked and unchecked exceptions?
3. What is the difference between an Error and an Exception?
4. Can we create custom exceptions in Java?
5. How would you implement a custom OrderNotFoundException in an e-commerce application?
6. How would you preserve the original exception when throwing a custom exception?
2. Java OOP
7. Since Java 8 interfaces support default methods, why do we still need abstract classes?
8. What is the difference between an abstract class and an interface?
9. Can an interface have a constructor?
10. When would you choose an abstract class instead of an interface?
11. What does the final keyword mean when applied to a class, method, or variable?
12. Can you overload a final method?
13. Can you declare a final field without initializing it immediately?
14. What is a blank final variable?
15. If a list is declared final, can you still add or remove elements?
16. Can you override a static method in Java?
17. What happens when a child class declares the same static method as its parent?
18. Can you override a private method? Why?
19. Why is the traditional main() method declared static?
20. What is the difference between an IS-A and a HAS-A relationship?
21. In a logistics application, a junior developer creates a Truck class that extends an Engine class to reuse its start() method. Would you approve this design?
22. When should you prefer composition over inheritance?
23. In a retail application, an OrderService creates an EmailSender using the new keyword. Now the application also needs to support SMS notifications. How would you redesign it?
24. What is the difference between int and Integer?
25. When should you use primitive types instead of wrapper classes?
3. REST API & Spring MVC
26. What makes an API RESTful?
27. Is every API that returns JSON considered a REST API?
28. What is the difference between @Controller and @RestController?
29. What is the purpose of @ResponseBody?
30. How does Spring Boot convert a Java object into a JSON response?
31. What is RestTemplate?
32. A client retries the same HTTP request three times after a timeout. Is this safe for PUT and POST requests?
33. A GET API searches for an order by ID but finds nothing. Would you return HTTP 404 or HTTP 200 with an empty body?
34. What is the purpose of @ExceptionHandler?
35. What is the difference between @ControllerAdvice and @RestControllerAdvice?
36. What is the difference between PUT and PATCH?
37. You are building a hotel search API with filters for city, dates, and price range. How would you design the URL and retrieve these parameters?
38. Which Spring annotation would you use to retrieve query parameters?
39. Your REST API returns a very large response. How would you return the results page by page?
40. You are implementing a Create Order API for a food delivery application. Which HTTP status code should you return when the order is successfully created?
41. When would you return ResponseEntity instead of returning an object directly?
4. Spring Security
42. What is the difference between authentication and authorization?
5. Unit Testing & Mockito
43. Have you implemented unit tests in your projects?
44. What is the purpose of the @Mock annotation?
45. In a banking application, the Create Account API must return HTTP 400 when the mobile number is missing. How would you test this scenario?
46. How would you test a REST controller while mocking its service layer?
6. Spring AOP
47. What is Aspect-Oriented Programming (AOP)?
48. What are the practical use cases of AOP in Spring?
49. How does Spring apply aspects to beans?
7. AWS & Docker
50. Have you worked with Docker or application deployment?
51. What is AWS?
52. Which AWS services have you used in your projects?
53. What is Docker, and what is its purpose?
8. Microservices Architecture
54. What is microservices architecture?
55. Is microservices architecture always the best choice?
56. When would you choose a monolithic architecture instead of microservices?
57. When would you recommend microservices architecture?
58. How would you migrate an existing monolithic application to microservices?
59. Should each microservice have its own database, or should all microservices share a database?
60. Why should microservices have independent databases?
9. Git & Maven
61. Which Git commands do you use in your daily development work?
62. What is git rebase?
63. How do you resolve Git merge conflicts?
64. Have you worked with Maven or Gradle?
65. What is the difference between mvn clean and mvn install?
10. Kafka & Asynchronous Communication
66. What is Kafka, and what is its purpose?
67. What are the real-world use cases of Kafka?
68. Why do we need asynchronous programming?
69. How can asynchronous programming improve application performance?
70. You need to call three APIs: A, B, and C. API B depends on the result of A, and API C depends on the result of B. Can you execute these calls asynchronously? Can you execute them in parallel?
71. Can you provide real-world scenarios where asynchronous programming is useful?
