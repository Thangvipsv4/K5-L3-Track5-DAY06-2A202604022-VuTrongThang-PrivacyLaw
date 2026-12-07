# DPIA · FaceCheck và SafeScore · Bài cá nhân

> Các bảng chi tiết nằm trong `luong-du-lieu.csv`, `muc-dich.csv`, `rui-ro.csv`;
> ở đây chỉ viết phần máy không tính được. Chạy `python3 scripts/kiem_dpia.py` để soát.
>
> Thứ tự các mục bám nội dung báo cáo đánh giá tác động (Mẫu số 10; Nghị định 356/2025, Điều 19 khoản 3):
> thông tin các bên → mô tả mục đích, loại dữ liệu, hoạt động xử lý, sơ đồ luồng → đánh giá tuân thủ → rủi ro, hậu quả
> → biện pháp giảm thiểu → kết luận. Hồ sơ thật gửi cơ quan chuyên trách trong 60 ngày kể từ khi bắt đầu xử lý (Luật 91, Điều 21), kèm Mẫu 02a/02b, hợp đồng xử lý dữ liệu và
> các chính sách liên quan; lab chỉ làm phần báo cáo.

## 1 · Mô tả

Theo đặc tả, FaceCheck đối chiếu ảnh mặt đầu ca với ảnh căn cước. Hai lần không khớp liên tiếp dẫn đến tạm khóa tài khoản. SafeScore tính điểm an toàn hằng tuần từ dữ liệu lái xe. Điểm ảnh hưởng đến xếp chuyến, xét thưởng và kỷ luật.

CaseCo kiểm soát dữ liệu. FaceCheck xử lý việc đối chiếu mặt. Nhà cung cấp sao lưu được giả định xử lý thay CaseCo, cần xác minh hợp đồng. SDK phân tích thuộc bên thứ ba. Tài xế dùng app là đối tượng chính; người có thông tin trong danh bạ cũng có thể bị ảnh hưởng. Ngày triển khai và số tài xế chờ xác minh.

## 2 · Mục đích, loại dữ liệu và luồng

Sáu mục đích và tình trạng căn cứ được ghi trong [bảng mục đích](muc-dich.csv). Xem [11 luồng dữ liệu](luong-du-lieu.csv) và [sơ đồ](../ket-qua/dpia-tom-tat.md).

Theo danh mục của lab, năm trường nhạy cảm gồm ảnh giấy tờ tùy thân (`anh_cccd`), ảnh và vector dùng để nhận diện (`anh_khuon_mat`, `vector_khuon_mat`), vị trí tiết lộ hành trình (`toa_do_gps`) và danh sách ứng dụng phản ánh hành vi sử dụng thiết bị (`danh_sach_ung_dung`).

## 3 · Cần thiết và cân xứng

Các biện pháp CaseCo đề xuất:

1. Xác minh mặt ban đầu và khi có dấu hiệu bất thường để giảm số lần thu ảnh. Chỉ quét mỗi ca nếu chứng minh biện pháp ít thường xuyên hơn chưa đủ.
2. Ưu tiên đối chiếu ảnh căn cước lần đầu, tránh gửi lại mỗi ca.
3. Chỉ thu GPS trong chuyến. Thử tần suất thấp hơn và kiểm tra liệu tốc độ, gia tốc đã đủ để tính điểm.
4. Tắt thu `danh_ba_dien_thoai` và `danh_sach_ung_dung` trong SDK. Kiểm tra dữ liệu thực gửi và yêu cầu xóa các bản đã thu thừa.
5. Đàm phán bỏ điều khoản cho FaceCheck dùng ảnh cải thiện mô hình. Căn cứ riêng cho mục đích này và việc khử nhận dạng thực sự đều chưa được chứng minh.

## 4 · Chuyển ra nước ngoài

Hai đích đã xác nhận ở Singapore là API FaceCheck (A2) và dịch vụ sao lưu (C1). A4, B2–B5 và C2 được đánh dấu theo quy ước thận trọng của lab do chưa xác minh vị trí. Riêng C2 chưa rõ nơi SDK lưu dữ liệu.

