# Session History

Tài liệu này ghi nhận tiến độ công việc, các thay đổi kỹ thuật, tệp liên quan và việc cần làm tiếp theo cho dự án A95X F3 Air.

---

## Session 1 - 2026-11-27

### Task
Khởi tạo kho lưu trữ tài liệu triển khai A95X F3 Air và tạo các commit ban đầu theo chuẩn dự án.

### What was done
- Rà soát 6 tệp tài liệu và cấu hình chưa theo dõi, kiểm tra không có thông tin đăng nhập hoặc khóa bí mật lộ lọt.
- Tạo commit đầu tiên cho quy tắc làm việc của agent trong `AGENTS.md`.
- Tạo commit thứ hai cho bộ tài liệu phần cứng, tài liệu tham chiếu Ophub và MT7668, báo cáo Issue #3736 và hướng dẫn triển khai Armbian Trixie 6.18 cùng CUPS, Pi-hole và Tailscale.
- Kiểm tra trạng thái Git sau khi commit: nhánh `main` sạch và khớp với 2 commit đã tạo.

### Files modified
- `AGENTS.md`: thêm quy tắc quản lý phiên làm việc, chính sách ngôn ngữ, phong cách viết, quy trình mã nguồn, quy tắc commit và bảo mật.
- `A95XF3_Air_HW_Info.md`: ghi nhận thông số phần cứng của thiết bị `Shenzhen CYX Industrial Co., Ltd A95XF3-AIR` trên kernel `6.12.117-ophub`.
- `README_OPHUB.md`: tóm tắt tài liệu tham chiếu Ophub `amlogic-s9xxx-armbian` cho thiết bị `A95XF3-Air-100Mb` với mã `523`.
- `README_ELSANGITHUB.md`: tóm tắt tài liệu driver ngoài cây `elsangithub/mt7668-driver` bản `v2.0.2` và các điểm cần kiểm chứng trên SoC SM1.
- `OPHUB_ISSUE_3736_REPORT.md`: tổng hợp kết quả từ Issue #3736 về việc bật Wi-Fi `wlan_mt76x8_sdio` trên kernel `6.18.56` bằng cách chặn `btmtksdio` và ngắt nguồn hoàn toàn.
- `A95XF3_Air_DEPLOYMENT_GUIDELINE.md`: lập hướng dẫn triển khai 4 pha cho Armbian `6.18.63`, CUPS cho Canon LBP2900, Pi-hole và Tailscale.

### Git checkpoint
- `ae80086`: `chore: add repository agent guidelines`
- `51a67c0`: `docs: add A95X F3 Air deployment guideline and references`

### TODO / Next Steps
- [ ] Thực hiện Pha 1 trên thiết bị thực: flash ảnh `Armbian_26.11.0_amlogic_s905x3_trixie_6.18.63_server_2026.11.14.img.gz`, giữ nguyên `meson-sm1-a95xf3-air.dtb`, chặn `btmtksdio`, ngắt nguồn tối thiểu 15 giây và kiểm tra kết nối `wlan0` qua khởi động lại.
- [ ] Thực hiện Pha 2: sao lưu eMMC bằng `armbian-ddbr`, cài đặt lên eMMC bằng `armbian-install` với mã `523` và kiểm tra khởi động không cần USB.
- [ ] Thực hiện Pha 3: cài CUPS, biên dịch `mounaiban/captdriver` trên `aarch64` Trixie thực tế, xác nhận đường dẫn filter và tệp PPD cho Canon LBP2900 `04a9:2676`, sau đó kiểm tra quy tắc `udev`.
- [ ] Thực hiện Pha 4: tạo swap 1 GB bằng `armbian-swap 1`, cài Docker Compose, kiểm tra các biến môi trường thực tế của ảnh `pihole/pihole:latest` v6 và xác nhận định tuyến Tailscale cùng in mạng.
- [ ] Commit riêng `SESSIONS.md` khi có yêu cầu lưu checkpoint phiên làm việc.

### Notes
- Cả hai giải pháp `wlan_mt76x8_sdio` trong kernel `6.18` và `mt7668-dkms` đều phải chặn `btmtksdio` để tránh treo bus SDIO, nên Bluetooth `037A:7668` hiện vẫn bị tắt.
- Các bước biên dịch `captdriver` và cấu hình biến môi trường Pi-hole v6 trong `A95XF3_Air_DEPLOYMENT_GUIDELINE.md` cần đối chiếu trực tiếp trên hệ thống thực khi triển khai.
