# BÀI 5: Thực hành Thiết kế Cổng Kiểm toán đối soát giao dịch (Creative/Advanced)

## 1. Ý đồ thiết kế quy trình
- **Bài toán:** Đối soát (Reconcile) khối lượng lớn dữ liệu giao dịch từ Core Banking và đối tác bên thứ ba. Thường xuyên gặp các vấn đề về hiệu năng và bất đồng bộ thời gian (múi giờ).
- **Quy trình tương tác AI 3 bước:**
  - Bước 1: Yêu cầu AI đưa ra kiến trúc để xử lý khối lượng dữ liệu khổng lồ (In-memory so với SQL Database).
  - Bước 2: Yêu cầu AI giải quyết logic kinh doanh hóc búa nhất: chuẩn hóa Timezone.
  - Bước 3: Sau khi đã có chiến lược kiến trúc và xử lý Timezone, yêu cầu AI viết Code sử dụng CoT.

## 2. Nội dung 3 Prompt
**Prompt 1 (Bước 1):**
```text
Đóng vai trò System Designer cho hệ thống ngân hàng. Hãy đề xuất và so sánh 2 phương án xây dựng hệ thống đối soát giao dịch: 
- Phương án 1: Đối soát trực tiếp trong bộ nhớ bằng cách nạp toàn bộ 2 danh sách vào Java Collection.
- Phương án 2: Thực hiện đối soát ở tầng database bằng câu lệnh SQL Join. 
Hãy lập bảng so sánh về: Hiệu năng, mức tiêu thụ RAM, độ phức tạp code, và khả năng mở rộng khi số lượng giao dịch lên tới 5 triệu giao dịch/ngày.
```

**Prompt 2 (Bước 2):**
```text
Tuyệt vời. Giả sử chúng ta chọn phương án 1 xử lý bằng Java. Hãy phân tích kịch bản What-if sau: "Chuyện gì xảy ra nếu múi giờ giao dịch của hệ thống Core Banking là (GMT+7) và đối tác Visa là (GMT+0), dẫn đến việc so sánh ngày tháng bị lệch (discrepancy) dù thực chất chúng cùng một thời điểm?" 
Hãy đề xuất cách giải quyết bằng Java 8 Date Time API (sử dụng ZonedDateTime) để chuẩn hóa thời gian của cả 2 nguồn về cùng một múi giờ UTC trước khi thực hiện logic đối soát.
```

**Prompt 3 (Bước 3):**
```text
Dựa trên các phân tích ở trên, bây giờ đóng vai trò Senior Developer, áp dụng cấu trúc CoT (suy nghĩ từng bước) để viết mã nguồn Java Spring Boot cho dịch vụ `ReconciliationService` với phương thức `reconcile(List<Transaction> coreTxns, List<Transaction> partnerTxns)`. 
Ràng buộc: 
1. Chuẩn hóa thời gian về UTC. 
2. Thực hiện đối soát khớp theo ID bằng cách dùng HashMap để tối ưu tìm kiếm `O(1)`. 
3. Nếu lệch số tiền hoặc trạng thái thì ném ngoại lệ/tạo bản ghi lỗi.
4. Ghi log chi tiết bằng Lombok `@Slf4j`.
```

## 3. Minh chứng thực tế (Log chat)

### Lượt 1: Phân tích kiến trúc
```text
Dưới đây là bảng phân tích so sánh 2 phương án đối soát giao dịch đối với quy mô 5 triệu bản ghi/ngày:

| Tiêu chí | Phương án 1: In-Memory (Java Collection) | Phương án 2: SQL Join (Database) |
|---|---|---|
| **Hiệu năng (Tốc độ)** | Cực nhanh nếu đủ RAM, do thao tác trực tiếp trên CPU bộ nhớ trong. | Phụ thuộc mạnh vào Index DB và sức mạnh I/O của đĩa cứng. |
| **Mức tiêu thụ RAM** | **Rất cao.** 5 triệu bản ghi Object Java có thể ngốn vài GB RAM Heap. Dễ gây lỗi `OutOfMemoryError`. | Thấp, DB sẽ xử lý paging. App Server ít tốn RAM. |
| **Khả năng mở rộng** | Kém ở chiều dọc (Vertical). Cần chia lô (Batch processing) để mở rộng. | Khá tốt, tận dụng được tính năng tuning của RDBMS hoặc Big Data (Hadoop/Spark). |
| **Độ phức tạp mã nguồn** | Phức tạp hơn nếu phải tự viết thuật toán hash/so sánh song song và quản lý luồng. | Đơn giản, chỉ viết 1-2 câu truy vấn SQL (Left Join / Full Outer Join) là tìm ra dòng lệch. |

**Khuyến nghị:** Với 5 triệu bản ghi, sử dụng **SQL Join** (hoặc bảng tạm DB) thường là giải pháp an toàn và chuẩn mực hơn. Nếu kiên quyết dùng Java (Phương án 1), ta bắt buộc phải áp dụng **Batch Processing** (đọc từng block 10,000 dòng) và dùng thuật toán Hash (chuyển 1 danh sách thành `HashMap` theo ID) để giới hạn tải cho RAM.
```

