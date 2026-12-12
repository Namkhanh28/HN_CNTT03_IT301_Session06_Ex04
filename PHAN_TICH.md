<!-- cSpell:disable -->

# Phân tích và thiết kế: lộ trình Ahamove

## 1. Input / Output

Phần 1 có thể trình bày ngắn gọn như sau:

| Chức năng       | Dữ liệu nhập (kiểu)                     | Kết quả in ra khi hợp lệ                 | Thông báo trong các bẫy      |
| --------------- | --------------------------------------- | ---------------------------------------- | --------------------------------------|
| `insert_stop`   | Danh sách, vị trí (int), tên điểm (str) | Thêm điểm giao hàng vào vị trí chỉ định  | Vị trí không hợp lệ, tên điểm không hợp lệ |
| `remove_stop`   | Danh sách, vị trí (int)                 | Xóa điểm giao hàng tại vị trí chỉ định   | Vị trí không hợp lệ          |
| `reverse_range` | Danh sách, vị trí đầu và cuối (int)     | Đảo ngược đoạn được chọn                 | Phạm vi không hợp lệ         |
| `reverse_route` | Danh sách                               | Đảo ngược toàn bộ lộ trình               | Lộ trình không hợp lệ hoặc rỗng   |
| `rotate_route`  | Danh sách, vị trí bắt đầu mới (int)     | Xoay lộ trình để điểm được chọn đứng đầu | Vị trí bắt đầu không hợp lệ       |
| Xem lộ trình    | Không có                                | In danh sách điểm giao hàng              | Lộ trình rỗng                     |
| Menu thêm điểm  | Vị trí (int), tên điểm (str)            | Thông báo thêm điểm thành công           | Dữ liệu nhập không hợp lệ         |
| Menu xóa điểm   | Vị trí (int)                            | Thông báo xóa điểm thành công            | Vị trí không hợp lệ               |
| Menu sắp xếp    | Lựa chọn (int), vị trí `k` (int)        | In lộ trình sau khi đảo ngược hoặc xoay  | Lựa chọn không hợp lệ, vị trí `k` không hợp lệ |

**Lưu ý:** Đây là mô tả ngắn gọn theo chức năng. Khi có file `lo_trinh.py` và `kiem_tra.py`, cần đối chiếu để ghi đúng thông báo lỗi mà đề bài yêu cầu.

Với `n` điểm trước thao tác, `i` là vị trí chèn và `p` là vị trí xóa. Thông báo dùng số điểm thực sự được dịch hoặc số lần đổi chỗ, không tính thao tác kiểm tra hay phép gán giá trị mới vào ô trống.

## 2. Luồng chương trình

1. Tạo `route` bằng `make_route()` và in menu chính.
2. Đọc lựa chọn. Nếu không phải `1`–`5`, in thông báo lựa chọn không hợp lệ và quay lại menu.
3. Với lựa chọn 1, in các điểm dừng theo thứ tự hiện tại.
4. Với lựa chọn 2, đọc vị trí rồi tên; gọi `insert_stop`. Nếu vị trí hoặc tên sai, bắt `ValueError`, in `Lỗi: <thông báo>` và tiếp tục vòng lặp.
5. Với lựa chọn 3, đọc vị trí; gọi `remove_stop`, rồi in tên điểm đã xóa và số điểm dịch. Nếu dữ liệu sai, in lỗi và tiếp tục.
6. Với lựa chọn 4, in menu phụ. Lựa chọn 1 gọi `reverse_route`; lựa chọn 2 đọc `k` rồi gọi `rotate_route`. Bắt lỗi dữ liệu ngay trong thao tác để chương trình không dừng.
7. Với lựa chọn 5, in lời chào kết thúc và thoát vòng lặp.

Mã giả:

```text
route = make_route()
lặp:
    in menu chính
    đọc choice
    nếu choice == 1: hiển thị route
    nếu choice == 2: đọc vị trí và tên; thử chèn; in kết quả hoặc lỗi
    nếu choice == 3: đọc vị trí; thử xóa; in kết quả hoặc lỗi
    nếu choice == 4:
        in menu phụ
        đọc lựa chọn sắp lại
        nếu là đảo: đảo route và in số lần đổi chỗ
        nếu là xoay: đọc k, thử xoay và in số lần đổi chỗ hoặc lỗi
        nếu khác: in lựa chọn không hợp lệ
    nếu choice == 5: in lời chào và kết thúc
    nếu choice không hợp lệ: in lỗi lựa chọn và lặp tiếp
```

