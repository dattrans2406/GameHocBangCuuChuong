# Log Tối Ưu Dung Lượng APK - GameHocBangCuuChuong

## 1. Bảng Tổng Hợp Tiến Trình Tối Ưu

| Việc / Bước | Nội Dung Thực Hiện | Dung Lượng `drawable` | Kích Thước APK Release | Dung Lượng Cài Đặt (Storage & Cache) |
| :--- | :--- | :--- | :--- | :--- |
| **Mốc ban đầu** | Dự án gốc (chưa tối ưu, chưa bật R8) | 17.26 MB (17,259,646 B) | 20.35 MB (21,335,710 B) | **24.77 MB** |
| **Giai đoạn 1** | Xóa ảnh trùng, chuyển khung sang JPG, scale appicon, thu nhỏ PNG > 150 KB, bật R8 & shrink | 8.96 MB (9,393,464 B) | 10.11 MB (10,601,647 B) | ~11.80 MB |
| **Việc 1** | Khôi phục `time.png` & `khungtieude.png` chuẩn 3x dp từ git gốc | 8.97 MB (9,403,639 B) | 10.12 MB (10,612,110 B) | ~11.81 MB |
| **Việc 2** | Nén 3 ảnh nền RGBA (Trường hợp B) qua `imagequant` (quality 70-90) & nén lại JPG khung | 4.58 MB (4,806,128 B) | 6.04 MB (6,337,543 B) | **7.71 MB** |
| **Việc 3 & 4** | Build release clean, lint check, test 10 màn hình & đo Storage & Cache thực tế | **4.58 MB (4,806,128 B)** | **6.04 MB (6,337,543 B)** | **7.71 MB** |

> **Kết quả cuối cùng**:
> - **Kích thước APK Release**: Giảm từ **20.35 MB** xuống **6.04 MB** (Giảm **14.31 MB**, tương đương **~70.3%**).
> - **Dung lượng đã cài (Storage & Cache)**: Giảm từ **24.77 MB** xuống **7.71 MB** (Giảm **17.06 MB**, tương đương **~68.9%**).

---

## 2. Chi Tiết Thực Hiện Từng Việc

### Việc 1: Khôi Phục Hai Ảnh Về Chuẩn 3x dp
1. `drawable/time.png`:
   - Dùng trong `layout_dap_chuot.xml`, `layout_cheo_thuyen.xml`, `layout_dua_xe.xml`, `layout_hung_bong.xml`, `layout_ket_qua.xml` với kích thước `28dp` / `32dp`.
   - Chuẩn 3x dp: **84 × 96 px** (giữ tỉ lệ gốc 463x523).
   - Trước khi khôi phục: 74 × 84 px (12.43 KB / 12,728 B).
   - Sau khi khôi phục & scale từ git gốc: **84 × 96 px** (15.38 KB / 15,746 B).

2. `drawable/khungtieude.png`:
   - Dùng trong `layout_cai_dat.xml`, `layout_ket_qua.xml`, `layout_nhiem_vu.xml`, `layout_thanh_tich.xml` với kích thước `160dp × 50dp`.
   - Chuẩn 3x dp: **480 × 150 px**.
   - Trước khi khôi phục: 410 × 150 px (55.97 KB / 57,311 B).
   - Sau khi khôi phục & scale từ git gốc: **480 × 150 px** (62.09 KB / 63,582 B).

---

### Việc 2: Phân Tích & Xử Lý Ảnh Nền Cùng Khung Ảnh
#### A. Phân tích Alpha 3 ảnh nền lớn (1024x1536):
- `nentrangchu.png`: Min/Max Alpha = (33, 250). 100% pixel có alpha < 255. Bản đồ alpha: `docs/alpha_maps/alpha_map_nentrangchu.png`.
- `nenhungbong.png`: Min/Max Alpha = (83, 251). 100% pixel có alpha < 255. Bản đồ alpha: `docs/alpha_maps/alpha_map_nenhungbong.png`.
- `nenchung.png`: Min/Max Alpha = (18, 251). 100% pixel có alpha < 255. Bản đồ alpha: `docs/alpha_maps/alpha_map_nenchung.png`.

> **Phân loại**: Cả 3 ảnh đều có vùng trong suốt chủ đích > 1% diện tích toàn ảnh (toàn bộ nền mờ trong suốt) -> **Trường hợp B**.
> **Xử lý**: Giữ định dạng PNG, nén định dạng 8-bit palette indexed RGBA bằng `imagequant` (quality 70–90, speed 1).

