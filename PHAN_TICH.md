# Phân tích lỗi: công cụ phát hiện hàm sửa dữ liệu đầu vào

## 1. Chạy tay với ai_cheapest

| Thời điểm | before[0] | args[0] | Cùng một danh sách? |
|---|---|---|---|
| Sau dòng before = list(args) | [30, 10, 20] | [30, 10, 20] | Có |
| Sau lời gọi hàm | [10, 20, 30] | [10, 20, 30] | Có |

## 2. Lỗi bản chụp không phải bản sao

`list(args)` chỉ tạo list mới chứa chính các đối tượng cũ. Khi hàm sửa danh sách, `before` cũng thấy thay đổi đó, nên `old != new` luôn là `False`. Cần sao chép từng tham số: list dùng `list(...)`, dict dùng `dict(...)`, kiểu khác giữ nguyên.

## 3. Lỗi chỉ xét tham số thứ nhất

Lệnh `return "giữ nguyên dữ liệu"` đang nằm trong vòng `for`, ngang mức với `if`. Vòng lặp kết thúc ngay sau tham số đầu tiên, nên tham số thứ hai không được xét. Cần đưa lệnh này ra ngoài, sau vòng `for`.

## 4. Lỗi đánh số

`enumerate` đang đếm từ 0. Sửa thành `enumerate(zip(before, args), start=1)`.

## 5. Hàm báo lỗi

`prices[0]` trên danh sách rỗng báo `IndexError`. Lỗi không được bắt nên chương trình dừng. Sau khi sửa, công cụ trả `giữ nguyên dữ liệu (hàm báo IndexError)`.

Ví dụ hàm vừa sửa dữ liệu vừa báo lỗi:

```python
def drain(codes):
    while True:
        codes.pop()
```

Với `([1, 2, 3],)`, kết quả mong đợi là `sửa tham số thứ 1: [1, 2, 3] → [] (hàm báo IndexError)`.

## 6. Bốn hàm do AI viết

| Hàm | Có tác dụng phụ? | Dòng viết lại |
|---|---|---|
| ai_cheapest | Có | `return sorted(prices)[:k]` |
| ai_merge | Có | `return day_orders + night_orders` |
| ai_restock | Có | `return {**stock, code: stock.get(code, 0) + quantity}` |
| ai_first | Không | Không cần viết lại |

## 7. ai_merge với ca đêm rỗng

Vòng `for` không chạy lần nào nên `day_orders` không đổi trong lời gọi này, dù hàm vẫn có tác dụng phụ. Một bộ thử cho kết quả "giữ nguyên" không chứng minh hàm an toàn. Phải chọn dữ liệu khiến đoạn mã sửa dữ liệu thật sự chạy.

## 8. Bộ dữ liệu thử

| Lời gọi | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Sửa tham số thứ hai: `b.append(1)` với `([5], [])` | `sửa tham số thứ 2: [] → [1]` | `sửa tham số thứ 2: [] → [1]` |
| Sửa cả hai: thêm 1 vào `a`, 2 vào `b`, với `([], [])` | `sửa tham số thứ 1: [] → [1]` | `sửa tham số thứ 1: [] → [1]` |
| Tham số không phải list: `len` với `("SP01",)` | `giữ nguyên dữ liệu` | `giữ nguyên dữ liệu` |
| Hàm không tham số, với `()` | `giữ nguyên dữ liệu` | `giữ nguyên dữ liệu` |
| Sắp xếp rồi trả lại như cũ, với `([3, 1, 2],)` | `giữ nguyên dữ liệu` | `giữ nguyên dữ liệu` |
