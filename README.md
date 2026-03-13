# Shelby Protocol Overview

Shelby là hệ thống lưu trữ blob phi tập trung hiệu suất cao (high-performance decentralized blob storage system) được thiết kế đặc biệt cho các tải công việc yêu cầu đọc dữ liệu lớn (read-heavy workloads).

## 🚀 Tầm nhìn & Mục tiêu

Các tải công việc hiện đại như phát trực tuyến video (video streaming), huấn luyện và suy luận AI (AI training and inference), cùng phân tích dữ liệu quy mô lớn đòi hỏi:
- Hệ thống lưu trữ mạnh mẽ.
- Dung lượng lưu trữ khổng lồ.
- Băng thông đọc cực cao với mức giá hợp lý.
- Quyền kiểm soát dữ liệu hoàn toàn (maintaining control over their data).

Để mang đến những tính năng này cho người dùng, Shelby sử dụng thiết kế bao gồm:

1. **Mô hình khuyến khích tập trung vào người dùng và chi phí đọc (Paid reads and user-focused incentive model)**
   - Việc trả phí cho lượt đọc đảm bảo rằng các nhà cung cấp dịch vụ lưu trữ (Storage Providers) luôn duy trì chất lượng dịch vụ ở mức tốt nhất.
   
2. **Sử dụng Blockchain Aptos làm lớp điều phối và thanh toán**
   - Aptos cung cấp nền tảng hiệu suất cao, đáng tin cậy để quản lý trạng thái hệ thống, logic kinh tế và thực thi tính đồng thuận BFT (Byzantine Fault Tolerance).

3. **Băng thông riêng chuyên biệt (Dedicated private bandwidth)**
   - Vì mạng internet công cộng có hiệu năng giới hạn và không nhất quán, Shelby sử dụng mạng cáp quang chuyên dụng (dedicated fiber network) để đảm bảo hiệu suất cao ổn định.

4. **Hệ thống kiểm toán đột phá mới (Novel auditing system)**
   - Đảm bảo tính toàn vẹn của dữ liệu và trao phần thưởng cho sự tham gia trung thực vào mạng lưới.

5. **Mã hóa xóa lỗi hiệu quả (Efficient erasure coding)**
   - Tối thiểu hóa băng thông khôi phục, giúp giảm chi phí trong khi vẫn đảm bảo dữ liệu được lưu trữ an toàn.

6. **Được xây dựng bởi các đội ngũ giàu kinh nghiệm**
   - Sự kết hợp hoàn hảo giữa Jump Trading Group và đội ngũ Aptos, cả hai đều có bề dày kinh nghiệm trong việc xây dựng hệ thống lưu trữ hiệu năng cao và hệ thống phân tán toàn cầu.

---

## 🏗️ Các Thành Phần Chính (Key Components)

Hệ thống Shelby chia thành các thành phần chính yếu sau:

1. **Aptos Smart Contract**
   - Quản lý trạng thái hệ thống.
   - Xử lý các nghiệp vụ yêu cầu tính đúng đắn như kiểm toán tính chính xác của dữ liệu.
   
2. **Storage Provider (SP) servers**
   - Các máy chủ lưu trữ chuyên dụng dùng để lưu các phân đoạn (chunks) dữ liệu của người dùng.
   
3. **Shelby RPC servers**
   - Người dùng cuối sử dụng RPC server để thực hiện lệnh đọc/ghi blobs lên mạng lưới.

Người dùng chủ yếu sẽ tương tác với các RPC server này thông qua:
- [Typescript SDK](https://docs.shelby.xyz/sdks/typescript)
- Công cụ [CLI](https://docs.shelby.xyz/tools/cli)
- Các ứng dụng web của Shelby, ví dụ [Bảng khám phá Testnet - Block Explorer](https://explorer.shelby.xyz/testnet).

---

## 🤔 Tại sao lại là Aptos?

Shelby chọn Blockchain **Aptos** làm lớp thanh toán và điều phối bởi các lý do sau:
- **Thông lượng giao dịch cao** (High transaction throughput).
- **Thời gian hoàn tất giao dịch thấp** (Low finality times).
- **Mô hình thực thi tối ưu tài nguyên** (Resource-efficient execution model).

Điều này giúp Aptos trở thành nền tảng lý tưởng nhất để quản lý các tính toán kinh tế của Shelby (cam kết lưu trữ, kết quả kiểm toán, kênh thanh toán) mà không làm suy giảm khả năng mở rộng. Ngoài ra, tinh thần và DNA từ các nền tảng quy mô toàn cầu của Meta do đội ngũ Aptos mang lại là sự kết hợp hoàn hảo cho tầm nhìn của dự án Shelby.

---

## 🤔 Tại sao lại là Jump Crypto?

Ngăn xếp phần mềm (software stack) của Shelby không phải được xây dựng lại từ con số 0. Nó được thiết lập dựa trên các nguyên tắc kỹ thuật tinh luyện qua nhiều năm kinh nghiệm:
- Xây dựng hệ thống lưu trữ và tính toán hạ tầng phục vụ nghiên cứu định lượng (quantitative research) cực mạnh của **Jump Trading Group**.
- Chuyên môn đỉnh cao trong xử lý I/O hiệu năng cao.
- Xử lý tương tranh (concurrency) nhạy bén và tối ưu hóa mã nguồn cấp độ thấp (low-level code optimizations).

Những kỹ năng xuất sắc này mang lại sức mạnh cho Shelby, giúp hệ thống không chỉ dễ dàng mở rộng mạng lưới mà còn có độ phản hồi tuyệt vời (highly scalable and responsive).

---
> 🔗 Xem thêm thông tin tại: [Tài liệu chính thức của Shelby](https://docs.shelby.xyz/protocol)
