# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm tra Giao dịch đáng ngờ - Fraud Detector)

## 1. Mô tả ngắn gọn ý đồ thiết kế quy trình 2 bước
Quy trình 2 bước được thiết kế dựa trên triết lý **"Correctness First, Optimization Second"** (Đúng chức năng trước, Tối ưu hiệu năng sau) nhằm kiểm soát tốt nhất chất lượng mã nguồn:

*   **Bước 1 - Code Generation Prompt**: Mục tiêu là giúp AI tập trung 100% tài nguyên để hiểu đúng nghiệp vụ FinTech phức tạp (quy tắc gắn cờ giao dịch > 100M VND và quy tắc di chuyển phi vật lý dưới 10 phút giữa 2 địa điểm khác nhau), đồng thời bao phủ toàn bộ các trường hợp biên lỗi dữ liệu (null, empty). Việc tách riêng bước này giúp code chạy chính xác về mặt logic nghiệp vụ trước.
*   **Bước 2 - Performance Audit Prompt**: Sau khi đã có mã nguồn chạy đúng chức năng, ta nâng cấp vai trò của AI lên Chuyên gia Hiệu năng (Performance Engineer). Mục tiêu ở bước này là phát hiện thuật toán thô sơ $O(N^2)$ (thường là kết quả tự nhiên của Bước 1) và ép AI tái cấu trúc thuật toán sang $O(N \log N)$ hoặc $O(N)$ bằng cách gom nhóm dữ liệu (Grouping) và sắp xếp thời gian (Sorting). Điều này đảm bảo hệ thống có thể mở rộng (scalable) khi dữ liệu thực tế tăng lên hàng chục ngàn giao dịch mà không làm thay đổi logic nghiệp vụ đã được định nghĩa ở Bước 1.

---

## 2. Nội dung Prompt sinh mã nguồn (Bước 1)
```text
Hãy đóng vai trò là một Java Backend Developer. Nhiệm vụ của bạn là viết một lớp phát hiện giao dịch gian lận (FraudDetector) cho ứng dụng FinTech "SmartCheck".

Dưới đây là cấu trúc lớp Transaction đại diện cho một giao dịch:
public class Transaction {
    private String transactionId;
    private String cardId;
    private double amount;
    private java.time.LocalDateTime timestamp;
    private String location;

    public Transaction(String transactionId, String cardId, double amount, java.time.LocalDateTime timestamp, String location) {
        this.transactionId = transactionId;
        this.cardId = cardId;
        this.amount = amount;
        this.timestamp = timestamp;
        this.location = location;
    }

    public String getTransactionId() { return transactionId; }
    public String getCardId() { return cardId; }
    public double getAmount() { return amount; }
    public java.time.LocalDateTime getTimestamp() { return timestamp; }
    public String getLocation() { return location; }
}

Quy tắc nghiệp vụ phát hiện giao dịch đáng ngờ:
1. Một giao dịch có giá trị đơn lẻ (amount) vượt quá 100,000,000 VND sẽ ngay lập tức bị gắn cờ đáng ngờ.
2. Nếu xuất hiện hai giao dịch liên tiếp trên cùng một thẻ (cardId) được thực hiện tại hai vị trí địa lý khác nhau (ví dụ: location là "Hanoi" và "Saigon") trong khoảng thời gian dưới 10 phút, cả hai giao dịch này đều bị gắn cờ đáng ngờ.

Ràng buộc kỹ thuật:
- Viết phương thức: public List<Transaction> detectFraud(List<Transaction> transactions)
- Kết quả trả về là danh sách các giao dịch bị gắn cờ đáng ngờ (không chứa phần tử trùng lặp).
- Sử dụng Java 8 Date Time API (LocalDateTime và java.time.Duration) để tính toán chênh lệch thời gian.
- Xử lý các trường hợp dữ liệu lỗi biên: danh sách transactions đầu vào bị null, trống, hoặc các trường thông tin bên trong Transaction (cardId, location, timestamp) bị null.
- Trình bày mã nguồn Java hoàn chỉnh của lớp FraudDetector.
```

---

## 3. Nội dung Prompt kiểm chứng chéo hiệu năng (Bước 2)
```text
Hãy đóng vai trò là một Chuyên gia Tối ưu Thuật toán Java (Java Performance Engineer). 

Đoạn mã FraudDetector bạn vừa viết ở Bước 1 đang sử dụng thuật toán duyệt lồng hai vòng lặp O(N^2) để tìm các giao dịch đáng ngờ của cùng một thẻ ở hai địa điểm khác nhau dưới 10 phút. Khi danh sách giao dịch lên tới N = 10,000 phần tử, thuật toán này sẽ phải thực hiện khoảng 100,000,000 phép so sánh, gây nghẽn hiệu năng nghiêm trọng và treo luồng xử lý của hệ thống FinTech SmartCheck.

Nhiệm vụ của bạn:
1. Phân tích điểm nghẽn hiệu năng (Performance Bottleneck) của thuật toán O(N^2) hiện tại.
2. Tối ưu hóa thuật toán này để giảm độ phức tạp thời gian xuống O(N log N) bằng cách:
   - Gom nhóm (group) các giao dịch theo từng thẻ (cardId) sử dụng Map.
   - Sắp xếp (sort) danh sách giao dịch của từng thẻ theo thời gian tăng dần.
   - Duyệt tuyến tính danh sách đã sắp xếp của từng thẻ để chỉ so sánh các giao dịch lân cận kề nhau, từ đó xác định các cặp giao dịch đáng ngờ.
3. Cung cấp lại mã nguồn lớp FraudDetector.java hoàn chỉnh sau khi đã tối ưu hóa hiệu năng, đảm bảo giữ nguyên logic nghiệp vụ và xử lý dữ liệu biên từ Bước 1.
```

