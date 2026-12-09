# 5 · Slide lộ trình cho lãnh đạo

Năm ô dưới đây là bản nháp Codex hỗ trợ Chủ chuẩn bị; Chủ cần đọc và tự chỉnh bằng lời của mình trước khi nộp.

## A · Năm ô của slide

| Ô | Nội dung |
|---|---|
| 1. Kết luận | Xin duyệt thử trợ lý soạn phiếu cho 3 nhà xe trong 90 ngày; dự toán vận hành khoảng 84 triệu đồng. Ngày 75 xét cho AI tự hỏi khách, chỉ khi 500 ca giữ kín đạt cổng và người có trách nhiệm ký. |
| 2. Ba việc chính | Bây giờ: người duyệt toàn bộ phiếu, xây bộ kiểm tra và thử giá. Tiếp theo: xét tự hỏi thông tin thiếu và chuẩn bị Mức 2. Sau này: chạy bóng chức năng giữ chỗ khi có dữ liệu và API. |
| 3. Cần gì | Một người trực mỗi ca, thêm một người 14 ngày Tết; một kỹ sư AI, quản lý phòng vé 4 giờ mỗi tuần, người phụ trách tuân thủ và dữ liệu được phép dùng. Dự toán 84 triệu đồng chưa gồm lương kỹ sư, tích hợp. |
| 4. Rủi ro lớn nhất | Nếu AI đoán sai chuyến hoặc ngày, khách và nhà xe mất niềm tin. Giai đoạn đầu người đọc từng phiếu; kiểm tập giữ kín và ca sai cài sẵn trước khi quyết định tăng mức tự động. |
| 5. Khi nào xem lại | Ngày 30 đo nhu cầu và thời gian duyệt; ngày 60 kiểm tra sơ bộ; ngày 75 xét cổng; ngày 90 quyết định mở rộng, sửa hoặc dừng. Khi có mô hình mới, đánh giá lại trong một tuần. |

## B · Slide

- Link hoặc file slide: ngay-23/slide-lanh-dao.pdf
- Mở slide: [Slide](slide-lanh-dao.pdf)
- Nguồn chỉnh sửa: [slide-lanh-dao.html](slide-lanh-dao.html)

## C · Tập trả lời hai câu hỏi của lãnh đạo

| Câu hỏi | Câu trả lời của tôi |
|---|---|
| Bao giờ xong? | Mốc gần nhất là ngày 21 bật Mức 0 nếu đủ điều kiện; ngày 45 có 200 ca phát triển, ngày 60 có prompt để kiểm tra sơ bộ, ngày 70 chuẩn bị 500 ca giữ kín. Ngày 75 xét Mức 1 theo toàn bộ cổng. Ngày 150 chỉ ra quyết định về Mức 2; giữ chỗ còn phụ thuộc API và chạy bóng an toàn. |
| Nếu sai thì sao? | Ngày 60 chưa đạt thì báo ngay. Ngày 75, dưới 80% ca đạt, có lỗi nghiêm trọng hoặc hơn 30% phiếu cần sửa theo cỡ mẫu quy định thì không bật Mức 1 và thu hẹp phạm vi. Nếu chưa đủ cổng, giữ Mức 0 và xét lại ngày 90 trong trần; chạm 84 triệu đồng chi phí vận hành trước ngày 90 thì dừng thử. |
