---
author: Lektion 7 - Spring Boot Testing
date: MMMM dd, YYYY
paging: "%d / %d"
---

# Lektion 7

God dag!

## Agenda

1. Frågor och repetition
2. Fortsättning testning
3. Eget arbete med handledning

**Notera:**
1. Feedback på onsdag för de som vill, skicka kod till William på Teams
2. Innehåll för nästa kurs ligger uppe, börja gärna lösa om du har tid över

---

# Testning del 3

Repetition, testning i Spring Boot och integrationstester

---

# Repetition

Allt vi gått igenom hittills

---

## Enhetstester: grunderna

- Ett enhetstest testar en **isolerad metod**
- JUnit 5: `@Test`, `@BeforeEach`
- Assertions: `assertEquals`, `assertTrue`, `assertThrows`
- Mönstret: **Arrange → Act → Assert**
- Testa gränsfall, inte bara happy path

```java
@Test
void divideShouldThrowWhenDividingByZero() {
    assertThrows(IllegalArgumentException.class,
        () -> calculator.divide(10, 0));
}
```

---

## Mocking: varför och hur

Klasser har beroenden — vi vill testa **vår logik** utan riktig databas, email, etc.

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock private OrderRepository orderRepository;
    @Mock private EmailService emailService;
    private OrderService orderService;

    @BeforeEach
    void setUp() {
        orderService = new OrderService(
            orderRepository, emailService);
    }
}
```

---

## Mocking: when/thenReturn och verify

```java
// Bestäm vad mocken ska returnera
when(orderRepository.save(any(Order.class)))
    .thenReturn(savedOrder);

// Verifiera att en metod anropades
verify(emailService).sendConfirmation(savedOrder);

// Verifiera att en metod INTE anropades
verify(emailService, never()).sendConfirmation(any());
```

Det här är **ren Mockito** — ingen Spring inblandad.

---

## Sammanfattning hittills

| Koncept | Verktyg |
|---------|---------|
| Testa isolerade metoder | JUnit 5 `@Test` |
| Verifiera resultat | `assertEquals`, `assertThrows`, etc. |
| Fejka beroenden | Mockito `@Mock`, `when`, `verify` |
| Gemensam setup | `@BeforeEach` |

Allt detta fungerar **utan Spring**. Nu tar vi nästa steg.

---

# Testning i Spring Boot

Hur Spring förändrar bilden

---

## Vad är annorlunda med Spring Boot?

I en Spring Boot-app skapar vi inte objekt själva — **Spring hanterar dem som beans**.

```java
@Service
public class UserService {

    private final UserRepository userRepository;

    // Spring injicerar UserRepository automatiskt
    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}
```

Vi behöver testa koden **i det sammanhang den körs** — med dependency injection, konfiguration och HTTP-lager.

---

## Testpyramiden i Spring Boot

```
          ┌───────────┐
          │    E2E    │  ← Långsamma, få
          ├───────────┤
        ┌─┤Integration│  ← @SpringBootTest, @WebMvcTest
        │ └───────────┤
        │  Enhet      │  ← Snabba, många
        └─────────────┘
```

- **Enhetstester** — snabba, ingen Spring. Testar en klass.
- **Integrationstester** — startar delar av eller hela Spring-kontexten.
- **End-to-end** — testar hela flödet, ofta via webbläsare.

Vi fokuserar på enhet och integration idag.

---

## Tre nivåer av Spring Boot-tester

| Nivå | Annotation | Vad startar? | Hastighet |
|------|-----------|-------------|-----------|
| Enhet | Ingen Spring | Inget — ren JUnit + Mockito | Snabbast |
| Slice | `@WebMvcTest` | Bara web-lagret | Medel |
| Full | `@SpringBootTest` | Hela applikationen | Långsammast |

Välj **lägsta nivån** som testar det du behöver.

---

# Enhetstester i Spring Boot

Samma som förut — med ett exempel

---

## Service-test: ingen Spring behövs

```java
@Service
public class ProductService {

    private final ProductRepository productRepository;

    public ProductService(ProductRepository productRepository) {
        this.productRepository = productRepository;
    }

    public ProductResponse getProduct(Long id) {
        Product product = productRepository.findById(id)
            .orElseThrow(() -> new ProductNotFoundException(
                "Produkt " + id + " hittades inte"));
        return new ProductResponse(
            product.getId(), product.getName(),
            product.getPrice());
    }
}
```

---

## Service-test: ren Mockito

```java
@ExtendWith(MockitoExtension.class)
class ProductServiceTest {

