AGRIAl – BẢN CẬP NHẬT: MẬT ĐỘ RỆP, MỨC XANH/VÀNG/ĐỎ VÀ SO SÁNH CÔNG THỨC
================================================================================

PHẠM VI BẢN CẬP NHẬT
- Bỏ trang “Phân tích tổn thương lá” khỏi điều hướng và bỏ logic phân tích tỷ lệ tổn thương lá khỏi luồng đang sử dụng.
- Hệ thống mới đánh giá số rệp hiện diện, không tính số rệp chết.
- Ảnh được tải theo thí nghiệm là hồ sơ chính. Trang AI chỉ phân tích ảnh đã lưu và cập nhật kết quả vào đúng hồ sơ đó.
- Số đếm thủ công luôn được ưu tiên. Số đếm AI chỉ được đưa vào thống kê sau khi người dùng kiểm tra và xác nhận.
- Bổ sung mức xanh/vàng/đỏ theo ngưỡng do người nghiên cứu nhập cho từng thí nghiệm; không tự đặt một ngưỡng chung cho mọi cây.
- So sánh công thức theo mức giảm số rệp hiện diện, có thể hiệu chỉnh theo nhóm đối chứng không xử lý bằng công thức Henderson–Tilton.
- Mỗi nhóm công thức có trường ghi riêng liều/nồng độ, cách áp dụng và lịch áp dụng đã thử nghiệm; bảng so sánh hiển thị lại đúng thông tin người nghiên cứu đã nhập.
- Bổ sung xóa từng ảnh, xóa từng thí nghiệm, xóa toàn bộ thí nghiệm và dọn các bảng dữ liệu cũ.

CÁCH CẬP NHẬT GITHUB
1. Tải bản sao lưu ZIP từ AgriAI trước khi thay mã nguồn.
2. Mở repository GitHub đang kết nối với Streamlit Community Cloud.
3. Thay file app.py hiện tại bằng app.py trong gói cập nhật.
4. Commit changes.
5. Giữ nguyên requirements.txt hiện tại nếu đã có inference-sdk.
6. Giữ nguyên packages.txt hiện tại (nếu đang có libgl1 và libglib2.0-0 để hỗ trợ môi trường OpenCV).
7. Giữ nguyên Streamlit Secrets, đặc biệt ROBOFLOW_API_KEY.
8. Chờ Streamlit Cloud triển khai lại và xem Logs nếu có lỗi.

KHÔNG tải cơ sở dữ liệu hoặc ZIP sao lưu chứa dữ liệu nghiên cứu lên repository GitHub công khai.

LUỒNG SỬ DỤNG CHÍNH
1. Quản lý thí nghiệm: tạo thí nghiệm, cây trồng, loài rệp, thời gian theo dõi và số lần lặp dự kiến.
2. Thêm các nhóm công thức; nhóm CTRL mặc định là đối chứng không xử lý. Khi thêm nhóm, ghi mã/tỷ lệ công thức, liều/nồng độ đã thử, cách áp dụng và lịch áp dụng đúng theo đề cương.
3. Tải ảnh theo thời điểm: chọn đúng thí nghiệm, nhóm, mốc, lần lặp, mã cây và mã lá.
4. Mỗi tổ hợp lần lặp + mã cây + mã lá trong cùng nhóm và mốc được xem là một mẫu lá. Nếu có nhiều ảnh chụp nhiều góc của cùng lá, hệ thống gộp các ảnh thành một mẫu bằng trung bình số đếm; không tải các lá khác nhau trong cùng lượt với chung một mã lá.
5. Có thể bật tự động phân tích khi tải, nhưng nên để tắt nếu ảnh có rệp đen hoặc không phù hợp mô hình hiện tại.
6. Mở Thư viện ảnh để xem ảnh gốc, ảnh đánh dấu, nhập số đếm thủ công và xác nhận hoặc từ chối kết quả AI.
7. Trang Phân tích ảnh rệp chỉ chạy lại AI cho ảnh đã lưu; không tạo hồ sơ ảnh độc lập.
8. Trang Đánh giá mức độ rệp cho biết xanh/vàng/đỏ theo ngưỡng đã cấu hình và hiển thị xu hướng qua các mốc.
9. Trang So sánh công thức so sánh T0 với mốc sau xử lý, có hiệu chỉnh theo nhóm đối chứng.

CÁCH DÙNG SỐ ĐẾM
- Số đếm thủ công có độ ưu tiên cao nhất.
- Số đếm AI mặc định chưa được dùng trong thống kê. Phải mở Thư viện ảnh, kiểm tra ảnh đánh dấu và bật “Chấp nhận số đếm AI để dùng trong thống kê”.
- Nếu có số đếm thủ công cho một mẫu lá, số thủ công được ưu tiên cho toàn mẫu đó, kể cả khi có ảnh khác của cùng lá có kết quả AI.
- Mô hình Aphids–Jrichi99 đã được người dùng thử nghiệm và thấy nhận diện rệp trắng tốt hơn rệp đen. Số 0 từ mô hình không chứng minh chắc chắn ảnh không có rệp. Với rệp đen hoặc ảnh AI nhận sai, nhập số đếm thủ công và không phê duyệt số AI.
- AI chỉ đếm đối tượng mà mô hình dự đoán; không phân biệt rệp sống/chết và không kết luận số rệp chết.

