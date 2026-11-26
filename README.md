# Java: 0 → Pro trong 30 ngày

> Lộ trình học Java backend thực chiến. Mỗi ngày 1 folder. Học lý thuyết → code → làm bài tập → review → rút kinh nghiệm.

## Môi trường
| Tool | Version | Trạng thái |
|---|---|---|
| JDK | 21.0.6 LTS | ✅ đã có |
| Maven | 3.9.9 | ✅ đã có |
| VS Code | — | ✅ đã có (cần extension: Extension Pack for Java) |

## Cấu trúc mỗi ngày
```
day-NN/
  README.md      <- Bài giảng: lý thuyết + giải thích sâu + code mẫu
  src/           <- Code tao gõ theo khi học (hands-on)
  exercises/     <- Đề bài tập (tao tự làm, KHÔNG xem solutions)
  solutions/     <- Đáp án mẫu (chỉ mở sau khi đã làm)
  NOTES.md       <- Tao tự viết: hiểu gì, chỗ nào tắc
  REVIEW.md      <- Claude review bài tập + rút kết luận/kinh nghiệm
```

## Lộ trình 30 ngày

### Tuần 1 — Nền tảng ngôn ngữ & JVM (D1–D7)
| Ngày | Chủ đề | Mục tiêu đạt được |
|---|---|---|
| 01 | JVM, JDK, JRE, bytecode, compile & run | Hiểu Java chạy thế nào từ `.java` → `.class` → JVM. Viết + chạy program đầu tiên bằng CLI, không IDE |
| 02 | Primitive types, memory, overflow, casting | Biết 8 primitive, kích thước bit, hiểu `int` overflow, integer caching, `==` vs `.equals()` |
| 03 | Control flow, operators, scope | if/switch (cả switch expression Java 21), loop, break/continue, labeled break, short-circuit |
| 04 | Methods, stack frame, overloading, varargs | Pass-by-value thực sự nghĩa là gì. Call stack & StackOverflowError |
| 05 | Array, String, StringBuilder, String Pool | Hiểu immutability, tại sao string concat trong loop là tội lỗi, intern pool |
| 06 | OOP cơ bản 1: class, object, heap vs stack, constructor, `this` | Phân biệt reference vs object. Vẽ được memory layout |
| 07 | **Ôn tập tuần 1 + mini project CLI** | Viết app quản lý task bằng Java thuần, chạy được bằng `java` |

### Tuần 2 — OOP sâu & Collections (D8–D14)
| Ngày | Chủ đề | Mục tiêu đạt được |
|---|---|---|
| 08 | Encapsulation, access modifier, static, final, init order | Hiểu thứ tự khởi tạo: static block → field → constructor |
| 09 | Inheritance, polymorphism, vtable, `super`, `@Override` | Hiểu dynamic dispatch. Tại sao không override static method |
| 10 | Abstract class vs Interface, default method, sealed (Java 17+) | Chọn đúng công cụ. Diamond problem & cách Java giải |
| 11 | Object contract: equals/hashCode/toString, record, enum | Viết đúng equals/hashCode. Hiểu record & enum với behavior |
| 12 | Exception: checked vs unchecked, try-with-resources, custom exception | Thiết kế exception hierarchy. Anti-pattern: catch Exception rỗng |
| 13 | Generics: type erasure, wildcard, PECS, bounded type | Đọc hiểu `List<? extends T>` và biết khi nào dùng |
| 14 | Collections Framework: List/Set/Map, HashMap internals, Big-O | Hiểu HashMap bucket + treeify, chọn đúng collection theo use case |

### Tuần 3 — Java hiện đại, Concurrency, Testing (D15–D21)
| Ngày | Chủ đề | Mục tiêu đạt được |
|---|---|---|
| 15 | Lambda, functional interface, method reference, Optional | Dùng Optional đúng (không `.get()` bừa) |
| 16 | Stream API: map/filter/reduce/collect, lazy evaluation, parallel | Viết pipeline đọc được, biết khi nào Stream chậm hơn loop |
| 17 | File I/O, NIO.2, Path, Files, serialization & deserialization risk | Đọc/ghi file an toàn. Hiểu lỗ hổng deserialization (nối sang DevSecOps) |
| 18 | Thread, Runnable, race condition, `synchronized`, `volatile` | Tự tạo ra race condition rồi tự fix. Hiểu Java Memory Model |
| 19 | ExecutorService, CompletableFuture, Virtual Threads (Java 21) | Viết concurrent code dùng pool, hiểu virtual thread khác platform thread |
| 20 | JVM memory & GC: heap/metaspace, GC log, OOM, profiling | Gây OOM có chủ đích, đọc GC log, dùng jcmd/jmap/VisualVM |
| 21 | Maven sâu + JUnit 5 + Mockito + JaCoCo coverage | Viết unit test tử tế, hiểu lifecycle Maven, dependency scope & tree |

### Tuần 4 — Spring Boot & Production (D22–D30)
| Ngày | Chủ đề | Mục tiêu đạt được |
|---|---|---|
| 22 | Design patterns thực dụng + SOLID + Dependency Injection bằng tay | Hiểu DI trước khi dùng Spring (quan trọng!) |
| 23 | Spring Boot: IoC container, bean lifecycle, auto-configuration | Biết Spring thực sự làm gì, không coi nó là magic |
| 24 | REST API: Controller, DTO, validation, exception handler, HTTP semantics | API đúng chuẩn REST + status code + Bean Validation |
| 25 | Persistence: JDBC → JPA/Hibernate, entity mapping, N+1 problem | Viết repository, phát hiện & fix N+1, hiểu SQL sinh ra |
| 26 | Transaction, isolation level, optimistic/pessimistic locking | Hiểu `@Transactional` proxy, self-invocation pitfall |
| 27 | Spring Security + JWT + password hashing (BCrypt/Argon2) | Login/authz đúng cách — nền cho track DevSecOps |
| 28 | Config, profiles, secrets, logging (SLF4J), Actuator, metrics | App production-ready, observable, không log secret |
| 29 | Testing nâng cao: `@SpringBootTest`, Testcontainers, integration test | Test chạy với DB thật trong container |
| 30 | **Capstone**: hoàn thiện REST API + test + build artifact | App này chính là target của pipeline DevSecOps |

## Quy tắc học (bất di bất dịch)
1. **Không copy-paste** code bài giảng. Gõ tay vào `src/`. Gõ tay tạo muscle memory.
2. Làm bài tập **trước** khi mở `solutions/`. Sai cũng phải tự sai.
3. Mỗi ngày viết `NOTES.md`: học gì, chỗ nào chưa hiểu. Hôm sau tao hỏi Claude đúng chỗ đó.
4. Nếu một ngày chưa vững → **dừng lại làm lại**, đừng chạy theo lịch. Pro không đến từ việc tick checkbox.
5. Mỗi cuối tuần: đọc lại toàn bộ `REVIEW.md` của tuần đó.

## Cách bắt đầu một ngày
Nói với Claude: `học java day 05` → Claude load bài giảng, giảng, ra bài, review.
