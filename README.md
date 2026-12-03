# Đảo Sinh Tồn

Nhảy dù xuống hòn đảo cùng 24 đối thủ máy, nhặt súng trong nhà hoang, chạy trước vòng bo đang thu hẹp và là người cuối cùng còn đứng.

**▶ Chơi ngay trên trình duyệt: https://sinhton.tanninh.id.vn** (máy tính và điện thoại, không cần cài)

<p align="center">
<img src="prototypes/dao-sinh-ton/evidence/play.png" width="48%" alt="Đảo Sinh Tồn">
</p>

- **Thể loại:** FPS battle royale 3D low-poly với bot (three.js), lấy ý tưởng thể loại PUBG, không sao chép
- **Điều khiển:** Chuột nhìn/bắn/ngắm · WASD đi · Shift chạy · Space nhảy · C ngồi · R nạp đạn · E nhặt · 1/2 đổi súng · Q băng cứu thương · M bản đồ · P dừng.
- **Công nghệ:** HTML5 + JavaScript thuần, không cần build; deploy GitHub Pages.

## Chạy local

```bash
git clone https://github.com/leesanhoon/dao-sinh-ton
cd dao-sinh-ton
python3 -m http.server 8000   # mở http://localhost:8000
```

## Cấu trúc

- `prototypes/dao-sinh-ton/` — mã nguồn game (`index.html`, `game.js`, ...) và ảnh chụp kiểm thử trong `evidence/`
- `design/game-brief.md` — bản mô tả game một trang: ý tưởng, lối chơi, tính năng
- `.claude/`, `studio-tests/` — bộ công cụ [Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) (MIT) dùng để dựng game

Bản README gốc của bộ công cụ: [docs/STUDIO-README.md](docs/STUDIO-README.md).
