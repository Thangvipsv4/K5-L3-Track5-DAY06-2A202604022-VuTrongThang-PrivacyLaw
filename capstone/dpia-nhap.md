# Capstone · Bản nháp DPIA ghi âm cuộc gọi khiếu nại · Bài cá nhân

## 1 · Mô tả

CaseCo kiểm soát việc ghi âm cuộc gọi của khách để xử lý khiếu nại. Hệ thống ghi âm do CaseCo vận hành tại Việt Nam. Nhà cung cấp tổng đài, bên xử lý ngoài và vị trí bản sao lưu chờ xác minh.

## 2 · Luồng dữ liệu

| Từ | Tới | Trường | Vị trí đích | Bên nhận |
|---|---|---|---|---|
| Cuộc gọi khiếu nại | Hệ thống ghi âm | Số điện thoại, bản ghi âm | Việt Nam | CaseCo |
| CRM CSKH | Hệ thống ghi âm | Mã khách gắn với bản ghi | Việt Nam | CaseCo |

Luồng đầu suy ra từ mô tả hệ thống. Luồng thứ hai được ghi trong lineage. [Danh mục hệ thống](../du-lieu/he-thong.csv) · [Lineage](../du-lieu/lineage.csv)

## 3 · Mục đích và cơ sở pháp lý

| Mục đích | Cơ sở | Trường cần xem xét |
|---|---|---|
| Xử lý khiếu nại của khách | DONG_Y, Điều 9 Luật 91/2025/QH15 | Bản ghi âm và mã liên kết hồ sơ. Sự cần thiết của số điện thoại chờ xác minh. |

Thông báo trước khi ghi, cho khách chủ động chọn và lưu bằng chứng. Hiện chưa có bằng chứng khách đã đồng ý. [Luật 91/2025/QH15](https://vanban.chinhphu.vn/?docid=214590&pageid=27160)

## 4 · Cần thiết

Chưa đủ bằng chứng kết luận trường nào thu thừa. Kiểm tra liệu mã vụ việc đã đủ liên kết bản ghi mà không cần lưu thêm số điện thoại. Cho khách chọn lập phiếu hoặc ghi chú khiếu nại thay cho ghi âm.

Lịch Day 05 đề xuất lưu 12 tháng tính từ cuối năm tạo, sau đó xóa. Căn cứ cho lịch này còn chờ Pháp chế xác nhận. Phải phê duyệt hạn lưu và kiểm chứng xóa cả bản sao trước triển khai.

## 5 · Rủi ro cho người có dữ liệu

| Rủi ro | Khả năng | Mức hại | Điểm trước | Biện pháp | Owner đề xuất | Điểm sau |
|---|---:|---:|---:|---|---|---:|
| Nghe lại trái phép làm lộ nội dung khiếu nại | 2 | 3 | 6 | Giới hạn quyền nghe lại theo ticket và ca làm, kiểm tra nhật ký truy cập | Trưởng khối Vận hành | 6 |
| Bản ghi hoặc bản sao tồn tại quá hạn lưu | 2 | 3 | 6 | Xóa theo lịch được phê duyệt và kiểm tra mẫu sau hạn ở cả kho chính lẫn bản sao | Trưởng khối Vận hành | 6 |

Cả hai rủi ro giữ mức 2 × 3 sau kiểm soát vì chưa có bằng chứng các biện pháp đã hoạt động hiệu quả.

## 6 · Kết luận

**Kết luận:** CHAP_NHAN_CO_DIEU_KIEN. Chỉ triển khai khi đáp ứng đủ bốn điều kiện:

1. Có cơ chế đồng ý hợp lệ và lưu bằng chứng.
2. Có kênh tiếp nhận, xử lý khiếu nại không cần ghi âm.
3. Đã kiểm chứng kiểm soát truy cập và nhật ký nghe lại.
4. Đã phê duyệt hạn lưu và kiểm chứng việc xóa bản ghi cùng các bản sao.

Người ký đề xuất là Trưởng khối Vận hành. Chức danh khớp owner trong lịch lưu bản ghi và bảng phân loại trường số điện thoại Day 05. RACI kế thừa Day 02 chưa có quyết định riêng về ghi âm. Day 03 chưa thực hiện nên chưa thể đối chiếu catalog. Chữ ký thực tế và ngày ký chờ xác nhận.
