Github repo: https://github.com/SHAFE1N/OPEN-BOOK-LONG-CT

#### Name       : Shahrier Mokammel     
#### Student Id : IT24050

# Spring Boot

Topics covered: Framework, JPA, Annotation, Dependency Injection, IoC, JDBC, REST API.


## Q1. Framework

### Issues

1. Missing @SpringBootApplication meaning Spring Boot will neither auto-configure nor scan for
   components. As a result no configuration is carried out and no beans are recognised.
2. The class SpringApplication (org.springframework.boot.SpringApplication) is not imported so
   it cannot compile.
3. Further to this, args is not passed to run() so command line arguments are not recognised.


### Solution

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;


@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

## Q2. Annotation (stereotypes)
### Issues

OrderService is annotated with @Repository. However, it is in fact part of the service layer and
should be @Service. (@Repository also enables the conversion of persistence related exceptions,
which is not appropriate for a service class).

Furthermore, OrderRepository is not annotated so Spring does not recognise it as a bean. This is
why an attempt to Autowire it results in an UnsatisfiedDependencyException /
NoSuchBeanDefinitionException.

### Solution

```java
@Service
public class OrderService {
    private final OrderRepository orderRepository;
    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }
    public List findAll() {
        return orderRepository.findAll();
    }
}

@Repository
public class OrderRepository {
    public List findAll() { return new ArrayList<>(); }
}
```

I also changed to using constructor injection as this is advised (as it allows final fields and is
more easily testable).

## Q3. Dependency Injection

### Issue

A NullPointerException occurs when the bean is instantiated.

### Explanation

Spring first instantiates the object (executing its constructor) and then populates the
@Autowired fields. Therefore, within the constructor, before gateway has been injected, the
gateway-init() method is executed and gateway is still null.

### Solution 1 – Constructor injection

```java
@Service
(public class PaymentService {
    private final PaymentGateway gateway;
    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        gateway.init();
    }
})
```

### Solution 2 – Lifecycle callback

```java
@Service
(public class PaymentService {
    @Autowired
    private PaymentGateway gateway;
    @PostConstruct
    public void init() {
        gateway.init();   // runs after injection is finished
    }
})
```

## Q4. Dependency Injection – Ambiguity

### Exception

NoUniqueBeanDefinitionException (encapsulated in an UnsatisfiedDependencyException) is raised
and the app cannot start up.

### Reason

As both EmailNotifier and SmsNotifier are beans of type Notifier Spring is unable to determine
which to provide for AlertService.

### Solution 1 – @Primary

```java
@Component
@Primary
public class EmailNotifier implements Notifier { ... }
```

### Solution 2 – @Qualifier

```java
public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
    (    this.notifier = notifier;)
}
```

Alternatively, you can name the parameter emailNotifier. Furthermore, if required, you could
injection a List to include all beans.

## Q5. IoC

### Bean configuration

ReportService instantiates its own AppConfig object and manually invokes the dataSource()
factory method. Therefore, Spring is not used to provide the bean.

### Why this is an issue

By doing this Spring’s container is not used. Consequently the bean is not the Spring-managed
singleton. In addition, a new HikariDataSource (connection pool) is instantiated for every
invocation.

The container is therefore unable to control the lifecycle (initialisation and closure) of the bean,
nor add proxies. Also, the bean cannot be shared between other beans.

Finally, it is not easy to test or replace as the dependency is hard-coded.

### Solution

Allow Spring to inject the bean.

```java
@Service
(public class ReportService {
    private final DataSource dataSource;
    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }
    public void run() {
        // use dataSource
    }
})
```

## Q6. JPA

### Entity

### Issues

1. There is no @Id annotation for id. All entities require a primary key. If this is not provided
   Hibernate will raise an error stating that ‘No identifier specified for entity’.
2. No semicolon following private String email (syntax error).
3. No @GeneratedValue so the id is not automatically generated. This is necessary if the database
   is to be responsible for this.
4. No getters and setters so external access and assignment of data is not possible. Also, there
   are no imports for jakarta.persistence..

### Solution

```java
import jakarta.persistence.*;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    @Column(name = "email")
    private String email;
    public Student() {}
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

## Q7. JPA

### Repository

### Issues

1. The repository is incorrectly defined as a class which extends another. Spring Data
   repositories should be interfaces.
2. The generic types for JpaRepository must include both the entity and id types. For example,
   JpaRepository.
3. findByNameAndAge() has two properties mentioned in the method name but only one argument. As
   such, there should be one argument for each property.
4. Student does not contain an age field so a derived query cannot be formed. Age must be added
   to the entity.
5. @Repository is redundant for Spring Data interfaces as they are automatically recognised.

### Solution

```java
public interface StudentRepository extends JpaRepository {
    List findByNameAndAge(String name, int age);
}
```

Add a private int age variable (and associated getter and setter) to Student.

## Q8. JDBC

### Issues

1. Security – SQL injection occurs as the city variable is directly appended to the query. For
   example, an attacker could enter ' OR '1'='1 which would alter the query.
2. Resource usage – Connections, Statements and ResultSet objects are never closed and so
   connections are leaked.

### Solution – Use PreparedStatement and try-with-resources

```java
public List getNames(String city) throws SQLException {
    (    String sql = "SELECT name FROM users WHERE city = ?";)
    List names = new ArrayList<>();
    (    try (Connection conn = DriverManager.getConnection(url, user, pass);
    PreparedStatement ps = conn.prepareStatement(sql)) {
        ps.setString(1, city);
        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }
    return names;)
}
```

Or alternatively, JdbcTemplate can be used:

```java
public List getNames(String city) {
    return jdbcTemplate.queryForList(
    "SELECT name FROM users WHERE city = ?", String.class, city);
}
```

## Q9. REST API

### Controller

### Issues

1. Incorrect annotation – @Controller rather than @RestController. With @Controller Spring
   interprets the returned User as the name of a view and attempts to locate and display a template.
   Instead, @RestController (or @ResponseBody) should be applied.
2. No @PathVariable annotation for getUser(Long id) so the {id} in the URL /api/users/5 is not
   associated with the method parameter. As a result the parameter is either null or not a match.
3. No @RequestBody annotation for create(User user) so the JSON is not converted to a User
   object. Instead, Spring attempts to perform form binding and so all fields are blank.

### Solution

```java
@RestController
@RequestMapping("/api/users")
(public class UserController {
    private final UserService userService;
    public UserController(UserService userService) {
        this.userService = userService;
    }
    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
})
```

## Q10. REST API – HTTP and error

### Issues

1. Optional data – repo.findById(id).get() raises a NoSuchElementException if nothing is
   located. This error is mapped to a 500 response. However, WHERE no product exists this should
   instead return 404.
2. Method and URL – Using @PostMapping("/delete/{id}") to remove data is incorrect. As the
   HTTP verb is already specified in the URL, POST should not be used for deletions. Rather, a
   DELETE request should be made to /api/products/{id}.
3. Status code – Deleting data currently results in a 200 success status and a simple
   'response of "deleted". Ideally, 204 No Content should be returned. Again, if there is no
   product present, a 404 should be issued.

### Solution

```java
@RestController
@RequestMapping("/api/products")
(public class ProductController {
    private final ProductRepository repo;
    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }
    @GetMapping("/{id}")
    public ResponseEntity get(@PathVariable Long id) {
        return repo.findById(id)
        .map(ResponseEntity::ok)
        .orElse(ResponseEntity.notFound().build());
    }
    @DeleteMapping("/{id}")
    public ResponseEntity delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();
        }
        repo.deleteById(id);
        return ResponseEntity.noContent().build();
    }
})
```
