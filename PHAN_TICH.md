# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | Lựa chọn 1 hoặc 2 (str) | In danh sách theo thứ tự ban đầu hoặc theo doanh số giảm dần | Chưa có nhân viên nào. |
| 2 (2 thao tác) | Lựa chọn (str), mã nhân viên (str), doanh số cộng thêm (chuỗi số nguyên dương) | In thông tin nhân viên đã cập nhật hoặc đã xóa và số nhân viên còn lại | Lỗi: Không có nhân viên NV09; Lỗi: Doanh số phải là số nguyên dương |
| 3 | Không cần nhập thêm | In nhân viên có doanh số cao nhất và thấp nhất | Chưa có nhân viên nào. Nếu doanh số bằng nhau thì lấy người đứng trước |
| 4 (2 thống kê) | Lựa chọn (str), ngưỡng KPI (chuỗi số nguyên dương) nếu chọn đếm KPI | In số nhân viên đạt KPI hoặc doanh số trung bình với một chữ số thập phân | Lỗi: Ngưỡng KPI phải là số nguyên dương; Chưa có nhân viên nào. |
| Menu chính, menu phụ | Lựa chọn (str) | Thực hiện chức năng tương ứng. Chọn 5 thì thoát chương trình | Menu chính: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. Menu phụ: Lựa chọn không hợp lệ. |

## 2. Luồng chương trình

1. Khởi tạo danh sách nhân viên bằng hàm `make_staff()`.
2. Sử dụng vòng lặp `while True` để hiển thị menu và cho người dùng nhập lựa chọn.
3. Kiểm tra lựa chọn của người dùng:
   - Chọn 1: Hiển thị bảng doanh số theo thứ tự ban đầu hoặc xếp hạng giảm dần.
   - Chọn 2: Tìm nhân viên theo mã để cộng doanh số hoặc xóa nhân viên.
   - Chọn 3: Duyệt danh sách để tìm nhân viên có doanh số cao nhất và thấp nhất.
   - Chọn 4: Đếm số nhân viên đạt KPI hoặc tính doanh số trung bình.
   - Chọn 5: In thông báo tạm biệt và dùng `break` để kết thúc vòng lặp.
   - Nhập sai: In thông báo lỗi.
4. Sử dụng `try/except` để xử lý lỗi dữ liệu nhập, tránh chương trình bị dừng đột ngột.
5. Sau khi thực hiện xong chức năng, chương trình quay lại menu chính cho đến khi người dùng chọn thoát.

## 3. Xếp hạng: sort() hay sorted()

| Tiêu chí | sort() | sorted() |
|---|---|---|
| Cách hoạt động | Sắp xếp trực tiếp danh sách ban đầu | Tạo danh sách mới đã được sắp xếp |
| Thay đổi danh sách gốc | Có | Không |
| Giá trị trả về | None | Danh sách mới |
| Thời gian xấu nhất | O(n log n) | O(n log n) |
| Bộ nhớ phụ xấu nhất trong Python | O(n) | O(n) |

Trong bài này em sử dụng `sorted()` vì đề bài yêu cầu xếp hạng doanh số nhưng không được làm thay đổi thứ tự của danh sách nhân viên ban đầu.

Sử dụng `key=lambda s: s[2]` để lấy doanh số của từng nhân viên làm tiêu chí sắp xếp và `reverse=True` để sắp xếp từ cao xuống thấp.

Khi hai nhân viên có doanh số bằng nhau, `sorted()` vẫn giữ nguyên thứ tự xuất hiện ban đầu của họ.

Nhược điểm của `sorted()` là cần tạo thêm một danh sách mới chứa n tham chiếu đến các nhân viên, nên cần thêm bộ nhớ.

## 4. Cao nhất và thấp nhất trong một lượt

Đầu tiên kiểm tra danh sách có rỗng hay không. Nếu rỗng thì trả về `(None, None)`.

Nếu danh sách có nhân viên, lấy nhân viên đầu tiên làm giá trị ban đầu cho cả `best` và `worst`.

Sau đó sử dụng một vòng lặp để duyệt danh sách:

- Nếu doanh số đang xét lớn hơn doanh số của `best` thì cập nhật `best`.
- Nếu doanh số đang xét nhỏ hơn doanh số của `worst` thì cập nhật `worst`.
- Nếu doanh số bằng nhau thì không cập nhật, giữ lại nhân viên đứng trước.

Sau khi duyệt hết danh sách, trả về `best` và `worst`.

### Chạy tay với dữ liệu mẫu

| Lượt duyệt | Nhân viên đang xét | Doanh số | Cao nhất | Thấp nhất |
|---|---|---:|---|---|
| 1 | NV01 | 120 | NV01 (120) | NV01 (120) |
| 2 | NV02 | 95 | NV01 (120) | NV02 (95) |
| 3 | NV03 | 150 | NV03 (150) | NV02 (95) |
| 4 | NV04 | 95 | NV03 (150) | NV02 (95) |
| 5 | NV05 | 60 | NV03 (150) | NV05 (60) |

Kết quả:

- Cao nhất: NV03 - Lê Phong - 150 triệu.
- Thấp nhất: NV05 - Đỗ Khoa - 60 triệu.

### So sánh độ phức tạp

| Cách | Big-O thời gian (xấu nhất) | Bộ nhớ phụ (xấu nhất) |
|---|---|---|
| Một lượt duyệt | O(n) | O(1) |
| Sắp xếp rồi lấy đầu, cuối bằng sorted() | O(n log n) | O(n) |

Trong đó n là số lượng nhân viên trong danh sách.

Em chọn cách duyệt một lượt vì chỉ cần tìm nhân viên có doanh số cao nhất và thấp nhất, không cần sắp xếp toàn bộ danh sách. Cách này nhanh hơn và tiết kiệm bộ nhớ hơn khi số lượng nhân viên lớn.