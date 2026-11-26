# Day 01 — Java chạy như thế nào? (JVM, JDK, JRE, bytecode)

**Thời lượng:** ~90 phút · **Mục tiêu:** Hiểu toàn bộ đường đi từ file `.java` tao gõ → đến CPU thực thi. Và tự chạy được program đầu tiên **không dùng IDE**.

> Vì sao ngày đầu không học `if/else` mà học cái này? Vì phần lớn người học Java mãi không lên pro được là do coi JVM như hộp đen. Mọi thứ về sau — memory, GC, performance, security (deserialization, classloader attack) — đều nằm ở tầng này.

---

## 1. Câu hỏi gốc: tại sao Java tồn tại?

Trước Java (1995), muốn chạy chương trình trên Windows + Linux + Mac, mày phải compile 3 lần ra 3 file khác nhau, vì **machine code gắn chặt với CPU + OS**.

```
C code  --compile trên Windows-->  app.exe      (chỉ chạy Windows/x86)
C code  --compile trên Linux---->  app          (chỉ chạy Linux/x86)
```

Java giải quyết bằng một ý tưởng: **đừng compile ra machine code. Compile ra một ngôn ngữ trung gian, rồi làm một "CPU ảo" trên mỗi OS để chạy ngôn ngữ đó.**

- Ngôn ngữ trung gian đó = **bytecode** (file `.class`)
- CPU ảo đó = **JVM** (Java Virtual Machine)

→ Slogan: **"Write once, run anywhere"** (WORA).

```
              +------------------+
Hello.java -->|  javac (compiler)|--> Hello.class   (bytecode - giong nhau tren moi may)
              +------------------+            |
                                              v
                        +-------------------------------------+
                        |  JVM tren Windows   JVM tren Linux  |  <-- KHAC nhau
                        +-------------------------------------+
                                              |
                                              v
                                    machine code cua CPU that
```

**Điểm then chốt:** bytecode là *portable*, JVM là *platform-specific*. Thứ "chạy mọi nơi" là bytecode, không phải JVM.

---

## 2. JDK vs JRE vs JVM — phân biệt cho dứt điểm

Đây là câu hỏi interview kinh điển. Hình dung như búp bê Nga:

```
+-------------------------------------------------------+
| JDK - Java Development Kit (bo danh cho DEV)          |
|  +-- javac    (compiler: .java -> .class)             |
|  +-- javap    (disassembler: doc bytecode)            |
|  +-- jar, jshell, jcmd, jmap, jstack ... (tools)      |
|  +-- +-----------------------------------------------+|
|      | JRE - Java Runtime Environment (de CHAY)      ||
|      |  +-- Class Library (java.lang, java.util...)  ||
|      |  +-- +---------------------------------------+||
|      |      | JVM - may ao: thuc thi bytecode       |||
|      |      +---------------------------------------+||
|      +-----------------------------------------------+|
+-------------------------------------------------------+
```

| | Là gì | Dùng khi |
|---|---|---|
| **JVM** | Spec + implementation của máy ảo. Nó *chỉ* biết đọc bytecode | Luôn luôn, khi chạy |
| **JRE** | JVM + thư viện chuẩn | Chỉ chạy app (máy user cuối) |
| **JDK** | JRE + công cụ phát triển | Máy dev, máy CI build |

**Lưu ý thời đại:** từ Java 11, Oracle **không phát hành JRE riêng** nữa. Giờ dùng `jlink` để tự tạo runtime nhỏ gọn — cực quan trọng khi build Docker image nhẹ (sẽ gặp lại ở DevSecOps Day 05).

Máy mày đang có: **JDK 21.0.6 LTS**. LTS = Long Term Support — chọn LTS cho production (8, 11, 17, 21, 25).

---

## 3. Bytecode là cái gì? (phần quan trọng nhất hôm nay)

JVM là một **stack machine** — nó không có register như CPU thật, nó làm việc trên một **operand stack**: đẩy giá trị vào stack, lấy ra, tính, đẩy kết quả lại.

Ví dụ `int c = a + b;` sẽ thành bytecode kiểu:

```
iload_1      // day bien so 1 (a) len stack        stack: [a]
iload_2      // day bien so 2 (b) len stack        stack: [a, b]
iadd         // pop 2 cai, cong, push ket qua      stack: [a+b]
istore_3     // pop, luu vao bien so 3 (c)         stack: []
```

- Tiền tố `i` = integer (`l`=long, `f`=float, `d`=double, `a`=reference)
- `load` = từ biến local → stack; `store` = từ stack → biến local

**Hôm nay mày sẽ tự mở bytecode ra xem bằng `javap -c`.** Rất ít người học Java làm việc này, và nó biến mày từ người "dùng Java" thành người "hiểu Java".

---

## 4. Vòng đời đầy đủ của một lần chạy

```
1. javac Hello.java
      +--> kiem tra syntax, kiem tra type (compile-time), sinh Hello.class

2. java Hello
      |
      +-[a] Class Loading: ClassLoader nap Hello.class vao bo nho
      |        Bootstrap CL -> Platform CL -> Application CL  (phan cap, delegate len tren truoc)
      |
      +-[b] Linking:
      |        Verification  <- KIEM TRA bytecode co hop le/an toan khong  (lop security cua JVM)
      |        Preparation   <- cap bo nho cho static field, set gia tri default
      |        Resolution    <- phan giai symbolic reference thanh dia chi that
      |
      +-[c] Initialization: chay static initializer (<clinit>)
      |
      +-[d] Execution:
               Interpreter   <- thuc thi bytecode tung lenh (khoi dong nhanh, chay cham)
                     |
                     v  doan code nao chay nhieu lan ("hot") thi...
               JIT Compiler (C1/C2) <- dich sang machine code & toi uu (nhanh gan nhu C)
```

### Hai điều đáng nhớ ở đây
- **Bytecode Verification** là lý do JVM tương đối an toàn: nó từ chối bytecode bị sửa đổi bất hợp lệ (stack underflow, type confusion). Sẽ gặp lại khi học Java deserialization attack ở DevSecOps Day 21.
- **JIT là lý do Java không hề chậm.** Java chậm lúc khởi động (warm-up), nhưng sau khi JIT làm việc thì hiệu năng rất cao. Đo performance Java mà không warm-up là **đo sai**.

---

## 5. Cấu trúc file Java tối thiểu — mổ xẻ từng từ

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Xin chao Java");
    }
}
```

| Thành phần | Nghĩa | Nếu thiếu/sai thì sao? |
|---|---|---|
| `public class Hello` | Khai báo class tên `Hello`. **Tên class public phải khớp tên file** `Hello.java` | javac báo lỗi ngay |
| `public` | JVM (ở ngoài class) phải gọi được `main` | `main is not public` → không chạy |
| `static` | Gọi được **mà không cần tạo object**. JVM chưa có object nào lúc khởi động | `main method is not static` |
| `void` | Không trả về gì cho JVM | sai signature → không tìm thấy main |
| `main` | Tên entry point do **spec JVM quy định**, không đổi được | `Main method not found` |
| `String[] args` | Tham số dòng lệnh. Có thể viết `String... args` | sai type → không tìm thấy main |
| `System.out.println` | `System` là class, `out` là static field (`PrintStream`), `println` là method | |

**Signature bắt buộc:** `public static void main(String[])`. Lệch một chữ là JVM không tìm thấy entry point.

---

## 6. HANDS-ON — làm ngay, gõ tay, không copy

Mở PowerShell, `cd e:\udiahn-learning\java\day-01\src`.

### Bước 1 — Tạo file `Hello.java`, tự gõ:
```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Xin chao Java");
    }
}
```

### Bước 2 — Compile và quan sát
```powershell
javac Hello.java
dir            # thay Hello.class xuat hien
```

### Bước 3 — Chạy
```powershell
java Hello     # CHU Y: khong co .class, khong co .java
```
> Vì sao không gõ `java Hello.class`? Vì `java` nhận **tên class**, không nhận tên file. Nó tự tìm `Hello.class` trong classpath.

### Bước 4 — Nhìn vào bytecode (phần hay nhất)
```powershell
javap -c Hello.class
javap -v Hello.class
```
Trong output của `-v`, tìm: `major version` (**65** = Java 21), `Constant pool`, `stack=`, `locals=`, `args_size=`.

### Bước 5 — Chứng minh "write once, run anywhere"
```powershell
wsl
cd /mnt/e/udiahn-learning/java/day-01/src
java Hello                # CUNG file .class do, chay tren Linux
exit
```
Nếu WSL chưa có java: `sudo apt update && sudo apt install -y openjdk-21-jdk-headless`

### Bước 6 — Dùng `jshell` (REPL, có từ Java 9)
```powershell
jshell
```
```
jshell> 1 + 2
jshell> System.out.println("hi")
jshell> int x = 5
jshell> /exit
```

### Bước 7 — Đọc tham số dòng lệnh
Sửa `Hello.java` để in ra `args[0]`, chạy `java Hello Udiahn`. Rồi chạy **không** truyền tham số → quan sát exception. Đọc kỹ tên exception đó và nhớ nó.

---

## 7. Cạm bẫy thực tế (production pitfalls)

1. **`ClassNotFoundException` vs `NoClassDefFoundError`** — cái đầu: không tìm thấy class lúc runtime (thường do classpath, hoặc do `Class.forName()`). Cái sau: compile thấy nhưng runtime không có, **hoặc** `<clinit>` của class đó đã fail trước đó. Phân biệt được = tiết kiệm hàng giờ debug.
2. **`UnsupportedClassVersionError`** — compile bằng JDK 21, chạy bằng JRE 17. Lỗi kinh điển khi Docker base image có JRE cũ hơn JDK lúc build. Nhớ: JVM mới chạy được class cũ, JVM cũ **không** chạy được class mới.
3. **Compile cho target thấp hơn** — dùng `javac --release 17`, đừng dùng `-source/-target` trần (sẽ link với API mới rồi chết lúc runtime).
4. **Tên file ≠ tên class public** → lỗi compile. Java rất nghiêm chuyện này.

---

## 8. Checklist tự kiểm tra (trả lời không nhìn bài)

- [ ] Khác biệt JDK / JRE / JVM và khi nào cần cái nào
- [ ] Bytecode là gì, khác machine code ở đâu, "portable" ở chỗ nào
- [ ] 4 giai đoạn khi JVM load một class
- [ ] Vì sao `main` phải `public static void` và nhận `String[]`
- [ ] JIT giải quyết vấn đề gì, và vì sao phải warm-up khi benchmark
- [ ] Vì sao `java Hello.class` sai
- [ ] `UnsupportedClassVersionError` xảy ra khi nào

---

## 9. Thuật ngữ cần nhớ
`bytecode` · `JVM` · `JDK` · `JRE` · `javac` · `javap` · `classloader` · `bytecode verification` · `JIT` · `operand stack` · `constant pool` · `LTS` · `classpath` · `entry point`

---

👉 Làm xong hands-on thì mở `exercises/README.md`. **Đừng mở `solutions/` trước khi tự làm.**
