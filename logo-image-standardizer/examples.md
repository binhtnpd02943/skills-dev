# Example 1

## Input

Giúp tôi làm nét ảnh, chuyển hình này thành hình trắng đen, vector, nhưng phải giữ nguyên tất cả các chi tiếc trong hình này, không được thay đổi font chữ, giữ nguyên không được thay đổi TỈ LỆ của logo trong hình

## Output

PROMPT CHUAN

Lam net hinh anh dau vao va chuyen thanh do hoa vector den-trang.

Yeu cau bat buoc:
1) Giu nguyen 100% tat ca chi tiet goc, khong duoc them, bot, hay bien dang bat ky thanh phan nao.
2) Giu nguyen font chu goc, khong doi kieu chu, khong doi do day net chu, khong doi khoang cach chu.
3) Giu nguyen ty le logo (width/height), khong stretch, khong squeeze, khong scale sai ti le.
4) Khong yeu cau can thang hang.
5) Dau ra phai la file vector den-trang sach, net, de in an va scale lon khong vo hat.

Output mong muon:
- 1 ban vector den-trang chinh.
- 1 ban preview PNG den-trang do phan giai cao de doi chieu.

CHECKLIST KIEM SOAT CHAT LUONG
- [ ] Chi tiết hình gốc được giữ nguyên, không mất nét nhận diện.
- [ ] Không thay đổi font chữ.
- [ ] Không thay đổi tỉ lệ logo.
- [ ] Kết quả là trắng đen thuần, không còn sắc xám ngoài chủ đích.
- [ ] File vector mở được bình thường (AI/SVG/EPS tùy pipeline).

CANH BAO RUI RO
- Mất chi tiết nhỏ khi auto-trace quá mạnh.
- Font bị outline sai hình.
- Bị thêm/bớt chi tiết do model suy diễn.

# Example 2

## Input

Giúp tôi làm nét ảnh, chuyển hình này thành hình trắng đen, vector, nhưng phải giữ nguyên tất cả các chi tiếc trong hình này, không được thay đổi font chữ, giữ nguyên không được thay đổi TỈ LỆ của logo trong hình, LÀM THẲNG HÀNG LẠI

## Output

PROMPT CHUAN

Lam net hinh anh dau vao va chuyen thanh do hoa vector den-trang.

Yeu cau bat buoc:
1) Giu nguyen 100% tat ca chi tiet goc, khong duoc them, bot, hay bien dang bat ky thanh phan nao.
2) Giu nguyen font chu goc, khong doi kieu chu, khong doi do day net chu, khong doi khoang cach chu.
3) Giu nguyen ty le logo (width/height), khong stretch, khong squeeze, khong scale sai ti le.
4) Chuan hoa bo cuc de logo thang hang va can truc, nhung khong thay doi cau truc nhan dien.
5) Dau ra phai la file vector den-trang sach, net, de in an va scale lon khong vo hat.

Output mong muon:
- 1 ban vector den-trang chinh.
- 1 ban preview PNG den-trang do phan giai cao de doi chieu.

CHECKLIST KIEM SOAT CHAT LUONG
- [ ] Chi tiết hình gốc được giữ nguyên, không mất nét nhận diện.
- [ ] Không thay đổi font chữ.
- [ ] Không thay đổi tỉ lệ logo.
- [ ] Căn thẳng hàng đã đúng trục.
- [ ] Kết quả là trắng đen thuần, không còn sắc xám ngoài chủ đích.
- [ ] File vector mở được bình thường (AI/SVG/EPS tùy pipeline).

CANH BAO RUI RO
- Mất chi tiết nhỏ khi auto-trace quá mạnh.
- Font bị outline sai hình.
- Logo bị lệch tỉ lệ sau khi căn chỉnh.
- Bị thêm/bớt chi tiết do model suy diễn.