    @Mock
    private ProductRepository productRepository;

    private ProductService productService;

    @BeforeEach
    void setUp() {
        productService = new ProductService(productRepository);
    }

    @Test
    void getProductShouldReturnProductResponse() {
        Product product = new Product(1L, "Kaffe", 49.0);
        when(productRepository.findById(1L))
            .thenReturn(Optional.of(product));

        ProductResponse result = productService.getProduct(1L);

        assertEquals("Kaffe", result.name());
        assertEquals(49.0, result.price());
    }
}
```

Inget `@SpringBootTest`. Ingen applikationskontext. Snabbt.

---

## Service-test: felfall

```java
@Test
void getProductShouldThrowWhenNotFound() {
    when(productRepository.findById(999L))
        .thenReturn(Optional.empty());

    assertThrows(ProductNotFoundException.class,
        () -> productService.getProduct(999L));
}
```

Samma mönster som förra lektionen. Service-tester **behöver sällan Spring**.

---

## När behöver vi Spring i testerna?

| Situation | Spring behövs? |
|-----------|---------------|
| Testa logik i en service | Nej — ren Mockito |
| Testa att en controller svarar med rätt statuskod | Ja — `@WebMvcTest` |
| Testa att allt fungerar ihop (controller → service → DB) | Ja — `@SpringBootTest` |
| Testa att valideringar (`@Valid`) triggas korrekt | Ja — `@WebMvcTest` |
| Testa att Spring Security blockerar obehöriga | Ja — `@WebMvcTest` |

---

# @WebMvcTest

Testa controllers utan att starta hela appen

---

## Vad gör @WebMvcTest?

`@WebMvcTest` startar **bara web-lagret** — controllers, filters och MVC-infrastruktur.

Den startar **inte**: services, repositories, databas, eller andra beans.

```
     @WebMvcTest startar:           Startar INTE:
  ┌──────────────────────┐    ┌──────────────────────┐
  │  Controllers         │    │  Services            │
  │  Filters             │    │  Repositories        │
  │  Exception handlers  │    │  Databas             │
  │  MVC-konfiguration   │    │  Andra @Components   │
  └──────────────────────┘    └──────────────────────┘
