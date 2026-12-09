# 0 · Đầu vào, mục tiêu và chỉ số

Sản phẩm: trợ lý AI hỗ trợ nhân viên xử lý yêu cầu đặt vé xe khách liên tỉnh qua tin nhắn. Sản phẩm và các đầu vào được thảo luận với Đào Quang Huy; số thử nghiệm tương lai là **ước lượng**, không phải kết quả thực tế. Nguồn chính: [Day 21 của Huy](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy).

## A · Nhóm đã có gì

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9) | Chưa | Chưa có CS9 của trợ lý đặt vé | Ước lượng NV3, kiểm chứng giá và chi phí trực ca ở việc 7; không trình bày ước lượng thành doanh thu thật |
| 2 | Yêu cầu sản phẩm, phỏng vấn | Có | [Đặc tả Day 21](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy/blob/main/ngay-21/1-task.md) nêu 7 trường và các ca biên; chưa có phỏng vấn nhà xe | Dùng đặc tả cho việc 2–4; phỏng vấn ở việc 7 |
| 3 | Kết quả đánh giá, rủi ro, chạy thử | Có | [Phân tích Day 21](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy/blob/main/ngay-21/4-analysis.md): v1 đạt 16/24 ca, 94,0% trường, 4 lỗi nghiêm trọng; chưa có thử nghiệm thực | Làm nền cho cổng chất lượng; việc 3 tạo dữ liệu vận hành thử |
| 4 | Bộ đề chuẩn và cổng phát hành | Có | [Bộ đề Day 21](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy/blob/main/ngay-21/2-dataset.csv) có 27 ca; [rubric](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy/blob/main/ngay-21/3-rubric.md) định nghĩa lỗi nghiêm trọng | Bộ đề còn nhỏ; việc 1 tạo bộ phát triển và tập kiểm tra giữ kín |
| 5 | Phân loại rủi ro và dữ liệu cá nhân | Chưa | Chưa có hồ sơ cho việc xử lý tin nhắn thật | Việc 5 xác định căn cứ xử lý, vai trò, thời hạn lưu và nghĩa vụ theo từng mức trước khi dùng |
| 6 | Giám sát và lịch xử lý sự cố | Chưa | Chưa có số theo dõi trên nhà xe thực | Việc 6 tạo nhật ký và giám sát; lịch quyết định ở file rà soát |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: số yêu cầu được ghi đúng tuyến, ngày, số vé và phản hồi trong 10 phút, tính mỗi tuần cho từng nhà xe.
- Chỉ số đầu vào 1: tỷ lệ trường trích đúng trên tập đánh giá giữ kín, mục tiêu tối thiểu 95% ở cổng Mức 1.
- Chỉ số đầu vào 2: tỷ lệ phiếu gửi mà không sửa; kiểm thêm 50 phiếu mỗi tuần vì không sửa chưa chắc đúng.
- Chỉ số đầu vào 3: trung vị phút từ tin đầu đến phản hồi đầu tiên, mỗi yêu cầu trong giờ trực 6h–23h; so với lịch sử 4 tuần trước khi dùng AI.
