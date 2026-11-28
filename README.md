

## 1. Thông tin sinh viên
- Họ tên: Vũ Thị Lan
- Mã sinh viên: 2400027
- Lớp: k4818-CNTT1
- Học phần: Linux và lập trình mã nguồn mở

## 2. Môi trường thực hành
- Hệ điều hành: Ubuntu
- Phiên bản: $(grep -oP '(?<=PRETTY_NAME=").*(?=")' /etc/os-release 2>/dev/null || uname -r)
- Git version: $(git --version | awk '{print $3}')

## 3. Các lệnh Linux đã sử dụng
- `mkdir -p`, `touch`, `cat`, `ls -R`: Tạo cấu trúc thư mục, tệp và hiển thị cây thư mục.
- `wc -l`, `grep`, `sort`, `cp`, `ls -l`, `chmod 640`: Đếm dòng, tìm `SV03`, sắp xếp, sao lưu tệp, xem và đổi quyền truy cập.
- `bash scripts/thongke.sh`: Chạy script thống kê danh sách sinh viên và xuất báo cáo ra `result/baocao.txt`.
- `git init`, `git status`, `git add`, `git commit`, `git log --oneline`, `git remote add`, `git push`: Quản lý phiên bản và đẩy code lên GitHub.

## 4. Kết quả thực hiện
- Kết quả tạo thư mục: Đã tạo đầy đủ cấu trúc `BaiTapLinux_GitHub/` gồm `data/`, `scripts/`, `result/` và `README.md`.
- Kết quả xử lý tệp: Đã xem nội dung, đếm dòng, tìm `SV03`, sắp xếp, sao chép `sinhvien_backup.txt` và đổi quyền `sinhvien.txt` thành `640`.
- Kết quả chạy Shell Script: Chạy thành công `bash scripts/thongke.sh` và ghi báo cáo vào `result/baocao.txt`.
- Kết quả phân quyền: Quyền của `data/sinhvien.txt` là `-rw-r-----` (`640`).

## 5. Kết quả Git và GitHub
- Repository: BaiTapLinux_GitHub
- Số lượng commit: 2
- Đường dẫn GitHub: https://github.com/USERNAME/BaiTapLinux_GitHub
- Hoan thanh bai tap thuc hanh Linux & GitHub.
