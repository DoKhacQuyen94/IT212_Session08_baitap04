# SS08_HW04_DoKhacQuyen_PTIT207

## BÀI 4: Thực hành Viết Unit Test (100 điểm)

---

## 1. Phác thảo các kịch bản kiểm thử biên cần thiết

### 1.1. TransactionParser

Các trường hợp biên cần kiểm thử cho class `TransactionParser` gồm:

1. Chuỗi JSON rỗng hoặc null
   - Đảm bảo phương thức trả về danh sách rỗng thay vì ném lỗi.

2. JSON bị lỗi định dạng
   - Ví dụ chuỗi không phải JSON hợp lệ.
   - Đảm bảo hệ thống ghi log và trả về danh sách rỗng hoặc bỏ qua dữ liệu lỗi.

3. JSON chứa số tiền âm
   - Đảm bảo giao dịch có `amount <= 0` bị bỏ qua.

4. JSON đúng định dạng
   - Đảm bảo các giao dịch hợp lệ được parse đúng sang `TransactionDTO`.

5. Các trường dữ liệu bị thiếu hoặc sai loại
   - Ví dụ `id` rỗng, `status` không hợp lệ, `transactionDate` sai định dạng.
   - Đảm bảo các dòng lỗi bị bỏ qua mà không làm sập chương trình.

### 1.2. LedgerBalanceCalculator

Các trường hợp biên cần kiểm thử cho class `LedgerBalanceCalculator` gồm:

1. Danh sách tài khoản `null`
   - Đảm bảo phương thức trả về `0.0`.

2. Danh sách rỗng
   - Đảm bảo phương thức trả về `0.0`.

3. Danh sách chứa tài khoản `null`
   - Đảm bảo các phần tử null bị bỏ qua.

4. Danh sách chứa tài khoản có số dư âm
   - Đảm bảo các tài khoản có số dư âm không được tính.

5. Kiểm thử lọc theo trạng thái hoạt động
   - Khi `activeOnly = true`, chỉ tính các tài khoản trạng thái `ACTIVE`.
   - Khi `activeOnly = false`, tính tất cả tài khoản có số dư dương.

6. Kiểm thử lọc theo chi nhánh
   - Chỉ tính các tài khoản thuộc đúng chi nhánh được truyền vào.

---

## 2. Prompt kiểm thử logic do tôi thiết kế

```text
Bạn là Senior QA Engineer chuyên về Java Unit Testing. Hãy viết bộ unit test bằng JUnit 5 và Mockito cho 2 class sau:

1. TransactionParser
2. LedgerBalanceCalculator

Yêu cầu công nghệ:
- Dùng JUnit 5.
- Dùng Mockito để mock các dependency hoặc repository nếu cần.
- Viết code sạch, dễ đọc, có chú thích bằng tiếng Việt.
- Sử dụng @Mock và @InjectMocks khi phù hợp.

Yêu cầu kiểm thử:
A. Cho TransactionParser:
- Test chuỗi JSON rỗng hoặc null.
- Test JSON bị lỗi định dạng.
- Test JSON chứa số tiền âm.
- Test JSON đúng định dạng và parse thành TransactionDTO đúng.
- Test các trường hợp dữ liệu lỗi biên như id rỗng, status không hợp lệ, transactionDate sai định dạng.

B. Cho LedgerBalanceCalculator:
- Test danh sách Account null.
- Test danh sách rỗng.
- Test danh sách chứa tài khoản null.
- Test danh sách chứa tài khoản có số dư âm.
- Test lọc theo trạng thái hoạt động khi activeOnly = true.
- Test lọc theo trạng thái hoạt động khi activeOnly = false.

Yêu cầu đầu ra:
- Phần 1: Phác thảo ngắn gọn các test case cần có.
- Phần 2: Mã nguồn JUnit 5 test class hoàn chỉnh cho TransactionParser.
- Phần 3: Mã nguồn JUnit 5 test class hoàn chỉnh cho LedgerBalanceCalculator.
- Không cần giải thích dài dòng ngoài code.
```

---

## 3. Minh chứng chạy thực tế (mẫu log phản hồi AI)

````text
[AI Response Log]

Dưới đây là bộ test JUnit 5 + Mockito cho cả hai class.

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.MockitoAnnotations;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.Mockito.when;

class TransactionParserTest {

    @Mock
    private ObjectMapper objectMapper;

    @InjectMocks
    private TransactionParser transactionParser;

    @BeforeEach
    void setUp() {
        MockitoAnnotations.openMocks(this);
    }

