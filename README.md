# HCMUS Thesis Template

## Giới thiệu

HCMUS Thesis Template là mẫu tài liệu được xây dựng bằng XeLaTeX nhằm hỗ trợ việc biên soạn, định dạng và xuất bản báo cáo **Khóa luận tốt nghiệp (KLTN)** và **Đồ án tốt nghiệp (ĐATN)** thể hiện quá trình thực hiện đề tài, phương pháp nghiên cứu, kết quả đạt được và các đóng góp của sinh viên.

### Mục đích sử dụng

Template được sử dụng để:

- Hỗ trợ sinh viên trình bày báo cáo KLTN/ĐATN đúng cấu trúc và quy cách;
- Chuẩn hóa cách trình bày các phần của báo cáo;
- Tự động hóa việc đánh số chương, mục, hình, bảng, phương trình và trang;
- Hỗ trợ tạo mục lục, danh mục hình, danh mục bảng và tài liệu tham khảo;
- Giảm thiểu sai sót phát sinh khi định dạng thủ công;
- Tạo thuận lợi cho quá trình hướng dẫn, phản biện, đánh giá và lưu trữ báo cáo.

### Đối tượng sử dụng

- Template được thiết kế chủ yếu dành cho sinh viên thực hiện KLTN hoặc ĐATN tại **Trường Đại học Khoa học tự nhiên, Đại học Quốc gia Thành phố Hồ Chí Minh (HCMUS)**.

- Giảng viên hướng dẫn, giảng viên phản biện và các đơn vị chuyên môn có thể sử dụng template làm tài liệu tham khảo khi hướng dẫn hoặc kiểm tra hình thức trình bày báo cáo.

### Cấu trúc 

Template hỗ trợ việc tổ chức và trình bày các thành phần cơ bản của báo cáo KLTN/ĐATN, bao gồm:

- Trang bìa ngoài và trang phụ bìa;
- Lời cam đoan và lời cảm ơn;
- Tóm tắt bằng tiếng Việt và tiếng Anh;
- Mục lục và các danh mục;
- Nội dung các chương;
- Hình ảnh, bảng biểu và phương trình;
- Tài liệu tham khảo;
- Phụ lục.

Template chỉ hỗ trợ về **cấu trúc tài liệu, định dạng trình bày và quy trình biên dịch**. Sinh viên chịu trách nhiệm về nội dung học thuật, tính chính xác của thông tin, việc trích dẫn nguồn, bản quyền tài liệu và tính trung thực trong nghiên cứu.

Template được tổ chức theo cấu trúc mô-đun, trong đó phần định dạng, thông tin KLTN/ĐATN, nội dung các chương, hình ảnh, tài liệu tham khảo và phụ lục được lưu trong các file hoặc thư mục riêng. Cách tổ chức này giúp sinh viên thuận tiện trong việc biên soạn và quản lý nội dung, đồng thời hạn chế chỉnh sửa trực tiếp các file định dạng cốt lõi.

## 1. Nội dung của KLTN/ĐATN trong template

Template được tổ chức để hỗ trợ các phần sau:

1. Trang bìa ngoài KLTN/ĐATN;
2. Trang phụ bìa KLTN/ĐATN;
3. Lời cam đoan;
4. Lời cảm ơn;
5. Mục lục;
6. Danh mục hình vẽ;
7. Danh mục bảng;
8. Danh mục ký hiệu và chữ viết tắt;
9. Tóm tắt bằng tiếng Việt;
10. Tóm tắt bằng tiếng Anh;
11. Giới thiệu;
12. Tổng quan;
13. Phương pháp nghiên cứu;
14. Kết quả thực nghiệm;
15. Kết luận;
16. Tài liệu tham khảo;
17. Phụ lục, nếu có.

### Nội dung khái quát của các chương

- **Giới thiệu:** Trình bày lý do chọn đề tài, mục tiêu, phạm vi, đối tượng nghiên cứu và cấu trúc báo cáo.
- **Tổng quan:** Trình bày cơ sở lý thuyết, phương pháp liên quan, các công trình nghiên cứu có liên quan trực tiếp và định hướng nghiên cứu.
- **Phương pháp nghiên cứu:** Mô tả quy trình nghiên cứu hoặc quá trình xây dựng thuật toán, hệ thống, mô hình; phương pháp thiết kế, cài đặt, kiểm thử và đánh giá.
- **Kết quả thực nghiệm:** Trình bày dữ liệu, môi trường thực nghiệm, mô hình hoặc kịch bản, tiêu chí đánh giá và kết quả kiểm chứng.
- **Kết luận:** Tóm tắt vấn đề, phương pháp, kết quả, đóng góp, hạn chế và hướng phát triển tiếp theo.

Tên chương có thể được điều chỉnh phù hợp với đặc thù đề tài, nhưng phải bảo đảm nội dung đầy đủ, logic và thống nhất.

---