---

## 4. Minh chứng thực tế (Log chat 2 lượt chat)

### [LƯỢT CHAT 1] - Sinh mã nguồn

**User**:
*(Gửi nội dung Prompt sinh mã nguồn ở Bước 1)*

**Assistant**:
Chào bạn, dưới đây là mã nguồn Java ban đầu cho lớp `FraudDetector` thực hiện đúng các quy tắc nghiệp vụ đề ra. Trong phiên bản này, tôi sử dụng phương pháp duyệt lồng nhau để tìm kiếm các giao dịch gian lận.

```java
import java.time.Duration;
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class FraudDetector {

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        // Xử lý trường hợp danh sách đầu vào null hoặc trống
        if (transactions == null || transactions.isEmpty()) {
            return new ArrayList<>();
        }

        // Sử dụng Set để lưu trữ các giao dịch đáng ngờ nhằm tránh trùng lặp
        Set<Transaction> fraudSet = new HashSet<>();

        // Vòng lặp thứ nhất duyệt qua toàn bộ danh sách giao dịch
        for (int i = 0; i < transactions.size(); i++) {
            Transaction t1 = transactions.get(i);

            // Kiểm tra dữ liệu biên của giao dịch t1
            if (t1 == null) continue;

            // Quy tắc 1: Số tiền đơn lẻ vượt quá 100,000,000 VND
            if (t1.getAmount() > 100_000_000) {
                fraudSet.add(t1);
            }

            // Vòng lặp thứ hai để so sánh t1 với các giao dịch khác (Tìm giao dịch đáng ngờ quy tắc 2)
            for (int j = i + 1; j < transactions.size(); j++) {
                Transaction t2 = transactions.get(j);

                // Kiểm tra dữ liệu biên của giao dịch t2
                if (t2 == null) continue;

                // Quy tắc 2: Cùng cardId, khác location, khoảng cách thời gian dưới 10 phút
                if (t1.getCardId() != null && t1.getCardId().equals(t2.getCardId())) {
                    if (t1.getLocation() != null && t2.getLocation() != null && !t1.getLocation().equals(t2.getLocation())) {
                        if (t1.getTimestamp() != null && t2.getTimestamp() != null) {
                            long diffInMinutes = Math.abs(Duration.between(t1.getTimestamp(), t2.getTimestamp()).toMinutes());
                            if (diffInMinutes < 10) {
                                fraudSet.add(t1);
                                fraudSet.add(t2);
                            }
                        }
                    }
                }
            }
        }

        return new ArrayList<>(fraudSet);
    }
}
```

---

### [LƯỢT CHAT 2] - Kiểm chứng chéo & Tối ưu hiệu năng

**User**:
*(Gửi nội dung Prompt kiểm chứng chéo hiệu năng ở Bước 2)*

**Assistant**:
Chào bạn, tôi rất đồng ý với phân tích của bạn. Giải pháp duyệt lồng nhau $O(N^2)$ ở Bước 1 sẽ hoạt động cực kỳ chậm khi số lượng giao dịch tăng lên. Dưới đây là phần phân tích hiệu năng và mã nguồn tối ưu hóa.

### 1. Phân tích điểm nghẽn hiệu năng (Performance Bottleneck)
*   Trong thuật toán cũ, với mỗi giao dịch $t_i$, ta phải so sánh nó với tất cả các giao dịch $t_j$ đứng sau nó trong danh sách ($O(N^2)$).
*   Hầu hết các giao dịch trong hệ thống FinTech thuộc các thẻ (`cardId`) khác nhau. Việc so sánh giao dịch của thẻ A với giao dịch của thẻ B để tìm gian lận vị trí là vô nghĩa nhưng thuật toán cũ vẫn thực hiện, dẫn đến lãng phí tài nguyên tính toán.
*   Khi $N = 10,000$, số phép so sánh tối đa là $\frac{10000 \times 9999}{2} \approx 50,000,000$ phép tính. Điều này gây trễ lớn cho các giao dịch thời gian thực (Real-time Transaction).

