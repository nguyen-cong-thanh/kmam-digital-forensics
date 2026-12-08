# Đề cương: Điều tra số các cuộc tấn công ứng dụng web

Môn học: Điều tra số (bậc thạc sĩ, ngành An toàn thông tin). Nhóm 5 thành viên.

Tên đề tài: Điều tra số các cuộc tấn công ứng dụng web: từ nội dung CHFI v11 đến quy trình theo ISO/IEC 27043 và thực nghiệm tái dựng chuỗi tấn công.

Sản phẩm nộp: báo cáo Word (soạn bằng Markdown tại `docs/report*.md`, xuất `.docx`) và slide thuyết trình.

Ký hiệu trong đề cương:

- [C]: nội dung bám theo CHFI v11, Module 10 "Investigating Web Attacks" (Exam Blueprint v3). Giáo trình của giảng viên có thể dùng phiên bản cũ hơn, trong đó module này mang số thứ tự khác.
- [M]: nội dung mở rộng từ tiêu chuẩn, pháp luật và nghiên cứu gần đây.

Trạng thái tra cứu nguồn: cập nhật đến 08/12/2026.

## 1. Cấu trúc báo cáo

### LỜI NÓI ĐẦU

- [M] Bối cảnh: theo Verizon DBIR 2026, khai thác lỗ hổng là vectơ xâm nhập ban đầu hàng đầu (31%).
- Mục tiêu, đối tượng, phạm vi, phương pháp nghiên cứu.
- Tóm tắt kết quả chính.
- Giới thiệu nội dung từng chương.

### CHƯƠNG I. TỔNG QUAN VỀ ĐIỀU TRA SỐ ỨNG DỤNG WEB

- 1.1. [C] Khái niệm điều tra số ứng dụng web và kiến trúc ứng dụng web.
- 1.2. [C] Thách thức trong điều tra số ứng dụng web.
  - [M] Bổ sung: HTTPS; CDN và reverse proxy làm mất địa chỉ IP gốc; microservice và container; nhật ký bị xoay vòng hoặc ghi đè.
- 1.3. [C] Các mối đe dọa đối với ứng dụng web.
  - [M] Cập nhật theo OWASP Top 10:2025 và CWE Top 25 năm 2025.
  - [M] Ánh xạ sang MITRE ATT&CK v20, gồm T1190 và T1505.003.
- 1.4. [C] Dấu hiệu nhận biết tấn công web.
- 1.5. [M] Tổng quan nghiên cứu liên quan.
  - Hướng nghiên cứu: tái dựng sự kiện từ log, phát hiện bất thường, phân tích log bằng LLM, phát hiện web shell.
  - Bộ dữ liệu công khai: CSIC 2010, AIT Log Data Set V2.0, ForenWebLog.

### CHƯƠNG II. CƠ SỞ PHÁP LÝ, TIÊU CHUẨN VÀ QUY TRÌNH ĐIỀU TRA

- 2.1. [C] Nhật ký là chứng cứ.
  - Tiêu chí chấp nhận, tính xác thực, tính toàn vẹn.
  - Quản lý log tập trung.
- 2.2. [M] Hệ thống tiêu chuẩn.
  - ISO/IEC: 27037, 27041, 27042, 27043, 27035-1:2023 và 27035-2:2023.
  - NIST: SP 800-86, SP 800-61r3, SP 800-92, IR 8354.
  - RFC 3227.
- 2.3. [M] Pháp luật Việt Nam.
  - Luật An ninh mạng 116/2025/QH15.
  - Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15 và Nghị định 356/2025/NĐ-CP.
  - Bộ luật Tố tụng hình sự: bản hiện hành sửa đổi bởi Luật 99/2025/QH15, và Bộ luật 50/2026/QH16 có hiệu lực từ 01/3/2027.
  - Đối chiếu nguyên tắc làm việc trên bản sao với ISO/IEC 27037.
- 2.4. [M] Đề xuất quy trình điều tra tấn công web: ánh xạ các pha của ISO/IEC 27043 sang bước thực hiện và công cụ.

### CHƯƠNG III. NGUỒN CHỨNG CỨ VÀ KỸ THUẬT PHÂN TÍCH

- 3.1. [C] Kiến trúc và nhật ký Nginx: access log và error log.
  - CHFI dùng IIS cho mục này. Đề tài thay IIS bằng Nginx vì môi trường thực nghiệm chỉ có Linux.
  - Nginx còn đóng vai trò reverse proxy, nên mục này trình bày thêm việc truy vết IP thật qua X-Forwarded-For.
