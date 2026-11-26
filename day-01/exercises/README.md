# Day 01 — Bài tập

Làm lần lượt. Code đặt trong `exercises/` (cùng folder này). **Không mở `solutions/` trước khi tự làm xong.**

---

## Mức 1 — Cơ bản (bắt buộc)

### B1.1 — `Info.java`
Viết class `Info` in ra đúng 4 dòng, dùng thông tin lấy từ **system property** (tự tra `System.getProperty`):
```
Java version: 21.0.6
JVM name: OpenJDK 64-Bit Server VM
OS: Windows 10
User dir: E:\udiahn-learning\java\day-01\exercises
```
Gợi ý key: `java.version`, `java.vm.name`, `os.name`, `user.dir`.

### B1.2 — `Greeter.java`
Nhận tên từ dòng lệnh và in `Chao <ten>!`.
- `java Greeter Udiahn` → `Chao Udiahn!`
- `java Greeter` (không tham số) → in `Chao ban la!` thay vì crash.

### B1.3 — Bytecode
Compile `Greeter.java`, chạy `javap -c Greeter.class`, và **viết ra file `exercises/bytecode-notes.md`** trả lời:
1. Có bao nhiêu method trong class file? Kể tên. (Gợi ý: nhiều hơn số method mày viết — tại sao?)
2. `stack=` và `locals=` của `main` là bao nhiêu? Mỗi số nghĩa là gì?
3. Tìm lệnh bytecode nào thực hiện việc gọi `println`. Nó tên gì?

---

## Mức 2 — Vận dụng

### B2.1 — `Calc.java`
Nhận 2 số và 1 toán tử từ dòng lệnh, in kết quả:
```
java Calc 7 + 3     ->  7 + 3 = 10
java Calc 10 / 4    ->  10 / 4 = 2        (integer division - giai thich trong NOTES vi sao)
java Calc 10 / 0    ->  Loi: khong chia duoc cho 0
java Calc abc + 3   ->  Loi: tham so khong phai so
```
Yêu cầu: **không để program crash với stack trace** trong bất kỳ input nào.
(Chưa học try/catch cũng được — tự tra `Integer.parseInt` và tự mò. Mò được là học được.)

### B2.2 — Chứng minh portability
Compile trên Windows, chạy **cùng file `.class`** trong WSL. Chụp/paste output cả 2 bên vào `exercises/portability.md` + viết 2 dòng giải thích vì sao chạy được.

### B2.3 — Tự gây ra `UnsupportedClassVersionError`
Compile `Hello.java` bằng JDK 21 bình thường, rồi tìm cách làm JVM từ chối nó bằng cách compile ngược lại:
```powershell
javac --release 21 Hello.java
javac --release 8  -d out8 Hello.java
javap -v out8\Hello.class | Select-String "major"
```
Ghi lại: major version của `--release 8` là bao nhiêu? Lập bảng major version ↔ Java version từ 8 đến 21 vào `exercises/class-versions.md`.

---

## Mức 3 — Thử thách (phần phân biệt pro)

### B3.1 — Tìm bug
File `exercises/Broken.java` (tao đã tạo sẵn) có **4 lỗi** làm nó không compile hoặc không chạy được. Tìm cả 4, với mỗi lỗi ghi vào `exercises/broken-fix.md`:
- Lỗi ở đâu (dòng nào)
- Đây là lỗi **compile-time** hay **runtime**?
- Thông báo lỗi chính xác javac/java đưa ra
- Cách fix

### B3.2 — Câu hỏi suy luận (viết câu trả lời, không cần code)
1. `static` block và `main` — cái nào chạy trước? Vì sao? Tự viết code chứng minh.
2. Nếu bytecode là portable, tại sao vẫn tồn tại image Docker `openjdk:21-jdk-alpine` và `openjdk:21-jdk-slim` khác nhau? (Nối sang DevSecOps)
3. JVM có bytecode verification, tại sao Java vẫn có lỗ hổng security nghiêm trọng (Log4Shell, deserialization)? Verification bảo vệ cái gì và **không** bảo vệ cái gì?

### B3.3 — Khám phá
Chạy `java -XX:+PrintFlagsFinal -version | Select-String "MaxHeapSize"`. Heap tối đa mặc định của máy mày là bao nhiêu MB? Nó liên quan thế nào tới RAM máy? Ghi vào NOTES.

---

## Khi xong
Nói với tao (Claude): **"review day 01"** — tao sẽ đọc code mày viết, chấm từng bài, chỉ code smell, và ghi kết luận vào `REVIEW.md`.
