# Capstone · Bản nháp DPIA · Nhóm TrinhNgocNinh

> 35 phút trong lớp, hoàn thiện trước Ngày 7. Chọn **một** tính năng thật của CaseCo trong catalog của nhóm (không phải FaceCheck,
> SafeScore). Gợi ý: chia sẻ lịch sử chuyến với đối tác bảo hiểm; ghi âm cuộc gọi tổng đài; gợi ý điểm đến; tệp đối tượng quảng cáo.
> Dùng đúng sáu bước của Lab 6.

## 1 · Mô tả

- Tính năng: chia sẻ lịch sử chuyến của hành khách cho công ty bảo hiểm để họ định giá phí xe (dữ liệu `chuyen_di` trong catalog). Tháng 9/2026 đã có một file Excel được một nhân viên xuất gửi đối tác (`file_excel_doi_tac` trong lineage). · Bên kiểm soát: CaseCo · Bên xử lý, bên thứ ba: công ty bảo hiểm là bên thứ ba, tự quyết định cách dùng; chưa có bên xử lý.

## 2 · Luồng dữ liệu

| Từ | Tới | Trường | Việt Nam hay nước ngoài | Bên nhận |
|---|---|---|---|---|
| app_dat_xe | kho_phan_tich | mã khách, lịch sử chuyến, vị trí | Việt Nam | CaseCo |
| kho_phan_tich | file_excel_doi_tac | chưa rõ trường nào, cần kiểm file | chưa rõ | nhân viên CaseCo |
| file_excel_doi_tac | công ty bảo hiểm | lịch sử chuyến theo từng khách | chưa rõ nơi lưu, coi như có thể ra nước ngoài | bên thứ ba |
| kho_phan_tich (phương án thay thế) | công ty bảo hiểm | số chuyến gộp theo quận và tuần, không có mã khách | Việt Nam | bên thứ ba |

## 3 · Mục đích và cơ sở pháp lý

| Mục đích | Cơ sở (Điều 9 hay Điều 19) | Trường cần |
|---|---|---|
| Công ty bảo hiểm định giá phí cho từng khách, CaseCo nhận tiền | Không có: Luật 91 cấm mua, bán dữ liệu cá nhân trừ khi luật khác quy định (Điều 7 khoản 6); không thuộc thỏa thuận đặt xe | lịch sử chuyến theo khách |
| Thống kê rủi ro theo khu vực, không còn từng người | Dữ liệu đã khử nhận dạng không còn là dữ liệu cá nhân (Điều 2 khoản 1); cơ sở cho bước tạo bảng gộp cần Pháp chế xác nhận | quận, tuần, số chuyến |

## 4 · Cần thiết

- Trường thu thập mà không mục đích nào cần: mã khách, số điện thoại, tọa độ điểm đón và trả, giờ đi chi tiết. Không trường nào cần cho thống kê theo khu vực.
- Cách ít xâm phạm hơn đã cân nhắc: (1) chỉ chia sẻ bảng gộp theo quận và tuần, nhóm dưới 5 người thì bỏ; (2) khách tự tải lịch sử của mình và tự gửi cho công ty bảo hiểm nếu muốn.

## 5 · Rủi ro cho người có dữ liệu

| Rủi ro | Khả năng (1–3) | Mức hại (1–3) | Biện pháp | Owner | Điểm sau |
|---|---|---|---|---|---|
| Khách bị tính phí cao hơn hoặc bị từ chối bảo hiểm mà không biết vì sao | 3 | 3 | Không chia sẻ dữ liệu theo từng khách | Chủ tịch hội đồng dữ liệu | 1 |
| Lịch sử chuyến lộ nơi ở, nơi khám bệnh, thói quen | 2 | 3 | Chỉ chia sẻ số gộp theo quận và tuần, bỏ nhóm dưới 5 người | Trưởng khối Vận hành | 2 |
| Nhân viên tự xuất Excel gửi ra ngoài | 3 | 3 | Chặn xuất file có mã khách; chia sẻ ra ngoài phải có phê duyệt; yêu cầu đối tác xóa file tháng 9/2026 và xác nhận | Trưởng khối Vận hành | 3 |
| Đối tác ghép bảng gộp với dữ liệu của họ để nhận lại người | 2 | 2 | Hợp đồng cấm tái định danh, kiểm k và l trước mỗi lần giao | Trưởng khối Vận hành | 2 |
| Khách yêu cầu xóa nhưng bản đã gửi vẫn còn ở đối tác | 3 | 2 | Đưa file đã gửi vào lineage; chuyển yêu cầu xóa tới đối tác | Trưởng khối Vận hành | 2 |

## 6 · Kết luận

- Kết luận (chấp nhận, chấp nhận có điều kiện, dừng): **dừng** chia sẻ dữ liệu theo từng khách. Bảng gộp chỉ làm khi Hội đồng duyệt, Pháp chế xác nhận cơ sở và đạt k ≥ 5, l ≥ 2. File đã gửi tháng 9/2026 xử lý như sự cố: báo DPO, xác định phạm vi, yêu cầu xóa, xét nghĩa vụ thông báo trong 72 giờ.
- Soát chéo: owner trong DPIA trùng owner trong RACI, catalog, phân loại? Trùng. `chuyen_di` có owner là Trưởng khối Vận hành (catalog Ngày 3, phân loại Ngày 5); quyết định "chia sẻ dữ liệu chuyến đi cho đối tác ngoài" do Chủ tịch hội đồng dữ liệu ký (RACI Ngày 2).
- Người ký: Chủ tịch hội đồng dữ liệu (chưa ký, bản nháp ngày 07/12/2026).
