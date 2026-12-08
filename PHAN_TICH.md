# Phân tích và thiết kế: lộ trình Ahamove

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lộ trình | `route` (`list[str]`) | In `1. <điểm 1> -> 2. <điểm 2> -> ...` | Lộ trình rỗng: in `Lộ trình trống.` |
| 2. Chèn điểm dừng (`insert_stop`) | `pos` (`int`), `name` (`str`) | Chèn vào vị trí `pos` (`1..n+1`), in `Đã chèn vào vị trí <i> (dịch <k> điểm).` | `pos` không phải số nguyên: `Lỗi: Vị trí phải là số nguyên`; `pos` ngoài `1..n+1`: `Lỗi: Vị trí phải từ 1 đến <n + 1>`; tên rỗng hoặc > 40 ký tự: `Lỗi: Tên điểm dừng phải có từ 1 đến 40 ký tự` |
| 3. Xóa điểm dừng (`remove_stop`) | `pos` (`int`) | Xóa tại `pos` (`1..n`), in `Đã xóa <tên> (dịch <k> điểm).` | `pos` không phải số nguyên: `Lỗi: Vị trí phải là số nguyên`; lộ trình rỗng hoặc `pos` ngoài `1..n`: `Lỗi: Vị trí phải từ 1 đến <n>` |
| 4.1. Đảo ngược lộ trình (`reverse_route`) | Thao tác `1` (`str`) | Đảo ngược tại chỗ, in `Đã đảo ngược (<số_lần> lần đổi chỗ).` | Rỗng hoặc 1 điểm: không lỗi, `0 lần đổi chỗ` |
| 4.2. Bắt đầu từ điểm thứ k (`rotate_route`) | Thao tác `2` (`str`), `k` (`int`) | Xoay tại chỗ bằng 3 lần đảo đoạn, in `Đã xoay (<số_lần> lần đổi chỗ).` | `k` không phải số nguyên: `Lỗi: Vị trí phải là số nguyên`; lộ trình rỗng hoặc `k` ngoài `1..n`: `Lỗi: Vị trí phải từ 1 đến <n>` |
| Menu chính / Menu phụ | Lựa chọn (`str`) | Thực thi chức năng tương ứng; chọn `5` in `Chúc tài xế giao hàng thuận lợi!` | Menu phụ sai: `Lựa chọn không hợp lệ.`; menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `route = make_route()` trong `main()`.
2. Lặp vô hạn hiển thị menu chính (`show_menu()`), đọc lựa chọn `choice = input("Chọn chức năng (1-5): ").strip()`:
   - `"1"`: In danh sách điểm dừng theo dạng `1. A -> 2. B -> ...` (nếu rỗng in `Lộ trình trống.`).
   - `"2"`: Đọc `pos = read_pos("Vị trí chèn: ")`, `name = input("Tên điểm dừng: ")`, gọi `insert_stop(route, pos, name)` và in `Đã chèn vào vị trí {pos} (dịch {moves} điểm).`.
   - `"3"`: Đọc `pos = read_pos("Vị trí xóa: ")`, gọi `remove_stop(route, pos)` và in `Đã xóa {removed_name} (dịch {moves} điểm).`.
   - `"4"`: In menu phụ (`1. Đảo ngược lộ trình  2. Bắt đầu từ điểm thứ k`), đọc thao tác:
     - `"1"`: Gọi `reverse_route(route)`, in `Đã đảo ngược ({swaps} lần đổi chỗ).`.
     - `"2"`: Đọc `k = read_pos("Bắt đầu từ điểm thứ: ")`, gọi `rotate_route(route, k)`, in `Đã xoay ({swaps} lần đổi chỗ).`.
     - Khác: In `Lựa chọn không hợp lệ.`.
   - `"5"`: In `Chúc tài xế giao hàng thuận lợi!` và thoát vòng lặp.
   - Khác: In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.
3. Mọi `ValueError` từ nhập liệu hoặc hàm nghiệp vụ đều được bắt và in `Lỗi: {error}` để chương trình không bị dừng đột ngột.

## 3. Số điểm phải dịch

Với lộ trình có $n$ điểm dừng ($1 \le i \le n$):

| Thao tác | Vị trí 1 | Giữa (vị trí $i$) | Cuối | Big-O |
|---|---|---|---|---|
| Chèn (`insert_stop`) | $n$ | $n - i + 1$ | $0$ (vị trí $n + 1$) | Xấu nhất $O(n)$, tốt nhất $O(1)$ |
| Xóa (`remove_stop`) | $n - 1$ | $n - i$ | $0$ (vị trí $n$) | Xấu nhất $O(n)$, tốt nhất $O(1)$ |

## 4. Xoay bằng ba lần đảo

Chạy tay `rotate_route(route, 3)` ($n = 5$, $k = 3 \Rightarrow$ tách tại chỉ số 0-based `split_idx = 2`) trên lộ trình mẫu:
`["Kho Quận 1", "Chợ Bến Thành", "Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền"]`

| Bước | Lộ trình sau bước | Số lần đổi chỗ |
|---|---|---|
| Đảo đoạn đầu (`0..1`) | `["Chợ Bến Thành", "Kho Quận 1", "Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền"]` | 1 |
| Đảo đoạn sau (`2..4`) | `["Chợ Bến Thành", "Kho Quận 1", "Thảo Điền", "Landmark 81", "Nhà thờ Đức Bà"]` | 1 |
| Đảo cả list (`0..4`) | `["Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền", "Kho Quận 1", "Chợ Bến Thành"]` | 2 |

**Giải thích:**
- **Vì sao ba lần đảo cho đúng kết quả:** Gọi đoạn đầu gồm $k - 1$ phần tử là $A$ và đoạn còn lại là $B$, lộ trình ban đầu là $AB$. Đảo riêng từng đoạn cho $A^R B^R$, sau đó đảo toàn bộ danh sách cho $(A^R B^R)^R = (B^R)^R (A^R)^R = BA$, giữ nguyên thứ tự nội bộ của cả hai đoạn.
- **Số lần đổi chỗ theo $n$:** $\lfloor \frac{k - 1}{2} \rfloor + \lfloor \frac{n - k + 1}{2} \rfloor + \lfloor \frac{n}{2} \rfloor \le n$ lần đổi chỗ (độ phức tạp thời gian $O(n)$).
- **Bộ nhớ phụ so với cách cắt lát:** Thuật toán ba lần đảo chỉ dùng $O(1)$ bộ nhớ phụ (vài biến chỉ số), trong khi cách cắt lát `route[k - 1:] + route[:k - 1]` tạo ra các danh sách mới tốn $O(n)$ bộ nhớ phụ.