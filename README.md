# Sweet Thanks – Trọng & Thắm

Mini website chọn món cảm ơn đồng nghiệp VNPT AI sau đám cưới.

## Triển khai
Website là HTML/CSS/JavaScript thuần tại `index.html`. Repository public, branch `master`.

Để xuất bản: **GitHub → Settings → Pages → Build and deployment → Deploy from a branch → master / (root) → Save**.

Địa chỉ sau khi GitHub Pages được bật: https://quoctrong1x96.github.io/thank-you/

## Chức năng
- 31 món từ menu gửi kèm: 4 món trái cây, 12 món nước ép/nước dừa, 15 món sinh tố.
- Nhập tên, chọn một món, xác nhận và hiện danh sách đăng ký.
- Chia danh mục, lọc, xem danh sách được đồng bộ từ Supabase.
- Hero và lời cảm ơn, liên kết đến website cưới.
- Không có dashboard/thống kê theo yêu cầu.

## Database
Dùng project Supabase hiện hữu, nhưng bảng tách biệt `public.thank_you_drink_orders`; RLS chỉ cho phép public đọc và thêm bản ghi, không cho sửa hoặc xóa.

LƯU Ý: Đăng ký không cần đăng nhập. Giới hạn mỗi trình duyệt 1 lần bằng localStorage chỉ là biện pháp tránh vô tình gửi trùng, không phải xác thực danh tính hoặc chống spam. Tên và món chọn được hiển thị công khai trên website; chỉ chia sẻ link với những người có liên quan.

## Hình ảnh
Phiên bản đầu hiển thị emoji minh họa đồ uống (tên món lấy từ ảnh menu) và một ảnh cưới có sẵn trong repository cưới. Để khớp chính xác tất cả ảnh menu gốc và ảnh cưới đã gửi, cần đăng các ảnh vào thư mục assets của repository trong bản cập nhật tiếp theo.

## Kiểm tra
Có thể dùng chức năng DevTools responsive để xem ở điện thoại/iPad. Nên thử gửi một bản ghi trước khi chia sẻ rộng rãi.