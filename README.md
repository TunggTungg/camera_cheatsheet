# 📐 Machine Vision Optics, Camera & Lens Selection Guide

Tài liệu tổng hợp phương pháp tính toán tiêu cự Ống kính (Lens), Trường nhìn (FOV), Độ phân giải Camera và Lựa chọn thông số quang học chuyên sâu (**F-number, TV/Optical Distortion, lp/mm, MTF**) cho các bài toán **Computer Vision (YOLO)** và **Robot Pick & Place (ABB / Industrial Robots)**.

---

## 📋 1. Bốn Thông Số Quang Học Cốt Lõi

Khi thiết kế trạm Vision, 4 thông số sau có mối quan hệ hình học mật thiết theo tam giác đồng dạng:

| Thông số | Ký hiệu | Đơn vị | Mô tả |
| :--- | :---: | :---: | :--- |
| **Field of View** | `FOV` | mm | Kích thước vùng không gian thực tế camera chụp được ($H \times V$) |
| **Sensor Size** | `Sensor` | mm | Kích thước vật lý của cảm biến camera ($h \times v$) |
| **Working Distance** | `WD` | mm | Khoảng cách từ mép trước Lens đến mặt phẳng vật thể |
| **Focal Length** | `f` | mm | Tiêu cự của ống kính |

---

## 🧮 2. Công Thức Tính Toán Cơ Bản

### 2.1. Công thức tính Tiêu cự Lens ($f$)

Công thức chuẩn quang học:
$$f = \frac{Sensor\_Size \times WD}{FOV + Sensor\_Size}$$

Trong thực tế công nghiệp (khi $FOV \gg Sensor\_Size$), áp dụng công thức rút gọn:
$$f \approx \frac{Sensor\_Size \times WD}{FOV}$$

> **⚠️ Quy tắc chọn chiều:** Tính $f$ cho cả **Chiều ngang (Horizontal)** và **Chiều dọc (Vertical)**. Chọn giá trị $f$ **nhỏ hơn** giữa 2 chiều để tránh bị thiếu vùng quan sát (Cropping).

---

### 2.2. Dãy tiêu cự Lens tiêu chuẩn thương mại
Các hãng sản xuất ống kính công nghiệp (Kowa, Basler, Computar, Tamron) sản xuất theo các bước tiêu cự cố định:
$$\mathbf{f \in \{ 6\text{mm},\ 8\text{mm},\ 12\text{mm},\ 16\text{mm},\ 25\text{mm},\ 35\text{mm},\ 50\text{mm},\ 75\text{mm} \}}$$

* Sau khi tính được $f$ lý thuyết, chọn **$f$ tiêu chuẩn nhỏ hơn gần nhất**.
* Tính lại khoảng cách gá đặt thực tế ($WD_{thực}$) theo $f$ đã chọn:
$$WD_{thực} = \frac{f\_chọn \times FOV}{Sensor\_Size}$$

---

### 2.3. Mật độ điểm ảnh (MMP - Millimeter Per Pixels)
Dùng để đánh giá độ chi tiết hình ảnh thu được:

$$MMP = \frac{\text{Chiều rộng FOV (mm)}}{\text{Số Pixel của Camera (Chiều ngang)}}$$

Ví dụ: Vùng chụp $300\text{ mm}$, bạn cần Robot gắp chính xác $\pm 0.2\text{ mm}$:

* Chọn camera 5 MP ($2592 \times 1944$ pixels): $1\text{ pixel} \approx 300 / 2592 \approx 0.115\text{ mm}$ $\rightarrow$ Đáp ứng đủ chính xác.

---

## 🔬 3. Độ Phân Giải Quang Học ($\text{lp/mm}$) & Hai Cách Hiển Thị

### 3.1. Ý nghĩa $\text{lp/mm}$ (Line Pairs Per Millimeter)
$\text{lp/mm}$ đại diện cho khả năng phân biệt các vạch chi tiết siêu nhỏ và độ tương phản của Lens. Một cặp vạch ($1\text{ line pair}$) bao gồm **1 vạch đen + 1 vạch trắng** nằm sát nhau.

### 3.2. Công thức tính $\text{lp/mm}$ tối thiểu cho Lens
Độ phân giải quang học của Lens ($\text{lp/mm}_{Lens}$) phải **đạt hoặc vượt qua** giới hạn Nyquist của cảm biến Camera:

$$\text{lp/mm}_{cần\ thiết} = \frac{1000}{2 \times \text{Pixel Size}\ (\mu\text{m})}$$

*(Nguyên lý Nyquist: Cần ít nhất $2\text{ pixels}$ để biểu diễn $1\text{ line pair}$ — 1 px cho vạch đen, 1 px cho vạch trắng).*

---

### 3.3. Hai cách hiển thị $\text{lp/mm}$ trên Datasheet thực tế

#### 🔹 Cách 1: Hiển thị qua Giá trị MTF tại Tần số chỉ định (MTF @ LP/mm)
Datasheet ghi độ tương phản thu được tại một mức $\text{lp/mm}$ nhất định.
* **Ví dụ:** `MTF @ 140 LP/mm: 0.58 / MTF @ 200 LP/mm: 0.45 (F2.4, WD 0.45m)`
* **Giải mã:** Tại độ phân giải $140\text{ LP/mm}$, lens giữ lại $58\%$ độ tương phản. Ở $200\text{ LP/mm}$, độ tương phản còn $45\%$.
* **Khuyến nghị:** Chọn lens có **$\text{MTF} \ge 40\%$ ($0.40$)** tại mức $\text{lp/mm}_{cần\ thiết}$ của camera.

#### 🔹 Cách 2: Hiển thị qua Độ phân giải Giới hạn Tâm/Rìa (Center & Margin Cut-off Resolution)
Datasheet ghi tần số giới hạn tối đa mà lens phân biệt được ở tâm ảnh và góc ảnh.
* **Ví dụ:** `Resolution, centre: 200 lp/mm / Resolution, margin: 160 lp/mm`
* **Giải mã:** Tâm ảnh đạt tối đa $200\text{ lp/mm}$, rìa ảnh đạt $160\text{ lp/mm}$.
* **Khuyến nghị:**
  1. Kiểm tra $\text{lp/mm}_{margin}$ phải $\ge \text{lp/mm}_{cần\ thiết}$ để đảm bảo 4 góc ảnh không bị mờ.
  2. Tỷ lệ giữ độ nét $\frac{\text{Margin}}{\text{Centre}}$ phải **$\ge 75\% - 80\%$** để ảnh nét đều toàn vùng FOV.

---

### 3.4. Bảng Khuyến Nghị Chọn $\text{lp/mm}$ Theo Kích Thước Pixel (Pixel Size)

| Kích thước Pixel ($\mu\text{m}$) | $\text{lp/mm}$ tối thiểu cần đạt | Khuyên dùng cho Camera | Dòng Lens đề xuất |
| :--- | :---: | :---: | :--- |
| **Lớn ($> 4.5\ \mu\text{m}$)** | $\ge 100 - 120\text{ lp/mm}$ | $2\text{ MP} - 5\text{ MP}$ (Cảm biến lớn) | Standard Industrial Lens (Kowa, Computar) |
| **Trung bình ($2.4\ \mu\text{m} - 3.5\ \mu\text{m}$)** | $\ge 140 - 160\text{ lp/mm}$ | $5\text{ MP} - 8\text{ MP}$ tiêu chuẩn | High-Resolution Lens (Basler, Kowa JCM) |
| **Siêu nhỏ ($1.8\ \mu\text{m} - 2.2\ \mu\text{m}$)** | $\ge 220 - 270\text{ lp/mm}$ | **$10\text{ MP} - 12\text{ MP}$ (IMX226)** | **Ultra-High Res Lens** hoặc **Telecentric Lens** |

---

## 🔍 4. Lựa Chọn Thông Số Quang Học Chuyên Sâu (F-number & Distortion)

### 4.1. Khẩu độ (F-number / Aperture) & Cơ chế Iris
* **Loại Iris:** Bắt buộc chọn **Manual Iris có vít khóa (Lock Screw)** để chịu rung động công nghiệp.
* **Tác động của F-number:**
  * **Khẩu mở lớn ($F1.4 - F2.8$):** Sáng nhiều, chụp nhanh. Nhược điểm: DOF mỏng, rìa ảnh dễ bị quang sai và mờ.
  * **Vùng điểm ngọt ($F4.0 - F8.0$ - Khuyên dùng):** Tối ưu hóa MTF, hình ảnh nét đều toàn khung hình, DOF đủ dày cho linh kiện có độ cao/dày.
  * **Khẩu quá hẹp ($F > F16$):** Bị nhòe toàn bộ do giới hạn nhiễu xạ ánh sáng (Diffraction Limit).

