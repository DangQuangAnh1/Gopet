# 🎮 Hướng Dẫn Cài Đặt và Chạy Game GoPet Server

## 📋 Tổng Quan Dự Án

Dự án GoPet bao gồm các thành phần chính:

1. **GServer** - Máy chủ game chính (C# .NET 8.0)
2. **GopetHost** - Web hosting/Quản lý game (ASP.NET Core .NET 8.0)
3. **CDNgoPet** - CDN service phục vụ file tĩnh (ASP.NET Core .NET 8.0)
4. **goPetJ2ME** - Game client Java J2ME
5. **Database** - MySQL/MariaDB với 3 database: `gopet_game`, `gopet_log`, `gopet_web`

---

## 🔧 Yêu Cầu Hệ Thống

### Phần Mềm Cần Cài Đặt:

1. **.NET 8.0 SDK** 
   - Tải từ: https://dotnet.microsoft.com/download/dotnet/8.0
   - Hoặc trên Linux: 
   ```bash
   sudo apt-get update
   sudo apt-get install -y dotnet-sdk-8.0
   ```

2. **MySQL/MariaDB Server**
   - MySQL 8.0+ hoặc MariaDB 10.5+
   - Trên Linux:
   ```bash
   sudo apt-get update
   sudo apt-get install -y mysql-server
   # Hoặc MariaDB
   sudo apt-get install -y mariadb-server
   ```

3. **Git** (nếu cần clone từ repository)

---

## 📦 Bước 1: Thiết Lập Database

### 1.1. Khởi động MySQL và tạo database

```bash
# Đăng nhập vào MySQL
sudo mysql -u root -p

# Hoặc nếu không có password:
mysql -u root
```

### 1.2. Tạo các database cần thiết

```sql
CREATE DATABASE IF NOT EXISTS gopet_game CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
CREATE DATABASE IF NOT EXISTS gopet_log CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
CREATE DATABASE IF NOT EXISTS gopettae_gopet_web CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;

-- Tạo user (tùy chọn, hoặc dùng root)
CREATE USER IF NOT EXISTS 'gopet_user'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON gopet_game.* TO 'gopet_user'@'localhost';
GRANT ALL PRIVILEGES ON gopet_log.* TO 'gopet_user'@'localhost';
GRANT ALL PRIVILEGES ON gopettae_gopet_web.* TO 'gopet_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### 1.3. Import dữ liệu database

```bash
cd /home/bss/Atk/Open-goPet/Database

# Import database game
mysql -u root -p gopet_game < gopet_game.sql

# Import database log
mysql -u root -p gopet_log < gopet_log.sql

# Import database web
mysql -u root -p gopettae_gopet_web < gopet_web.sql
```

**Lưu ý:** Nếu bạn dùng user khác, thay `root` bằng username của bạn.

---

## ⚙️ Bước 2: Cấu Hình Server Game (GServer)

### 2.1. Cấu hình kết nối database

Chỉnh sửa file `/home/bss/Atk/Open-goPet/GServer/config/database.json`:

```json
{
  "host": "127.0.0.1",
  "port": 3306,
  "database": "gopet_game",
  "username": "root",
  "password": "your_mysql_password",
  "host_web": "127.0.0.1",
  "port_web": 3306,
  "database_web": "gopettae_gopet_web",
  "username_web": "root",
  "password_web": "your_mysql_password"
}
```

### 2.2. Cấu hình server

Chỉnh sửa file `/home/bss/Atk/Open-goPet/GServer/config/server.json`:

```json
{
  "portGopetServer": 19180,
  "portHttpServer": 8082,
  "domainName": "localhost",
  "initLog": false,
  "outputFileName": "output.txt",
  "errorFileName": "error.txt",
  "hourMaintenance": 5,
  "minMaintenance": 0,
  "isOnlyAdminLogin": false,
  "isServerTest": true,
  "isShowMessageWhenLogin": false,
  "messageWhenLogin": "Server đang trong chế độ test",
  "apiKey": "your_api_key_here"
}
```

**Giải thích các thông số:**
- `portGopetServer`: Port để game client kết nối (mặc định: 19180)
- `portHttpServer`: Port cho HTTP API (mặc định: 8082)
- `isServerTest`: Đặt `true` để chạy ở chế độ test
- `isOnlyAdminLogin`: Đặt `true` nếu chỉ cho phép admin đăng nhập

### 2.3. Cấu hình App.config (tùy chọn)

Chỉnh sửa file `/home/bss/Atk/Open-goPet/GServer/App.config` nếu cần:

```xml
<connectionStrings>
  <add connectionString="SERVER=127.0.0.1;Port=3306;DATABASE=gopet_game;UID=root;PASSWORD=your_password;CharSet=utf8;Pooling=true;" 
       name="GameConnectString" />
  <add connectionString="SERVER=127.0.0.1;Port=3306;DATABASE=gopet_log;UID=root;PASSWORD=your_password;CharSet=utf8;Pooling=true;" 
       name="LogConnectString" />
  <add connectionString="SERVER=127.0.0.1;Port=3306;DATABASE=gopettae_gopet_web;UID=root;PASSWORD=your_password;CharSet=utf8;Pooling=true;" 
       name="WebConnectString" />
</connectionStrings>
```

---

## 🌐 Bước 3: Cấu Hình Web Host (GopetHost)

### 3.1. Cấu hình kết nối database

Chỉnh sửa file `/home/bss/Atk/Open-goPet/GopetHost/appsettings.json`:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "AppConnectionStr": "SERVER=127.0.0.1;Port=3306;DATABASE=gopettae_gopet_web;UID=root;PASSWORD=your_password;CharSet=utf8;",
    "AppConnectionStrLocal": "SERVER=127.0.0.1;Port=3306;DATABASE=gopettae_gopet_web;UID=root;PASSWORD=your_password;CharSet=utf8;"
  },
  "ReCaptcha": {
    "SiteKey": "your_recaptcha_site_key",
    "SecretKey": "your_recaptcha_secret_key",
    "Version": "v2",
    "UseRecaptchaNet": false,
    "ScoreThreshold": 0.5
  }
}
```

**Lưu ý:** 
- Đối với môi trường Development, hệ thống sẽ dùng `AppConnectionStrLocal`
- ReCaptcha có thể để trống hoặc tạo key miễn phí tại https://www.google.com/recaptcha

---

## 📁 Bước 4: Cấu Hình CDN (CDNgoPet)

CDN service đơn giản hơn, không cần cấu hình database. Bạn chỉ cần đảm bảo thư mục `wwwroot` có đủ file cần thiết.

---

## 🚀 Bước 5: Build và Chạy Các Service

### 5.1. Build GServer (Game Server)

```bash
cd /home/bss/Atk/Open-goPet/GServer
dotnet restore
dotnet build -c Release

# Chạy server
dotnet run -c Release
```

Hoặc publish để chạy độc lập:

```bash
dotnet publish -c Release -r linux-x64 --self-contained true -o ./publish
cd publish
./Gopet
```

### 5.2. Build và chạy GopetHost (Web Host)

```bash
cd /home/bss/Atk/Open-goPet/GopetHost
dotnet restore
dotnet build -c Release
dotnet run -c Release
```

Mặc định web sẽ chạy tại: `http://localhost:5192` hoặc `https://localhost:7226`

### 5.3. Build và chạy CDNgoPet (CDN)

```bash
cd /home/bss/Atk/Open-goPet/CDNgoPet
dotnet restore
dotnet build -c Release
dotnet run -c Release
```

---

## 🎯 Bước 6: Chạy Game Client (J2ME)

### 6.1. Yêu cầu:

- **NetBeans IDE 8.x** (khuyến nghị 8.2)
- **Java ME SDK / Wireless Toolkit (WTK)**
  - Tải từ: https://www.oracle.com/java/technologies/java-archive-downloads-javame-downloads.html

### 6.2. Cấu hình trong NetBeans:

1. Mở NetBeans
2. `File → Open Project` → Chọn thư mục `goPetJ2ME`
3. `Tools → Java Platforms → Add Platform → Java ME MIDP Platform Emulator`
4. Thêm Java ME SDK vào project
5. Cấu hình server IP trong code client (tìm file chứa server address)
6. `Run` hoặc `Build` để biên dịch và chạy

### 6.3. Hoặc chạy file JAR đã build sẵn:

```bash
cd /home/bss/Atk/Open-goPet/CDNgoPet/wwwroot/Upload
# File jar có sẵn trong thư mục này
```

---

## ✅ Kiểm Tra và Troubleshooting

### Kiểm tra các service đang chạy:

```bash
# Kiểm tra port game server
netstat -tuln | grep 19180

# Kiểm tra port HTTP API
netstat -tuln | grep 8082

# Kiểm tra port web
netstat -tuln | grep 5192

# Kiểm tra MySQL
sudo systemctl status mysql
# hoặc
sudo systemctl status mariadb
```

### Lỗi thường gặp:

1. **Lỗi kết nối database:**
   - Kiểm tra MySQL đã chạy chưa: `sudo systemctl status mysql`
   - Kiểm tra username/password trong config files
   - Kiểm tra database đã được import chưa

2. **Lỗi port đã được sử dụng:**
   - Đổi port trong file config hoặc kill process đang dùng port:
   ```bash
   sudo lsof -i :19180
   sudo kill -9 <PID>
   ```

3. **Lỗi permission:**
   - Đảm bảo có quyền đọc/ghi vào thư mục `logs`, `assets`, etc.
   ```bash
   sudo chmod -R 755 /home/bss/Atk/Open-goPet/GServer
   ```

4. **Lỗi .NET SDK:**
   - Kiểm tra version: `dotnet --version` (cần 8.0+)
   - Cài đặt lại: https://dotnet.microsoft.com/download

---

## 📝 Tóm Tắt Các Lệnh Chạy Nhanh

```bash
# Terminal 1: Chạy Game Server
cd /home/bss/Atk/Open-goPet/GServer
dotnet run -c Release

# Terminal 2: Chạy Web Host
cd /home/bss/Atk/Open-goPet/GopetHost
dotnet run -c Release

# Terminal 3: Chạy CDN (tùy chọn)
cd /home/bss/Atk/Open-goPet/CDNgoPet
dotnet run -c Release
```

---

## 🔐 Lưu Ý Bảo Mật

1. **Đổi tất cả password mặc định** trong các file config
2. **Không commit** các file config chứa password vào Git
3. **Sử dụng firewall** để bảo vệ các port không cần thiết
4. **Backup database** thường xuyên

---

## 📚 Tài Liệu Tham Khảo

- README.md trong thư mục gốc để hiểu thêm về game
- File config mẫu trong thư mục `config/` và `Properties/`

---

## 🎮 Chúc Bạn Chơi Game Vui Vẻ!

Nếu gặp vấn đề, hãy kiểm tra:
1. Log files trong thư mục `logs/` (nếu có)
2. Console output khi chạy các service
3. Database connection strings
4. Firewall và network settings
