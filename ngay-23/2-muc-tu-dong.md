# 3 · Mức tự động và cổng đánh giá

Việc chính là trích 7 trường từ yêu cầu đặt vé và chuẩn bị câu trả lời. Người trực do nhóm bố trí, phòng vé nhà xe vẫn chịu trách nhiệm chốt vé. Các số chi phí và tỷ lệ duyệt là ước lượng; cần đo lại trên dữ liệu thật. Lỗi nghiêm trọng theo [rubric Day 21](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy/blob/main/ngay-21/3-rubric.md).

Với 0 lỗi trên n ca, quy tắc ba cho cận trên 95% xấp xỉ 3/n; không khẳng định xác suất lỗi thật chắc chắn bằng 0. Cần mẫu độc lập, thích hợp và theo dõi riêng nhóm rủi ro. Để đặt cổng Mức 1, dùng kết quả [Day 21 v1](https://github.com/DaoHuyPJ/K5-Track1-Day21-2A202603642-DaoQuangHuy/blob/main/ngay-21/4-analysis.md) làm điểm xuất phát: 16/24 ca đạt (66,7%), độ đúng trường 94,0% và 4 lỗi nghiêm trọng. Đây là số của thử nghiệm trước, không phải kết quả tập giữ kín dự kiến.

## A · Bốn mức tự động của sản phẩm

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Soạn phiếu và phản hồi nháp, chưa gửi khách | Đọc, sửa và quyết định gửi mọi phiếu; nhà xe chốt vé | Không cần: điểm xuất phát | Có quyền xử lý dữ liệu, thông báo thích hợp, nhật ký che thông tin; người trực được hướng dẫn, phụ trách tuân thủ xác minh trước khi chạy | 100% | Nhân viên trực nhóm |
| Mức 1 · Hỗ trợ có duyệt | Tự gửi câu hỏi trường thiếu hoặc từ chối theo mẫu; tóm tắt vẫn để nháp | Duyệt toàn bộ tóm tắt và ca cờ; kiểm mẫu 10% tin tự gửi | ≥ 500 ca tin thật giữ kín: ≥ 85% ca đạt, ≥ 95% trường đúng, 0 lỗi nghiêm trọng (cận trên 95% khoảng 0,6%); để so sánh, Day 21 v1 đạt 16/24 ca, đúng 94,0% trường và có 4 lỗi nghiêm trọng; sửa < 15% trên ≥ 500 yêu cầu Mức 0; người xác nhận: trưởng nhóm sản phẩm và quản lý phòng vé cùng ký | Tập giữ kín tách tập sửa prompt; cờ chuyển người, nút tắt; xác minh nghĩa vụ cho tin tự gửi; người trực 6h–23h | 65% | Nhân viên trực; trưởng nhóm kiểm mẫu |
| Mức 2 · Tự động một phần | Tự gửi tóm tắt và tạo phiếu nháp khi đủ trường, chuyển ca cờ | Xử lý ngoại lệ, kiểm mẫu; nhà xe vẫn chốt vé và thu tiền | ≥ 1.000 ca giữ kín: trường đúng ≥ 97%, trạng thái đúng ≥ 95%, 0 lỗi nghiêm trọng (cận trên 95% khoảng 0,3%); khiếu nại < 1% trong 4 tuần; người duyệt bắt ≥ 90% ca sai; người xác nhận: trưởng nhóm sản phẩm và phụ trách tuân thủ ký | Có nhật ký, giám sát theo giờ, nút dừng và phân loại đã xác minh; có người tiếp nhận ca chuyển | 20% | Nhân viên trực và trưởng nhóm |
| Mức 3 · Tự động có giám sát | Tự đề xuất rồi giữ chỗ qua API trên tuyến đủ điều kiện | Theo dõi, xử lý ngoại lệ, đối soát và dừng hệ thống khi cần | Trước bật: chạy bóng ≥ 3.000 ca không đề xuất sai tuyến, ngày, số vé (cận trên 95% khoảng 0,1%); sau bật có đối chứng ≥ 8 tuần, hủy và khiếu nại không cao hơn quá 0,5 điểm %; người xác nhận: giám đốc sản phẩm và chủ nhà xe ký | Có API, dữ liệu chỗ còn, đối soát và đánh giá lại rủi ro giao dịch; nhân viên giữ chỗ thật trong chạy bóng | 5% | Người giám sát vận hành |

Cổng Mức 3 gồm kiểm tra trước bật và theo dõi sau bật. Tỷ lệ duyệt lấy theo số yêu cầu, nhóm cần đo lại; các ca cần duyệt và kiểm mẫu phải tính không trùng nhau. Mức 1 ước tính 65% từ khoảng 58% ca hoàn chỉnh của bộ Day 21, khoảng 4% mẫu ở phần còn lại và 3% ca cờ; bộ đề không đại diện lưu lượng thực. Nếu điều chỉnh prompt sau khi xem kết quả cổng, cần tập giữ kín mới cho lần xét lại.

## B · Số đầu vào để tính chi phí mỗi việc

- Chi phí mô hình mỗi việc: 120
- Chi phí hạ tầng, công cụ khác mỗi việc: 150
- Số phút mỗi lần duyệt: 1
- Chi phí một giờ của người duyệt: 45.000
- Doanh thu hoặc giá trị mỗi việc: 1.200
- Nguồn các số trên: ước lượng chung, chưa có CS9; một việc là một yêu cầu; mô hình và hạ tầng 270 đ/yêu cầu, 1 phút duyệt và 45.000 đ/giờ cần đo thực tế; giá 1.200 đ cần kiểm chứng với nhà xe.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 1.020 | 15% |
| Mức 1 | 65% | 758 | 37% |
| Mức 2 | 20% | 420 | 65% |
| Mức 3 | 5% | 308 | 74% |

Bảng C là mô hình đơn vị dựa trên phút duyệt, không phản ánh giờ trực rỗi. Với thử nghiệm miễn phí: 17 giờ/ngày × 90 ngày cộng một người tăng cường 17 giờ/ngày × 14 ngày = 1.768 giờ; × 45.000 đ = 79,56 triệu đ. Chi phí mô hình và hạ tầng 270 đ × 180 yêu cầu/ngày × 90 ngày ≈ 4,37 triệu đ. Tổng ước tính gần **84 triệu đ**, chưa gồm lương kỹ sư và tích hợp, không cộng thêm tiền duyệt theo phút lần nữa. Đây là dự toán, không phải tổng lỗ tối đa chắc chắn.

- Kết luận từ bảng C: Nhóm đặt mục tiêu biên đơn vị ≥ 60%; Mức 2 đạt ước tính 65% nếu công suất đủ để chi phí phút duyệt là phù hợp, còn Mức 0 và 1 chưa đạt. Không suy ra khả năng sinh lời ở quy mô thử. Khi giá chỉ 1.000 đ, Mức 2 biên 58%; giảm duyệt xuống 15% chỉ được xem xét sau cổng an toàn, không đạt thì cần điều chỉnh giá hoặc quy mô.
