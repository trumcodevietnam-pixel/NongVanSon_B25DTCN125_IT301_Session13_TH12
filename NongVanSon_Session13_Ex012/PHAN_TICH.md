# Phân tích và thiết kế: lượt dùng mã khuyến mãi Xanh SM

## 1. Phân tích Input / Output

| Hàm / phương thức | Đầu vào | Giá trị trả về và trường hợp đặc biệt |
|---|---|---|
| `normalize(text)` (có sẵn) | `text: str` | Trả chuỗi đã bỏ khoảng trắng ở hai đầu và chuyển thành chữ hoa. Ví dụ `" kh001 "` thành `"KH001"`. |
| `PromoBook.__init__()` | Không có tham số ngoài `self` | Không trả giá trị. Tạo `codes` là `dict` lưu mã và lượt còn; `used` là `set` lưu cặp khách-mã; `lock` bảo vệ thao tác cập nhật đồng thời trong các luồng của cùng tiến trình. |
| `add_code(code, max_uses)` | `code: str`, `max_uses: int` | Trả `str`. Mã mới và lượt >= 1: `Đã thêm mã XANH50 (2 lượt)`. Mã đã tồn tại sau chuẩn hóa: `Mã đã tồn tại: XANH50`, không ghi đè. Lượt < 1: `Số lượt không hợp lệ: 0`, không thêm mã. Kiểm tra mã trùng trước kiểm tra lượt. |
| `use(customer, code)` | `customer: str`, `code: str` | Trả `str`. Nếu mã không có: `Mã không tồn tại: TET2026`. Nếu cặp khách-mã đã có: `KH001 đã dùng mã XANH50`. Nếu mã còn 0 lượt: `Mã XANH50 đã hết lượt`. Nếu hợp lệ: giảm đúng 1 lượt, thêm cặp vào `used`, rồi trả `Áp dụng XANH50 cho KH001 (còn 1 lượt)`. Mọi trường hợp bị từ chối giữ nguyên cả hai cấu trúc dữ liệu. |
| `remaining(code)` | `code: str` | Trả `int`: số lượt còn lại sau chuẩn hóa; trả `-1` nếu mã không tồn tại. |

Các đầu vào chuỗi được chuẩn hóa trước khi tra cứu, nên khác biệt chữ hoa/chữ thường và khoảng trắng hai đầu không tạo ra mã hoặc khách hàng mới. Bài quy định chuỗi hợp lệ; không xử lý đầu vào sai kiểu như `None`.

## 2. Thiết kế cấu trúc dữ liệu

- `codes: dict[str, int]`: khóa là mã khuyến mãi đã chuẩn hóa, giá trị là số lượt còn. Tra cứu và cập nhật trung bình O(1), nên `remaining()` không phải duyệt danh sách mã.
- `used: set[tuple[str, str]]`: mỗi phần tử là `(customer, code)` đã dùng thành công. Kiểm tra `usage in used` trung bình O(1), không phải duyệt khách.
- Cần tuple vì một lượt dùng được nhận diện bởi **hai thành phần cùng lúc**: khách và mã. Tuple giữ thứ tự hai thành phần, có thể băm khi các phần tử là chuỗi bất biến, do đó dùng được làm phần tử của `set`. Nếu chỉ lưu khách thì sẽ chặn nhầm khách dùng mã khác; nếu chỉ lưu mã thì không xác định được khách nào đã dùng.
- Dùng `set` loại bỏ tự động cặp trùng. Dùng `dict` và `set` không cần `collections`.
- `Lock` giữ phần kiểm tra và hai cập nhật trong `use()` thành một vùng tới hạn đối với các luồng trong cùng tiến trình. Khi triển khai nhiều tiến trình hoặc nhiều máy chủ, cần thay bằng giao dịch/cập nhật có điều kiện nguyên tử ở cơ sở dữ liệu; khóa Python không đồng bộ giữa các tiến trình.

## 3. Chạy tay kịch bản trong tệp

**Lưu ý:** Đề yêu cầu chạy tay sáu lệnh `use`, nhưng đoạn `if __name__ == "__main__"` được cung cấp thực tế có **năm** lời gọi `use`. Bảng dưới đây ghi đủ cả năm lời gọi có trong mã, không tự thêm lệnh làm thay đổi kịch bản.

