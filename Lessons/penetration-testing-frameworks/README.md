# 🛡️ Tổng quan về Penetration Testing Frameworks

Các framework kiểm thử xâm nhập (Penetration Testing Frameworks) cung cấp một cấu trúc chuẩn hóa, phương pháp luận rõ ràng và quy trình nhất quán để đảm bảo đánh giá bảo mật toàn diện, khách quan và đáng tin cậy.

---

## 📌 1. Vai trò của các Framework
- **Chuẩn hóa quy trình:** Đảm bảo không bỏ sót các bề mặt tấn công quan trọng.
- **Định hướng hoạt động:** Giúp kiểm thử viên có lộ trình rõ ràng từ trinh sát đến khai thác và báo cáo.
- **Giảm thiểu rủi ro:** Tránh gây gián đoạn hệ thống hoặc tấn công ngoài phạm vi cho phép (Scope).
- **Hỗ trợ tuân thủ:** Đáp ứng các tiêu chuẩn bảo mật quốc tế (PCI-DSS, ISO 27001, HIPAA).

---

## 🔍 2. Các Khung công cụ (Frameworks) Phổ biến
1. **OSSTMM** (*Open Source Security Testing Methodology Manual*): Phương pháp luận kiểm tra bảo mật khoa học, tập trung vào đo lường thực tế (RAVs).
2. **OWASP WSTG** (*Web Security Testing Guide*): Tiêu chuẩn vàng cho kiểm thử bảo mật ứng dụng web.
3. **NIST SP 800-115** (*Technical Guide to Information Security Testing and Assessment*): Hướng dẫn kỹ thuật của NIST về kiểm tra và đánh giá an toàn thông tin.
4. **PTES** (*Penetration Testing Execution Standard*): Tiêu chuẩn thực thi kiểm thử xâm nhập chia làm 7 giai đoạn từ Pre-engagement đến Reporting.
5. **ISSAF** (*Information Systems Security Assessment Framework*): Khung đánh giá chi tiết theo từng miền công nghệ.

---

## ⚙️ 3. Chi tiết 4 Pha trong OSSTMM

### Pha 1: Induction (Khởi tạo)
- **Nội dung:** Enumeration (liệt kê) và xác thực (validation).
- **Hành động:** Truy vấn DNS, kiểm tra Certificate Transparency, lập bản đồ và xác thực các tài sản tồn tại thực tế (`vpn`, `mail`, `portal`).

### Pha 2: Interaction (Tương tác)
- **Nội dung:** Định tính (qualification) và định lượng (quantification).
- **Hành động:** Thăm dò chủ động, nhận diện công nghệ (fingerprint), đo lường bề mặt tấn công (ví dụ: phát hiện 12 dịch vụ trên 8 host, 4 dịch vụ chưa xác thực).

### Pha 3: Inquiry (Điều tra)
- **Nội dung:** Privilege escalation và kiểm tra leo thang xác thực.
- **Hành động:** Kiểm tra xem lỗ hổng (như IDOR) có thể khai thác để truy cập trái phép dữ liệu nhạy cảm hay không.

### Pha 4: Intervention (Can thiệp)
- **Nội dung:** Cách ly (quarantine), kiểm toán (audit), và nhử mồi (enticement).
- **Hành động:** Xử lý phát hiện, vá lỗi, kiểm tra diện rộng và cài đặt token bẫy (canary) để kiểm tra phát hiện nội bộ.

---

## 📊 4. Chỉ số đánh giá rủi ro RAVs (Risk Assessment Values)
- **Khái niệm:** Hệ thống đo lường khách quan của OSSTMM thay thế cho các thang điểm định tính chủ quan (như CVSS truyền thống).
- **Thành phần:** Dựa trên các yếu tố tương tác thực tế, thời gian, quyền hạn và khả năng tiếp cận để lượng hóa mức độ rủi ro chính xác của tổ chức.

## 2. OWASP Web Security Testing Guide (WSTG)

### Tổng quan
Khi kiểm thử một ứng dụng web (ví dụ: sàn thương mại điện tử với đăng ký, giỏ hàng, thanh toán, theo dõi đơn hàng), bề mặt tấn công rất rộng lớn khiến tester dễ bỏ sót lỗ hổng hoặc kiểm tra trùng lặp. **OWASP WSTG** giải quyết vấn đề này bằng một khung công cụ toàn diện, do cộng đồng phát triển, tổ chức thành **hơn 90 trường hợp kiểm thử (test cases)** chia thành **12 danh mục**:
- Information gathering, Configuration & deployment management, Identity management, Authentication, Authorization, Session management, Input validation, Error handling, Cryptography, Business logic, Client-side testing, và API testing.
- Mỗi test case đều có mã định danh cụ thể (ví dụ: `WSTG-INPV-01`) kèm hướng dẫn từng bước.
- Áp dụng **phương pháp dựa trên rủi ro (risk-based approach)**: ưu tiên lỗ hổng theo khả năng khai thác và mức độ ảnh hưởng.

---

### Vòng đời kiểm thử qua 5 giai đoạn SDLC (Software Development Life Cycle)
WSTG không xem bảo mật là một sự kiện đơn lẻ mà tích hợp xuyên suốt vòng đời phát triển phần mềm:

- **Pha 1: Trước khi phát triển (Before development)**
  - *Mục tiêu:* Thiết lập yêu cầu bảo mật và nghĩa vụ pháp lý từ đầu (ví dụ: tuân thủ `PCI DSS`, tiêu chuẩn vá lỗ hổng).
- **Pha 2: Định nghĩa và thiết kế (Definition & Design)**
  - *Mục tiêu:* Xem xét kiến trúc, xây dựng mô hình đe dọa (threat models) cho luồng thanh toán, thiết kế rate-limiting và kiểm tra đầu vào.
- **Pha 3: Trong khi phát triển (During Development)**
  - *Mục tiêu:* Đánh giá mã nguồn thông qua review, kiểm tra các module xác thực (`WSTG-ATHN`) để phát hiện sớm lỗi (ví dụ: token reset mật khẩu không hết hạn).
- **Pha 4: Khi triển khai (During Deployment)**
  - *Mục tiêu:* Xác thực kiểm soát bảo mật trên môi trường production/staging (kiểm tra tài khoản mặc định, cấu hình TLS, endpoint debug).
- **Pha 5: Bảo trì và vận hành (Maintenance & Operations)**
  - *Mục tiêu:* Duy trì bảo mật hậu ra mắt thông qua kiểm tra định kỳ mỗi khi có tính năng mới cập nhật.

---

### Đánh giá (Ưu & Nhược điểm)
- **Ưu điểm:** Cung cấp lộ trình thực tế, chi tiết với >90 test cases; được cộng đồng toàn cầu cập nhật liên tục theo các kiến trúc hiện đại (SPA, microservices).
- **Nhược điểm:** Thực hiện đầy đủ tất cả test cases có thể khó khả thi với đội ngũ hạn chế về nguồn lực; nguy cơ mắc bệnh "tư duy kiểm tra danh sách" (checklist mentality) thay vì tư duy phản biện tổng thể.

## 🎯 Bài tập & Câu hỏi ôn tập OWASP WSTG

### 1. Định dạng Mã định danh (Identifier Format)
* **Câu hỏi:** WSTG tổ chức các trường hợp kiểm thử bằng định dạng mã định danh cụ thể. Bạn sẽ tìm mã định danh nào để tìm các trường hợp kiểm thử liên quan đến **Xác thực đầu vào (Input Validation)**?
* **Đáp án đúng:** <mark class="hl-yellow">`WSTG-INPV`</mark>

---

### 2. Tích hợp SDLC (Software Development Life Cycle)
* **Câu hỏi:** Một đội ngũ phát triển vừa hoàn thành việc lập trình một tính năng mới và muốn kiểm tra tính năng đó dựa trên WSTG trước khi triển khai (deployment). Họ đang ở giai đoạn mấy trong quy trình 5 pha tích hợp SDLC?
* **Đáp án đúng:** <mark class="hl-green">Pha 3 hoặc Pha 4 (Triển khai / Deployment & Trước khi phát hành)</mark>

## NIST SP 800-115: Technical Guide to Information Security Testing and Assessment

### Tổng quan
NIST SP 800-115 được thiết kế cho các cơ quan chính phủ và các doanh nghiệp lớn cần một phương pháp đánh giá bảo mật có tính hệ thống, tuân thủ các tiêu chuẩn liên bang và có khả năng giải trình cao trước các kiểm toán viên.

### 3 Mục tiêu cốt lõi
1. **Xác định lỗ hổng:** Tìm kiếm các điểm yếu trong hệ thống.
2. **Kiểm chứng kiểm soát bảo mật:** Đảm bảo các biện pháp bảo vệ đang hoạt động đúng cách.
3. **Đánh giá khả năng khai thác:** Xác định mức độ rủi ro thực tế nếu lỗ hổng bị tấn công.

### 3 Pha thực hiện
*   **Planning (Lập kế hoạch):** Xác định phạm vi, quy tắc tham gia (Rules of Engagement - ROE) và xây dựng kế hoạch kiểm thử chi tiết.
*   **Execution (Thực hiện):** Bao gồm 4 kỹ thuật chính:
    *   *Review:* Xem xét tài liệu, cấu hình.
    *   *Target Identification:* Nhận diện mục tiêu.
    *   *Vulnerability Validation:* Xác thực lỗ hổng.
    *   *Penetration Testing:* Kiểm thử xâm nhập thực tế.
*   **Post-Testing (Sau kiểm thử):** Phân tích kết quả, ưu tiên rủi ro và đề xuất chiến lược khắc phục.

### Đánh giá
*   **Ưu điểm:** Tính linh hoạt cao, độ uy tín lớn trong môi trường chính phủ/doanh nghiệp.
*   **Nhược điểm:** Không bắt buộc, đòi hỏi nhân sự có trình độ chuyên môn cao để triển khai hiệu quả.

## 5. PTES (Penetration Testing Execution Standard)

### Overview
PTES là tiêu chuẩn thực tế tập trung vào quy trình từ đầu đến cuối (end-to-end) của một dự án penetration testing thực tế, phản ánh chính xác luồng công việc từ cuộc gọi đầu tiên của khách hàng đến khi bàn giao báo cáo.

### 7 Pha chi tiết của PTES
1. **Pre-Engagement Interactions (Tương tác trước khi bắt đầu):** Thống nhất phạm vi, quy tắc tham gia (Rules of Engagement - ROE) và các vấn đề pháp lý.
2. **Intelligence Gathering (Thu thập thông tin):** Thu thập thông tin mục tiêu qua cả hai hình thức chủ động và thụ động.
3. **Threat Modeling (Mô hình hóa mối đe dọa):** Xác định các kịch bản tấn công dựa trên tài sản có giá trị và các mối đe dọa thực tế.
4. **Vulnerability Analysis (Phân tích lỗ hổng):** Tìm kiếm và xác định lỗ hổng bằng cả công cụ tự động lẫn kỹ thuật thủ công.
5. **Exploitation (Khai thác):** Thực hiện khai thác có chủ đích để chứng minh mức độ ảnh hưởng thực tế.
6. **Post-Exploitation (Hậu khai thác):** Duy trì quyền truy cập, leo thang đặc quyền, di chuyển ngang (lateral movement) và thu thập dữ liệu nhạy cảm.
7. **Reporting (Báo cáo):** Tổng hợp kết quả, đánh giá mức độ rủi ro và đưa ra khuyến nghị khắc phục chi tiết cho khách hàng.

---

## ⚖️ 6. Bảng so sánh nhanh các Penetration Testing Frameworks

| Tiêu chí | OSSTMM | OWASP WSTG | NIST SP 800-115 | PTES |
| :--- | :--- | :--- | :--- | :--- |
| **Trọng tâm chính** | Đo lường khoa học & định lượng bảo mật (RAVs) | Bảo mật ứng dụng Web toàn diện (>90 test cases) | Tiêu chuẩn kỹ thuật liên bang & kiểm toán chính phủ | Quy trình thực tế end-to-end từ hợp đồng đến báo cáo |
| **Đối tượng áp dụng** | Doanh nghiệp cần đo lường vận hành mạng/vật lý | Nhà phát triển & tester ứng dụng web | Cơ quan chính phủ, doanh nghiệp lớn, kiểm toán viên | Các công ty pentest thương mại, red team |
| **Độ phức tạp** | Cao, quy chuẩn chặt chẽ | Trung bình - Cao (chi tiết theo phân loại) | Trung bình (mang tính hướng dẫn khung) | Thực tế cao, linh hoạt theo dự án |

---

## 📌 7. Lời khuyên lựa chọn Framework
* **Dự án Web App riêng lẻ:** Sử dụng **OWASP WSTG** làm cẩm nang kiểm thử chuẩn.
* **Đánh giá hạ tầng mạng doanh nghiệp thương mại:** Sử dụng **PTES** để đảm bảo không bỏ sót các bước từ hậu khai thác đến báo cáo.
* **Đánh giá tuân thủ hành chính / Nhà nước:** Áp dụng **NIST SP 800-115** để đáp ứng các yêu cầu kiểm toán khắt khe.
* **Đo lường định lượng và chỉ số bảo mật thực tế:** Kết hợp các phương pháp đo lường của **OSSTMM**.

---
*Reference: OSSTMM, OWASP WSTG v4.2+, NIST SP 800-115, PTES (pentest-standard.org)*

## 5. ISSAF (Information Systems Security Assessment Framework)

### Tổng quan
* **Định nghĩa:** Khung đánh giá bảo mật hệ thống thông tin nguồn mở, được phát triển bởi Open Information Systems Security Group (OISSG).
* **Phiên bản cuối:** v0.2.1 (xuất bản khoảng năm 2006, **không còn được duy trì tích cực**).
* **Giá trị hiện tại:** Dù các hướng dẫn về công cụ đã lỗi thời, mô hình đánh giá 9 bước của ISSAF vẫn là một trong những tài liệu trực quan nhất mô phỏng cách kẻ tấn công (APT) tiến sâu vào môi trường mục tiêu (tương tự khái niệm Cyber Kill Chain).

---

### 3 Pha thực hiện (Kịch bản: TechBridge Solutions)

#### Pha 1: Planning and Preparation (Lập kế hoạch & Chuẩn bị)
* Xác định phạm vi (mạng doanh nghiệp, Git server, cổng quản lý dự án).
* Thiết lập quy tắc giao tiếp, liên hệ khẩn cấp và các ràng buộc (không làm gián đoạn sản xuất trong giờ làm việc).

#### Pha 2: Assessment (Đánh giá - Mô hình 9 bước)
1. **Information gathering:** Thu thập thông tin công khai (DNS, WHOIS, LinkedIn, tin tuyển dụng).
2. **Network mapping:** Lập bản đồ mạng (IP bên ngoài, VPN, cổng thông tin, bên trong có Git và Jenkins server).
3. **Vulnerability identification:** Quét lỗ hổng (CMS lỗi thời, Jenkins chưa xác thực).
4. **Penetration:** Khai thác ban đầu (Khai thác Jenkins để thực thi lệnh).
5. **Gaining access and privilege escalation:** Leo thang đặc quyền (Lấy thông tin xác thực dịch vụ triển khai sang Git server).
6. **Enumerating further:** Khảo sát sâu hơn (Khám phá API keys, chuỗi kết nối DB, mã nguồn).
7. **Compromise remote users/sites (Lateral movement):** Di chuyển ngang sang máy trạm lập trình viên và mail server.
8. **Maintaining access:** Duy trì quyền truy cập (mô phỏng cửa hậu trên pipeline CI/CD).
9. **Covering tracks:** Xóa dấu vết (đánh giá nhật ký ghi log và điểm mù).

#### Pha 3: Reporting and Cleanup (Báo cáo & Dọn dẹp)
* Tổng hợp lỗ hổng theo mức độ rủi ro, gỡ bỏ artifact thử nghiệm, khôi phục trạng thái ban đầu.

---

### Hạn chế & Lưu ý
* **Không còn duy trì:** Các hướng dẫn về công cụ đã quá cũ (hơn một thập kỷ).
* **Ứng dụng:** Chỉ nên học hỏi tư duy mô hình tấn công (adversarial logic), không dùng để tra cứu công cụ thực tế.

---

## 📝 Bài tập & Câu hỏi ôn tập

### 1. OWASP WSTG
* **Mã định danh cho kiểm tra xác thực đầu vào:** `WSTG-INPV`
* **Giai đoạn SDLC khi kiểm tra trước khi triển khai (Deployment):** Giai đoạn triển khai / trước phát hành (Deployment/Pre-production).

### 2. ISSAF
* **Bước thứ 9 và cũng là bước cuối cùng trong mô hình 9 bước của ISSAF là gì?**
  * **Đáp án:** <mark class="hl-yellow">Covering tracks</mark> (Xóa dấu vết).

## MITRE ATT&CK
MITRE ATT&CK (Adversarial Tactics, Techniques, and Common Knowledge) không phải là một framework kiểm thử xâm nhập (pentest) truyền thống, mà là một **cơ sở tri thức về hành vi của đối thủ** dựa trên các quan sát thực tế.

