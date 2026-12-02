# Log Tối Ưu Dung Lượng APK - GameHocBangCuuChuong

## 1. Tổng Quan Kết Quả

| Bước | Mô tả công việc | Dung lượng `drawable` | Kích thước APK Release | Giảm so với mốc trước |
| :--- | :--- | :--- | :--- | :--- |
| **Mốc 0** | Ban đầu (Release Unsigned, chưa bật R8) | 17,259,646 B (16.46 MB) | 21,335,710 B (20.35 MB) | - |
| **Bước 1** | Xóa 2 ảnh trùng (`nenmodau.png`, `nenkq.png`) | 13,771,522 B (13.13 MB) | 18,068,238 B (17.23 MB) | -3.12 MB (-15.3%) |
| **Bước 2** | Chuyển `khungcheothuyen.png` sang JPG | 12,783,722 B (12.19 MB) | 17,182,626 B (16.39 MB) | -0.84 MB (-4.9%) |
| **Bước 3** | Thu nhỏ launcher icon `appicon.png` (432x432) | 11,291,485 B (10.77 MB) | 15,840,918 B (15.11 MB) | -1.28 MB (-8.5%) |
| **Bước 4** | Thu nhỏ các PNG > 150 KB theo chuẩn 3x dp | 9,393,464 B (8.96 MB) | 14,648,170 B (13.97 MB) | -1.14 MB (-7.5%) |
| **Bước 5** | Bật R8 (Minify), Shrink Resources & Debug Signing | 9,393,464 B (8.96 MB) | **10,601,647 B (10.11 MB)** | **-3.86 MB (-27.7%)** |

> **Tổng giảm toàn bộ quá trình**: Giảm từ **20.35 MB** xuống **10.11 MB** (~**50.3%** giảm dung lượng APK). Đạt mục tiêu dưới mốc 12–16 MB.

---

## 2. Chi Tiết Từng Bước Tối Ưu

### Mốc Ban Đầu (Bước 0)
- **Kích thước APK Release ban đầu**: 21,335,710 bytes (~20.35 MB)
- **Dung lượng thư mục `app/src/main/res/drawable`**: 17,259,646 bytes (~16.46 MB)

### Bước 1: Xóa ảnh trùng nội dung
- **Kiểm tra MD5**:
  - `nenmodau.png` == `nentrangchu.png` (`2803c78a09f57ba7a090d3dfafdc8e2e`, 1,859,633 bytes)
  - `nenkq.png` == `nenchung.png` (`713ddd287a2aa01a6c39acb396525cc3`, 1,628,491 bytes)
- **Đổi tham chiếu XML**:
  - `layout/layout_bat_dau.xml`: Đổi `@drawable/nenmodau` -> `@drawable/nentrangchu`
  - `layout/layout_ket_qua.xml`: Đổi `@drawable/nenkq` -> `@drawable/nenchung`
- **Xóa file**: Đã xóa `nenmodau.png` và `nenkq.png`. Verified: 0 tham chiếu còn lại trong `app/src`.

### Bước 2: Chuyển ảnh nền sang JPG (chỉ khi không có alpha)
- **Kiểm tra kênh Alpha bằng PIL**:
  - `nentrangchu.png`: Mode RGBA, min_alpha = 33 -> Có pixel trong suốt. **Giữ nguyên PNG**.
  - `nenchung.png`: Mode RGBA, min_alpha = 18 -> Có pixel trong suốt. **Giữ nguyên PNG**.
  - `nenhungbong.png`: Mode RGBA, min_alpha = 83 -> Có pixel trong suốt. **Giữ nguyên PNG**.
  - `khungcheothuyen.png`: Mode RGB, min_alpha = 255 -> Không có pixel trong suốt. **Chuyển JPG**.
- **Thực hiện**: Chuyển `khungcheothuyen.png` (995 KB) -> `khungcheothuyen.jpg` (1080x648, quality=85, progressive, 31,365 bytes / ~30.6 KB). Đã xóa `khungcheothuyen.png`.

### Bước 3: Thu nhỏ icon launcher
- **Kiểm tra tham chiếu**: `appicon` chỉ dùng trong `app/src/main/res/drawable/ic_launcher_foreground.xml`.
- **Thực hiện**: Thu nhỏ `appicon.png` từ 1254x1254 px (1.69 MB) về 432x432 px PNG (275 KB, `optimize=True`).

### Bước 4: Thu nhỏ icon và khung PNG còn lại (> 150 KB)
- **Thu nhỏ về 3x dp layout**:
  - `avatar.png`: 501x498 px (320.6 KB) -> 240x239 px (78.5 KB) | Giảm 242.1 KB
  - `icondanhhieub.png`: 494x505 px (349.3 KB) -> 164x168 px (44.5 KB) | Giảm 304.8 KB
  - `time.png`: 463x523 px (301.8 KB) -> 74x84 px (12.4 KB) | Giảm 289.4 KB
  - `khungtieude.png`: 826x302 px (243.9 KB) -> 410x150 px (56.0 KB) | Giảm 188.0 KB
  - `iconcaidat.png`: 491x509 px (240.6 KB) -> 116x120 px (19.0 KB) | Giảm 221.7 KB
  - `iconcheothuyen.png`: 604x413 px (212.2 KB) -> 210x144 px (30.2 KB) | Giảm 182.0 KB
  - `true_icon.png`: 489x511 px (197.9 KB) -> 80x84 px (9.6 KB) | Giảm 188.3 KB
