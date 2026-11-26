# Day 01 — Đáp án & Giải thích

> ⚠️ Chỉ mở sau khi đã tự làm. Đọc đáp án trước khi làm = học thuộc, không phải học hiểu.

---

## B1.1 — `Info.java`

```java
public class Info {
    public static void main(String[] args) {
        System.out.println("Java version: " + System.getProperty("java.version"));
        System.out.println("JVM name: "     + System.getProperty("java.vm.name"));
        System.out.println("OS: "           + System.getProperty("os.name"));
        System.out.println("User dir: "     + System.getProperty("user.dir"));
    }
}
```

**Học được gì:** `System.getProperty` đọc từ bảng system properties mà JVM dựng lúc khởi động. Mày tự thêm được bằng `java -Dmykey=value Info`.

**Liên hệ DevSecOps:** system property là một nguồn **input không tin cậy** nếu app đọc nó để quyết định hành vi — và cũng là nơi hay chứa cấu hình nhạy cảm. In toàn bộ `System.getProperties()` ra log là một dạng rò rỉ thông tin (đừng làm trong production).

---

## B1.2 — `Greeter.java`

```java
public class Greeter {
    public static void main(String[] args) {
        String name = (args.length > 0) ? args[0] : "ban la";
        System.out.println("Chao " + name + "!");
    }
}
```

**Cạm bẫy:** rất nhiều người viết `if (args[0] != null)` — **sai**. Khi không có tham số thì `args` là array **rỗng** (`length == 0`), chứ không phải `null`, và cũng không có phần tử nào để `null`. Truy cập `args[0]` sẽ ném `ArrayIndexOutOfBoundsException` *trước khi* phép so sánh `!= null` được thực hiện. Luôn kiểm tra **length**, không kiểm tra null phần tử.

Chi tiết nhỏ nhưng pro: JVM đảm bảo `args` **không bao giờ** là `null` khi gọi qua lệnh `java`.

---

## B1.3 — Bytecode

```
javap -c Greeter.class
```

**1. Có bao nhiêu method?** — Có **2**: `Greeter()` và `main(java.lang.String[])`.
Tại sao có `Greeter()` dù mày không viết? → javac tự sinh **default constructor** (no-arg) khi class không khai báo constructor nào. Trong bytecode nó tên là `<init>`.

Ngoài ra nếu class có static field/static block, javac còn sinh thêm `<clinit>` — **class initializer**. Hai method "ẩn" này không gọi trực tiếp từ Java được, chỉ JVM gọi.

**2. `stack=` và `locals=`**
- `stack=N` — độ sâu tối đa của **operand stack** mà method này cần. JVM dùng để cấp frame.
- `locals=N` — số **local variable slot**. Với `main` static nhận 1 tham số thì `locals=2` (slot 0 = `args`, slot 1 = `name`).
- Lưu ý: method **instance** có `this` chiếm slot 0. `main` là static nên không có `this` → `args` ở slot 0. Đây là lý do bytecode của static và instance method khác nhau ngay từ slot đầu.
- `long` và `double` chiếm **2 slot** (di sản từ thời JVM 32-bit).

**3. Lệnh gọi `println`:** `invokevirtual`.
5 lệnh invoke trong JVM — nhớ hết là đã hơn nhiều người:

| Lệnh | Dùng cho |
|---|---|
| `invokevirtual` | instance method bình thường (dynamic dispatch theo kiểu thật của object) |
| `invokestatic` | static method |
| `invokespecial` | constructor (`<init>`), `private` method, `super.x()` |
| `invokeinterface` | gọi qua kiểu interface |
| `invokedynamic` | lambda, method reference, string concat (Java 9+) |

👉 Thử: compile code có `"a" + x` ở Java 21 rồi `javap -c` — mày sẽ thấy `invokedynamic` chứ không phải `StringBuilder`. Đó là **StringConcatFactory**, tối ưu mới. Sẽ nói kỹ ở Day 05.

---

## B2.1 — `Calc.java`

```java
public class Calc {
    public static void main(String[] args) {
        if (args.length != 3) {
            System.out.println("Cach dung: java Calc <so1> <+|-|x|/> <so2>");
            return;
        }

        int a, b;
        try {
            a = Integer.parseInt(args[0]);
            b = Integer.parseInt(args[2]);
        } catch (NumberFormatException e) {
            System.out.println("Loi: tham so khong phai so");
            return;
        }

        String op = args[1];
        int result;
        switch (op) {
            case "+" -> result = a + b;
            case "-" -> result = a - b;
            case "x" -> result = a * b;
            case "/" -> {
                if (b == 0) {
                    System.out.println("Loi: khong chia duoc cho 0");
                    return;
                }
                result = a / b;
            }
            default -> {
                System.out.println("Loi: toan tu khong ho tro: " + op);
                return;
            }
        }
        System.out.println(a + " " + op + " " + b + " = " + result);
    }
}
```

