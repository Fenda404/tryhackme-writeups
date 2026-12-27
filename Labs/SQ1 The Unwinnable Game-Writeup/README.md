# SQ1: The Unwinnable Game — Write-up

<div class="box-quote">
Một bài lab CTF toàn diện kết hợp giữa các lỗ hổng: <mark class="hl-yellow">Cryptographic Signature Bypass (HMAC)</mark>, <mark class="hl-orange">Command Injection</mark>, <mark class="hl-blue">Lateral Movement</mark> và <mark class="hl-pink">Privilege Escalation (Cronjob / Misconfigured Maintenance Script)</mark>.
</div>

<hr class="fancy-hr">

## 1. Tổng quan (Overview)
- **Mục tiêu:** Khai thác ứng dụng web, vượt qua cơ chế xác thực chữ ký số, chiếm quyền thực thi lệnh trên hệ thống, di chuyển ngang (lateral movement) và leo thang đặc quyền lên root để lấy các cờ (flags).
- **Các kỹ năng sử dụng:**
  - Phân tích mã nguồn JavaScript phía client/server (Crypto/HMAC).
  - Web Exploitation: Command Injection.
  - Linux Enumeration & Privilege Escalation.

---

## 2. Giai đoạn 1: Cryptographic / HMAC Bypass (Lấy Flag 1)

### Phân tích mã nguồn
Khi phân tích ứng dụng, ta tìm thấy tệp `sha256.js` xử lý thuật toán băm plaintext kết hợp với HMAC (Message Authentication Code) để tạo chữ ký điểm số (score signature).

![Screenshot 1](assets/img-01-pasted-image-20261227223301.png)
![Screenshot 2](assets/img-02-pasted-image-20261227224320.png)
![Screenshot 3](assets/img-03-pasted-image-20261227224947.png)

### Khai thác & Giả mạo Chữ ký
Xác định được khóa bí mật (secret key) dùng trong HMAC:

![Screenshot 4](assets/img-04-pasted-image-20261227225221.png)

Tiến hành tạo chữ ký hợp lệ với số điểm mong muốn (ví dụ: `score: 100`) dựa trên công thức:
$$\text{sig} = \text{HMAC}(K, H(M))$$
Trong đó $H(M)$ sử dụng thuật toán băm SHA-256.

![Screenshot 5](assets/img-05-pasted-image-20261227225319.png)
![Screenshot 6](assets/img-06-pasted-image-20261227225531.png)

> <span class="badge-ok">Thành công</span>: Gửi request giả mạo điểm số thành công và thu thập được **Flag đầu tiên**.

---

## 3. Giai đoạn 2: Command Injection & Initial Access

### Phát hiện lỗ hổng
Trong quá trình kiểm tra các chức năng hệ thống (nghi ngờ có SQL Injection hoặc Command Injection):

![Screenshot 7](assets/img-07-pasted-image-20261227225954.png)
![Screenshot 8](assets/img-08-pasted-image-20261227225929.png)

Hệ thống gọi script `recover.sh` để tìm kiếm file theo tên đầu vào mà không được sanitize cẩn thận. Điều này dẫn đến lỗ hổng **Command Injection** qua các ký tự phân tách lệnh như `&`, `;`, hoặc `|`.

### Khai thác Reverse Shell
Thử nghiệm lệnh `| ls`:

![Screenshot 9](assets/img-09-pasted-image-20261227233853.png)

Thực thi lệnh thành công, tiến hành dựng netcat listener và bắn reverse shell:

![Screenshot 10](assets/img-10-pasted-image-20261227234756.png)
![Screenshot 11](assets/img-11-pasted-image-20261227234818.png)

> <span class="badge-ok">Thành công</span>: Đã bắt được reverse shell đầu tiên trên hệ thống.

![Screenshot 12](assets/img-12-pasted-image-20261227235023.png)

---

## 4. Giai đoạn 3: Lateral Movement (Chuyển động ngang)

Khảo sát thư mục `/opt/cypher-stream`, ta phát hiện:
- Tệp `keygen.py` có khả năng thực thi và tạo mật khẩu cho relay.
- Tệp `relay-maintenance-runner.py` được tạo bởi `root`, cho phép ghi (`write`) nhưng không cho phép thực thi (`execute`), gợi ý cơ chế tự động chạy ngầm (cronjob/scheduled task).

![Screenshot 13](assets/img-13-pasted-image-20261228000741.png)

Kiểm tra nội dung script, ta tìm thấy mật khẩu của user `operator` được in ra và user `relay` có quyền tương tác:

![Screenshot 14](assets/img-14-pasted-image-20261228001927.png)
![Screenshot 15](assets/img-15-pasted-image-20261228002125.png)

> <span class="badge-ok">Thành công</span>: Chuyển đổi thành công sang user `operator` và lấy được `operator.txt` flag.

---

## 5. Giai đoạn 4: Privilege Escalation to Root (Leo thang đặc quyền)

### Phân tích Maintenance Script
Điểm đến cuối cùng là quyền `root`. Thư mục `maintenance` cho phép ghi tệp mà hệ thống cronjob định kỳ thực thi bằng `/bin/bash` với quyền cao nhất.

![Screenshot 16](assets/img-16-pasted-image-20261228002518.png)

### Thực thi Payload Root Shell
Tạo một bash script chứa lệnh reverse shell hoặc netcat binding để hệ thống tự động chạy qua cronjob:

![Screenshot 17](assets/img-17-pasted-image-20261228003308.png)
![Screenshot 18](assets/img-18-pasted-image-20261228003335.png)

> <span class="badge-ok">Rooted</span>: Nhận được kết nối reverse shell với quyền `root` tuyệt đối, thu thập flag cuối cùng hoàn tất bài lab!

---

## 6. Tổng kết (Conclusion)
- **Đánh giá:** Bài lab chất lượng, kết hợp nhiều kỹ năng thực chiến từ Phân tích mã nguồn ứng dụng (Crypto/HMAC), Web Hacking (Command Injection), đến Linux Privilege Escalation thông qua Cronjob / File Permissions.
