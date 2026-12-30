# Phân tích và thiết kế: phân trang kết quả tìm chuyến

## 1. Input / Output

| Hàm          | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ          | Trả về trong các bẫy                                                      |
| ------------ | ---------------------- | -------------------------- | ------------------------------------------------------------------------- |
| `page_count` | int                    | số trang, 0 nếu total <= 0 | số nguyên không âm                                                        |
| `get_page`   | str, int               | mã, số tiền, số ghế        | list[str] một phần tử: sai size, sai criterion, rỗng trips, hoặc sai page |

## 2. Công thức số trang và vị trí

Số trang: 0 nếu total <= 0; ngược lại (total + size - 1) // size
Vị trí cắt: đầu là (page - 1) \* size, cuối là min(start + size, total)
Số thứ tự hiển thị: bắt đầu từ start + 1

## 3. Giải thuật get_page và lưu đồ

B1: kiểm tra size hợp lệ (1..50, không phải bool); sai thì dừng
B2: chuẩn hóa criterion rồi tra bảng khóa; không có thì dừng
B3: kiểm tra danh sách rỗng; rỗng thì dừng
B4: tính tổng trang và kiểm tra page trong 1..total_pages; ngoài khoảng thì dừng
B5: sắp xếp ổn định bản sao danh sách, cắt đoạn trang, đánh STT toàn bảng và định dạng chuỗi

## 4. Vì sao cần cách xếp ổn định

sắp xếp không ổn định có thể đảo ngược thứ tự các chuyến cùng khoá giữa 2 lần gọi khiến khi chia trang có chuyến bị lặp hoặc mất

## 5. Bộ dữ liệu thử

| Đầu vào                                   | Kết quả mong đợi                       | Kết quả chạy thật |
| ----------------------------------------- | -------------------------------------- | ----------------- |
| 3 chuyến đồng giá 250k, size = 3, trang 1 | 3 dòng theo thứ tự mở bán, STT 1..3    | đúng              |
| 7 chuyến, giá tăng, trang 3, size = 3     | 1 dòng (chuyến 310k), STT 7            | đúng              |
| 7 chuyến, giá tăng, trang 4, size = 3     | ['Trang 4 không tồn tại (có 3 trang)'] | đúng              |
| 7 chuyến, giá tăng, trang 1, size = 0     | ['Kích thước trang phải từ 1 đến 50']  | đúng              |
| [], giờ sớm, trang 1, size = 5            | ['Không có chuyến']                    | đúng              |
| [], rẻ nhất, trang 1, size = 5            | ['Tiêu chí không hợp lệ: rẻ nhất']     | đúng              |

## 6. Độ phức tạp

get_page:
thời gian: O(n log n)
không gian: O(n)
