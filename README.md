# 23001627_Nguyen_Chi_Thanh_lab4
# Thực hành Mount Amazon S3 Storage về Máy Cá Nhân (AWS)

Dự án thực hành thiết lập môi trường **AWS (AWS Academy Sandbox / Free Tier)**, phân tích lựa chọn dịch vụ lưu trữ đám mây phù hợp (**Amazon S3**) và cấu hình gắn kết (**mount**) thư mục lưu trữ từ AWS về máy tính cá nhân Windows thông qua **WinFsp + Rclone**. Giải pháp cho phép thao tác kéo-thả tệp tin trực tiếp trên thư mục cục bộ (`local_folder`) để tự động đồng bộ dữ liệu lên đám mây (`aws_folder`).

---

## 1. Phân tích & Lựa chọn dịch vụ AWS Storage

Trong hệ sinh thái lưu trữ của AWS, **Amazon S3 (Simple Storage Service)** được lựa chọn để mount về máy cá nhân nhờ khả năng kết nối trực tiếp qua Internet và tối ưu chi phí:

| Dịch vụ AWS | Kiến trúc lưu trữ | Khả năng mount về PC cá nhân | Hạn mức Free Tier / Lab | Đánh giá |
| :--- | :--- | :--- | :--- | :--- |
| **Amazon S3** | Object Storage | **Có** (qua lớp trung gian WinFsp + Rclone) | **5 GB** Standard Storage, **2.000** PUT/tháng | **Được chọn** |
| **Amazon EFS** | File Storage (NFS) | Chỉ mount trực tiếp trên EC2; cần AWS Client VPN trả phí để mount về PC | 5 GB Storage | Không phù hợp |
| **Amazon EBS** | Block Storage | Chỉ gắn được vào máy ảo EC2 cùng Availability Zone | 30 GB Storage | Không hỗ trợ |

> **Cơ chế hoạt động:** Do Amazon S3 lưu trữ dữ liệu dưới dạng đối tượng (*Object Storage*) thay vì hệ thống tệp phân cấp truyền thống, trình điều khiển **WinFsp** được sử dụng để giả lập hệ thống tệp ảo trên Windows, kết hợp với **Rclone** (`--vfs-cache-mode writes`) để ánh xạ các thao tác ghi tệp cục bộ thành các lời gọi API (`PutObject` / `MultipartUpload`) lên S3 Bucket.

---

## 2. Kiến trúc & Luồng đồng bộ (Before → After)

```text
[BEFORE]
- AWS S3   : s3://nct12345678/aws_folder/  --> <empty> (0 objects)
- Local PC : C:\aws_sync\local_folder\     --> <empty> (0 items)
  (Kết nối hai chiều: aws_folder <---> local_folder)

[AFTER]
- Local PC : Copy/tạo tệp `123.txt` (87.8 KB) và `nyc_taxi_batch.sqlite` (1.71 GB)
             vào C:\aws_sync\local_folder\
      │
      ▼  (Rclone VFS Write-Back Cache -> S3 API Upload)
- AWS S3   : s3://nct12345678/aws_folder/123.txt
             s3://nct12345678/aws_folder/nyc_taxi_batch.sqlite
```

---

## 3. Quy trình triển khai chi tiết

### Bước 1: Thiết lập môi trường AWS & Khởi tạo Amazon S3 Bucket
1. Kích hoạt môi trường thực hành **AWS Academy Sandbox** (hoặc tài khoản **AWS Free Tier** đã xác minh) và lấy bộ thông tin xác thực phiên làm việc (`aws_access_key_id`, `aws_secret_access_key`, `aws_session_token`).
2. Truy cập dịch vụ **Amazon S3** (Region `us-east-1` — US East N. Virginia), tạo Bucket đặt tên **`nct12345678`**.
3. Mở Bucket `nct12345678` và tạo thư mục đích đặt tên **`aws_folder`**.

### Bước 2: Cài đặt WinFsp & Rclone trên Windows
Mở **Windows PowerShell** và thực hiện cài đặt bộ công cụ hệ thống tệp ảo **WinFsp** cùng trình đồng bộ **Rclone** theo một trong hai cách dưới đây:

* **Cách 1: Cài đặt nhanh qua trình quản lý gói Winget (Khuyến nghị)**
  ```powershell
  winget install WinFsp.WinFsp
  winget install Rclone.Rclone
  ```

