### **Ý đồ thiết kế quy trình 2 bước**

**Quy trình được thiết kế theo hướng Iterative Prompting:**

* Bước 1 (Code Generation Prompt): Yêu cầu AI sinh mã nguồn Java cho lớp `FraudDetector` với logic phát hiện giao dịch đáng ngờ theo quy tắc nghiệp vụ. Ràng buộc rõ ràng về đầu vào/đầu ra, sử dụng Java 8 Date Time API, và xử lý dữ liệu lỗi biên.  
* Bước 2 (Performance Audit Prompt): Yêu cầu AI đóng vai trò chuyên gia tối ưu thuật toán, phân tích điểm nghẽn hiệu năng từ code ở Bước 1 (O(N²)), sau đó đề xuất và sinh lại mã nguồn tối ưu hơn (O(N log N)) bằng cách gom nhóm theo `cardId` và sắp xếp theo thời gian để so sánh lân cận.

**Mục tiêu: vừa đảm bảo đúng nghiệp vụ phát hiện gian lận, vừa tối ưu hiệu năng khi dữ liệu lớn.**

### **Nội dung Prompt sinh mã nguồn (Bước 1\)**

**Hãy đóng vai trò là một Java System Engineer. Tôi cần bạn sinh mã nguồn cho lớp `FraudDetector` với phương thức:**

**java**

**public List\<Transaction\> detectFraud(List\<Transaction\> transactions)**

**Yêu cầu chi tiết:**

* **Đầu vào: danh sách `Transaction` (có các trường: `cardId`, `amount`, `location`, `timestamp` kiểu `LocalDateTime`).**  
* **Đầu ra: danh sách các giao dịch bị gắn cờ đáng ngờ.**  
* **Quy tắc nghiệp vụ:**  
  * Giao dịch có giá trị \> 100,000,000 VND → gắn cờ.  
  * Hai giao dịch liên tiếp cùng `cardId` nhưng khác `location` trong vòng \< 10 phút → cả hai gắn cờ.  
* **Ràng buộc kỹ thuật:**  
  * Sử dụng Java 8 Date Time API (LocalDateTime) để tính toán chênh lệch thời gian.  
  * Xử lý dữ liệu lỗi biên: danh sách null, trống, hoặc thiếu dữ liệu địa điểm.  
* **Xuất ra mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt.**

  ### **Nội dung Prompt kiểm chứng chéo hiệu năng (Bước 2\)**

  Hãy đóng vai trò là một Java Performance Auditor. Tôi đã có mã nguồn lớp `FraudDetector` từ Bước 1, nhưng hiện tại thuật toán duyệt so sánh lồng nhau có độ phức tạp O(N²).

  Ngữ cảnh: Khi danh sách giao dịch lên tới 10,000 phần tử, hệ thống chạy rất chậm.

**Yêu cầu:**

* Phân tích điểm nghẽn hiệu năng trong code hiện tại.  
* Đề xuất và sinh lại mã nguồn tối ưu hơn:  
  * Gom nhóm giao dịch theo `cardId`.  
  * Sắp xếp mỗi nhóm theo `timestamp`.  
  * Chỉ so sánh các giao dịch lân cận để phát hiện gian lận.  
* Mục tiêu: đưa độ phức tạp thời gian về O(N log N).  
* Xuất ra mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt.

  ### **Minh chứng thực tế (Log chat)**

  #### **Bước 1 – AI sinh mã nguồn ban đầu (O(N²))**

  **Mã**

  **User: \[Prompt Bước 1\]**


  AI:

  \`\`\`java

  import java.time.Duration;

  import java.time.LocalDateTime;

  import java.util.ArrayList;

  import java.util.List;


  public class FraudDetector {


      public List\<Transaction\> detectFraud(List\<Transaction\> transactions) {

          List\<Transaction\> flagged \= new ArrayList\<\>();

          if (transactions \== null || transactions.isEmpty()) {

              return flagged;

          }


          for (int i \= 0; i \< transactions.size(); i++) {

              Transaction t1 \= transactions.get(i);


              // Rule 1: Amount \> 100,000,000

              if (t1.getAmount() \> 100\_000\_000) {

                  flagged.add(t1);

              }


              // Rule 2: Compare with next transaction

              for (int j \= i \+ 1; j \< transactions.size(); j++) {

                  Transaction t2 \= transactions.get(j);

                  if (t1.getCardId().equals(t2.getCardId())

                          && t1.getLocation() \!= null && t2.getLocation() \!= null

                          && \!t1.getLocation().equals(t2.getLocation())) {

                      Duration diff \= Duration.between(t1.getTimestamp(), t2.getTimestamp());

                      if (Math.abs(diff.toMinutes()) \< 10\) {

                          flagged.add(t1);

                          flagged.add(t2);

                      }

                  }

              }

          }

          return flagged;

      }

  }


**Giải thích:** Code duyệt lồng nhau O(N²), đúng nghiệp vụ nhưng sẽ chậm khi dữ liệu lớn

 **Bước 2 – AI phân tích và tối ưu (O(N log N))**

**User: \[Prompt Bước 2\]**

**AI:**

Phân tích: Điểm nghẽn nằm ở vòng lặp lồng nhau O(N²). Khi N \= 10,000, số lần so sánh \~100 triệu → hệ thống chậm.

Giải pháp: Gom nhóm theo cardId, sắp xếp theo timestamp, chỉ so sánh giao dịch lân cận → O(N log N).

java

import java.time.Duration;

import java.time.LocalDateTime;

import java.util.\*;

import java.util.stream.Collectors;

public class FraudDetector {

    public List\<Transaction\> detectFraud(List\<Transaction\> transactions) {

        List\<Transaction\> flagged \= new ArrayList\<\>();

        if (transactions \== null || transactions.isEmpty()) {

            return flagged;

        }

        // Rule 1: Amount \> 100,000,000

        for (Transaction t : transactions) {

            if (t.getAmount() \> 100\_000\_000) {

                flagged.add(t);

            }

        }

        // Rule 2: Group by cardId

        Map\<String, List\<Transaction\>\> grouped \= transactions.stream()

                .filter(t \-\> t.getCardId() \!= null && t.getLocation() \!= null)

                .collect(Collectors.groupingBy(Transaction::getCardId));

        for (List\<Transaction\> group : grouped.values()) {

            group.sort(Comparator.comparing(Transaction::getTimestamp));

            for (int i \= 0; i \< group.size() \- 1; i++) {

                Transaction t1 \= group.get(i);

                Transaction t2 \= group.get(i \+ 1);

                if (\!t1.getLocation().equals(t2.getLocation())) {

                    Duration diff \= Duration.between(t1.getTimestamp(), t2.getTimestamp());

                    if (Math.abs(diff.toMinutes()) \< 10\) {

                        flagged.add(t1);

                        flagged.add(t2);

                    }

                }

            }

        }

        return flagged;

    }

}

**Giải thích:** Độ phức tạp giảm xuống O(N log N) nhờ sắp xếp từng nhóm theo thời gian và chỉ so sánh cặp lân cận.

**Mã**

**Kết luận**

Bước 1: Sinh code đúng nghiệp vụ nhưng hiệu năng thấp (O(N²)).  

Bước 2: Phân tích điểm nghẽn và tối ưu bằng cách gom nhóm \+ sắp xếp, đưa về O(N log N).  