### Lượt 2: Xử lý lệch múi giờ với ZonedDateTime
```text
**Kịch bản What-if:**
Khi lệch múi giờ, Core Banking (GMT+7) lưu giao dịch lúc `14:00:00`, nhưng Visa (GMT+0) gửi về là `07:00:00`. Nếu hệ thống đối soát sử dụng `LocalDateTime` (không có khái niệm Timezone) hoặc dùng chuỗi String để so sánh bằng (`equals`), hai bản ghi này sẽ bị hệ thống đánh dấu là lệch lệch (Discrepancy) dù chúng diễn ra chính xác cùng một tích tắc.

**Giải pháp bằng Java 8 API:**
Phải đính kèm Timezone gốc vào dữ liệu ngay khi đọc, chuyển nó thành `ZonedDateTime`, sau đó chuẩn hóa toàn bộ về quy chuẩn UTC (`ZoneOffset.UTC`) trước khi so sánh.

**Ví dụ logic:**
```java
// Giả định chuỗi time của Core và Visa
String coreTimeStr = "2023-10-15T14:00:00"; // Đã ngầm định là GMT+7
String visaTimeStr = "2023-10-15T07:00:00"; // Thực chất là GMT+0

// Gắn timezone tương ứng cho dữ liệu thô
ZonedDateTime coreZone = LocalDateTime.parse(coreTimeStr)
        .atZone(ZoneId.of("Asia/Ho_Chi_Minh"));
ZonedDateTime visaZone = LocalDateTime.parse(visaTimeStr)
        .atZone(ZoneId.of("UTC"));

// Chuyển tất cả về UTC để đối chiếu
ZonedDateTime coreToUTC = coreZone.withZoneSameInstant(ZoneOffset.UTC);
ZonedDateTime visaToUTC = visaZone.withZoneSameInstant(ZoneOffset.UTC);

// So sánh: coreToUTC.isEqual(visaToUTC) sẽ trả về TRUE
```
```

### Lượt 3: Code Generation với CoT
```text
**Suy nghĩ từng bước (CoT):**
1. **Kiểm tra dữ liệu**: Đảm bảo cả hai list dữ liệu đầu vào không null.
2. **Khởi tạo lưu trữ đối soát**: Biến `partnerTxns` thành một `HashMap<String, Transaction>` với Key là `ID`. Điều này giúp giảm độ phức tạp tìm kiếm từ O(N^2) xuống O(N).
3. **Chuẩn hóa thời gian**: Viết hàm helper `normalizeToUTC` để đưa cả 2 transaction về UTC.
4. **Vòng lặp đối soát**: Duyệt qua danh sách Core:
   - Nếu ID không có trong Partner map -> Ghi lỗi "Giao dịch thiếu bên Partner".
   - Nếu có, tiến hành so sánh `amount`, `status`, và `timestamp` (sau chuẩn hóa).
   - Nếu có bất kỳ sai lệch nào, ghi log discrepancy. Xóa giao dịch khỏi Partner map.
5. **Dọn dẹp mồ côi**: Sau khi duyệt hết Core, những giao dịch còn sót lại trong Partner map chính là "Giao dịch thừa từ phía Partner".

**Mã nguồn Java Spring Boot:**
```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.time.ZoneId;
import java.time.ZoneOffset;
import java.time.ZonedDateTime;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

@Slf4j
@Service
public class ReconciliationService {

    public void reconcile(List<Transaction> coreTxns, List<Transaction> partnerTxns) {
        log.info("Bắt đầu đối soát. Core: {} dòng, Partner: {} dòng", coreTxns.size(), partnerTxns.size());

        // 1. Map hóa Partner list để tra cứu O(1)
        Map<String, Transaction> partnerMap = new HashMap<>();
        for (Transaction pt : partnerTxns) {
            partnerMap.put(pt.getId(), pt);
        }

        int discrepancies = 0;

        // 2. Duyệt qua Core list để đối soát
        for (Transaction coreTxn : coreTxns) {
            Transaction partnerTxn = partnerMap.get(coreTxn.getId());

            if (partnerTxn == null) {
                log.warn("LỆCH DỮ LIỆU: Core có giao dịch [{}] nhưng Partner không có.", coreTxn.getId());
                discrepancies++;
                continue;
            }

            // 3. Chuẩn hóa múi giờ về UTC
            ZonedDateTime coreUTC = normalizeToUTC(coreTxn.getTimestamp(), "Asia/Ho_Chi_Minh");
            ZonedDateTime partnerUTC = normalizeToUTC(partnerTxn.getTimestamp(), "UTC");

            // 4. So sánh các tiêu chí
            boolean isAmountMatch = Double.compare(coreTxn.getAmount(), partnerTxn.getAmount()) == 0;
            boolean isStatusMatch = coreTxn.getStatus().equals(partnerTxn.getStatus());
            boolean isTimeMatch = coreUTC.isEqual(partnerUTC);

            if (!isAmountMatch || !isStatusMatch || !isTimeMatch) {
                log.error("LỆCH THÔNG TIN - Giao dịch [{}]. Core: [{}, {}, {}], Partner: [{}, {}, {}]",
                        coreTxn.getId(), 
                        coreTxn.getAmount(), coreTxn.getStatus(), coreUTC,
                        partnerTxn.getAmount(), partnerTxn.getStatus(), partnerUTC);
                discrepancies++;
            }

            // Đối soát xong, gỡ khỏi map Partner
            partnerMap.remove(coreTxn.getId());
        }

        // 5. Các giao dịch còn dư bên Partner Map
        for (String orphanPartnerId : partnerMap.keySet()) {
            log.warn("LỆCH DỮ LIỆU: Partner có giao dịch [{}] nhưng Core không có.", orphanPartnerId);
            discrepancies++;
        }

        log.info("Hoàn tất đối soát. Tổng số lỗi lệch được phát hiện: {}", discrepancies);
    }

    private ZonedDateTime normalizeToUTC(ZonedDateTime originalTime, String sourceZone) {
        // Giả sử originalTime đang thiếu ZoneId thực, ta gán ZoneId chuẩn cho nó rồi ép về UTC
        return originalTime.withZoneSameLocal(ZoneId.of(sourceZone))
                           .withZoneSameInstant(ZoneOffset.UTC);
    }
}
```
```
