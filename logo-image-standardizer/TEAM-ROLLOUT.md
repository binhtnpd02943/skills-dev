# Team Rollout (Zero-Setup)

Muc tieu: de toan bo team MEDIA ap dung chung mot chuan yeu cau ma KHONG can cai them cong cu.

## Huong 1 - Zero-setup (khuyen nghi de trien khai ngay)

Dung 1 "master prompt" co san, team chi copy/paste va thay noi dung.

### 1) Mau copy dung ngay

```text
Ban hay CHUAN HOA yeu cau duoi day thanh 3 phan dung format:
1) PROMPT CHUAN
2) CHECKLIST KIEM SOAT CHAT LUONG
3) CANH BAO RUI RO

Yeu cau goc:
{{DAN_YEU_CAU_GOC_CUA_USER}}

Bat buoc khoa cac rang buoc:
- Giu nguyen 100% chi tiet goc
- Khong thay doi font chu
- Khong thay doi ti le logo
- Chuyen den-trang va vector hoa
- Neu co yeu cau "lam thang hang" thi them rang buoc can truc nhung khong doi cau truc nhan dien
```

### 2) Cach team su dung

- Buoc 1: Paste mau tren vao ChatGPT/Gemini/Claude bat ky.
- Buoc 2: Thay `{{DAN_YEU_CAU_GOC_CUA_USER}}` bang noi dung khach/gui noi bo.
- Buoc 3: Lay `PROMPT CHUAN` va dua cho nguoi xu ly anh.
- Buoc 4: Dung `CHECKLIST` de QA truoc khi ban giao.

Uu diem:
- Khong can Cursor, khong can cai skill.
- Tat ca thanh vien dung cung mot format.

## Huong 2 - Team da dung Cursor (khong can cai rieng tung nguoi)

Dat skill trong repo chung (`Dev/logo-image-standardizer/`) va yeu cau team lam viec tren cung repository nay.

Dieu kien de dung:
- Thanh vien mo dung project co chua skill.
- Goi ten skill `logo-image-standardizer` khi lam viec.

Uu diem:
- Tu dong hoa tot hon.
- Giam sai lech giua cac thanh vien.

## Huong 3 - Khong dung skill, van dong bo bang SOP

Neu team khong su dung AI dong nhat, van co the dong bo bang SOP:

- Tao 1 file SOP noi bo chua:
  - Mau `PROMPT CHUAN`
  - Mau `CHECKLIST`
  - Rule "cam thay doi font/ti le/chi tiet"
- Bat buoc QA truoc khi gui file cho khach.
- Moi task deu luu kem checklist da tick.

## Khuyen nghi trien khai thuc te

Ap dung theo 2 tang:

1. **Tang nhanh (tuan nay):** su dung Huong 1 (Zero-setup) de tat ca vao quy trinh ngay.
2. **Tang ben vung (sau do):** doi voi thanh vien co Cursor, chuyen sang Huong 2 de giam thao tac tay.

## Tieu chi thanh cong

- 100% ticket media co `PROMPT CHUAN` theo mot format.
- Ty le loi "doi font / sai ti le / mat chi tiet" giam ro ret.
- Thoi gian briefing giua requester va designer giam.
