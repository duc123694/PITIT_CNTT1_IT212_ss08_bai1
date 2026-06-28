## BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

### 1. Phân tích các trường hợp biên khi đọc JSON từ hệ thống cũ

Khi đọc chuỗi JSON giao dịch từ hệ thống Core Banking cũ, có thể gặp các lỗi biên sau:

* JSON không đúng định dạng, thiếu dấu ngoặc, thiếu dấu phẩy.
* Một phần tử giao dịch bị thiếu trường `id`, `amount`, `status` hoặc `transactionDate`.
* `id` bị rỗng, chỉ chứa khoảng trắng hoặc null.
* `amount` là số âm, bằng 0, null hoặc là chuỗi không chuyển được sang số như `"abc"`, `"12x"`.
* `status` không hợp lệ, ví dụ `"PENDING"`, `"DONE"`, `"CANCELLED"`, chỉ chấp nhận `"SUCCESS"` hoặc `"FAILED"`.
* `transactionDate` sai định dạng, ví dụ `"2024/01/01"`, `"abc"`, `"32-13-2024"`.
* Một số dòng hợp lệ, một số dòng lỗi: chương trình phải bỏ qua dòng lỗi, ghi log và tiếp tục xử lý.
* JSON đầu vào là null, chuỗi rỗng hoặc danh sách rỗng.
* Dữ liệu có khoảng trắng thừa ở `id` hoặc `status`, cần chuẩn hóa bằng `trim()`.

---

### 2. Prompt tối ưu yêu cầu AI sinh code

Hãy đóng vai trò là Senior Java Developer có kinh nghiệm xử lý dữ liệu tích hợp giữa hệ thống Core Banking cũ và hệ thống Spring Boot mới.

Bối cảnh:
SecureBank cần import danh sách giao dịch từ hệ thống Core Banking cũ. Dữ liệu đầu vào là một chuỗi Raw JSON string đại diện cho danh sách giao dịch. JSON có thể chứa nhiều dòng lỗi như thiếu id, amount sai kiểu dữ liệu, amount âm, status không hợp lệ hoặc transactionDate sai định dạng.

Mục tiêu:
Hãy thiết kế và sinh mã nguồn Java 17 cho class `TransactionParser` dùng để parse và chuẩn hóa dữ liệu giao dịch.

Yêu cầu input:

* Input là một chuỗi JSON thô.
* JSON là danh sách các object giao dịch.
* Mỗi object có các trường:

    * `id`
    * `amount`
    * `status`
    * `transactionDate`

Ví dụ dữ liệu đầu vào có cả dòng đúng và dòng lỗi:

```json
[
  {
    "id": "TXN001",
    "amount": 150000,
    "status": "SUCCESS",
    "transactionDate": "2024-05-20T10:15:30"
  },
  {
    "id": "",
    "amount": 200000,
    "status": "FAILED",
    "transactionDate": "2024-05-20T11:00:00"
  },
  {
    "id": "TXN003",
    "amount": "abc",
    "status": "SUCCESS",
    "transactionDate": "2024-05-20T12:00:00"
  },
  {
    "id": "TXN004",
    "amount": -50000,
    "status": "SUCCESS",
    "transactionDate": "2024-05-20T13:00:00"
  },
  {
    "id": "TXN005",
    "amount": 90000,
    "status": "PENDING",
    "transactionDate": "2024-05-20T14:00:00"
  },
  {
    "id": "TXN006",
    "amount": 120000,
    "status": "FAILED",
    "transactionDate": "wrong-date"
  }
]
```

Yêu cầu output:

* Trả về `List<TransactionDTO>`.
* `TransactionDTO` là Java record gồm:

    * `String id`
    * `BigDecimal amount`
    * `String status`
    * `LocalDateTime localDateTime`

Ràng buộc kỹ thuật:

