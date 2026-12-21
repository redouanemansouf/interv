
1. Java Concurrency & Multithreading
Can you introduce yourself and describe your recent project briefly?

What can you do with a CompletableFuture that is hard to do with a plain Future?

If you call get() on a Future and the task is stuck forever, what will happen to the calling thread, and how would you protect it?

You need prices from three services in parallel, and you want the total only when all three responses are available. How would you implement this using CompletableFuture?

In a banking application, the statement download API creates a new thread for every request to generate a PDF. At month-end, the server crashes with an OutOfMemoryError: unable to create new native thread. What is happening, and how would you fix it?

How does ConcurrentHashMap remain thread-safe and fast when multiple threads use it?

Why not simply wrap a HashMap with Collections.synchronizedMap()?

A food delivery application allows a coupon to be used only 100 times. The counter is stored in an AtomicInteger. The code first checks whether the count is below 100 and then increments it. Under heavy load, can more than 100 orders receive the coupon?

How does AtomicInteger remain thread-safe without using locks?

We already have the synchronized keyword. Why do we need ReentrantLock?

An external SIM verification API allows only five concurrent calls. Your application has 50 worker threads calling this API, and many requests are rejected. How would you limit concurrent calls?

2. Serialization & Deserialization
Have you used serialization and deserialization in your projects?

An Order object contains a list of Item objects, and each Item references the Order. How would you serialize these objects into JSON without causing infinite recursion?

3. Spring Data JPA & Hibernate
You are using saveAll() in Spring Data JPA to insert 100,000 records, but it takes around 40 minutes. How would you improve performance?

Have you worked with optimistic and pessimistic locking?

What is the difference between optimistic and pessimistic locking, and when would you choose each?

Have you ever fixed an N+1 problem in your project?

What is the N+1 problem, and how did you solve it?

4. Spring Transactions
An e-commerce order service has a transactional method that saves an order and publishes an OrderPlaced event to Kafka. A later operation fails, and the database transaction rolls back, but the Kafka event has already been published. How would you avoid this problem?

Many teams annotate their read methods with @Transactional(readOnly = true), believing that it makes SQL queries faster. Does it actually improve SQL performance? What does it change internally?

What is the difference between using @Transactional and the Saga pattern?

5. Spring Scheduling
22. Your application has three @Scheduled jobs: a report job, a cleanup job, and a reminder job. One day, the report job hangs because of a slow external API call, and the other two jobs stop running. What is the reason, and how would you solve it?

6. Microservices & System Design
What is a Service Mesh, and what does it provide that libraries inside your application do not?

Would you always choose a microservices architecture over a monolithic architecture? Why or why not?

Would you choose a separate database for each microservice or a shared database?

In which scenarios would you accept two microservices sharing the same database?

In an e-commerce application, the order tables are used both for placing orders and for administrative searches with multiple filters, such as date, city, status, and amount. Searches are slow and are also affecting order creation performance. How would you redesign this system?

7. Project Experience & Design Patterns
Which feature in your current project would you like to redesign, and why?

How would you redesign that feature?

Do you think your current project is not utilizing Java, Spring Boot, or microservices design patterns effectively?

Which design patterns are you currently using in your project?

Do you think your current project needs improvements in coding practices?

Which specific coding practices would you improve in your current project?

8. Artificial Intelligence & Software Engineering
Are you currently using AI to generate code, or are you writing code yourself?

How do you use AI in your daily development activities?

Have you connected your project ecosystem, such as Jira and Slack, to AI using MCP servers?

If AI generates most of your code based on your prompts, would you consider yourself a prompt engineer or still a software engineer?

What responsibilities of a software engineer still require human involvement when AI generates the code?

 
