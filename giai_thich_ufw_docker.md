# KHẮC PHỤC LỖ HỔNG DOCKER BYPASS TƯỜNG LỬA UFW

## Nguyên nhân
Khi khai báo `ports: - "8080:8080"`, Docker mặc định bind port vào `0.0.0.0:8080` và chèn rule `DNAT` trực tiếp vào chain `DOCKER` của `iptables` (trước chain `ufw-user-input`), khiến UFW bị vô hiệu hóa đối với cổng đó.

## Giải pháp (`127.0.0.1:8080:8080`)
- Khi đổi sang `"127.0.0.1:8080:8080"`, Docker chỉ bind cổng 8080 trên giao diện mạng nội bộ loopback (`lo` / `127.0.0.1`).
- Mọi kết nối từ Internet đi qua card mạng public (`eth0`) tới port 8080 sẽ bị từ chối hoàn toàn.
- Nginx chạy trên cùng máy chủ VPS vẫn proxy bình thường tới `http://127.0.0.1:8080`.