MỨC XANH – VÀNG – ĐỎ
- Ngưỡng được nhập trong Quản lý thí nghiệm → Ngưỡng xanh-vàng-đỏ.
- Đơn vị là số rệp trung bình trên một mẫu lá theo phương pháp lấy mẫu của thí nghiệm.
- Xanh: dưới ngưỡng vàng.
- Vàng: từ ngưỡng vàng đến dưới ngưỡng đỏ.
- Đỏ: bằng hoặc cao hơn ngưỡng đỏ.
- Phải ghi nguồn/tài liệu và điều kiện áp dụng. Nếu chưa có ngưỡng đáng tin cậy, để trống; ứng dụng sẽ báo chưa thiết lập ngưỡng thay vì tự bịa số.
- Nếu chưa đủ số lần lặp dự kiến tại mốc đó, ứng dụng báo chưa đủ mẫu thay vì đưa ra màu kết luận.

SO SÁNH CÔNG THỨC
- Chỉ tiêu là mức giảm số rệp hiện diện, không phải tỷ lệ rệp chết.
- Công thức Henderson–Tilton: E = [1 - (T_sau/T_trước) × (C_trước/C_sau)] × 100%.
- T là số rệp trung bình ở nhóm xử lý; C là số rệp trung bình ở đối chứng không xử lý.
- E dương: giảm tương đối so với đối chứng; E bằng 0: không khác biệt tương đối; E âm: diễn biến kém hơn đối chứng.
- Nếu số đếm nền hoặc đối chứng bằng 0, phép tính tỷ lệ không xác định; ứng dụng không tự thêm số giả để tính.
- Chỉ xếp ứng viên khi nhóm xử lý và đối chứng đạt số lần lặp dự kiến tại cả T0 và mốc so sánh. Kết quả cao nhất chỉ là ứng viên, không tự động là kết luận tối ưu nếu chưa xem độ biến động và phân tích thống kê.
- Thông tin liều/cách áp dụng/lịch áp dụng hiển thị trong kết quả là dữ liệu người nghiên cứu đã nhập cho nhóm được thử; ứng dụng không tự suy diễn hay đề xuất liều mới.

XÓA DỮ LIỆU KHÔNG CẦN THIẾT
- Thư viện ảnh: có thể xóa từng hồ sơ ảnh; tệp ảnh chỉ bị xóa nếu không còn bản ghi khác tham chiếu.
- Quản lý thí nghiệm: có thể xóa một thí nghiệm cùng các nhóm, mốc và ảnh phụ thuộc.
- Dữ liệu & sao lưu → Dọn dữ liệu: có thể xóa toàn bộ thí nghiệm (nhập chính xác XOA-TOAN-BO-THI-NGHIEM), xóa bản ghi demo cũ, xóa ảnh AI độc lập cũ, xóa từng bản ghi cũ hoặc xóa toàn bộ observations cũ (nhập XOA-DU-LIEU-CU).
- Các thao tác xóa không thể hoàn tác. Luôn tải ZIP sao lưu trước khi xóa.

TƯƠNG THÍCH DỮ LIỆU CŨ
- Bản cập nhật không tự xóa bảng observations hoặc photo_analyses hiện có.
- Dữ liệu cấu trúc cũ chỉ được giữ để xuất/xóa và tương thích; không được trộn vào chỉ số mật độ rệp mới.
- Các cột cũ liên quan tỷ lệ chết/tổn thương lá có thể còn trong cơ sở dữ liệu cũ nhưng không còn được dùng trong luồng phân tích mới.
- Cơ sở dữ liệu cũ được nâng cấp bằng các cột bổ sung; không chủ động xóa dữ liệu hiện hữu.

KIỂM TRA ĐÃ THỰC HIỆN TRONG MÔI TRƯỜNG TẠO FILE
- Kiểm tra cú pháp Python bằng py_compile: đạt.
- Kiểm tra hàm gộp ảnh cùng lá, ưu tiên số đếm thủ công, phân loại xanh/vàng/đỏ, Henderson–Tilton và mẫu số bằng 0: đạt.
- Kiểm tra xóa toàn bộ thí nghiệm, bảo vệ tệp còn được bảng khác tham chiếu: đạt.
- Kiểm tra khởi tạo cơ sở dữ liệu mới và migration cơ sở dữ liệu cũ, bảo toàn bản ghi cũ và thêm mới trường ảnh AI: đạt.
- Chưa chạy giao diện Streamlit thực tế trên Streamlit Cloud trong môi trường tạo file. Sau khi cập nhật cần kiểm tra Logs và thao tác thử trên web.
