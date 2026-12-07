# Tóm tắt DPIA (máy sinh)

```mermaid
flowchart LR
    n0["app_tai_xe"] -->|"anh_khuon_mat, thoi_diem_quet ⚠"| n1["kho_tai_xe"]
    n0["app_tai_xe"] ==>|"anh_khuon_mat, anh_cccd ⚠"| n2["api_facecheck_sg"]
    n2["api_facecheck_sg"] -->|"vector_khuon_mat, ket_qua_khop ⚠"| n1["kho_tai_xe"]
    n1["kho_tai_xe"] ==>|"ket_qua_khop"| n3["khoa_tai_khoan"]
    n0["app_tai_xe"] -->|"toa_do_gps, toc_do, gia_toc ⚠"| n1["kho_tai_xe"]
    n1["kho_tai_xe"] ==>|"toa_do_gps, toc_do, gia_toc ⚠"| n4["safescore"]
    n4["safescore"] ==>|"diem_an_toan"| n5["xac_dinh_uu_tien"]
    n5["xac_dinh_uu_tien"] ==>|"muc_uu_tien"| n6["xep_chuyen"]
    n4["safescore"] ==>|"diem_an_toan"| n7["thuong_ky_luat"]
    n1["kho_tai_xe"] ==>|"anh_khuon_mat, thoi_diem_quet, vector_khuon_mat, ket_qua_kho ⚠"| n8["sao_luu_sg"]
    n0["app_tai_xe"] ==>|"danh_ba_dien_thoai, danh_sach_ung_dung ⚠"| n9["sdk_phan_tich"]
```

Mũi tên đậm: ra nước ngoài · ⚠: có dữ liệu nhạy cảm

- Dữ liệu nhạy cảm trong luồng: anh_cccd, anh_khuon_mat, danh_sach_ung_dung, toa_do_gps, vector_khuon_mat
- Ra nước ngoài: app_tai_xe → api_facecheck_sg (2 trường, nhạy cảm: anh_khuon_mat, anh_cccd)
- Ra nước ngoài: kho_tai_xe → khoa_tai_khoan (1 trường)
- Ra nước ngoài: kho_tai_xe → safescore (3 trường, nhạy cảm: toa_do_gps)
- Ra nước ngoài: safescore → xac_dinh_uu_tien (1 trường)
- Ra nước ngoài: xac_dinh_uu_tien → xep_chuyen (1 trường)
- Ra nước ngoài: safescore → thuong_ky_luat (1 trường)
- Ra nước ngoài: kho_tai_xe → sao_luu_sg (7 trường, nhạy cảm: anh_khuon_mat, vector_khuon_mat, toa_do_gps)
- Ra nước ngoài: app_tai_xe → sdk_phan_tich (2 trường, nhạy cảm: danh_sach_ung_dung)
-   → cần hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài (báo cáo Mẫu số 09, nộp kèm Mẫu 01a/01b; Nghị định 356/2025, Điều 18), gửi cơ quan chuyên trách của Bộ Công an (A05) trong 60 ngày kể từ ngày đầu tiên chuyển (Luật 91, Điều 20)
- Thu thập nhưng không mục đích nào cần (tối thiểu hóa): danh_ba_dien_thoai, danh_sach_ung_dung
