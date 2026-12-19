# Bao cao Lab 6 - mul16 tu RTL den GDSII

Ho ten: Nguyen Nhan Duc  MSSV: 77482403177

## Buoc 1 - Tong hop nhanh bang Yosys

- Thong bao loi/canh bao cua Yosys truoc khi sua: `ERROR: Latch inferred for signal `\mul16.\tong' from always_comb process `\mul16.$proc$rtl/mul16.sv:0$4'.` (Verilator `make lint` cung bao `%Warning-LATCH: rtl/mul16.sv:50:5: Latch inferred for signal 'mul16.tong' (not all control paths of combinational always assign a value)`).
- Dong RTL sai va cach sua: Dong 51 trong `rtl/mul16.sv` (`if (mplier[0]) tong = acc + mcand;`) chi gan `tong` khi `mplier[0] == 1`, khong gan trong nhanh `mplier[0] == 0`. Sua thanh gan vo dieu kien trong `always_comb`: `tong = acc + mcand;` (viec chon co nap `tong` vao `acc` hay khong da nam o `if (mplier[0]) acc <= tong;` trong `always_ff`).
- Vi sao smoke test va tb_mul16 van PASS voi ban loi: Khi `mplier[0] == 0`, `tong` giu gia tri cu (tao 32 latch), nhung trong `always_ff` tin hieu `tong` chi duoc doc khi `mplier[0] == 1` — dung luc `tong` vua duoc cap nhat gia tri `acc + mcand`. Hai testbench chi kiem tra chuc nang va giao thuc ben ngoai nen khong phat hien phan cung latch du thua ben trong.
- Sau khi sua - tong so cell (Number of cells): 364
- Sau khi sua - so flip-flop ($_DFF_...) / so latch ($_DLATCH_...): 87 flip-flop (30 `$_DFFE_PP_`, 3 `$_DFF_P_`, 2 `$_SDFFCE_PN0P_`, 52 `$_SDFFE_PP0P_`) / 0 latch. Theo bang thanh ghi muc 6 dac ta: `acc` (32) + `mcand` (32) + `mplier` (16) + `cnt` (4) = 84 bit datapath, cong thanh ghi trang thai `state` (khai bao 2 bit cho 3 trang thai IDLE/CALC/DONE, Yosys ma hoa one-hot thanh 3 flip-flop) = 87 flip-flop.

## Buoc 3 - Chay flow

- Ten thu muc run: `runs/RUN_2026-12-19_08-09-10`
- Thoi gian chay (phut): ~1.2 phut (1 phut 10 giay cho 78 buoc OpenLane, tong 1 phut 20 giay tinh ca khoi tao container)
- Flow ket thuc voi dong nao: `INFO Flow complete.` (va `Misc.ReportManufacturability`: Antenna Passed, LVS Passed, DRC Passed)

## Buoc 4 - Tong hop va timing (CLOCK_PERIOD = 20 ns)

| Chi so | Gia tri |
|---|---|
| So cell (instance count) | 735 (trong do co 87 flip-flop `sky130_fd_sc_hd__dfxtp_1`, khop voi Buoc 1d; ngoai ra co 712 `fill_cell`) |
| Dien tich cell (um^2) | 5793.06 |
| Dien tich die (um^2) | 14202.6 |
| Setup worst slack (ns) | 13.2830 (tai goc `max_ss_100C_1v60`) |
| Hold worst slack (ns) | 0.1033 (tai goc `min_ff_n40C_1v95`) |
| So vi pham setup / hold | 0 / 0 |

Thu chu ky ngan (CLOCK_PERIOD = 3 ns):

| Chi so | Gia tri |
|---|---|
| Setup worst slack (ns) | -2.7164 |
| So vi pham setup | 256 (tong cac goc PVT; 84 vi pham tai goc xau nhat, 173 duong reg-to-reg) |
| Goc PVT xau nhat (setup) | `max_ss_100C_1v60` |

- Nhan xet so sanh voi 20 ns: So cell tang tu 735 len 840 va dien tich cell tang tu 5793.06 um^2 len 7100.56 um^2 (them `setup_buffer` = 27, `timing_repair_buffer` tang tu 120 len 222) do cong cu thay cell lon hon va chen them buffer de co dat timing (doi dien tich lay toc do), nhung duong dai nhat van khong kip chu ky 3 ns (`Checker.SetupViolations`).

- Tan so toi da uoc luong (MHz): ~148.88 MHz (chu ky nho nhat uoc luong = 20 - 13.2830 = 6.717 ns; 1000 / 6.717 ≈ 148.88 MHz)

## Buoc 5 - Layout

- Kich thuoc die (um x um): 113.935 um x 124.655 um (`DIEAREA ( 0 0 ) ( 113935 124655 )`), dien tich = 14202.57 um^2 (khop voi `die__area = 14202.6` trong `metrics.csv`).
- Mo ta ngan: cell dat o dau, duong nguon, cay clock: 72 chan I/O (`clk`, `rst`, `a`, `b`, `p`, ...) nam doc 4 bien die tren `met2`/`met3`/`met4`; 37 hang cell chuan (`ROW_0`..`ROW_36`) xep ngang dan xen chieu `N`/`FS` chua 87 flip-flop, logic to hop, 136 tap cell, decap va 712 fill cell; luoi nguon `VPWR`/`VGND` chay ngang theo tung hang cell tren `met1` va cac dai nguon chinh tren `met4`/`met3`; cay clock dung 9 `clock_buffer` va 7 `clock_inverter` phan nhanh toi 87 flip-flop; day tin hieu di chu yeu ngang tren `met1` (1551 doan ngang / 652 doc) va `met3`, doc tren `met2` (1111 doan doc / 93 ngang) va `met4`.

## Buoc 6 - DRC va LVS

- So loi DRC Magic: 0 (`magic__drc_error__count: 0`, router `route__drc_errors: 0`)
- So loi DRC KLayout: 0 (`klayout__drc_error__count: 0`)
- Dong ket luan cua Netgen LVS: `Circuits match uniquely.` (607 devices, 637 nets khop hoan toan giua layout va netlist)
- So vi pham antenna: 0 (`antenna__violating__nets: 0`, `antenna__violating__pins: 0`, `route__antenna_violation__count: 0`)
