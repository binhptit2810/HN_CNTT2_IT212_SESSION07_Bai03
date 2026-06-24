# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Tái cấu trúc/Tối ưu mã nguồn cũ - Clean Code)

# 1. Phân tích các lỗi vi phạm Clean Code của mã nguồn ban đầu

## 1.1. Đặt tên biến không có ý nghĩa

Các biến:

```java
f
out
r
l
t
p
w
```

không phản ánh mục đích sử dụng.

Ví dụ:

```java
double t = 0;
```

Người đọc không biết `t` là gì.

Nên đổi thành:

```java
double totalAmount = 0;
```

---

## 1.2. Vi phạm nguyên tắc SRP (Single Responsibility Principle)

Lớp `ReportGenerator` đang thực hiện cùng lúc nhiều nhiệm vụ:

### Đọc file

```java
BufferedReader r = new BufferedReader(new FileReader(f));
```

### Phân tích dữ liệu

```java
String[] p = l.split(",");
```

### Tính toán

```java
t += amt;
```

### Ghi báo cáo

```java
PrintWriter w = new PrintWriter(new FileWriter(out));
```

Một lớp đang gánh quá nhiều trách nhiệm.

---

## 1.3. Xử lý ngoại lệ kém

```java
throws Exception
```

Đây là cách bắt lỗi quá rộng.

Không phân biệt được:

- IOException
- NumberFormatException
- ArrayIndexOutOfBoundsException

---

## 1.4. Không kiểm tra dữ liệu đầu vào

Không kiểm tra:

```java
f == null
out == null
```

Không kiểm tra:

```java
p.length
```

Nếu dữ liệu lỗi sẽ làm chương trình sập.

---

## 1.5. Không sử dụng try-with-resources

```java
r.close();
w.close();
```

Nếu có Exception giữa chừng:

```java
close()
```

sẽ không được gọi.

Có nguy cơ rò rỉ tài nguyên.

---

## 1.6. Hardcode logic xử lý

```java
COMPLETED
```

```java
100
```

được ghi trực tiếp trong mã nguồn.

Khó bảo trì.

---

## 1.7. Không có Logging

```java
System.out.println("Done processing " + f);
```

Không phù hợp môi trường doanh nghiệp.

Khó theo dõi lỗi.

---

# 2. Refinement Chain - Chuỗi Prompt cải tiến 3 vòng

# Vòng 1 - Robustness

## Prompt

```text
Bạn là Java Senior Engineer.

Hãy refactor đoạn code dưới đây theo hướng tăng độ ổn định (Robustness).

Yêu cầu:

1. Kiểm tra null và chuỗi rỗng cho tất cả tham số đầu vào.
2. Thay thế việc throws Exception bằng các ngoại lệ cụ thể.
3. Sử dụng try-with-resources.
4. Xử lý IOException an toàn.
5. Xử lý NumberFormatException.
6. Nếu một dòng dữ liệu bị lỗi:
   - Ghi nhận lỗi.
   - Bỏ qua dòng đó.
   - Tiếp tục xử lý các dòng còn lại.
7. Không để chương trình bị dừng chỉ vì một bản ghi lỗi.
8. Giữ nguyên chức năng nghiệp vụ hiện tại.
9. Giải thích các thay đổi sau khi refactor.
```

---

# Vòng 2 - Clean Code & SRP

## Prompt

```text
Tiếp tục cải tiến kết quả từ vòng trước.

Yêu cầu:

1. Áp dụng nguyên tắc Single Responsibility Principle (SRP).
2. Tách trách nhiệm thành các lớp hoặc phương thức riêng:
   - Đọc file.
   - Xử lý đơn hàng.
   - Sinh báo cáo.
3. Đổi toàn bộ tên biến theo chuẩn CamelCase.
4. Loại bỏ các tên biến một ký tự.
5. Tạo các DTO cần thiết nếu phù hợp.
6. Tăng khả năng mở rộng và dễ kiểm thử (Unit Test).
7. Giải thích rõ lớp nào chịu trách nhiệm cho phần nào.
```

---

# Vòng 3 - Logging & Context Tuning

## Prompt

```text
Tiếp tục cải tiến kết quả từ vòng trước theo tiêu chuẩn doanh nghiệp.

Yêu cầu:

1. Tích hợp Lombok.
2. Sử dụng @Slf4j.
3. Thay thế toàn bộ System.out.println bằng log.info(), log.warn(), log.error().
4. Đưa các giá trị hardcode ra cấu hình hoặc truyền qua tham số.
5. Sử dụng final cho các biến không thay đổi.
6. Tăng khả năng bảo trì và mở rộng.
7. Đảm bảo code tương thích Java 17.
8. Sinh mã nguồn hoàn chỉnh cuối cùng.
9. Giải thích các cải tiến đã thực hiện.
```

