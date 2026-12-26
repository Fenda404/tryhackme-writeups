# Beach Bar — Ghi chép phân tích Lab TryHackMe

**Ngôn ngữ / Language:** [🇬🇧 English](README.md) | **🇻🇳 Tiếng Việt** | [⬅ Quay lại danh sách](../../README.md)

---

## Tổng quan

- **Nền tảng:** TryHackMe
- **Chủ đề chính:** Khảo sát dịch vụ mạng, kiểm tra mã nguồn phía trình duyệt, lỗ hổng giải tuần tự YAML không an toàn (`PyYAML`), lộ thông tin nhạy cảm trong danh sách tiến trình
- **Mục tiêu:** Ghi nhận các điểm cấu hình sai trong môi trường lab học tập và bài học phòng thủ tương ứng.

---

## 1. Trinh sát dịch vụ (Reconnaissance)

Bắt đầu bằng việc quét các cổng và dịch vụ đang mở trên máy lab:

```bash
nmap -T4 -sV -sC <TARGET_IP> -oN scanning_result.txt
```

![Kết quả quét cổng bằng Nmap](assets/01-nmap-scan.png)

**Nhận xét:** Hai cổng `22` (SSH) và `80` (HTTP) đang mở.

Kiểm tra nhanh phản hồi HTTP bằng `curl` cho thấy trang chủ tự chuyển hướng sang trang đăng nhập:

```bash
curl -i http://<TARGET_IP>
```

![Phản hồi chuyển hướng sang trang đăng nhập](assets/02-curl-redirect-login.png)

---

## 2. Kiểm tra mã nguồn phía Client & Lộ thông tin đăng nhập

Quan sát luồng đăng nhập bằng Burp Suite và xem mã nguồn HTML trả về cho thấy thông tin tài khoản thử nghiệm bị để lộ ngay phía client.

![Phân tích request bằng Burp Suite](assets/03-burp-intercept.png)

![Kiểm tra mã nguồn HTML](assets/04-html-source-credentials.png)

Đăng nhập bằng tài khoản phát hiện được để truy cập bảng điều khiển bên trong:

![Giao diện bên trong sau khi đăng nhập](assets/05-logged-in-dashboard.png)

---

## 3. Phân tích lỗ hổng giải tuần tự YAML không an toàn

Khi khảo sát các tính năng của ứng dụng web, ta phát hiện chức năng **Import** cho phép nạp dữ liệu cấu hình định dạng YAML lên máy chủ.

![Chức năng Import dữ liệu YAML](assets/06-yaml-import-feature.png)

**Nguyên nhân gốc:** Ứng dụng Python sử dụng bộ phân tích `PyYAML` không an toàn (không dùng `safe_load`) trên dữ liệu đầu vào từ người dùng, cho phép thẻ đối tượng YAML thực thi hàm tùy ý phía máy chủ. Trong môi trường lab, việc kiểm chứng xác nhận rủi ro thực thi lệnh từ xa (chi tiết payload cụ thể được ẩn để phù hợp chia sẻ công khai).

![Kiểm chứng phân tích YAML không an toàn](assets/07-pyyaml-rce-payload.png)

![Xác nhận kết quả trong môi trường lab](assets/08-reverse-shell.png)

---

## 4. Rà soát cấu hình hệ thống (Lộ mật khẩu trong tiến trình)

Khi kiểm tra các tiến trình hệ thống đang chạy (`ps aux`), phát hiện một tiến trình thuộc quyền `root` truyền trực tiếp thông tin xác thực nhạy cảm qua tham số dòng lệnh.

![Danh sách tiến trình làm lộ thông tin xác thực](assets/09-root-process-password-leak.png)

Do tham số dòng lệnh của tiến trình trên Linux (`/proc/<pid>/cmdline`) mặc định hiển thị cho người dùng cục bộ khác, việc truyền mật khẩu trực tiếp trên CLI dẫn đến rủi ro leo thang đặc quyền sang `root` qua `su`.

![Xác nhận ranh giới đặc quyền trên máy lab](assets/10-root-privesc-su.png)

---

## 5. Biện pháp phòng thủ & Khắc phục

1. **Không để lộ thông tin đăng nhập phía client:** Xóa sạch tài khoản mặc định/thử nghiệm khỏi ghi chú HTML và mã nguồn frontend trước khi triển khai.
2. **Luôn dùng bộ đọc YAML an toàn:** Sử dụng `yaml.safe_load()` (hoặc `yaml.SafeLoader`) và kiểm tra lược đồ dữ liệu chặt chẽ với mọi tập tin người dùng tải lên.
3. **Không truyền mật khẩu qua tham số dòng lệnh:** Đọc bí mật từ file cấu hình có quyền `0600`, stdin hoặc trình quản lý bí mật; cân nhắc gắn cờ `hidepid=2` cho `/proc` trên máy chủ nhiều người dùng.
