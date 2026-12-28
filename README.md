# Mẫu trình bày Khóa luận tốt nghiệp, Đồ án tốt nghiệp và Báo cáo Seminar chuyên ngành HCMUS

## Giới thiệu

HCMUS Thesis Template là mẫu tài liệu được xây dựng bằng XeLaTeX nhằm hỗ trợ việc biên soạn, định dạng và xuất bản báo cáo **Khóa luận tốt nghiệp (KLTN)**, **Đồ án tốt nghiệp (ĐATN)** và **Seminar chuyên ngành**, thể hiện quá trình thực hiện đề tài, phương pháp nghiên cứu, kết quả đạt được và các đóng góp của sinh viên đang theo học tại **Trường Đại học Khoa học tự nhiên, Đại học Quốc gia Thành phố Hồ Chí Minh (HCMUS)**.

### Mục đích sử dụng

Mẫu trình bày được sử dụng để:

- Hỗ trợ sinh viên trình bày báo cáo KLTN/ĐATN/Seminar chuyên ngành đúng cấu trúc và quy cách;
- Chuẩn hóa cách trình bày các phần của báo cáo;
- Tự động hóa việc đánh số chương, mục, hình, bảng, phương trình và trang;
- Hỗ trợ tạo mục lục, danh mục hình, danh mục bảng và tài liệu tham khảo;
- Giảm thiểu sai sót phát sinh khi định dạng thủ công;
- Tạo thuận lợi cho quá trình hướng dẫn, phản biện, đánh giá và lưu trữ báo cáo.

### Đối tượng sử dụng

- Template được thiết kế chủ yếu dành cho sinh viên thực hiện KLTN, ĐATN hoặc báo cáo seminar chuyên ngành đang theo học tại **Trường Đại học Khoa học tự nhiên, Đại học Quốc gia Thành phố Hồ Chí Minh (HCMUS)**.

- Giảng viên hướng dẫn, giảng viên phản biện, giảng viên phụ trách seminar chuyên ngành và các đơn vị chuyên môn có thể sử dụng template làm tài liệu tham khảo khi hướng dẫn hoặc kiểm tra hình thức trình bày báo cáo.

### Cấu trúc 

Mẫu hỗ trợ việc tổ chức và trình bày các thành phần cơ bản của báo cáo KLTN/ĐATN/Seminar chuyên ngành, bao gồm:

- Trang bìa ngoài và trang phụ bìa;
- Lời cam đoan, cam kết sử dụng AI và lời cảm ơn;
- Tóm tắt bằng tiếng Việt và tiếng Anh;
- Mục lục và các danh mục;
- Nội dung các chương;
- Hình ảnh, bảng biểu và phương trình;
- Tài liệu tham khảo;
- Phụ lục.

Template chỉ hỗ trợ về **cấu trúc tài liệu, định dạng trình bày và quy trình biên dịch**. Sinh viên chịu trách nhiệm về nội dung học thuật, tính chính xác của thông tin, việc trích dẫn nguồn, bản quyền tài liệu và tính trung thực trong nghiên cứu.

Template được tổ chức theo cấu trúc mô-đun, trong đó phần định dạng, thông tin KLTN/ĐATN/Seminar chuyên ngành, nội dung các chương, hình ảnh, tài liệu tham khảo và phụ lục được lưu trong các file hoặc thư mục riêng. Cách tổ chức này giúp sinh viên thuận tiện trong việc biên soạn và quản lý nội dung, đồng thời hạn chế chỉnh sửa trực tiếp các file định dạng cốt lõi.

## 1. Nội dung của KLTN/ĐATN/Seminar chuyên ngành trong template

Template được tổ chức để hỗ trợ các phần sau:

1. Trang bìa ngoài KLTN/ĐATN/Seminar chuyên ngành;
2. Trang phụ bìa KLTN/ĐATN/Seminar chuyên ngành;
3. Lời cam đoan;
4. Cam kết sử dụng trí tuệ nhân tạo (AI Acknowledgement);
5. Lời cảm ơn;
6. Mục lục;
7. Danh mục hình vẽ;
8. Danh mục bảng;
9. Danh mục ký hiệu và chữ viết tắt;
10. Tóm tắt bằng tiếng Việt;
11. Tóm tắt bằng tiếng Anh;
12. Giới thiệu;
13. Tổng quan;
14. Phương pháp nghiên cứu;
15. Kết quả thực nghiệm;
16. Kết luận;
17. Tài liệu tham khảo;
18. Phụ lục.

### Chọn loại báo cáo