#### B. Dung lượng trước và sau nén ảnh nền:
- `nentrangchu.png`: 1,859,633 B (1.77 MB) -> **464,707 B (0.44 MB)** (Giảm 1.33 MB / **75.0%**). Min/Max Alpha sau nén: (43, 248).
- `nenhungbong.png`: 1,694,286 B (1.62 MB) -> **487,970 B (0.47 MB)** (Giảm 1.15 MB / **71.2%**). Min/Max Alpha sau nén: (95, 250).
- `nenchung.png`: 1,628,491 B (1.55 MB) -> **483,306 B (0.46 MB)** (Giảm 1.09 MB / **70.3%**). Min/Max Alpha sau nén: (23, 251).

#### C. Thử nén lại hai khung JPG (`quality=85`, progressive):
- `khung.jpg`: 453,962 B (443.3 KB) -> **31,994 B (31.2 KB)** (Giảm 412.1 KB / **93.0%**).
- `khungduongdua.jpg`: 473,115 B (462.0 KB) -> **44,885 B (43.8 KB)** (Giảm 418.2 KB / **90.5%**).
> Mức giảm vượt xa ngưỡng yêu cầu 20%, không có khác biệt hình ảnh khi xem.

---

### Việc 3: Build & Đo APK
1. `./gradlew clean assembleRelease`: Build thành công.
2. Kích thước APK Release: **6,337,543 bytes (~6.04 MB)**.
3. **Top 15 file lớn nhất trong APK (`unzip -lv`)**:

| STT | File trong APK | Dung lượng gốc | Dung lượng nén |
| :--- | :--- | :--- | :--- |
| 1 | `classes.dex` | 1,043,704 bytes | 501,324 bytes |
| 2 | `resources.arsc` | 694,784 bytes | 694,784 bytes |
| 3 | `res/-_.png` (`nenhungbong.png`) | 484,653 bytes | 484,653 bytes |
| 4 | `res/04.png` (`nenchung.png`) | 479,818 bytes | 479,818 bytes |
| 5 | `res/i1.png` (`nentrangchu.png`) | 462,207 bytes | 462,207 bytes |
| 6 | `res/nJ.png` (`iconbcc.png`) | 293,095 bytes | 293,095 bytes |
| 7 | `res/bD.png` (`nhapten.png`) | 285,789 bytes | 285,789 bytes |
| 8 | `res/op.png` (`appicon.png`) | 281,580 bytes | 281,580 bytes |
| 9 | `res/G2.png` (`iconchucmung.png`) | 237,427 bytes | 237,427 bytes |
| 10 | `res/lI.png` (`chuot.png`) | 124,305 bytes | 124,305 bytes |
| 11 | `res/yH.png` (`khungchonsai.png`) | 109,331 bytes | 109,331 bytes |
| 12 | `res/oZ.png` (`icongaucaidat.png`) | 106,961 bytes | 106,961 bytes |
| 13 | `res/fi.png` (`lua.png`) | 105,716 bytes | 105,716 bytes |
| 14 | `res/u0.png` (`nuttieptucluotmoi.png`) | 88,980 bytes | 88,980 bytes |
| 15 | `res/9W.png` (`bua.png`) | 88,203 bytes | 88,203 bytes |

4. **Kết quả `./gradlew lintRelease`**: Cảnh báo giữ nguyên 2 mục unused resources ban đầu (không xóa):
   - `R.color.black` (`app/src/main/res/values/colors.xml`)
   - `R.drawable.ic_launcher_background` (`app/src/main/res/drawable/ic_launcher_background.xml`)

---

### Việc 4: Kiểm Tra Thiết Bị & Đo Storage & Cache Thực Tế
1. Đã gỡ bỏ bản cũ và cài đặt mới APK Release (`app-release.apk`) lên `emulator-5554`.
2. Mở kiểm tra lần lượt và chụp ảnh màn hình lưu tại `docs/screenshots/after/`:
   - `01_bat_dau.png`: Màn hình Bắt đầu
   - `02_trang_chu.png`: Màn hình Trang chủ
   - `03_dap_chuot.png`: Game Đập chuột
   - `04_dua_xe.png`: Game Đua xe
   - `05_cheo_thuyen.png`: Game Chèo thuyền
   - `06_hung_bong.png`: Game Hứng bóng
   - `07_ket_qua.png`: Dialog Kết quả ("Ôi không!")
   - `08_cai_dat.png`: Màn hình Cài đặt
   - `09_thanh_tich.png`: Màn hình Thành tích
   - `10_nhiem_vu.png`: Màn hình Nhiệm vụ
   - `11_storage_and_cache.png`: Màn hình Storage & Cache trong Cài đặt hệ thống Android
3. **Kết quả chơi thử & crash**: 0 crash, 0 lỗi hiển thị, hình ảnh hiển thị sắc nét.
4. **Đo mục Storage & Cache trong Cài đặt hệ thống**:
   - **Mốc ban đầu**: **24.77 MB**
   - **Mốc thực tế sau tối ưu**: **7.71 MB** (App size: 7.62 MB, User data: 57.34 kB, Cache: 32.77 kB)
   - **Mức giảm**: **-17.06 MB (-68.9%)**
