# [Bài tập 3 - Giỏi] Tư duy thiết kế theo Domain (DDD)

## 1. Bối cảnh & Triết lý cốt lõi
Khi một dự án phần mềm ngày càng phình to theo thời gian, ranh giới giữa các nghiệp vụ bị xóa nhòa, các class gọi chéo lẫn nhau tạo thành một **"đống bùn lầy" (*Big Ball of Mud*)**. Lúc này, mọi thay đổi nhỏ đều gây ra rủi ro sập hệ thống diện rộng.

**Domain-Driven Design (DDD)** — được giới thiệu bởi Eric Evans — ra đời không phải để khoe mẽ các kỹ thuật lập trình phức tạp, mà xuất phát từ triết lý:
> **"Độ phức tạp thực sự của phần mềm không nằm ở công nghệ, mà nằm ở chính nghiệp vụ cốt lõi (Core Domain) của doanh nghiệp."**

DDD đặt **Domain (Miền nghiệp vụ)** và **Core Logic (Logic cốt lõi)** làm trung tâm của mọi thiết kế phần mềm.

---

## 2. Phân tích Ưu điểm của Domain-Driven Design (DDD)

1. **Xây dựng Ngôn ngữ chung (*Ubiquitous Language*):**
   - Trong thực tế, chuyên gia nghiệp vụ (BA, PO, Chủ doanh nghiệp) nói một kiểu, còn lập trình viên đặt tên bảng/class một kiểu khác dẫn đến hiểu lầm triền miên.
   - DDD yêu cầu cả team kỹ thuật và nghiệp vụ thống nhất **một bộ từ vựng duy nhất**. Thuật ngữ nghiệp vụ xuất hiện chính xác trong tài liệu, cuộc họp và trực tiếp trong tên Class, Method, Biến của mã nguồn (ví dụ: dùng đúng `HoanTienThanhToan` hay `RefundOrder` thay vì `updateStatus(3)`).
2. **Sự gắn kết chặt chẽ giữa Nghiệp vụ và Code (Rich Domain Model):**
   - Tránh được tình trạng *Anemic Domain Model* (Entity chỉ toàn Getter/Setter vô hồn, còn Service thì phình to hàng nghìn dòng code).
   - Logic nghiệp vụ nằm ngay trong các thực thể nghiệp vụ (Entity, Value Object, Aggregate), giúp code phản ánh trung thực quy trình vận hành thực tế của doanh nghiệp.
3. **Phân định ranh giới rõ ràng qua *Bounded Context*:**
   - Giải quyết triệt để căn bệnh *Big Ball of Mud*. Ví dụ: Từ "Sản phẩm" (Product) ở bộ phận **Kho** có nghĩa là trọng lượng, kích thước, vị trí kệ; nhưng ở bộ phận **Bán hàng** lại là giá bán, mô tả, khuyến mãi.
   - DDD tách thành 2 *Bounded Context* độc lập (Inventory Context & Sales Context), tránh việc một class `Product` khổng lồ phải gánh 100 thuộc tính của cả công ty.
4. **Tập trung nguồn lực vào *Core Domain* (Lợi thế cạnh tranh):**
   - DDD phân loại miền nghiệp vụ thành *Core Domain* (cốt lõi tạo ra tiền), *Supporting Subdomain* (hỗ trợ) và *Generic Subdomain* (chung chung như gửi email, đăng nhập).
   - Nhờ đó, team dồn toàn bộ kỹ sư giỏi nhất và công sức thiết kế tốt nhất vào *Core Domain*, thay vì lãng phí thời gian tối ưu quá mức cho các phần phụ.
5. **Tạo tiền đề tự nhiên để chuyển sang Microservices:**
   - Mỗi *Bounded Context* trong DDD chính là ứng cử viên hoàn hảo để trở thành một **Microservice độc lập** với ranh giới dữ liệu rõ ràng.

---

## 3. Phân tích Nhược điểm & Khó khăn khi áp dụng DDD

1. **Đường cong học tập rất cao (Steep Learning Curve):**
   - DDD chứa nhiều khái niệm trừu tượng đòi hỏi kinh nghiệm thực chiến vững vàng mới áp dụng đúng: *Strategic Design* (Bounded Context, Context Map, Subdomain) và *Tactical Design* (Entity, Value Object, Aggregate Root, Domain Event, Repository, Domain Service).
   - Nếu hiểu sai (ví dụ thiết kế Aggregate quá lớn hoặc quá nhỏ), code còn phức tạp và chậm chạp hơn bình thường.
2. **Tốn nhiều thời gian hội thảo nghiệp vụ (*Event Storming / Knowledge Crunching*):**
   - DDD không thể làm một mình trong phòng kín. Lập trình viên bắt buộc phải ngồi lại trao đổi liên tục với các chuyên gia nghiệp vụ (*Domain Experts*). Nếu chuyên gia nghiệp vụ bận rộn hoặc không hợp tác, dự án DDD sẽ thất bại ngay từ đầu.
3. **Lãng phí và cồng kềnh với các bài toán đơn giản (Over-engineering):**
   - Với các hệ thống chỉ thiên về nhập/xuất dữ liệu đơn giản (*CRUD-based*), quản trị nội dung (CMS) hoặc ứng dụng nhỏ ít logic phức tạp, việc áp dụng đầy đủ các tầng của DDD sẽ sinh ra rất nhiều boilerplate code (DTO, Mapper, Domain Model, Aggregate...) làm chậm tiến độ không cần thiết.
4. **Đòi hỏi đội ngũ có trình độ đồng đều:**
   - Nếu chỉ có Team Leader hiểu DDD nhưng các thành viên Junior/Middle không nắm được tư duy hướng đối tượng và mô hình hóa nghiệp vụ, code rất dễ bị "lai tạp" quay lại lối mòn cũ.

---

## 4. Đánh giá tính khả thi & Khuyến nghị khi áp dụng vào dự án hiện tại

| Tình huống dự án | Có nên áp dụng DDD? | Cách tiếp cận khuyến nghị |
|:---|:---:|:---|
| **Nghiệp vụ phức tạp** (Tài chính, Ngân hàng, Bảo hiểm, Logistics, Sàn TMĐT lớn) | **RẤT NÊN** | Áp dụng đầy đủ cả *Strategic DDD* (chia Bounded Context) và *Tactical DDD* cho Core Domain. |
| **Dự án phình to thành *Big Ball of Mud*** | **NÊN (Có lộ trình)** | **Không đập bỏ hết cùng lúc.** Áp dụng *Strategic DDD* trước: vẽ lại *Context Map*, thống nhất *Ubiquitous Language* và tách dần các *Bounded Context* tách biệt (Modular Monolith) trước khi tối ưu code bên trong. |
| **Ứng dụng CRUD đơn giản, MVP nhỏ** | **KHÔNG NÊN** | Chỉ cần mượn tư duy đặt tên theo nghiệp vụ (*Ubiquitous Language*) và kiến trúc phân lớp gọn nhẹ. |

---

## 5. Kết luận
Giá trị lớn nhất của DDD không nằm ở việc viết code trông "nguy hiểm" với nhiều design pattern, mà ở việc **biến mã nguồn thành tấm gương phản chiếu chính xác quy trình kinh doanh cốt lõi của doanh nghiệp**. Hiểu đúng *Core Logic* và phân rã đúng *Bounded Context* chính là chìa khóa giúp hệ thống thoát khỏi "đống bùn lầy" một cách bền vững.