Template dùng chung cho ba loại báo cáo. Sinh viên khai báo loại báo cáo tại trường `degree` trong khối `\ThesisSetup{...}` của file `main.tex`:

| Loại báo cáo | Khai báo `degree` | Trường `title` |
|---|---|---|
| Khóa luận tốt nghiệp | `{KHÓA LUẬN TỐT NGHIỆP CỬ NHÂN \\ CHƯƠNG TRÌNH CHUẨN}` | Tên đề tài khóa luận |
| Đồ án tốt nghiệp | `{ĐỒ ÁN TỐT NGHIỆP CỬ NHÂN \\ CHƯƠNG TRÌNH CHUẨN}` | Tên đề tài đồ án |
| Báo cáo seminar chuyên ngành | `{BÁO CÁO SEMINAR CHUYÊN NGÀNH}` | Tên chủ đề seminar |

Sinh viên thuộc chương trình khác thay `CHƯƠNG TRÌNH CHUẨN` bằng tên chương trình tương ứng, ví dụ `CHƯƠNG TRÌNH TĂNG CƯỜNG TIẾNG ANH`.

Nội dung mẫu trong `frontmatter/` và `chapters/` đang dùng từ "khóa luận". Khi làm đồ án hoặc báo cáo seminar chuyên ngành, sinh viên thay bằng "đồ án" hoặc "báo cáo seminar chuyên ngành", đặc biệt ở Lời cam đoan, Cam kết sử dụng trí tuệ nhân tạo, Lời cảm ơn và Tóm tắt.

Báo cáo seminar chuyên ngành có thể lược bớt các phần không cần thiết theo yêu cầu của giảng viên, bằng cách comment dòng `\input{...}` tương ứng trong `main.tex`.

### Cam kết sử dụng trí tuệ nhân tạo (AI Acknowledgement)

Sinh viên khai báo trong file `frontmatter/ai-acknowledgement.tex` và chọn một trong hai trường hợp:

- **Có sử dụng AI:** điền bảng khai báo (công cụ và phiên bản, mục đích, phần áp dụng, cách kiểm tra và chỉnh sửa), giữ nguyên các cam kết;
- **Không sử dụng AI:** xóa hoặc comment trường hợp 1 và mở comment trường hợp 2.

### Nội dung khái quát của các chương

- **Giới thiệu:** Trình bày lý do chọn đề tài, mục tiêu, phạm vi, đối tượng nghiên cứu và cấu trúc báo cáo.
- **Tổng quan:** Trình bày cơ sở lý thuyết, phương pháp liên quan, các công trình nghiên cứu có liên quan trực tiếp và định hướng nghiên cứu.
- **Phương pháp nghiên cứu:** Mô tả quy trình nghiên cứu hoặc quá trình xây dựng thuật toán, hệ thống, mô hình; phương pháp thiết kế, cài đặt, kiểm thử và đánh giá.
- **Kết quả thực nghiệm:** Trình bày dữ liệu, môi trường thực nghiệm, mô hình hoặc kịch bản, tiêu chí đánh giá và kết quả kiểm chứng.
- **Kết luận:** Tóm tắt vấn đề, phương pháp, kết quả, đóng góp, hạn chế và hướng phát triển tiếp theo.

Đối với **báo cáo seminar chuyên ngành**, nội dung các chương tập trung vào chủ đề được tìm hiểu:

- **Giới thiệu:** Lý do chọn chủ đề, mục tiêu và phạm vi tìm hiểu.
- **Tổng quan:** Cơ sở lý thuyết và các bài báo hoặc tài liệu chính được trình bày.
- **Phương pháp nghiên cứu:** Phương pháp, định lý, thuật toán hoặc mô hình được tìm hiểu.
- **Kết quả thực nghiệm:** Ví dụ minh họa, mô phỏng hoặc phân tích dữ liệu (nếu có).
- **Kết luận:** Nội dung chính đã tìm hiểu, nhận xét, hạn chế và vấn đề cần thảo luận.

Tên chương có thể được điều chỉnh phù hợp với đặc thù đề tài hoặc chủ đề seminar, nhưng phải bảo đảm nội dung đầy đủ, logic và thống nhất.

## 2. Yêu cầu về cài đặt

### Thành phần bắt buộc

- **XeLaTeX**
- **latexmk**
- **BibTeX**
- **Times New Roman** đã được cài trên hệ điều hành
- **Perl** có trong biến môi trường `PATH` khi sử dụng `latexmk` của MiKTeX trên Windows

### Bộ phân phối TeX

Có thể sử dụng một trong các bộ sau:

- **Windows:** MiKTeX hoặc TeX Live
- **macOS:** MacTeX
- **Linux:** TeX Live

