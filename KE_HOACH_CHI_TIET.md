# KẾ HOẠCH TRIỂN KHAI CHI TIẾT DỰ ÁN HỌC SINH THCS
## TRẠM THƯ VIỆN THÔNG MINH "CÂY TRI THỨC" — KHUYẾN KHÍCH VĂN HÓA ĐỌC

> **Định hướng:** Sản phẩm do học sinh THCS tự nghĩ, tự làm, vận hành thực tế tại thư viện trường công lập (không cần điện thoại HS, không cần làm thẻ cá nhân, chi phí siêu thấp ~110.000đ, dễ nhân rộng, phù hợp dự thi **Tin học trẻ Bảng D2 / STTTNNĐ / KHKT THCS**).

---

## 1. TỔNG QUAN KIẾN TRÚC & CHI PHÍ TỐI ƯU

### A. Sơ đồ hệ thống 2 mảnh ghép (0 đồng Server)
```text
┌──────────────────────────────────────────────────────────┐
│  TRẠM HỌC SINH TẠI THƯ VIỆN (Máy tính sẵn có + Webcam)   │
│  • Scratch 3 / TurboWarp (.sb3) + AI Teachable Machine   │
│  • Nhập mã Lớp+STT & A/B/C/D trên bàn phím sẵn có (0đ)   │
│  • Phần cứng 5V: Arduino Nano + 8 LED WS2812B + Buzzer   │
└──────────────────────────┬───────────────────────────────┘
                           │ Gửi JSON nhẹ (< 1 KB/lượt)
                           ▼
             ┌───────────────────────────┐
             │  GOOGLE SHEETS (Miễn phí) │
             │  (CSDL chung + Backup)    │
             └─────────────┬─────────────┘
                           ▲
                           │ Xem / Sửa / Duyệt / Xuất Excel
┌──────────────────────────┴───────────────────────────────┐
│  WEB QUẢN LÝ THƯ VIỆN (Dành riêng cho Cô Thủ thư)       │
│  • Sửa nhầm STT, xóa trùng, cộng bù điểm, thêm sách mới  │
│  • Duyệt "Thẻ Cảm Nhận 30s", xuất bảng đua top lớp       │
└──────────────────────────────────────────────────────────┘
```

### B. Bảng dự trù chi phí siêu tối ưu (~110.000 VNĐ — Chưa tới 200đ / học sinh)
| Hạng mục | Giải pháp tối ưu | Chi phí |
| :--- | :--- | :---: |
| Phần mềm Scratch + AI + Web + CSDL | TurboWarp Desktop + Teachable Machine + Google Sheets + Web HTML/JS | **0đ** |
| Định danh 700 học sinh | Dùng mã **`Lớp + STT`** (VD: `7215`) thay cho 700 thẻ từ RFID *(tiết kiệm > 3,5 triệu)* | **0đ** |
| Bàn phím nhập mã & chọn A/B/C/D | Tận dụng bàn phím máy tính thư viện sẵn có (dán decal màu lên phím `A/B/C/D`) | **0đ** |
| Vi điều khiển 5V | **Arduino Nano V3** (cắm cáp USB 5V trực tiếp vào máy tính) | ~60.000đ |
| Đèn Cây Tri Thức 5V | **Thanh 8 bóng LED WS2812B** *(giới hạn độ sáng ≤ 40%)* | ~25.000đ |
| Âm thanh chúc mừng | **Còi Buzzer chủ động 5V** + vài dây cắm testboard | ~15.000đ |
| Mô hình Cây + Giá đỡ sách | **Bìa carton tái chế / que kem gỗ / giấy màu** *(ghi điểm STEM xanh)* | ~15.000đ |
| **TỔNG CỘNG** | **An toàn tuyệt đối 5V USB — Không dùng điện 220V** | **~115.000đ** |

*(Nếu dự thi theo phương án **0 đồng tuyệt đối**, có thể dừng ở cuối Giai đoạn 2 mà vẫn có đủ Scratch + AI + Web Quản lý Thư viện + Giá đỡ bìa carton tái chế).*

---

## 2. THIẾT KẾ DỮ LIỆU & KỸ THUẬT LÕI (ĐỂ HỌC SINH LÀM CHỦ 100%)

### A. Cấu trúc 4 trang tính trên Google Sheets (CSDL dùng chung)
1. **`LichSuDoc`:** `ThoiGian` | `MaHS (7215)` | `Lop (7/2)` | `TenSach` | `SoCauDung` | `DiemCong` | `TrangThai (HopLe / DaSua / Xoa)` | `GhiChuThuThu`
2. **`KhoSach_CauHoi`:** `MaSach` | `TenSach` | `ChuDe` | `CauHoi` | `DapAnA` | `DapAnB` | `DapAnC` | `DapAnD` | `DapAnDung`
3. **`TheCamNhan`:** `ThoiGian` | `MaHS` | `Lop` | `TenSach` | `ChiTietAnTuong` | `CauDoDeXuat` | `TrangThaiDuyet (ChoDuyet / DaDuyet)`
4. **`BangXepHangLop`:** Tự động tính bằng công thức `SUMIF` từ `LichSuDoc` → ra Tổng điểm từng lớp & Cấp độ Cây Tri Thức (`1–5`).