* **Cách 2: Tải và cài đặt trực tiếp Rclone bằng PowerShell (Dự phòng khi không có Winget)**
  ```powershell
  Invoke-WebRequest -Uri "[https://downloads.rclone.org/rclone-current-windows-amd64.zip](https://downloads.rclone.org/rclone-current-windows-amd64.zip)" -OutFile "$env:TEMP\rclone.zip"
  Expand-Archive -Path "$env:TEMP\rclone.zip" -DestinationPath "C:\rclone" -Force
  Move-Item "C:\rclone\rclone-*\rclone.exe" "C:\Windows\System32\" -Force
  ```

* **Kiểm tra cài đặt:** Đóng cửa sổ PowerShell cũ, mở lại cửa sổ PowerShell mới và chạy lệnh kiểm tra phiên bản:
  ```powershell
  rclone version
  ```

### Bước 3: Cấu hình kết nối Rclone tới Amazon S3
Tạo remote `aws_s3` kết nối tới Amazon S3 bằng bộ khóa xác thực của phiên làm việc:

```powershell
rclone config create aws_s3 s3 provider=AWS `
  access_key_id="<YOUR_ACCESS_KEY_ID>" `
  secret_access_key="<YOUR_SECRET_ACCESS_KEY>" `
  session_token="<YOUR_SESSION_TOKEN>" `
  region="us-east-1"
```

Kiểm tra kết nối tới Bucket vừa tạo:

```powershell
rclone lsd aws_s3:nct12345678
```

### Bước 4: Mount `aws_folder` về thư mục cục bộ `local_folder`
Tạo thư mục cha `C:\aws_sync` (để Rclone tự động khởi tạo điểm gắn kết `local_folder`) và chạy lệnh mount:

```powershell
New-Item -ItemType Directory -Force -Path C:\aws_sync
rclone mount aws_s3:nct12345678/aws_folder C:\aws_sync\local_folder --vfs-cache-mode writes
```

Khi PowerShell hiển thị thông báo `The service rclone has been started.`, thư mục `C:\aws_sync\local_folder` đã sẵn sàng hoạt động như một thư mục cục bộ trên Windows File Explorer.

---

## 4. Kết quả kiểm thử thực nghiệm

| Giai đoạn | Thao tác thực hiện | Trạng thái trên Local (`C:\aws_sync\local_folder`) | Trạng thái trên AWS S3 (`nct12345678/aws_folder/`) |
| :--- | :--- | :--- | :--- |
| **Before** | Khởi chạy `rclone mount` kết nối thành công | Thư mục hiển thị trên File Explorer, trạng thái rỗng (`0 items`) | Thư mục `aws_folder/` rỗng (`Objects (0)`) |
| **After (Test 1)** | Tạo/copy tệp văn bản `123.txt` (`87.8 KB`) vào `local_folder` | Tệp `123.txt` lưu tại `C:\aws_sync\local_folder\123.txt` | Tự động đồng bộ và hiển thị `123.txt` (`87.8 KB`, lớp `Standard`) |
| **After (Test 2)** | Copy tệp dữ liệu thực nghiệm `nyc_taxi_batch.sqlite` (`1.71 GB`) vào `local_folder` | Hiển thị đầy đủ tệp dữ liệu trong thư mục cục bộ | Rclone thực hiện tải ngầm (Multipart Upload) lên `aws_folder/` |

> **Lưu ý kỹ thuật với tệp dung lượng lớn:** Khi sao chép tệp dữ liệu lớn (`1.71 GB`) vào thư mục mount sử dụng cờ `--vfs-cache-mode writes`, Windows ghi tệp vào bộ nhớ đệm cục bộ ngay lập tức và Rclone tiến hành đẩy dữ liệu lên S3 ở chế độ nền. Tệp sẽ xuất hiện trên AWS S3 Console sau khi tiến trình truyền tải đạt 100% (có thể bổ sung cờ `-v` hoặc `--progress` vào lệnh `rclone mount` để theo dõi trực tiếp tiến độ).



---

## Note

* **Ngắt kết nối an toàn:** Nhấn tổ hợp phím `Ctrl + C` tại cửa sổ PowerShell đang chạy `rclone mount` để tháo điểm gắn kết thư mục trước khi tắt máy hoặc kết thúc phiên Lab.
* **Kiểm soát hạn mức:** Luôn duy trì tổng dung lượng lưu trữ dưới **5 GB** (hạn mức Free Tier) và dọn dẹp tài nguyên sau khi hoàn tất kiểm thử.