Với chặng thuộc diện lập hồ sơ, CaseCo lập báo cáo đánh giá tác động chuyển dữ liệu theo Mẫu 09, kèm tài liệu về chuyển giao và bảo vệ dữ liệu. Nộp một bản chính cùng Mẫu 01a/01b cho cơ quan chuyên trách bảo vệ dữ liệu cá nhân thuộc Bộ Công an trong 60 ngày kể từ ngày đầu tiên chuyển. Ngày chuyển đầu tiên và tình trạng nộp hồ sơ chờ xác minh. [Luật 91/2025/QH15, Điều 20](https://vanban.chinhphu.vn/?docid=214590&pageid=27160) · [Nghị định 356/2025/NĐ-CP, Điều 18](https://vanban.chinhphu.vn/?docid=216387&pageid=27160)

## 5 · Quyền của tài xế

- **Được biết.** Trước khi bật tính năng, thông báo loại dữ liệu, thời điểm thu, mục đích, căn cứ, bên nhận, nơi xử lý, hạn lưu, tác động đến khóa tài khoản và xếp chuyến, cùng cách thực hiện quyền.
- **Khiếu nại.** Đề xuất tiếp nhận khiếu nại về điểm hoặc khóa tài khoản qua app/CSKH. Trưởng vận hành tài xế rà soát thủ công và báo kết quả. Kênh và chức danh thực tế chờ xác minh.
- **Lưu và xóa.** CaseCo chưa có hạn lưu ảnh và GPS; hạn lưu vector chờ xác minh. Mốc tối đa 90 ngày là điều khoản của FaceCheck cho ảnh đầu vào. CaseCo đề xuất xóa ảnh khi đối chiếu xong và hết nhu cầu, chỉ giữ vector khi còn cần xác minh, xóa GPS thô sau khi tính và kiểm tra điểm. Thời hạn cụ thể chờ phê duyệt. Áp dụng việc xóa cả ở nhà cung cấp và xử lý bản sao theo chu kỳ sao lưu.
- **Rút đồng ý hoặc phản đối.** Đề xuất tiếp nhận qua app/CSKH. Với yêu cầu hợp lệ thuộc diện phải ngừng, CaseCo phản hồi trong 2 ngày làm việc và thực hiện trong 15 ngày. Nếu phải yêu cầu FaceCheck hoặc bên thứ ba cùng ngừng, thời hạn thực hiện là 20 ngày. CaseCo gửi yêu cầu và theo dõi tới khi bên nhận xác nhận. [Nghị định 356/2025/NĐ-CP, Điều 5](https://vanban.chinhphu.vn/?docid=216387&pageid=27160)
- **Vi phạm dữ liệu sinh trắc hoặc vị trí.** FaceCheck báo ngay CaseCo khi phát hiện. CaseCo báo tài xế bị ảnh hưởng trong 72 giờ kể từ khi phát hiện, báo cơ quan chuyên trách bảo vệ dữ liệu cá nhân bằng Mẫu 08 và lưu hồ sơ vi phạm ít nhất 5 năm kể từ ngày khắc phục xong sự cố. [Nghị định 356/2025/NĐ-CP, Điều 28–29](https://vanban.chinhphu.vn/?docid=216387&pageid=27160)

## 6 · Kết luận

**Kết luận:** DUNG

Dừng triển khai thiết kế hiện tại. R6 (lưu quá hạn) còn 9/9 vì chưa có bằng chứng xóa hiệu quả. Các mức giảm điểm khác mới là ước lượng. Chưa chứng minh được căn cứ cho P3 (ưu tiên xếp chuyến), P5 (kỷ luật) và P6 (FaceCheck dùng ảnh cải thiện mô hình).

Chỉ đánh giá lại sau khi:

1. Xác minh căn cứ pháp lý từng mục đích và phạm vi thỏa thuận với tài xế.
2. Tắt thu danh bạ và danh sách ứng dụng, kiểm tra dữ liệu SDK thực gửi và xử lý bản đã thu thừa.
3. Phê duyệt hạn lưu cho từng loại dữ liệu và kiểm chứng việc xóa ở CaseCo, nhà cung cấp và bản sao.
4. Xác minh các đích chưa rõ và hoàn thiện hồ sơ chuyển dữ liệu ra nước ngoài.
5. Kiểm chứng hiệu quả của các biện pháp trước khi chấm lại rủi ro.

Người ký đề xuất: Trưởng vận hành tài xế. Nhân sự bảo vệ dữ liệu, chữ ký thực tế và ngày ký: chờ xác nhận.