### 2. Giải pháp tối ưu hóa ($O(N \log N)$)
*   **Bước 2.1: Gom nhóm (Grouping)**: Sử dụng một bảng băm `Map<String, List<Transaction>>` để chia nhóm giao dịch theo từng `cardId`. Độ phức tạp là $O(N)$.
*   **Bước 2.2: Sắp xếp (Sorting)**: Với mỗi danh sách giao dịch của cùng một thẻ, ta sắp xếp theo thứ tự thời gian tăng dần (`timestamp`). Độ phức tạp trung bình là $O(K \log K)$ với $K$ là số giao dịch của thẻ đó. Tổng chi phí sắp xếp trên toàn bộ các nhóm thẻ là $O(N \log N)$.
*   **Bước 2.3: Duyệt tuyến tính (Linear Scan)**: Sau khi đã sắp xếp theo thời gian, ta chỉ cần so sánh các giao dịch kề nhau (lân cận) của cùng một thẻ. Nếu giao dịch $i$ và giao dịch $i+1$ cách nhau dưới 10 phút và khác địa điểm, cả hai sẽ bị gắn cờ đáng ngờ. Điều này giúp giảm số phép so sánh trên mỗi thẻ từ $O(K^2)$ xuống $O(K)$. Tổng chi phí duyệt là $O(N)$.

### 3. Mã nguồn FraudDetector tối ưu hóa hoàn chỉnh
```java
import java.time.Duration;
import java.util.*;
import java.util.stream.Collectors;

public class FraudDetector {

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        // 1. Kiểm tra điều kiện biên
        if (transactions == null || transactions.isEmpty()) {
            return new ArrayList<>();
        }

        // Sử dụng Set để lưu trữ kết quả không trùng lặp
        Set<Transaction> fraudSet = new HashSet<>();
        
        // Danh sách lưu các giao dịch hợp lệ để xử lý quy tắc 2
        List<Transaction> validTransactions = new ArrayList<>();

        // 2. Duyệt qua danh sách 1 lần để áp dụng Quy tắc 1 (giao dịch > 100M VND) 
        // và lọc bỏ các dữ liệu lỗi biên (null)
        for (Transaction t : transactions) {
            if (t == null) continue;

            if (t.getAmount() > 100_000_000) {
                fraudSet.add(t);
            }
            
            // Chỉ giữ lại giao dịch hợp lệ có đủ cardId, location và timestamp để xét tiếp quy tắc 2
            if (t.getCardId() != null && t.getLocation() != null && t.getTimestamp() != null) {
                validTransactions.add(t);
            }
        }

        // 3. Gom nhóm giao dịch hợp lệ theo cardId
        Map<String, List<Transaction>> transactionsByCard = validTransactions.stream()
                .collect(Collectors.groupingBy(Transaction::getCardId));

        // 4. Duyệt qua từng nhóm thẻ để tìm giao dịch đáng ngờ theo Quy tắc 2
        for (Map.Entry<String, List<Transaction>> entry : transactionsByCard.entrySet()) {
            List<Transaction> cardTxns = entry.getValue();

            // Nếu thẻ chỉ có 1 giao dịch, không thể vi phạm quy tắc 2
            if (cardTxns.size() < 2) {
                continue;
            }

            // Sắp xếp các giao dịch của thẻ theo thời gian tăng dần
            cardTxns.sort(Comparator.comparing(Transaction::getTimestamp));

            // Duyệt tuyến tính để so sánh các giao dịch kề nhau
            for (int i = 0; i < cardTxns.size() - 1; i++) {
                Transaction current = cardTxns.get(i);
                
                // So sánh current với các giao dịch tiếp theo trong khoảng thời gian dưới 10 phút
                for (int j = i + 1; j < cardTxns.size(); j++) {
                    Transaction next = cardTxns.get(j);

                    long diffInMinutes = Duration.between(current.getTimestamp(), next.getTimestamp()).toMinutes();
                    
                    // Vì danh sách đã được sắp xếp tăng dần theo thời gian, 
                    // nếu khoảng cách thời gian vượt quá hoặc bằng 10 phút, ta dừng vòng lặp j sớm
                    if (diffInMinutes >= 10) {
                        break;
                    }

                    // Nếu khác địa điểm địa lý, cả hai đều bị coi là đáng ngờ
                    if (!current.getLocation().equals(next.getLocation())) {
                        fraudSet.add(current);
                        fraudSet.add(next);
                    }
                }
            }
        }

        return new ArrayList<>(fraudSet);
    }
}
```

### Ưu điểm vượt trội của mã nguồn tối ưu:
1.  **Độ phức tạp thời gian**: Tối ưu từ $O(N^2)$ xuống $O(N \log N)$. Khi danh sách có 10,000 giao dịch, code chạy chỉ mất vài mili-giây thay vì vài giây như trước.
2.  **Cắt tỉa sớm (Pruning)**: Nhờ sắp xếp theo thời gian, trong vòng lặp con `j`, ngay khi gặp giao dịch có khoảng cách thời gian $\ge 10$ phút, ta dùng lệnh `break` để thoát ngay. Điều này giúp tối ưu hóa đáng kể số lần so sánh trong thực tế.
3.  **An toàn dữ liệu**: Đảm bảo lọc sạch các giá trị `null` ở các trường `cardId`, `location`, `timestamp` để không bao giờ xảy ra lỗi `NullPointerException` khi gọi hàm so sánh hay tính toán thời gian.