    @Test
    @DisplayName("Trả về danh sách rỗng khi chuỗi JSON rỗng")
    void shouldReturnEmptyList_whenRawJsonIsBlank() {
        // Arrange
        String rawJson = "   ";

        // Act
        List<TransactionDTO> result = transactionParser.parse(rawJson);

        // Assert
        assertTrue(result.isEmpty());
    }

    @Test
    @DisplayName("Trả về danh sách rỗng khi JSON bị lỗi định dạng")
    void shouldReturnEmptyList_whenJsonIsMalformed() throws Exception {
        // Arrange
        String rawJson = "{invalid json";
        when(objectMapper.readTree(rawJson)).thenThrow(new com.fasterxml.jackson.core.JsonProcessingException("bad json") {
        });

        // Act
        List<TransactionDTO> result = transactionParser.parse(rawJson);

        // Assert
        assertTrue(result.isEmpty());
    }

    @Test
    @DisplayName("Bỏ qua giao dịch có amount âm")
    void shouldSkipTransaction_whenAmountIsNegative() {
        // Arrange
        String rawJson = "[{\"id\":\"T1\",\"amount\":-10,\"status\":\"SUCCESS\",\"transactionDate\":\"2026-06-24T10:00:00\"}]";

        // Act
        List<TransactionDTO> result = transactionParser.parse(rawJson);

        // Assert
        assertTrue(result.isEmpty());
    }

    @Test
    @DisplayName("Parse đúng giao dịch hợp lệ")
    void shouldParseValidTransaction() {
        // Arrange
        String rawJson = "[{\"id\":\"T1\",\"amount\":100.5,\"status\":\"SUCCESS\",\"transactionDate\":\"2026-06-24T10:00:00\"}]";

        // Act
        List<TransactionDTO> result = transactionParser.parse(rawJson);

        // Assert
        assertEquals(1, result.size());
        assertEquals("T1", result.get(0).id());
        assertEquals(new BigDecimal("100.5"), result.get(0).amount());
        assertEquals("SUCCESS", result.get(0).status());
        assertEquals(LocalDateTime.of(2026, 6, 24, 10, 0), result.get(0).localDateTime());
    }
}
````

```java
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;

class LedgerBalanceCalculatorTest {

    private final LedgerBalanceCalculator calculator = new LedgerBalanceCalculator();

    @Test
    @DisplayName("Trả về 0 khi danh sách tài khoản là null")
    void shouldReturnZero_whenAccountsIsNull() {
        double result = calculator.calculateTotalBalance(null, "HCM", true);
        assertEquals(0.0, result);
    }

    @Test
    @DisplayName("Trả về 0 khi danh sách tài khoản rỗng")
    void shouldReturnZero_whenAccountsIsEmpty() {
        double result = calculator.calculateTotalBalance(List.of(), "HCM", true);
        assertEquals(0.0, result);
    }

    @Test
    @DisplayName("Bỏ qua tài khoản null trong danh sách")
    void shouldIgnoreNullAccounts() {
        List<Account> accounts = List.of(null, new Account("HCM", "ACTIVE", 100));
        double result = calculator.calculateTotalBalance(accounts, "HCM", true);
        assertEquals(100.0, result);
    }

    @Test
    @DisplayName("Bỏ qua tài khoản có số dư âm")
    void shouldIgnoreNegativeBalanceAccounts() {
        List<Account> accounts = List.of(new Account("HCM", "ACTIVE", -50), new Account("HCM", "ACTIVE", 200));
        double result = calculator.calculateTotalBalance(accounts, "HCM", true);
        assertEquals(200.0, result);
    }

    @Test
    @DisplayName("Chỉ tính tài khoản ACTIVE khi activeOnly là true")
    void shouldOnlyIncludeActiveAccounts_whenActiveOnlyIsTrue() {
        List<Account> accounts = List.of(
                new Account("HCM", "ACTIVE", 100),
                new Account("HCM", "INACTIVE", 200)
        );
        double result = calculator.calculateTotalBalance(accounts, "HCM", true);
        assertEquals(100.0, result);
    }

    @Test
    @DisplayName("Tính cả tài khoản không ACTIVE khi activeOnly là false")
    void shouldIncludeAllPositiveBalanceAccounts_whenActiveOnlyIsFalse() {
        List<Account> accounts = List.of(
                new Account("HCM", "ACTIVE", 100),
                new Account("HCM", "INACTIVE", 200)
        );
        double result = calculator.calculateTotalBalance(accounts, "HCM", false);
        assertEquals(300.0, result);
    }
}
```

```

---

## 4. Kết luận

Prompt này hướng dẫn AI viết bộ unit test đầy đủ cho các case biên quan trọng, phù hợp cho môi trường QA và UAT, đồng thời đảm bảo code JUnit 5 sạch, rõ ý nghĩa và dễ bảo trì.
```
