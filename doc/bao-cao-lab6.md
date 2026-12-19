# Bao cao Lab 6 - mul16 tu RTL den GDSII

Ho ten: Nguyen Nhan Duc  MSSV: 77482403177

## Buoc 1 - Tong hop nhanh bang Yosys

- Thong bao loi/canh bao cua Yosys truoc khi sua: `ERROR: Latch inferred for signal `\mul16.\tong' from always_comb process `\mul16.$proc$rtl/mul16.sv:0$4'.` (Verilator `make lint` cung bao `%Warning-LATCH: rtl/mul16.sv:50:5: Latch inferred for signal 'mul16.tong' (not all control paths of combinational always assign a value)`).
- Dong RTL sai va cach sua: Dong 51 trong `rtl/mul16.sv` (`if (mplier[0]) tong = acc + mcand;`) chi gan `tong` khi `mplier[0] == 1`, khong gan trong nhanh `mplier[0] == 0`. Sua thanh gan vo dieu kien trong `always_comb`: `tong = acc + mcand;` (viec chon co nap `tong` vao `acc` hay khong da nam o `if (mplier[0]) acc <= tong;` trong `always_ff`).
- Vi sao smoke test va tb_mul16 van PASS voi ban loi: Khi `mplier[0] == 0`, `tong` giu gia tri cu (tao 32 latch), nhung trong `always_ff` tin hieu `tong` chi duoc doc khi `mplier[0] == 1` — dung luc `tong` vua duoc cap nhat gia tri `acc + mcand`. Hai testbench chi kiem tra chuc nang va giao thuc ben ngoai nen khong phat hien phan cung latch du thua ben trong.
- Sau khi sua - tong so cell (Number of cells): 364
- Sau khi sua - so flip-flop ($_DFF_...) / so latch ($_DLATCH_...): 87 flip-flop (30 `$_DFFE_PP_`, 3 `$_DFF_P_`, 2 `$_SDFFCE_PN0P_`, 52 `$_SDFFE_PP0P_`) / 0 latch. Theo bang thanh ghi muc 6 dac ta: `acc` (32) + `mcand` (32) + `mplier` (16) + `cnt` (4) = 84 bit datapath, cong thanh ghi trang thai `state` (khai bao 2 bit cho 3 trang thai IDLE/CALC/DONE, Yosys ma hoa one-hot thanh 3 flip-flop) = 87 flip-flop.

## Buoc 3 - Chay flow

- Ten thu muc run:
- Thoi gian chay (phut):
- Flow ket thuc voi dong nao:

## Buoc 4 - Tong hop va timing (CLOCK_PERIOD = 20 ns)

| Chi so | Gia tri |
|---|---|
| So cell (instance count) | |
| Dien tich cell (um^2) | |
| Dien tich die (um^2) | |
| Setup worst slack (ns) | |
| Hold worst slack (ns) | |
| So vi pham setup / hold | |

Thu chu ky ngan (CLOCK_PERIOD = .... ns):

| Chi so | Gia tri |
|---|---|
| Setup worst slack (ns) | |
| So vi pham setup | |
| Goc PVT xau nhat (setup) | |

- Tan so toi da uoc luong (MHz):

## Buoc 5 - Layout

- Kich thuoc die (um x um):
- Mo ta ngan: cell dat o dau, duong nguon, cay clock:

## Buoc 6 - DRC va LVS

- So loi DRC Magic:
- So loi DRC KLayout:
- Dong ket luan cua Netgen LVS:
- So vi pham antenna:
