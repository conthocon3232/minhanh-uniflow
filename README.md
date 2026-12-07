# Minh Anh Uniflow

Ứng dụng quản lý thu chi cho cơ sở sản xuất, chạy hoàn toàn trên trình duyệt (một file `index.html`, không cần cài đặt hay máy chủ).

## Tính năng
- **Tổng quan**: tổng thu, tổng chi, lợi nhuận, biên lợi nhuận; biểu đồ thu/chi theo tháng; cơ cấu chi phí; bảng thống kê theo tháng; xuất báo cáo CSV.
- **Thu, Chi**: thêm / sửa / xóa giao dịch, lọc theo tháng, năm, loại và phân loại.
- **Nhân viên**: họ tên, địa chỉ, điện thoại, chức vụ.
- **Đơn hàng**: tạo / sửa / xóa đơn, cập nhật trạng thái, ghi thu vào tab Thu, Chi; quản lý khách hàng (họ tên, địa chỉ, điện thoại).
- Hỗ trợ điện thoại (menu dưới đáy màn hình, danh sách dạng thẻ).
- **Backup dữ liệu**: sao chép / khôi phục toàn bộ dữ liệu dạng JSON.

## Cách dùng
Mở file `index.html` bằng trình duyệt. Dữ liệu được lưu trong trình duyệt (localStorage) của từng thiết bị, hãy dùng nút **Backup dữ liệu** để sao lưu định kỳ.

## Lưu ý
- File `index.html` có chứa sẵn dữ liệu thu chi và thông tin nhân viên đã nạp từ bản backup 05/12/2026. Hãy giữ repository ở chế độ **Private**.
- Phiên bản: v1.1