### Những điểm quan trọng

**1. Vì sao `java Calc 7 * 3` không chạy được?**
Vì `*` bị **shell** (PowerShell/bash) mở rộng thành danh sách tên file trong thư mục — program không bao giờ nhận được `*`. Phải `java Calc 7 "*" 3` hoặc dùng `x`. Đây là bài học đầu tiên về **nơi nào xử lý input**: shell → JVM → program. Lỗi ở tầng nào cần biết rõ. Ở DevSecOps đây chính là gốc của **command injection**.

**2. `10 / 4 = 2`** — integer division **cắt bỏ** phần thập phân (truncate toward zero), không làm tròn. `-10 / 4 = -2` (không phải -3). Muốn chia thực: `(double) a / b`.

**3. `10 / 0`** → `ArithmeticException: / by zero`.
Nhưng `10.0 / 0` → **`Infinity`**, không ném exception! Và `0.0 / 0` → `NaN`. Integer và floating-point có hành vi hoàn toàn khác nhau khi chia 0 — nhớ kỹ, đây là nguồn bug âm thầm trong tính toán tiền tệ.

**4. Switch expression với `->`** là Java 14+. Khác `switch` cũ: **không fall-through** (không cần `break`). `switch` cũ thiếu `break` là một trong những bug kinh điển nhất của C-family.

---

## B2.2 — Portability

Output giống nhau trên Windows và Linux vì:
1. `javac` sinh ra **bytecode**, không phải machine code — không chứa bất kỳ instruction nào của x86/ARM hay syscall của OS.
2. JVM trên mỗi OS là bản implementation riêng, chịu trách nhiệm dịch bytecode đó thành thao tác của OS đang chạy.

