# 4 · Rà soát và khám nghiệm trước

Quy ước ngày 0 là 14/12/2026. Mọi quyết định lên mức phụ thuộc kết quả, chữ ký và các điều kiện cần, không chỉ lịch.

## A · Lịch rà soát

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 (13/01/2027) | ≥ 500 yêu cầu đầu; ≥ 50% phiếu không sửa, ≥ 99% lượt có nhật ký, 0 lỗi nghiêm trọng tới khách; đo lượng yêu cầu và phút duyệt | Có lỗi nghiêm trọng thì dừng điều tra; lượng < 30 yêu cầu/nhà xe/ngày thì xem lại thời hạn và mẫu; duyệt > 2 phút thì tính lại chi phí | Trưởng nhóm sản phẩm |
| Ngày 60 (12/02/2027) | Sơ bộ trên ≥ 200 ca phát triển: ≥ 85% ca đạt, 0 lỗi nghiêm trọng; sửa < 15% trên ≥ 500 yêu cầu thật; chi phí ≤ 60 triệu đ | Chưa đạt thì báo ngay, duy trì Mức 0 và điều chỉnh; đạt vẫn phải đợi đủ điều kiện ngày 75 | Trưởng nhóm sản phẩm và quản lý phòng vé |
| Ngày 90 (14/03/2027) | Đã bật: khiếu nại < 1%, 0 tin bịa giá hoặc nhận đã đặt; chưa bật: kiểm lại đầy đủ cổng 500 ca; nếu đã sửa prompt sau lần đánh giá thì dùng tập giữ kín mới. Cả hai: ≥ 3/10 nhà xe đồng ý ≥ 1.000 đ, vận hành ≤ 84 triệu đ | Đã bật và đạt thì xem xét mở rộng; chưa bật và đủ cổng thì bật; chưa đạt thì giữ hoặc dừng theo ngưỡng, không vượt trần | Giám đốc sản phẩm |
| Có mô hình mới hoặc mô hình cũ ngừng | Trong 1 tuần chạy ≥ 500 ca giữ kín: không giảm quá 2 điểm % ca đạt, 0 lỗi nghiêm trọng mới, không hồi quy nhóm adversarial; xem giá | Chỉ đổi khi đạt và chi phí chấp nhận được; nếu thay thế không đạt thì lùi mức | Kỹ sư AI kiểm, trưởng nhóm sản phẩm quyết |
| Giá mô hình thay đổi | Tính lại biên Mức 2 so với ngưỡng 60% | Dưới 60% thì xem lại giá hoặc chi phí; chỉ giảm duyệt nếu cổng an toàn cho phép | Trưởng nhóm sản phẩm |
| Có tính năng đối thủ tương tự | Đối chiếu trên bộ đề: field accuracy ≥ 90% và giá miễn phí là tín hiệu cần xem lại | Chấm lại nguy cơ bị nuốt, so sánh tổng chi phí và tích hợp trước khi mua | Giám đốc sản phẩm |
| Có quy định mới hoặc hạn tuân thủ | 100% nghĩa vụ áp dụng có bằng chứng trước hạn 30 ngày | Nếu còn thiếu, đưa vào việc bắt buộc và dừng hoặc lùi phù hợp đến khi đủ | Phụ trách tuân thủ đề xuất, giám đốc sản phẩm quyết |

## B · Khám nghiệm trước (ở nhà)

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Nhà xe thử miễn phí nhưng không trả tiền, hoặc nhu cầu thực tế thấp hơn ước lượng nên chi phí trực ca không được bù | Việc tầng Bây giờ | Việc 7, dòng 1 và điều kiện giá ở dòng 8 tầng Bây giờ; đo lượng thực ở ngày 30 |
| 2 | Bộ đề không đại diện cho tin thật: AI nhận sai ngày hoặc tuyến, người duyệt bỏ sót và nhà xe mất niềm tin | Điều kiện dừng | Dòng 5 và 8 tầng Bây giờ: tập giữ kín, ngưỡng lỗi, dừng lên mức; việc 6 đo ca sai cài sẵn |
| 3 | Nhà xe không cấp quyền API, dữ liệu chưa đủ điều kiện hoặc thiếu người trực khiến kế hoạch không thể triển khai | Việc tầng Bây giờ | Dòng 6 tầng Bây giờ yêu cầu xác minh dữ liệu và nhân sự; dòng 8 tầng Sau này nêu điều kiện API |

Nguy cơ nền tảng lớn cung cấp tính năng tương tự tiếp tục được theo dõi trong lịch sự kiện.