---

### 4.2. Phân biệt Optical Distortion và TV Distortion

Méo quang học làm sai lệch tọa độ gắp của Robot. Hai thông số này thể hiện 2 phương pháp đo lường độ méo khác nhau:

* **Optical Distortion (Méo quang học thật / Radial Distortion):**
  * Đo bán kính lệch $r$ từ **tâm ra 4 góc xa nhất** của cảm biến.
  * Là thông số khắt khe nhất, giá trị thường lớn hơn TV Distortion.
* **TV Distortion (Méo tiêu chuẩn SMPE):**
  * Đo độ uốn cong/võng của **cạnh phẳng viền ảnh**.
  * Dễ đo đạc thực tế nhưng bỏ qua sai số ở 4 góc viền.
---

### 4.3. Bảng Tiêu Chuẩn Thông Số Khuyến Nghị Cần Đạt (Robot Pick & Place)

| Thông số | Mức Lý Tưởng (Khuyên dùng) | Mức Chấp Nhận Được | Mức Cần Tránh |
| :--- | :---: | :---: | :---: |
| **Optical Distortion** | **$< 0.3\%$** | $0.3\% - 0.8\%$ | $> 1.5\%$ |
| **TV Distortion** | **$< 0.2\%$** | $0.2\% - 0.5\%$ | $> 1.0\%$ |
| **MTF tại Nyquist** | **$\ge 40\%\ (0.40)$** | $20\% - 40\%$ | $< 20\%$ |
| **Độ đồng đều (Margin/Center)** | **$\ge 80\%$** | $65\% - 80\%$ | $< 50\%$ |

> **💡 Lưu ý về Lens Telecentric:** Đối với dòng lens Telecentric (như Kowa), dù chỉ số TV Distortion trên datasheet có thể ghi tới $4\%$ ở viền tối đa $2/3"$, nhưng **méo viễn cảnh (Perspective Error) vẫn bằng $0$**. Ảnh nét đều $120\text{ lp/mm}$ từ tâm ra rìa và triệt tiêu méo 2D hoàn toàn bằng Calibration.

---

## 🛠️ 5. Ví Dụ Tính Toán Thực Tế (Robot Pick & Place)

### 📌 Yêu cầu bài toán:
* **Vùng khay hàng thực tế:** $300\text{ mm} \times 200\text{ mm}$
* **Khoảng cách gá camera khả thi (WD):** $600\text{ mm}$
* **Camera dự định dùng:** Cảm biến IMX226 $1/1.7"$ ($7.4\text{ mm} \times 5.5\text{ mm}$), Pixel Size $= 1.85\ \mu\text{m}$, Độ phân giải 12.2 MP ($4096 \times 3000\text{ px}$).

---

### 📝 Các bước thực hiện:

#### **Bước 1: Tính FOV thiết kế (Cộng dư $10\% - 20\%$ margin)**
* $FOV_{ngang} = 300 + 40 = \mathbf{340\text{ mm}}$
* $FOV_{dọc} = 200 + 40 = \mathbf{240\text{ mm}}$

#### **Bước 2: Tính tiêu cự $f$ lý thuyết**
* **Chiều ngang:**
  $$f_{ngang} = \frac{7.4 \times 600}{340} \approx \mathbf{13.05\text{ mm}}$$
* **Chiều dọc:**
  $$f_{dọc} = \frac{5.5 \times 600}{240} \approx \mathbf{13.75\text{ mm}}$$

#### **Bước 3: Chọn Lens và điều chỉnh $WD$**
* Chọn Lens tiêu chuẩn: **$f = 12\text{ mm}$**.
* Điều chỉnh lại khoảng cách gá camera thực tế ($WD_{thực}$):
  $$WD_{thực} = \frac{12 \times 340}{7.4} \approx \mathbf{551\text{ mm}}$$

