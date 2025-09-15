# VNC Desktop in Docker (XFCE + SSH Tunnel)

A minimal Ubuntu 22.04 container with **OpenSSH** preinstalled.
You **SSH into the container first**, then install **XFCE + TigerVNC** inside it, and finally connect via **VNC over SSH tunnel** from Windows.

## 🧰 Requirements

* **Windows** with **Docker Desktop** (Linux containers).
* **PowerShell** and **OpenSSH Client** (`ssh -V` to verify; if missing, install via Windows Optional Features).
* A VNC viewer (**RealVNC Viewer**) on Windows.&#x20;

## 📦 Project Structure

The repo already includes:

* `Dockerfile` – Ubuntu 22.04 + OpenSSH server + non-root user `student`.
* `docker-compose.yml` – service `desktop`, exposes SSH on host port `2222`, persists `/home/student` via volume. &#x20;

> ⚠️ Lưu ý: Compose V2 dùng lệnh `docker compose` (không có dấu gạch nối).

## 🚀 Quick Start

Trong thư mục dự án (chứa `Dockerfile` và `docker-compose.yml`):

```powershell
# 1) Build & run
docker compose up -d --build

# 2) Kiểm tra container & cổng SSH
docker ps
Test-NetConnection 127.0.0.1 -Port 2222
```

**SSH vào container** (mặc định user/password: `student` / `student`):

```powershell
ssh student@127.0.0.1 -p 2222
# password: student
```

Các bước trên tương ứng phần “Build và chạy container” và “SSH vào container”. &#x20;

## 🖥️ Cài Desktop (XFCE) + VNC **bên trong** container

Sau khi SSH vào container (đang ở shell Ubuntu):

```bash
sudo apt update
sudo apt install -y xfce4 xfce4-goodies tigervnc-standalone-server dbus-x11 xauth x11-xserver-utils xfonts-base
```

Tạo mật khẩu VNC và file `~/.vnc/xstartup`:

```bash
mkdir -p ~/.vnc
vncpasswd   # nhập mật khẩu (chỉ 1 loại, không cần view-only)

cat > ~/.vnc/xstartup << 'EOF'
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS

export XDG_RUNTIME_DIR="/run/user/$(id -u)"
mkdir -p "$XDG_RUNTIME_DIR"
chmod 700 "$XDG_RUNTIME_DIR"

[ -f "$HOME/.Xresources" ] && xrdb "$HOME/.Xresources"

exec dbus-launch --exit-with-session startxfce4
EOF

chmod 700 ~/.vnc
chmod 600 ~/.vnc/passwd
chmod +x ~/.vnc/xstartup
```

Đảm bảo quyền cho socket X11:

```bash
sudo mkdir -p /tmp/.X11-unix
sudo chown root:root /tmp/.X11-unix
sudo chmod 1777 /tmp/.X11-unix
```

Khởi động VNC server (display `:1`, 1366×768, 24-bit, chỉ nhận kết nối local):

```bash
vncserver :1 -geometry 1366x768 -depth 24 -localhost yes
```

Bạn có thể kiểm tra log đang chạy:

```bash
ps -ef | grep Xtigervnc
tail -n 50 ~/.vnc/*:1.log
```

Các bước này khớp với phần cài XFCE/VNC, tạo `xstartup`, chỉnh quyền X11, và run VNC.   &#x20;

## 🔐 SSH Tunnel + Kết nối VNC từ Windows

Mở **PowerShell mới trên Windows** (giữ cửa sổ mở để duy trì tunnel):

```powershell
ssh -N -L 5901:127.0.0.1:5901 -p 2222 student@127.0.0.1
```

Mở **RealVNC Viewer** → kết nối đến `127.0.0.1:5901` → nhập mật khẩu VNC bạn đã đặt qua `vncpasswd` → bạn sẽ thấy desktop XFCE.&#x20;

## 🛑 Dừng / Dọn dẹp

Bên trong container:

```bash
vncserver -kill :1
```

Trên Windows (thư mục dự án):

```powershell
docker compose down
```

Tham chiếu thao tác dừng đúng theo plan.&#x20;

---

## ❓ FAQ / Troubleshooting

* **VNC Viewer báo không kết nối được**
  Hãy chắc chắn **tunnel** đang chạy (`ssh -N -L 5901:127.0.0.1:5901 -p 2222 student@127.0.0.1`) và VNC server trong container đang **listen local** (`vncserver :1 -localhost yes`). Kiểm tra log `~/.vnc/*:1.log`.&#x20;

* **Màn hình đen khi vào XFCE**
  Kiểm tra quyền thực thi của `~/.vnc/xstartup` (`chmod +x ~/.vnc/xstartup`) và đảm bảo nội dung gọi `startxfce4` kèm `dbus-launch` đúng như mẫu ở trên.&#x20;

* **Lỗi quyền X11 / không thấy GUI**
  Đảm bảo `/tmp/.X11-unix` tồn tại và có `chmod 1777`.&#x20;

* **Cổng xung đột**
  Nếu `2222` bận, đổi mapping SSH trong `docker-compose.yml` (ví dụ `3022:22`) và cập nhật lệnh SSH/tunnel tương ứng.

---

## 🧪 Lệnh tiện dụng

```powershell
# Rebuild từ đầu
docker compose build --no-cache

# Xem log container
docker compose logs -f

# Vào shell container (không qua SSH)
docker compose exec desktop bash
```

---

## Result

![Result](./result.png)