- 3.2. [C] Kiến trúc và nhật ký Apache: access log và error log.
  - [M] Bổ sung ModSecurity audit log.
- 3.3. [C] Tường lửa ứng dụng web: lợi ích và hạn chế.
  - [M] OWASP CRS 4.x và các lỗ hổng vượt qua WAF bằng payload mã hóa năm 2026.
- 3.4. [C] Điều tra cơ sở dữ liệu MySQL.
  - information_schema, binlog, general log.
  - Tình huống WordPress.
- 3.5. [C] Chuẩn mã hóa ký tự trong payload.
  - [M] Giải mã nhiều lớp: URL, mã hóa kép, base64, hex.
- 3.6. [M] Nguồn chứng cứ bổ sung.
  - Lưu lượng mạng: Zeek.
  - Bộ nhớ: Volatility 3.
  - Hệ thống tệp: dòng thời gian MAC, phát hiện web shell bằng YARA.
  - Nhật ký hệ điều hành: auditd.
- 3.7. [M] Tương quan sự kiện và super timeline.
  - Plaso, Timesketch, luật Sigma.
  - Xử lý chênh lệch múi giờ.

### CHƯƠNG IV. ĐIỀU TRA CÁC DẠNG TẤN CÔNG ỨNG DỤNG WEB

Mỗi dạng tấn công được trình bày theo cùng một khung:

1. Cơ chế.
2. Dấu vết trong log web server.
3. Dấu vết ở nguồn khác.
4. Luật phát hiện.
5. Hạn chế.

- 4.1–4.8. [C] XSS, SQL injection, directory traversal, command injection, parameter tampering, XXE, brute force, cookie poisoning.
- 4.9. [M] Các dạng tấn công theo OWASP 2025 mà CHFI chưa đề cập:
  - Broken access control và IDOR.
  - SSRF.
  - Tải tệp lên dẫn tới web shell.
  - Insecure deserialization.

### CHƯƠNG V. THỰC NGHIỆM VÀ ĐÁNH GIÁ

- 5.1. Môi trường thực nghiệm. Toàn bộ chạy trên Linux bằng Docker:
  - Ứng dụng có lỗ hổng: DVWA, OWASP Juice Shop, WordPress.
  - Web server và WAF: Apache, Nginx, ModSecurity CRS.
  - Thu thập dữ liệu: Zeek, auditd.
  - Phân tích: ELK.
- 5.2. Thực nghiệm A [C]: tái hiện các bài lab CHFI.
  - Mỗi dạng tấn công ở 4.1–4.8 có một kịch bản.
  - Điều tra từ log Apache, Nginx và ModSecurity.
- 5.3. Thực nghiệm B [M]: tấn công nhiều giai đoạn.
  - Chuỗi tấn công: trinh sát, SQL injection, tải lên web shell, thực thi lệnh, leo thang đặc quyền, trích xuất dữ liệu.
  - Điều tra theo quy trình ở mục 2.4:
    1. Thu thập chứng cứ.
    2. Băm SHA-256.
    3. Lập biên bản chuỗi lưu giữ.
    4. Phân tích.
    5. Dựng dòng thời gian.
- 5.4. Thực nghiệm C [M]: đánh giá định lượng.
  - Đo precision, recall và F1 của việc tái dựng chuỗi tấn công trên AIT Log Data Set V2.0 và trên dữ liệu của thực nghiệm B.
  - Đánh giá mức đóng góp của từng nguồn chứng cứ bằng cách lần lượt loại bỏ từng nguồn.
- 5.5. Báo cáo điều tra mẫu theo ISO/IEC 27042.

### KẾT LUẬN VÀ HƯỚNG PHÁT TRIỂN

### TÀI LIỆU THAM KHẢO

## 2. Phân công dự kiến

| Thành viên | Lý thuyết | Thực nghiệm |
|---|---|---|
| TV1 | Lời nói đầu, Chương I, tổng hợp báo cáo | Thực nghiệm B: kịch bản tấn công |
| TV2 | Chương II | Thu thập chứng cứ, chuỗi lưu giữ, báo cáo mẫu 5.5 |
| TV3 | 3.1–3.3, 4.1–4.4 | Thực nghiệm A: Apache, Nginx, WAF |
| TV4 | 3.4–3.6, 4.5–4.9 | Thực nghiệm A: cơ sở dữ liệu; web shell, bộ nhớ, mạng |
| TV5 | 3.7 | Hạ tầng Docker và ELK, thực nghiệm C |

## 3. Nguồn chính đã tra cứu

### 3.1. CHFI