**Nhưng portability không tuyệt đối** — pro phải biết những chỗ rò rỉ platform:
- Path separator: `\` vs `/` → dùng `File.separator` hoặc `java.nio.file.Path`
- Line separator: `\r\n` vs `\n` → dùng `System.lineSeparator()`
- Default charset (Java 18+ mặc định UTF-8 — trước đó phụ thuộc OS, nguồn bug tiếng Việt kinh điển)
- Case sensitivity của filesystem
- JNI / native library → mất portability hoàn toàn

---

## B2.3 — Class file major version

| Java | major version |
|---|---|
| 8 | 52 |
| 9 | 53 |
| 10 | 54 |
| 11 | 55 |
| 12 | 56 |
| 13 | 57 |
| 14 | 58 |
| 15 | 59 |
| 16 | 60 |
| 17 | 61 |
| 18 | 62 |
| 19 | 63 |
| 20 | 64 |
| **21** | **65** |

Công thức dễ nhớ: **major = Java version + 44**.

`UnsupportedClassVersionError` nói rõ cả hai số, ví dụ: *"class file version 65.0, this version of the JVM only recognizes up to 61.0"* → class build bằng 21, JVM chỉ là 17.

---

## B3.1 — 4 lỗi trong `Broken.java`

| # | Dòng | Lỗi | Loại | Thông báo | Fix |
|---|---|---|---|---|---|
| 1 | `public class Brokenn` | Tên class public không khớp tên file `Broken.java` | **compile-time** | `class Brokenn is public, should be declared in a file named Brokenn.java` | đổi thành `Broken` |
| 2 | `println("Bat dau chuong trinh")` | Thiếu dấu `;` | **compile-time** | `';' expected` | thêm `;` |
| 3 | `public void main(...)` | Thiếu `static` | **runtime** | `Error: Main method is not static in class Broken, please define the main method as: public static void main(String[] args)` | thêm `static` |
| 4 | `args[0]` không kiểm tra length | Truy cập ngoài mảng khi chạy `java Broken` không tham số | **runtime** | `ArrayIndexOutOfBoundsException: Index 0 out of bounds for length 0` | kiểm tra `args.length > 0` |

### Kinh nghiệm rút ra
- Lỗi #1, #2 — javac bắt được → **fail fast, rẻ**. Static typing tồn tại để dồn lỗi về compile-time.
- Lỗi #3 — compile **thành công** nhưng chết lúc chạy. Vì javac chỉ kiểm tra class hợp lệ, nó không biết class này sẽ được dùng làm entry point.
- Lỗi #4 — là lỗi **logic phụ thuộc input**. Compiler không bao giờ bắt được. **Mọi lỗ hổng security đều thuộc loại này.** Nhớ câu này: *compiler bảo vệ mày khỏi lỗi về kiểu, không bảo vệ mày khỏi input của attacker.*

**Kết luận chiến lược:** càng đẩy nhiều lỗi về phía trái (compile-time, CI, pre-commit) thì càng rẻ. Đó chính xác là định nghĩa của **shift-left** trong DevSecOps.

---

## B3.2 — Câu hỏi suy luận

### 1. `static` block vs `main` — cái nào trước?
**`static` block chạy trước.** Vì `main` là một method của class `Broken`; để gọi được nó, JVM phải **Initialize** class trước (giai đoạn [c] trong vòng đời), và initialization chính là chạy `<clinit>` — nơi chứa static block và static field initializer.

```java
public class Order {
    static { System.out.println("1. static block"); }
    static int x = tinh();
    static int tinh() { System.out.println("2. static field init"); return 5; }
    public static void main(String[] args) { System.out.println("3. main"); }
}
```
Thứ tự in: `1 → 2 → 3`. Static block và static field init chạy **theo thứ tự xuất hiện trong code** (textual order) — chi tiết này sẽ đào kỹ ở Day 08.

### 2. Bytecode portable, sao vẫn có `alpine` vs `slim`?
Vì **bytecode portable, nhưng JVM thì không.** Image Docker không chứa bytecode của mày là chính — nó chứa **JVM binary + thư viện hệ thống (libc)**:
- `slim` → dựa trên Debian, dùng **glibc**
- `alpine` → dựa trên Alpine Linux, dùng **musl libc** (nhỏ hơn nhiều)

JVM là code native, nó phải link với libc của distro đó. Khác libc → khác binary → khác image.
**Hệ quả thực tế (sẽ gặp ở DevSecOps Day 05):** alpine nhỏ (ít CVE hơn, attack surface nhỏ hơn) nhưng musl từng có vấn đề về performance DNS/thread và một số native library không chạy. Trade-off, không có lựa chọn "đúng" tuyệt đối.

### 3. Verification bảo vệ cái gì, không bảo vệ cái gì?

**Bảo vệ (memory safety ở tầng VM):**
- Bytecode không hợp lệ về cấu trúc, stack overflow/underflow trong frame
- Type confusion (dùng một `int` như một reference → nếu được thì sẽ đọc được bộ nhớ tuỳ ý)
- Truy cập ngoài mảng, con trỏ tự tạo, vi phạm access modifier

→ Vì vậy Java **không có** lớp lỗ hổng buffer overflow kiểu C. Đây là một thắng lợi lớn.

**KHÔNG bảo vệ (logic & trust):**
- **Log4Shell (CVE-2021-44228):** mọi bytecode đều hợp lệ 100%. Lỗ hổng là **logic**: Log4j nhận chuỗi từ user rồi *chủ động* đi resolve JNDI lookup và tải class từ server ngoài. JVM thực thi đúng y những gì code yêu cầu.
- **Insecure deserialization:** `ObjectInputStream.readObject()` được thiết kế để tái tạo object và gọi `readObject()` của chúng. Attacker xâu chuỗi các class có sẵn trong classpath (gadget chain) để đạt RCE — không cần một dòng bytecode bất hợp lệ nào.
- SQLi, XSS, broken access control, hardcoded secret — hoàn toàn ngoài tầm verification.

**Kết luận cốt lõi, nhớ suốt 30 ngày:**
> Verification đảm bảo code **chạy đúng cách nó được viết**. Nó không đảm bảo code **được viết đúng**. Memory safety ≠ security.

---

## B3.3 — Default max heap
```powershell
java -XX:+PrintFlagsFinal -version | Select-String "MaxHeapSize|InitialHeapSize|UseG1GC"
```
Mặc định (ergonomics của HotSpot trên máy có nhiều RAM):
- `MaxHeapSize` ≈ **1/4 RAM vật lý**
- `InitialHeapSize` ≈ 1/64 RAM

**Cạm bẫy production cực kinh điển:** trong container, JVM **cũ** (trước 8u191/10) đọc RAM của *host* chứ không phải cgroup limit của container → tính heap = 1/4 RAM host → vượt limit container → bị kernel **OOMKilled**, không có stack trace, không có log. Bug kiểu "pod cứ restart mà chẳng thấy lỗi gì". JVM hiện đại có `UseContainerSupport` (bật mặc định) + `-XX:MaxRAMPercentage`. Quay lại chủ đề này ở Java Day 20 và DevSecOps Day 05.
