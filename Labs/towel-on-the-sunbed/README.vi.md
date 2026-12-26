# Towel on the Sunbed — Bài giải TryHackMe

**Ngôn ngữ / Language:** [🇬🇧 English](README.md) | **🇻🇳 Tiếng Việt** | [⬅ Quay lại danh sách](../../README.md)

---

## Tổng quan

- **Nền tảng:** TryHackMe
- **Trọng tâm:** Lỗ hổng logic ứng dụng web & Race Condition (Điều kiện tranh chấp)
- **Kỹ thuật sử dụng:** Quét cổng (`Nmap`), phân tích HTTP (`Burp Suite`), kiểm tra giới hạn tần suất (`HTTP 429`), gửi đồng thời nhiều request trong cùng một đợt (Single-Packet / Parallel Batching)

---

## 1. Trinh sát (Reconnaissance)

Tiến hành quét cổng và dịch vụ trên máy mục tiêu bằng `nmap`:

```bash
nmap -T4 -sV -sC <TARGET_IP> -oN scanning_result.txt
```

![Kết quả quét Nmap cho thấy cổng 3000 đang mở](assets/01-nmap-scan-port-3000.png)

**Kết quả:** Phát hiện cổng `3000` đang mở dịch vụ web HTTP.

---

## 2. Khảo sát ứng dụng Web

Truy cập `http://<TARGET_IP>:3000` và bắt lưu lượng qua Burp Suite để phân tích:

![Giao diện đăng nhập trên cổng 3000 qua Burp Suite](assets/02-burp-login-page.png)

Trang web có biểu mẫu đăng nhập. Thử kiểm tra SQL Injection cơ bản không thành công, nên ta tiến hành đăng ký một tài khoản người dùng mới để khảo sát các tính năng bên trong.

![Đăng ký tài khoản mới](assets/03-register-account.png)

Sau khi đăng nhập, quan sát tổng quan giao diện chính:

![Tổng quan giao diện sau khi đăng nhập](assets/04-dashboard-claim-reward.png)

---

## 3. Phân tích chức năng & Lỗ hổng logic

Trên giao diện có nút **Claim Reward** (nhận thưởng). Khi bấm 1 lần, hệ thống báo lần nhận tiếp theo (`next claim`) phải đợi sau 1 ngày.

Thử gửi lặp lại từng request qua Burp Suite thì máy chủ trả về mã lỗi **`HTTP 429` (Too Many Requests)**:

![Gửi lặp request qua Burp Suite nhận lỗi HTTP 429](assets/05-burp-rate-limit-429.png)

Kiểm tra tiếp khu vực **Vault** (kho lưu trữ) để xác định điều kiện mở khóa cờ (flag):

![Truy cập kiểm tra khu vực Vault](assets/06-vault-access.png)

---

## 4. Kiểm chứng Race Condition bằng gửi đồng thời nhiều Request

Thay vì gửi từng request rời rạc, ta áp dụng kỹ thuật gom nhiều request nhận thưởng và gửi **đồng thời trong cùng một lượt** (Send group in parallel / Single-packet) trên Burp Suite Repeater để kiểm tra xem máy chủ có khóa đồng bộ giao dịch hay không:

![Gom và gửi đồng thời nhiều request trong Burp Suite](assets/07-race-condition-single-packet-attack.png)

Do phía máy chủ kiểm tra điều kiện và cập nhật trạng thái nhận thưởng không theo cơ chế nguyên tử (non-atomic), nhiều request đi qua cùng lúc trước khi bộ đếm thời gian chờ được ghi nhận — giúp tích lũy đủ điểm mở Vault và lấy được cờ.

![Kết quả mở khóa Vault và thu được cờ](assets/08-race-condition-result-flag.png)

---

## 5. Biện pháp phòng thủ & Bài học rút ra

1. **Khóa giao dịch nguyên tử ở tầng CSDL:** Sử dụng ràng buộc duy nhất (`UNIQUE(user_id, claim_date)`), khóa dòng (`SELECT ... FOR UPDATE`) hoặc cập nhật có điều kiện nguyên tử để chỉ duy nhất 1 request được phép thành công.
2. **Dùng khóa phân tán (Distributed Lock / Mutex):** Với các API thay đổi số dư hoặc phần thưởng, cần khóa theo `user_id` trong suốt quá trình xử lý.
3. **Không dựa riêng vào Rate Limiting (`HTTP 429`):** Rate limit truyền thống không đủ ngăn Race Condition nếu nhiều request đến đồng thời trong cùng một gói tin TCP/HTTP2.
