# SNV Orientation v7 — bản sửa lỗi GitHub Pages

Bản này sửa hiện tượng mở `index.html` trên máy tính thì đúng giao diện, nhưng khi đưa lên GitHub Pages lại mất màu nút và trang bị thu hẹp.

## Nguyên nhân

GitHub Pages hoặc trình duyệt vẫn sử dụng bản `style.css` cũ trong bộ nhớ đệm, trong khi `index.html` đã được cập nhật. Vì vậy các class nút mới không tìm thấy CSS tương ứng.

## Cách sửa trong bản v7

- Giữ nguyên nội dung và chức năng hiện có.
- Thêm file mới `snv-v7-fixes.css` để tránh dùng nhầm CSS cũ.
- Gắn mã phiên bản vào CSS, JavaScript và logo để buộc trình duyệt tải bản mới.
- Mở rộng khung nội dung trên màn hình lớn và đặt phần đầu trang theo chiều cao màn hình.
- Giữ bốn nút trên một hàng, mỗi nút một màu.

## Upload

Upload **toàn bộ các file trong thư mục này** vào thư mục gốc của repository `snv_orientation` và chọn ghi đè file trùng tên. Không upload cả thư mục cha.

Sau khi GitHub Pages cập nhật, mở trang và nhấn `Ctrl + F5` một lần để xóa bản hiển thị cũ trong trình duyệt.

## Cập nhật v7

- Cỡ chữ mặc định toàn trang tăng từ 16px lên 18px.
- Nút A đặt lại cỡ chữ về 18px; A−/A+ hoạt động trong khoảng 16–22px.
- Bổ sung và làm nổi bật quy định: KHÔNG được nghỉ những buổi có BÀI KIỂM TRA và THI MÔ PHỎNG.
- Đổi mã phiên bản tài nguyên sang v7 để tránh cache cũ trên GitHub Pages.