* Sử dụng Jackson `ObjectMapper` của Spring Boot để parse JSON.
* Sử dụng Java 17.
* Không được để một dòng lỗi làm sập toàn bộ tiến trình đọc.
* Nếu một giao dịch không hợp lệ thì bỏ qua dòng đó.
* Phải ghi log lỗi cho từng dòng không hợp lệ.
* `amount` phải lớn hơn 0.
* `status` chỉ được nhận `"SUCCESS"` hoặc `"FAILED"`.
* `transactionDate` phải parse được sang `LocalDateTime`.
* Nên dùng `JsonNode` để xử lý linh hoạt vì dữ liệu cũ có thể sai kiểu.

Yêu cầu Dry-run CoT:
Trước khi viết code, hãy trình bày luồng xử lý từng bước ở mức tóm tắt, không cần giải thích quá dài:

1. Cách đọc JSON.
2. Cách duyệt từng giao dịch.
3. Cách validate từng trường.
4. Cách bỏ qua dòng lỗi và ghi log.
5. Cách thêm giao dịch hợp lệ vào danh sách kết quả.

Sau phần dry-run, hãy xuất mã nguồn đầy đủ gồm:

1. `TransactionDTO` record.
2. `TransactionParser` class.
3. Một hàm `main` ngắn để demo chạy thử với dữ liệu JSON mẫu ở trên.

---

### 3. Minh chứng chạy thực tế: Log phản hồi AI mẫu

#### Phần dry-run thuật toán

AI phản hồi:

Tôi sẽ xử lý bài toán theo các bước sau:

1. Nhận đầu vào là một chuỗi JSON thô.
2. Kiểm tra nếu chuỗi null hoặc rỗng thì trả về danh sách rỗng.
3. Dùng Jackson `ObjectMapper.readTree()` để parse chuỗi JSON thành `JsonNode`.
4. Kiểm tra node gốc có phải là array hay không. Nếu không phải array thì ghi log lỗi và trả về danh sách rỗng.
5. Duyệt từng phần tử trong array.
6. Với mỗi giao dịch:

    * Đọc `id`, kiểm tra không null và không rỗng.
    * Đọc `amount`, cố gắng chuyển sang `BigDecimal`.
    * Kiểm tra `amount > 0`.
    * Đọc `status`, chuẩn hóa bằng `trim().toUpperCase()`.
    * Kiểm tra `status` chỉ là `SUCCESS` hoặc `FAILED`.
    * Đọc `transactionDate`, parse sang `LocalDateTime`.
7. Nếu dòng nào lỗi thì ghi log và bỏ qua dòng đó.
8. Nếu hợp lệ thì tạo `TransactionDTO` và thêm vào danh sách kết quả.
9. Trả về `List<TransactionDTO>`.

#### Mã nguồn Java 17

