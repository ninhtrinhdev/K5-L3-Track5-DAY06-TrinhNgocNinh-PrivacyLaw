# DPIA · FaceCheck và SafeScore · Nhóm TrinhNgocNinh

> Mẫu cho Lab 6. Thay mọi "…" bằng nội dung thật. Các bảng chi tiết nằm trong `luong-du-lieu.csv`, `muc-dich.csv`, `rui-ro.csv`;
> ở đây chỉ viết phần máy không tính được. Chạy `python3 scripts/kiem_dpia.py` để soát.
>
> Thứ tự các mục bám nội dung báo cáo đánh giá tác động (Mẫu số 10; Nghị định 356/2025, Điều 19 khoản 3):
> thông tin các bên → mô tả mục đích, loại dữ liệu, hoạt động xử lý, sơ đồ luồng → đánh giá tuân thủ → rủi ro, hậu quả
> → biện pháp giảm thiểu → kết luận. Hồ sơ thật gửi cơ quan chuyên trách trong 60 ngày kể từ khi bắt đầu xử lý (Luật 91, Điều 21), kèm Mẫu 02a/02b, hợp đồng xử lý dữ liệu và
> các chính sách liên quan; lab chỉ làm phần báo cáo.

## 1 · Mô tả

- Tính năng làm gì, cho ai, từ khi nào: FaceCheck quét mặt tài xế khi bật nhận chuyến để chặn tài khoản bị mượn; SafeScore chấm điểm lái xe từ GPS và gia tốc. Áp dụng cho tài xế CaseCo. Đặc tả bản 0.9 chưa nêu ngày triển khai.
- Bên kiểm soát dữ liệu: CaseCo · Bên xử lý (nhà cung cấp): FaceCheck Pte. Ltd. (Singapore), dịch vụ đám mây sao lưu (Singapore). SDK phân tích là bên thứ ba, chưa có thỏa thuận được nêu.
- Số tài xế bị ảnh hưởng (ước lượng): toàn bộ tài xế đang nhận chuyến; đặc tả không nêu con số, cần Vận hành tài xế cung cấp.

## 2 · Mục đích, loại dữ liệu và luồng

- Bảng mục đích ở `muc-dich.csv`, luồng ở `luong-du-lieu.csv`, sơ đồ máy sinh ở `ket-qua/dpia-tom-tat.md`.
- Dữ liệu cá nhân nhạy cảm trong luồng (chép dòng máy in) và vì sao mỗi loại là nhạy cảm: "Dữ liệu nhạy cảm trong luồng: anh_cccd, anh_khuon_mat, danh_sach_ung_dung, toa_do_gps, vector_khuon_mat". `anh_khuon_mat` và `vector_khuon_mat` là sinh trắc học, dùng để nhận ra một người; `anh_cccd` là ảnh giấy tờ tùy thân; `toa_do_gps` cho biết người đó ở đâu, đi đâu; `danh_sach_ung_dung` cho biết hành vi trên không gian mạng.

## 3 · Cần thiết và cân xứng

- Quét mặt mỗi ca có cần không, hay mỗi tuần, hay chỉ khi có dấu hiệu bất thường? Vì sao: quét một lần ở ca đầu tiên trong ngày và quét thêm khi có dấu hiệu bất thường (đổi thiết bị, đăng nhập lạ, khiếu nại sai người lái). Quý 3 có 41 vụ mượn tài khoản nên bỏ hẳn thì không đạt mục đích, còn quét mọi ca là nhiều hơn cần. Cách ít xâm phạm hơn cần thử: so khớp ngay trên điện thoại, chỉ gửi kết quả về.
- Có cần gửi `anh_cccd` sang nhà cung cấp không, hay chỉ lần đầu: chỉ lần đầu để tạo mẫu vector; các lần sau so với mẫu đã lưu.
- GPS mỗi giây kể cả lúc không chở khách có cần không: không. Chỉ ghi trong chuyến; gia tốc xử lý ngay trên máy, chỉ gửi sự kiện phanh gấp, tăng tốc gấp, quá tốc độ.
- Những trường máy báo "thu thừa", nhóm xử lý thế nào: `danh_ba_dien_thoai` và `danh_sach_ung_dung` do SDK bật mặc định: tắt trước khi ra mắt, xóa phần đã thu, gỡ SDK nếu không tắt được.
- Điều khoản "nhà cung cấp dùng ảnh để cải thiện mô hình": chấp nhận, đàm phán lại hay từ chối: từ chối. Đó là mục đích của nhà cung cấp, không có cơ sở (P5); ảnh khuôn mặt khó coi là đã khử nhận dạng.

## 4 · Chuyển ra nước ngoài

