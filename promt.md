Mục lục điều chỉnh  

CHƯƠNG 1. TỔNG QUAN
1.1. Bối cảnh và tính cấp thiết của đề tài
1.2. Mục tiêu nghiên cứu
1.2.1. Mục tiêu tổng quát
1.2.2. Mục tiêu đồ án chuyên ngành
1.3. Đối tượng và phạm vi nghiên cứu
1.3.1. Đối tượng nghiên cứu
1.3.2. Phạm vi nghiên cứu
CHƯƠNG 2. CƠ SỞ LÝ THUYẾT
2.1. Quy trình CI/CD
2.2. An ninh chuỗi cung ứng phần mềm
2.3. Cơ sở hệ điều hành và môi trường container
2.4. Các khung chuẩn bảo mật chuỗi cung ứng
2.5. Các phương pháp xác minh tĩnh
2.6. Các phương pháp giám sát động
CHƯƠNG 3. TỔNG QUAN CÔNG NGHỆ
3.1. Nền tảng CI/CD và môi trường thực thi
3.1.1. GitLab CI/CD và GitLab Runner
3.1.2. Docker
3.2. Công nghệ giám sát runtime
3.2.1. eBPF
3.2.2. Tetragon
3.3. Công nghệ xác minh chuỗi cung ứng phần mềm
3.3.1. Syft
3.3.2. in-toto
3.3.3. Sigstore và Cosign
3.4. Công nghệ phát triển và vận hành hệ thống
3.4.1. Go
3.4.2. systemd
3.5. Khảo sát và đánh giá các giải pháp liên quan
3.5.1. Các giải pháp hiện có
3.5.2. So sánh và đánh giá
CHƯƠNG 4. PHÂN TÍCH HỆ THỐNG
4.1. Phân tích bài toán
4.1.1. Đặc điểm và những thách thức của môi trường build
4.1.2. Bài toán thu thập và liên kết dữ liệu
4.1.3. Bài toán xác minh tính toàn vẹn của quá trình build
4.2. Mô hình mối đe dọa
4.2.1. Tài sản và tác nhân đe dọa
4.2.2. Giả định và ranh giới tin cậy
4.2.3. Bề mặt và kịch bản tấn công
4.3. Phân tích yêu cầu hệ thống
4.3.1. Yêu cầu chức năng
4.3.2. Yêu cầu phi chức năng
CHƯƠNG 5. THIẾT KẾ HỆ THỐNG
5.1. Kiến trúc tổng thể
5.1.1. Các thành phần của hệ thống
5.1.2. Luồng hoạt động của hệ thống
5.2. Cơ chế thu thập dữ liệu
5.2.1. Thu thập dữ liệu CI/CD
5.2.2. Thu thập dữ liệu runtime
5.2.3. Thu thập dữ liệu phục vụ xác minh tĩnh
5.3. Mô hình Runtime Build Evidence
5.3.1. Cấu trúc tổng thể của mô hình
5.3.2. Định danh build và phạm vi thực thi
5.3.3. Mô hình dữ liệu hành vi runtime
5.3.4. Mô hình biểu diễn tính đầy đủ và bất định
5.4. Cơ chế liên kết dữ liệu
5.4.1. Liên kết dữ liệu CI/CD và môi trường thực thi
5.4.2. Liên kết sự kiện runtime và build job
5.4.3. Liên kết bằng chứng runtime và artifact
5.4.4. Xử lý các trường hợp liên kết không xác định
5.5. Build Security Policy
5.5.1. Cấu trúc chính sách
5.5.2. Các quy tắc chính sách
5.5.3. Cơ chế đánh giá quy tắc
5.6. Cơ chế bảo vệ hệ thống kiểm chứng
5.6.1. Phân tách đặc quyền và cô lập thành phần
5.6.2. Bảo vệ dữ liệu và bằng chứng
5.6.3. Kiểm soát dữ liệu đầu vào và tài nguyên
5.7. Cơ chế đánh giá và báo cáo
5.7.1. Tổng hợp kết quả đánh giá
5.7.2. Mô hình báo cáo kết quả
CHƯƠNG 6. HIỆN THỰC HỆ THỐNG
6.1. Tổ chức mã nguồn
6.2. Các thành phần hệ thống
6.2.1. Thành phần điều phối
6.2.2. Thành phần thu thập và xử lý dữ liệu runtime
6.2.3. Thành phần tiếp nhận và xử lý dữ liệu artifact
6.2.4. Thành phần đánh giá và báo cáo
6.3. Các cơ chế bảo vệ
6.3.1. Kiểm soát đặc quyền và cô lập tiến trình
6.3.2. Bảo vệ dữ liệu và bằng chứng
6.3.3. Kiểm tra đầu vào và giới hạn tài nguyên
6.4. Cấu hình và tích hợp hệ thống
CHƯƠNG 7. KIỂM THỬ HỆ THỐNG
7.1. Mục tiêu và phạm vi kiểm thử
7.2. Môi trường và phương pháp kiểm thử
7.2.1. Môi trường kiểm thử
7.2.2. Phương pháp và tiêu chí đánh giá
7.3. Kiểm thử tự động
7.3.1. Kiểm thử xử lý dữ liệu
7.3.2. Kiểm thử liên kết dữ liệu
7.3.3. Kiểm thử đánh giá chính sách
7.4. Kiểm thử end-to-end
7.4.1. Kịch bản build thông thường
7.4.2. Kịch bản build vi phạm chính sách
7.5. Kết quả và đánh giá
CHƯƠNG 8. TỔNG KẾT VÀ ĐỊNH HƯỚNG PHÁT TRIỂN
8.1. Kết quả đạt được
8.2. Hạn chế
8.3. Định hướng phát triển

