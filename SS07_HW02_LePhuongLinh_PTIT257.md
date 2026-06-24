# Bài 2: Tối ưu Prompt 

## 1. Nội dung Prompt sau khi tối ưu

### Vai trò (Role)

Hãy đóng vai trò là một **Java Debugger** và Senior Java Developer 
có nhiều kinh nghiệm xử lý lỗi Runtime trong Java và Spring Boot.

---

### Mục tiêu (Task)

Tôi muốn bạn phân tích nguyên nhân gây lỗi `NullPointerException`, 
giải thích Root Cause, và đề xuất cách sửa chữa an toàn theo nguyên tắc OOP.

### Ngữ cảnh (Context)

Mã nguồn gây lỗi:

```java
import java.util.Map;

public class PaymentProcessor {

    private Map<String, Double> exchangeRates;

    public double processPayment(String currency, double amount) {

        double rate = exchangeRates.get(currency);

        return amount * rate;

    }

}
```

Stack Trace:

```text
Exception in thread "main"

java.lang.NullPointerException:

Cannot invoke "java.util.Map.get(Object)"

because "this.exchangeRates" is null

at PaymentProcessor.processPayment(PaymentProcessor.java:7)

at Main.main(Main.java:8)
```

### Ràng buộc (Constraints)

1. Phân tích Root Cause của lỗi.

2. Giải thích chính xác dòng nào gây lỗi.

3. Sửa lỗi bằng:

```java
ConcurrentHashMap
```

4. Không được:

```text
public Map exchangeRates
```

hoặc trả trực tiếp Map ra ngoài.

Phải giữ:

```text
Encapsulation (Tính bao đóng OOP)
```

5. Thêm phương thức:

```java
addExchangeRate()
```

để cập nhật tỷ giá.

6. Nếu currency không tồn tại:

```java
throw IllegalArgumentException
```

### Định dạng đầu ra (Output Format)

Trình bày:

1. Root Cause.
2. Giải thích Stack Trace.
3. Code Java hoàn chỉnh.
4. Giải thích tại sao ConcurrentHashMap an toàn hơn HashMap.

# 2. Phân tích lỗi do AI sinh ra

## Root Cause

Lỗi:

```text
java.lang.NullPointerException
```

xuất hiện vì:

```java
private Map<String, Double> exchangeRates;
```

chỉ được khai báo nhưng:

```text
Chưa khởi tạo đối tượng Map.
```

Do đó:

```java
exchangeRates.get(currency);
```

thực chất là:

```java
null.get(currency);
```

và JVM ném:

```text
NullPointerException
```

## Phân tích Stack Trace

```text
Cannot invoke

"java.util.Map.get(Object)"

because

"this.exchangeRates"

is null
```

Nghĩa là:

```text
exchangeRates chưa được new.
```

Dòng gây lỗi:

```text
PaymentProcessor.java:7
```

chính là:

```java
double rate = exchangeRates.get(currency);
```

Đường đi của lỗi:

```text
Main.main()

↓

processPayment()

↓

exchangeRates.get()

↓

NullPointerException
```

# 3. Mã nguồn Java đã sửa hoàn chỉnh

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    private final Map<String, Double> exchangeRates;

    public PaymentProcessor() {

        this.exchangeRates = new ConcurrentHashMap<>();

    }

    public void addExchangeRate(String currency, Double rate) {

        if (currency == null || currency.isBlank()) {

            throw new IllegalArgumentException("Currency cannot be empty");
        }

        if (rate == null || rate <= 0) {
            throw new IllegalArgumentException("Exchange rate must be positive");
        }

        exchangeRates.put(currency, rate);

    }

    public double processPayment(String currency, double amount) {

        Double rate = exchangeRates.get(currency);

        if (rate == null) {
            throw new IllegalArgumentException("Currency not supported: " + currency);
        }

        return amount * rate;

    }

}
```

# 4. Ví dụ sử dụng

```java
public class Main {

    public static void main(String[] args) {

        PaymentProcessor processor = new PaymentProcessor();

        processor.addExchangeRate("USD", 26000.0);

        processor.addExchangeRate("EUR", 30000.0);

        double result = processor.processPayment("USD", 100);

        System.out.println(result);

    }

}
```

Kết quả:

```text
2600000.0
```

# 5. Tại sao ConcurrentHashMap an toàn hơn HashMap?

## HashMap

Nếu nhiều Thread:

```text
Thread A

put()

↓

Thread B

get()

↓

Có thể xảy ra race condition.
```

Dẫn tới:

```text
Dữ liệu sai

Hoặc mất dữ liệu.
```

## ConcurrentHashMap

Sử dụng:

```text
Thread-safe

Fine-grained locking

CAS (Compare And Swap)
```

Cho phép:

```text
Nhiều Thread

Đọc/Ghi

Đồng thời

Mà vẫn an toàn.
```

Ví dụ:

```text
Thread A

USD → 26000

Song song

Thread B

EUR → 30000
```

Hệ thống vẫn hoạt động ổn định.

# 6. Kết luận

Nguyên nhân gốc rễ của lỗi:

```text
exchangeRates = null
```

Giải pháp an toàn:

```text
ConcurrentHashMap

+

Constructor Initialization

+

Encapsulation

+

Validation dữ liệu đầu vào
```

Cách thiết kế này phù hợp với các hệ thống thanh toán thực tế như:

* QuickPay.
* FinTech.
* Payment Gateway.
* Currency Exchange Service.

vì đảm bảo:

* Không phát sinh NullPointerException.
* Thread-safe.
* Dễ mở rộng.
* Tuân thủ nguyên tắc OOP.