- EC-Council, CHFI v11 Brochure: https://www.eccouncil.org/wp-content/uploads/2023/03/CHFI-v11-Brochure.pdf
- EC-Council, CHFI Exam Blueprint v3: https://cert.eccouncil.org/wp-content/uploads/2024/02/CHFI-New-Blueprint-v3.pdf

### 3.2. Tiêu chuẩn

| Tiêu chuẩn | Phiên bản | Ghi chú |
|---|---|---|
| ISO/IEC 27037 | 2012 | Chưa có phiên bản mới |
| ISO/IEC 27041 | 2015 | |
| ISO/IEC 27042 | 2015 | Xác nhận lại năm 2021: https://www.iso.org/standard/44406.html |
| ISO/IEC 27043 | 2015 | Xác nhận lại năm 2020: https://www.iso.org/standard/44407.html |
| ISO/IEC 27035-1, 27035-2 | 2023 | https://www.iso.org/standard/78973.html |
| NIST SP 800-86 | 2006 | https://csrc.nist.gov/pubs/sp/800/86/final |
| NIST SP 800-61 Rev. 3 | 04/2025 | https://csrc.nist.gov/pubs/sp/800/61/r3/final |
| NIST SP 800-92 | 2006 | Bản Rev. 1 vẫn là dự thảo từ 10/2023: https://csrc.nist.gov/pubs/sp/800/92/r1/ipd |
| NIST IR 8354 | 11/2022 | https://www.nist.gov/publications/digital-investigation-techniques-nist-scientific-foundation-review |
| RFC 3227 | 2002 | |

### 3.3. Khung phân loại tấn công

- OWASP Top 10:2025: https://owasp.org/Top10/2025/0x00_2025-Introduction/
- CWE Top 25 năm 2025: https://cwe.mitre.org/top25/archive/2025/2025_cwe_top25.html
- MITRE ATT&CK v20 (10/2026): https://attack.mitre.org/resources/updates/
- OWASP CRS: https://coreruleset.org/

### 3.4. Pháp luật Việt Nam

| Văn bản | Hiệu lực | Ghi chú |
|---|---|---|
| Luật An ninh mạng 116/2025/QH15 | 01/7/2026 | Thay thế Luật An toàn thông tin mạng 2015 và Luật An ninh mạng 2018 |
| Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15 | 01/01/2026 | |
| Nghị định 356/2025/NĐ-CP | 01/01/2026 | Thay thế Nghị định 13/2023 |
| Luật 99/2025/QH15 sửa đổi Bộ luật Tố tụng hình sự | 01/7/2025 | |
| Bộ luật Tố tụng hình sự 50/2026/QH16 | 01/3/2027 | Thông qua 21/11/2026; Điều 18 về tố tụng điện tử, Điều 118 về dữ liệu điện tử |

### 3.5. Bối cảnh thực tiễn

- Verizon DBIR 2026: https://www.verizon.com/business/resources/executivebriefs/2026-dbir-executive-summary.pdf

### 3.6. Nghiên cứu học thuật

1. Utomo et al., Forensic Event Reconstruction of Web Attacks Using Log Decoder and Rule-Based Correlation, ISDFS 2026.
2. Kneip et al., Sample-Efficient LLM-Based Detection of Malicious Web Server Logs with Forensically Explainable Reasoning, arXiv 2026.
3. Jang et al., TraceLog: Session-Based Anomaly Detection for Web Server Access Logs, IEEE Access 2026.
4. Tseng et al., Automatic Web-Log Filtering Mechanism for Web Attack Digital Forensics, 2017.
5. Güneştaş et al., Log Analysis Using Temporal Logic and Reconstruction Approach: Web Server Case, JDFSL 2016.
6. Hannousse et al., Handling webshell attacks: A systematic mapping and survey, Computers & Security 2021.
7. Hannousse et al., A deep learner model for multi-language webshell detection, IJIS 2022.
8. Zhao et al., Fine-Grained Encrypted Webshell Traffic Identification with Flow-Aware Sparse Transformers, AIEA 2026.
9. Web Server Log Dataset, Zenodo 2026.

## 4. Việc cần làm tiếp

1. Đối chiếu văn bản gốc của các nội dung sau:
   - Điều 118 Bộ luật Tố tụng hình sự 2026.
   - Nghị định hướng dẫn Luật An ninh mạng 2025 về giám sát và ứng cứu sự cố.
   - Trạng thái hiện tại của ISO/IEC 27037, 27042 và 27043 trên iso.org.
2. Kiểm tra giấy phép sử dụng và cách tải AIT Log Data Set V2.0 cho thực nghiệm C.
