# Nhat ky loi Lab 5

## Loi trong rtl/mul16.sv (buoc 2)

- Smoke test (make sim):PASS, 206/206 phép nhân đúng.
- tb_mul16 (make sim TB_TOP=tb_mul16), dong LOI dau tien:phép nhân 13 × 11, p=0x00000000, mong đợi 0x0000008f.
- Tren dang song: phep nhan nao, thoi diem, tin hieu nao khac voi dac ta:tại cạnh handshake, a=000d, b=000b; sau đó a, b đổi thành 0000. mplier=000b rồi dịch phải; acc không cộng ở chu kỳ CALC đầu dù mplier[0]=1.
- Vi sao smoke test khong thay:smoke test giữ a, b ổn định sau khi gửi yêu cầu.
- Dong RTL sai va cach sua: đổi `if (b[cnt]) acc <= acc + mcand;` thành `if (mplier[0]) acc <= acc + mcand;`.

## 5 ban RTL cua giang vien

| Ban | Smoke test (make bug N=..)     | tb_mul16 (make bug N=.. TB_TOP=tb_mul16) |
|-----|--------------------------------|------------------------------------------|
| 1   | PASS                           | FAIL                                     |
| 2   | PASS                           | FAIL                                     |
| 3   | FAIL                           | FAIL                                     |
| 4   | FAIL                           | FAIL                                     |
| 5   | PASS                           | FAIL                                     |
Smoke test luôn để resp_ready = 1 và chỉ gửi yêu cầu mới sau khi nhận xong kết quả trước, nên không thử lúc bên nhận chưa sẵn sàng hoặc khi nhiều yêu cầu đang chờ/xử lý chồng lấn.
## Ban 1

- Dong LOI dau tien: LOI A1 t=1475000.
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4): A1.
- Tren dang song: thoi diem, tin hieu sai, gia tri: khoang 1475 ns, state roi DONE (10) sang IDLE (00) khi resp_ready=0; resp_valid tu 1 xuong 0, p giu nguyen.
- Gia thuyet (dong RTL nao sai, vi sao):nhanh DONE chuyen state_next sang IDLE vo dieu kien, khong doi resp_ready.
- Xac nhan: rtl_loi/mul16_l1.sv co dong `DONE: state_next = IDLE;`; can doi state sang IDLE chi khi resp_ready=1.

## Ban 2

- Dong LOI dau tien: LOI A2 t=205000.
- Kiem tra nao bat duoc:A2.
- Tren dang song:khoang 205 ns, req_ready va resp_valid cung bang 1.
- Gia thuyet:cach gan req_ready lam tin hieu nay van bat trong trang thai DONE.
- Xac nhan:rtl_loi/mul16_l2.sv co dong `assign req_ready = (state != CALC);`; do do req_ready cung bang 1 trong DONE. Chi nen bang 1 khi `state == IDLE`.

## Ban 3

- Dong LOI dau tien:LOI A3 t=195000.
- Kiem tra nao bat duoc:A3.
- Tren dang song:khoang 195 ns, resp_valid xuat hien som; do tre la 15 chu ky thay vi 16. Phep 13 x 11 van co acc = 0x0000008f.
- Gia thuyet: dieu kien chuyen tu CALC sang DONE lam FSM ket thuc som mot chu ky.
- Xac nhan:rtl_loi/mul16_l3.sv dat `LAST = W - 2`; dac ta can `W - 1`.

## Ban 4

- Dong LOI dau tien:LOI ket qua thu 2 t=385000, p=0x0000008f, mong doi 0x00000000.
- Kiem tra nao bat duoc: scoreboard.
- Tren dang song:tai yeu cau thu 2, a=0 va b=0 nhung acc/p van giu 0x0000008f tu phep nhan truoc trong khi tinh.
- Gia thuyet:nhanh nap yeu cau moi khong xoa acc.
- Xac nhan:rtl_loi/mul16_l4.sv thieu `acc <= '0;` trong nhanh `state == IDLE && req_valid`.


## Ban 5

- Dong LOI dau tien:LOI A1 t=3845000; p=0x00000000, canh truoc p=0x599f047b.
- Kiem tra nao bat duoc:A1.
- Tren dang song:khi ket qua dang bi giu, resp_valid=1 va resp_ready=0 nhung acc/p doi tu 0x599f047b thanh 0.
- Gia thuyet:datapath nap yeu cau moi trong DONE, lam thay doi acc/p khi ket qua dang bi giu.
-Xac nhan:rtl_loi/mul16_l5.sv dung dieu kien `state != CALC && req_valid`, nen nhanh nap chay ca trong DONE; chi duoc nap khi `state == IDLE`.
Do phu: backpressure 104, yeu cau phai cho 5213, b[15]=1 157, co so 0 3, 0xFFFF x 0xFFFF 1
