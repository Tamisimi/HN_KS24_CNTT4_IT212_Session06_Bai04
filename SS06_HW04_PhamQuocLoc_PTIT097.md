# BÀI 4: Thực hành Tích hợp API Vận chuyển Bất đồng bộ (Technical Learning Prompts)

## Nội dung Prompt học tập kiến thức kỹ thuật nâng cao

```text
Hãy đóng vai trò là một Senior Java Architect đồng thời là một Technical Trainer có nhiều kinh nghiệm đào tạo Spring Boot và Microservices.

Bối cảnh:

Tôi đang xây dựng hệ thống thương mại điện tử SpeedyCart.

Sau khi đơn hàng được tạo thành công, hệ thống cần đồng bộ dữ liệu sang hệ thống vận chuyển của bên thứ ba (Giao Hàng Nhanh, Viettel Post, J&T Express...) thông qua REST API.

Tech Lead yêu cầu việc gọi API phải thực hiện theo cơ chế bất đồng bộ (Asynchronous / Non-blocking) để không làm chậm luồng xử lý chính của người dùng.

Tôi chưa từng sử dụng Spring WebClient (Spring WebFlux).

Nhiệm vụ:

Hãy hướng dẫn tôi theo 3 phần sau.

PHẦN 1 – LEVEL-BASED EXPLANATION

Giải thích WebClient và cơ chế Non-blocking theo 2 cấp độ:

Cấp độ 1 (Beginner):
- Giải thích bằng ví dụ thực tế trong cuộc sống.
- Có thể dùng phép ẩn dụ nhà hàng, shipper hoặc đặt đồ ăn.

Cấp độ 2 (Senior Developer):
- Giải thích các khái niệm:
  + Event Loop
  + Reactive Streams
  + Publisher / Subscriber
  + Mono
  + Flux
  + Backpressure

PHẦN 2 – COMPARATIVE ANALYSIS

Lập bảng so sánh RestTemplate và WebClient theo các tiêu chí:

- Blocking hay Non-blocking
- Số lượng Thread tiêu thụ
- Mức sử dụng RAM
- Hiệu năng
- Khả năng mở rộng
- Khả năng xử lý 10.000 request đồng thời
- Trường hợp sử dụng phù hợp

PHẦN 3 – PRACTICAL EXAMPLE

Viết class Java Spring Boot DeliveryIntegrationService sử dụng WebClient.

Yêu cầu:

1. Gửi POST request chứa thông tin đơn hàng.
2. Cấu hình Connection Timeout = 5 giây.
3. Retry tối đa 3 lần nếu:
   - Timeout
   - Lỗi mạng
4. Sau 3 lần retry nếu vẫn lỗi:
   - Ném ngoại lệ DeliveryIntegrationException
5. Sử dụng Lombok và @Slf4j để ghi log.
6. Code có chú thích bằng tiếng Việt.
7. Sử dụng Spring Boot 3.x và WebFlux.

Định dạng đầu ra:

1. Giải thích cấp độ Beginner.
2. Giải thích cấp độ Senior.
3. Bảng so sánh RestTemplate và WebClient.
4. Mã nguồn Java hoàn chỉnh.
```

---

# Minh chứng chạy thực tế (Phản hồi của AI)

## PHẦN 1 – LEVEL-BASED EXPLANATION

### Cấp độ 1 – Dành cho người mới bắt đầu

Hãy tưởng tượng bạn đi ăn tại một nhà hàng.

### RestTemplate (Blocking)

Bạn gọi món.

Sau đó:

```text
Ngồi chờ
Không làm gì khác
Đợi món ra
```

Trong lúc chờ:

```text
Thread bị chiếm giữ
```

cho đến khi nhận được món ăn.

---

### WebClient (Non-blocking)

Bạn gọi món.

Nhà hàng đưa cho bạn thiết bị rung.

Bạn có thể:

```text
Đi dạo
Nói chuyện
Làm việc khác
```

Khi món ăn xong:

```text
Thiết bị rung lên
```

và bạn quay lại nhận món.

Đây chính là cơ chế:

```text
Non-blocking
```

---

## Cấp độ 2 – Dành cho Senior Developer

### Event Loop

WebClient sử dụng:

```text
Netty Event Loop
```

Thay vì tạo:

```text
1 Thread / 1 Request
```

hệ thống dùng một nhóm nhỏ Event Loop Threads để xử lý rất nhiều kết nối.

---

### Reactive Streams

Reactive Streams là chuẩn xử lý:

```text
Asynchronous
Non-blocking
Backpressure
```

---

### Publisher

Nguồn phát dữ liệu.