### 1. Cấu trúc Ma trận (The Matrix)
*   **Cột (Tactics):** Đại diện cho các mục tiêu cấp cao của đối thủ (Tại sao họ thực hiện hành động đó). Có 14 chiến thuật trong ma trận Enterprise.
*   **Hàng (Techniques):** Đại diện cho các phương pháp cụ thể mà đối thủ sử dụng để đạt được mục tiêu chiến thuật (Làm thế nào để thực hiện). Nhiều kỹ thuật được chia nhỏ thành các **Sub-techniques**.

### 2. Vai trò: Bổ sung thay vì Thay thế
*   **PTES/OSSTMM:** Là quy trình chẩn đoán (các bước cần làm để kiểm thử).
*   **MITRE ATT&CK:** Là từ điển y khoa (cung cấp thuật ngữ chuẩn hóa để gọi tên và phân loại những gì quan sát được).

### 3. Ví dụ ánh xạ (Mapping)
| Phát hiện (Finding) | Chiến thuật (Tactic) | Kỹ thuật (Technique ID) |
| :--- | :--- | :--- |
| Phishing email | Initial Access | Phishing: Spearphishing Attachment (T1566.001) |
| Khai thác Tomcat | Initial Access | Exploit Public-Facing Application (T1190) |
| Trích xuất credentials | Credential Access | OS Credential Dumping (T1003) |
| Di chuyển ngang | Lateral Movement | Use Alternate Authentication Material (T1550) |
| Truy cập DB | Collection | Data from Information Repositories (T1213) |

---

### 4. Câu hỏi ôn tập
1. **In the ATT&CK matrix, what do the columns represent?**
   * Trả lời: **Tactics** (Chiến thuật - mục tiêu cấp cao của đối thủ).
2. **In the ATT&CK matrix, what do the rows within each column represent?**
   * Trả lời: **Techniques** (Kỹ thuật - phương pháp cụ thể để đạt mục tiêu).
3. **You compromised a web server by exploiting an unpatched vulnerability in its public-facing application. What ATT&CK technique ID would you use to classify this finding?**
   * Trả lời: **T1190** (Exploit Public-Facing Application).

## Specialized Security Frameworks (Các Khung Bảo Mật Chuyên Ngành)

Trong thực tế, tùy thuộc vào ngành nghề, nền tảng công nghệ hoặc hành lang pháp lý của khách hàng, bạn có thể cần tiếp cận các framework chuyên biệt giải quyết các bài toán cụ thể. 

Dưới đây là 5 framework chuyên ngành bổ sung:

### 1. WASC Threat Classification (Phân loại mối đe dọa WASC)
* **Chủ sở hữu:** Web Application Security Consortium.
* **Nội dung:** Phân loại các lỗ hổng ứng dụng web và kiểu tấn công (ví dụ: lỗi xác thực, rò rỉ thông tin, lạm dụng chức năng).
* **Trạng thái hiện tại:** Đã phần lớn lỗi thời và được thay thế bởi OWASP Top Ten / WSTG, nhưng vẫn có thể xuất hiện trong các tài liệu cũ hoặc yêu cầu tuân thủ lịch sử.

### 2. CSA Cloud Controls Matrix (CCM)
* **Chủ sở hữu:** Cloud Security Alliance (CSA).
* **Nội dung:** Khung kiểm soát bảo mật dành riêng cho điện toán đám mây, trải rộng trên 17 lĩnh vực (bảo mật dữ liệu, quản lý định danh IAM, an ninh hạ tầng...) và đồng bộ với ISO 27001, NIST, PCI DSS.
* **Ứng dụng:** Đây là công cụ **quản trị và tuân thủ (governance & compliance)** chứ không phải phương pháp pentest. Dùng khi đánh giá tư thế bảo mật cloud (Cloud Security Posture Assessment).

### 3. OWASP Mobile Application Security Testing Guide (MASTG)
* **Chủ sở hữu:** OWASP.
* **Nội dung:** Cẩm nang kiểm thử bảo mật ứng dụng di động (Android & iOS) bao gồm lưu trữ dữ liệu, mã hóa, giao tiếp mạng, tương tác nền tảng và chất lượng mã nguồn. Đi kèm tiêu chuẩn xác thực **MASVS**.
* **Ứng dụng:** Cẩm nang tiêu chuẩn khi kiểm thử ứng dụng mobile (ví dụ: ứng dụng ngân hàng di động, cổng thông tin y tế).

