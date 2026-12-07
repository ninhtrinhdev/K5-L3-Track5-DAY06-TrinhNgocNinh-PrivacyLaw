# Charter quản trị dữ liệu CaseCo · v0 · Nhóm TrinhNgocNinh

> Charter này lớn dần qua 13 ngày. Chép các mục đã nộp ở Checkpoint 1 (Ngày 2–5) từ fork Ngày 5, kể cả phần sửa theo phản hồi. Ngày 6 điền mục "Bảo vệ dữ liệu cá nhân". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

RACI Ngày 2 (R người làm · A người ký · C hỏi ý kiến · I báo sau):

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
|---|---|---|---|---|---|---|---|---|
| Đổi hệ số cước theo tuyến | I | C | A | C | R | C |  | C |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu | I | A | C | R | R | C |  | C |
| Dùng số điện thoại hành khách cho SMS khuyến mãi | I | C | A | I | R | C | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác ngoài | I | A | C | I | R | C | C | C |
| Mua công cụ catalog 2 tỷ đồng/năm | A | C | I | R | I | C | C | R |

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): Chủ tịch hội đồng dữ liệu (chịu trách nhiệm chung toàn chương trình; steward dữ liệu vận hành và duy trì nội dung hàng ngày).
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): 11/11 bộ dữ liệu (100%) đạt đủ cả ba tiêu chí, đo ngày 2026-12-02 (chạy lại `python3 -m labkit --ngay-4` sau khi cập nhật repo để lấy số liệu thực tế của nhóm).
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): Đạt 100% độ phủ (đủ owner, mô tả đã duyệt, phân loại dữ liệu cá nhân) cho toàn bộ các bảng đang chạy trên production và 100% các chỉ số trọng yếu (KPI) trên báo cáo điều hành có thuật ngữ đã duyệt trước ngày 2027-03-02; chỉ số chất lượng đi kèm: tỷ lệ sự cố báo cáo sai lệch do hiểu nhầm định nghĩa hoặc thiếu metadata giảm xuống 0 vụ/tháng và ≥ 95% thay đổi schema của các bảng CDE được thông báo trước ít nhất 14 ngày.
- Quy tắc mô tả do AI viết: Mọi mô tả do AI sinh ra bắt buộc mở đầu bằng nhãn `[AI, chưa duyệt]` và chưa được tính là đã có mô tả hợp lệ. Chỉ sau khi Steward rà soát nội dung thực tế, đối chiếu với dữ liệu gốc và gỡ bỏ nhãn này thì dòng dữ liệu mới được tính vào độ phủ.
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào):
  - **Đề xuất:** Steward dữ liệu hoặc các bên dùng nghiệp vụ soạn thảo định nghĩa (đủ sự kiện, khoảng thời gian, hệ thống nguồn, trường hợp loại trừ) → trạng thái `Nháp (Chờ duyệt)`.
  - **Phê duyệt:** Thuật ngữ dùng nội bộ một khối do Trưởng khối nghiệp vụ (Owner) ký; thuật ngữ dùng chung nhiều khối do Chủ tịch hội đồng dữ liệu ký → chuyển trạng thái `Đã duyệt` kèm số phiên bản (ví dụ `1.0`) và ngày hiệu lực.
  - **Cập nhật/Ngừng dùng:** Mọi thay đổi về cách tính phải nâng phiên bản mới và ghi quyết định; bản cũ chuyển sang trạng thái `Ngừng dùng`.
- Nhịp rà lại catalog và glossary: Rà soát định kỳ hàng quý (3 tháng/lần) toàn bộ danh mục và thuật ngữ; rà soát đột xuất ngay khi có hệ thống/bảng dữ liệu mới đưa vào vận hành, có thay đổi cấu trúc dữ liệu (schema) hoặc phát sinh sự cố sai lệch số liệu.
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào:
  - Cách làm đẹp: Gán tên phòng ban/IT/Data Engineering làm owner cho đủ cột; dùng AI sinh mô tả chung chung rồi xóa hàng loạt nhãn `[AI, chưa duyệt]` mà không kiểm chứng; điền bừa "Không" cho cột dữ liệu cá nhân để tránh quy trình kiểm duyệt PII.
  - Cách chặn: Chạy kiểm tra tự động (`labkit`) để từ chối owner thuộc khối kỹ thuật/phòng ban và phát hiện mô tả sao chép rập khuôn; áp dụng quy tắc 4 mắt (Owner nghiệp vụ ký xác nhận độc lập với Steward trước khi tính vào độ phủ); DPO kiểm tra chéo ngẫu nhiên các bảng đánh dấu "Không" có dữ liệu cá nhân.

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