```

Vi mockar service-lagret med `@MockitoBean`.

---

## @MockitoBean — mocka en Spring bean

`@MockitoBean` ersätter en bean i Spring-kontexten med en Mockito-mock.

```java
@WebMvcTest(UserController.class)
class UserControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private UserService userService;
}
```

`@MockitoBean` ≠ `@Mock`. Skillnaden:

| | `@Mock` | `@MockitoBean` |
|---|---------|----------------|
| Kräver Spring? | Nej | Ja |
| Injiceras i Spring-kontext? | Nej | Ja |
| Använd med | `@ExtendWith(MockitoExtension.class)` | `@WebMvcTest` / `@SpringBootTest` |

---

## MockMvc — simulera HTTP-requests

`MockMvc` låter oss skicka HTTP-requests **utan att starta en riktig server**.

```java
@WebMvcTest(UserController.class)
class UserControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private UserService userService;

    @Test
    void getUserShouldReturn200() throws Exception {
        when(userService.getUserById(1L))
            .thenReturn(new UserResponse(1L, "anna", "anna@mail.se"));

        mockMvc.perform(get("/api/users/1"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.username").value("anna"))
            .andExpect(jsonPath("$.email").value("anna@mail.se"));
    }
}
```

---

## Vad kan vi verifiera med MockMvc?

```java
// HTTP-statuskod
.andExpect(status().isOk())           // 200
.andExpect(status().isCreated())      // 201
.andExpect(status().isNotFound())     // 404
.andExpect(status().isForbidden())    // 403

// JSON-innehåll
.andExpect(jsonPath("$.name").value("Kaffe"))
.andExpect(jsonPath("$.price").value(49.0))
.andExpect(jsonPath("$.items.length()").value(3))

// Headers
.andExpect(header().string("Location", "/api/users/1"))

// Content type
.andExpect(content().contentType(MediaType.APPLICATION_JSON))
```

---

## Testa POST med request body

```java
@Test
void createUserShouldReturn201() throws Exception {
    when(userService.createUser(any(CreateUserRequest.class)))
        .thenReturn(new UserResponse(1L, "anna", "anna@mail.se"));

    String json = """
        {
            "username": "anna",
            "password": "secret123",
            "email": "anna@mail.se"
        }
        """;

    mockMvc.perform(post("/api/users")
            .contentType(MediaType.APPLICATION_JSON)
            .content(json))
        .andExpect(status().isCreated())
        .andExpect(jsonPath("$.username").value("anna"));
}
```

---

## Testa validering

Vår controller använder `@Valid`:

```java
@PostMapping("/api/users")
public ResponseEntity<UserResponse> createUser(
        @Valid @RequestBody CreateUserRequest req) {
    // ...
}
```

Vi testar att ogiltig input ger 400:

```java
@Test
void createUserShouldReturn400WhenUsernameIsBlank()
        throws Exception {
    String json = """
        { "username": "", "password": "secret", "email": "a@b.se" }
        """;

    mockMvc.perform(post("/api/users")
            .contentType(MediaType.APPLICATION_JSON)
            .content(json))
        .andExpect(status().isBadRequest());
}
```

Service-metoden anropas aldrig — Spring avvisar requesten före.

---

## Testa felhantering (404)

```java
@Test
void getUserShouldReturn404WhenNotFound() throws Exception {
    when(userService.getUserById(999L))
        .thenThrow(new UserNotFoundException(
            "Användare hittades inte"));

    mockMvc.perform(get("/api/users/999"))
        .andExpect(status().isNotFound());
}
```

Vi verifierar att vår exception handler returnerar rätt statuskod.

---

## @WebMvcTest: sammanfattning

- Startar **bara** web-lagret — snabbare än `@SpringBootTest`
- Mocka services med `@MockitoBean`
- Använd `MockMvc` för att simulera HTTP
- Perfekt för att testa: statuskoder, JSON-svar, validering, felhantering
- Testar **inte** att service och databas fungerar ihop

---

# Integrationstester

Testa att allt fungerar ihop

---

## Vad är ett integrationstest?

Ett integrationstest verifierar att **flera lager** samarbetar korrekt.

```
@WebMvcTest:        Controller ──► Mock Service

@SpringBootTest:    Controller ──► Service ──► Repository ──► Databas
```

Vi testar hela flödet — från HTTP-request till databas och tillbaka.

---

## @SpringBootTest

`@SpringBootTest` startar **hela** Spring-applikationen.

```java
@SpringBootTest
@AutoConfigureMockMvc
class UserIntegrationTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private UserRepository userRepository;

    @BeforeEach
    void setUp() {
        userRepository.deleteAll();
    }

    @Test
    void createAndGetUserFlow() throws Exception {
        // Skapa en användare via API:et
        // Hämta användaren via API:et
        // Verifiera att allt stämmer
    }
}
```

---

## Testdatabas: varför inte produktionsdatabasen?

Vi vill **inte** köra tester mot produktionsdatabasen:

- Tester ändrar data — vi kan förstöra riktig data
- Tester måste vara repeterbara — data från andra tester stör
- Tester ska vara snabba — nätverkslatens till en extern DB

Lösningen: en **separat testdatabas** som skapas och nollställs för varje testkörning.

---

## H2: en databas i minnet

H2 är en Java-databas som körs **i minnet** — inget behöver installeras.

Lägg till i `build.gradle.kts`:

```kotlin
dependencies {
    // Produktionsdatabas
    runtimeOnly("org.postgresql:postgresql")

    // Testdatabas — bara i tester
    testRuntimeOnly("com.h2database:h2")
}
```

Spring Boot väljer automatiskt H2 i tester om den finns på classpath.

---

## application-test.properties

Skapa en testprofil i `src/test/resources/application-test.properties`:

```properties
# H2 in-memory databas
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

# Skapa tabeller automatiskt från entities
spring.jpa.hibernate.ddl-auto=create-drop