### 4. PCI DSS Penetration Testing Guidelines (Yêu cầu 11.4)
* **Chủ sở hữu:** Payment Card Industry Security Standards Council.
* **Nội dung:** Yêu cầu pháp lý bắt buộc đối với mọi tổ chức lưu trữ, xử lý hoặc truyền tải dữ liệu thẻ thanh toán (Cardholder Data). Yêu cầu pentest định kỳ hàng năm và sau các thay đổi lớn, bao gồm cả ngoại vi và mạng nội bộ, cùng xác thực phân đoạn mạng (segmentation).
* **Ứng dụng:** Các dự án pentest cho nhà bán lẻ, cổng thanh toán hoặc hệ thống tài chính liên quan đến thẻ.

### 5. CBEST Framework
* **Chủ sở hữu:** Ngân hàng Trung ương Anh (Bank of England) phối hợp với ngành tài chính UK.
* **Nội dung:** Khung kiểm thử xâm nhập dựa trên **tình báo đe dọa (threat-intelligence-led)** dành riêng cho các tổ chức tài chính tại Anh (ngân hàng, bảo hiểm, hạ tầng thị trường tài chính). 
* **Ứng dụng:** Mô phỏng các kịch bản tấn công tinh vi sát với các nhóm hacker thực tế (APT) nhắm vào ngành tài chính UK.

---

### Bảng so sánh nhanh các Framework chuyên ngành

| Framework | Lĩnh vực chính | Loại hình | Duy trì tích cực? | Khi nào bạn sẽ sử dụng? |
| :--- | :--- | :--- | :--- | :--- |
| **WASC Threat Classification** | Ứng dụng Web | Phân loại mối đe dọa | Không (Đã bị OWASP thay thế) | Tài liệu cũ, tham chiếu lịch sử |
| **CSA Cloud Controls Matrix (CCM)** | Môi trường Cloud | Kiểm soát quản trị / Tuân thủ | Có | Đánh giá tư thế bảo mật cloud |
| **OWASP MASTG** | Ứng dụng Di động (Android/iOS) | Cẩm nang kiểm thử | Có | Kiểm thử bảo mật ứng dụng di động |
| **PCI DSS Penetration Testing** | Môi trường thẻ thanh toán | Yêu cầu pháp lý (Mandate) | Có (v4.0) | Mọi dự án có xử lý dữ liệu thẻ tín dụng |
| **CBEST Framework** | Ngành tài chính Vương quốc Anh | Pentest dựa trên Threat Intelligence | Có | Kiểm thử các tổ chức tài chính tại UK |

---

### 📝 Câu hỏi thực hành (Specialized Frameworks)

1. **Khách hàng của bạn là một nhà bán lẻ trực tuyến ở Châu Âu xử lý thanh toán thẻ tín dụng qua trang web của họ. Framework nào từ bài học này quy định trực tiếp các yêu cầu kiểm thử xâm nhập cho dự án này?**
   * **Đáp án:** <mark class="hl-yellow">PCI DSS Penetration Testing Guidelines (hoặc Yêu cầu PCI DSS 11.4)</mark>

2. **Một khách hàng yêu cầu bạn đánh giá bảo mật ứng dụng ngân hàng chạy trên hệ điều hành iOS của họ, bao gồm cách ứng dụng lưu trữ thông tin xác thực cục bộ và giao tiếp với các backend API. Framework nào là tài liệu tham khảo kiểm thử phù hợp nhất?**
   * **Đáp án:** <mark class="hl-green">OWASP Mobile Application Security Testing Guide (OWASP MASTG)</mark>

3. **Đội ngũ của bạn đang đánh giá cơ sở hạ tầng AWS của khách hàng để xác định xem cấu hình đám mây của họ có đáp ứng các tiêu chuẩn bảo mật ngành hay không. Họ không yêu cầu kiểm thử xâm nhập mà là đánh giá các biện pháp kiểm soát (controls assessment). Framework nào là phù hợp nhất?**
   * **Đáp án:** <mark class="hl-blue">CSA Cloud Controls Matrix (CCM)</mark>

---

## 8. Lựa chọn Framework Kiểm thử Xâm nhập (Framework Selection)

