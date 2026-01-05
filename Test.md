### 1. What is the main purpose of a REST API?
* A. Create desktop applications
* B. Provide secure user authentication
* **C. Allow communication between client and server over HTTP**
* D. Store data in memory

### 2. Which of the following is a REST constraint?
* A. Multi-threading
* **B. Statelessness**
* C. XML only format
* D. Persistent connection

### 3. In REST API design, which HTTP method is typically used to update a resource?
* A. GET
* B. POST
* **C. PUT**
* D. DELETE

### 4. What is a good practice for designing RESTful URIs?
* A. Use verbs like /createUser
* **B. Use nouns like /users**
* C. Include session IDs
* D. Use uppercase letters

### 5. Which layer in Spring Boot is responsible for business logic?
* A. Controller
* B. Repository
* C. Gateway
* **D. Service**

### 6. What tool can be used to test REST APIs manually?
* A. JMeter
* **B. Postman**
* C. Gradle
* D. Jenkins

### 7. What does the Repository layer do in a RESTful backend?
* A. Handles client requests
* **B. Manages data access**
* C. Routes URLs
* D. Displays HTML

### 8. Which tool is used for logging in Spring Boot applications?
* A. Prometheus
* B. Zipkin
* **C. SLF4J / Logback**
* D. JConsole

### 9. What is the main difference between a 'Checked Exception' and an 'Unchecked Exception' in Java ?
* A. Checked exceptions are checked at runtime, while unchecked are checked at compile time
* B. Checked exceptions only occur in I/O operations
* **C. Checked exceptions must be either caught or declared in the throws clause**
* D. Unchecked exceptions cannot be caught using a try-catch block

### 10. What happens if a 'finally' block and a 'try' block both contain a 'return' statement ?
* A. The method throws a RuntimeException at the point of the second return
* B. The return value from the try block is used, and the finally block is ignored
* C. A compile-time error occurs due to unreachable code
* **D. The return value from the finally block overrides the return value from the try block**

### 11. In Java Exception Handling, what is the 'try-with-resources' requirement for a resource to be managed automatically ?
* A. The resource must be a subclass of java.io.InputStream
* B. The resource must be declared as final or effectively final
* C. The class must override the finalize() method
* **D. The class must implement the java.lang.AutoCloseable interface**

### 12. Which is the preferred way to validate request data in a Spring Boot application ?
* A. Use JavaScript validation in the frontend only
* B. Validate data manually in the service layer
* **C. Use @Valid annotation with validation constraints in the request model**
* D. Use regular expressions directly in the controller

### 13. What is the result of calling Optional.ofNullable(null).orElseGet(() -> "Default") ?
* A. It returns null
* **B. It returns the string "Default"**
* C. It returns an empty Optional
* D. It throws a NullPointerException

### 14. Which of these interfaces is the root of the Java Collection Framework hierarchy (excluding Map) ?
* A. List
* B. ArrayList
* **C. Collection**
* D. Iterable

### 15. What happens if a programmer does not catch a RuntimeException ?
* A. The JVM will ignore it and continue
* B. The program will automatically restart the try block
* **C. The program will terminate and display a stack trace**
* D. The code will not compile

### 16. What is the preferred way to handle resource closing (like Database connections) since Java 7 ?
* A. Closing them manually in the 'finally' block
* B. Letting the Garbage Collector handle it
* **C. Using the Try-with-Resources statement**
* D. Calling System.gc() after the method ends

### 17. Which tool is commonly used in Java for dependency management and build automation ?
* A. Git
* B. Docker 
* C. npm
* **D. Maven**

### 18. When should you use a 'checked' exception versus an 'unchecked' exception ?
* A. Checked for everything to be safe
* B. It doesn't matter, they are the same at runtime
* C. Unchecked for everything
* **D. Checked for recoverable conditions; Unchecked for programming errors**


### 19. What is the 'Fail-Fast' principle in Java Collections ?
* **A. Iterators throw ConcurrentModificationException if the collection is modified during iteration**
* B. The compiler checks for errors before the code runs
* C. Methods return null immediately if an item is not found
* D. The collection crashes if you add too many items

### 20. Which design pattern is best for creating an object that should only have one instance throughout the application ?
* A. Observer Pattern
* B. Decorator Pattern
* C. Factory Pattern
* **D. Singleton Pattern**