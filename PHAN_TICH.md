# Phân tích và thiết kế: tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Nhập tiền gửi và lãi suất | Tiền gửi (str -> int, từ 1.000.000 đến 10.000.000.000), Lãi suất (str -> int điểm cơ bản, từ 0 đến 20, tối đa 2 chữ số thập phân) | Đã lưu: gửi <tiền>, lãi <lãi>%/năm. | Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000 hoặc Lỗi: Lãi suất phải từ 0 đến 20 (%/năm), tối đa 2 chữ số thập phân |
| 2. Số dư sau n tháng | Số tháng (str -> int, từ 1 đến 600) | Sau <n> tháng: <tiền> | Chưa nhập ở chức năng 1: Chưa nhập tiền gửi và lãi suất (chức năng 1).<br>Nhập sai tháng: Lỗi: Số tháng phải là số nguyên từ 1 đến 600 |
| 3. Số tháng để đạt mục tiêu | Số tiền mục tiêu (str -> int, từ 1.000.000 đến 10.000.000.000) | Cần <k> tháng để đạt <tiền>. (k = 0 nếu mục tiêu <= tiền gửi) | Chưa nhập ở chức năng 1: Chưa nhập tiền gửi và lãi suất (chức năng 1).<br>Mục tiêu sai: Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000<br>Lãi 1 tháng = 0: Lỗi: Số dư không tăng, không bao giờ đạt mục tiêu<br>Cần > 600 tháng: Lỗi: Cần hơn 600 tháng để đạt mục tiêu |
| 4. Bảng số dư cuối mỗi năm | Số năm (str -> int, từ 1 đến 50) | Từng dòng Năm <i>: <tiền> với i từ 1 đến years | Chưa nhập ở chức năng 1: Chưa nhập tiền gửi và lãi suất (chức năng 1).<br>Nhập sai năm: Lỗi: Số năm phải là số nguyên từ 1 đến 50 |
| 5. Thoát / Lựa chọn sai | Lựa chọn menu (str) | Cảm ơn quý khách đã sử dụng dịch vụ Techcombank! | Ngoài 1–5: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình

1. Khởi tạo principal = None, rate_bp = None.
2. Lặp vô hạn:
   - In menu chính (show_menu()) và đọc choice.
   - Nếu choice == "5": in lời chào tạm biệt và thoát vòng lặp.
   - Nếu choice == "1": đọc và kiểm tra tiền gửi (parse_money) và lãi suất (parse_rate); hợp lệ thì cập nhật principal, rate_bp và in xác nhận, nếu ValueError thì in Lỗi: <thông báo>.
   - Nếu choice không thuộc "2", "3", "4": in thông báo lựa chọn không hợp lệ và quay lại menu.
   - Nếu principal is None hoặc rate_bp is None: in Chưa nhập tiền gửi và lãi suất (chức năng 1). và quay lại menu.
   - Thực hiện chức năng tương ứng (2: balance_after, 3: months_to_reach, 4: yearly_table); bắt ValueError nếu có và in Lỗi: <thông báo>.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| balance_after | months <= 0 -> trả về principal | Tính interest = principal * rate_bp // 120000, gọi balance_after(principal + interest, rate_bp, months - 1) | Tham số months giảm 1 sau mỗi lần gọi nên chắc chắn chạm <= 0 sau đúng months bước. |
| months_to_reach | 1) principal >= target -> trả về months<br>2) months >= 600 -> báo ValueError("Cần hơn 600 tháng để đạt mục tiêu")<br>3) interest <= 0 -> báo ValueError("Số dư không tăng, không bao giờ đạt mục tiêu") | Gọi months_to_reach(principal + interest, rate_bp, target, months + 1) | Nếu lãi <= 0 thì dừng ngay ở bước hiện tại (không đệ quy vô hạn). Nếu lãi > 0, biến months tăng thêm 1 mỗi bước nên chắc chắn chạm principal >= target hoặc chạm ngưỡng 600. |
| yearly_table | years <= 0 -> trả về [] | Tính số dư cuối năm tiếp theo next_balance = balance_after(principal, rate_bp, 12), trả về [next_balance] + yearly_table(next_balance, rate_bp, years - 1) | Tham số years giảm 1 sau mỗi lần gọi (tối đa 50 năm) nên chắc chắn chạm <= 0 và dừng. |

## 4. Độ sâu đệ quy và giới hạn 600 tháng

- months_to_reach cần tối đa **601 tầng gọi** (từ months = 0 đến months = 600, khi kiểm tra months >= MAX_MONTHS sẽ dừng và báo lỗi).
- Python mặc định giới hạn độ sâu ngăn xếp đệ quy (sys.getrecursionlimit()) là **1000** khung gọi. Việc giới hạn MAX_MONTHS = 600 đảm bảo số tầng gọi tối đa luôn nhỏ hơn nhiều so với ngưỡng 1000, tránh lỗi RecursionError ngay cả khi mục tiêu quá lớn so với tiền gửi và lãi suất.
