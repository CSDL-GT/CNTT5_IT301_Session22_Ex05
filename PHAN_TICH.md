# Phân tích và thiết kế: ghép phụ kiện theo ngân sách FPT Shop

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh mục | Không nhập | `<stt>. <mã> \| <tên> \| <giá>` và `Có <n> phụ kiện` | Rỗng: `Có 0 phụ kiện` |
| 2. Ghép vừa đúng ngân sách | `text` (`str`) | `<ngân sách>: <cặp>, <s> bước` | Không khớp / 1 món / rỗng: `<ngân sách>: không có hai món nào vừa đúng, <s> bước`; sai số tiền: `Lỗi: Số tiền phải là số nguyên từ 1000 đến 50000000` |
| 3. Ghép sát ngân sách nhất | `text` (`str`) | `<ngân sách>: <cặp>, còn dư <số tiền>` | Không đủ mua 2 món / rỗng / 1 món: `<ngân sách>: không đủ mua hai món` |
| 4. Thêm phụ kiện | `price_text`, `code`, `name` (`str`) | `Đã thêm <mã> ở vị trí <i>` (từ 1) | Sai giá / sai mã / trùng mã / sai tên: báo `Lỗi: ...` và không sửa danh mục |
| 5. Thoát | `"5"` | `Danh mục có <n> phụ kiện. Tạm biệt!` | Lựa chọn ngoài `1-5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `catalog = make_catalog()` (đã xếp theo `(giá, mã)`) và `codes = {item[1] for item in catalog}`.
2. Lặp `while True`: in menu, nhận `choice`.
3. `1`: in danh mục kèm tổng số.
4. `2`: kiểm tra ngân sách qua `check_amount`, gọi `exact_pair`, in kết quả hoặc `Lỗi: ...`.
5. `3`: kiểm tra ngân sách qua `check_amount`, gọi `closest_pair`, tính dư `budget - (pair[0][0] + pair[1][0])`, in kết quả.
6. `4`: gọi `add_item(catalog, codes, price_text, code_text, name_text)` trong `try/except ValueError`, in vị trí `pos + 1`.
7. `5`: in `Danh mục có {len(catalog)} phụ kiện. Tạm biệt!` và thoát.

## 3. Các bước, lưu đồ của exact_pair; chạy tay

- **B1:** `lo = 0`, `hi = len(catalog) - 1`, `steps = 0`.
- **B2:** Lặp khi `lo < hi`.
- **B3:** `total = catalog[lo][0] + catalog[hi][0]`, `steps += 1`.
- **B4:** Nếu `total == budget` -> trả `((catalog[lo], catalog[hi]), steps)`.
- **B5:** Nếu `total < budget` -> `lo += 1`; ngược lại -> `hi -= 1`.
- **B6:** Hết vòng lặp -> trả `(None, steps)`.

```text
[Bắt đầu] -> lo=0, hi=n-1, steps=0
     |
     v
<lo < hi?> --Không--> [Trả (None, steps)]
     | Có
     v
total = giá[lo] + giá[hi]; steps += 1
     |
     v
<total == budget?> --Có--> [Trả ((lo, hi), steps)]
     | Không
     v
<total < budget?> --Có--> lo += 1 --+
     | Không                          |
     v                                |
  hi -= 1 ----------------------------+
     |
     +-----> Quay lại <lo < hi?>
