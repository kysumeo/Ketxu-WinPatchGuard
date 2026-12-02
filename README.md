# 🛡️ Ketxu-WinPatchGuard
<img width="1440" height="890" alt="2" src="https://github.com/user-attachments/assets/7043ecca-2962-4249-98e5-a0379528211b" />
**Ketxu-WinPatchGuard** là công cụ nhỏ kiểm tra bản vá bảo mật Windows, phân tích rủi ro lỗ hổng CVE, tối ưu phòng vệ hệ thống và đưa ra khuyến cáo cài đặt cá nhân hóa dựa trên thói quen sử dụng máy thực tế. Ứng dụng được thiết kế gọn nhẹ dưới dạng một tệp `.exe` độc lập (Single-File Portable) với giao diện tối (Modern Dark UI)

[![Release](https://img.shields.io/github/v/release/KetxuTools/Ketxu-WinPatchGuard?label=Latest%20Release&color=16a34a)](https://github.com/KetxuTools/Ketxu-WinPatchGuard/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x64%2FARM64)-2563eb)](#yêu-cầu-hệ-thống)
[![License](https://img.shields.io/badge/License-CC%20BY--NC%204.0%20(Phi%20thương%20mại)-f59e0b)](#giấy-phép-sử-dụng-license)

---

## 📥 Tải xuống bản mới nhất (Download)

👉 **[Tải về Ketxu-WinPatchGuard phiên bản mới nhất (Latest Release)](https://github.com/KetxuTools/Ketxu-WinPatchGuard/releases/latest)**

### Yêu cầu hệ thống
* **Hệ điều hành:** Windows 10 hoặc Windows 11 (x64 / ARM64).
* **Môi trường:** .NET Framework 4.8 (đã tích hợp sẵn trên Windows 10/11).
* **Quyền hạn:** Yêu cầu quyền **Administrator** để truy vấn Windows Update Agent (WUA) và áp dụng các thiết lập bảo vệ hệ thống.

---

## ✨ Tính năng nổi bật

* **Quét thuần bản vá Windows (Windows Update Agent COM API):** Tự động lọc bỏ các gói Office/bên thứ ba dư thừa, hiển thị trực quan cả các bản vá còn thiếu lẫn lịch sử các bản vá Windows đã cài đặt.
* **Ánh xạ lỗ hổng CVE & Điểm CVSS thực tế (MSRC CVRF v3.0):** Đối chiếu trực tiếp mã KB với bản tin bảo mật chính thức từ Microsoft, làm nổi bật các lỗ hổng Zero-day đang bị khai thác ngoài thực tế (`Exploited`).
* **Khuyến cáo cá nhân hóa theo hành vi sử dụng:** Phân tích ngữ cảnh thực tế trên từng máy (tần suất tải tệp tin từ Internet, thiết bị Laptop dùng Pin hay Desktop, số lượng mạng Wi-Fi đã kết nối, thời gian làm việc liên tục) để đưa ra lý do khuyến cáo dễ hiểu (**CÀI NGAY** / **NÊN CÀI SỚM** / **CÀI SAU**).
* **Chấm điểm an toàn trực quan (Security Score 0–100):** Biểu đồ vòng cung Donut Gauge kết hợp 3 thanh chỉ số theo trọng số (**Bản vá 50đ** • **Phòng vệ chủ động 30đ** • **Bề mặt tấn công 20đ**) cùng cảnh báo nhận diện hệ điều hành đã hết vòng đời hỗ trợ (OS EOL).
* **Tối ưu bảo vệ chủ động 1-Click:** Gạt bật/tắt trực tiếp các thiết lập bảo mật quan trọng như **Windows Firewall**, **UAC**, vô hiệu hóa giao thức cũ **SMBv1**, **Remote Desktop (RDP)**, **chặn Macro Office từ Internet**, **hiển thị đuôi tệp tin mở rộng** và **tắt AutoPlay USB**.
* **Dịch thuật thông minh & Portable Cache (`data/cache/`):** Dịch chi tiết thông tin bản vá sang tiếng Việt không chặn giao diện, bảo vệ thuật ngữ kỹ thuật chuyên ngành qua từ điển `data/tech_dictionary.json` và lưu chỉ mục theo từng gói KB để mang theo sử dụng lại trên nhiều máy.
* **Cài đặt linh hoạt:** Hỗ trợ tải và cài đặt trực tiếp qua WUA API, mở nhanh Microsoft Update Catalog hoặc cài đặt thủ công các gói `.msu` rời thông qua `wusa.exe`.

---

## 🚀 Hướng dẫn sử dụng nhanh

1. Tải tệp `Ketxu-WinPatchGuard.exe` từ mục **[Latest Release](https://github.com/KetxuTools/Ketxu-WinPatchGuard/releases/latest)**.
2. Khởi chạy `Ketxu-WinPatchGuard.exe` và xác nhận hộp thoại **Yes (UAC)** để cấp quyền quản trị.
3. Theo dõi điểm đánh giá bảo mật, kiểm tra các mục ở khối **Bảo vệ chủ động** và gạt nút tối ưu nếu cần.
4. Trên bảng danh sách bản vá, chọn các gói còn thiếu (hỗ trợ `Ctrl`/`Shift` + `Space` để chọn nhanh nhiều dòng) và bấm **Cài bản vá đã chọn (WUA)**.

---

## 📄 Giấy phép sử dụng (License)

Phần mềm **Ketxu-WinPatchGuard** được phát hành miễn phí theo giấy phép **Creative Commons Ghi công – Phi thương mại 4.0 Quốc tế ([CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/))**:

* **Bạn được tự do:** Tải về, cài đặt, sử dụng miễn phí và chia sẻ lại công cụ cho mục đích cá nhân, học tập, nghiên cứu hoặc sử dụng nội bộ không sinh lợi, với điều kiện ghi nhận rõ nguồn gốc và tên tác giả.
* **Nghiêm cấm thương mại:** Không được phép sử dụng phần mềm vào mục đích thương mại, bán lại, đóng gói kèm dịch vụ thu phí hoặc phân phối thương mại dưới mọi hình thức nếu chưa có sự đồng ý bằng văn bản từ tác giả.
* **Miễn trừ trách nhiệm:** Phần mềm được cung cấp theo nguyên trạng (*"AS IS"*). Người dùng tự chịu trách nhiệm sao lưu dữ liệu và kiểm tra tính tương thích trước khi áp dụng các bản cập nhật hoặc thay đổi cấu hình hệ thống.