### B. Cấu trúc biến & danh sách chính trong Scratch / TurboWarp (`.sb3`)
- **Biến (Variables):** `MaHocSinh`, `TenLop`, `TenSachDangChon`, `SoCauDung`, `TongDiemLop`, `CapDoCay` (`1..5`), `CheDoThuCong` (`0 = AI`, `1 = Chọn tay Offline`).
- **Danh sách (Lists):** `DS_TenSach`, `DS_CauHoi`, `DS_DapAn`, `DS_HangDoiOffline` *(lưu tạm khi thư viện rớt Wi-Fi, tự gửi lên Google Sheets khi có mạng)*.
- **5 cấp độ Cây Tri Thức số (Costumes):** `1. Hạt mầm` (0–10đ) → `2. Mầm non` (11–25đ) → `3. Xanh lá` (26–50đ) → `4. Nở hoa` (51–80đ) → `5. Kết trái` (>80đ).

### C. Sơ đồ nối dây phần cứng 5V (Arduino Nano V3)
- Cấp nguồn hoàn toàn qua **cáp USB 5V** cắm từ máy tính thư viện.
- **LED WS2812B (8 bóng):** `VCC` → `5V`, `GND` → `GND`, `DIN` → chân `D6` (qua điện trở 330Ω).
- **Buzzer chủ động 5V:** chân `+` → chân `D7`, chân `-` → `GND`.
- **Cơ chế giao tiếp:** Khi HS vượt qua câu hỏi đọc hiểu (`SoCauDung >= 2`), TurboWarp gửi ký tự `"1"` qua Extension **Web Serial** xuống Arduino Nano → LED Cây Tri Thức bật sáng tầng tương ứng + còi phát giai điệu chúc mừng 1,5 giây.

---

## 3. LỘ TRÌNH THỰC HIỆN CHI TIẾT 4 GIAI ĐOẠN (5 TUẦN)

### GIAI ĐOẠN 1 (Tuần 1–2): Xây dựng lõi Scratch thuần (`.sb3`) — Chạy được ngay
- **Mục tiêu:** Có phiên bản chạy mượt ngay trên máy tính thư viện, chưa cần AI hay mạch.
- **Đầu việc cụ thể:**
  1. **Khảo sát thực trạng (Lấy số liệu *Trước*):** Phối hợp cô thư viện ghi nhận số lượt HS vào thư viện/tuần và tỉ lệ mượn sách trong 2 tuần bình thường.
  2. **Chọn 30–50 cuốn sách hot nhất (quy luật 80/20):** Nhóm HS + CLB Đọc sách biên soạn **6–9 câu hỏi/cuốn** (mỗi lượt thi hệ thống rút ngẫu nhiên 3 câu để chống học vẹt).
  3. **Code nhân vật & giao diện trong Scratch 3 / TurboWarp:**
     - Màn hình nhập mã **`Lớp + STT`** (VD: `7215`) + kiểm tra định dạng hợp lệ.
     - Màn hình chọn sách + hiển thị 3 câu hỏi trắc nghiệm bấm phím `A / B / C / D`.
     - Nhân vật **Cây Tri Thức** tự đổi trang phục qua 5 cấp độ + bảng xếp hạng các lớp.
     - Tính năng **"Thẻ Cảm Nhận 30 giây"** cho sách ngoài danh sách 50 cuốn (HS gõ 1 chi tiết ấn tượng + 1 câu đố gửi cho bạn sau).
- **Nghiệm thu Giai đoạn 1:** Chạy thử trên máy tính thư viện, 1 lượt nhập mã + làm 3 câu hoàn tất trong `< 60 giây`.

---

### GIAI ĐOẠN 2 (Tuần 3): Tích hợp AI nhận diện bìa sách + Web Quản lý Thư viện
- **Mục tiêu:** Tự động nhận diện sách bằng Webcam và cho phép Cô Thủ thư quản lý, sửa sai mọi dữ liệu.
- **Đầu việc cụ thể:**
  1. **Huấn luyện AI bằng Teachable Machine:**
     - Chụp ảnh **10–15 bìa sách tiêu biểu** ở **3 điều kiện ánh sáng** (sáng mạnh, sáng vừa, hơi nghiêng) + bắt buộc tạo 1 lớp **`NenTrong`** (không có sách) chống báo giả.
     - Nhúng mô hình vào TurboWarp, lập trình điều kiện chống nhầm: chỉ mở sách khi **độ tin cậy AI > 85% liên tục trong 1,5 giây**.
     - Gắn sẵn **1 nút "Chọn sách thủ công"** ngay góc màn hình (dự phòng khi phòng thi thiếu sáng hoặc mất mạng).
  2. **Kết nối Google Sheets (Google Apps Script miễn phí):**
     - Tạo 4 sheet (`LichSuDoc`, `KhoSach_CauHoi`, `TheCamNhan`, `BangXepHangLop`) và triển khai Web App API nhận/trả JSON.
     - Áp dụng **khóa chống mượn ảo 24h:** 1 mã `Lớp+STT` không thể chấm điểm trùng cùng 1 cuốn sách trong vòng 24 giờ.
  3. **Xây dựng Web Quản lý Thư viện (HTML/CSS/JS gọn nhẹ, có mật khẩu cho Cô Thủ thư):**
     - Tab 1: **Nhật ký & Sửa sai** (sửa nhầm STT, xóa dòng gửi trùng, cộng/trừ điểm thủ công).
     - Tab 2: **Kho Sách & Câu hỏi** (thêm sách mới/sửa câu hỏi mà không cần mở Scratch).
     - Tab 3: **Duyệt Thẻ Cảm Nhận** (bấm 1 nút Duyệt là tự cộng điểm).
     - Tab 4: **Bảng Đua Top & Xuất Excel** (xuất file `.xlsx`/`.csv` báo cáo BGH & Đoàn – Đội).
