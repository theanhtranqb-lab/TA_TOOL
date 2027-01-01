# TA Tool

Bản chính thức hiện tại là [TA Tool v1.6.3.31](https://github.com/theanhtranqb-lab/TA_TOOL/releases/tag/v1.6.3.31) cho AutoCAD 2022–2026 trên Windows x64.

[Tải Setup 1.6.3.31](https://github.com/theanhtranqb-lab/TA_TOOL/releases/download/v1.6.3.31/TA_Tool_Setup_1.6.3.31.zip). Đóng AutoCAD, giải nén toàn bộ rồi chạy `TA_Tool_Setup.exe`. Từ phiên bản 1.6.3 trở lên, có thể chạy `TAUPDATE` để cập nhật qua `online-manifest-v2.json`. Máy dùng bản 1.6.2 trở xuống cần chạy Setup một lần.

## Thư viện TA DNB tích hợp · AutoCAD 2025–2026

- 71 Dynamic Block gồm 41 mẫu nội thất và 30 mẫu vệ sinh, tích hợp trong thư viện được bảo vệ của TA Tool.
- Dùng `TADNBLIB` để nạp toàn bộ, `TAHOMELIB` cho nội thất hoặc `TAWCLIB` cho thiết bị vệ sinh.
- `TADNBGRID` tạo bốn ô. `TADNB` tạo block từ mặt bằng, mặt đứng và hai mặt bên. Chọn hình bằng HINH_CHIEU và đặt cao độ bằng CAO_LAP.
- `TAROOM` nhận thiết bị mặt bằng sát vách, cách vách dưới 400 mm và đúng hướng. Chưa tự chiếu đồ giữa phòng.

Dùng `TAUPDATE` hoặc đóng AutoCAD, giải nén trọn bộ Setup và chạy `TA_Tool_Setup.exe`. Không nạp DLL thử TADNB.dll hoặc TAROOMWC.dll cùng bản tích hợp.

Đã thử trên AutoCAD 2025. Chưa thử trực tiếp trên AutoCAD 2026. Bản AutoCAD 2022–2024 không có nhóm lệnh DNB và TAROOM.


**TAROOM · AutoCAD 2025–2026**

Triển khai mặt đứng theo kiểu trải phẳng hoặc theo hướng nhìn. Chọn điểm trong phòng kín hoặc chọn polyline bao phòng, kiểm tra vị trí và kiểu cửa TADoor, sau đó đặt mặt đứng kèm ba hàng kích thước. [Xem hướng dẫn và giới hạn](https://github.com/theanhtranqb-lab/TA_TOOL/releases/tag/v1.6.3.30).

**R2L và R2LS**

- Có thể chọn chung khung ngang và dọc trong một lần chạy R2L. Khung ngang và vuông giữ nguyên hướng.
- Với khung dọc, Mview hiển thị bản vẽ theo chiều ngang sau khi xoay 90° ngược chiều kim đồng hồ. Khung tên và Field giữ nguyên vị trí và hướng.
- Dùng cài đặt R2LS hiện có. Không cần bật thêm tùy chọn.

**TAOPTION → Cấu tạo → Thư viện**

- Chọn nhiều lớp bằng Shift hoặc Ctrl. Dùng Ctrl+C rồi Ctrl+V để chèn sau dòng cuối đã chọn. Bấm Lưu để giữ thay đổi.
- Chọn **Nhập TXT / JSON** để thêm nhiều cấu tạo. Với TXT, ghi mã, tên và từng lớp trên các dòng riêng. Để một dòng trống giữa hai cấu tạo.
- Vị trí được xác định theo chữ đầu mã. Khi gặp mã lạ, chọn vị trí và kiểm tra mã thêm tiền tố trước khi nhập. Mã có sẵn trong thư viện được bỏ qua.
- [Tải hướng dẫn và mẫu cho ChatGPT](https://github.com/theanhtranqb-lab/TA_TOOL/releases/download/v1.6.3.24/Huong-dan-ChatGPT-TAOption-Cau-tao.md)

**Danh mục ký hiệu sàn, trần, tường và mặt đứng**

- Dùng chung mẫu trong **TAOPTION → Hatch**. Chọn nhiều mẫu, tạo kiểu lát mới hoặc dùng lại một mẫu cho nhiều vị trí.
- Mỗi DWG lưu bốn danh mục riêng. Mã tự tăng theo từng mã vật liệu. Kéo thả hoặc nhấn ↑ ↓ để đổi thứ tự mà vẫn giữ mã.
- Nếu danh mục trống, lệnh Hatch tự mở đúng danh mục. Lưu loại đầu tiên để tiếp tục hoặc nhấn Hủy để dừng.
- Lệnh ký hiệu ưu tiên mã trong bản vẽ. Nếu một Hatch chưa gắn mã khớp nhiều vị trí, hãy chọn dòng cần dùng.

| Hạng mục | Danh mục | Hatch | Ký hiệu |
| --- | --- | --- | --- |
| Sàn | `DANHMUCKYHIEUSAN` / `DMS` | `HATCHSAN` / `HSAN` | `KYHIEUSAN` / `KHS` |
| Trần | `DANHMUCKYHIEUTRAN` / `DMTR` | `HATCHTRAN` / `HTR` | `KYHIEUTRAN` / `KHT` |
| Tường | `DANHMUCKYHIEUTUONG` / `DMT` | `HATCHTUONG` / `HTU` | `KYHIEUTUONG` / `KHTU` |
| Mặt đứng | `DANHMUCKYHIEUMATDUNG` / `DMMD` | `HATCHMATDUNG` / `HMD` | `KYHIEUMATDUNG` / `KHMD` |

Dùng được cả `HATCH_SAN`, `HATCH_TRAN`, `HATCH_TUONG` và `HATCH_MATDUNG`. Phím `HS` vẫn dành cho mẫu Sàn Gạch 600×600. Hai lệnh quản lý cũ `KYHIEU_SAN` và `KYHIEU_TRAN` được thay bằng `DMS` và `DMTR`. Dữ liệu sàn, trần trong DWG cũ vẫn được đọc.

**Chọn từ thư viện** cho phép tìm theo tên, mã vật liệu hoặc mẫu Hatch. **Tạo mới** lưu ngay vào TAOPTION và thêm mẫu vào danh mục đang mở. Nếu hủy danh mục sau đó, mẫu vẫn còn trong thư viện. **Sửa** chỉ thay đổi thông tin của dòng đang chọn trong DWG. **Xóa** giữ nguyên thư viện và đối tượng đã vẽ.

Ví dụ chọn GT, GG, GT sẽ tạo GT01, GG01, GT02. Khi thiếu mã vật liệu, tiền tố mặc định theo thứ tự sàn, trần, tường, mặt đứng là SP, AP, WP, FP. **Đánh lại ký hiệu** chỉ đổi mã trong danh mục. Các block và bảng đã chèn giữ nguyên. **Cập nhật từ thư viện** lấy lại thông số cho dòng đang chọn, giữ mã và vị trí.

Cấu hình block ở **TAOPTION → Ký hiệu**. Sàn và trần mặc định dùng `.SPEC_CAP_Floor`, `.SPEC_CAP_Celling` với SP và NO. Tường và mặt đứng dùng `.SPEC_CAP_WALL`, `.SPEC_CAP_FINISH` với SP-VL.

**TAOPTION · Kiến trúc và Quy hoạch**

- Khi đủ chỗ, **Kiến trúc** hiển thị 4 cột gồm Tường, Cửa đi, Cửa sổ và Tên phòng. **Quy hoạch** hiển thị 3 cột gồm Mốc tọa độ, Bảng tọa độ và Ảnh Google Maps.
- Khi cửa sổ nhỏ, các nhóm chuyển thành tab phía trên. Nội dung đang nhập được giữ nguyên khi đổi kích thước. Nhấn **F2** để lưu hoặc **Esc** để đóng.
- Bổ sung dấu tiếng Việt cho nhãn, hướng dẫn và thông báo trong Quy hoạch, Hatch, Danh mục BV, Khung tên và Dịch text.

**DTS và phím tắt trong TA Tool**

DTS mở ở trang **Chỉnh sửa bảng**. Chọn **File Shetset** để mở, tải lại, gộp Sheet Set, thiết lập sao lưu hoặc nhập, xuất Excel. Các nút chỉnh sửa nằm trên một hàng dưới bảng.

| Phím | Thao tác |
| --- | --- |
| F2 | Lưu, kể cả giá trị đang gõ trong ô hợp lệ |
| F3 | Tạo tự động |
| F4 | Điền ô bên dưới |
| F5 | Tải lại trên trang có nút tải lại |
| F6 | Sắp xếp |
| F7 | Sắp xếp dòng theo Layout trong DTS |
| F8 | Chọn dòng đỏ |
| F9 | Bỏ chọn |
| Esc | Hủy thao tác hoặc đóng hộp thoại |

Phím hoạt động khi cửa sổ TA Tool nhận bàn phím và trang đang mở có nút tương ứng. Để sửa ô, gõ trực tiếp hoặc nhấp đúp. Trong TAOPTION, F2 gọi nút Lưu của nhóm đang mở. Rê chuột lên nút để xem phím tắt khi nhãn ngắn.

**Giao diện VX, TAOPTION và DTS**

- `VX` hiển thị trọn dòng hướng dẫn. Nhập `100` rồi nhấn **Enter** để đặt tỷ lệ 1:100. Nhấn **Esc** để hủy.
- Trong **TAOPTION → Thống kê**, mã và tên nhóm lệnh chưa chọn có chữ trắng trên nền tối.
- Trong **DTS**, các cột chỉ đọc như **Số tờ cũ** và **Tên bản vẽ cũ** có nền sáng hơn. Màu cảnh báo vẫn được ưu tiên.
- Hộp xác nhận khi lưu DTS và các thông báo dùng chung tự điều chỉnh kích thước, xuống dòng cho đường dẫn dài. Nội dung vượt màn hình được chia trang, không dùng thanh cuộn.

**KHC sau khi gộp file**

KHC tìm cụm tên gốc ở bất kỳ vị trí nào trong tên block, không phân biệt chữ hoa và chữ thường. Ví dụ, `MB_T01$0$Door_GL1_GOP_02` vẫn dùng mã DK.

- `CUA DI` có Visibility `Cua 30` dùng mã **DC**. Quy cách ghi “Cửa thép chống cháy sơn tĩnh điện màu ghi, EI60 (mở quay, có gioăng chống cháy, tay co thủy lực)”.
- `Door_GL1` và `Door_GL2` dùng mã **DK**. Quy cách ghi “Cửa đi Kính cường lực dày 10 mm, mở quay 2 chiều, bản lề sàn thủy lực âm nền, phụ kiện kẹp kính và tay nắm inox 304 đồng bộ.”
- `TA_VK1` dùng mã **VK** của nhóm vách kính.

Chạy lại `KHC` và chọn cùng lúc các block cần đánh số để cập nhật ký hiệu theo chiều rộng.

**Hatch và bảng ký hiệu**

1. Mở danh mục tương ứng. Xuất JSON để lưu danh sách. Khi nhập JSON, cần có mẫu tương ứng trong TAOPTION.
2. Chạy lệnh hatch, chọn loại rồi bấm trong vùng kín hoặc chọn nhiều polyline kín. Có bốn kiểu gồm vuông / chữ nhật, xương cá, lục giác và **Vật liệu tấm lớn**. Mỗi vùng có ký hiệu tại tâm. Ví dụ `AP-01` và `AP01` đều điền SP = AP và NO = 01.
3. Với kiểu lát theo viên, chọn góc để đặt hai hướng hoặc trung điểm để đặt ba hướng. Chọn `LienKe` rồi bấm viên mốc hoặc hatch liền kề cùng nhóm để nối ron. Dùng cùng thông số và góc quay. Có thể phủ thêm hatch vật liệu để phân biệt các loại cùng kích thước. Tấm lớn chỉ dùng mẫu AutoCAD và tính diện tích.
4. Trong lệnh quản lý, **Lưu và chèn bảng** tạo bảng thống kê. **Tạo bảng ký hiệu** mở danh sách mặc định chọn tất cả, có tùy chọn ghi tổng diện tích. Mỗi block theo tên vật liệu gồm ô mẫu 20 × 20 mm và ô thông tin 30 × 20 mm ở bên phải. Kích thước theo tỷ lệ hiện hành, mỗi hàng 7 block.

Từ 1.6.3.17, trong **Tạo bảng ký hiệu sàn** và **Tạo bảng ký hiệu trần**, tên, quy cách và diện tích dùng MTEXT trên layer `.A.070.Text`. Chữ cao 2 mm khi in đúng tỷ lệ hiện hành và tự xuống dòng trong khung 30 × 20 mm. Nếu nội dung không vừa, TA liệt kê mã và tên từng loại cần rút gọn trước khi hỏi điểm chèn. Bấm **Quay lại sửa** để chỉnh nội dung, hoặc bỏ tùy chọn ghi diện tích. Chèn bảng mới để áp dụng thay đổi. Block cũ và bảng thống kê dạng cột giữ nguyên.

Chèn lại bảng để cập nhật số liệu. Mỗi vị trí bị cắt tính một viên, chưa gồm hao hụt hay tận dụng phần thừa.

**Cắt lớp vật liệu**

- `THEM_CAUTAO` quản lý 10 nhóm cấu tạo và gợi ý mã theo vị trí sử dụng.
- `GHICHU_CATLOP_VATLIEU` đặt KH_CVL theo tỷ lệ hiện hành. Chọn nhóm, xem trước các lớp và xác nhận mã.
- `TK_CATLOP_CAUTAO` quét các ký hiệu đã chọn hoặc toàn bản vẽ, sau đó bố trí bảng trên khổ A3 ngang.

**Ghi chú MLeader**

GC và GHICHU tự cập nhật điểm nối vào giữa dòng chữ cuối ở cả hai phía cho style mới và style hiện có theo tỷ lệ Dim. Không cần chạy lại V50 hoặc V100.

TA Tool đồng bộ thông tin gia hạn, thu hồi key và khóa máy qua TA Telemetry Hub. Mở `TA_INFO` và bấm **Kiểm tra** để cập nhật ngay. Thời gian ngoại tuyến tối đa là 7 ngày từ lần đồng bộ hợp lệ, trong thời hạn của key.

## Ghi chú bản 1.6.3.5

TKH/TKHSEL giữ đúng scale/spacing của hatch gốc trong bảng ký hiệu; khung mẫu và bảng vẫn theo tỷ lệ DIMTXT hiện hành. Bảng ký hiệu cũ cần tạo lại để áp dụng bản sửa. Hatch gốc, số lượng và diện tích được giữ nguyên.

Mặc định hatch khi khởi động, R2LS/preset và C2M/CADTOMAX tiếp tục giữ nguyên. [Ứng dụng CAD → Max (.mzp) 1.6.3.2](https://github.com/theanhtranqb-lab/TA_TOOL/releases/download/v1.6.3.2/TA_CadToMax_Max_1.6.3.2.mzp) tiếp tục dùng như trước.

Chi tiết kiểm chứng: [release notes](https://github.com/theanhtranqb-lab/TA_TOOL/releases/download/v1.6.3.5/RELEASE_NOTES_1.6.3.5.md), [báo cáo xác minh](https://github.com/theanhtranqb-lab/TA_TOOL/releases/download/v1.6.3.5/verification.json). Runtime CAD 2022–2024/2026, LISPSYS=1/2, nhiều DPI, thao tác chuột/phím thủ công và vòng updater online đầy đủ: **NOT VERIFIED**.

Bản [1.6.3.4](https://github.com/theanhtranqb-lab/TA_TOOL/releases/tag/v1.6.3.4) vẫn tải được để quay lại; đóng CAD trước khi cài lại hoặc phục hồi backup bundle.