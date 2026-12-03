# Hướng Dẫn Nộp Bài — Data Science in Finance and Economics (AIMS Press)

Thư mục này đã được chuẩn bị sẵn theo **template LaTeX chính thức** của tạp chí **Data Science in Finance and Economics (DSFE)** thuộc nhà xuất bản **AIMS Press**.

## 1. Liên Kết Chính Thức Từ AIMS Press
- **Hướng dẫn cho tác giả (Instructions for Authors):** https://www.aimspress.com/dsfe/news/solo-detail/instructionsforauthors
- **Cổng nộp bài trực tuyến (JAMS):** https://aimspress.jams.pub/
- **Template LaTeX chính thức (`.zip`):** https://www.aimspress.com/aimspress-upload/news/dsfe/202411503158779.zip *(đã tải về trong `template_original/`)*
- **Template Microsoft Word chính thức (`.dotx`):** https://www.aimspress.com/aimspress-upload/news/dsfe/202411254815839.dotx *(đã tải về trong `template_original/`)*
- **Phí xuất bản (APC):** **Miễn phí (0 USD)** — theo thông báo trên trang chủ DSFE: *"The Article Processing Charge will be covered by Guangzhou University. The author do not need to pay the fees."*

## 2. Cấu Trúc Thư Mục Nộp Bài (`dsfe_aims_submission/`)
- `dsfe_manuscript.tex` — Bản thảo đầy đủ đã format theo chuẩn `dsfe.cls` (author-year citation, line numbers, abstract ~265 từ chuẩn 200–300 từ, 7 keywords + JEL Classification, đầy đủ các mục bắt buộc của AIMS Press).
- `dsfe.cls`, `logo.pdf`, `logobottom.pdf` — Class và logo chính thức của tạp chí DSFE.
- `references.bib` — Danh mục tài liệu tham khảo BibTeX.
- `figures/` — 4 hình vẽ vector PDF độ phân giải cao (`fig1_architecture.pdf` → `fig4_monotonic_response.pdf`).
- `Cover_Letter_DSFE.md` — Thư ngỏ gửi Tổng Biên Tập (Editor-in-Chief) của DSFE.
- `template_original/` — Bản gốc `.zip` (LaTeX) và `.dotx` (Word) tải trực tiếp từ AIMS Press để lưu trữ/đối chiếu.

## 3. Checklist Trước Khi Nộp Lên JAMS
1. **Điền thông tin tác giả** trong `dsfe_manuscript.tex` (dòng 37–52):
   - Thay `First Author`, `Second Author` bằng tên thật của nhóm tác giả.
   - Thay `\address{...}` bằng tên Khoa/Trường/Thành phố/Quốc gia đầy đủ.
   - Thay `\corraddr{...}` bằng email và số điện thoại của tác giả liên hệ (Corresponding Author).
   - Cập nhật `\shortauthors{...}` (ví dụ: `Nguyen et al.` hoặc tên các tác giả).
2. **Kiểm tra mục `Use of AI tools declaration` & `Author contributions`** ở cuối `dsfe_manuscript.tex` cho khớp với thực tế nhóm tác giả.
3. **Biên dịch ra PDF (trên Overleaf hoặc máy local):**
   - Nén `dsfe_manuscript.tex`, `dsfe.cls`, `logo.pdf`, `logobottom.pdf`, `references.bib`, và thư mục `figures/` rồi upload lên Overleaf (chọn compiler `pdfLaTeX`), hoặc chạy:
     ```bash
     pdflatex dsfe_manuscript.tex
     bibtex dsfe_manuscript
     pdflatex dsfe_manuscript.tex
     pdflatex dsfe_manuscript.tex
     ```
4. **Nộp bài lên JAMS (`https://aimspress.jams.pub/`):**
   - Upload file PDF bản thảo (`dsfe_manuscript.pdf`), gói nguồn LaTeX (`.zip`), và `Cover_Letter_DSFE.md` (hoặc dán nội dung vào ô Cover Letter trên JAMS).