- Các chặng ra nước ngoài nhóm tìm được: (1) ảnh đầu ca tới FaceCheck Singapore; (2) ảnh căn cước tới FaceCheck Singapore; (3) sao lưu kho tài xế hằng đêm sang đám mây vùng Singapore; (4) SDK phân tích, chưa rõ nơi lưu nên coi là nước ngoài.
- Hồ sơ cần lập, gửi ai, hạn bao lâu: hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài (báo cáo Mẫu số 09 kèm Mẫu 01a/01b; Nghị định 356/2025, Điều 18), gửi cơ quan chuyên trách của Bộ Công an (A05) trong 60 ngày kể từ ngày đầu tiên chuyển (Luật 91, Điều 20). Hợp đồng với FaceCheck và dịch vụ đám mây phải ký trước khi chuyển.

## 5 · Quyền của tài xế

- Tài xế được biết những gì trước khi bật tính năng: loại dữ liệu (kể cả sinh trắc, vị trí), từng mục đích, FaceCheck và nơi xử lý Singapore, thời hạn lưu, hậu quả khi không khớp, quyền xem, sửa, xóa, phản đối, khiếu nại; SafeScore là tùy chọn.
- Tài xế khiếu nại điểm an toàn hoặc khóa tài khoản sai ở đâu, ai xem lại: nút khiếu nại trong app hoặc tại văn phòng tài xế; Trưởng nhóm Quản lý tài xế xem lại khóa tài khoản trong 2 giờ làm việc; Trưởng bộ phận Thưởng và kỷ luật tài xế xem lại điểm.
- Thời hạn lưu ảnh, vector, GPS và việc khi hết hạn (đề xuất, chờ Pháp chế duyệt): ảnh đầu ca xóa sau 24 giờ nếu khớp, giữ 30 ngày nếu không khớp để giải quyết khiếu nại; FaceCheck xóa trong 24 giờ; vector giữ trong thời gian hợp tác và xóa trong 30 ngày sau khi tài xế nghỉ; GPS thô 30 ngày; điểm an toàn 12 tháng. Hết hạn thì xóa tự động ở kho và bản sao lưu, ghi bằng chứng xóa.
- Tài xế rút đồng ý hoặc phản đối ở đâu, CaseCo phải phản hồi và thực hiện trong bao lâu (Nghị định 356, Điều 5), và việc phải báo tới FaceCheck: trong app, văn phòng tài xế hoặc email đầu mối bảo vệ dữ liệu. Phản hồi trong 2 ngày làm việc; thực hiện rút đồng ý, phản đối trong 15 ngày, 20 ngày khi FaceCheck phải cùng làm (xóa: 20 và 30 ngày). CaseCo chuyển yêu cầu cho FaceCheck để ngừng xử lý, xóa ảnh và xác nhận lại.
- Nếu ảnh, vector hoặc GPS bị lộ: báo tài xế trong bao lâu, báo cơ quan nào theo mẫu nào, lưu hồ sơ vi phạm bao lâu, FaceCheck phải báo CaseCo thế nào (Nghị định 356, Điều 28–29): báo tài xế bị ảnh hưởng trong 72 giờ kể từ khi phát hiện (Điều 29); thông báo cơ quan chuyên trách của Bộ Công an theo Mẫu 08 (Điều 28); lưu hồ sơ vi phạm ít nhất 5 năm sau khi khắc phục. Hợp đồng buộc FaceCheck báo CaseCo bằng văn bản trong 24 giờ kể từ khi phát hiện, kèm loại, số lượng dữ liệu và biện pháp đã làm.

## 6 · Kết luận

**Kết luận:** CHAP_NHAN_CO_DIEU_KIEN

<!-- Một trong: CHAP_NHAN · CHAP_NHAN_CO_DIEU_KIEN · DUNG -->

- Điều kiện kèm theo (nếu có), phải xong trước khi ra mắt: (1) thỏa thuận hợp tác ghi rõ việc xác thực khuôn mặt; (2) không dùng điểm an toàn để xếp chuyến (P3) và kỷ luật (P4); (3) bỏ điều khoản cho FaceCheck dùng ảnh cải thiện mô hình (P5); (4) tắt thu thập của SDK; (5) SafeScore là tùy chọn, chỉ ghi trong chuyến; (6) có người xem lại trước khi khóa tài khoản và có cách xác thực thay thế; (7) có thời hạn lưu và xóa tự động; (8) lập hồ sơ đánh giá tác động xử lý (Luật 91, Điều 21) và chuyển ra nước ngoài (Điều 20).
- Rủi ro còn lại cao nhất và vì sao chấp nhận được hoặc không: R6, nhận diện sai làm khóa oan, còn 4 điểm. Chấp nhận được vì có người xem lại trong 2 giờ làm việc và có cách xác thực thay thế; đo tỷ lệ khóa oan hằng tháng, tăng thì dừng khóa tự động.
- Người ký (owner nghiệp vụ): Trưởng khối Vận hành · Nhân sự bảo vệ dữ liệu: Nhân sự bảo vệ dữ liệu cá nhân của CaseCo · Ngày: chưa ký (bản nháp ngày 07/12/2026)
