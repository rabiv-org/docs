# Lưu trữ link

## Link drive document
https://drive.google.com/drive/folders/1CVdBe5rdYinoQINmkmXyD5UFtkVY2sNZ?usp=sharing

## Danh sách 11 tài liệu cốt lõi nên giữ & Vị trí gắn `\cite`

*(Các mục có dấu `*` là bài báo khoa học cần nắm ý chính trước hội đồng.)*

| Nhóm | Tài liệu giữ lại | Khóa `.bib` | Vị trí gắn `\cite` trong báo cáo | Ghi chú ôn tập |
| :--- | :--- | :--- | :--- | :--- |
| **Bối cảnh & Rủi ro** | `[1]` Sonatype Report (2024) | `sonatype2024` | Mục 1.1 (đã có) | Nhớ số liệu 1,2 triệu gói độc hại đã ghi |
|  | `[19]` OWASP Top 10 CI/CD (2023) | `<key_owasp>` | Mục 2.2 (*Poisoned Pipeline Execution*) & Mục 4.2 (*Mô hình mối đe dọa*) | Nhớ danh mục rủi ro CI/CD |
|  | `[8]` Ladisa et al. (IEEE S&P 2023)\* | `ladisa2023sok` | Mục 2.2 (khảo sát tấn công chuỗi cung ứng) & Mục 2.5.3 (điểm mù xác minh tĩnh) | Bài SoK phân loại tấn công supply chain, chỉ ra thiếu lớp giám sát runtime |
| **Khung chuẩn** | `[14]` NIST SSDF (2022) | `souppaya2022` | Mục 2.4.1 (đầu mục *NIST SSDF*) | Nhớ 4 nhóm yêu cầu đã viết ở 2.4.1 |
|  | `[2]` SLSA v1.0 (2023) | `slsa2023` | Mục 1.2.1 (đã có), Mục 2.4.2 & Mục 2.5.2 | Nhớ 3 cấp độ Build Track |
| **Công cụ dùng thật** | `[18]` Tetragon (2023) | `tetragon2023` | Mục 3.2.2 (câu đầu *Cilium Tetragon...*) | Đã triển khai thực tế |
|  | `[17]` Syft (2023) | `syft2023` | Mục 3.3.1 (câu đầu *Syft là công cụ...*) | Đã triển khai thực tế |
|  | `[15]` in-toto (USENIX 2019)\* | `torres2019intoto` | Mục 3.3.2 (câu đầu *in-toto là khung chuẩn...*) | Nhớ *Layout*, *Link Metadata* và vỏ *Attestation* |
| **Giải pháp đối chiếu** | `[11]` Witness (2024) | `<key_witness>` | Mục 3.5.1 (đầu mục *Witness*) | Đối thủ trực tiếp trong Bảng 3.2 |
|  | `[3]` Harden-Runner (2024) | `hardenrunner2024` | Mục 3.5.1 (đã có) | Đối thủ trực tiếp trong Bảng 3.2 |
|  | `[4]` BackTracker (SOSP 2003)\* | `king2003backtracking` | Mục 2.6.2 (Provenance tầng máy chủ) & Mục 3.5.1 (đã có) | Đồ thị nhân quả cần baseline dài hạn, không hợp ephemeral runner |
