# Phân tích và thiết kế: mẫu in Sapo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem các mẫu in** | `choice = "1"` (`str`) | Liệt kê từng mẫu theo định dạng `<stt>. <mẫu_in>` (bắt đầu từ 1). | Nếu danh sách rỗng: không in dòng nào, quay lại menu chính. |
| **2. Thêm mẫu in** | `choice = "2"` (`str`), tiếp theo nhập `raw_text` (`str`) | `Đã thêm mẫu <stt>.` (thêm mẫu đã bỏ khoảng trắng hai đầu vào danh sách). | - Bẫy 5 (rỗng hoặc > 200 ký tự): `Lỗi: Mẫu in phải có từ 1 đến 200 ký tự`<br>- Bẫy 1, 2, 3, 4 (sai cú pháp ngoặc/nháy kép): `Lỗi: <thông báo của check_template>` (danh sách mẫu không bị thay đổi). |
| **3. Kiểm tra một mẫu** | `choice = "3"` (`str`), `sub_choice` (`"1"` hoặc `"2"`), sau đó nhập `raw_text` (`str`) | - Cách 1 (`"1"`): `Hợp lệ`<br>- Cách 2 (`"2"`): `Hợp lệ` | - Nhập menu phụ ngoài `"1"`, `"2"` (Bẫy 5): `Lựa chọn không hợp lệ.`<br>- Mẫu rỗng hoặc > 200 ký tự (Bẫy 5): `Lỗi: Mẫu in phải có từ 1 đến 200 ký tự`<br>- Cách 1 khi sai ngoặc: `Không hợp lệ`<br>- Cách 2 khi sai ngoặc:<br>  + Ngoặc đóng thừa (Bẫy 3): `Vị trí <p>: dấu '<c>' không có dấu mở`<br>  + Ngoặc đóng sai cặp (Bẫy 1): `Vị trí <p>: dấu '<c>' không khớp với '<o>' ở vị trí <q>`<br>  + Nháy kép chưa đóng (Bẫy 2): `Vị trí <q>: dấu nháy kép chưa được đóng`<br>  + Ngoặc mở chưa đóng (Bẫy 4): `Vị trí <q>: dấu '<o>' chưa được đóng` |
| **4. Thoát** | `choice = "4"` (`str`) | `Đã lưu các mẫu in. Tạm biệt!` và thoát vòng lặp chương trình. | - Nhập menu chính ngoài `1..4` (Bẫy 5): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. Khởi tạo danh sách mẫu mặc định `templates = make_templates()` gồm 3 mẫu ban đầu.
2. Lặp vô hạn `while True`:
   - Gọi `show_menu()` hiển thị 4 chức năng.
   - Đọc `choice = input("Chọn chức năng (1-4): ").strip()`.
   - Rẽ nhánh xử lý:
     - **`"1"`**: Duyệt `templates` từ chỉ số `1` bằng `enumerate`, in `{idx}. {item}`.
     - **`"2"`**: Đọc `raw_text`. Trong khối `try...except ValueError`, gọi `add_template(templates, raw_text)` (hàm này gọi `clean()` rồi `check_template()`). Nếu hợp lệ thì in `Đã thêm mẫu {len(templates)}.`; nếu ném `ValueError` thì in `Lỗi: {err}`.
     - **`"3"`**:
       - In menu phụ `1. Chỉ báo đúng/sai  2. Chi tiết lỗi` và đọc `sub_choice`.
       - Nếu `sub_choice` không thuộc `("1", "2")`, in `Lựa chọn không hợp lệ.` và `continue` về menu chính.
       - Đọc `raw_text`, gọi `clean(raw_text)` trong `try...except ValueError` (lỗi thì in `Lỗi: {err}` và `continue`).
       - Nếu `sub_choice == "1"`: gọi `is_balanced(cleaned_text)` và in `Hợp lệ` hoặc `Không hợp lệ`.
       - Nếu `sub_choice == "2"`: gọi `check_template(cleaned_text)` và in `Hợp lệ` (nếu trả về `None`) hoặc thông báo lỗi chi tiết.
     - **`"4"`**: In `Đã lưu các mẫu in. Tạm biệt!` và dùng `break` dừng chương trình.
     - **Khác**: In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.`.

## 3. Chạy tay check_template

| Mẫu | Ký tự (vị trí) | Ngăn xếp (đáy -> đỉnh) | Kết luận |
|---|---|---|---|
| `Giảm (10%]` | `(` (6) | `[('(', 6)]` | Đẩy ngoặc mở `(` kèm vị trí 6 vào ngăn xếp. |
| `Giảm (10%]` | `]` (10) | `[]` *(pop `('(', 6)`)* | Đỉnh ngăn xếp là `'('` ở vị trí 6, không khớp với `']'` ở vị trí 10. Dừng ngay và trả về: `"Vị trí 10: dấu ']' không khớp với '(' ở vị trí 6"`. |
| `([)]` | `(` (1) | `[('(', 1)]` | Đẩy `(` vị trí 1 vào ngăn xếp. |
| `([)]` | `[` (2) | `[('(', 1), ('[', 2)]` | Đẩy `[` vị trí 2 lên đỉnh ngăn xếp. |
| `([)]` | `)` (3) | `[('(', 1)]` *(pop `('[', 2)`)* | Đỉnh ngăn xếp là `'['` ở vị trí 2, không khớp với `')'` ở vị trí 3. Dừng ngay và trả về: `"Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2"`. |

*(Các ký tự chữ cái, số và khoảng trắng như `G`, `i`, `ả`, `m`, ` `, `1`, `0`, `%` không phải ngoặc hay nháy kép nên trạng thái ngăn xếp giữ nguyên).*

## 4. Big-O, bộ nhớ

### Vì sao chỉ đếm số ngoặc mở và đóng là không đủ?
- Phương pháp đếm số lượng chỉ kiểm tra tổng số ngoặc mở bằng tổng số ngoặc đóng, hoàn toàn bỏ qua **thứ tự xuất hiện** và **tính lồng nhau (LIFO)** của các cặp ngoặc.
- Ví dụ với chuỗi `"([)]"` hoặc `")("`, số lượng ngoặc mở và ngoặc đóng đều bằng nhau (1 cặp `()` và 1 cặp `[]`), nhưng cấu trúc sai hoàn toàn vì ngoặc mở sau cùng phải được đóng trước tiên. Ngăn xếp `LinkedStack` giải quyết triệt để vấn đề này nhờ cơ chế vào sau ra trước (LIFO), đồng thời lưu được vị trí chính xác của từng ngoặc mở để chỉ ra lỗi đầu tiên.

### Độ phức tạp thuật toán (Big-O) theo độ dài mẫu $n$
- **Thời gian chạy**: $O(n)$. Hàm `check_template` duyệt qua chuỗi đầu vào đúng một lần từ trái sang phải ($n$ bước). Tại mỗi ký tự, các thao tác `push`, `pop`, `peek`, `is_empty` trên `LinkedStack` đều thực hiện ở đầu danh sách liên kết (`head`) nên tốn $O(1)$.
- **Bộ nhớ phụ (không gian)**: $O(n)$ trong trường hợp xấu nhất.
- **Bộ nhớ ngăn xếp nhiều nhất khi nào?**: Khi toàn bộ chuỗi dài $n$ đều là các ký tự ngoặc mở liên tiếp nhau và không nằm trong dấu nháy kép (ví dụ: `"((((...((("` gồm $n$ ngoặc mở). Khi đó không có phần tử nào được lấy ra (`pop`), ngăn xếp phải lưu trữ toàn bộ $n$ nút `Node`.