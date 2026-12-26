# Sổ điểm GPA theo thang CTU (dùng một mình)

Một trang tĩnh (`public/index.html`). Không có máy chủ, không có database, không cần đăng nhập.
Dữ liệu lưu trên trình duyệt. Có nút xuất và nhập file JSON để sao lưu.

## Cấu trúc
- `public/index.html`: toàn bộ ứng dụng.
- `README.md`: file này.

## Deploy lên Cloudflare Pages

Có hai cách. Cách A tự cập nhật mỗi khi bạn đẩy code lên GitHub. Cách B không cần GitHub.

### Cách A: Kết nối GitHub (khuyên dùng)

1. Tạo repo trống trên github.com, ví dụ `so-diem-gpa`. Không tick "Add a README".
2. Mở terminal trong thư mục `so-diem-gpa`, chạy:
   ```
   git init -b main
   git config user.name "Tên của bạn"
   git config user.email "email-github-của-bạn"
   git add .
   git commit -m "Sổ điểm GPA"
   git remote add origin https://github.com/<tên-bạn>/so-diem-gpa.git
   git push -u origin main
   ```
   Nếu chưa có git, cài từ git-scm.com. Lần push đầu, git sẽ yêu cầu đăng nhập GitHub.
3. Vào dash.cloudflare.com → **Workers & Pages** → **Create** → tab **Pages** → **Connect to Git**.
4. Chọn GitHub, cấp quyền cho repo `so-diem-gpa`, rồi chọn repo đó → **Begin setup**.
5. Điền:
   - Project name: `so-diem-gpa`
   - Production branch: `main`
   - Framework preset: **None**
   - Build command: để trống
   - Build output directory: `public`
6. Bấm **Save and Deploy**, đợi khoảng một phút. Trang sẽ ở địa chỉ `https://so-diem-gpa.pages.dev`.

Mỗi lần bạn sửa `public/index.html`, chạy `git add . && git commit -m "mô tả" && git push`. Cloudflare sẽ tự deploy lại.

### Cách B: Tải thư mục lên trực tiếp

1. Vào dash.cloudflare.com → **Workers & Pages** → **Create** → tab **Pages** → **Upload assets**.
2. Đặt tên project `so-diem-gpa`, bấm **Create project**.
3. Kéo thư mục `public` vào khung upload, rồi bấm **Deploy site**.

Muốn cập nhật, quay lại project, chọn **Create new deployment** và tải lên lại thư mục `public`.

## Kiểm tra sau khi deploy
1. Mở `https://so-diem-gpa.pages.dev`.
2. Đặt mục tiêu GPA, thêm một học phần có điểm. Kiểm tra GPA và chữ hiển thị đúng.
3. Tải lại trang. Dữ liệu vẫn còn.
4. Bấm **Xuất file sao lưu** để tải file JSON về máy.

## Sao lưu và đổi máy
- Dữ liệu chỉ nằm trên trình duyệt bạn đang dùng. Xóa dữ liệu trình duyệt, đổi máy, hoặc mở chế độ ẩn danh sẽ làm mất dữ liệu.
- Sau mỗi lần nhập điểm mới, bấm **Xuất file sao lưu** và lưu file vào Google Drive hoặc ổ USB.
- Trên máy khác, mở trang rồi bấm **Nhập file sao lưu** và chọn file đã lưu. Nhập file sẽ thay toàn bộ dữ liệu hiện có trên trình duyệt đó.
- Đổi tên miền hoặc địa chỉ trang cũng làm mất dữ liệu cũ, vì trình duyệt coi mỗi địa chỉ là một nơi lưu riêng. Hãy xuất file trước khi đổi.

## Lưu ý
- Không dùng chế độ ẩn danh nếu muốn dữ liệu còn lại sau khi đóng trình duyệt.
- Nếu trình duyệt báo "Không lưu được", thường là do bộ nhớ đầy hoặc bạn đang chặn lưu dữ liệu của trang. Hãy xuất file sao lưu rồi kiểm tra cài đặt trình duyệt.
