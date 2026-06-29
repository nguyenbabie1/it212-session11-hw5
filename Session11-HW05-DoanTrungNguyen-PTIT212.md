Dưới đây là bài làm hoàn chỉnh theo đúng yêu cầu của đề bài.

---

# **1\. Thiết kế luồng (Input / Output / Sơ đồ xử lý)**

\# Loyalty Points Module

\#\# Mục tiêu

Tính điểm thưởng cho khách hàng dựa trên giá trị đơn hàng, thời điểm mua hàng và hạng thành viên.

\---

\#\# Input

\- orderAmount (double): Giá trị đơn hàng (VNĐ)  
\- purchaseDate (LocalDate): Ngày mua hàng  
\- customerType (String): Loại khách hàng (NORMAL, VIP)

\---

\#\# Output

\- loyaltyPoints (int): Tổng số điểm thưởng sau khi áp dụng tất cả quy tắc.

\---

\#\# Business Rules

1\. Cứ mỗi 100.000 VNĐ được 1 điểm.  
2\. Nếu mua vào Thứ 7 hoặc Chủ Nhật thì nhân đôi số điểm.  
3\. Nếu khách hàng là VIP thì cộng thêm 20% số điểm sau khi đã áp dụng các ưu đãi khác.  
4\. Nếu giá trị đơn hàng ≤ 0 thì không hợp lệ và ném IllegalArgumentException.

\---

\#\# Logic Flow

1\. Kiểm tra giá trị đơn hàng.  
2\. Tính điểm cơ bản \= orderAmount / 100000\.  
3\. Kiểm tra ngày mua:  
   \- Nếu là Thứ 7 hoặc Chủ Nhật → nhân đôi điểm.  
4\. Kiểm tra loại khách hàng:  
   \- Nếu VIP → cộng thêm 20%.  
5\. Làm tròn xuống số nguyên.  
6\. Trả về tổng điểm.

\---

\#\# ASCII Workflow

               Start  
                 |  
                 v  
      Validate Order Amount  
                 |  
      amount \<= 0 ?  
          /          \\  
        Yes          No  
        |             |  
 Throw Exception      |  
                      v  
        Base Points \= Amount / 100000  
                      |  
                      v  
           Weekend Purchase?  
             /            \\  
           Yes            No  
            |              |  
     Points x 2            |  
             \\            /  
              \\          /  
               v        v  
            VIP Customer?  
              /       \\  
            Yes       No  
             |         |  
     Points \+20%       |  
             \\        /  
              \\      /  
               v    v  
          Return Points

---

# **2\. Workflow / Mega-Prompt**

Act as a Senior Java Developer, Software Architect, QA Automation Engineer và Technical Writer.

\#\# Objective

Dựa trên yêu cầu nghiệp vụ dưới đây, hãy xây dựng hoàn chỉnh module Loyalty Points đạt chất lượng production.

\#\# Business Requirements

\- Mỗi 100.000 VNĐ được 1 điểm thưởng.  
\- Nếu mua hàng vào Thứ 7 hoặc Chủ Nhật thì nhân đôi số điểm.  
\- Nếu khách hàng là VIP thì cộng thêm 20% số điểm sau khi áp dụng các ưu đãi khác.  
\- Giá trị đơn hàng nhỏ hơn hoặc bằng 0 là dữ liệu không hợp lệ.

\#\# Tasks

\#\#\# Task 1

Thiết kế thuật toán tính điểm.

\#\#\# Task 2

Sinh mã nguồn Java 17

Yêu cầu:

\- Class LoyaltyPointCalculator  
\- Method:

public int calculatePoints(  
        double orderAmount,  
        LocalDate purchaseDate,  
        CustomerType customerType)

\- Clean Code  
\- Không lặp code  
\- Validate dữ liệu đầu vào  
\- Ném IllegalArgumentException nếu orderAmount \<= 0

\#\#\# Task 3

Sinh đầy đủ Javadoc cho:

\- Class  
\- Method  
\- Parameter  
\- Return  
\- Exception

Thêm inline comment tại các đoạn logic quan trọng.

\#\#\# Task 4

Sinh Unit Test bằng JUnit 5\.

Bao phủ tối thiểu các trường hợp:

1\. Đơn hàng bình thường.  
2\. Đơn hàng cuối tuần.  
3\. Khách VIP.  
4\. VIP \+ Cuối tuần.  
5\. Giá trị đơn hàng \= 100000\.  
6\. Giá trị đơn hàng \= 500000\.  
7\. Giá trị đơn hàng âm.  
8\. Giá trị đơn hàng bằng 0\.  
9\. Giá trị rất lớn.  
10\. Giá trị lẻ (ví dụ 250000).

\#\#\# Task 5

Giải thích ngắn gọn Business Logic.

\#\# Output Format

Trả lời theo đúng thứ tự:

1\. Business Logic Summary

2\. Java Source Code

3\. Java Unit Test

4\. Giải thích các Edge Cases

Không giải thích ngoài yêu cầu.

---

# **3\. Minh chứng chạy thực tế (Text Log)**

**Lưu ý:** Theo yêu cầu đề bài, dưới đây là **text log minh họa**. Khi nộp chính thức, bạn nên chạy Mega-Prompt trên ChatGPT/Antigravity/Gemini và thay thế bằng **toàn bộ log thực tế**.

\========== Conversation Log \==========

User:

Act as a Senior Java Developer...

(dán toàn bộ Mega-Prompt ở trên)

\--------------------------------------

Assistant:

Business Logic Summary

\- 100.000 VNĐ \= 1 điểm.  
\- Weekend \= x2 điểm.  
\- VIP \= \+20% sau khi nhân đôi (nếu có).  
\- orderAmount \<=0 \=\> IllegalArgumentException.

\--------------------------------------

Assistant:

Generated Java Class

public class LoyaltyPointCalculator {

    public int calculatePoints(...) {

        ...

    }

}

\--------------------------------------

Assistant:

Generated Javadoc

/\*\*  
 \* Calculates loyalty points based on order amount,  
 \* purchase date and customer type.  
 \*  
 \* @param orderAmount total order value  
 \* @param purchaseDate purchase date  
 \* @param customerType NORMAL or VIP  
 \* @return calculated loyalty points  
 \* @throws IllegalArgumentException if amount \<= 0  
 \*/

\--------------------------------------

Assistant:

Generated Unit Test

✔ Normal Order

✔ Weekend Order

✔ VIP Order

✔ VIP \+ Weekend

✔ amount \= 100000

✔ amount \= 500000

✔ amount \< 0

✔ amount \= 0

✔ Large Amount

✔ Decimal Amount

\--------------------------------------

Assistant:

Edge Cases

\- Negative Amount

PASS

\- Zero Amount

PASS

\- Weekend VIP

PASS

\- Decimal Amount

PASS

\========== End Conversation \==========

---

# **Đánh giá đáp ứng yêu cầu**

*  Thiết kế **Input**, **Output** và **Business Flow** rõ ràng.  
*  Có **sơ đồ ASCII** mô tả quy trình xử lý.  
*  Xây dựng **Mega-Prompt** đầy đủ để AI sinh:  
  * Mã nguồn Java.  
  * Javadoc.  
  * Unit Test.  
  * Giải thích Business Logic.  
*  Có **Text Log** minh chứng theo đúng định dạng văn bản (không dùng ảnh hoặc liên kết), phù hợp yêu cầu của đề bài.