Chỉ nên cài một bộ phân phối TeX chính để tránh xung đột đường dẫn và gói lệnh.

### Trình soạn thảo được khuyến nghị

- TeXstudio; hoặc
- Visual Studio Code với tiện ích **LaTeX Workshop**.

### Kiểm tra sau khi cài đặt

Mở PowerShell, Command Prompt hoặc Terminal và chạy:

```powershell
xelatex --version
latexmk --version
bibtex --version
perl --version
```

Lệnh `perl --version` đặc biệt cần kiểm tra khi sử dụng MiKTeX và `latexmk` trên Windows. Khi một lệnh không được nhận diện, cần kiểm tra lại việc cài đặt, biến môi trường `PATH`, sau đó đóng và mở lại terminal.

## 3. Cấu trúc dự án

```text
HCMUS_Thesis_Template/
├── thesis.cls
├── main.tex
├── style.tex
├── commands.tex
├── cover.tex
├── frontmatter/
├── chapters/
├── bibliography/
│   └── references.bib
├── figures/
├── logo/
├── latexmkrc
├── README.md
├── LICENSE
└── .gitignore
```

## 4. Chức năng của từng file và thư mục

| File/Thư mục | Chức năng | Hướng dẫn sử dụng |
|---|---|---|
| `thesis.cls` | Là lớp tài liệu chính của template; quy định việc biên dịch bằng XeLaTeX, thiết lập phông chữ Times New Roman, phông toán học và hệ thống lệnh quản lý thông tin KLTN/ĐATN/Seminar chuyên ngành. | **Không chỉnh sửa.** |
| `main.tex` | Là file trung tâm của dự án; chứa khối `\ThesisSetup{...}` để khai báo thông tin KLTN/ĐATN/Seminar chuyên ngành và xác định thứ tự nạp các thành phần của báo cáo. | **Chỉnh sửa thông tin trong `\ThesisSetup{...}`** và chọn loại báo cáo tại trường `degree`. |
| `style.tex` | Thiết lập định dạng chung của báo cáo, gồm khổ giấy, lề trang, giãn dòng, tiêu đề, chú thích hình và bảng, đầu trang, chân trang, trích dẫn và liên kết. | **Không chỉnh sửa.** |
| `commands.tex` | Chứa các lệnh và môi trường hỗ trợ được sử dụng trong quá trình biên soạn nội dung. | Chỉ chỉnh sửa khi hiểu rõ LaTeX. |
| `cover.tex` | Tạo trang bìa ngoài KLTN/ĐATN/Seminar chuyên ngành và tự động lấy thông tin đã khai báo trong `main.tex` thông qua các lệnh của `thesis.cls`. | **Không nhập thông tin trực tiếp và không chỉnh sửa.** |
| `frontmatter/` | Chứa các phần đầu của báo cáo, như trang phụ bìa, lời cam đoan, cam kết sử dụng AI, lời cảm ơn, tóm tắt tiếng Việt, tóm tắt tiếng Anh, mục lục và các danh mục. | **Chỉnh sửa nội dung các phần tương ứng.** |
| `chapters/` | Chứa nội dung chính của các chương trong KLTN/ĐATN/Seminar chuyên ngành. | **Soạn và chỉnh sửa nội dung các chương.** |
| `bibliography/references.bib` | Chứa cơ sở dữ liệu BibTeX dùng để quản lý và tạo danh mục tài liệu tham khảo. | **Bổ sung các tài liệu được trích dẫn.** |
| `figures/` | Chứa hình ảnh, sơ đồ, biểu đồ và các tệp minh họa được sử dụng trong báo cáo. | Thêm hình ảnh và tệp minh họa tại đây. |
| `logo/` | Chứa logo chính thức của Trường hoặc đơn vị được sử dụng trong template. | **Không thay đổi logo.** |
| `latexmkrc` | Cấu hình quy trình biên dịch tự động, công cụ biên dịch và thư mục xuất kết quả `build/`. | **Không chỉnh sửa.** |
| `README.md` | Cung cấp thông tin giới thiệu, yêu cầu cài đặt, cấu trúc dự án và hướng dẫn sử dụng template. | Đọc trước khi sử dụng template. |
| `LICENSE` | Quy định phạm vi và điều kiện sử dụng, sao chép, chỉnh sửa hoặc phân phối template. | **Không sửa hoặc xóa.** |
| `.gitignore` | Quy định các file và thư mục trung gian không được đưa vào hệ thống quản lý phiên bản Git. | Thông thường không cần chỉnh sửa. |
```
