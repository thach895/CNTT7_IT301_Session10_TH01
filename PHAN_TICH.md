# Phân tích và thiết kế: soạn tin Zalo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem tin nhắn | Không có | `Tin nhắn: <nội dung>`; nếu chưa có từ thì `(trống)` | Không có |
| 2. Gõ một từ | Chuỗi 1-20 ký tự, bỏ khoảng trắng ở hai đầu | Thêm từ cuối, ghi `("gõ", từ)` vào ngăn xếp hoàn tác, xóa ngăn xếp làm lại; in tin nhắn mới | Chuỗi rỗng, chỉ khoảng trắng, có khoảng trắng bên trong hoặc dài hơn 20 ký tự: `Lỗi: Mỗi lần gõ một từ, 1 đến 20 ký tự` |
| 3. Xóa từ cuối | Không có | Trả/in từ bị xóa, ghi `("xóa", từ)` vào ngăn xếp hoàn tác, xóa ngăn xếp làm lại | Tin nhắn trống: `Lỗi: Tin nhắn đang trống` |
| 4. Hoàn tác | Không có | Thực hiện ngược thao tác gần nhất, chuyển thao tác sang ngăn xếp làm lại, in kết quả | Hết thao tác: `Lỗi: Không có thao tác để hoàn tác` |
| 5. Làm lại | Không có | Thực hiện lại thao tác gần nhất đã hoàn tác, chuyển về ngăn xếp hoàn tác, in kết quả | Hết thao tác: `Lỗi: Không có thao tác để làm lại` |
| 6. Thoát | Không có | In `Đã lưu bản nháp. Tạm biệt!` và kết thúc | Lựa chọn ngoài 1-6: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình

1. Tạo `Draft`, rồi ghi ba từ ban đầu `Chào`, `anh`, `Hùng` như các thao tác gõ, để có thể hoàn tác chúng.
2. In menu và đọc lựa chọn. Lựa chọn sai chỉ in thông báo lỗi rồi quay lại menu.
3. Với gõ/xóa, kiểm tra dữ liệu và cập nhật nội dung cùng lịch sử trong hàm nghiệp vụ; thao tác mới luôn xóa các thao tác đang chờ làm lại.
4. Hoàn tác lấy thao tác trên đỉnh ngăn xếp hoàn tác, áp dụng ngược lại, rồi đẩy thao tác sang ngăn xếp làm lại. Làm lại thực hiện ngược quy trình đó.
5. Lặp lại đến khi người dùng chọn 6. Lỗi nghiệp vụ chỉ được hiển thị và không dừng vòng lặp.

Mã giả cho hai ngăn xếp:

```text
gõ(từ):
    kiểm tra từ
    thêm từ vào cuối tin nhắn
    đẩy ("gõ", từ) lên undo
    xóa hết redo

xóa:
    nếu tin nhắn rỗng: báo lỗi
    lấy từ cuối tin nhắn
    đẩy ("xóa", từ) lên undo
    xóa hết redo

hoàn tác:
    nếu undo rỗng: báo lỗi
    lấy thao tác trên đỉnh undo
    áp dụng thao tác ngược lên tin nhắn
    đẩy thao tác lên redo

làm lại:
    nếu redo rỗng: báo lỗi
    lấy thao tác trên đỉnh redo
    áp dụng lại thao tác lên tin nhắn
    đẩy thao tác lên undo
```

## 3. Hai ngăn xếp sau từng thao tác

| Thao tác | Tin nhắn | Ngăn xếp hoàn tác (đáy -> đỉnh) | Ngăn xếp làm lại (đáy -> đỉnh) |
|---|---|---|---|
| Bắt đầu; lịch sử ghi ba từ ban đầu | Chào anh Hùng | `[("gõ", "Chào"), ("gõ", "anh"), ("gõ", "Hùng")]` | `[]` |
| Chức năng 1: xem tin nhắn | Chào anh Hùng | `[("gõ", "Chào"), ("gõ", "anh"), ("gõ", "Hùng")]` | `[]` |
| Chức năng 3: xóa từ cuối | Chào anh | `[("gõ", "Chào"), ("gõ", "anh"), ("gõ", "Hùng"), ("xóa", "Hùng")]` | `[]` |
| Chức năng 2: gõ Lan | Chào anh Lan | `[("gõ", "Chào"), ("gõ", "anh"), ("gõ", "Hùng"), ("xóa", "Hùng"), ("gõ", "Lan")]` | `[]` |
| Chức năng 4: hoàn tác gõ Lan | Chào anh | `[("gõ", "Chào"), ("gõ", "anh"), ("gõ", "Hùng"), ("xóa", "Hùng")]` | `[("gõ", "Lan")]` |

## 4. Đỉnh ở cuối hay ở đầu list

Đặt đỉnh ở cuối list để `push` dùng `append` và `pop` mặc định, cả hai đều O(1) (append là O(1) trung bình/khấu hao). `peek` cũng truy cập `_items[-1]` trong O(1).

Nếu đặt đỉnh ở đầu list thì `push` cần `insert(0, value)` và `pop` cần `pop(0)`. Mỗi thao tác phải dịch chuyển các phần tử còn lại nên mất O(n), chậm dần khi lịch sử dài. Vì vậy đầu list không phù hợp làm đỉnh ngăn xếp.