---

# 3. Mã nguồn Java hoàn chỉnh sau tối ưu

## OrderReport.java

```java
public record OrderReport(
        double totalAmount,
        java.util.List<String> completedOrderIds
) {
}
```

---

## OrderFileReader.java

```java
import lombok.extern.slf4j.Slf4j;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;

@Slf4j
public class OrderFileReader {

    public List<String> readLines(String inputFilePath)
            throws IOException {

        if (inputFilePath == null || inputFilePath.isBlank()) {
            throw new IllegalArgumentException(
                    "Input file path cannot be null or empty"
            );
        }

        log.info("Reading file: {}", inputFilePath);

        return Files.readAllLines(Path.of(inputFilePath));
    }
}
```

---

## OrderProcessor.java

```java
import lombok.extern.slf4j.Slf4j;

import java.util.ArrayList;
import java.util.List;

@Slf4j
public class OrderProcessor {

    private final double minimumAmount;

    public OrderProcessor(double minimumAmount) {
        this.minimumAmount = minimumAmount;
    }

    public OrderReport processOrders(List<String> orderLines) {

        double totalAmount = 0;
        List<String> completedOrderIds = new ArrayList<>();

        for (String orderLine : orderLines) {

            try {

                String[] fields = orderLine.split(",");

                if (fields.length < 3) {
                    log.warn("Invalid record: {}", orderLine);
                    continue;
                }

                String orderId = fields[0];
                double amount =
                        Double.parseDouble(fields[1]);
                String status = fields[2];

                if ("COMPLETED".equals(status)
                        && amount > minimumAmount) {

                    totalAmount += amount;
                    completedOrderIds.add(orderId);
                }

            } catch (NumberFormatException ex) {

                log.warn(
                        "Invalid amount in line: {}",
                        orderLine
                );
            }
        }

        return new OrderReport(
                totalAmount,
                completedOrderIds
        );
    }
}
```

---

## ReportWriter.java

```java
import lombok.extern.slf4j.Slf4j;

import java.io.IOException;
import java.io.PrintWriter;
import java.nio.file.Files;
import java.nio.file.Path;

@Slf4j
public class ReportWriter {

    public void writeReport(
            String outputFilePath,
            OrderReport report
    ) throws IOException {

        if (outputFilePath == null
                || outputFilePath.isBlank()) {

            throw new IllegalArgumentException(
                    "Output path cannot be empty"
            );
        }

        try (PrintWriter writer =
                     new PrintWriter(
                             Files.newBufferedWriter(
                                     Path.of(outputFilePath)
                             )
                     )) {

            writer.println(
                    "Total: " + report.totalAmount()
            );

            for (String orderId :
                    report.completedOrderIds()) {

                writer.println(
                        "Order ID: " + orderId
                );
            }

            log.info(
                    "Report generated successfully: {}",
                    outputFilePath
            );
        }
    }
}
```

---

## ReportGenerator.java

```java
import lombok.extern.slf4j.Slf4j;

@Slf4j
public class ReportGenerator {

    private final OrderFileReader fileReader;
    private final OrderProcessor orderProcessor;
    private final ReportWriter reportWriter;

    public ReportGenerator(
            OrderFileReader fileReader,
            OrderProcessor orderProcessor,
            ReportWriter reportWriter
    ) {

        this.fileReader = fileReader;
        this.orderProcessor = orderProcessor;
        this.reportWriter = reportWriter;
    }

    public void generateReport(
            String inputFilePath,
            String outputFilePath
    ) {

        try {

            var orderLines =
                    fileReader.readLines(
                            inputFilePath
                    );

            var report =
                    orderProcessor.processOrders(
                            orderLines
                    );

            reportWriter.writeReport(
                    outputFilePath,
                    report
            );

            log.info(
                    "Finished processing file {}",
                    inputFilePath
            );

        } catch (Exception ex) {

            log.error(
                    "Failed to generate report",
                    ex
            );
        }
    }
}
```

---

# Kết quả sau tối ưu

✔ Áp dụng SRP hoàn chỉnh.

✔ Tách riêng:

- Đọc file.
- Xử lý dữ liệu.
- Ghi báo cáo.

✔ Sử dụng Logging chuẩn doanh nghiệp với Lombok `@Slf4j`.

✔ Loại bỏ `System.out.println()`.

✔ Xử lý lỗi an toàn, không làm sập chương trình khi gặp dòng dữ liệu lỗi.

✔ Tên biến rõ nghĩa theo chuẩn CamelCase.

✔ Sử dụng `try-with-resources`.

✔ Tăng khả năng bảo trì, mở rộng và Unit Testing.

✔ Tương thích Java 17 và phù hợp tiêu chuẩn Clean Code doanh nghiệp.
