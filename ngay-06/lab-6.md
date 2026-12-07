# Lab 6 · Ghi kết quả · Nhóm TrinhNgocNinh

> Ghi đúng kết quả máy in ra. Mỗi "…" phải được thay trước khi chạy `python3 -m labkit`.

## Chu trình 1 · Cơ sở pháp lý

- Việc nhóm cãi nhau lâu nhất (mã H4), và kết luận sau khi chữa: chưa thảo luận và chữa trên lớp. Việc dễ tranh luận nhất trong bản nháp là H4 (chọn `CO_QUAN_NHA_NUOC` hay `KHAN_CAP_AN_NINH`) và H7 (số gộp không còn là dữ liệu cá nhân).
- Một việc cùng dữ liệu nhưng khác mục đích thì khác kết luận (nêu cặp mã): H1 và H5. Cùng là dữ liệu chuyến đi: dùng để chở khách thì được, bán cho bảo hiểm thì không.
- Màn hình đồng ý duy nhất hợp lệ, và điều kiện hỏng của màn hình C: chỉ B hợp lệ. C hỏng điều kiện tự nguyện: không đồng ý thì không nhận được cuốc.

## Chu trình 2 · Yêu cầu của chủ thể

| Yêu cầu | Hạn thực hiện máy tính | Tình trạng máy in | Nhóm có đồng ý không |
|---|---|---|---|
| Y02 (xóa) | 05/12 (30 ngày) | phản hồi trễ 3 ngày | Đồng ý. Xong ngày 04/12, trong hạn, nhưng cần xác minh đã xóa cả file Excel gửi đối tác |
| Y05 (phản đối dùng để huấn luyện) | 12/12 (15 ngày) | phản hồi trễ 1 ngày; CHƯA XONG · còn 4 ngày | Đồng ý. Ngoài tập huấn luyện, phải loại khách này khỏi lần chụp dữ liệu sau từ kho phân tích |
| Y06 (rút đồng ý tiếp thị) | 23/12 (20 ngày) | CHƯA PHẢN HỒI · TRỄ; CHƯA XONG · còn 15 ngày | Đồng ý, tính theo ngày xét 08/12 của script. Hạn phản hồi là 07/12 |
| Y08 (xóa) | 30/12 (30 ngày) | CHƯA XONG · còn 22 ngày | Đồng ý. Xử lý 8 nơi; giữ hệ thống kế toán và lịch sử chuyến trong app |

- Bản sao mà lineage cho thấy nhưng bản đồ ban đầu không có: `file_excel_doi_tac`, file Excel một nhân viên gửi đối tác bảo hiểm tháng 9/2026.
- Khách Y02 đòi xóa, hệ thống nào phải giữ lại và vì sao: `he_thong_ke_toan` (hóa đơn, chứng từ theo pháp luật kế toán) và `app_dat_xe` (chỉ lịch sử chuyến, theo Nghị định 158/2024). Phần giữ lại ngừng dùng vào việc khác; dữ liệu còn lại của khách vẫn xóa.

## Chu trình 3 · k-ẩn danh

- Quy tắc khái quát cho bảng 12 dòng, k và l máy in: tuổi theo khoảng 10 năm, giữ quận và giới tính; k = 3, l = 1, bỏ 0 dòng.
- Nhóm nào vẫn lộ dù đã 3-ẩn danh, vì sao: nhóm 30–39 · Quận 3 · Nữ. Cả 3 người cùng đến Bệnh viện Ung bướu (l = 1), biết ai thuộc nhóm là biết nơi họ đến.
- (Mở rộng, nếu làm) quy tắc cho tập 300 chuyến, k, l, tỷ lệ dòng bị bỏ: tuổi theo khoảng 10 năm gộp 50+, bỏ cột quận, giữ giới tính; k = 7, l = 4, bỏ 0 dòng (0.0%).

## Lab 6 · DPIA

- Số chặng ra nước ngoài máy tìm được: 4 · số trường thu thừa: 2 (`danh_ba_dien_thoai`, `danh_sach_ung_dung`)
- Rủi ro còn lại cao nhất sau biện pháp: R6, 4 điểm · kết luận trong `dpia.md`: CHAP_NHAN_CO_DIEU_KIEN
- Câu hỏi nhóm muốn gửi Pháp chế: (1) xác thực khuôn mặt dựa trên thỏa thuận (Điều 19.1.d) có đủ cho dữ liệu sinh trắc không, hay vẫn cần đồng ý; (2) theo Điều 31 khoản 3, ghi GPS trong chuyến để điều phối có cần đồng ý riêng không; (3) Nghị định 158/2024 buộc lưu lịch sử chuyến 2 năm hay 3 năm, và đúng khoản, điều nào.

**Kết luận:** FaceCheck làm được khi đủ điều kiện; SafeScore chỉ dùng để thưởng, tự nguyện, ghi trong chuyến. Không dùng điểm để xếp chuyến hay kỷ luật, không cho nhà cung cấp dùng ảnh, tắt SDK.

## Nguồn và AI

- Điều 2, 7, 19, 31 của Luật 91/2025 đối chiếu trên trang tra cứu của bên thứ ba (hethongphapluat.com), chưa đối chiếu Công báo.
- Nghị định 158/2024 lấy theo lịch lưu giữ Ngày 5; các trang tổng hợp ghi không khớp nhau về số khoản.
- Các điều của Nghị định 356, Luật Kế toán và Nghị định 174/2016 chưa đối chiếu toàn văn.
