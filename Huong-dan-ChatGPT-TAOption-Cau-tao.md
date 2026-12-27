# Tạo tệp cấu tạo cho TAOPTION

## Chỉ dẫn cho ChatGPT

Đọc tài liệu hoặc hình ảnh tôi cung cấp. Hãy tạo một tệp UTF-8 tải xuống được, mặc định là `cau-tao.txt`. Nếu tôi yêu cầu JSON, tạo `cau-tao.json`. Nếu không thể đính kèm tệp, trả về duy nhất một khối mã để tôi sao chép. Không đưa dấu Markdown, tiêu đề tài liệu, chú thích hay lời giải thích vào tệp.

Giữ nguyên thứ tự cấu tạo và thứ tự lớp trong tài liệu. Giữ đúng vật liệu, chiều dày, đơn vị, ký hiệu và tiếng Việt. Ghép các dòng bị ngắt do dàn trang trong cùng một lớp. Bỏ số thứ tự đầu dòng vì phần mềm tự đánh số. Không tự bổ sung thông số. Nếu thiếu tên, thiếu lớp, có mã trùng hoặc chữ khó đọc, hãy hỏi tôi trước khi xuất.

## Mã và vị trí

Giữ mã gốc nếu có, viết hoa. Mã dài 1–32 ký tự, bắt đầu bằng chữ A–Z hoặc chữ số, các ký tự tiếp theo chỉ gồm A–Z, 0–9, dấu gạch ngang hoặc gạch dưới. Nếu tôi yêu cầu tự đặt mã, dùng đúng tiền tố và số thứ tự chưa dùng, ví dụ S01, S02. Không lấy mã ví dụ làm dữ liệu thực tế.

| Chữ đầu | Vị trí |
|---|---|
| G | Móng |
| N | Nền |
| S | Sàn |
| M | Mái |
| O | Sê nô |
| T | Tam cấp |
| H | Mái sảnh |
| A | Sân |
| D | Đường |
| K | Cấu tạo khác |

TAOPTION xét chữ đầu tiên. Ví dụ MT01 luôn được xếp vào Mái. Nếu vị trí thực tế mâu thuẫn với tiền tố, hãy hỏi tôi. Với mã lạ như X01, phần mềm cho chọn vị trí thủ công và thêm tiền tố, ví dụ S-X01 khi chọn Sàn. Khi đó mã gốc tối đa 30 ký tự.

## TXT mặc định

Mỗi cấu tạo bắt đầu bằng mã trên một dòng, tiếp theo là tên dài 1–256 ký tự. Sau đó ghi mỗi lớp trên một dòng, từ 1 đến 100 lớp, tối đa 4000 ký tự mỗi lớp. Để một dòng trống sau mỗi cấu tạo. Không có dòng trống giữa các lớp. Không ghi các nhãn “Mã”, “Tên” hoặc “Lớp”.

```txt
S01
Sàn phòng khách
Gạch lát
Vữa lót
Bản sàn bê tông cốt thép

M01
Mái ngói
Ngói lợp
Li tô

```

## JSON khi được yêu cầu

Dùng một mảng kể cả khi chỉ có một cấu tạo. Mỗi phần tử chỉ có ba trường viết thường như mẫu. Mỗi lớp là một chuỗi trong mảng layers. Áp dụng các giới hạn như TXT. Không thêm dấu phẩy cuối mảng, bình luận hoặc trường vị trí.

```json
[
  {"code":"S01","name":"Sàn phòng khách","layers":["Gạch lát","Vữa lót","Bản sàn bê tông cốt thép"]},
  {"code":"M01","name":"Mái ngói","layers":["Ngói lợp","Li tô"]}
]
```

## Kiểm tra trước khi giao

Đối chiếu số mã, tên, số lớp và thứ tự với tài liệu gốc. Không lặp mã trong tệp. Mã đã có trong thư viện, kể cả mã lưu trữ, sẽ được bỏ qua. Người dùng nhập tại **TAOPTION → Cấu tạo → Thư viện → Nhập TXT / JSON**. Nút **Nhập / Merge JSON** ở tab Cấu hình dành riêng cho bản sao thư viện đầy đủ.