## 3. Số điểm phải dịch

Vị trí giữa được ký hiệu tổng quát là `m` (`1 < m < n`). Để có con số cụ thể với `n` điểm, có thể chọn điểm giữa `m = floor((n + 1) / 2)` theo cách đánh số từ 1. Vị trí cuối khi chèn là `n + 1`, còn vị trí cuối khi xóa là `n`.

| Thao tác | Vị trí 1                    | Giữa (vị trí `m`)               | Cuối          | Độ phức tạp thời gian                                                     |
| -------- | --------------------------- | ------------------------------- | ------------- | ------------------------------------------------------------------------- |
| Chèn     | `n` điểm dịch sang phải     | `n - m + 1` điểm dịch sang phải | `0` điểm dịch | `O(n - i + 1)` tại vị trí `i`; xấu nhất `O(n)`,cuối danh sách `O(1)` dịch |
| Xóa      | `n - 1` điểm dịch sang trái | `n - m` điểm dịch sang trái     | `0` điểm dịch | `O(n - p)` tại vị trí `p`; xấu nhất `O(n)`, cuối danh sách `O(1)` dịch    |

Chèn tạo thêm một ô cuối bằng `append()`, rồi dịch các phần tử từ phải sang trái để không ghi đè dữ liệu. Xóa dịch phần tử từ trái sang phải, sau đó bỏ ô cuối bằng `pop()` không truyền chỉ số. `append()` có thể cần cấp phát lại vùng chứa theo cơ chế của Python; độ phức tạp dịch trong bảng tính riêng số phần tử được dịch.

## 4. Xoay bằng ba lần đảo

Gọi lộ trình mẫu là `[Kho Quận 1, Chợ Bến Thành, Nhà thờ Đức Bà, Landmark 81, Thảo Điền]`, với `k = 3`. Xoay cần đưa hai điểm đầu xuống cuối nhưng vẫn giữ nguyên thứ tự của cả hai nhóm.

| Bước                                   | Lộ trình sau bước                                                     |
| -------------------------------------- | --------------------------------------------------------------------- |
| Ban đầu                                | `[Kho Quận 1, Chợ Bến Thành, Nhà thờ Đức Bà, Landmark 81, Thảo Điền]` |
| Đảo đoạn đầu (hai điểm trước vị trí 3) | `[Chợ Bến Thành, Kho Quận 1, Nhà thờ Đức Bà, Landmark 81, Thảo Điền]` |
| Đảo đoạn sau (từ vị trí 3 đến cuối)    | `[Chợ Bến Thành, Kho Quận 1, Thảo Điền, Landmark 81, Nhà thờ Đức Bà]` |
| Đảo cả list                            | `[Nhà thờ Đức Bà, Landmark 81, Thảo Điền, Kho Quận 1, Chợ Bến Thành]` |

Giải thích: đặt `A` là nhóm đứng trước `k`, `B` là nhóm bắt đầu tại `k`. Ban đầu list có dạng `A + B`. Đảo riêng từng nhóm cho ta `reverse(A) + reverse(B)`; đảo toàn bộ chuỗi này sẽ thành `B + A`, trong đó thứ tự nội bộ của cả `A` và `B` được khôi phục.

Với `n` điểm, ba lượt đảo đổi chỗ lần lượt `floor((k - 1) / 2)`, `floor((n - k + 1) / 2)` và `floor(n / 2)` cặp. Tổng số lần đổi chỗ là:

Thời gian là `O(n)` vì mỗi phần tử được duyệt tối đa một số lần hằng định. Thuật toán đảo trực tiếp trên list, không tạo list phụ có kích thước phụ thuộc `n`, nên bộ nhớ phụ là `O(1)`. Cách dùng cắt lát để tạo các nhóm rồi ghép list mới cần `O(n)` bộ nhớ phụ (ngoài list kết quả, có thể còn tạo thêm các list tạm).
