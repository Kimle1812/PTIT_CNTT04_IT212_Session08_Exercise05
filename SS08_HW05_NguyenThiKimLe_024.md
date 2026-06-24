## **Ý đồ thiết kế quy trình đối soát giao dịch**

Quy trình đối soát được thiết kế theo 3 bước:

1. So sánh phương án đối soát: phân tích trade-off giữa xử lý trong bộ nhớ bằng Java Collection và xử lý ở tầng database bằng SQL Join.  
2. Xử lý kịch bản lệch múi giờ: chuẩn hóa thời gian về UTC bằng Java 8 Date Time API (`ZonedDateTime`).  
3. Sinh mã nguồn dịch vụ đối soát: viết class `ReconciliationService` trong Spring Boot, áp dụng CoT (Chain-of-Thought) để suy luận từng bước, chuẩn hóa dữ liệu, so sánh, ghi log chi tiết**.**

## **Nội dung 3 Prompt**

### **Prompt Bước 1 – Options & Trade-offs**

Bạn hãy đóng vai trò là System Architect.

Nhiệm vụ: Đề xuất và so sánh 2 phương án đối soát giao dịch:

\- Phương án 1: Đối soát trực tiếp trong bộ nhớ bằng cách nạp toàn bộ 2 danh sách vào Java Collection.

\- Phương án 2: Đối soát ở tầng database bằng câu lệnh SQL Join.

Yêu cầu: Lập bảng so sánh về hiệu năng, mức tiêu thụ RAM và khả năng mở rộng khi số lượng giao dịch lên tới 5 triệu giao dịch/ngày.

### **Prompt Bước 2 – What-if Timezone**

### Bạn hãy đóng vai trò là chuyên gia Java.

Giả định: Múi giờ giao dịch của Core Banking (GMT+7) và đối tác Visa (GMT+0) bị lệch nhau dẫn đến việc so sánh ngày tháng bị sai lệch.

Nhiệm vụ: Đề xuất cách giải quyết bằng Java 8 Date Time API (ZonedDateTime) để chuẩn hóa thời gian về cùng một múi giờ UTC trước khi đối soát.

### Prompt Bước 3 – Code Generation with CoT

Mã

Bạn hãy đóng vai trò là Senior Developer.

Nhiệm vụ: Viết mã nguồn Java Spring Boot cho dịch vụ đối soát ReconciliationService với phương thức:

    reconcile(List\<Transaction\> coreTxns, List\<Transaction\> partnerTxns)

Ràng buộc:

\- Áp dụng cấu trúc CoT (suy nghĩ từng bước).

\- Chuẩn hóa thời gian về UTC bằng ZonedDateTime.

\- So sánh khớp theo transactionId.

\- Nếu lệch số tiền hoặc trạng thái thì ném ngoại lệ/tạo bản ghi lỗi.

\- Ghi log chi tiết bằng @Slf4j.

## **Minh chứng chạy thực tế (log chat AI)**

### **Bước 1 – So sánh 2 phương án**

**AI Output:**

| Tiêu chí | Phương án 1: Java Collection (In-memory) | Phương án 2: SQL Join (Database) |
| :---: | ----- | ----- |
| **Hiệu năng** | **Nhanh với dữ liệu nhỏ (\< 1 triệu)** | **Tối ưu với dữ liệu lớn (5 triệu+)** |
| **RAM tiêu thụ** | **Cao, dễ tràn bộ nhớ khi nạp toàn bộ** | **Thấp hơn, tận dụng cơ chế streaming DB** |
| **Khả năng mở rộng** | **Hạn chế, phụ thuộc cấu hình JVM** | **Cao, DB tối ưu query và index** |
| **Độ phức tạp triển khai** | **Đơn giản, dễ code** | **Phức tạp hơn, cần tối ưu SQL và index** |

**→** Kết luận: Với khối lượng 5 triệu giao dịch/ngày, SQL Join ở tầng database là phương án tối ưu hơn.

### **Bước 2 – Xử lý lệch múi giờ**

**AI Output:**

java

import java.time.ZonedDateTime;

import java.time.ZoneId;

public class TimezoneNormalizer {

    public static ZonedDateTime normalizeToUTC(ZonedDateTime inputTime) {

        return inputTime.withZoneSameInstant(ZoneId.of("UTC"));

    }

}

→ Giải pháp: Chuẩn hóa tất cả thời gian giao dịch về UTC trước khi so sánh, tránh sai lệch do múi giờ khác nhau.

### **Bước 3 – Mã nguồn ReconciliationService**

**AI Output:**

java

import lombok.extern.slf4j.Slf4j;

import org.springframework.stereotype.Service;

import java.time.ZoneId;

import java.time.ZonedDateTime;

import java.util.List;

@Slf4j

@Service

public class ReconciliationService {

    public void reconcile(List\<Transaction\> coreTxns, List\<Transaction\> partnerTxns) {

        // CoT Step 1: Chuẩn hóa thời gian về UTC

        coreTxns.forEach(tx \-\> tx.setTransactionDate(

                tx.getTransactionDate().withZoneSameInstant(ZoneId.of("UTC"))));

        partnerTxns.forEach(tx \-\> tx.setTransactionDate(

                tx.getTransactionDate().withZoneSameInstant(ZoneId.of("UTC"))));

        // CoT Step 2: So sánh theo transactionId

        for (Transaction core : coreTxns) {

            partnerTxns.stream()

                    .filter(p \-\> p.getId().equals(core.getId()))

                    .findFirst()

                    .ifPresentOrElse(partner \-\> {

                        // CoT Step 3: Kiểm tra số tiền và trạng thái

                        if (core.getAmount() \!= partner.getAmount() ||

                            \!core.getStatus().equals(partner.getStatus())) {

                            log.error("Discrepancy found for transaction {}: Core={}, Partner={}",

                                    core.getId(), core, partner);

                            throw new RuntimeException("Discrepancy detected for transaction " \+ core.getId());

                        } else {

                            log.info("Transaction {} reconciled successfully", core.getId());

                        }

                    }, () \-\> log.warn("Transaction {} not found in partner data", core.getId()));

        }

    }

}