| Lệnh | Lượt còn lại XANH50 sau lệnh | Tập `(khách, mã)` đã dùng sau lệnh | Thông báo |
|---|---:|---|---|
| `use("KH001", "XANH50")` | 1 | `{("KH001", "XANH50")}` | `Áp dụng XANH50 cho KH001 (còn 1 lượt)` |
| `use("kh001", " xanh50")` | 1 | `{("KH001", "XANH50")}` | `KH001 đã dùng mã XANH50` |
| `use("KH002", "XANH50")` | 0 | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `Áp dụng XANH50 cho KH002 (còn 0 lượt)` |
| `use("KH003", "XANH50")` | 0 | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `Mã XANH50 đã hết lượt` |
| `use("KH003", "TET2026")` | 0 | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `Mã không tồn tại: TET2026` |

Lệnh bị từ chối không thêm cặp vào `used` và không trừ lượt. Mã `TET2026` không tồn tại nên kiểm tra này được thực hiện trước các kiểm tra còn lại.

## 4. Vì sao thứ tự kiểm tra trong `use()` quan trọng?

Thứ tự được cài đặt đúng theo đề:

1. Mã có tồn tại không?
2. Cặp `(customer, code)` đã được sử dụng chưa?
3. Mã còn lượt không?

Ví dụ mã `A` có 1 lượt. `KH1` dùng `A` thành công, làm số lượt còn 0 và lưu `("KH1", "A")`. Khi `KH1` gửi lại yêu cầu `A`, kết quả theo thứ tự yêu cầu là `KH1 đã dùng mã A`. Nếu kiểm tra hết lượt trước kiểm tra khách đã dùng, hệ thống sẽ trả `Mã A đã hết lượt`. Hai kết quả khác nhau dù trạng thái dữ liệu không đổi. Đề yêu cầu ưu tiên lý do khách đã dùng.

## 5. Nếu dùng list cho từng mã

Trong bộ tải 100.000 yêu cầu của đề, 60.000 khách đầu tiên được ghi nhận. Nếu danh sách khách của mã được dò tuyến tính:

- 60.000 lượt đầu để thêm khách mới cần khoảng `0 + 1 + ... + 59.999 = 1.799.970.000` phép so sánh.
- 20.000 yêu cầu tiếp theo là khách mới nhưng mã đã hết lượt; do kiểm tra khách đã dùng trước, mỗi yêu cầu phải dò 60.000 phần tử: `20.000 × 60.000 = 1.200.000.000` phép so sánh.
- 20.000 yêu cầu cuối lặp lại các khách đầu tiên (vị trí từ 0 đến 19.999), cần khoảng `1 + 2 + ... + 20.000 = 200.010.000` phép so sánh.

Tổng khoảng **3.199.980.000, tức xấp xỉ 3,2 tỷ phép so sánh** trong thứ tự kiểm tra của đề. Đây là ước lượng theo đúng chuỗi yêu cầu test; dùng `set` thay thế việc dò tuyến tính bằng tra cứu băm O(1) trung bình.

## 6. Kịch bản riêng: ba khách, hai lượt và khách dùng lại

Tạo mã `TET` có 2 lượt. Dự đoán trước khi chạy:

| Thứ tự | Lệnh | Dự đoán thông báo | Lượt còn sau lệnh |
|---:|---|---|---:|
| 1 | `use("KH01", "TET")` | `Áp dụng TET cho KH01 (còn 1 lượt)` | 1 |
| 2 | `use("KH02", "TET")` | `Áp dụng TET cho KH02 (còn 0 lượt)` | 0 |
| 3 | `use("kh01", " tet ")` | `KH01 đã dùng mã TET` | 0 |
| 4 | `use("KH03", "TET")` | `Mã TET đã hết lượt` | 0 |

Kết quả chạy thật trùng bốn dự đoán. Lượt dùng lại của `KH01` bị nhận diện là trùng trước khi xét hết lượt; `KH03` là khách mới nên nhận thông báo hết lượt. Không yêu cầu nào bị từ chối làm thay đổi dữ liệu.

## 7. Bộ dữ liệu thử và đối chiếu

Các kết quả mong đợi được tính từ trạng thái ban đầu của từng test. Cột chạy thật được đối chiếu bằng `pytest -q` và chạy kịch bản riêng ở mục 6.