Trong thực tế, việc lựa chọn framework không phải lúc nào cũng là một lựa chọn đơn lẻ. Các cuộc đánh giá thường kết hợp một framework chính (structure the overall methodology) và các framework bổ trợ để đáp ứng các yêu cầu về quy định, nền tảng hoặc báo cáo.

### Các Tiêu Chí Lựa Chọn (Selection Criteria)
1. **Phạm vi đánh giá và loại mục tiêu (Engagement scope and target type):** 
   - Kiểm thử ứng dụng web $\rightarrow$ **OWASP WSTG**
   - Ứng dụng di động $\rightarrow$ **OWASP MASTG**
   - Kiểm thử mạng toàn diện $\rightarrow$ **PTES** hoặc **OSSTMM**
   - Đa kênh (bao gồm vật lý và yếu tố con người) $\rightarrow$ Mô hình 5 kênh của **OSSTMM**.
2. **Yêu cầu tuân thủ và pháp lý (Regulatory and compliance requirements):**
   - Xử lý thẻ thanh toán $\rightarrow$ **PCI DSS**
   - Tổ chức tài chính tại Vương quốc Anh $\rightarrow$ **CBEST** (dưới sự giám sát của Ngân hàng Anh).
   - Cơ quan chính phủ Mỹ / nhà thầu liên bang $\rightarrow$ **NIST SP 800-115**.
3. **Nhu cầu đo lường, lặp lại định lượng (Need for quantifiable, repeatable results):**
   - So sánh tiến độ bảo mật qua các năm hoặc giữa các đội ngũ khác nhau $\rightarrow$ Hệ thống chỉ số RAV của **OSSTMM**.
4. **Năng lực đội ngũ và nguồn lực (Team expertise and available resources):**
   - Đội ngũ nhỏ kiểm thử mạng doanh nghiệp tiêu chuẩn $\rightarrow$ **PTES** cung cấp quy trình thực tế, rõ ràng mà không quá cồng kềnh.

---

### Bài Tập Tình Huống Thực Tế (Scenario Practice)

* **Tình huống 1 (Bệnh viện khu vực):** Cần đánh giá cổng thông tin web bệnh nhân và mạng nội bộ, tuân thủ HIPAA, cần tóm tắt điều hành rõ ràng cho hội đồng quản trị.
  * **Giải pháp:** **PTES** làm khung tổng thể (cung cấp luồng từ đầu đến cuối và báo cáo điều hành), kết hợp **OWASP WSTG** cho phần web và **MITRE ATT&CK** để minh họa hành vi tấn công thực tế.
* **Tình huống 2 (Ngân hàng đa quốc gia tại London):** Yêu cầu kiểm thử tuân thủ quy định của Anh, bắt đầu bằng đánh giá tình báo đe dọa (threat intelligence).
  * **Giải pháp:** **CBEST** (do Ngân hàng Anh công nhận và bắt buộc quy trình định hình mối đe dọa riêng).
* **Tình huống 3 (Startup SaaS):** Cần hai công ty bảo mật kiểm tra độc lập trong 2 năm liên tiếp để so sánh kết quả trực tiếp nhằm cải thiện bảo mật.
  * **Giải pháp:** Sử dụng chỉ số RAV của **OSSTMM** để đo lường định lượng theo thời gian, kết hợp **OWASP WSTG** cho các bài kiểm tra web cụ thể.
* **Tình huống 4 (Công ty Fintech):** Kiểm thử ứng dụng ngân hàng di động trên Android và iOS có xử lý giao dịch thẻ tín dụng.
  * **Giải pháp:** Kết hợp **OWASP MASTG** (cho kiểm thử ứng dụng di động) và **PCI DSS** (đáp ứng quy định dữ liệu chủ thẻ).

---

### Câu Hỏi Ôn Tập
1. Một cơ quan liên bang Hoa Kỳ cần đánh giá bảo mật mạng nội bộ theo hướng dẫn liên bang, bao gồm xem xét tài liệu và kiểm thử xâm nhập chủ động. Framework chính tự nhiên nhất là gì?
   * *Đáp án:* **NIST SP 800-115**
2. Khách hàng của bạn là công ty thương mại điện tử có web, ứng dụng di động và hệ thống thanh toán. Kể tên 3 framework tương ứng theo thứ tự: kiểm thử web, kiểm thử di động, quy định thẻ thanh toán (phân tách bằng dấu phẩy).
   * *Đáp án:* **OWASP WSTG, OWASP MASTG, PCI DSS**