- **Tối ưu hóa nén PNG (`optimize=True`) cho file đã dưới 3x dp**:
  - `iconbcc.png`: 520x480 px (357.9 KB) -> (286.2 KB)
  - `nhapten.png`: 495x504 px (354.0 KB) -> (279.1 KB)
  - `iconchucmung.png`: 615x406 px (287.6 KB) -> (231.9 KB)
  - `khungchonsai.png`: 357x418 px (156.3 KB) -> (121.4 KB)

### Bước 5: Bật R8, Shrink Resources & Debug Signing
- Trong `app/build.gradle.kts`:
  - `isMinifyEnabled = true`
  - `isShrinkResources = true`
  - `signingConfig = signingConfigs.getByName("debug")`
  - `proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")`
- Tạo `app/proguard-rules.pro` giữ các class app.

---

## 3. Top 15 File Lớn Nhất Trong APK Cuối Cùng (`unzip -lv`)

| STT | File trong APK | Dung lượng uncompressed | Dung lượng nén |
| :--- | :--- | :--- | :--- |
| 1 | `res/i1.png` (`nentrangchu.png`) | 1,752,003 bytes | 1,752,003 bytes |
| 2 | `res/-_.png` (`nenhungbong.png`) | 1,582,892 bytes | 1,582,892 bytes |
| 3 | `res/04.png` (`nenchung.png`) | 1,515,026 bytes | 1,515,026 bytes |
| 4 | `classes.dex` | 1,043,704 bytes | 501,324 bytes |
| 5 | `resources.arsc` | 694,784 bytes | 694,784 bytes |
| 6 | `res/bu.jpg` (`khungduongdua.jpg`) | 473,115 bytes | 473,115 bytes |
| 7 | `res/Zl.jpg` (`khung.jpg`) | 453,962 bytes | 453,962 bytes |
| 8 | `res/nJ.png` (`iconbcc.png`) | 293,095 bytes | 293,095 bytes |
| 9 | `res/bD.png` (`nhapten.png`) | 285,789 bytes | 285,789 bytes |
| 10 | `res/op.png` (`appicon.png`) | 281,580 bytes | 281,580 bytes |
| 11 | `res/G2.png` (`iconchucmung.png`) | 237,427 bytes | 237,427 bytes |
| 12 | `res/lI.png` (`chuot.png`) | 124,305 bytes | 124,305 bytes |
| 13 | `res/yH.png` (`khungchonsai.png`) | 109,331 bytes | 109,331 bytes |
| 14 | `res/oZ.png` (`icongaucaidat.png`) | 106,961 bytes | 106,961 bytes |
| 15 | `res/fi.png` (`lua.png`) | 105,716 bytes | 105,716 bytes |

---

## 4. Cảnh Báo `UnusedResources` Từ `lintRelease`
Đã chạy `./gradlew lintRelease`. Kết quả ghi nhận 2 tài nguyên không được tham chiếu trực tiếp (giữ nguyên không xóa theo quy tắc):
1. `R.color.black` trong `app/src/main/res/values/colors.xml`
2. `R.drawable.ic_launcher_background` trong `app/src/main/res/drawable/ic_launcher_background.xml`

---

## 5. Kiểm Tra Thực Tế Trên Emulator (`emulator-5554`)
Đã cài đặt APK release (`app-release.apk`) lên thiết bị giả lập và mở kiểm tra lần lượt:
- **Trang chủ**: Màn hình chính mở bình thường, hiển thị đầy đủ avatar, nút game, biểu tượng KN và thanh cuộn.
- **Bắt đầu**: Khung nhập tên chú gấu, ô EditText, nút "SẴN SÀNG" hiển thị sắc nét, không lệch layout.
- **Đập chuột**: Hoạt động mượt mà, đầy đủ các lỗ chuột, chú chuột, búa, icon đồng hồ đếm ngược `time.png`.
- **Đua xe**: Màn hình game đua xe mở và chạy bình thường, giao diện đường đua và xe hiển thị tốt.
- **Chèo thuyền**: Màn hình game chèo thuyền hiển thị mượt mà với khung ảnh `khungcheothuyen.jpg` đã chuyển từ PNG.
- **Hứng bóng**: Màn hình game hứng bóng chạy mượt mà, bóng rổ/giỏ hứng hiển thị đúng.
- **Kết quả**: Dialog "Ôi Không! Đã hết thời gian" hiển thị đầy đủ icon trái tim, gấu khóc, nút chơi lại.
- **Cài đặt**: Khung tiêu đề `khungtieude.png` hiển thị đẹp, dải điều chỉnh phạm vi bảng cửu chương 1-9 hoạt động tốt.
- **Thành tích**: Màn hình thành tích hiển thị `avatar.png` (240x239 px) sắc nét, bảng thống kê thông số mượt mà.
- **Nhiệm vụ**: Danh sách nhiệm vụ, các thẻ mission card, rương phần thưởng hiển thị hoàn hảo.

**Ghi nhận**: 0 crash, 0 hình ảnh bị méo hay vỡ pixel.
