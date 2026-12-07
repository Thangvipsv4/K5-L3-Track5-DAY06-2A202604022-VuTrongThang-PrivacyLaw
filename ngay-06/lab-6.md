# Lab 6 · Ghi kết quả · Bài cá nhân

> Ghi đúng kết quả máy in ra. Mỗi "…" phải được thay trước khi chạy `python3 -m labkit`.

## Chu trình 1 · Cơ sở pháp lý

- Vướng mắc duy nhất của CP1 là H7. Handout 16 và bộ kiểm tra thiếu mã cho dữ liệu thực sự ẩn danh nằm ngoài phạm vi dữ liệu cá nhân. Ô `co_so` đang để trống, chờ giảng viên xác nhận cách ghi.
- Cặp cùng dữ liệu nhưng khác mục đích là H1 và H2.
- Màn hình hợp lệ theo đánh giá của học viên là B. Điều kiện hỏng của màn hình C là tính tự nguyện.
- Kết quả kiểm tra CP1
  - `python -X utf8 scripts/kiem_co_so.py` thoát mã `1`, báo 1 lỗi vì H7 thiếu `co_so` và 2 cảnh báo ở H2/H3. Giữ `DONG_Y` theo Handout 16 vì đây là cơ sở lẽ ra cần.
  - `python -X utf8 scripts/kiem_dong_y.py` thoát mã `0`, in `Đủ 4 màn hình, giá trị nhất quán.`