# Visa SQL i konsolen (hjälper vid felsökning)
spring.jpa.show-sql=true
```

`create-drop` = skapa tabeller vid start, radera vid stopp. Perfekt för tester.

---

## Aktivera testprofilen

```java
@SpringBootTest
@AutoConfigureMockMvc
@ActiveProfiles("test")
class UserIntegrationTest {
    // Nu används application-test.properties
    // → H2-databasen istället för PostgreSQL
}
```

`@ActiveProfiles("test")` säger åt Spring att ladda `application-test.properties`.

---

## Ett komplett integrationstest

```java
@SpringBootTest
@AutoConfigureMockMvc
@ActiveProfiles("test")
class UserIntegrationTest {

    @Autowired private MockMvc mockMvc;
    @Autowired private UserRepository userRepository;

    @BeforeEach
    void setUp() {
        userRepository.deleteAll();
    }

    @Test
    void shouldCreateAndRetrieveUser() throws Exception {
        String json = """
            { "username": "anna", "password": "secret123",
              "email": "anna@mail.se" }
            """;

        // Skapa
        mockMvc.perform(post("/api/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content(json))
            .andExpect(status().isCreated());

        // Hämta
        mockMvc.perform(get("/api/users"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$[0].username").value("anna"));
    }
}
```

---

## Integrationstest: verifiera databasen direkt

Vi kan också kontrollera att datan faktiskt sparades:

```java
@Test
void shouldPersistUserToDatabase() throws Exception {
    String json = """
        { "username": "erik", "password": "pass123",
          "email": "erik@mail.se" }
        """;

    mockMvc.perform(post("/api/users")
            .contentType(MediaType.APPLICATION_JSON)
            .content(json))
        .andExpect(status().isCreated());

    // Verifiera direkt mot databasen
    List<User> users = userRepository.findAll();
    assertEquals(1, users.size());
    assertEquals("erik", users.get(0).getUsername());
}
```

---

## @Transactional i tester

Ett alternativ till `deleteAll()` i `@BeforeEach`:

```java
@SpringBootTest
@AutoConfigureMockMvc
@ActiveProfiles("test")
@Transactional
class UserIntegrationTest {
    // Varje test körs i en transaktion
    // som RULLAS TILLBAKA efter testet
    // → databasen är alltid ren
}
```

`@Transactional` på testklassen = automatisk rollback efter varje test. Inget behov av manuell städning.

---

## @WebMvcTest vs @SpringBootTest

| | `@WebMvcTest` | `@SpringBootTest` |
|---|---|---|
| Vad startar? | Bara web-lagret | Hela appen |
| Databas? | Nej | Ja (med H2) |
| Services? | Mockade (`@MockitoBean`) | Riktiga |
| Hastighet | Snabb | Långsammare |
| Testar | Controller-logik isolerat | Hela flödet |
| Bra för | Statuskoder, validering, JSON | End-to-end flöden |

Använd **båda** — `@WebMvcTest` för controller-tester, `@SpringBootTest` för integrationstest.

---

# Mappstruktur

---

## Var lägger vi allt?

```
src/
├── main/java/se/example/
│   ├── controller/
│   │   └── UserController.java
│   ├── service/
│   │   └── UserService.java
│   ├── repository/
│   │   └── UserRepository.java
│   └── model/
│       └── User.java
└── test/
    ├── java/se/example/
    │   ├── service/
    │   │   └── UserServiceTest.java         ← Enhet (Mockito)
    │   ├── controller/
    │   │   └── UserControllerTest.java      ← @WebMvcTest
    │   └── integration/
    │       └── UserIntegrationTest.java     ← @SpringBootTest
    └── resources/
        └── application-test.properties      ← H2-konfiguration
```

---

# Vanliga misstag

---

## Misstag 1: @SpringBootTest överallt

```java
// ONÖDIGT TUNGT — startar hela appen för ett service-test
@SpringBootTest
class UserServiceTest {
    @MockitoBean private UserRepository userRepository;
    @Autowired private UserService userService;
}

// BÄTTRE — ren Mockito, ingen Spring
@ExtendWith(MockitoExtension.class)
class UserServiceTest {
    @Mock private UserRepository userRepository;
    private UserService userService;
}
```

Använd inte `@SpringBootTest` om du bara behöver testa en service med mockar.

---

## Misstag 2: Glömma @MockitoBean i @WebMvcTest

```java
// KRASCHAR — Spring hittar inte UserService-bean
@WebMvcTest(UserController.class)
class UserControllerTest {
    @Autowired private MockMvc mockMvc;
    // Saknas: @MockitoBean private UserService userService;
}
```

`@WebMvcTest` startar inte services. Alla beroenden som controllern behöver **måste** mockas.

---

## Misstag 3: Blanda @Mock och @MockitoBean

```java
// FEL — @Mock injiceras inte i Spring-kontexten
@WebMvcTest(UserController.class)
class UserControllerTest {
    @Mock private UserService userService; // Ignoreras!
}

// RÄTT — @MockitoBean registrerar mocken i Spring
@WebMvcTest(UserController.class)
class UserControllerTest {
    @MockitoBean private UserService userService; // Fungerar!
}
```

I Spring-tester: `@MockitoBean`. Utan Spring: `@Mock`.

---

## Misstag 4: Ingen testdatabas

```java
// FARLIGT — kör mot produktionsdatabasen!
@SpringBootTest
class UserIntegrationTest {
    // Ingen @ActiveProfiles("test")
    // Ingen H2-dependency
    // → använder samma datasource som produktion
}
```

Använd **alltid** en separat testdatabas. H2 + `@ActiveProfiles("test")` är en enkel lösning.

---

## Sammanfattning

- **Enhetstester** (service-logik) — JUnit + Mockito, ingen Spring
- **@WebMvcTest** — testa controllers isolerat med MockMvc och `@MockitoBean`
- **@SpringBootTest** — integrationstester med hela kontexten och testdatabas
- **H2** — in-memory databas för snabba, repeterbara tester
- **@ActiveProfiles("test")** — separera testkonfiguration
- **@Transactional** — automatisk rollback mellan tester
- Välj **lägsta nivå** som testar det du behöver

---

# Övningar

---

## Övning 1: Enhetstest för en service

Givet:

```java
@Service
public class TodoService {
    private final TodoRepository todoRepository;

    public TodoService(TodoRepository todoRepository) {
        this.todoRepository = todoRepository;
    }

    public List<TodoResponse> getAllTodos() {
        return todoRepository.findAll().stream()
            .map(t -> new TodoResponse(t.getId(), t.getTitle(),
                t.isDone()))
            .toList();
    }

    public TodoResponse markAsDone(Long id) {
        Todo todo = todoRepository.findById(id)
            .orElseThrow(() -> new TodoNotFoundException(
                "Todo " + id + " finns inte"));
        todo.setDone(true);
        todoRepository.save(todo);
        return new TodoResponse(todo.getId(), todo.getTitle(),
            true);
    }
}
```

Skriv enhetstester med `@Mock` och Mockito (ingen Spring). Testa: `getAllTodos` (tom lista, lista med items), `markAsDone` (lyckas, finns inte).

---

## Övning 2: @WebMvcTest för en controller

Givet:

```java
@RestController
@RequestMapping("/api/todos")
public class TodoController {
    private final TodoService todoService;

    public TodoController(TodoService todoService) {
        this.todoService = todoService;
    }

    @GetMapping
    public List<TodoResponse> getAll() {
        return todoService.getAllTodos();
    }

    @PostMapping
    public ResponseEntity<TodoResponse> create(
            @Valid @RequestBody CreateTodoRequest req) {
        TodoResponse created = todoService.create(req);
        return ResponseEntity.status(201).body(created);
    }
}
```

Skriv `@WebMvcTest`-tester med `@MockitoBean`. Testa: GET returnerar 200 + JSON, POST returnerar 201, POST med tom title returnerar 400.

---

## Övning 3: Integrationstest med H2

1. Lägg till H2 som test-dependency
2. Skapa `application-test.properties` med H2-konfiguration
3. Skriv ett `@SpringBootTest`-test som:
   - Skapar en todo via POST
   - Hämtar alla todos via GET
   - Verifierar att todon finns i svaret
   - Markerar den som klar via PUT
   - Verifierar att statusen ändrades

Använd `@Transactional` eller `deleteAll()` för att hålla databasen ren.

---

## Övning 4: Testa hela lagret

Skapa en liten feature från scratch med tester på **alla tre nivåer**:

1. Entity: `Book` (id, title, author, isbn)
2. Repository: `BookRepository`
3. Service: `BookService` med `addBook`, `getBookByIsbn`, `getAllBooks`
4. Controller: `BookController` med endpoints

Skriv:
- **2 enhetstester** för service (Mockito)
- **2 controller-tester** (`@WebMvcTest`)
- **1 integrationstest** (`@SpringBootTest` + H2)
