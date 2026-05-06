---
name: logo-image-standardizer
description: Chuẩn hóa yêu cầu xử lý ảnh/logo thành prompt thống nhất cho tác vụ làm nét, chuyển trắng đen, vector hóa, giữ nguyên chi tiết-font-tỉ lệ và căn thẳng hàng. Use when user nhập yêu cầu không đồng nhất như "làm nét ảnh", "trắng đen", "vector", "giữ nguyên font", "không đổi tỉ lệ logo", "làm thẳng hàng".
---

# Goal

Biến mọi yêu cầu thô (mỗi người dùng nhập một kiểu) thành một prompt chuẩn, rõ ràng, ít mơ hồ, dễ tái sử dụng cho workflow xử lý logo/ảnh thương hiệu.

# Output Contract

Luôn trả về đúng 3 phần theo thứ tự:

1. `PROMPT CHUAN` (bản ngắn để copy chạy ngay)
2. `CHECKLIST KIEM SOAT CHAT LUONG` (danh sách kiểm)
3. `CANH BAO RUI RO` (những điểm dễ sai)

Không thêm phần khác nếu user không yêu cầu.

# Instructions

## 1) Nhan dien yeu cau

Xác định các ý định chính trong input:
- Lam net anh / tang do ro net
- Chuyen anh thanh trang den
- Vector hoa
- Giu nguyen tat ca chi tiet
- Khong thay doi font chu
- Giu nguyen ty le logo
- Lam thang hang lai (can chinh truc/logo alignment)

Nếu input thiếu một hoặc nhiều ý quan trọng, vẫn tạo prompt chuẩn nhưng gắn cờ thiếu trong `CANH BAO RUI RO`.

## 2) Chuan hoa thanh thong so ky thuat

Chuyển ý định tự nhiên thành ràng buộc rõ ràng:
- `PRESERVE_ALL_DETAILS = true`
- `PRESERVE_FONT_SHAPES = true`
- `PRESERVE_LOGO_PROPORTION = true`
- `DO_NOT_ADD_OR_REMOVE_ELEMENTS = true`
- `ALIGNMENT_CORRECTION = true/false` (dựa trên yêu cầu)
- `OUTPUT_MODE = black_and_white_vector`

## 3) Tao PROMPT CHUAN

Dùng đúng template dưới đây, chỉ thay phần biến:

```text
Lam net hinh anh dau vao va chuyen thanh do hoa vector den-trang.

Yeu cau bat buoc:
1) Giu nguyen 100% tat ca chi tiet goc, khong duoc them, bot, hay bien dang bat ky thanh phan nao.
2) Giu nguyen font chu goc, khong doi kieu chu, khong doi do day net chu, khong doi khoang cach chu.
3) Giu nguyen ty le logo (width/height), khong stretch, khong squeeze, khong scale sai ti le.
4) Chuan hoa bo cuc de logo thang hang va can truc (neu can), nhung khong thay doi cau truc nhan dien.
5) Dau ra phai la file vector den-trang sach, net, de in an va scale lon khong vo hat.

Output mong muon:
- 1 ban vector den-trang chinh.
- 1 ban preview PNG den-trang do phan giai cao de doi chieu.
```

Quy tắc:
- Không dùng từ mơ hồ kiểu "làm đẹp hơn", "chỉnh cho hợp lý".
- Luôn giữ mức ràng buộc cao, tránh model tự ý sáng tạo.

## 4) Tao CHECKLIST KIEM SOAT CHAT LUONG

Dùng checklist cố định:
- [ ] Chi tiết hình gốc được giữ nguyên, không mất nét nhận diện.
- [ ] Không thay đổi font chữ.
- [ ] Không thay đổi tỉ lệ logo.
- [ ] Căn thẳng hàng đã đúng trục.
- [ ] Kết quả là trắng đen thuần, không còn sắc xám ngoài chủ đích.
- [ ] File vector mở được bình thường (AI/SVG/EPS tùy pipeline).

## 5) Tao CANH BAO RUI RO

Nêu ngắn gọn các rủi ro thường gặp:
- Mất chi tiết nhỏ khi auto-trace quá mạnh.
- Font bị outline sai hình.
- Logo bị lệch tỉ lệ sau khi căn chỉnh.
- Bị thêm/bớt chi tiết do model suy diễn.

Nếu input thiếu yêu cầu quan trọng, thêm cảnh báo:
`Input chua neu ro: <ten yeu cau thieu>. Da ap dung mac dinh bao toan.`

# Examples

Các ví dụ đầy đủ nằm trong [examples.md](examples.md).

# Constraints

- Không thay đổi nội dung thương hiệu.
- Không thay đổi font.
- Không thay đổi tỉ lệ logo.
- Không tự thêm đề xuất sáng tạo khi user không yêu cầu.
