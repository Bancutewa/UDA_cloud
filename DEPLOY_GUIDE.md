# 🚀 HƯỚNG DẪN DEPLOY DỰ ÁN - ĐÃ CẬP NHẬT

## ⚠️ Thay đổi quan trọng:

- **Frontend và Backend dùng CHUNG 1 DOMAIN** (uda-tien101119-donga.edu.vn)
- **Nginx proxy các request `/api/*` tới backend** (port 3000)
- **Không cần CORS** vì cùng domain

---

## 📋 CÁC BƯỚC THỰC HIỆN

### 1️⃣ Cập nhật Nginx Config

```bash
# Copy file config mới
sudo cp nginx-config.conf /etc/nginx/conf.d/uda-tien101119-donga.edu.vn.conf

# Kiểm tra cấu hình
sudo nginx -t

# Reload Nginx
sudo nginx -s reload
```

---

### 2️⃣ Rebuild Frontend (đã cập nhật API endpoints)

```bash
cd frontend/

# Build lại với config mới
npm run build

# Xóa build cũ và copy build mới
sudo rm -rf /var/www/uda-frontend/*
sudo cp -r build/* /var/www/uda-frontend/

# Kiểm tra quyền
sudo chown -R www-data:www-data /var/www/uda-frontend/
sudo chmod -R 755 /var/www/uda-frontend/
```

---

### 3️⃣ Kiểm tra Backend đang chạy đúng port

```bash
# Kiểm tra backend service
sudo systemctl status uda-backend

# Kiểm tra backend có đang lắng nghe port 3000 không
sudo netstat -tlnp | grep :3000
# hoặc
sudo lsof -i :3000

# Xem log backend
journalctl -u uda-backend -f
```

**Nếu backend chưa chạy:**

```bash
# Khởi động lại backend
sudo systemctl restart uda-backend
sudo systemctl enable uda-backend
```

---

### 4️⃣ Kiểm tra kết nối Database

```bash
# Đăng nhập MySQL
sudo mysql -u root

# Trong MySQL console:
USE rikkei_finalproject;
SHOW TABLES;
SELECT * FROM category LIMIT 5;
exit;
```

---

### 5️⃣ Test thử API

```bash
# Test API qua Nginx
curl http://uda-tien101119-donga.edu.vn/api/v1/category

# Test trực tiếp backend (không qua Nginx)
curl http://localhost:3000/api/v1/category
```

---

## 🔍 TROUBLESHOOTING

### Lỗi 1: API trả về HTML thay vì JSON

**Nguyên nhân:** Nginx chưa proxy đúng, vẫn serve frontend cho `/api/*`

**Giải pháp:**

```bash
# Kiểm tra lại config Nginx
sudo nginx -t
cat /etc/nginx/conf.d/uda-tien101119-donga.edu.vn.conf

# Đảm bảo block location /api/ ở TRƯỚC location /
# Reload lại Nginx
sudo nginx -s reload
```

---

### Lỗi 2: 502 Bad Gateway khi gọi API

**Nguyên nhân:** Backend không chạy hoặc không listen port 3000

**Giải pháp:**

```bash
# Kiểm tra backend
sudo systemctl status uda-backend
journalctl -u uda-backend -n 50

# Restart backend
sudo systemctl restart uda-backend
```

---

### Lỗi 3: Backend không kết nối được database

**Nguyên nhân:** MySQL service chưa chạy hoặc credentials sai

**Giải pháp:**

```bash
# Kiểm tra MySQL
sudo systemctl status mysql

# Kiểm tra user và database
sudo mysql -u root
SHOW DATABASES;
SELECT user, host FROM mysql.user WHERE user='uda';
exit;
```

---

### Lỗi 4: CORS error (không nên xảy ra nữa)

**Nguyên nhân:** Frontend vẫn gọi domain khác hoặc Nginx config sai

**Giải pháp:**

- Đảm bảo frontend đã rebuild với config mới (relative paths `/api/*`)
- Kiểm tra trong Chrome DevTools > Network > Request URL phải là `http://uda-tien101119-donga.edu.vn/api/v1/...`

---

## ✅ CHECKLIST CUỐI CÙNG

- [ ] Nginx config có block `location /api/` proxy tới `http://localhost:3000`
- [ ] Backend service đang chạy: `sudo systemctl status uda-backend`
- [ ] Backend listen port 3000: `sudo netstat -tlnp | grep :3000`
- [ ] MySQL đang chạy và có database `rikkei_finalproject`
- [ ] Frontend đã rebuild với API endpoints dùng relative paths
- [ ] Test API: `curl http://uda-tien101119-donga.edu.vn/api/v1/category` trả về JSON

---

## 📊 KIẾN TRÚC TRIỂN KHAI

```
Client Browser
     ↓
http://uda-tien101119-donga.edu.vn
     ↓
   Nginx :80
     ├─→ /api/*        → proxy_pass → Backend NodeJS :3000 → MySQL
     └─→ /*            → serve static → Frontend /var/www/uda-frontend/
```

**Lợi ích:**

- ✅ Chung 1 domain → Không bị CORS
- ✅ Dễ quản lý SSL certificate (chỉ cần 1 cert)
- ✅ Tiết kiệm tài nguyên
- ✅ Frontend và Backend tách biệt nhưng liên kết chặt chẽ

---

## 🎯 KẾT QUẢ MONG ĐỢI

Sau khi hoàn thành, bạn có thể:

1. Truy cập `http://uda-tien101119-donga.edu.vn` → thấy frontend
2. API calls từ frontend tự động gọi tới backend qua Nginx proxy
3. Kiểm tra Network tab trong Chrome DevTools:
   - Request URL: `http://uda-tien101119-donga.edu.vn/api/v1/category`
   - Status: `200 OK`
   - Response: JSON data (không phải HTML)