Ví dụ:

```java
Mono<OrderResponse>
```

---

### Subscriber

Đối tượng nhận dữ liệu khi Publisher phát ra.

---

### Mono

Đại diện:

```text
0 hoặc 1 kết quả
```

Ví dụ:

```java
Mono<OrderResponse>
```

---

### Flux

Đại diện:

```text
0 đến N kết quả
```

Ví dụ:

```java
Flux<Product>
```

---

### Backpressure

Cho phép Consumer xử lý dữ liệu theo tốc độ phù hợp.

Tránh:

```text
Producer gửi quá nhanh
Consumer bị quá tải
```

---

# PHẦN 2 – COMPARATIVE ANALYSIS

| Tiêu chí                 | RestTemplate         | WebClient                   |
| ------------------------ | -------------------- | --------------------------- |
| Mô hình                  | Blocking             | Non-blocking                |
| Thread sử dụng           | 1 Request = 1 Thread | Event Loop                  |
| RAM tiêu thụ             | Cao                  | Thấp                        |
| Throughput               | Trung bình           | Cao                         |
| Khả năng mở rộng         | Hạn chế              | Rất tốt                     |
| 10.000 Request đồng thời | Dễ nghẽn Thread Pool | Xử lý tốt                   |
| Reactive Support         | Không                | Có                          |
| Trường hợp phù hợp       | CRUD đơn giản        | Microservices, High Traffic |

---

## Mô phỏng 10.000 Request đồng thời

### RestTemplate

```text
10.000 Request
≈ 10.000 Thread
```

Nguy cơ:

```text
OutOfMemoryError
Thread Exhaustion
```

---

### WebClient

```text
10.000 Request
≈ vài chục Event Loop Thread
```

Hiệu quả hơn rất nhiều.

---

# PHẦN 3 – PRACTICAL EXAMPLE

## DeliveryIntegrationException

```java
public class DeliveryIntegrationException
        extends RuntimeException {

    public DeliveryIntegrationException(String message) {
        super(message);
    }
}
```

---

## WebClient Configuration

```java
import io.netty.channel.ChannelOption;
import io.netty.handler.timeout.ReadTimeoutHandler;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import org.springframework.http.client.reactive.ReactorClientHttpConnector;

import org.springframework.web.reactive.function.client.WebClient;

import reactor.netty.http.client.HttpClient;

@Configuration
public class WebClientConfig {

    @Bean
    public WebClient deliveryWebClient() {

        HttpClient httpClient =
                HttpClient.create()
                        .option(
                                ChannelOption.CONNECT_TIMEOUT_MILLIS,
                                5000)
                        .doOnConnected(conn ->
                                conn.addHandlerLast(
                                        new ReadTimeoutHandler(5)));

        return WebClient.builder()
                .clientConnector(
                        new ReactorClientHttpConnector(
                                httpClient))
                .build();
    }
}
```

---

## DeliveryIntegrationService

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;

import reactor.core.publisher.Mono;

import java.time.Duration;

@Service
@RequiredArgsConstructor
@Slf4j
public class DeliveryIntegrationService {

    private final WebClient deliveryWebClient;

    public Mono<String> sendOrder(OrderRequest request) {

        log.info(
                "Sending order to delivery provider. OrderId={}",
                request.getOrderId());

        return deliveryWebClient
                .post()
                .uri(
                        "https://api.shipping-partner.com/orders")
                .bodyValue(request)
                .retrieve()
                .bodyToMono(String.class)

                .timeout(Duration.ofSeconds(5))

                .retry(3)

                .doOnSuccess(response ->
                        log.info(
                                "Delivery API success. Response={}",
                                response))

                .doOnError(error ->
                        log.error(
                                "Delivery API failed",
                                error))

                .onErrorResume(error ->
                        Mono.error(
                                new DeliveryIntegrationException(
                                        "Cannot connect to delivery provider")));
    }
}
```

---

# Kết luận

Qua kỹ thuật Prompt học kiến thức nâng cao:

### Level-based Explanation

Giúp hiểu WebClient từ mức cơ bản đến chuyên sâu.

### Comparative Analysis

Giúp nhận biết khi nào nên dùng:

```text
RestTemplate
```

và khi nào nên dùng:

```text
WebClient
```

### Practical Examples

Cung cấp ví dụ Production-ready:

* Spring Boot 3.x
* WebFlux
* Connection Timeout 5 giây
* Retry 3 lần
* Logging với @Slf4j
* Custom Exception

Đây là cách tiếp cận hiệu quả để vừa học lý thuyết vừa áp dụng ngay vào hệ thống thực tế.
