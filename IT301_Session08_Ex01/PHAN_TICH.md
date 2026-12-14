# Phân tích lỗi đếm và tìm bài
## 1. chạy tay count với 4 bài
Với code cũ, vòng lặp chạy như sau
| vòng | current trước vòng | total sau vòng | current sau vòng |
|---|---|---|---|
| 1 | ZM001 | 1 | ZM002 |
| 2 | ZM002 | 2 | ZM003 |
| 3 | ZM003 | 3 | ZM004 |
Dừng khi current ở ZM004 vì current.next là None.Node ZM004 chưa được đếm nên kết quả thiếu 1 bài. Điều kiện đúng là current is not None, để node cuối cũng được xử lý

## 2. danh sách rỗng
Danh sách rỗng có head là None Code cũ đọc current.next nên bị AttributeError. Sau khi đổi điều kiện, current is not None là sai ngay từ đầu, trả về 0 và hết lỗi

## 3. lỗi trong find
Code cũ dời chính head. Sau find("ZM003"), head trỏ tới ZM003 vì hai node đầu đã bị bỏ qua.
ZM001 và ZM002 có thể vẫn còn trong bộ nhớ nếu còn tham chiếu tới chúng, nhưng từ playlist không còn đường đi tới. Danh sách đã mất lối vào các node đó.
## 4. không tìm thấy
Sau tìm ZM003, head còn ở ZM003. Lần tìm ZM999 kiểm tra ZM003 và ZM004, rồi position tăng lên 2 và hàm cũ trả về số đó. Không tìm thấy thì cần trả về None.

## 5. vòng lặp find
```python
current = self.head
while current is not None:
    if current.value == code:
        return position
    current = current.next
    position += 1
return None
```

`current` đi từ head qua từng node, không dời head nên danh sách vẫn còn nguyên
## 6. độ phức tạp
count và find đều có thời gian O(n), vì trong trường hợp xấu nhất phải đi qua hết n bài, find có thể dừng sớm nếu gặp bài cần tìm