| Đầu vào / trường hợp | Kết quả mong đợi (tính tay) | Kết quả chạy thật |
|---|---|---|
| Thêm `XANH50, 2`; thêm lại ` xanh50, 9`; thêm `SANBAY, 0` | Thêm thành công 2 lượt; báo mã tồn tại; báo lượt không hợp lệ; `remaining("XANH50") == 2`, `remaining("SANBAY") == -1` | Khớp; `test_them_ma` đạt |
| `KH001` dùng `XANH50` có 5 lượt, sau đó `kh001 ` dùng `xanh50` | Lần đầu còn 4; lần hai báo `KH001 đã dùng mã XANH50`; còn 4 | Khớp; `test_moi_khach_mot_lan` đạt |
| Mã `XANH50` có 1 lượt; KH001 dùng rồi KH002 dùng | KH001 thành công, KH002 báo hết lượt; còn 0, không âm | Khớp; `test_het_luot` đạt |
| Mã `A`, `B` đều có 3 lượt; KH1 gọi mã `C`, sau đó dùng `A` và `B` | `C` không tồn tại; KH1 vẫn dùng được cả `A` và `B` | Khớp; `test_ma_khong_ton_tai_va_khach_dung_nhieu_ma` đạt |
| Mã `A` có 1 lượt; KH1 dùng thành công rồi dùng lại | Lần hai báo `KH1 đã dùng mã A`, không báo hết lượt | Khớp; `test_khach_da_dung_bao_truoc_het_luot` đạt |
| Mã `TET` có 60.000 lượt; 100.000 yêu cầu từ 80.000 mã khách tuần hoàn | Đúng 60.000 lần thành công; còn 0; kết quả cuối `KH019999 đã dùng mã TET`; hoàn thành trong 2 giây | Khớp; `test_100000_luot` đạt |
| Kịch bản riêng mục 6 | Bốn thông báo theo bảng mục 6; lượt còn lần lượt 1, 0, 0, 0 | Khớp khi chạy riêng |

## 8. Độ phức tạp

Ký hiệu: `C` là số mã khuyến mãi, `U` là số cặp khách-mã đã dùng thành công, `m` là độ dài chuỗi đầu vào. Độ phức tạp tra cứu `dict`/`set` dưới đây là **trung bình**; trường hợp va chạm băm bất lợi có thể chậm hơn.

| Hàm / phương thức | Thời gian | Bộ nhớ phụ | Lý do |
|---|---|---|---|
| `normalize(text)` | O(m) | O(m) | `strip()` và `upper()` tạo chuỗi đã chuẩn hóa. |
| `__init__()` | O(1) | O(1) ban đầu | Tạo hai cấu trúc rỗng và khóa. |
| `add_code()` | O(m) trung bình | O(1) ngoài chuỗi chuẩn hóa | Chuẩn hóa mã O(m), kiểm tra và thêm `dict` O(1) trung bình. |
| `use()` | O(a + b) trung bình | O(1) cho một lần gọi; O(1) bộ nhớ lưu trữ tăng thêm nếu thành công | Chuẩn hóa khách/mã lần lượt dài a, b; kiểm tra `dict`, `set`, giảm lượt và thêm tuple đều O(1) trung bình. Mỗi lần thành công tăng `used` thêm một phần tử. Khóa không làm đổi bậc Big-O. |
| `remaining()` | O(m) trung bình | O(1) ngoài chuỗi chuẩn hóa | Chuẩn hóa mã O(m), `dict.get()` O(1) trung bình. |

Tổng bộ nhớ lưu trạng thái là **O(C + U)**: một mục cho mỗi mã và một tuple cho mỗi cặp khách-mã dùng thành công. Nếu tính cả chuỗi chuẩn hóa tạm thời trong một lời gọi, cần thêm O(m) cho độ dài dữ liệu đầu vào của lời gọi đó.

## 9. Kết luận

Dùng `dict` để quản lý lượt và `set` chứa tuple `(customer, code)` để chống dùng lại đáp ứng các trường hợp biên, đồng thời có tra cứu O(1) trung bình. `use()` chỉ cập nhật sau khi vượt qua cả ba bước kiểm tra. Khóa bảo vệ vùng kiểm tra-cập nhật khi nhiều luồng cùng gọi trên một đối tượng trong một tiến trình; hệ thống triển khai nhiều máy chủ cần giao dịch nguyên tử ở tầng lưu trữ.
