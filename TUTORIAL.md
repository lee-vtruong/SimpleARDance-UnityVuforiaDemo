# Hướng dẫn làm Project AR Unity Cơ bản từ A-Z

Tài liệu này ghi lại toàn bộ quá trình xây dựng ứng dụng AR quét ảnh hiện nhân vật nhảy múa.

## 📋 Phần 1: Chuẩn bị & Cài đặt môi trường

### 1. Cài đặt Vuforia SDK
* Tải Unity Editor (phiên bản LTS khuyến nghị).
* Truy cập [Vuforia Developer Portal](https://developer.vuforia.com/).
* Vào mục Downloads -> Chọn **"Add Vuforia Engine to a Unity Project"**.
* **Lưu ý quan trọng:** Không tải bản cho iOS/Android riêng lẻ. Phải tải file có đuôi `.unitypackage`.
* Mở Unity -> Double click file vừa tải để Import toàn bộ vào project.

### 2. Cấu hình License Key (Bắt buộc)
* Trên trang Vuforia Developer, vào **License Manager** -> **Get Basic License**.
* Đặt tên project -> Đồng ý điều khoản -> Confirm.
* Click vào tên License vừa tạo -> Copy đoạn mã Key dài.
* Trong Unity: Vào **Window > Vuforia Configuration**.
* Dán đoạn mã vào ô **App License Key**.
* *Tip:* Sau khi dán, nhớ click chuột ra ngoài ô và bấm Save (Ctrl+S) để chắc chắn Unity đã nhận Key.

---

## 🎥 Phần 2: Thiết lập Scene AR

### 1. Setup Camera
* Xóa **Main Camera** mặc định trong Hierarchy.
* Chuột phải Hierarchy -> **Vuforia Engine** -> **AR Camera**.

### 2. Tạo Image Target (Hình để quét)
* Chuột phải Hierarchy -> **Vuforia Engine** -> **Image Target**.
* Chọn đối tượng **ImageTarget**, nhìn sang Inspector:
    * **Type:** Chọn "From Image".
    * **Image:** Kéo thả file ảnh muốn quét (JPG/PNG) từ Project vào ô này.

---

## 🤖 Phần 3: Import 3D Model & Animation

Chúng ta sử dụng **Mixamo** để lấy nhân vật và chuyển động chuẩn nhất, tránh lỗi mất file animation khi convert online.

### 1. Tải Model từ Mixamo
* Truy cập [Mixamo.com](https://www.mixamo.com).
* Tab **Characters**: Chọn nhân vật (ví dụ: Y-Bot).
* Tab **Animations**: Tìm từ khóa "Dance", chọn điệu nhảy ưng ý.
* Bấm **Download** với cấu hình:
    * Format: **FBX for Unity (.fbx)**.
    * Skin: **With Skin**.

### 2. Đưa vào Unity
* Kéo file `.fbx` vừa tải về vào thư mục Project của Unity.
* Kéo file đó từ Project thả vào làm **con (child)** của đối tượng **ImageTarget** trên Hierarchy.

### 3. Xử lý hiển thị (Scale & Position)
Nếu Model không hiện hoặc quá to/quá nhỏ:
* Chọn Model trong Hierarchy.
* Nhìn sang Inspector mục **Transform**:
    * Click chuột phải vào chữ Transform -> **Reset** (để về tâm).
    * Chỉnh **Scale**: Thử các mức `10, 10, 10` hoặc `100, 100, 100` nếu model quá bé.
    * Chỉnh **Rotation Y**: `180` hoặc `90` để nhân vật quay mặt về phía Camera.

---

## 💃 Phần 4: Xử lý Animation (Để nhân vật nhảy)

### 1. Bật chế độ lặp lại (Loop)
Mặc định Unity sẽ chỉ cho nhảy 1 lần rồi dừng. Để nhảy liên tục:
* Click vào **file gốc .fbx** trong cửa sổ Project.
* Nhìn sang Inspector -> Tab **Animation**.
* Kéo xuống tìm ô **Loop Time** -> Tích chọn ✅.
* Bấm **Apply** ở dưới cùng.

### 2. Gán Animation Controller
* Trong cửa sổ Project: Chuột phải -> Create -> **Animator Controller** (Đặt tên: *DanceController*).
* Mở *DanceController*: Kéo file animation (hình tam giác nhỏ bên trong file fbx gốc) thả vào bảng này.
* Chọn Model trên Hierarchy -> Kéo *DanceController* thả vào ô **Controller** trong thành phần Animator.

---

## ▶️ Phần 5: Chạy thử (Testing)
1.  Bấm nút **Play** trong Unity.
2.  Đưa hình ảnh thực tế ra trước Webcam.
3.  Model sẽ hiện lên và nhảy múa liên tục trên tấm hình.