- **Bốn lớp dữ liệu và quy tắc xử lý tối thiểu** (bảng phân loại 20 trường: [ngay-05/phan-loai-truong.csv](https://github.com/ninhtrinhdev/K5-L3-Track5-DAY05-XuSo36-SecurityLifecycle/blob/main/ngay-05/phan-loai-truong.csv)):
  - `CONG_KHAI`: lưu bình thường; truyền qua HTTPS; được phép chia sẻ; được phép dùng với công cụ AI.
  - `NOI_BO`: lưu có phân quyền nội bộ; truyền qua kênh mã hóa; chỉ chia sẻ cho người trong tổ chức được phép; chỉ đưa vào công cụ AI bản đã kiểm tra.
  - `MAT`: lưu mã hóa và giới hạn quyền truy cập; truyền qua kênh mã hóa; chia sẻ phải được Owner phê duyệt; chỉ đưa vào công cụ AI bản đã che.
  - `HAN_CHE`: lưu mã hóa mạnh và kiểm soát truy cập nghiêm ngặt; truyền qua kênh bảo mật có kiểm soát; mặc định từ chối chia sẻ, cần phê duyệt riêng; không đưa dữ liệu gốc vào công cụ AI.
- **Khớp với phân loại pháp lý:** dữ liệu cá nhân cơ bản và nhạy cảm xác định theo Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15 và Nghị định 356/2025/NĐ-CP. Lớp `MAT` và `HAN_CHE` thường chứa dữ liệu cá nhân nhưng không đồng nghĩa là nhạy cảm; trong 20 trường, cả 7 trường nhạy cảm đều ở `HAN_CHE`, còn `MAT` toàn dữ liệu cá nhân cơ bản. Dữ liệu quan trọng và dữ liệu cốt lõi xác định theo Luật Dữ liệu 60/2024/QH15 và tiêu chí pháp luật tương ứng, không tự suy ra từ bốn lớp nội bộ.
- **Duyệt phân loại trường mới:** Trưởng khối Vận hành phê duyệt trong vòng 3 ngày làm việc. Trong lúc chờ duyệt, trường mới mặc định xếp lớp `HAN_CHE`.
- **Mô hình truy cập:** kết hợp RBAC và ABAC. RBAC xác định quyền theo vai trò; ABAC kiểm tra thêm điều kiện theo ngữ cảnh. Ví dụ điều kiện ABAC: nhân viên chỉ được truy cập dữ liệu khi `co_ticket` và `trong_ca` cùng thỏa. Mặc định từ chối nếu không đáp ứng điều kiện. Ma trận: [ngay-05/ma-tran-truy-cap.csv](https://github.com/ninhtrinhdev/K5-L3-Track5-DAY05-XuSo36-SecurityLifecycle/blob/main/ngay-05/ma-tran-truy-cap.csv).
- **Cấp quyền vào dữ liệu Hạn chế:** Trưởng khối Vận hành phê duyệt sau khi có đề xuất và mục đích sử dụng rõ ràng. Rà soát quyền mỗi 3 tháng; thu hồi ngay khi người dùng chuyển vị trí hoặc không còn nhu cầu.
- **Kỹ thuật bảo vệ theo lớp** (khi lưu, khi hiển thị, khi đưa sang phân tích):
  - `CONG_KHAI`: lưu thông thường; hiển thị đầy đủ; dùng trực tiếp.
  - `NOI_BO`: mã hóa ổ đĩa; kiểm soát đăng nhập; giả danh khi cần.
  - `MAT`: mã hóa dữ liệu; che trường nhạy cảm; token hóa hoặc giả danh.
  - `HAN_CHE`: mã hóa và quản lý khóa riêng; che mặc định và ghi audit; chỉ dùng dữ liệu đã che hoặc ẩn danh được phê duyệt.
  - Chỉ dùng các phương thức che đã triển khai và kiểm thử trong [ngay-05/chinh-sach-che.json](https://github.com/ninhtrinhdev/K5-L3-Track5-DAY05-XuSo36-SecurityLifecycle/blob/main/ngay-05/chinh-sach-che.json). Không tuyên bố đã bảo vệ bằng token hóa nếu bộ nhận diện và cơ chế khôi phục token chưa hoàn thiện.
  - Trạng thái triển khai: chính sách che hiện mới cấu hình cho EMAIL và SDT. Các trường còn lại chưa được xem là đã triển khai che hay token hóa. Sau khi hoàn thiện chính sách Che, rà soát và cập nhật lại biện pháp bảo vệ ở mục này.
- **Quản lý khóa:** Trưởng Data Engineering (custodian) chịu trách nhiệm quản lý khóa token và khóa mã hóa trong hệ thống quản lý bí mật (Secret Manager hoặc KMS), không lưu khóa trong repository hay mã nguồn. Khóa token cấu hình qua biến môi trường `CASECO_KHOA_TOKEN`. Người nhận bản đã che không được cấp khóa để giải mã hay khôi phục dữ liệu gốc.
- **Lịch lưu giữ và xóa** ([ngay-05/lich-luu-giu.csv](https://github.com/ninhtrinhdev/K5-L3-Track5-DAY05-XuSo36-SecurityLifecycle/blob/main/ngay-05/lich-luu-giu.csv)): Owner của từng tập dữ liệu xác nhận nhu cầu xóa. Trưởng khối Vận hành phê duyệt lệnh xóa với dữ liệu nghiệp vụ vận tải; Owner chuyên ngành phê duyệt với dữ liệu thuộc phạm vi của mình. Bằng chứng xóa lưu trong hệ thống quản lý tuân thủ, gồm tập dữ liệu, thời điểm, người thực hiện và kết quả. DPO phối hợp Pháp chế xác nhận yêu cầu giữ pháp lý; chỉ người có thẩm quyền theo quy trình pháp lý mới được đặt hoặc gỡ lệnh giữ. Khi có lệnh giữ, tạm dừng xóa đúng phạm vi được yêu cầu.
- **Câu hỏi gửi Pháp chế đang chờ trả lời:** Nghị định 53/2022/NĐ-CP có yêu cầu lưu nhật ký đăng nhập nội bộ của doanh nghiệp tối thiểu 12 tháng hay không, và căn cứ cụ thể áp dụng cho loại nhật ký này là gì.

## Bảo vệ dữ liệu cá nhân

- **Cơ sở pháp lý cho ba hoạt động chính** (Luật 91/2025): ghép tài xế và tính cước theo thỏa thuận (Điều 19 khoản 1 điểm d); tiếp thị qua SMS theo đồng ý riêng (Điều 9); lưu hóa đơn, chứng từ theo quy định kế toán (Điều 19 khoản 1 điểm đ).
- **Sự đồng ý:** mỗi mục đích một ô, không tick sẵn, nêu rõ loại dữ liệu, mục đích, bên nhận; từ chối vẫn đặt xe được. Lưu bằng chứng gồm thời điểm và phiên bản nội dung. Rút ngay trong app bằng đúng ô đó, ngừng dùng trong ngày.
- **Yêu cầu của chủ thể:** nhận qua app, email, tổng đài; xác minh bằng phiên đăng nhập hoặc mã gửi tới số điện thoại đã đăng ký. Trưởng khối Vận hành chịu hạn, DPO theo dõi. Phản hồi trong 2 ngày làm việc; thực hiện: rút đồng ý, hạn chế, phản đối 15 ngày (20 nếu bên ngoài cùng làm), xem, sửa, cung cấp 10 ngày (15), xóa 20 ngày (30) (Nghị định 356, Điều 5). Bản đồ: [ban-do-muc-dich.csv](../../ngay-06/ban-do-muc-dich.csv).
- **Chuyển ra nước ngoài:** (1) sao lưu cơ sở dữ liệu vận hành sang Singapore hằng tuần; (2) tệp đối tượng quảng cáo; (3) ảnh khuôn mặt và căn cước tới FaceCheck (Singapore); (4) sao lưu kho tài xế sang Singapore; (5) SDK phân tích, chưa rõ nơi lưu. Tình trạng hồ sơ đánh giá: chưa thấy hồ sơ nào trong tài liệu được cung cấp, phải lập trước hạn 60 ngày (Điều 20).
- **DPIA đã làm:** FaceCheck và SafeScore, chấp nhận có điều kiện, rủi ro còn lại cao nhất 4 điểm (khóa oan do nhận diện sai), người ký Trưởng khối Vận hành (chưa ký): [dpia.md](../../ngay-06/dpia.md). Bản nháp thứ hai: chia sẻ lịch sử chuyến cho bảo hiểm, kết luận dừng: [dpia-nhap.md](../dpia-nhap.md).
- **Kỹ thuật tăng cường quyền riêng tư:** dữ liệu chia sẻ, công bố phải đạt k ≥ 5 và l ≥ 2, nhóm dưới 5 người thì bỏ. Bảng 12 dòng của lab đạt k = 3 nhưng l = 1 nên chưa đủ để công bố: [khai-quat.json](../../ngay-06/khai-quat.json).
- **Nhân sự bảo vệ dữ liệu và báo cáo vi phạm:** DPO nhận mọi báo cáo vi phạm, báo Chủ tịch hội đồng dữ liệu; thông báo trong 72 giờ kể từ khi phát hiện.