#### **Bước 4: Xác định tiêu chuẩn Lens cần chọn**
* **Độ phân giải Lens ($\text{lp/mm}$):** $\frac{1000}{2 \times 1.85} \approx \mathbf{270\text{ lp/mm}}$ (Chọn dòng Ultra-High Res Lens).
* **Mật độ điểm ảnh (PMM):** $\frac{4096\text{ px}}{340\text{ mm}} \approx \mathbf{12.04\text{ px/mm}} \implies 1\text{ px} \approx 0.083\text{ mm}$.
* **Đánh giá:** Với thuật toán Sub-pixel trong OpenCV (đạt độ chính xác $\sim 0.2\text{ px}$), sai số định vị tâm của hệ thống Vision chỉ khoảng $\approx 0.016\text{ mm}$ $\implies$ **Hoàn toàn đáp ứng hoàn hảo cho Robot ABB gắp chính xác.**

---

## ⚙️ 6. Quy Tắc Ghép Nối & Checklist Triển Khai

### 6.1. Quy tắc ghép nối Sensor & Lens
$$\mathbf{{Sensor}_{{Size}_{Lens}} \ge {Sensor}_{{Size}_{Camera}}}$$

* **Ví dụ:** Camera dùng cảm biến $1/1.7"$ (đường chéo $9.33\text{ mm}$) $\rightarrow$ Dùng Lens **$2/3"$** (đường chéo $11\text{ mm}$) là **CỰC KỲ TỐT**.
* **Ưu điểm:** Loại bỏ hiện tượng tối 4 góc (Vignetting), tận dụng "vùng quang học vàng" ở tâm Lens giúp ảnh nét đều từ tâm ra rìa và giảm độ méo (Distortion).

### 6.2. Checklist Khi Triển Khai
1. [ ] **Margin FOV:** Luôn cộng thêm $10-20\%$ viền không gian xung quanh vật thể.
2. [ ] **Kiểm tra $\text{lp/mm}$:** Đảm bảo $\text{lp/mm}_{Lens} \ge \frac{1000}{2 \times Pixel\_Size}$ (Xem xét ở cả 2 cách ghi MTF% hoặc Center/Margin).
3. [ ] **Optical/TV Distortion:** Ưu tiên chọn Lens có TV Distortion $< 0.2\%$, Optical Distortion $< 0.3\%$.
4. [ ] **Khẩu độ Lens:** Cố định vòng khẩu ở mức $F4.0 - F8.0$ để tối ưu DOF và bù sáng bằng Đèn công nghiệp.
5. [ ] **Camera Calibration:** Bắt buộc chạy `cv2.calibrateCamera` (với Bàn cờ Checkerboard) để triệt tiêu ma trận méo trước khi truyền tọa độ sang Robot.
6. [ ] **Chế độ Chụp:** Nếu dùng camera Rolling Shutter, phải đảm bảo sản phẩm dừng hoàn toàn và không bị rung xích/sàn trước khi phơi sáng.

## 🌐 7. Công Cụ Tính Toán Lens Online (GitHub Pages Calculator)

Để nhanh chóng xác định cấu hình Lens chuẩn cho từng khay hàng và khoảng cách gá lắp mà không cần tính tay, truy cập công cụ tính toán tự động:

👉 **[LINK TOOL TÍNH TOÁN LENS MACHINE VISION ONLINE](https://tunggtungg.github.io/camera_cheatsheet/)**

### 🛠️ Tính năng của Tool:
* Presets sẵn cho cảm biến cao cấp **Sony IMX226 (12.2MP)** và tùy chọn cảm biến bất kỳ.
* Tự động cộng $15\%$ Margin an toàn cho Trường nhìn (FOV).
* Tự động khớp với dãy tiêu cự Lens thương mại ($6\text{mm}, 8\text{mm}, 12\text{mm}, 16\text{mm}, 25\text{mm}, \dots$).
* Xuất trực tiếp yêu cầu $\text{lp/mm}$, độ méo tối đa, khẩu độ điểm ngọt và dự toán sai số gắp bằng thuật toán Sub-pixel.

---

### 🚀 Cách Deploy Tool Lên GitHub Pages (Miễn Phí):
1. Commit file `index.html` vào thư mục gốc (`root`) của Repository này.
2. Trên GitHub, vào **Settings** $\rightarrow$ **Pages** (ở cột bên trái).
3. Tại phần **Build and deployment** $\rightarrow$ **Branch**: Chọn `main` (hoặc `master`) / chọn folder `/root`.
4. Nhấn **Save**. Sau khoảng 1-2 phút, GitHub sẽ cấp link trang web công khai có dạng `https://<username>.github.io/<repo-name>/`.
