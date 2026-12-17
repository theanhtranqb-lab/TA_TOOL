# TA Tool

Bản chính thức hiện tại là [TA Tool v1.6.3.13](https://github.com/theanhtranqb-lab/TA_TOOL/releases/tag/v1.6.3.13) cho AutoCAD 2022–2026 trên Windows x64.

[Tải Setup 1.6.3.13](https://github.com/theanhtranqb-lab/TA_TOOL/releases/download/v1.6.3.13/TA_Tool_Setup_1.6.3.13.zip). Đóng AutoCAD, giải nén toàn bộ rồi chạy `TA_Tool_Setup.exe`. Từ phiên bản 1.6.3 trở lên, có thể chạy `TAUPDATE` để cập nhật qua `online-manifest-v2.json`. Máy dùng bản 1.6.2 trở xuống cần chạy Setup một lần.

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