## 2. Yêu cầu hệ thống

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

Lệnh `perl --version` đặc biệt cần kiểm tra khi sử dụng MiKTeX và `latexmk` trên Windows.

Khi một lệnh không được nhận diện, cần kiểm tra lại việc cài đặt, biến môi trường `PATH`, sau đó đóng và mở lại terminal.

---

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

---

## 4. Chức năng của từng file và thư mục

| File/Thư mục | Chức năng | Hướng dẫn sử dụng |
|---|---|---|
| `thesis.cls` | Là lớp tài liệu chính của template; quy định việc biên dịch bằng XeLaTeX, thiết lập phông chữ Times New Roman, phông toán học và hệ thống lệnh quản lý thông tin KLTN/ĐATN. | **Không chỉnh sửa** trong quá trình biên soạn nội dung, trừ khi thực hiện cập nhật kỹ thuật cho toàn bộ template. |
| `main.tex` | Là file trung tâm của dự án; chứa khối `\ThesisSetup{...}` để khai báo thông tin KLTN/ĐATN và xác định thứ tự nạp các thành phần của báo cáo. | **Cần chỉnh sửa** các thông tin trong `\ThesisSetup{...}`. Chỉ thay đổi danh sách file được nạp khi cần thêm, bớt hoặc sắp xếp lại các phần nội dung. |
| `style.tex` | Thiết lập định dạng chung của báo cáo, gồm khổ giấy, lề trang, giãn dòng, tiêu đề, chú thích hình và bảng, đầu trang, chân trang, trích dẫn và liên kết. | **Không nên chỉnh sửa**, vì việc thay đổi có thể làm sai quy cách trình bày thống nhất của template. |
| `commands.tex` | Chứa các lệnh và môi trường hỗ trợ được sử dụng trong quá trình biên soạn nội dung. | Chỉ chỉnh sửa hoặc bổ sung khi có kiến thức về LaTeX và hiểu rõ ảnh hưởng của thay đổi đối với toàn bộ tài liệu. |
| `cover.tex` | Tạo trang bìa ngoài KLTN/ĐATN và tự động lấy thông tin đã khai báo trong `main.tex` thông qua các lệnh của `thesis.cls`. | **Không nhập trực tiếp thông tin KLTN/ĐATN và không nên chỉnh sửa** bố cục của file này. |
| `frontmatter/` | Chứa các phần đầu của báo cáo, như trang phụ bìa, lời cam đoan, lời cảm ơn, tóm tắt tiếng Việt, tóm tắt tiếng Anh, mục lục và các danh mục. | **Cần chỉnh sửa** nội dung của từng file tương ứng với KLTN/ĐATN. Các mục lục và danh mục tự động không cần nhập thủ công. |
| `chapters/` | Chứa nội dung chính của các chương trong KLTN/ĐATN. | **Cần chỉnh sửa thường xuyên**. Có thể thêm, bớt hoặc đổi tên file chương phù hợp với cấu trúc của đề tài và cập nhật lại trong `main.tex`. |
| `bibliography/references.bib` | Chứa cơ sở dữ liệu BibTeX dùng để quản lý và tạo danh mục tài liệu tham khảo. | **Cần bổ sung** các tài liệu được sử dụng trong báo cáo; bảo đảm khóa trích dẫn không trùng lặp và được gọi đúng trong nội dung. |
| `figures/` | Chứa hình ảnh, sơ đồ, biểu đồ và các tệp minh họa được sử dụng trong báo cáo. | Có thể thêm tệp mới. Nên đặt tên file bằng ký tự không dấu, không có khoảng trắng và thể hiện rõ nội dung hình. |
| `logo/` | Chứa logo chính thức của Trường hoặc đơn vị được sử dụng trong template. | **Không thay thế, chỉnh sửa hoặc thay đổi tỉ lệ logo**, trừ khi có yêu cầu chính thức từ Khoa hoặc Trường. |
| `latexmkrc` | Cấu hình quy trình biên dịch tự động, công cụ biên dịch và thư mục xuất kết quả `build/`. | **Không nên chỉnh sửa** trong quá trình sử dụng thông thường. |
| `README.md` | Cung cấp thông tin giới thiệu, yêu cầu cài đặt, cấu trúc dự án và hướng dẫn sử dụng template. | Có thể cập nhật khi có thay đổi chính thức về cấu trúc, cách cài đặt hoặc cách sử dụng template. |
| `LICENSE` | Quy định phạm vi và điều kiện sử dụng, sao chép, chỉnh sửa hoặc phân phối template. | Không sửa hoặc xóa khi chia sẻ, sao chép hoặc phát hành lại template. |
| `.gitignore` | Quy định các file và thư mục trung gian không được đưa vào hệ thống quản lý phiên bản Git. | Thông thường không cần chỉnh sửa; chỉ bổ sung khi dự án phát sinh thêm loại file tạm hoặc file biên dịch mới. |
