# ContainMe — Ghi chép phân tích Lab TryHackMe

**Ngôn ngữ / Language:** [🇬🇧 English](README.md) | **🇻🇳 Tiếng Việt** | [⬅ Quay lại danh sách](../../README.md)

---

## Tổng quan

- **Nền tảng:** TryHackMe
- **Chủ đề chính:** Khảo sát mạng, kiểm tra thư mục web, thiếu kiểm soát đầu vào tham số, rà soát phân quyền tập tin Linux, phân tách mạng nội bộ, củng cố xác thực cơ sở dữ liệu
- **Mục tiêu:** Ghi nhận các điểm yếu cấu hình trên môi trường lab đa máy chủ và tổng hợp biện pháp phòng thủ.

---

## 1. Khảo sát dịch vụ & Thư mục Web

Bắt đầu bằng việc kiểm tra các cổng đang mở và các đường dẫn web công khai trên máy chủ lab:

```bash
nmap -sS <TARGET_IP> -oN scanning_result.txt
feroxbuster -u 'http://<TARGET_IP>' -w ~/tools/wordlists/common.txt
```

![Kết quả quét cổng ban đầu](assets/01-nmap-scan.png)

![Kết quả dò tìm đường dẫn web](assets/02-feroxbuster-enum.png)

Kiểm tra các trang `info.php` và `index.php` cho thấy tên miền nội bộ `host1.lxd`; tiến hành ánh xạ tên miền này vào `/etc/hosts` để kiểm thử:

![Trang hiển thị thông tin môi trường PHP](assets/03-info-php.png)

![Trang giao diện index.php](assets/04-index-php.png)

---

## 2. Thiếu kiểm soát đầu vào tại `index.php`

Khi kiểm tra tham số truy vấn `path` (`http://host1.lxd/index.php?path=/home`), ứng dụng trả về danh sách thư mục hệ thống do thiếu bộ lọc danh sách trắng, làm lộ thông tin thư mục người dùng `mike` và các tập tin liên quan:

![Kiểm tra tham số path với thư mục /home](assets/05-lfi-command-exec-home.png)

![Kiểm tra các mục bên trong thư mục mike](assets/06-enum-mike-dir.png)

Việc không xác thực nghiêm ngặt dữ liệu đầu vào tạo ra rủi ro thực thi lệnh phía máy chủ trong môi trường lab (nội dung kiểm thử chi tiết được lược bỏ khi công khai):

![Kiểm chứng xử lý dữ liệu mã hóa URL](assets/07-php-reverse-shell-url-encoded.png)

![Xác nhận ngữ cảnh dịch vụ web trong lab](assets/08-www-data-shell.png)

---

## 3. Rà soát phân quyền hệ thống (Máy chủ 1)

Kiểm tra các tệp thực thi tùy chỉnh trong hệ thống và rà soát danh sách phân quyền cho thấy một tệp nhị phân đặt ở vị trí bất thường (`/usr/share/man/zh_TW/crypt`):

![Kiểm tra hành vi tệp thực thi tùy chỉnh](assets/09-cryptshell-binary.png)

![Rà soát cấu hình hệ thống Linux](assets/10-linpeas-execution.png)

![Phát hiện tệp nhị phân có quyền đặc biệt không chuẩn](assets/11-suid-crypt-binary.png)

Kiểm tra cách tệp nhị phân xử lý đối số cho thấy thiếu lớp kiểm soát quyền truy cập, dẫn đến vượt ranh giới đặc quyền quản trị trên Máy chủ 1:

![Kiểm tra xử lý đối số của tệp nhị phân](assets/12-crypt-binary-test.png)

![Xác nhận bối cảnh quản trị trên Máy chủ 1](assets/13-root-privesc-host1.png)

---

## 4. Phân tách mạng nội bộ & Kiểm tra Máy chủ thứ hai

Trên Máy chủ 1, phát hiện khóa riêng SSH (`id_rsa`) của tài khoản `mike` không được đặt mật khẩu bảo vệ cùng với một máy chủ nội bộ thứ hai đang hoạt động trong dải mạng nội bộ:

![Khóa SSH riêng tư không được bảo vệ](assets/14-mike-id-rsa-key.png)

![Phát hiện máy chủ thứ hai trong mạng nội bộ](assets/15-internal-network-discovery.png)

Sử dụng khóa tìm thấy để xác minh khả năng truy cập sang máy chủ thứ hai bằng tài khoản `mike`:

![Kết nối SSH sang Máy chủ 2 trong mạng nội bộ](assets/16-ssh-lateral-movement-host2.png)

---

## 5. Rà soát cấu hình MySQL & Hoàn thành bài Lab (Máy chủ 2)

Kiểm tra danh sách tiến trình (`ps aux`) trên Máy chủ 2 ghi nhận dịch vụ cơ sở dữ liệu MySQL đang hoạt động cục bộ:

![Danh sách tiến trình có dịch vụ MySQL](assets/17-host2-ps-aux-mysql.png)

Kiểm tra kết nối MySQL cho thấy tài khoản `mike` sử dụng mật khẩu yếu/mặc định, cho phép đọc cơ sở dữ liệu `accounts` và bảng `users`:

![Kiểm tra kết nối MySQL ban đầu](assets/18-mysql-no-password-error.png)

![Danh sách cơ sở dữ liệu sau khi đăng nhập](assets/19-mysql-login-databases.png)

![Kiểm tra các bảng trong cơ sở dữ liệu accounts](assets/20-mysql-users-table.png)

![Xem bản ghi tài khoản lưu trữ không an toàn](assets/21-mysql-users-dump.png)

Thông tin xác thực lưu trữ không an toàn cho phép kiểm chứng quyền quản trị trên Máy chủ 2 và kiểm tra tập tin lưu trữ cuối cùng (`mike.zip`) để hoàn thành bài lab:

![Xác nhận ngữ cảnh quản trị trên Máy chủ 2](assets/22-pty-shell-host2-root.png)

![Kiểm tra thư mục /root trên Máy chủ 2](assets/23-host2-root-directory.png)

![Phát hiện tệp nén mike.zip](assets/24-mike-zip-found.png)

![Giải nén và xác nhận hoàn thành bài lab](assets/25-unzip-capture-flag.png)

---

## 6. Biện pháp phòng thủ & Bài học rút ra

1. **Tắt trang gỡ lỗi trên môi trường chạy thật:** Không công khai `phpinfo()` / `info.php` để tránh lộ cấu hình máy chủ và tên miền nội bộ.
2. **Kiểm tra danh sách trắng chặt chẽ:** Không đưa tham số người dùng (`?path=`) vào lệnh hệ điều hành; hãy dùng API tệp an toàn của ngôn ngữ kèm chuẩn hóa đường dẫn.
3. **Giám sát tệp thực thi có quyền đặc biệt:** Thường xuyên kiểm toán các tệp có bit đặc quyền bất thường và áp dụng nguyên tắc đặc quyền tối thiểu.
4. **Bảo vệ khóa SSH & Củng cố CSDL:** Đặt passphrase mạnh cho khóa SSH, phân tách mạng giữa các container/máy chủ, tuyệt đối không dùng mật khẩu yếu hoặc lưu mật khẩu dạng văn bản rõ trong CSDL.