```java
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;

public class TransactionParser {

    private final ObjectMapper objectMapper;

    public TransactionParser(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper;
    }

    public List<TransactionDTO> parse(String rawJson) {
        List<TransactionDTO> result = new ArrayList<>();

        if (rawJson == null || rawJson.trim().isEmpty()) {
            System.err.println("[ERROR] Raw JSON is null or empty");
            return result;
        }

        try {
            JsonNode rootNode = objectMapper.readTree(rawJson);

            if (!rootNode.isArray()) {
                System.err.println("[ERROR] JSON root must be an array");
                return result;
            }

            int index = 0;

            for (JsonNode node : rootNode) {
                try {
                    TransactionDTO transaction = parseTransaction(node, index);
                    result.add(transaction);
                } catch (IllegalArgumentException e) {
                    System.err.println("[ERROR] Skip transaction at index "
                            + index + ": " + e.getMessage());
                }

                index++;
            }

        } catch (Exception e) {
            System.err.println("[ERROR] Cannot parse raw JSON: " + e.getMessage());
        }

        return result;
    }

    private TransactionDTO parseTransaction(JsonNode node, int index) {
        String id = getRequiredText(node, "id");

        BigDecimal amount = getRequiredAmount(node, "amount");

        if (amount.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("amount must be greater than 0");
        }

        String status = getRequiredText(node, "status").toUpperCase();

        if (!status.equals("SUCCESS") && !status.equals("FAILED")) {
            throw new IllegalArgumentException("invalid status: " + status);
        }

        String transactionDateText = getRequiredText(node, "transactionDate");

        LocalDateTime localDateTime;

        try {
            localDateTime = LocalDateTime.parse(transactionDateText);
        } catch (DateTimeParseException e) {
            throw new IllegalArgumentException("invalid transactionDate: " + transactionDateText);
        }

        return new TransactionDTO(id, amount, status, localDateTime);
    }

    private String getRequiredText(JsonNode node, String fieldName) {
        JsonNode valueNode = node.get(fieldName);

        if (valueNode == null || valueNode.isNull()) {
            throw new IllegalArgumentException(fieldName + " is missing");
        }

        String value = valueNode.asText().trim();

        if (value.isEmpty()) {
            throw new IllegalArgumentException(fieldName + " is empty");
        }

        return value;
    }

    private BigDecimal getRequiredAmount(JsonNode node, String fieldName) {
        JsonNode valueNode = node.get(fieldName);

        if (valueNode == null || valueNode.isNull()) {
            throw new IllegalArgumentException(fieldName + " is missing");
        }

        try {
            return new BigDecimal(valueNode.asText().trim());
        } catch (NumberFormatException e) {
            throw new IllegalArgumentException(fieldName + " is not a valid number");
        }
    }

    public static void main(String[] args) {
        String rawJson = """
                [
                  {
                    "id": "TXN001",
                    "amount": 150000,
                    "status": "SUCCESS",
                    "transactionDate": "2024-05-20T10:15:30"
                  },
                  {
                    "id": "",
                    "amount": 200000,
                    "status": "FAILED",
                    "transactionDate": "2024-05-20T11:00:00"
                  },
                  {
                    "id": "TXN003",
                    "amount": "abc",
                    "status": "SUCCESS",
                    "transactionDate": "2024-05-20T12:00:00"
                  },
                  {
                    "id": "TXN004",
                    "amount": -50000,
                    "status": "SUCCESS",
                    "transactionDate": "2024-05-20T13:00:00"
                  },
                  {
                    "id": "TXN005",
                    "amount": 90000,
                    "status": "PENDING",
                    "transactionDate": "2024-05-20T14:00:00"
                  },
                  {
                    "id": "TXN006",
                    "amount": 120000,
                    "status": "FAILED",
                    "transactionDate": "wrong-date"
                  }
                ]
                """;

        TransactionParser parser = new TransactionParser(new ObjectMapper());

        List<TransactionDTO> transactions = parser.parse(rawJson);

        System.out.println("Valid transactions:");
        transactions.forEach(System.out::println);
    }
}
```

```java
import java.math.BigDecimal;
import java.time.LocalDateTime;

public record TransactionDTO(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime localDateTime
) {
}
```

#### Log chạy thử dự kiến

```text
[ERROR] Skip transaction at index 1: id is empty
[ERROR] Skip transaction at index 2: amount is not a valid number
[ERROR] Skip transaction at index 3: amount must be greater than 0
[ERROR] Skip transaction at index 4: invalid status: PENDING
[ERROR] Skip transaction at index 5: invalid transactionDate: wrong-date
Valid transactions:
TransactionDTO[id=TXN001, amount=150000, status=SUCCESS, localDateTime=2024-05-20T10:15:30]
```

### 4. Kết luận

Prompt trên đảm bảo đủ 4 cấu phần kỹ thuật gồm: vai trò AI, bối cảnh nghiệp vụ, yêu cầu input/output và ràng buộc kỹ thuật. Ngoài ra, prompt còn yêu cầu AI thực hiện dry-run trước khi sinh code, giúp kiểm tra luồng xử lý trước khi triển khai mã nguồn. Class `TransactionParser` được thiết kế theo hướng an toàn, không làm sập toàn bộ tiến trình khi gặp dữ liệu lỗi và vẫn trả về danh sách giao dịch hợp lệ.
