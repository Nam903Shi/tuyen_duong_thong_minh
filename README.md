# Tuyến Đường Thông Minh (`tuyen_duong_thong_minh`)

Ứng dụng **Flutter** hỗ trợ **quản lý tuyến đường thông minh phường Bình Minh**, kết hợp bản đồ tương tác, định vị GPS, quét mã QR, xuất/nhập dữ liệu Excel và đồng bộ thời gian thực qua **Firebase (Auth + Cloud Firestore)**.

---

## Cấu trúc chính

```text
tuyen_duong_thong_minh/
├── lib/
│   ├── main.dart               # Điểm khởi chạy ứng dụng
│   ├── firebase_options.dart   # Cấu hình Firebase
│   ├── trang_chu.dart          # Màn hình chính / quản lý tuyến đường
│   ├── man_hinh_khach.dart     # Giao diện dành cho khách
│   └── trang_cong_dan.dart     # Giao diện dành cho công dân
├── assets/
│   ├── logo.jpg
│   └── ban_do_hanh_chinh.jpg
├── pubspec.yaml                # Khai báo thư viện (flutter_map, firebase, geolocator, mobile_scanner, excel, ...)
└── README.md
```

---

## Thư viện & Tính năng nổi bật

- **Bản đồ & Định vị:** `flutter_map`, `latlong2`, `geolocator`, `geocoding`.
- **Quét mã QR & Hình ảnh:** `mobile_scanner`, `image_picker`, `permission_handler`.
- **Xác thực & Dữ liệu đám mây:** `firebase_core`, `firebase_auth`, `cloud_firestore`.
- **Nhập / Xuất dữ liệu:** `excel`, `file_picker`, `path_provider`, `shared_preferences`.

---

## Cài đặt & Chạy ứng dụng

Cần cài **Flutter SDK** (Dart `>=3.4.0 <4.0.0`) và Android SDK nếu build Android.

```powershell
# Tải các gói phụ thuộc
flutter pub get

# Kiểm tra mã nguồn
flutter analyze

# Chạy trên thiết bị / trình duyệt
flutter run              # Android
flutter run -d chrome    # Web
flutter run -d windows   # Windows Desktop

# Đóng gói phát hành Android
flutter build apk --release
flutter build appbundle --release
```

---

## Đồng bộ giữa nhiều máy (GitHub)

- **Repo:** `https://github.com/Nam903Shi/tuyen_duong_thong_minh`
- **Lần đầu trên máy mới:**
  ```powershell
  git clone https://github.com/Nam903Shi/tuyen_duong_thong_minh.git
  cd tuyen_duong_thong_minh
  flutter pub get
  ```
- **Cập nhật hằng ngày:**
  ```powershell
  git pull
  git add -A
  git commit -m "Cập nhật tính năng"
  git push
  ```