- **Nghiệm thu Giai đoạn 2:** Giơ sách trước Webcam nhận đúng > 85%; dữ liệu tự nhảy lên Google Sheets; Cô Thủ thư sửa nhầm 1 dòng trên Web thì bảng xếp hạng cập nhật đúng ngay.

---

### GIAI ĐOẠN 3 (Tuần 4): Tích hợp Phần cứng 5V — "Cây Tri Thức Vật Lý Phát Sáng"
- **Mục tiêu:** Tạo điểm nhấn trực quan sinh động tại thư viện và trên bàn trưng bày khi đi thi.
- **Đầu việc cụ thể:**
  1. **Làm mô hình Cây Tri Thức & Giá đỡ sách bằng bìa carton tái chế:**
     - Giá đỡ chữ L đặt cách Webcam cố định 20–25cm, có mái che nhỏ chống lóa đèn tuýp trên bìa bóng.
     - Thân Cây Tri Thức bằng bìa/que gỗ tái chế gắn 8 bóng LED WS2812B chia thành 4 tầng (tương ứng tiến độ đọc của trường/lớp).
  2. **Nạp code Arduino Nano V3 (chỉ ~35 dòng code C++ cơ bản):**
     - Lắng nghe cổng USB Serial (`9600 baud`): nhận `"1"` → chạy hiệu ứng LED sáng tăng tầng (độ sáng giới hạn `<= 40%`) + còi Buzzer reo vui; nhận `"0"` → nháy đèn nhẹ báo thử lại.
  3. **Kết nối TurboWarp ↔ Arduino Nano** qua Extension Web Serial (cắm dây USB trực tiếp, 0% rớt sóng).
- **Nghiệm thu Giai đoạn 3:** Hệ thống chạy trơn tru trọn vẹn 3 lớp (Scratch + AI + Web + Phần cứng 5V) liên tục 60 phút không nóng mạch, không treo.

---

### GIAI ĐOẠN 4 (Tuần 5): Chạy thí điểm thực tế, Thu số liệu & Chuẩn bị thi
- **Mục tiêu:** Có bằng chứng thực nghiệm thuyết phục tuyệt đối trước Ban Giám khảo.
- **Đầu việc cụ thể:**
  1. **Thí điểm thật 1–2 tuần tại thư viện trường** với 2–4 lớp (Khối 6–8).
  2. **Đo & lập bảng số liệu Trước – Sau:**
     - Số lượt học sinh vào thư viện/tuần *(Trước vs. Sau)*.
     - Thời gian thao tác check-in & chọn sách *(giây/lượt)*.
     - Độ chính xác nhận diện AI trên 50 lần thử thực tế (%).
     - Tỉ lệ học sinh trả lời đúng `≥ 2/3` câu hỏi đọc hiểu (chứng minh đọc thật).
     - Tỉ lệ hài lòng của học sinh và góp ý từ Cô Thủ thư.
  3. **Hoàn thiện Hồ sơ & Luyện phản biện BGK:**
     - Ghi chép **Nhật ký thực hiện** (minh bạch rõ phần học sinh tự code vs phần dùng thư viện mở Teachable Machine/TurboWarp).
     - Tập trả lời 3 câu hỏi xoáy của BGK *(tự làm phần nào / giờ ra chơi có kẹt hàng không / chứng minh không cày điểm ảo)*.

---

## 4. CHECKLIST PHÂN CÔNG NHÓM HỌC SINH (2–3 EM)
- **Học sinh 1 (Lập trình Scratch & AI):** Code giao diện `.sb3`, Cây Tri Thức số, huấn luyện Teachable Machine và nút dự phòng Offline.
- **Học sinh 2 (Phần cứng 5V & Web Quản lý):** Lắp mạch Arduino Nano + LED + Buzzer, làm mô hình cây tái chế, cấu hình Google Sheets & trang Web Thủ thư.
- **Học sinh 3 / CLB Đọc sách (Nội dung & Thực nghiệm):** Soạn câu hỏi 30–50 cuốn sách hot, hỗ trợ bạn bè trải nghiệm tại thư viện, tổng hợp số liệu Trước – Sau và thuyết trình.