- Nguồn hỗ trợ AI là Codex, dùng để gợi câu hỏi, rà căn cứ và kiểm định dạng. Lựa chọn do học viên cung cấp. Văn bản đối chiếu gồm [Luật 91/2025/QH15](https://vanban.chinhphu.vn/?docid=214590&pageid=27160) và [Nghị định 356/2025/NĐ-CP](https://congbao.chinhphu.vn/van-ban/nghi-dinh-so-356-2025-nd-cp-468371.htm).

## Chu trình 2 · Yêu cầu của chủ thể

| Yêu cầu | Hạn thực hiện máy tính | Tình trạng máy in | Nhóm có đồng ý không |
|---|---|---|---|
| Y02 (xóa) | 05/12/2026 (30 ngày) | phản hồi trễ 3 ngày | Đồng ý với hạn và trạng thái máy tính |
| Y05 (phản đối dùng để huấn luyện) | 12/12/2026 (15 ngày) | phản hồi trễ 1 ngày; CHƯA XONG · còn 4 ngày | Đồng ý với hạn và trạng thái máy tính |
| Y06 (rút đồng ý tiếp thị) | 23/12/2026 (20 ngày) | CHƯA PHẢN HỒI · TRỄ; CHƯA XONG · còn 15 ngày | Đồng ý với hạn và trạng thái máy tính |
| Y08 (xóa) | 30/12/2026 (30 ngày) | CHƯA XONG · còn 22 ngày | Đồng ý với hạn và trạng thái máy tính |

Việc xác nhận kết quả tính hạn và trạng thái không đồng nghĩa với chấp nhận xử lý trễ hạn.

- Bản sao bổ sung là `file_excel_doi_tac`, xuất từ `kho_phan_tich` và gửi đối tác bảo hiểm.
- Y02 phải xử lý tại 9 nơi. Trong `he_thong_ke_toan`, chỉ giữ chứng từ thuộc diện bắt buộc và ngừng dùng cho mục đích khác. Chứng từ dùng trực tiếp để ghi sổ và lập báo cáo tài chính phải lưu ít nhất 10 năm, trừ trường hợp pháp luật có quy định khác. [Luật Kế toán 88/2015/QH13, điểm b khoản 5 Điều 41](https://thtax.vn/UserFile/FileUpload/88_2015_QH13_1414.pdf#page=20)
- Với `crm_cskh`, `THOA_THUAN` chỉ áp dụng cho CSKH cần thiết để thực hiện thỏa thuận. Tiếp thị cần đồng ý riêng. Với `kho_phan_tich`, cần kiểm tra bằng chứng đồng ý riêng cho từng mục đích. Mã `DONG_Y` ghi cơ sở cần có, chưa xác nhận đã thu được đồng ý.
- Hai lần chạy checker đều trả mã 0, in đủ 8 yêu cầu và không báo thiếu bản sao. Ngày xét của máy là 08/12/2026. Codex hỗ trợ đối chiếu lineage, căn cứ lưu giữ và ghi kết quả máy theo bản đồ do học viên chọn.

## Chu trình 3 · k-ẩn danh

- Lần chạy ban đầu giữ nguyên tuổi, quận và giới tính. Máy in CHƯA ĐẠT, 12 dòng, 12 nhóm, k = 1, l = 1, bỏ 0 dòng.
- Lần chạy với tuổi theo khoảng 10 năm, giữ quận và giới tính, tắt bỏ nhóm nhỏ: ĐẠT. Bảng giữ đủ 12 dòng, chia thành 4 nhóm, mỗi nhóm 3 người. Máy tính được k = 3, l = 1.
- Nhóm nữ 30–39 tuổi ở Quận 3 có cả ba điểm đến là Bệnh viện Ung bướu. Biết một người thuộc nhóm này là đủ để suy ra điểm đến của họ.

## Lab 6 · DPIA

- CP5: Codex hỗ trợ đối chiếu sáu mục đích với đặc tả và rà các căn cứ theo Điều 9, Điều 19 Luật 91/2025/QH15. Học viên chọn cơ sở và xác nhận các điều kiện trong bảng mục đích.
- Capstone: Codex hỗ trợ đề xuất hai rủi ro nghe lại trái phép và lưu bản ghi quá hạn, cùng biện pháp kiểm soát. Học viên xác nhận Owner và giữ cả hai điểm sau kiểm soát ở mức 6 vì chưa có bằng chứng hiệu quả.

- CP7–CP8: Codex hỗ trợ đề xuất sáu rủi ro từ luồng CP4, mục đích CP5 và biện pháp CP6. Học viên đã xác nhận mô tả, Owner nghiệp vụ, biện pháp và điểm trước/sau trong [bảng rủi ro](rui-ro.csv). Điểm sau kiểm soát là ước lượng theo điều kiện ghi ở từng dòng, chưa được kiểm chứng thực tế. R6 giữ 9 vì chưa có bằng chứng giảm thiểu.

- CP6: Codex hỗ trợ đối chiếu thời hạn, phân tích tính cần thiết và đề xuất biện pháp giảm thu thập, xử lý yêu cầu và sự cố. Học viên đã xác nhận phương án. Căn cứ đối chiếu gồm [Luật 91/2025/QH15, Điều 20](https://vanban.chinhphu.vn/?docid=214590&pageid=27160) và [Nghị định 356/2025/NĐ-CP, Điều 5, 18, 28–29](https://vanban.chinhphu.vn/?docid=216387&pageid=27160).

- Máy đánh dấu 8 chặng ra nước ngoài. A2 và C1 đã xác nhận đích ở Singapore. Sáu chặng A4, B2–B5 và C2 còn chờ xác minh vị trí. Hai trường SDK thu thừa là `danh_ba_dien_thoai` và `danh_sach_ung_dung`.
- R6 còn 9/9 vì chưa kiểm chứng việc xóa. Các mức giảm còn lại là ước lượng có điều kiện. P3, P5 và P6 chưa có căn cứ được chứng minh.
- Câu hỏi đề xuất gửi Pháp chế: Thỏa thuận với tài xế bao phủ cụ thể những mục đích nào, và cần bằng chứng nào để đánh giá căn cứ cho P3, P5 và P6?

**Kết luận:** DUNG đối với thiết kế hiện tại. Điều kiện đánh giá lại và trạng thái chữ ký ghi tại mục 6 của DPIA.
