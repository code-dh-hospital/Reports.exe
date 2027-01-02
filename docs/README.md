<div align="center">

# Nhật ký thay đổi</div>

<div align="center" style="font-size:xx-small">(✨: Tính năng, chức năng mới. 🐛: Chỉnh lỗi. ☑: Giải quyết công việc, issue) </div>

#

## [v.3.27.0102.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32701020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32701020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32701020-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Vị trí trên phần mềm (UI HIS):**
  - **`DHG.Hospital Reports`** → menu **BC tổng hợp → Báo cáo khám Ngoại trú → Mẫu C79a-HD** (và các form BHYT anh em: `Mẫu C79a-HD` nhóm, `Mẫu C80a-HD`, `Mẫu C80a-HD` nhóm, `Bệnh án ngoại trú`, `Bảng 2/3/4/5` QĐ 4210, `Mẫu 19/20/21` BHYT).
- **Tác động nghiệp vụ (`Item #419` · `TOLAPTRINH#320` · `PR #937`):**
  - Phát hành đồng bộ **`Reports.exe v.3.27.0102.0`** tích hợp **`DataHelper.dll v.1.27.0102.0`** và **`Statistics.HealthInsurance.dll v.1.27.0102.0`** (không sửa mã nguồn C# của `Reports`).
  - Khắc phục triệt để lỗi **timeout 20s → văng `System.NullReferenceException` và kẹt nhãn tab mặc định** khi lập **Mẫu C79a-HD** trên các CSDL cỡ vừa–lớn (như PKĐK Phương Nam `96148`, BV Quận 12 `79029`).
- **Yêu cầu triển khai & CSDL:**
  - **`Zero-DDL 100%`**, không chạy script SQL, **không cần chỉnh tham số hệ thống**.
  - Tương thích ngược **PostgreSQL `9.4+` đến `11.19`**.
- **Bảng phiên bản tương thích (đồng bộ 3 repo theo DAG):**

| Thứ tự DAG | Module | Phiên bản trước | Phiên bản mới |
| :---: | :--- | :---: | :---: |
| 1 | `DataHelper.dll` | `1.26.1229.0` | `1.27.0102.0` |
| 2 | `Statistics.HealthInsurance.dll` | `1.26.1229.0` | `1.27.0102.0` |
| 3 | **`Reports.exe`** | `3.26.1230.1` | **`3.27.0102.0`** |

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Reports v.3.27.0102.0 | `PR #937` (`23ee97214`)] Đóng gói phát hành đồng bộ **`Reports.exe v.3.27.0102.0`** tích hợp `DataHelper.dll v.1.27.0102.0` (37/37 `LEFT JOIN current.dmcls` → `LATERAL`, 13/13 `ExecuteDataTable` → timeout `90s`) và `Statistics.HealthInsurance.dll v.1.27.0102.0` (null-guard đồng bộ trên 14 form BHYT).
- 🐛: Khắc phục triệt để sự cố trên `Reports v.3.26.1229.1`: `Mẫu C79a-HD` bị timeout 20s gây `NullReferenceException` tại `FrmBCTongHop_NgoaiTru_Mau25aCT.filter()` ← `mcbLoc_ValueChanged()` ← `Load()` (kẹt nhãn tab mặc định). Sau vá: nạp trọn tháng 12/2026 trên `96148` (`15,355` hồ sơ) hoàn tất sạch trong `31.59s`, hiển thị đúng tab **`Mẫu C79a-HD`**, 0 timeout / 0 NRE.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/320
- 📗: Zero-DDL 100%, tương thích PostgreSQL `9.4+` đến `11.19`. Đối soát `EXPLAIN (ANALYZE, BUFFERS)` + `EXCEPT ALL` read-only trên 4 DB: `96148` (`2,731 ms`, `0/0`, `0.00 đ`), `96152` (`5,059 ms` warm, `0/0`, `0.00 đ`), `79029` (`843 ms`, `0/0`, `0.00 đ`), PG `9.4.26` (`0.82 ms`, `0 Seq Scan on dmcls`).
- 📕: MSBuild 15.0 Release `3/3` (`0` lỗi), Review độc lập **PASS (`0 P0 / 0 P1`)**, E2E WinForms (`dh-his-bridge v3.34.2`, `0% PII`, `HTTP 200`): `96148` nạp **31.59s** (`15,355` hồ sơ), `96152` nạp **37.68s** (`16,156` hồ sơ, đổi lọc `mcbLoc` 3 lần trong `422 ms`). *Ghi nhận pre-existing:* Janus `GridEX` re-group chậm khi giữ trọn 15,355 dòng bật Group lúc đổi `mcbLoc` (không phát sinh NRE/exception).

![96148 Mẫu C79a-HD E2E 0% PII](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-419/202701020347-921_capture_item419-pkpn2_1798861653223.png)

![96152 Mẫu C79a-HD E2E 0% PII](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-419/202701020349-923_capture_item419-pknp_1798861777349.png)

#

## [v.3.26.1230.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612301-NasDHSolutions.json)</sup></sup></sub>
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (TOLAPTRINH#313 · Item #386 · PA 1 · PR #912)

- **Vị trí trên phần mềm (UI HIS):** `DHG.Hospital Reports` → menu **Ngoại trú → Lượt đăng ký** (cùng `HospitalRegister.exe` & `Prescription.exe` → **Báo cáo thống kê → Lượt đăng ký ban đầu** / `FrmLuotDangKy`).
- **Mục đích đóng gói:** Phát hành đồng bộ **`Reports.exe v.3.26.1230.1`** tích hợp **`HosReg.Code.dll v.3.26.1230.2`** & **`Statistics.dll v.1.26.1230.0`** liên kết trực tiếp phiếu yêu cầu `TOLAPTRINH#313` (không sửa mã nguồn C# của `Reports`).
- **Hành vi trước / sau trên màn hình `FrmLuotDangKy`:**
  - **Trước:** `ColumnSet0` (`Thông tin bệnh nhân`) gom cả `12` cột (`1.134 px`) với `FrozenColumns = 1`, khiến màn hình `1024×768` bị kín chỗ tới `Cmnd` — không cuộn ngang xem được `Quét CCCD`, `Đã khám`, `In 01/BV`, `KIOS`, `Thu phí`, `Miễn phí`, `Bhyt`, `Trẻ em`, `KSK`, `0-5..>=90`, `Ngày điều trị`, `Ngày hết thuốc`.
  - **Sau:** `ColumnSet0` giảm xuống đúng `3` cột đầu cố định bên trái (`Mã BN | ID | Họ tên` = `313 px`, giữ `"Tổng cộng:"` ghim trái), `ColumnSet1` mới (`Thông tin chi tiết` = `9` cột / `821 px`) cuộn ngang đầy đủ; `ColumnSet1..15` dịch sang `ColumnSet2..16`.
  - **Lưu ý khi xuất Excel dòng tổng theo group:** Header nhóm mới hiển thị `[Thông tin chi tiết] Quét CCCD / Đã khám / KIOS` (và `[Thông tin bệnh nhân] Họ tên`).
- **Phạm vi ảnh hưởng:** Mọi cơ sở y tế sử dụng báo cáo **Lượt đăng ký ban đầu** qua `Reports.exe`, `HospitalRegister.exe`, hoặc `Prescription.exe` (đặc biệt trên màn hình `1024×768` / `1366×768`).
- **Yêu cầu CSDL:** **Zero-DDL 100%** (tương thích PostgreSQL `9.4+`, không chạy script SQL).
- **Bộ phiên bản tương thích (đồng bộ 3 EXE + 2 DLL):**
  | Module | Phiên bản trước | Phiên bản mới |
  | :--- | :---: | :---: |
  | `HosReg.Code.dll` *(đã phát hành)* | `3.26.1230.1` | `3.26.1230.2` |
  | `Statistics.dll` *(đã phát hành)* | `1.26.1224.0` | `1.26.1230.0` |
  | **`Reports.exe`** | `3.26.1230.0` | **`3.26.1230.1`** |
  | `HospitalRegister.exe` (`Register`) | `3.26.1230.1` | `3.26.1230.2` |
  | `Prescription.exe` (`Prescription`) | `3.26.1230.9` | `3.26.1230.10` |

---

### Phần 2 — Chi tiết thay đổi

- ✨: `[Reports | TOLAPTRINH#313 · Item #386 · PA 1 · PR #912]` Phát hành đồng bộ **`Reports.exe v.3.26.1230.1`** tích hợp `HosReg.Code.dll v.3.26.1230.2` & `Statistics.dll v.1.26.1230.0` cho phiếu `TOLAPTRINH#313` (không sửa mã nguồn C# của `Reports`).
- 🐛: Kế thừa bản vá `HosReg.Code/Reports/FrmLuotDangKy.resx`: tách `ColumnSet0` (`12` cột / `1.134 px`) thành `ColumnSet0` (`3` cột cố định / `313 px`) + `ColumnSet1` (`Thông tin chi tiết`, `9` cột / `821 px`), dịch `ColumnSet1..15` → `ColumnSet2..16`, gỡ 2 entry đè ẩn cũ (`10:tuoi`, `9:mathe`), giữ nguyên `FrozenColumns = 1`, `CellLayoutMode = UseColumnSets`, và `ColumnSets["bntaikham"]`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/313
- 📗: Zero-DDL 100%, tương thích ngược PostgreSQL `9.4+`.
- 📕: Kiểm chứng E2E Trước vs Sau trên `Reports.exe` (`dh-his-bridge v3.31.7`, DB `tra_dongtay_dia_mathinh_03122025`, ngày `03/12/2025`, `403` dòng / `10` khoa/phòng, hồi quy `chkNhom`, `FilterRow`, checkbox lọc, Export Excel `.xls`/`.xlsx`, in Crystal Report `rptLuotDangKy`, `0% PII`, **4/4 ảnh S3 `HTTP 200`**):
  - ![Trước vs Sau (1024×768 cuộn ngang phải)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item-386/202612301154-1214_item386_01_before_vs_after_1024.png)
  - ![Sau (1366×768 đầu bảng & cuối bảng)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/item-386/202612301154-1215_item386_02_after_1366_start_vs_end.png)
  - ![Hồi quy chkNhom & FilterRow](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item-386/202612301154-1216_item386_03_regression_nhom_filterrow.png)
  - ![Export Excel (dòng tổng theo group) & In rptLuotDangKy](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item-386/202612301154-1217_item386_04_excel_group_totals_and_report.png)

## [v.3.26.1230.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612300-NasDHSolutions.json)</sup></sup></sub>
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (Item #386 · PA 1 · PR #912)

- **Vị trí trên phần mềm (UI HIS):** `DHG.Hospital Reports` → menu **Ngoại trú → Lượt đăng ký** (tab **Lượt đăng ký ban đầu** / `FrmLuotDangKy`).
- **Mục đích đóng gói:** Phát hành **`Reports.exe v.3.26.1230.0`** tích hợp **`HosReg.Code.dll v.3.26.1230.2`** và **`Statistics.dll v.1.26.1230.0`** (không sửa mã nguồn C# của `Reports`).
- **Hành vi trước / sau trên màn hình `FrmLuotDangKy`:**
  - **Trước:** `ColumnSet0` (`Thông tin bệnh nhân`) gom cả `12` cột (`1.134 px`) với `FrozenColumns = 1`, khiến màn hình `1024×768` bị kín chỗ tới `Cmnd` — không cuộn ngang xem được `KIOS`, `Thu phí`, `Miễn phí`, `Bhyt`, `Trẻ em`, `KSK`, `0-5..>=90`, `Ngày điều trị`, `Ngày hết thuốc`.
  - **Sau:** `ColumnSet0` giảm xuống đúng `3` cột đầu cố định bên trái (`Mã BN | ID | Họ tên` = `313 px`, giữ `"Tổng cộng:"` ghim trái), `ColumnSet1` mới (`Thông tin chi tiết` = `9` cột / `821 px`) cho phép cuộn ngang xem đầy đủ toàn bộ các nhóm cột phía sau.
- **Phạm vi ảnh hưởng:** Mọi cơ sở y tế sử dụng `Reports.exe` (đặc biệt trên màn hình `1024×768` và `1366×768`).
- **Yêu cầu CSDL:** **Zero-DDL 100%** (tương thích PostgreSQL `9.4+`).
- **Bộ phiên bản tương thích (DAG B4 — tối thiểu đúng phân hệ `Reports`):**
  | Thứ tự DAG | Module | Phiên bản trước | Phiên bản mới |
  | :---: | :--- | :---: | :---: |
  | 1 | `HosReg.Code.dll` | `3.26.1230.1` | `3.26.1230.2` |
  | 2 | `Statistics.dll` | `1.26.1224.0` | `1.26.1230.0` |
  | 3 | `Reports.exe` | `3.26.1229.1` | `3.26.1230.0` |

---

### Phần 2 — Chi tiết thay đổi

- ✨: `[Reports | Item #386 · PA 1 · PR #912]` Đóng gói phát hành **`Reports.exe v.3.26.1230.0`** tích hợp **`HosReg.Code.dll v.3.26.1230.2`** & **`Statistics.dll v.1.26.1230.0`** (không sửa mã nguồn C# của `Reports`).
- 🐛: Kế thừa bản vá `HosReg.Code/Reports/FrmLuotDangKy.resx`: tách `ColumnSet0` (`12` cột / `1.134 px`) thành `ColumnSet0` (`3` cột cố định / `313 px`) + `ColumnSet1` (`Thông tin chi tiết`, `9` cột / `821 px`), dịch `ColumnSet1..15` → `ColumnSet2..16`, gỡ 2 entry đè ẩn cũ (`10:tuoi`, `9:mathe`), giữ nguyên `FrozenColumns = 1`, `CellLayoutMode = UseColumnSets`, và `ColumnSets["bntaikham"]`.
- 📗: Zero-DDL 100%, tương thích ngược PostgreSQL `9.4+`.
- 📕: Đã kiểm chứng E2E Trước vs Sau trên `Reports.exe` (`dh-his-bridge v3.31.7`, DB `tra_dongtay_dia_mathinh_03122025`, ngày `03/12/2025`, `403` dòng / `10` khoa/phòng, hồi quy `chkNhom`, `FilterRow`, checkbox lọc, Export Excel `.xls`/`.xlsx`, in Crystal Report `rptLuotDangKy`, `0% PII`, **4/4 ảnh S3 `HTTP 200`**):
  - ![Trước vs Sau (1024×768 cuộn ngang phải)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item-386/202612301154-1214_item386_01_before_vs_after_1024.png)
  - ![Sau (1366×768 đầu bảng & cuối bảng)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/item-386/202612301154-1215_item386_02_after_1366_start_vs_end.png)
  - ![Hồi quy chkNhom & FilterRow](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item-386/202612301154-1216_item386_03_regression_nhom_filterrow.png)
  - ![Export Excel (dòng tổng theo group) & In rptLuotDangKy](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item-386/202612301154-1217_item386_04_excel_group_totals_and_report.png)

## [v.3.26.1229.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612291-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612291-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612291-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (TOLAPTRINH#298 · PR #878)

- **Vị trí trên phần mềm (UI HIS):** `Reports` → **Xuất dữ liệu QĐ 3176 (`FrmQD3176`)** & **Xuất dữ liệu QĐ 4750 (`FrmQD130`)**.
- **Mục đích:** Đóng gói phát hành **`Reports.exe v.3.26.1229.1`** tích hợp **`OTH.Adapter.dll v.1.26.1229.2`** (`Item #344` / `e10374` — PKĐK Phương Nam `96148` & toàn hệ thống). Không sửa mã nguồn C# của EXE này.
- **Yêu cầu CSDL & hiệu năng:** **Zero-DDL 100%** (tương thích **PostgreSQL `9.4+`**). Ghi chú riêng (chưa chạy DDL): `current.qtdieutri` hiện thiếu index `(mabn, maba, makb)`.
- **Bộ phiên bản tương thích (DAG B4 — `TOLAPTRINH#298` · `PR #878`):**
  | Thứ tự DAG | Module | Phiên bản trước | Phiên bản mới |
  | :---: | :--- | :---: | :---: |
  | 1 | `OTH.Adapter.dll` | `1.26.1229.1` | `1.26.1229.2` |
  | 2 | `HospitalAdmin.exe` | `3.26.1228.4` | `3.26.1229.0` |
  | 3 | `Reports.exe` | `3.26.1229.0` | `3.26.1229.1` |
  | 4 | `HospitalPrinter.exe` (`Printer`) | `3.26.1229.1` | `3.26.1229.2` |

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Reports | `TOLAPTRINH#298` · `PR #878`] Phát hành `Reports.exe v.3.26.1229.1` tích hợp `OTH.Adapter.dll v.1.26.1229.2` (vá 5 lỗi `bant=1` / `NGOAI_TRU`: `XML01.LY_DO_VV`, `XML05`, `XML01.MA_DOITUONG_KCB` lần in đầu, `BKChiPhiKCB`, `XML01.MA_LOAI_KCB` QĐ 1804). Không sửa mã nguồn C# của EXE này.
- 🐛: Khắc phục mất lý do vào viện phòng khám thường (`P24`) khi khám ghép phòng BANT ngày (`P18`), lỗi nối `",;"`, lặp đôi dòng `XML05` (`P18` `10:52` & `10:56`), sót ICD cấp chuyên môn 1 lần in đầu, lẫn dòng `xoa=1` ở `01/KBCB`, và nguy cơ ép nhầm `05`/`08` cho BN có BANT đợt (`bant=0`) xuất riêng hồ sơ ngoại trú.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/298
- 📗: Zero-DDL 100%, tương thích PostgreSQL `9.4+`. `EXPLAIN (ANALYZE, BUFFERS)` trên `tmp_repro_pkpn_lydovv_2912`: `sQtdieutri` `0.194 ms` (0 thêm round-trip), `GetQtdieutriBANTMetaRows` `0.042 ms`, `GetdtChandoan_xoa0` `0.067 ms`, `HasICD_capchuyenmon1` `0.141 ms`.
- 📕: Unit probe `ProbeItem344.exe` **`17/17 PASS, 0 FAIL`**, review độc lập **`0 P0 / 0 P1`**, E2E WinForms MCP Trước vs Sau (`dh-his-bridge v3.31.4`, `makb=2612022635`, `maba=N2026008710`, `0% PII`, **5/5 ảnh S3 `HTTP 200`**):
  - **Side-by-side `FrmQD3176` Bảng 5 (`XML05` 3 → 2 dòng):** ![Side-by-side Bang 5](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612290352-1168_composed_horizontal_1798516358188.png)
  - **`FrmQD3176` Bảng 5 BEFORE (3 dòng):** ![Bang 5 BEFORE](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612290352-1166_capture_e2e-rpt-before_1798516324445.png)
  - **`FrmQD3176` Bảng 5 AFTER (2 dòng):** ![Bang 5 AFTER](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612290352-1167_capture_e2e-rpt-after_1798516324615.png)
  - **`FrmQD3176` Bảng 1 BEFORE:** ![Bang 1 BEFORE](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612290352-1164_capture_e2e-rpt-before_1798516314057.png)
  - **`FrmQD3176` Bảng 1 AFTER:** ![Bang 1 AFTER](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612290352-1165_capture_e2e-rpt-after_1798516315956.png)

## [v.3.26.1229.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612290-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Màn hình UI thực tế của HIS:**
  - `DHG.Hospital Reports` → **`BC Quí - năm → Báo cáo khám Ngoại trú → Mẫu 20/BHYT`** / **`Mẫu 21/BHYT`** (gồm Thu phí, Chi tiết).
  - `DHG.Hospital Reports` → **`BC Quí - năm → Báo cáo điều trị Ngoại trú / điều trị Nội trú → Mẫu 19/20/21/BHYT`**, **`Báo cáo Quân nhân`**, **`Thống kê các dịch vụ kỹ thuật thanh BHYT`**.
- **Yêu cầu CSDL & hiệu năng:** **100% Zero-DDL** (tương thích hoàn toàn **PostgreSQL `9.4+` đến `11.19`**). Đóng gói phát hành đồng bộ bộ DLL/EXE cho **`Item #282` (`LOI#1153` · `PR #865`)**.
- **Bộ phiên bản DLL/EXE phát hành đồng bộ (`Item #282` · `LOI#1153` · `PR #865`):**

| Thứ tự DAG | Module | Phiên bản trước | Phiên bản mới |
|---|---|---|---|
| 1 | `DataHelper.dll` | `1.26.1228.0` | `1.26.1229.0` |
| 2 | `Statistics.HealthInsurance.dll` | `1.26.1228.0` | `1.26.1229.0` |
| 3 | `Reports.exe` | `3.26.1228.0` | `3.26.1229.0` |

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Reports.exe v.3.26.1229.0 | `PR #865` (`8e513b6a14`)] Đóng gói phát hành đồng bộ bộ thư viện DAG tối ưu `Item #282` / `LOI#1153` (`DataHelper.dll v.1.26.1229.0`, `Statistics.HealthInsurance.dll v.1.26.1229.0`): dọn sạch **20/20** hàm lọc kỳ `WHERE namkt||thangkt` / `namrv||thangrv` trong `MauBHYTAdapter.cs` sang `BuildYearMonthFilter` SARGable (siết `[P2]` `NumberStyles.None`, `CultureInfo.InvariantCulture`, `count < 0 → "1 = 0"`, escape fallback), đổi `13` dòng `::date` sang range nửa mở SARGable; giữ nguyên `212/212` dòng `SELECT CASE WHEN ... '201705'` và 100% chữ ký public.
- 🐛: Khắc phục triệt để `ERROR 57014 statement timeout` trên các báo cáo BHYT Quí / Nội trú / Ngoại trú / BANT / Quân nhân / DVKT (`chidinhcls` `60s TO → 7.77s–30.0s`, `TP21` `60s TO → 2.65s–4.14s`, `psdangky` `21.75s → 70.6ms`, `bnnoitru` `1.70s → 18.8ms`, `DVKT` `27.8s → 1.66s`, `CT20NgT` `5.55s → 476ms`, `NT21` `4.24s → 345ms`).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1153
- 📗: Zero-DDL 100%, tương thích PostgreSQL `9.4+` đến `11.19`. Đối soát SQL READ-ONLY + `EXPLAIN (ANALYZE, BUFFERS)` trên **8/8 DB** (2× PG `9.4.26` + 6× PG `11.19` gồm `pkpn_26122026_full` `96148`, `pknp_26122026_full` `96152`, `tuan_dbgovap_full` cross-year `202512..202602`, `an_dalieu_f_04112026`, `an_dktp_0506_06102026`, `an_medic_md_f_01122026`): chênh lệch đúng **`0.00 đ`**, `EXCEPT ALL = 0`.
- 📕: Đã build Release sạch (`0` lỗi), unit probe `BuildYearMonthFilter` (`20 PASS / 0 FAIL`), review độc lập (`0 P0 / 0 P1 / 2 P2`), đủ **3/3 ảnh E2E MCP Trước vs Sau (`0% PII`, `HTTP 200`, bucket `ohau27.08`)**:
  - ![PKĐK Phương Nam (96148) — Mẫu 20 Q4/2026 Trước vs Sau (295 dòng, 5,801,109,429.94 đ, diff 0.00 đ)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612281312-940_item282_pkpn_mau20q4_before_after.png)
  - ![PKĐK Nam Phương (96152) — Mẫu 20 Q4/2026 Trước vs Sau (214 dòng, 7,151,640,559.30 đ, diff 0.00 đ)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612281314-943_item282_pknp_mau20q4_before_after.png)
  - ![BV ĐKTP (92004) — Nội trú Mẫu 21 Q2/2026 Trước vs Sau (743 dòng, 6,074→5,001 ms, diff 0.00 đ)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612281316-946_item282_dktp_noitru21q2_before_after.png)

#

## [v.3.26.1227.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612270-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Màn hình UI thực tế của HIS:** `DHG.Hospital Reports` → **`BC tổng hợp`** → **`FrmQD130`** (*"Xuất dữ liệu theo Quyết định 130/QĐ-BYT, ngày 18/01/2023 - Bổ sung theo Quyết định 4750/QĐ-BYT ngày 29/12/2023"*).
- **Thao tác:** Chọn `Loại BC` (**`BC Tháng`** bỏ/tick **`Cả tháng`**, **`BC Quí`**, **`BC Năm`**, **`Tùy chọn`**) → bấm nút **`Xem`** (chạy `Bảng 1 → Bảng 15`).
- **Mục đích & kết quả:** Đóng gói phát hành **`Reports.exe v.3.26.1227.0`** đồng bộ **`DataHelper.dll v.1.26.1227.0`**, giảm mạnh thời gian chạy & chống lỗi **`57014 statement timeout`** (đặc biệt **`Bảng 3`** `GetBang3`: **`BC Năm`** giảm **`47.1s → 21.6s`**, **`BC Quí`** **`11.0s → 5.2s`**, **`10 tháng`** **`27.0s → 19.0s`**, `0` temp final sort; `pknp`/`pkpn` **`0` hit** `dmtoathuoc`), nâng `CommandTimeout` hợp lý (**`60s` / `120s`**).
- **Mặc định & CSDL:** **`Zero-DDL` trong code nghiệp vụ** (không cần bật/tắt tham số mới). Kèm **Script SQL Admin rời (`PG 9.4+`, `CONCURRENTLY`, chạy ngoài giờ):** [sql-item-291-xml130-indexes-pg94.sql](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BAOCAO/sql-item-291-xml130-indexes-pg94.sql).
- **Lưu ý đối chiếu `10 tháng` / cả năm:** Cảnh báo giới hạn RAM **`32-bit`** — khi nạp đồng thời toàn bộ 15 bảng của cả năm trên `an_omon_full_07122026`, tiến trình 64-bit đạt **`~7.6 GB` WS** (máy trạm 32-bit dễ gặp `OutOfMemoryException`). Khuyến nghị đối chiếu theo từng tháng trên CSDL lớn.
- **Tài liệu & tương thích:** Xem thêm [Wiki hướng dẫn](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki). Cần cập nhật đồng bộ **`Reports.exe v.3.26.1227.0`** & **`DataHelper.dll v.1.26.1227.0`**.

---

### Phần 2 — Chi tiết thay đổi

- 🐛: Đóng gói phát hành `Reports.exe` đồng bộ **`DataHelper.dll v.1.26.1227.0`** (PR #829, Item #291 — không thay đổi mã nguồn C# của `Reports.exe`): tối ưu `Xml130Adapter.GetBang1..15` (`UNION ALL`, `b1 INNER JOIN b3`, `NOT EXISTS`, `LATERAL LIMIT 1` cho `chidinhcls`/`psdangky`/`bnnoitru`, guard `COALESCE(b3.mahh, '') <> ''`, cache kiểm tra cột QĐ 3556 thay `information_schema.columns`, nâng `CommandTimeout` `60s`/`120s`). Parity `100%` trên `GetBang1..15`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/278
- 📗: Zero-DDL 100% trong code C# runtime (tương thích PostgreSQL `9.4+` đến `11+`). Script SQL Admin rời chạy ngoài giờ (test rollback sạch + idempotency trên 4 DB gồm PG `9.4.26`): [sql-item-291-xml130-indexes-pg94.sql](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BAOCAO/sql-item-291-xml130-indexes-pg94.sql).
- 📕: E2E WinForms thật (`DHG.Hospital Reports` → `FrmQD130`, `0% PII`, `3/3` ảnh S3 `HTTP 200`, `Bridge v3.31.2 · Skill: Synced`):
  ![BC Tháng 11/2026 — an_omon_full_07122026 (23,818 dòng)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item-291-xml130/202612270237-376_capture_agent-frmreports-i7xa_1798338935700.png)
  ![BC Quí Q4/2026 — an_omon_full_07122026 (54,578 dòng)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item-291-xml130/202612270238-377_capture_agent-frmreports-i7xa_1798339092372.png)
  ![BC năm 2026 — pknp_26122026_full (3 dòng, dmtoathuoc 3,003 dòng)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item-291-xml130/202612270241-378_capture_agent-frmreports-qwwh_1798339269044.png)

## [v.3.26.1226.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612262-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612262-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612262-NasDHSolutions.json)</sup></sup></sub>
- ✨: `[DH.PublicCLS | DH.ThongTinKSK]` Đóng gói phát hành `Reports.exe` đồng bộ cấp số tự động `MA_YTE` (CT03) & `SO_SERI` (CT07) ngay khi bấm `Xem` trên `FrmCV3220` (`iCV3220`) khi bật `cv3220.sotudong = '1'`.
- 🐛: Khắc phục lỗi KT1 `#69590`: bấm `Xem` trên `FrmCV3220` chưa hiển thị số `5+2+5` mới.
- ☑: [YEUCAU#1137](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1137#issuecomment-69590 (hdhiswork/YEUCAU#1137)) | [Phân tích #755](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/755)
- 📗: Zero-DDL 100% (PG `9.4+`, `11.5`, `11.19`).
- 📕: E2E `FrmCV3220` đủ 5 kịch bản (0% PII):
  ![KB1 CT03 cấp số ngay khi bấm Xem](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1137/debug-image-reports-frmcv3220-ct03-cap-so-khi-xem.png)
  ![KB1 CT07 cấp số ngay khi bấm Xem](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1137/debug-image-reports-frmcv3220-ct07-cap-so-khi-xem.png)
  ![KB2 CT07 Đã gửi bất biến](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1137/debug-image-reports-frmcv3220-ct07-da-gui-bat-bien.png)
  ![KB3 PDF FrmXuatVien khớp số từ FrmCV3220](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1137/debug-image-treatment-frmxuatvien-pdf-mayte-khop-cv3220.png)
  ![KB4 Đối chiếu bật/tắt cờ cv3220.sotudong](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1137/debug-image-reports-frmcv3220-kb4-tat-bat-co.png)
  ![KB5 Schema Guard PG 11.5](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1137/debug-image-reports-frmcv3220-kb5-schema-guard.png)

## [v.3.26.1226.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612261-NasDHSolutions.json)</sup></sup></sub>
- ✨: `[Reports | DataHelper]` Đóng gói phát hành `Reports.exe` đồng bộ `DataHelper.dll v.1.26.1226.1` (`b11ce96` / `dhlibraries b4ac325`, Item #271 / PR #822, tiếp nối PR #820): tối ưu SARGable trong `MauBHYTAdapter.cs` (`BuildYearMonthFilter`, thay lọc `::date` không SARGable cho `Mau21/ChiTiet21/19/20` và `*_Qui`, bổ sung `AND ls.giabh <> 0` và bỏ join/aggregate/sort thừa ở `Mau21NgoaiTru` / `Mau21NgoaiTru_Qui`). Không thay đổi mã nguồn C# của `Reports.exe`.
- 🐛: Khắc phục triệt để timeout `ERROR: 57014` trên **Mẫu 21/BHYT ngoại trú** (1 ngày / 1 tháng / 1 quý) với đối soát **`0` dòng / `0.00 đ`** trên 4 DB lớn: `96152` Nam Phương (1d `TIMEOUT 20,015ms` → `613.17ms`; 1m `2,837.61ms`), `96148` Phương Nam (1m `TIMEOUT 20,026.36ms` → `2,201.43ms`), `79035` Gò Vấp (T03 `TIMEOUT 20,009.36ms` → `4,859.87ms`; Q1 3 tháng `12,194.57ms`), `92007` Ô Môn (T11 `5,909.13ms` → `2,137.87ms`). Hồi quy `Mẫu 20` & `Mẫu 25aTH` đều PASS.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1153
- 📗: Zero-DDL 100%, tương thích PostgreSQL `9.4+` đến `11+`. Tài liệu đầy đủ: [Mo-ta-loi-1153-reports-toi-uu-timeout.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BAOCAO/Mo-ta-loi-1153-reports-toi-uu-timeout.md)
- 📕: E2E WinForms thật (PR #822, 0% PII, 6/6 ảnh S3 HTTP 200):
  ![96152 Nam Phương — Mẫu 21-NT 1 ngày (23/12/2026) Trước vs Sau](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1153/202612261012-710_composed_horizontal_1798279948173.png)
  ![96148 Phương Nam — Mẫu 21-NT T12/2026 (01–23/12) Trước vs Sau](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1153/202612261012-711_composed_horizontal_1798279950729.png)
  ![79035 Gò Vấp (59.4 GB) — Mẫu 21-NT T03/2026 Trước vs Sau](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1153/202612261012-712_composed_horizontal_1798279952144.png)
  ![96152 Nam Phương — Mẫu 21-NT 1 tháng (01–25/12/2026) Sau](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1153/202612261012-703_capture_after-96152_1798279172605.png)
  ![92007 Ô Môn (46.9 GB) — Mẫu 21-NT T11/2026 Sau](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1153/202612261012-708_capture_after-omon_1798279515134.png)
  ![79035 Gò Vấp (59.4 GB) — Mẫu 21-NT Q1/2026 (3 tháng, 110,151 lượt) Sau](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1153/202612261012-709_capture_after-govap_1798279576159.png)

## [v.3.26.1226.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612260-NasDHSolutions.json)</sup></sup></sub>
- ✨: `[Reports | DataHelper | Statistics.HealthInsurance]` Đóng gói phát hành `Reports.exe` đồng bộ `DataHelper.dll v.1.26.1226.0` (`85ad796` / `dhlibraries eb0a30a`: `Bang2` `bnnoitru` `LATERAL`, `Bang3` `dmcls` `LATERAL` + pushdown `ROUND(...)>0`, `Mau25a_TH` `O(N)`, typo `dtXML3`, xóa biến chết `stNgayXN`) và `Statistics.HealthInsurance.dll v.1.26.1226.0` (`0c4c3ea` / `dhlibraries 8abce63`: null-guard `FrmBCTongHop_NgoaiTru_Mau25aCT.getLocDL()`).
- 🐛: Khắc phục triệt để timeout `ERROR: 57014` trên Mẫu 25aTH và lỗi `NullReferenceException` trên Mẫu C79a-HD (`96152` `14,824` lượt / `6,277,803,183.94 đ`; `96148` `13,698` lượt / `5,522,266,862.24 đ`, `60.3s`; Ô Môn `26/11/2026` `7.27s`, C79a-HD `6.92s`, Mẫu 21 `12.62s`, lệch `0.00 đ`). Không thay đổi mã nguồn C# của `Reports.exe`.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1153
- 📗: Zero-DDL 100%, tương thích PostgreSQL `9.4+` đến `11+`. Tài liệu đầy đủ: [Mo-ta-loi-1153-reports-toi-uu-timeout.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BAOCAO/Mo-ta-loi-1153-reports-toi-uu-timeout.md)
- 📕: E2E WinForms thật (PR #820, 0% PII, 6/6 ảnh S3 HTTP 200):
  ![96152 — Mẫu 25aTH Trước vs Sau (01/12–25/12/2026)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1153/202612260502-699_loi1153-compare-96152-mau25ath.png)
  ![96148 — Mẫu 25aTH Trước vs Sau (01/12–23/12/2026)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1153/202612260502-700_loi1153-compare-96148-mau25ath.png)
  ![96152 — Mẫu C79a-HD (23/12/2026, đã che PII)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1153/202612260502-698_after-96152-c79ahd-20261223.png)
  ![96148 — Mẫu C79a-HD (23/12/2026, đã che PII)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1153/202612260502-696_after-96148-c79ahd-20261223.png)
  ![Ô Môn — Hồi quy Mẫu C79a-HD (26/11/2026, đã che PII)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1153/202612260502-694_after-omon-c79ahd-20261126.png)
  ![Ô Môn — Hồi quy Mẫu 21/BHYT (26/11/2026)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1153/202612260502-697_after-omon-mau21-20261126.png)

## [v.3.26.1225.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612250-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói bản phát hành `Reports.exe` đồng bộ `OTH.Adapter.v.1.26.1225.1` (commit `8cdfacd9eb00649861ea884512352aa62494813e`, `dhlibraries` `c086b91a08865c10a071db6d5baa3d2b5d65b4e4`): sửa `AGiamDinh.loadData` (PA A) rebuild `MA_BENHKHAC`/`TEN_BENH` cho `NGOAI_TRU` từ lượt khám hiện tại (`Khambenhs` → `CHI_TIET_THUOC` → `CHI_TIET_DVKT`), giữ nguyên chẩn đoán chính theo `MA_BENH`, bảo toàn guard `KQCDOAN_LAO` và hành vi `BA_NOI_TRU` / `BA_NGOAI_TRU`.
- 🐛: Khắc phục lỗi nối dồn chẩn đoán cũ vào `current.psdangky.kqcdoan` / `maicdp` khi đồng bộ XML 130 (ca PKĐK Nam Phương `96152`, `makb=2612016152`, ngày `21/12/2026`). Không thay đổi mã nguồn C# của `Reports.exe`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/269
- 📗: Zero-DDL, tương thích PG 9.4+ (không thay đổi cấu trúc CSDL).
- 📕: E2E MCP (`dh-his-bridge` v3.31.0 trên DB tạm clone `tmp_repro_269_e2e`, `0% PII`, `HTTP 200`): ![Trước sửa FrmCheck4210_130](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-269/202612251136-621_debug-image-tolaptrinh269-frmcheck4210-before.png) ![Sau sửa FrmCheck4210_130](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-269/202612251136-622_debug-image-tolaptrinh269-frmcheck4210-after.png) ![So sánh Trước/Sau TOLAPTRINH#269](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-269/202612251136-623_debug-image-tolaptrinh269-before-after-compare.png)

## [v.3.26.1224.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612241-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.ThongTinKSK — PA 2 Zero-DDL] Bổ sung chốt chặn gửi Giấy khám sức khỏe lái xe Đề án 06 chưa ký / thiếu số giấy / thiếu thẻ `<Signature>` (chặn cả lô 0 HTTP POST, bảo toàn đơn vị `cks.donvi_api_ksk = "0"`), khóa chống double-click khi gửi (`_isSending` + `cbButton.Enabled`), hiển thị đầy đủ `UUID` tiếp nhận trên `XMsgBox` và tự động ghi nhật ký đối soát `current.nhatky` (`GhiNhatKy`, 0 PII/0 secret).
- 🐛: [DH.ThongTinKSK] Khắc phục lỗi gửi hồ sơ chưa ký ra cổng Đề án 06, dọn `ngaykhamlai` rác (`0001-02-01`/`10/06/2008`) về `NULL` khi `KETLUAN != "A0-3"` (giữ nguyên thẻ `<NGAYTHANGNAMCAPCMD>`), tối ưu `UpdateTrangThai`/`UpdateGuiLai` sang `WHERE makb = :makb` và loại bỏ kéo lặp `sk.*` (`signdata` x2) trong `GetThongTinKSK`/`GetThongTinKSKDaGui`.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1161
- 📗: Zero-DDL 100% (không thay đổi cấu trúc CSDL).
- 📕: Trên `Reports.exe` vào **Tiện ích → Gửi dữ liệu Đề án 06 → Giấy khám sức khỏe lái xe**, kiểm tra **Chỉnh → Lưu**, **Ký XML** và **Gửi**. Ảnh đối chiếu E2E (0% PII):
  - ![LOI#1161 Trước vs Sau (D1/D2/D3/D4a)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1161/202612241129-914_loi1161_before_vs_after_main.png)
  - ![LOI#1161 Ca biên & Hồi quy (2B-2 / 3A / 3B)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1161/202612241129-915_loi1161_edge_cases_3a_3b.png)

## [v.3.26.1224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612240-NasDHSolutions.json)</sup></sup></sub>
﻿- 🐛: Đồng bộ phát hành OTH.Adapter.v.1.26.1224.2 (R3 P1-1 & P1-2 — AGiamDinh.4750.XML01.MA_DOITUONG_KCB.cs): thay CmdPgSQL.DbOid (live SQL pg_database) bằng KqClsToaThuocHelper.BuildDbScopeKey(CmdPgSQL.conn) (0 SQL round-trip, null-safe); bổ sung TTL 60s, giới hạn 256 entries và không cache giá trị rỗng "" cho _dmDoiTuongBhytFallbackCache; khóa chặt Guard Nhóm 0 (string.IsNullOrEmpty(bhyt) || bhyt == "0" trả "9" kể cả khi isTheTam == true).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1143
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md
- 📕: Đối soát Unit (0 SQL pg_database, biên isTheTam) & E2E trên 192.168.50.79:5433 / db_vienydhdt_122026 thấy trực tiếp cột MA_DOITUONG_KCB (0% PII):
  - ![R3 XML01 Case 2, 3, 4, 5c](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612240137-545_debug-image-r3-xml01-vienydhdt-case2-3-4-5c-1143.png)
  - ![R3 XML01 Case 5a Không BHYT -> 9](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612240138-543_capture_qa-adm-r3_1798076196552.png)

## [v.3.26.1223.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612232-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612232-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612232-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.PublicCLS, DH.ThongTinKSK, Treatment, HosReg.Code] Triển khai PA 3 cấp số tự động MA_YTE (CT03) và SO_SERI (CT07) chuẩn 5+2+5 trên FrmCV3220 (iCV3220), thống nhất UI ↔ PDF ↔ XML và kiểm chứng E2E 0% PII.
- 🐛: Khắc phục lỗi cổng BHXH báo trùng số seri / mã y tế khi bệnh nhân khám/điều trị nhiều lần.
- ☑: [YEUCAU#1137](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1137) | [Phân tích #755](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/755)
- 📗: Bổ sung current.cv3220_so_counter, current.cv3220_so_cap (UpdateStruc PG 9.4+) và tham số cv3220.sotudong = '0'.
- 📕: Thực hiện theo mô tả [Cấp số tự động MA_YTE (CT03) và SO_SERI (CT07) CV3220](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-yeucau-1137-cv3220-so-seri-ma-yte-tu-dong.md) ([Local Relative](../../Mo-ta-he-thong/BHXH/Mo-ta-yeucau-1137-cv3220-so-seri-ma-yte-tu-dong.md))
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1137/debug-image-reports-frmcv3220-ct03-tat-bat-co.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1137/debug-image-reports-frmcv3220-ct07-tat-bat-co.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1137/debug-image-treatment-frmxuatvien-pdf-mayte.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1137/debug-image-updatestruc-frmappdrivefile-cap-nhat-cau-truc.png)
- ✨: `[Reports | DataHelper | HosReg.DataAccess | HosReg.Code | Statistics.HealthInsurance]` Tổng hợp PA B tối ưu hiệu năng SQL (SARGable, `LATERAL`, `BuildYearMonthFilter`, `WindowAgg`) & C# O(N) (bỏ `DataTable.Copy()`/`Compute()` lặp, memoize `objCLS`, bỏ 17 khối `from row in IdGroup`, cache `current.system`) và xử lý an toàn timeout `57014` trên `FrmLuotDangKy`.
- 🐛: Khắc phục lỗi xuất báo cáo bị lỗi timeout `57014` và treo UI 100% CPU trên BV Ô Môn (`46.85 GB`) & kiểm chứng đa DB Gò Vấp (`65.32 GB`). Parity 3 tầng Trước/Sau PASS 100% (`0` lệch dòng / `0` lệch BN / `0.00 đ` lệch tiền; C79a+Mau21 `15.6× / 89.6× SQL`, Sổ KB `5.3× UI / 38.1× SQL`).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1153
- 📗: Zero-DDL ở runtime C# (tương thích PG `9.4+` đến `11+`); bản nháp `UpdateStruc` 4 index (`loi-1153-reports-idx`, kiểm tra `pg_index`, khuyến nghị `CONCURRENTLY` ngoài giờ, chưa publish).
- 📕: Thực hiện theo mô tả [Tối ưu hiệu năng xuất báo cáo Reports khắc phục lỗi timeout 57014 (BV Ô Môn)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BAOCAO/Mo-ta-loi-1153-reports-toi-uu-timeout.md) | [Script SQL đề xuất index PG 9.4+](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BAOCAO/sql-loi-1153-index-reports-timeout.sql)
![Parity ghép — Mẫu 21/BHYT CV285 (26/11/2026, 75/75 dòng, 0.00 đ)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1153/202612231201-505_parity-pair-ca4-mau21-20261126.png)
![Parity ghép — Mẫu C79a-HD QĐ4210 (26/11/2026, 1.064 HS, 15.6× nhanh hơn)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1153/202612231201-506_parity-pair-ca4-mau79-20261126.png)
![Parity ghép — FrmLuotDangKy PK06 (26/11/2026, 88/88 dòng, 0 diff)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1153/202612231203-509_parity-pair-ca3-luotdangky-20261126-pk06.png)
![Parity ghép — FrmSoKhamBenh Ngoại trú (29/11/2026, 94/94 dòng, 38.1× SQL)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1153/202612231206-512_parity-pair-ca2-sokhambenh-20261129.png)
![Parity ghép — FrmQD4210 Bảng 1 (29/11/2026, 12/12 HS, 0.00 đ)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1153/202612231207-515_parity-pair-ca1-qd4210-20261129.png)
![Parity lẻ — Mẫu 21/BHYT OLD (origin/main)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1153/202612231158-501_parity-ca4-mau21-old-20261126.png)
![Parity lẻ — Mẫu 21/BHYT NEW (PR #771)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1153/202612231158-502_parity-ca4-mau21-new-20261126.png)
![Parity lẻ — Mẫu C79a-HD OLD (origin/main)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1153/202612231159-503_parity-ca4-mau79-grid-old-20261126.png)
![Parity lẻ — Mẫu C79a-HD NEW (PR #771)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1153/202612231159-504_parity-ca4-mau79-grid-new-20261126.png)
![Ca 1 — QĐ 4210 (Ô Môn 25–30/11/2026, 5.121 HS)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1153/202612231044-496_loi1153-ca1-qd4210-omon-clean.png)
![Ca 2 — Sổ khám bệnh (Ô Môn 20–30/11/2026, 9.980 dòng, 12.5s)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1153/202612230853-490_loi1153-ca2-sokhambenh-omon.png)
![Ca 3a — Lượt đăng ký BC Tháng (30.418 dòng, 6.75s)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1153/202612230845-488_loi1153-ca3-luotdangky-omon-t11.png)
![Ca 3b — Lượt đăng ký Quí 4 (69.179 dòng, 17.4s)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1153/202612230845-489_loi1153-ca3b-luotdangky-quy4-omon.png)
![Ca 3c — Lượt đăng ký lọc PK 6 (2.075 dòng, 7.62s)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1153/202612231047-498_loi1153-ca3c-luotdangky-phong06-omon.png)
![Ca 4 — Mẫu C79a-HD (Ô Môn 31/10–01/12/2026, 22.216 dòng)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1153/202612231018-491_loi1153-ca4-mau79-omon-t11.png)
![Ca 4 — Mẫu 21/BHYT CV 285 (Ô Môn 31/10–01/12/2026, 128 DVKT)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1153/202612231019-494_loi1153-ca4-mau21-omon-t11-full.png)
![Ca 5 — Multi-DB Gò Vấp (65.32 GB, 10.732 dòng)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1153/202612231046-497_loi1153-ca5-govap-mau79-t03.png)

## [v.3.26.1223.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612231-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.PublicCLS, DH.ThongTinKSK, Treatment, HosReg.Code] Triển khai PA 3 cấp số tự động MA_YTE (CT03) và SO_SERI (CT07) chuẩn 5+2+5 trên FrmCV3220 (iCV3220), thống nhất UI ↔ PDF ↔ XML và kiểm chứng E2E 0% PII.
- 🐛: Khắc phục lỗi cổng BHXH báo trùng số seri / mã y tế khi bệnh nhân khám/điều trị nhiều lần.
- ☑: [YEUCAU#1137](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1137) | [Phân tích #755](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/755)
- 📗: Bổ sung current.cv3220_so_counter, current.cv3220_so_cap (UpdateStruc PG 9.4+) và tham số cv3220.sotudong = '0'.
- 📕: Thực hiện theo mô tả [Cấp số tự động MA_YTE (CT03) và SO_SERI (CT07) CV3220](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-yeucau-1137-cv3220-so-seri-ma-yte-tu-dong.md) ([Local Relative](../../Mo-ta-he-thong/BHXH/Mo-ta-yeucau-1137-cv3220-so-seri-ma-yte-tu-dong.md))
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1137/debug-image-reports-frmcv3220-ct03-tat-bat-co.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1137/debug-image-reports-frmcv3220-ct07-tat-bat-co.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1137/debug-image-treatment-frmxuatvien-pdf-mayte.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1137/debug-image-updatestruc-frmappdrivefile-cap-nhat-cau-truc.png)

## [v.3.26.1223.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Phát hành đồng bộ `OTH.Adapter` (`v.1.26.1223.0`): chuẩn hóa thứ tự xác định `MA_DOITUONG_KCB` theo QĐ 3276/QĐ-BYT (`XML4750_MA_DOITUONG_KCB_QD3276()`), bổ sung Guard không BHYT, tối ưu cache `Common.HisObj.Dmdoituong` & static cache `current.system` (TTL 60s), và xử lý các edge case theo chỉ đạo #67483.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1143
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md
- 📕: Đối soát E2E trên `db_vienydhdt_122026` (cấp 3) & `an_omon_full_07122026` (cấp 2) (0% PII):
  - ![Bảng kê 01/KBCB Trước (1.17) vs Sau (1.1)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220235-477_debug-image-bangke-01kbcb-truoc-vs-sau-1143.png)
  - ![XML3176 Case 2, 3, 4, 5c](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220236-482_debug-image-xml4750-case2-3-4-5c-1143.png)
  - ![XML3176 Case 5a Không BHYT -> 9](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220303-483_capture_qa-adm-5a_1797908590661.png)
  - ![XML3176 Case 5b Cấp cứu & Hồi quy cấp 2 Ô Môn](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220349-486_debug-image-xml4750-omon-case5b-cap2-1143.png)
  - ![XML01 Grid Case 2, 3, 4, 5c](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612230125-502_composed_grid_1797989102837.png)
  - ![XML01 Grid Case 5a, 5b & Hồi quy cấp 2 Ô Môn](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612230125-503_composed_grid_1797989104418.png)
- 🐛: Phát hành đồng bộ `OTH.Adapter` & `OTH.XForms.v.1.0` (eCDS): ẩn checkbox `Không có CCCD` khi tạo ca mới (chỉ cho phép khi cập nhật ca cũ có `ID eCDS`) và khóa `Không có SĐT` với trẻ `< 12` tuổi trên `XFrmEcdsCaseEditor`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/863
- 📕: Đối soát E2E (`tra_tracu_sobhxh3220_17112026`, 0% PII):
  - ![Ca mới ẩn Không có CCCD](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612210902-471_e2e-66328-newcase-cccd-sdt-adult.png)
  - ![Ca cũ có ID hiện Không có CCCD](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612210902-473_e2e-66328-existingcase-cccd-bypass.png)

## [v.3.26.1222.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612221-NasDHSolutions.json)</sup></sup></sub>
﻿- 🐛: Đồng bộ logic xác định MA_DOITUONG_KCB theo QĐ 3276/QĐ-BYT từ OTH.Adapter (XML4750_MA_DOITUONG_KCB_QD3276): thêm Guard không BHYT (trừ thẻ tạm 	hetam = 1), đưa 10 và nhóm không phải tự đến (1.2 -> 1.1 -> 1.3 -> 1.4 -> 1.5 -> 1.7) lên trước nhóm tự đến (1.16/1.17 -> 1.13/1.14/1.18 -> 1.11 -> 1.12 -> 1.15 -> 3.6 -> 3.2 -> 3.3), dùng IsNoiTruThuc() cho 1.15/3.6/3.2, và cache in-memory 5 tham số current.system.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1143
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md
- 📕: Đối soát E2E trên 192.168.50.79:5433 / db_vienydhdt_122026 & 192.168.50.79:5438 / an_omon_full_07122026 (0% PII):
  - ![Bảng kê 01/KBCB Trước (1.17) vs Sau (1.1)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220235-477_debug-image-bangke-01kbcb-truoc-vs-sau-1143.png)
  - ![XML3176 Case 2, 3, 4, 5c](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220236-482_debug-image-xml4750-case2-3-4-5c-1143.png)
  - ![XML3176 Case 5a Không BHYT -> 9](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220303-483_capture_qa-adm-5a_1797908590661.png)
  - ![XML3176 Case 5b Cấp cứu & Hồi quy cấp 2 Ô Môn](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220349-486_debug-image-xml4750-omon-case5b-cap2-1143.png)
- 🐛: Phát hành đồng bộ `OTH.Adapter` & `OTH.XForms.v.1.0` (eCDS): ẩn checkbox `Không có CCCD` khi tạo ca mới (chỉ cho phép khi cập nhật ca cũ có `ID eCDS`) và khóa `Không có SĐT` với trẻ `< 12` tuổi trên `XFrmEcdsCaseEditor`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/863
- 📕: Đối soát E2E (`tra_tracu_sobhxh3220_17112026`, 0% PII):
  - ![Ca mới ẩn Không có CCCD](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612210902-471_e2e-66328-newcase-cccd-sdt-adult.png)
  - ![Ca cũ có ID hiện Không có CCCD](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612210902-473_e2e-66328-existingcase-cccd-bypass.png)

## [v.3.26.1222.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612220-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Phát hành đồng bộ `OTH.Adapter` & `OTH.XForms.v.1.0` (eCDS): ẩn checkbox `Không có CCCD` khi tạo ca mới (chỉ cho phép khi cập nhật ca cũ có `ID eCDS`) và khóa `Không có SĐT` với trẻ `< 12` tuổi trên `XFrmEcdsCaseEditor`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/863
- 📕: Đối soát E2E (`tra_tracu_sobhxh3220_17112026`, 0% PII):
  - ![Ca mới ẩn Không có CCCD](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612210902-471_e2e-66328-newcase-cccd-sdt-adult.png)
  - ![Ca cũ có ID hiện Không có CCCD](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612210902-473_e2e-66328-existingcase-cccd-bypass.png)

## [v.3.26.1221.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612211-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612211-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612211-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật phụ thuộc `DataHelper` (`1.26.1221.1`) — đồng bộ lọc dịch vụ CLS miễn giảm 100% giữa Mẫu 25a/26a/BANT/Mẫu 21 BHYT và XML4750/130.
- 🐛: Khắc phục lỗi đối soát `FrmCheck4210_130` báo lệch `+109,500 VNĐ` (ca `makb = 2612012445` PK. Nam Phương) về `0 VNĐ` (`Đang khớp`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/207
- 📗: Không thay đổi cấu trúc CSDL (Zero-DDL).
- 📕: Thực hiện theo mô tả [Mo-ta-Dong-bo-loc-CLS-mien-giam-100-Mau25a-26a-BANT-Mau21-XML4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Bao-cao-BHYT/Mo-ta-Dong-bo-loc-CLS-mien-giam-100-Mau25a-26a-BANT-Mau21-XML4750.md)
![Đối soát XML4210/130 Trước và Sau sửa DataHelper](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-207/debug-image-reports-frmcheck4210-130-truoc-sau-miengiam100.png)

## [v.3.26.1221.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612210-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Phát hành đồng bộ `OTH.Adapter` & `OTH.XForms.v.1.0` cho `XFrmEcdsManager` trong `Reports.exe`: đồng bộ `CatThon` theo `CatXa`, tối ưu `dmxa4750` & `BuildThonByXaIndex`, sửa ánh xạ Nghề nghiệp (`TE1`/`LR`/`TM`/`DV`/`100`/`TN`/`NT2`/`KH`), và gỡ toàn bộ ảnh rò rỉ PII cũ.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/863
- 📕: Đối soát E2E trên `Reports.exe` V1 (`tra_tracu_sobhxh3220_17112026`, `17/11/2026`, nạp 5 ca, 0% PII):
  - ![Reports Manager 0% PII](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612181427-457_e2e-65452-reports-manager-v3.png)
---
- ✨: Cập nhật phụ thuộc `DataHelper` (`1.26.1221.0`) — đồng bộ lọc dịch vụ CLS miễn giảm 100% giữa Mẫu 25a/26a/BANT/Mẫu 21 BHYT và XML4750/130.
- 🐛: Khắc phục lỗi đối soát `FrmCheck4210_130` báo lệch `+109,500 VNĐ` (ca `makb = 2612012445` PK. Nam Phương) về `0 VNĐ` (`Đang khớp`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/207 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/728
- 📗: Không thay đổi cấu trúc CSDL (Zero-DDL).
- 📕: Thực hiện theo mô tả [Mo-ta-Dong-bo-loc-CLS-mien-giam-100-Mau25a-26a-BANT-Mau21-XML4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Bao-cao-BHYT/Mo-ta-Dong-bo-loc-CLS-mien-giam-100-Mau25a-26a-BANT-Mau21-XML4750.md)
![Đối soát XML4210/130 Trước và Sau sửa DataHelper](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-207/debug-image-reports-frmcheck4210-130-truoc-sau-miengiam100.png)

## [v.3.26.1218.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612183-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612183-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612183-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Phát hành đồng bộ `OTH.Adapter` & `OTH.XForms.v.1.0` cho `XFrmEcdsManager` trong `Reports.exe`: đồng bộ `CatThon` theo `CatXa`, tối ưu `dmxa4750` & `BuildThonByXaIndex`, sửa ánh xạ Nghề nghiệp (`TE1`/`LR`/`TM`/`DV`/`100`/`TN`/`NT2`/`KH`), và gỡ toàn bộ ảnh rò rỉ PII cũ.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/863
- 📕: Đối soát E2E trên `Reports.exe` V1 (`tra_tracu_sobhxh3220_17112026`, `17/11/2026`, nạp 5 ca, 0% PII):
  - ![Reports Manager 0% PII](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612181427-457_e2e-65452-reports-manager-v3.png)

## [v.3.26.1218.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612182-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612182-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612182-NasDHSolutions.json)</sup></sup></sub>
- ✨: Phát hành đồng bộ cùng `OTH.Adapter` (`1.26.1218.0`) & `OTH.XForms.v.1.0` (`1.26.1218.0`) cho chức năng Liên thông Bệnh truyền nhiễm (eCDS QĐ 4039) trong `Reports.exe`.
- 🐛: Đồng bộ hiển thị Xã/Phường 2 cấp (`maxa2cap`), Thôn/Ấp lọc động theo Xã, Dân tộc (`Khmer -> 58`), và toàn bộ 20 Enum OpenAPI `gs.vadp.gov.vn/public/api-docs/fast-api` khi mở `XFrmEcdsManager` từ `FrmReports`.
- ☑: [YEUCAU #863 (Comment #65160, #65200, #65219)](https://i.dh-his.com/hdhiswork/YEUCAU/issues/863#issuecomment-65200 (hdhiswork/YEUCAU#863))
- 📗: Đọc dữ liệu ca bệnh Ngoại/Nội trú và danh mục chuẩn trên PostgreSQL (`tra_tracu_sobhxh3220_17112026`).
- 📕: Đã kiểm chứng E2E trên `Reports.exe` V1 (`FrmReports` → `XFrmEcdsManager`, `17/11/2026` nạp đủ 5 ca): [E2E-7 Reports V1](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612180211-312_capture_e2e-65219-reports_1797559848136.png).

## [v.3.26.1218.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612181-NasDHSolutions.json)</sup></sup></sub>
- ✨: Phát hành đồng bộ cùng `OTH.Adapter` & `OTH.XForms.v.1.0` cho chức năng Liên thông Bệnh truyền nhiễm (eCDS QĐ 4039) trong `Reports.exe`.
- 🐛: Đồng bộ hiển thị Xã/Phường 2 cấp, Thôn/Ấp theo Xã, Dân tộc (`Khmer -> 58`) và toàn bộ Enum OpenAPI `gs.vadp.gov.vn/public/api-docs/fast-api` khi mở `XFrmEcdsManager` từ `FrmReports`.
- ☑: [YEUCAU #863 (Comment #65160, #65200, #65219)](https://i.dh-his.com/hdhiswork/YEUCAU/issues/863#issuecomment-65200 (hdhiswork/YEUCAU#863))
- 📗: Đọc dữ liệu ca bệnh Ngoại/Nội trú và danh mục chuẩn trên PostgreSQL (`tra_tracu_sobhxh3220_17112026`).
- 📕: Đã kiểm chứng E2E trên `Reports.exe` V1 (`FrmReports` → `XFrmEcdsManager`, `17/11/2026` nạp đủ 5 ca): [E2E-7 Reports V1](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612180211-312_capture_e2e-65219-reports_1797559848136.png).

## [v.3.26.1218.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612180-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ phát hành kèm thư viện `DH.ChuKySo.v.24.26.1218.0` (hỗ trợ khai báo `Client ID` / `Client Secret` / `Profile ID` theo từng đơn vị cho Viettel MySign `loai = 1`, mở đồng bộ ký PDF & XML KSK 2062 cho VNPT SmartCA `loai = 3`, bật che ký tự mật khẩu `●` & khóa `ReadOnly` trên `FrmThongTinCTS`, cache RAM 60s cho CTS tổ chức khi ký lô XML4750).
- 🐛: Đóng gói lại bản phát hành đồng bộ bản cập nhật `YEUCAU#1111#64746` & `#64647`.
- ☑: [hdhiswork/YEUCAU#1111#64746](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1111#issuecomment-64746 (hdhiswork/YEUCAU#1111)) | [PR #696](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/696)
- 📗: Zero-DDL.
- 📕: Tài liệu mô tả chi tiết: [Tích hợp chữ ký số VNPT SmartCA & đa nhà cung cấp CKS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-yeucau-1111-tich-hop-cks-vnpt-smartca.md).

## [v.3.26.1217.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612172-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612172-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612172-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ phát hành kèm thư viện `DH.ChuKySo.v.24.26.1217.2` và `XtraRPT.v.3.26.1217.2` (chặn cứng trùng CTS ký XML BHXH `xml = 1`, bổ sung `ORDER BY` xác định, và thông báo tường minh khi ký PDF với tài khoản gắn cờ `xml = 1`).
- 🐛: Đóng gói lại bản phát hành đồng bộ bản vá hậu kiểm toán `TOLAPTRINH#201#issuecomment-64681`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/201#issuecomment-64681 (hdhiswork/TOLAPTRINH#201)
- 📗: Zero-DDL.
- 📕: Tài liệu mô tả chi tiết: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-tolaptrinh-201-chan-trung-cts-xml-va-cboloai.md

## [v.3.26.1217.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612171-NasDHSolutions.json)</sup></sup></sub>
- ✨: `[Reports / EXE tổng hợp — TOLAPTRINH#203]` Cập nhật cụm thư viện `DataHelper.dll`, `OTH.Adapter.dll`, `DH.XML4750.dll`, `OTH.XForms.dll`, `Statistics.HealthInsurance.dll` (cùng các hook nguồn ngoại trú `Prescription`, `HosFees.DataAccess`, `HosFees`, `HosMed.Core`, `HosPrinter`, `HosReg.Code`, `Treatment`): đồng bộ làm tròn từng dòng `thuoc_tyle`/CLS, tự đồng bộ & thu hồi `xml130` ở nguồn ghi ngoại trú, tách lọc hồ sơ đang khám (`chkBaoGomDangKham`), thêm cột `Nguyên nhân lệch`, hộp thoại xác nhận chạy đúng ca lệch, batch SQL SARGable và $O(N)$ `Dictionary`/`GridEX`.
- 🐛: Triệt tiêu sai số làm tròn `±0.01 VNĐ` và hồ sơ vàng do thiếu/lệch `xml130`, đồng thời tăng tốc truy vấn PostgreSQL đối soát gấp 30–100× (giảm `Parallel Seq Scan` 3,767 ms xuống `Index Only Scan` 0.098 ms trên bảng 3,09 triệu dòng).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/203
- 📗: Bổ sung 4 B-Tree Index (`idx_current_psxml_malk`, `idx_xml130_psxml_mabn_makb`, `idx_psthutunhanphieu_mabn_makb`, `idx_xml130_bang1_nam_thang_qt`) qua SQL Draft `draft-tolaptrinh-203-xml130-indexes`. Tài liệu đặc tả: [Mo-ta-tolaptrinh-203-doisoat-xml130-khong-ho-so-vang-tang-toc.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-tolaptrinh-203-doisoat-xml130-khong-ho-so-vang-tang-toc.md)
- 📕: Reports -> `BC tổng hợp` -> `Xuất dữ liệu QĐ 130/4750` -> `FrmQD4210` (`CheckChiphi130`) -> `FrmCheck4210_130`.
![Tổng hợp E2E đa phòng khám PKPN và PKNP](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-203/debug-image-bhxh-e2e-doisoat-pkpn-pknp-tonghop.png)
![Direct Launcher FrmCheck4210_130](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-203/debug-image-bhxh-direct-frmcheck4210-readonly.png)
![FullFlow Launcher FrmQD4210](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-203/debug-image-bhxh-fullflow-frmqd4210-readonly.png)

## [v.3.26.1217.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ biên dịch phát hành `Reports.exe` (`3.26.1217.0`) liên kết đầy đủ 4 tầng DAG mới (`DataHelper.v.1.26.1217.0`, `Statistics.HealthInsurance.v.1.26.1217.0`, `Statistics.v.1.26.1217.0`) cho mở rộng tham số `rp.bhyt_ngoaitru = 2` tách BANT thanh toán ngày vào Báo cáo điều trị ngoại trú.
- 🐛: Đồng bộ bản vá R3: `[P0-2]` bỏ `dk.kqcdoanp` tại `ChiTietMau20_BenhAn_NgoaiTru/_Qui`, `[P0-3]` `pMaTinh.Replace("nt.", "dk.")` 4 vị trí lọc Trong/Ngoài tỉnh, `[P1-3]` tối ưu range sargable `dk.ngaydk` (tăng tốc **2.56×** trên DB lớn), và `[P2]` dọn trùng `tt.bant` + biến thừa `bhyt_ngoaitru`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1123
- 📗: Đã publish `ScriptSQL16122026.sql` (`Module: UpdateStruc`, `16/12/2026 08:44:39`) cập nhật diễn giải `rp.bhyt_ngoaitru` đủ 3 giá trị `0 / 1 / 2`. Mô tả: [Mo-ta-Mo-rong-rp-bhyt-ngoaitru-thong-ke-BANT-ngay-dot.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BAOCAO/Mo-ta-Mo-rong-rp-bhyt-ngoaitru-thong-ke-BANT-ngay-dot.md).
- 📕: `Reports.exe` -> Báo cáo điều trị Ngoại trú -> Mẫu 20/BHYT (Tháng & Quý, có lọc Nơi cấp thẻ Trong tỉnh / Ngoài tỉnh) -> Chi tiết Mẫu 20 không còn lỗi `42703`/`42P01`. ![E2E R3: Chi tiết Mẫu 20 Điều trị ngoại trú Tháng & Quý (=2, đã che PII)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1123/202612161427-184_debug-image-baocao-r3-chitietmau20-thang-qui.png)

## [v.3.26.1216.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612165-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612165-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612165-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ biên dịch phát hành `Reports.exe` liên kết với `DataHelper.v.1.26.1216.0`, `Statistics.HealthInsurance.v.1.26.1216.0` và `Statistics.v.1.26.1216.0` (mở rộng tham số `rp.bhyt_ngoaitru` giá trị `2` tách BANT thanh toán ngày vào Báo cáo điều trị ngoại trú).
- 🐛: Đồng bộ bản vá vòng 2 cho 4 bảng `LEFT JOIN` trong `Xml4210Adapter.Bang3BANgoaiTruCV2348` (`phauthuat`, `pskhamha`, `psmotaxn`, `psdom`) và cột `dk.ngaydk` trong `MauBHYTAdapter.ChiTietMau20_BenhAn_NgoaiTru/_Qui`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1123
- 📗: Đã publish bản cập nhật cấu trúc `ScriptSQL16122026.sql` (cập nhật diễn giải `rp.bhyt_ngoaitru` đủ 3 giá trị `0 / 1 / 2`). Mô tả: [Mo-ta-Mo-rong-rp-bhyt-ngoaitru-thong-ke-BANT-ngay-dot.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BAOCAO/Mo-ta-Mo-rong-rp-bhyt-ngoaitru-thong-ke-BANT-ngay-dot.md).
- 📕: `Reports.exe` -> Báo cáo khám Ngoại trú / Báo cáo điều trị Ngoại trú (C79a-HD, 25a, 19, 20, 21) & Hệ thống -> Tham số hệ thống (`rp.bhyt_ngoaitru`).
![Case 3: Đối soát Mẫu 20 và Mẫu 21 (=2, ngày 14/12/2026)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1123/202612161350-178_debug-image-baocao-case3-mau20-21-3nhanh.png)
![Case 4.2: Nhận Phiếu 01/BV cho BANT ngày (=2, đã che PII)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1123/202612161354-179_capture_reports-1123_1797429115227.png)
![Case 5: Hồi quy rp.bhyt_ngoaitru = 0 (đã che PII)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1123/202612161354-180_capture_reports-1123_1797429218679.png)
![In Mẫu C79a-HD Điều trị ngoại trú (=2, đã che PII)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1123/202612161251-173_debug-image-baocao-dieutri-ngoaitru-in-c79a-2-redacted.png)
![Publish SQL chính thức ScriptSQL16122026.sql](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1123/202612161354-media_1797428424771_29b5730a.png)

## [v.3.26.1216.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612164-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612164-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612164-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.ChuKySo, DH.ThongTinKSK] Chuẩn hóa ký số XML Giấy khám sức khỏe lái xe Đề án 06 (CV 1171/BYT-KCB) sang CallAPI.KySo (POST /kyso, xmlSignaturePath = '/root', xmlSignId = 'SigningData') + KySoResultValidator, hỗ trợ fallback CTS tổ chức (xml = 1) khi nhân viên đăng nhập không có CTS riêng, tối ưu truy vấn lọc ngày vắt tháng + cache tham số ký số, và chuẩn hóa hộp thoại XMsgBox HTML (đậm/nghiêng/màu, Mã KB, Số giấy, Họ tên, HTTP code, rút gọn base64/truncate phản hồi) cho cả luồng Ký XML & Gửi cổng Đề án 06.
- 🐛: [DH.ChuKySo, DH.ThongTinKSK] Sửa lỗi ký XML GKSK lái xe gọi /xml legacy nuốt thông báo lỗi, lỗi FormatException trong UpdateSignData, thiếu return; khi chưa chọn dòng, trùng alias nkl làm điền nhầm ngày khám lại, bọc <![CDATA[...]]> cho <BACSYKETLUAN> trên cả KySo & Base64Xml, truyền đúng ngaykhamlai_txt khi gửi cổng và sửa lọc ngày vắt tháng trả 0 dòng.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1140
- 📗: Không thay đổi cấu trúc CSDL (Zero-DDL).
- 📕: Vào **Tiện ích → Gửi dữ liệu Đề án 06 → Giấy khám sức khỏe lái xe (CV 1171/BYT-KCB)** để tải dữ liệu, **Ký XML** và **Gửi**. Ảnh đối chiếu Trước/Sau E2E R2 (đã che PII): ![LOI#1140 Trước/Sau R2](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1140/202612161228-446_loi1140_r2_4_before_after.png)

## [v.3.26.1216.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612163-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612163-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612163-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật `FrmMain2.cs` (`Add` & `UpdateDienGiai` cho `rp.bhyt_ngoaitru`) hiển thị đầy đủ 3 giá trị `0 / 1 / 2` cho phân hệ Báo cáo quyết toán ngoại trú BHYT. (Dồn nhật ký từ `DataHelper`, `Statistics.HealthInsurance`, `Statistics`.)
- 🐛: Không (yêu cầu mở rộng tính năng và đồng bộ mô tả tham số hệ thống).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1123
- 📗: Cập nhật diễn giải `current.system.rp.bhyt_ngoaitru` (`draft-issue-1123-rp-bhyt-ngoaitru`). Mô tả: [Mo-ta-Mo-rong-rp-bhyt-ngoaitru-thong-ke-BANT-ngay-dot.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BAOCAO/Mo-ta-Mo-rong-rp-bhyt-ngoaitru-thong-ke-BANT-ngay-dot.md).
- 📕: `Reports.exe` -> Báo cáo khám Ngoại trú / Báo cáo điều trị Ngoại trú (C79a-HD, 25a, 19, 20, 21) và Hệ thống -> Tham số hệ thống (`rp.bhyt_ngoaitru`).
![Khám ngoại trú Trước (=1) vs Sau (=2)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1123/202612161147-166_debug-image-baocao-kham-ngoaitru-truoc-sau.png)
![Điều trị ngoại trú Trước (=1) vs Sau (=2)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1123/202612161147-164_debug-image-baocao-dieutri-ngoaitru-truoc-sau.png)
![Multi-DB BVQ12 Điều trị ngoại trú (=2, 0 KSK)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612161157-168_debug-image-baocao-bvq12-dieutri-ngoaitru-2.png)
- ✨: `[DH.ChuKySo, DH.ThongTinKSK]` Chuẩn hóa ký số XML Giấy khám sức khỏe lái xe Đề án 06 (CV 1171/BYT-KCB) sang `CallAPI.KySo` (`POST /kyso`, `xmlSignaturePath = "/root"`, `xmlSignId = "SigningData"`) + `KySoResultValidator`, hỗ trợ fallback CTS tổ chức (`xml = 1`) khi nhân viên đăng nhập không có CTS riêng, tối ưu truy vấn lọc ngày vắt tháng + cache tham số ký số, và chuẩn hóa hộp thoại `XMsgBox` HTML (đậm/nghiêng/màu, Mã KB, Số giấy, Họ tên, HTTP code, rút gọn base64/truncate phản hồi) cho cả luồng Ký XML & Gửi cổng Đề án 06.
- 🐛: `[DH.ChuKySo, DH.ThongTinKSK]` Sửa lỗi ký XML GKSK lái xe gọi `/xml` legacy nuốt thông báo lỗi, lỗi `FormatException` trong `UpdateSignData`, thiếu `return;` khi chưa chọn dòng, trùng alias `nkl` làm điền nhầm ngày khám lại, bọc `<![CDATA[...]]>` cho `<BACSYKETLUAN>` trên cả `KySo` & `Base64Xml`, truyền đúng `ngaykhamlai_txt` khi gửi cổng và sửa lọc ngày vắt tháng trả 0 dòng.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1140
- 📗: Không thay đổi cấu trúc CSDL (Zero-DDL).
- 📕: Vào **Tiện ích → Gửi dữ liệu Đề án 06 → Giấy khám sức khỏe lái xe (CV 1171/BYT-KCB)** để tải dữ liệu, **Ký XML** và **Gửi**. Ảnh đối chiếu Trước/Sau E2E R2 (đã che PII): ![LOI#1140 Trước/Sau R2](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1140/202612161228-446_loi1140_r2_4_before_after.png)

## [v.3.26.1216.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612162-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612162-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612162-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.ThongTinKSK, OTH.Adapter] Bổ sung hình ảnh kiểm chứng E2E thực tế màn hình Gửi dữ liệu CV 3220 (`FrmCV3220`, tab CT03 Giấy ra viện): xuất `<THU_TRUONG_DVI>`, `<MA_CCHN_TRUONGKHOA>`, `<TRUONG_KHOA>` không chức danh và chỉnh chọn từng cột `thu_truong_dvi` / `ten_truongkhoa` qua `F2` / `Enter` / `DoubleClick` mở `DanhMucV2.FrmChonV1` hoặc `Delete` xóa trắng.
- 🐛: Bổ sung bằng chứng kiểm thử giao diện thực tế (đã che PII 100%) cho phản hồi Tester vòng 1 (#56370) trên `FrmCV3220`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1019#issuecomment-56370 (hdhiswork/YEUCAU#1019)
- 📗: Bổ sung cột `current.bnnoitru.manv_truongkhoa_giayravien` (`character varying(20)`). Mô tả: [Mo-ta-CV3220-cap-nhat-nguoi-dai-dien-giay-ra-vien.md](../../Mo-ta-he-thong/BHXH/Mo-ta-CV3220-cap-nhat-nguoi-dai-dien-giay-ra-vien.md)
- 📕: Reports -> Tiện ích -> Gửi dữ liệu CV 3220 -> Tab CT03 Giấy ra viện -> bấm Chỉnh, chọn ô `thu_truong_dvi` hoặc `ten_truongkhoa`, nhấn `F2` / `Enter` / double-click mở `FrmChonV1` hoặc `Delete` xóa trắng rồi bấm Lưu. ![Ảnh kiểm chứng E2E Reports FrmCV3220](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1019/202612160414-094_debug-image-reports-frmcv3220-chontruongkhoa.png)

## [v.3.26.1216.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612161-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612161-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612161-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ biên dịch phát hành `Reports.exe` liên kết với bản `XtraRPT.dll` (`3.26.1216.2`) và `Treatment.exe` (`4.26.1216.1`) mới nhất trên `dhlibraries`.
- 🐛: Đảm bảo `Reports.exe` trên CI lấy đầy đủ toàn bộ bản build DLL phụ thuộc mới nhất sau khi khắc phục `XtraRPT.dll` (`dhlibraries#12097`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1019#issuecomment-56370 (hdhiswork/YEUCAU#1019)
- 📗: Bổ sung cột `current.bnnoitru.manv_truongkhoa_giayravien` (`character varying(20)`). Mô tả: [Mo-ta-CV3220-cap-nhat-nguoi-dai-dien-giay-ra-vien.md](../../Mo-ta-he-thong/BHXH/Mo-ta-CV3220-cap-nhat-nguoi-dai-dien-giay-ra-vien.md)
- 📕: Reports -> Tiện ích -> Gửi dữ liệu CV 3220 -> Tab CT03 Giấy ra viện.

## [v.3.26.1216.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612160-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.ThongTinKSK, OTH.Adapter] Cập nhật màn hình Gửi dữ liệu CV 3220 (`FrmCV3220`, tab CT03): ưu tiên xuất `<MA_CCHN_TRUONGKHOA>` và `<TRUONG_KHOA>` (họ tên không chức danh) từ Trưởng khoa đã chọn khi ra viện (`manv_truongkhoa_giayravien`); tô nổi ô đang chọn trên lưới `dgGiayRaVien` và cho phép chỉnh chọn chính xác từng cột `thu_truong_dvi` / `ten_truongkhoa` bằng `F2` / `Enter` / `DoubleClick` mở `DanhMucV2.FrmChonV1` lọc thuần theo từ khóa tên chức vụ (`is_bgd`, `is_truongkhoa` loại trừ Điều dưỡng/Hộ sinh, không lẫn tài khoản chức vụ `"Không có"`) hoặc `Delete` để xóa trắng.
- 🐛: Khắc phục phản hồi Tester lần 1 (#56370) về việc chưa có chức năng chọn lại Trưởng khoa trên CV 3220 và lỗi chặn lưu khi chỉ chỉnh 1 cột trên dòng có giá trị mặc định tham số.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1019#issuecomment-56370 (hdhiswork/YEUCAU#1019)
- 📗: Bổ sung cột `current.bnnoitru.manv_truongkhoa_giayravien` (`character varying(20)`). Mô tả: [Mo-ta-CV3220-cap-nhat-nguoi-dai-dien-giay-ra-vien.md](../../Mo-ta-he-thong/BHXH/Mo-ta-CV3220-cap-nhat-nguoi-dai-dien-giay-ra-vien.md)
- 📕: Reports -> Tiện ích -> Gửi dữ liệu CV 3220 -> Tab CT03 Giấy ra viện -> bấm Chỉnh, chọn ô `thu_truong_dvi` hoặc `ten_truongkhoa`, nhấn `F2` / `Enter` / double-click để chọn hoặc `Delete` để xóa trắng rồi bấm Lưu.

## [v.3.26.1215.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612151-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ bản vá liên thông Bệnh truyền nhiễm (eCDS - QĐ 4039) theo review `#61957` từ `OTH.Adapter` và `OTH.XForms.v.1.0` (tự điền `maTinh` cho `CatThon`, đồng bộ đạt `11/11` danh mục).
- 🐛: Đồng bộ bản vá P0 chống retry sai mật khẩu/khóa tài khoản/thiếu cấu hình và khắc phục toàn bộ lỗi cắt chữ giao diện trên `XFrmEcdsManager`, `XFrmEcdsConfig`, `XFrmEcdsCaseEditor`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/863
- 📗: Không thay đổi cấu trúc CSDL; tiếp tục tái sử dụng `current.uuid_state` (tiền tố `syncecds`).
- 📕: Đã kiểm thử E2E live trên `Reports.exe` V1 (`emr_tracu`): Admin mở từ `FrmBenhLay` (`btnLienThongEcds`) nạp đủ `7` ca live & thấy nút `Cấu hình eCDS`; Non-Admin (`lthminh`) mở từ `iLienThongECDS` nạp đủ `7` ca live & ẩn nút `Cấu hình eCDS`. ![084](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612150131-084_capture_e2e-61957-reports_1797298221051.png) ![085](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612150131-085_capture_e2e-61957-reports_1797298242211.png) ![086](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612150131-086_capture_e2e-61957-reports_1797298289410.png)

## [v.3.26.1215.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612150-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Đồng bộ bản vá `TOLAPTRINH#189` từ `OTH.Adapter.v.1.26.1215.0` (bảo vệ đầu ra XML 130 / QĐ 4750 trên `Use_PhongKham` & `Use_Phieu01`: nạp kèm `sohd`, đối chiếu bộ nhớ `DSACH_CHI_TIET_THUOC` 0 round-trip DB, dùng cache tĩnh `HisObj.OptionBK6556`, đồng bộ `MA_BENH_CHINH` theo `vChandoanKhambenh` nhất quán giữa In phiếu 01 và Cập nhật XML 4750, tách token `;` khử trùng triệt để) và `HosReg.Plus.v.1.26.1215.0` cho luồng Xuất XML 130 / QĐ 4750 (`FrmQD130` / `FrmCheck4210_130`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/189
- 📗: Không thay đổi cấu trúc CSDL (0 DDL); 0 thêm round-trip CSDL khi chạy batch Cập nhật XML 4750.
- 📕: [Mô tả kỹ thuật & HDSD TOLAPTRINH#189 (DH-02)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/HosReg.Plus/Mo-ta-tolaptrinh-189-fix-correlated-makb-fixsuco-va-dong-bo-xml4750.md) | Ảnh đối chiếu Trước/Sau XML 130/4750: ![Reports XML 4750 Trước/Sau](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-189/202612141325-335_debug-image-reports-frmqd130-truoc-sau-xml4750-r2-tolaptrinh189.png)

## [v.3.26.1214.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612142-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612142-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612142-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ bản vá liên thông Bệnh truyền nhiễm (eCDS - QĐ 4039) từ `OTH.Adapter.v.1.26.1214.1`: ánh xạ mã ICD-10 `A91` → `A97` cho Sốt xuất huyết Dengue (hỗ trợ lọc theo cả `A91` và `A97`, giữ nguyên seed HIS).
- 🐛: Bổ sung retry tạm thời (tối đa 2 lần) khi đồng bộ danh mục lớn như `thon` và giữ nguyên cache cũ nếu lỗi mạng/HTML tạm thời.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/863
- 📗: Không thay đổi cấu trúc CSDL; tiếp tục tái sử dụng `current.uuid_state` (tiền tố `syncecds`).
- 📕: Đã kiểm thử E2E live trên `Reports.exe` V1 (`FrmReports` menu `iLienThongECDS`, `FrmBenhLay` nút `btnLienThongEcds`, phân quyền Admin/Non-Admin) và đồng bộ bản vá `A91` → `A97` + retry danh mục `thon` từ `OTH.Adapter.v.1.26.1214.1`. ![070](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612141318-070_capture_e2e-863-reports-admin_1797253982697.png) ![071](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612141318-071_capture_e2e-863-reports-admin_1797254021007.png) ![073](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612141318-073_capture_e2e-863-reports-nonadmin_1797254323139.png) ![075](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612141335-075_capture_e2e-863-phaseb_1797255119443.png) ![077](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612141335-077_capture_e2e-863-phaseb_1797255330376.png)

## [v.3.26.1214.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612141-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.ChuKySo, DH.ThongTinKSK] Phát hành đồng bộ `Reports.exe` sửa nóng hồi quy ký & gửi XML 3220 (Phương án 1 — vá đồng bộ 2 tầng): phân biệt rõ ngữ cảnh tra cứu CTS XML (`GetThongTinCTS(manv, isXml=true)` ưu tiên `xml = 1` của đúng nhân viên) vs PDF (`isXml = false` bảo toàn `LOI#1131`) và bổ sung chốt chặn `KySoResultValidator` ngăn gửi chuỗi lỗi ký số lên Cổng BHXH.
- 🐛: Khắc phục triệt để lỗi `BHXH trả lỗi: 500 - Lỗi server` khi bấm **Ký và gửi XML** trên `FrmCV3220` (7 tab), `FrmGiayBaoTu` và `FrmGiayChungSinh` với tài khoản đơn vị chỉ cấu hình chứng thư `xml = 1` (`manv = '00'`), đồng thời hiển thị chi tiết lỗi ký số tiếng Việt rõ ràng qua `XMsgBox` khi tài khoản chưa cấu hình CTS (0 request gửi BHXH) và bảo toàn 100% tính năng để trống `NGOAITRU_TUNGAY`/`NGOAITRU_DENNGAY` cho BANT.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1059
- 📗: Không thay đổi cấu trúc CSDL (0 DDL/DML). Thực hiện theo mô tả [Sửa hồi quy ký số & gửi XML 3220 (lỗi BHXH 500) — phân biệt ngữ cảnh CTS XML/PDF và chốt chặn lỗi ký số](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-yeucau-1059-sua-hoi-quy-ky-xml-3220-bhxh-500.md).
- 📕: Đã kiểm chứng Build Release 0 errors (`DH.ChuKySo`, `DH.ThongTinKSK`, `Reports`, `DH.XML4750`, `Prescription`), Unit/Regression Test 80/80 PASS và E2E đầy đủ 4/4 Case (7 ảnh S3 HTTP 200):
![Đối chiếu Trái Trước sửa lỗi 500 vs Phải Sau sửa ký XML thành công](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1059/202612140428-292_r2_debug-image-reports-frmcv3220-sosanh-trai-truoc-phai-sau-pii-clean-1059.png)
![Case 1 — Tái hiện lỗi TRƯỚC sửa (BHXH 500 có Chi tiết lỗi)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1059/202612140428-r2_debug-image-reports-frmcv3220-case1-truoc-sua-loi500-pii-clean.png)
![Case 2A — Kiểm chứng SAU sửa ký & gửi XML CT03 thành công](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1059/202612140428-r2_debug-image-reports-frmcv3220-case2a-sau-sua-ky-gui-thanhcong.png)
![Case 2B — BANT YEUCAU#1059 ký XML hợp lệ & để trống ngoại trú](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1059/202612140428-r2_debug-image-reports-frmcv3220-case2b-sau-sua-bant-ngoaitru-trong.png)
![Case 2C — Kiểm chứng FrmGiayBaoTu sau sửa](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1059/202612140406-288_debug-image-reports-frmgiaybaotu-case2c-sau-sua-cv3220.png)
![Case 3 — Chốt chặn lỗi ký số dừng sớm, 0 request sang BHXH](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1059/202612140428-r2_debug-image-reports-frmcv3220-case3-chot-chan-loi-kyso-0-bhxh.png)
![Case 4 — Hồi quy LOI#1131 ký PDF cá nhân trên Prescription](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1059/202612140411-290_debug-image-prescription-case4-hoiquy-loi1131-pdf-manv00.png)

## [v.3.26.1214.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612140-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Adapter] Tích hợp bản cập nhật `OTH.Adapter.dll` cho phân hệ `Reports` (Xuất dữ liệu XML 130/4750/3176): ưu tiên `current.qtdieutri.hoibenh` & fallback `bant=1` cho `LY_DO_VV` trên BANT, lọc `COALESCE(kb.xoa,0)=0` & lọc chuẩn dòng `bant=0` trùng `(madv,maphong)` trên BANT ngày (bảo toàn chuyên khoa khác), và khử trùng lặp phòng vệ `CHAN_DOAN_VAO`.
- 🐛: Khắc phục triệt để lỗi thẻ số 22 XML1 (`LY_DO_VV`) trên BANT hiển thị nhầm `Diễn biến` hoặc rỗng và lỗi `CHAN_DOAN_VAO` bị nhân lặp x2..x21 lần khi xuất/đối soát XML1 trên `Reports` (lưu ý hồ sơ cũ đã lưu tĩnh trên `xml130.bang1` cần xuất/đồng bộ lại XML 4750 để hiển thị sạch).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/184
- 📗: Zero-DDL runtime. Thực hiện theo mô tả [XỬ LÝ TRIỆT ĐỂ LỖI TRƯỜNG SỐ 22 XML1 (LY_DO_VV) TRÊN BANT LẤY NHẦM DIỄN BIẾN & LỖI CHAN_DOAN_VAO NHÂN LẶP X2..X21 LẦN](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Mo-ta-tolaptrinh-184-fix-lydovv-bant-va-chandoanvao-xml1.md)
- 📕: Reports → BC tổng hợp → Xuất dữ liệu QĐ 130/4750 (`FrmQD130`) / QĐ 3176 (`FrmQD3176`) → Bảng 1 cột `22: ly_do_vv` và `25: chan_doan_vao`.
![Ảnh 1/4 — Lỗi 1A XML 4750: Đối soát 1-1 khách hàng vs Sau chỉnh R3](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-184/202612132024-debug-image-xml4750-1a-lydovv-khachhang-vs-saufix-r3-tolaptrinh-184.png)
![Ảnh 4/4 — Hồi quy đa tuyến BVĐK 5 loại hồ sơ & BANT đa chuyên khoa bất biến 100%](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-184/202612132024-debug-image-xml4750-hoiquy-5loaihoso-bvdk-r3-tolaptrinh-184.png)

## [v.3.26.1213.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612133-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612133-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612133-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DataHelper, Statistics.HealthInsurance, Admin.DataAccess, HosAdmin] Đối soát hồ sơ XML130/3176 sau khi EMR đổ/hủy phiếu PTTT (hiển thị nổi bật màu cam `Cần đối soát lại` + `Lý do đối soát` ngay cả khi không lệch tiền, lọc nhanh & nút cập nhật 1-click, tự reset `trangthai_doisoat = 0` và ghi nhật ký `DOISOAT_XML130_OK` vào `current.nhatky`) và bổ sung tab lọc `EMR - PTTT sau XML130 (EMR_PTTT)` trên `FrmNKyHeThong`.
- 🐛: Khắc phục tình huống bỏ sót hồ sơ BHYT cần đối soát lại PTTT trên `Reports` và `Admin` khi tổng tiền không chênh lệch.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1115
- 📗: Tương thích ngược hoàn toàn trên CSDL cũ chưa có cột `trangthai_doisoat`/`lydo_doisoat`; truy vấn tận dụng partial index `idx_xml130_bang1_doisoat`. Thực hiện theo mô tả [ĐỐI SOÁT HỒ SƠ XML130 SAU KHI EMR ĐỔ/HỦY PHIẾU PTTT TRÊN REPORTS & ADMIN VÀ NHẬT KÝ HỆ THỐNG (EMR_PTTT)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Mo-ta-yeucau-1115-doi-soat-xml130-sau-emr-do-pttt.md)
- 📕: Reports (`FrmQD130`/`FrmQD3176`) & Admin (`XFrmBKXuatXML4750` -> `Kiểm tra thiếu hồ sơ, sai chi phí so với 4210`) -> `FrmQD4210` -> `FrmCheck4210_130`; Admin -> Nhật ký hệ thống (`FrmNKyHeThong`).
![Reports so sánh trước và sau đối soát XML130](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1115/202612131233-debug-image-reports-frmcheck4210_130-sosanh-truoc-sau.png)
![Admin so sánh trước và sau đối soát XML130](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1115/202612131233-debug-image-admin-frmcheck4210_130-sosanh-truoc-sau.png)
![Admin Form Nhật ký hệ thống lọc module EMR_PTTT](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1115/202612131232-068_debug-image-admin-frmnkyhethong-emr-pttt.png)

## [v.3.26.1213.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612132-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612132-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612132-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosReg.DataAccess, HosReg.BusinessLogic, HosReg.Code] Đồng bộ báo cáo **Lượt khám theo bác sĩ** (`FrmLuotKhamTheoBacSi` dùng chung) bổ sung 14 cột link xanh bấm mở danh sách chi tiết đúng `N` bệnh nhân (`FrmDSBNKhamTheoBacSi`, tải on-demand tối ưu PostgreSQL).
- 🐛: [HosReg.DataAccess] Đồng bộ bản sửa lỗi đếm x2 lượt khám bệnh nhân có BANT (`bant = 1`) trên báo cáo **Lượt khám theo bác sĩ** (`GetLuotKhamTheoBacSi`), khớp 100% bản chuẩn `3.25.0713.0`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/181
- 📗: Không thay đổi cấu trúc CSDL (0 DDL/DML).
- 📕: Thực hiện theo mô tả [FIX LỖI X2 LƯỢT BỆNH NHÂN CÓ BANT TRÊN BÁO CÁO LƯỢT KHÁM THEO BÁC SĨ & BỔ SUNG LINK LƯỚI XEM DANH SÁCH CHI TIẾT BỆNH NHÂN](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/REGISTER/Mo-ta-tolaptrinh-181-register-fix-x2-bant-luotkham-bs-va-drilldown-dsbn.md)
![Đối chiếu E2E 3 phiên bản 3.25.0713.0 vs lỗi 658 vs sau fix 629](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-181/202612131115-debug-image-register-luotkham-bs-doi-chieu-3ban.png)
![Lưới FrmLuotKhamTheoBacSi sau fix hiển thị 14 cột link xanh](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-181/202612131115-debug-image-register-luotkham-bs-link-xanh.png)
![Bấm link Tổng số = 72 mở đúng 72/72 bệnh nhân, BN BANT chỉ xuất hiện 1 dòng](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-181/202612131115-debug-image-register-luotkham-bs-drilldown-tong-72.png)
![Bấm link phân loại con Nam = 10 mở đúng 10/10 bệnh nhân Nam](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-181/202612131115-debug-image-register-luotkham-bs-drilldown-nam-10.png)
![Kiểm chứng chế độ Tài khoản thực hiện + Nhóm theo ngày mở đúng 9/9 bệnh nhân](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-181/202612131115-debug-image-register-luotkham-bs-drilldown-thuchien-nhomngay.png)

## [v.3.26.1213.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612131-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói bản cập nhật tích hợp `XtraRPT v.3.26.1213.1` & `DH.ChuKySo v.24.26.1213.1` cho phân hệ Báo cáo (`Reports` / `Reports.exe`), hỗ trợ ký số báo cáo/biểu mẫu XtraReport song song SoftDream (`loai = 0`) và Viettel MySign (`loai = 1`) với khung chữ ký 1:1 theo `XRLabel <<SIGN>>` (timeout `120s`).
- 🐛: Khắc phục lỗi hardcode `["loai"] = 0` trong luồng QT10 `kyTheoQuyTrinh` trên `XtraRPT` (đọc động `loai` từ `current.dmcts`), chuyển `MessageBox.Show` sang `XMsgBox` trên `DH.ChuKySo`, và đồng bộ bản vá `TOLAPTRINH#177` chống `read ECONNRESET` trên dịch vụ ký số.
- ☑: [hdhiswork/YEUCAU#1104](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1104) | [hdhiswork/TOLAPTRINH#177](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/177) | [PR C# #575](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/575) | [PR NodeJS #11](https://i.dh-his.com/code-dh-hospital/dh-javascript-sources/pulls/11)
- 📗: Không thay đổi cấu trúc CSDL (0 DDL); dùng chung `cks.url = http://<server>:8440` và `current.dmcts` (`COALESCE(loai, 0)`). Thực hiện theo mô tả [Tích hợp chữ ký số Viettel MySign & tối ưu dịch vụ ký số chung](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-yeucau-1104-tich-hop-cks-viettel-mysign.md).
- 📕: Ký số báo cáo/biểu mẫu XtraReport trên `Reports.exe` hỗ trợ song song SoftDream và Viettel MySign chuẩn 1:1 kích thước khung `<<SIGN>>`.
![Ký số trực tiếp trên Web DH-EMR và xác thực Viettel-CA 1/1](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1104/debug-image-emrweb-hoso-kyso-viettel-live.png)

## [v.3.26.1213.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612130-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.ThongTinKSK] Phát hành đồng bộ `Reports.exe` bổ sung checkbox `Để trống ngày điều trị ngoại trú (NGOAITRU_TUNGAY, NGOAITRU_DENNGAY) cho hồ sơ BANT` (mặc định chưa tick) ngay phía trên lưới tab `Giấy ra viện` (CT03) trong màn hình `Xuất và gửi dữ liệu theo Công văn 3220/BHXH-CNTT` (`FrmCV3220`), xử lý hoàn toàn ở tầng C# (snapshot RAM, 0 SQL gọi lại, bảo toàn 100% hồ sơ Nội trú và xuất XML CT03 khớp 100%).
- 🐛: Bảo toàn 100% hành vi mặc định cho mọi đơn vị cũ khi chưa tick; khi tick xóa trắng `ngoaitru_tungay`/`ngoaitru_denngay` cho các hồ sơ BANT cả khi tick trước hoặc sau khi bấm `Xem`, khi bỏ tick khôi phục lại giá trị gốc tức thì.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1059
- 📗: Không thay đổi DDL/DML CSDL (0 DDL runtime, 0 sửa SQL). Tài liệu đặc tả DH-02: [Mo-ta-yeucau-1059-cv3220-giay-ra-vien-bant-de-trong-ngoaitru-tungay-denngay.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-yeucau-1059-cv3220-giay-ra-vien-bant-de-trong-ngoaitru-tungay-denngay.md)
- 📕: Đã kiểm chứng Build Release 0 errors (`DH.ThongTinKSK.dll`, `Reports.exe`), Unit/Regression Test 27/27 PASS và E2E đầy đủ 5 ảnh S3:
![Ảnh 1 — Mặc định chưa tick checkbox](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1059/202612130346-debug-image-reports-frmcv3220-ct03-01-chuatick-bant-1059.png)
![Ảnh 2 — Đã tick checkbox để trống cho BANT](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1059/202612130346-debug-image-reports-frmcv3220-ct03-02-datick-bant-trong-1059.png)
![Ảnh 3 — Đối chứng hồ sơ Nội trú không bị ảnh hưởng](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1059/202612130346-debug-image-reports-frmcv3220-ct03-03-datick-doichung-noitru-1059.png)
![Ảnh 4 — Đối chiếu XML CT03 trước và sau khi tick](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1059/202612130346-debug-image-reports-frmcv3220-ct03-04-xml3220-truoc-sau-1059.png)
![Ảnh 5 — So sánh Trái Chưa tick vs Phải Đã tick](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1059/202612130346-debug-image-reports-frmcv3220-ct03-05-sosanh-trai-phai-1059.png)

## [v.3.26.1212.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612124-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612124-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612124-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Reports, Statistics, OTH.XForms.v.1.0, OTH.Adapter] Khắc phục BLOCKER #60048 trên `Reports.exe` V1 (`Statistics.Forms.Main.FrmReports` & `FrmBenhLay`): truyền đủ `ClsInfoReports.strUserName` + cờ Admin sang `RuleEcds.OpenManager(...)`, giữ overload 5 tham số tương thích nhị phân, cập nhật lưới Tab 1 theo `payload_draft` sau Lưu tạm HIS và fix `_isDirty` trên `XFrmEcdsCaseEditor`.
- 🐛: Khắc phục triệt để crash `MissingMethodException` khi mở Liên thông Bệnh truyền nhiễm (eCDS) từ menu `FrmReports` V1 và nút trên `FrmBenhLay`; chuẩn hóa full URL tài liệu đặc tả trong `docs/README.md`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/863
- 📗: Không tạo bảng mới; tái sử dụng `current.coderun` và `current.uuid_state`. Mô tả: [Mo-ta-yeucau-863-lien-thong-benh-truyen-nhiem-ecds.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BAOCAO/Mo-ta-yeucau-863-lien-thong-benh-truyen-nhiem-ecds.md).
- 📕: Reports -> Bệnh lây - Bệnh quan trọng -> Liên thông Bệnh truyền nhiễm (eCDS) (hoặc mở nhanh từ `FrmBenhLay`).
![Menu Liên thông Bệnh truyền nhiễm (eCDS) trên Reports](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-reports-frmmain2-menu-ecds.jpg)
![XFrmEcdsManager trên Reports - Tab 1: Danh sách ca bệnh & Gửi eCDS](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-reports-xfrmecdsmanager-tab1-danh-sach-ca-benh.png)
![XFrmEcdsManager trên Reports - Tab 2: Đồng bộ Danh mục eCDS](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-reports-xfrmecdsmanager-tab2-dong-bo-danh-muc.jpg)
![XFrmEcdsManager trên Reports - Tab 3: Lịch sử gửi & Nhật ký JSON](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-reports-xfrmecdsmanager-tab3-lich-su-json.png)
- ✨: [OTH.Entity, OTH.Adapter, OTH.XForms.v.1.0] Phát hành đồng bộ `Reports.exe` hỗ trợ cấu hình con thuộc `XML07` (`HasExportXML07_BANT_TheoNgay`, `HasExportXML07_BANT_TheoDot`) trên các chức năng kiểm tra/xuất báo cáo XML4750.
- 🐛: Giữ nguyên 100% cấu hình cũ và dữ liệu các bảng XML01..XML06, XML08..XML15.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1107
- 📗: Không thay đổi DDL/DML CSDL (0 DDL runtime). Tài liệu đặc tả DH-02: [Mo-ta-yeucau-1107-cau-hinh-xml07-bant.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-yeucau-1107-cau-hinh-xml07-bant.md)
- 📕: Xem chi tiết thao tác cấu hình và đối chứng E2E trong tài liệu DH-02.
![XFrmOptionBHXH — Chế độ Xem tương thích ngược JSON cũ (2 option con thụt lề mặc định True, khóa ReadOnly & mờ khi XML07 cha tắt)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmoptionbhxh-xml07-bant-default-view-1107.png)
![XFrmOptionBHXH — Chế độ Sửa bật XML07 cha & tắt riêng 2 option con BANT theo ngày / theo đợt](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmoptionbhxh-xml07-edit-bant-off-1107.png)
![XFrmBKXuatXML4750 — Hồ sơ BANT không sinh XML7 (tab XML07 trống, các bảng XML còn lại bất biến 100%)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmbkxuatxml4750-bant-no-xml7-1107.png)
![XFrmBKXuatXML4750 — Hồ sơ Bệnh án Nội trú vẫn sinh đầy đủ XML7 (CHI_TIEU_DU_LIEU_GIAY_RA_VIEN)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmbkxuatxml4750-noitru-has-xml7-1107.png)

## [v.3.26.1212.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612123-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612123-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612123-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Entity, OTH.Adapter, OTH.XForms.v.1.0] Phát hành đồng bộ `Reports.exe` hỗ trợ cấu hình con thuộc `XML07` (`HasExportXML07_BANT_TheoNgay`, `HasExportXML07_BANT_TheoDot`) trên các chức năng kiểm tra/xuất báo cáo XML4750.
- 🐛: Giữ nguyên 100% cấu hình cũ và dữ liệu các bảng XML01..XML06, XML08..XML15.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1107
- 📗: Không thay đổi DDL/DML CSDL (0 DDL runtime). Tài liệu đặc tả DH-02: [Mo-ta-yeucau-1107-cau-hinh-xml07-bant.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-yeucau-1107-cau-hinh-xml07-bant.md)
- 📕: Xem chi tiết thao tác cấu hình và đối chứng E2E trong tài liệu DH-02.
![XFrmOptionBHXH — Chế độ Xem tương thích ngược JSON cũ (2 option con thụt lề mặc định True, khóa ReadOnly & mờ khi XML07 cha tắt)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmoptionbhxh-xml07-bant-default-view-1107.png)
![XFrmOptionBHXH — Chế độ Sửa bật XML07 cha & tắt riêng 2 option con BANT theo ngày / theo đợt](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmoptionbhxh-xml07-edit-bant-off-1107.png)
![XFrmBKXuatXML4750 — Hồ sơ BANT không sinh XML7 (tab XML07 trống, các bảng XML còn lại bất biến 100%)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmbkxuatxml4750-bant-no-xml7-1107.png)
![XFrmBKXuatXML4750 — Hồ sơ Bệnh án Nội trú vẫn sinh đầy đủ XML7 (CHI_TIEU_DU_LIEU_GIAY_RA_VIEN)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmbkxuatxml4750-noitru-has-xml7-1107.png)

## [v.3.26.1212.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612122-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612122-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612122-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Statistics, DH.ThongTinKSK, OTH.XForms.v.1.0, OTH.Adapter] Bổ sung menu `Đồng bộ GCS/GBT về Kho dữ liệu SYT TP.HCM` trong nhóm Đề án 06 trên `FrmReports` và đồng bộ nút `[Gửi SYT HCM]` trên thanh `cbButton` của `FrmGiayChungSinh`, `FrmGiayBaoTu`; loại bỏ xử lý ECDS thừa khỏi `FrmMain2`.
- 🐛: Không ảnh hưởng luồng ký số XML BHXH hiện có.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1099
- 📗: Sử dụng chung bảng `current.uuid_state` (tiền tố `syncsythcm`). Mô tả: [Mo-ta-yeucau-1099-lien-thong-gcs-gbt-kho-du-lieu-syt-hcm.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHO-DU-LIEU-SYT-HCM/Mo-ta-yeucau-1099-lien-thong-gcs-gbt-kho-du-lieu-syt-hcm.md).
- 📕: Báo cáo -> Tiện ích -> Gửi dữ liệu Đề án 06 -> Đồng bộ GCS/GBT về Kho dữ liệu SYT TP.HCM / FrmGiayChungSinh / FrmGiayBaoTu.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1099/debug-image-reports-frmgiaychungsinh-guisythcm-thanhcong.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1099/debug-image-reports-frmgiaybaotu-nut-guisythcm.jpg)

## [v.3.26.1212.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612121-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Reports, OTH.XForms.v.1.0, OTH.Adapter] Tổng hợp sửa lỗi review #59692 & kiểm thử E2E #59889 cho Liên thông Bệnh truyền nhiễm (eCDS): truyền tài khoản HIS + cờ Admin từ `FrmMain2` & `FrmBenhLay.OpenEcdsHandler` sang `XFrmEcdsManager`, bổ sung nút `Cấu hình eCDS` (Admin-only), nạp lịch sử Tab 3 on-demand, hoàn thiện Tab 5 Sốt rét và đồng bộ danh mục bất đồng bộ.
- 🐛: Khắc phục crash `InvalidCastException` (`smallint` `uuid_state.state`), lệch index `_cboLoaiDt`, bind `_lueXaQuanLy` sang `CatDonVi`, `PhuongPhapPhatHienSotRet` (`1`/`2`), fallback `NgayRaVien` tử vong `ravien = 0`, `NULLIF` `dmdantoc.ma4750`, tối ưu `LookupPatientByKeyword` và xuất `.csv` UTF-8.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/863
- 📗: Không tạo bảng mới; tái sử dụng `current.coderun` và `current.uuid_state`. Mô tả: [Mo-ta-yeucau-863-lien-thong-benh-truyen-nhiem-ecds.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BAOCAO/Mo-ta-yeucau-863-lien-thong-benh-truyen-nhiem-ecds.md).
- 📕: Reports -> Bệnh lây - Bệnh quan trọng -> Liên thông Bệnh truyền nhiễm (eCDS) (hoặc mở nhanh từ `FrmBenhLay`).
![Menu Liên thông Bệnh truyền nhiễm (eCDS) trên Reports](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-reports-frmmain2-menu-ecds.jpg)
![XFrmEcdsManager trên Reports - Tab 1: Danh sách ca bệnh & Gửi eCDS](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-reports-xfrmecdsmanager-tab1-danh-sach-ca-benh.png)
![XFrmEcdsManager trên Reports - Tab 2: Đồng bộ Danh mục eCDS](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-reports-xfrmecdsmanager-tab2-dong-bo-danh-muc.jpg)
![XFrmEcdsManager trên Reports - Tab 3: Lịch sử gửi & Nhật ký JSON](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-reports-xfrmecdsmanager-tab3-lich-su-json.png)

## [v.3.26.1212.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612120-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Reports, OTH.XForms.v.1.0, OTH.Adapter] Tổng hợp sửa lỗi review #59692 & kiểm thử E2E #59889 cho Liên thông Bệnh truyền nhiễm (eCDS): truyền tài khoản HIS + cờ Admin từ `FrmMain2` & `FrmBenhLay.OpenEcdsHandler` sang `XFrmEcdsManager`, bổ sung nút `Cấu hình eCDS` (Admin-only), nạp lịch sử Tab 3 on-demand, hoàn thiện Tab 5 Sốt rét và đồng bộ danh mục bất đồng bộ.
- 🐛: Khắc phục crash `InvalidCastException` (`smallint` `uuid_state.state`), lệch index `_cboLoaiDt`, bind `_lueXaQuanLy` sang `CatDonVi`, `PhuongPhapPhatHienSotRet` (`1`/`2`), fallback `NgayRaVien` tử vong `ravien = 0`, `NULLIF` `dmdantoc.ma4750`, tối ưu `LookupPatientByKeyword` và xuất `.csv` UTF-8.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/863
- 📗: Không tạo bảng mới; tái sử dụng `current.coderun` và `current.uuid_state`. Mô tả: [Mo-ta-yeucau-863-lien-thong-benh-truyen-nhiem-ecds.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BAOCAO/Mo-ta-yeucau-863-lien-thong-benh-truyen-nhiem-ecds.md).
- 📕: Reports -> Bệnh lây - Bệnh quan trọng -> Liên thông Bệnh truyền nhiễm (eCDS) (hoặc mở nhanh từ `FrmBenhLay`).
![Menu Liên thông Bệnh truyền nhiễm (eCDS) trên Reports](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-reports-frmmain2-menu-ecds.jpg)
![XFrmEcdsManager trên Reports - Tab 1: Danh sách ca bệnh & Gửi eCDS](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-reports-xfrmecdsmanager-tab1-danh-sach-ca-benh.png)
![XFrmEcdsManager trên Reports - Tab 2: Đồng bộ Danh mục eCDS](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-reports-xfrmecdsmanager-tab2-dong-bo-danh-muc.jpg)
![XFrmEcdsManager trên Reports - Tab 3: Lịch sử gửi & Nhật ký JSON](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-reports-xfrmecdsmanager-tab3-lich-su-json.png)

## [v.3.26.1211.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612112-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612112-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612112-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Entity.v.1.0, DataHelper, OTH.Adapter, OTH.XForms.v.1.0, Statistics.General, Statistics, Reports] Triển khai chức năng Liên thông dữ liệu Bệnh truyền nhiễm lên hệ thống eCDS (QĐ 4039/QĐ-BYT, API `/api/fast/v1`): bổ sung mục `bcLienThongECDS` (*Liên thông Bệnh truyền nhiễm (eCDS)*) trong tab *Bệnh lây - Bệnh quan trọng* (`FrmMain2`), gán `FrmBenhLay.OpenEcdsHandler`, hỗ trợ 2 môi trường độc lập (Đào tạo / Chính thức), đồng bộ danh mục nén cục bộ (`%ProgramData%\binOTH\ecds_cache\{env}\*.json.gz`), lọc ngoại trú + nội trú + ca nhập tay, kiểm tra kết nối và gửi hàng loạt.
- 🐛: Ánh xạ chuẩn `camelCase` theo `/api/fast/v1`, chuẩn hóa `dmdantoc.ma4750`, ánh xạ `maNgheNghiep` sang mã chuỗi eCDS và chỉ dùng `dmxa4750.maxa2cap`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/863
- 📗: Không tạo bảng mới; tái sử dụng `current.coderun` (`EOptionECDS`) và `current.uuid_state` (`syncecds_*`), đăng ký quyền menu `07BL116`. Mô tả: [Mo-ta-yeucau-863-lien-thong-benh-truyen-nhiem-ecds.md](../../Mo-ta-he-thong/BAOCAO/Mo-ta-yeucau-863-lien-thong-benh-truyen-nhiem-ecds.md).
- 📕: Reports -> Bệnh lây - Bệnh quan trọng -> Liên thông Bệnh truyền nhiễm (eCDS) (hoặc mở nhanh từ `FrmBenhLay`). Cấu hình kết nối nằm tại `HosAdmin` -> Công cụ hỗ trợ.
![Menu Liên thông Bệnh truyền nhiễm (eCDS) trên Reports](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-reports-frmmain2-menu-ecds.jpg)
![XFrmEcdsManager trên Reports - Tab 1: Danh sách ca bệnh & Gửi eCDS](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-reports-xfrmecdsmanager-tab1-danh-sach-ca-benh.png)
![XFrmEcdsManager trên Reports - Tab 2: Đồng bộ Danh mục eCDS](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-reports-xfrmecdsmanager-tab2-dong-bo-danh-muc.jpg)
![XFrmEcdsManager trên Reports - Tab 3: Lịch sử gửi & Nhật ký JSON](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-reports-xfrmecdsmanager-tab3-lich-su-json.png)

## [v.3.26.1211.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612111-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tổng hợp sửa lỗi rà soát QĐ 3556/4750: bảo vệ ClsCommon.AddFileIfHasData khi dt12 == null; bổ sung MA_LK cho XML12 & mở tab Bảng 12 trên FrmQD3176/FrmQD130; áp dụng V_QD3556_DIEN_BIEN_LS cho XML5; kiểm tra thêm xml130.bang1.t_vtyt tại XmlSchemaGuard3556.
- 🐛: Khắc phục crash NullReferenceException khi dt12 == null, lỗi đổ nhầm MA_DINH_CHI_THAI = "1" cho hồ sơ SKSS không phải phá thai (FrmThongTinSKSS, XML07, XML11), thứ tự ưu tiên XML4750_GIAY_CHUYEN_TUYEN và mặc định XML4750_PP_DIEU_TRI ngoại trú ("Nội khoa").
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167#issuecomment-57096 (hdhiswork/TOLAPTRINH#167)
- 📗: Không phát sinh bảng/cột mới (yêu cầu đã chạy script QĐ 3556 trong mô tả). Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: Reports -> Xuất dữ liệu theo QĐ 3176 / QĐ 130 (xem tab Bảng 12, xuất XML130/3556/4750) và các luồng liên quan SKSS/XML chạy ổn định.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-reports-frmqd3176-bang11-bang12-qd3556.jpg)
- ✨: [Statistics.HealthInsurance] XML4210: thuốc / vật tư có tỷ lệ thanh toán 50%, 80% đưa phần ngoài tỷ lệ vào BN tự trả (`t_bntt`), không vào BN cùng chi trả.
- 🐛: [Statistics.HealthInsurance] Sửa lỗi XML4210 thuốc tỷ lệ 50% lấy phần BN tự trả vào cột `t_bncct`, đối soát XML130 báo màu vàng: `FrmQD4210.addAutoIncrementColumnSTT` chỉ áp `t_bncct = thanh_tien - t_bhtt` (LOI#234) cho dịch vụ kỹ thuật.
- ☑: [hdhiswork/LOI#1109](https://i.dh-his.com/hdhiswork/LOI/issues/1109)
- 📗: Không thay đổi CSDL, không thêm tham số. Mô tả: [Mo-ta-loi-1109-xml4210-thuoc-vattu-tyle-50-80-bn-tu-tra.md](../../Mo-ta-he-thong/XML4210/Mo-ta-loi-1109-xml4210-thuoc-vattu-tyle-50-80-bn-tu-tra.md)
- 📕: Reports -> Xuất dữ liệu theo QĐ 4210 -> Xem: thuốc tỷ lệ 50% có `t_bncct` = 0, `t_bntt` = phần ngoài tỷ lệ; Kiểm tra và cập nhật hồ sơ XML130 không còn màu vàng.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1109/debug-image-reports-frmqd4210-bang2-thuoc-tyle50.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1109/debug-image-reports-frmcheck4210-130-hople.png)
- ✨: [DataHelper, Statistics.HealthInsurance] XML4210: bệnh nhân trái tuyến được hưởng cùng tuyến (`tuyen = 0, tuyenxml = 1`) giữ nguyên phần cùng chi trả (`t_bncct`) theo tỷ lệ hưởng trên thẻ, không áp dụng quy tắc trái tuyến QĐ 1677 (`bncct = 0`) / Stent 2 (`40/60`).
- 🐛: [DataHelper, Statistics.HealthInsurance] Sửa lỗi XML4210 lấy sai số tiền bệnh nhân cùng chi trả (`t_bncct = 0`) cho bệnh nhân trái tuyến hưởng cùng tuyến (`tuyen = 0, tuyenxml = 1`, `ma_lydo_vvien = "3"`): đồng bộ cờ `!laTraiTuyenHuongCungTuyen` tại `FrmQD4210.addAutoIncrementColumnSTT` và `Xml4210Adapter.getXML2_3` (cùng 8 điểm gọi).
- ☑: [hdhiswork/LOI#1107](https://i.dh-his.com/hdhiswork/LOI/issues/1107)
- 📗: Không thay đổi cấu trúc CSDL, không thêm tham số. Mô tả: [Mo-ta-loi-1107-xml4210-bn-trai-tuyen-huong-cung-tuyen-t-bncct.md](../../Mo-ta-he-thong/XML4210/Mo-ta-loi-1107-xml4210-bn-trai-tuyen-huong-cung-tuyen-t-bncct.md)
- 📕: Reports -> Xuất dữ liệu theo QĐ 4210 -> Xem -> Kiểm tra và cập nhật hồ sơ XML130: bệnh nhân `tuyen = 0, tuyenxml = 1` hiển thị đúng `t_bncct` và đối soát XML130 khớp 100%.
![Đối soát XML130 BN 2026033650 sau sửa](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1107/debug-image-reports-frmcheck4210-130-sau.png)
![Đối soát XML130 5 hồ sơ sau sửa](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1107/debug-image-reports-frmcheck4210-130-danhsach-sau.png)
- ✨: [DH.ThongTinKSK, OTH.Adapter, DanhMucV2] Xuất và gửi dữ liệu theo Công văn 3220 (`FrmCV3220`): bổ sung 3 `CheckEdit` Radio tự loại trừ (`ckDagui`, `ckChuagui`, `ckTatca`, mặc định `ckTatca`) lọc hồ sơ đã gửi / chưa gửi theo từng tab đang thao tác; chuyển cột `thu_truong_dvi` về kiểu text read-only chỉ chọn qua `F2` / `Enter` / `DoubleClick` mở `DanhMucV2.FrmChonV1` lọc Ban Giám Đốc (`is_bgd = true`) hoặc xóa trắng bằng `Delete`, đồng bộ lấy họ tên không chức danh (`holot_thuan + ten`).
- 🐛: Ngăn xóa bớt hoặc sửa tay làm sai tên cột `thu_truong_dvi` trước khi ký gửi XML; đồng bộ `chkChonTatCa` và cập nhật trạng thái `dagui` ngay sau khi gửi thành công trên danh sách đang lọc.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1019 | https://i.dh-his.com/hdhiswork/YEUCAU/issues/1033
- 📗: `current.bnnoitru` (`manv_daidien_giayravien`), `current.psxml3220`. Mô tả: [Mo-ta-Chon-truong-khoa-dai-dien-va-loc-ho-so-cv3220.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-Chon-truong-khoa-dai-dien-va-loc-ho-so-cv3220.md)
- 📕: Reports -> Tiện ích -> Gửi dữ liệu CV 3220 -> chọn Tình trạng gửi (`Tất cả` / `Chưa gửi` / `Đã gửi`) để lọc theo tab; bấm `Chỉnh`, chọn ô `thu_truong_dvi`, nhấn `F2` / `Enter` / double-click để chọn hoặc `Delete` để xóa trắng.
![](https://i.vgy.me/sINcwS.png)
- ✨: [OTH.Entity.v.1.0, DataHelper, OTH.Adapter, OTH.XForms.v.1.0, Statistics.General, Statistics, Reports] Triển khai chức năng Liên thông dữ liệu Bệnh truyền nhiễm lên hệ thống eCDS (QĐ 4039/QĐ-BYT, API `/api/fast/v1`): bổ sung mục `bcLienThongECDS` (*Liên thông Bệnh truyền nhiễm (eCDS)*) trong tab *Bệnh lây - Bệnh quan trọng* (`FrmMain2`), gán `FrmBenhLay.OpenEcdsHandler`, hỗ trợ 2 môi trường độc lập (Đào tạo / Chính thức), đồng bộ danh mục nén cục bộ (`%ProgramData%\binOTH\ecds_cache\{env}\*.json.gz`), lọc ngoại trú + nội trú + ca nhập tay, kiểm tra kết nối và gửi hàng loạt.
- 🐛: Ánh xạ chuẩn `camelCase` theo `/api/fast/v1`, chuẩn hóa `dmdantoc.ma4750`, ánh xạ `maNgheNghiep` sang mã chuỗi eCDS và chỉ dùng `dmxa4750.maxa2cap`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/863
- 📗: Không tạo bảng mới; tái sử dụng `current.coderun` (`EOptionECDS`) và `current.uuid_state` (`syncecds_*`), đăng ký quyền menu `07BL116`. Mô tả: [Mo-ta-yeucau-863-lien-thong-benh-truyen-nhiem-ecds.md](../../Mo-ta-he-thong/BAOCAO/Mo-ta-yeucau-863-lien-thong-benh-truyen-nhiem-ecds.md).
- 📕: Reports -> Bệnh lây - Bệnh quan trọng -> Liên thông Bệnh truyền nhiễm (eCDS) (hoặc mở nhanh từ `FrmBenhLay`). Cấu hình kết nối nằm tại `HosAdmin` -> Công cụ hỗ trợ.
![Menu Liên thông Bệnh truyền nhiễm (eCDS) trên Reports](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-reports-frmmain2-menu-ecds.jpg)
![XFrmEcdsManager trên Reports - Tab 1: Danh sách ca bệnh & Gửi eCDS](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-reports-xfrmecdsmanager-tab1-danh-sach-ca-benh.png)
![XFrmEcdsManager trên Reports - Tab 2: Đồng bộ Danh mục eCDS](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-reports-xfrmecdsmanager-tab2-dong-bo-danh-muc.jpg)
![XFrmEcdsManager trên Reports - Tab 3: Lịch sử gửi & Nhật ký JSON](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-reports-xfrmecdsmanager-tab3-lich-su-json.png)

## [v.3.26.1211.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612110-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.ThongTinKSK] Bổ sung tham số hệ thống `bhxh.lay_sobhxh_theo_cccd` (mặc định `"0"` — không áp dụng) hỗ trợ lấy số BHXH theo thứ tự ưu tiên `1. Số BHXH (dmbenhnhan.bhxh 10|12 số) -> 2. Số CCCD 12 số (loại trừ CMND 9 số & Hộ chiếu) -> 3. Số thẻ BHYT (trừ thẻ KT)` trên toàn bộ 7 mẫu Gửi dữ liệu Công văn 3220 (`FrmCV3220`) và Gửi Giấy chứng sinh theo Đề án 06 / CV 3220 (`FrmGiayChungSinh`). Khi tham số = `"0"`, giữ nguyên 100% hành vi gốc; khi = `"1"`, chỉ thay đổi duy nhất trường `ma_bhxh`, toàn bộ dữ liệu và thẻ XML khác bất biến 100%.
- 🐛: [DH.ThongTinKSK] Khắc phục cắt cụt thẻ BHYT 17 ký tự trên `FrmGiayChungSinh` khi bật tham số và bảo toàn `sobhxh` người dùng chủ động gõ tay khác đuôi cắt mặc định từ thẻ trên tab CT06/CT07.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1112
- 📗: Không thay đổi cấu trúc bảng (0 DDL). Bổ sung dòng tham số `bhxh.lay_sobhxh_theo_cccd` (`giatri = '0'`, `loai = '1'`, `module = '0'`) trong `current.system`. Thực hiện theo mô tả: [PHIẾU MÔ TẢ THAY ĐỔI HỆ THỐNG - LẤY SỐ BHXH THEO SỐ CCCD](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-lay-so-bhxh-theo-so-cccd-cv3220-gcs-nghiom.md) và [HƯỚNG DẪN SỬ DỤNG](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Huong-dan-su-dung-lay-so-bhxh-theo-so-cccd.md).
- 📕: `Reports` -> `Tiện ích` -> `Gửi dữ liệu Công văn 3220/BHXH-CNTT` (7 tab) & `Gửi dữ liệu Đề án 06` -> `Giấy chứng sinh`: bật `bhxh.lay_sobhxh_theo_cccd = 1` trong `HospitalAdmin` để áp dụng ưu tiên `Số BHXH -> CCCD 12 số -> Thẻ BHYT`; giữ `0` để duy trì mặc định.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1112/202612110857-debug-image-reports-frmcv3220-ct03-thamso-1.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1112/202612110857-debug-image-reports-frmcv3220-ct07-thamso-1.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1112/202612110857-debug-image-reports-frmgiaychungsinh-thamso-1.png)

## [v.3.26.1209.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ bộ thư viện QĐ 3556/QĐ-BYT & XML 130-4750 sau PR #508 (`Statistics.HealthInsurance v1.26.1208.2`, `OTH.Adapter v1.26.1209.1`, `OTH.Entity v1.26.1209.0`): đồng bộ cơ chế `giuTran6TLCS` & bảo toàn `t_bhtt_gdv` trên cả `FrmQD130` và `FrmQD3176`, đồng thời ẩn/rỗng `t_thuoc`, `t_vtyt` trên lưới `dgBang1` đối với hồ sơ xuất theo QĐ 3556 và làm sạch tiêu đề tab `Bảng 12`.
- 🐛: Khắc phục lệch dữ liệu giữa `FrmQD130` và `FrmQD3176` (`C3 / P1-4`: `FrmQD130` ghi đè sai `t_bhtt_gdv` và cả hai form ghi đè `t_thuoc`/`t_vtyt` trên hồ sơ QĐ 3556).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167#issuecomment-58044 (hdhiswork/TOLAPTRINH#167)
- 📗: Không phát sinh bảng/cột mới tại module EXE. Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: `Reports.exe` -> Xuất dữ liệu theo QĐ 3176/3556 (`FrmQD3176`) & QĐ 130/4750 (`FrmQD130`): kiểm tra tab `Bảng 12`, cột `t_bhtt_gdv`, `t_thuoc`, `t_vtyt` khi lọc `Trong phạm vi BHYT` (`optBHYT`) và xuất XML 3556/4750.

## [v.3.26.1207.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612071-NasDHSolutions.json)</sup></sup></sub>
- ✨: Build và phát hành đồng bộ `Reports.exe` với bộ thư viện QĐ 3556 mới (`OTH.Entity`, `DH.PublicCLS`, `OTH.Adapter`, `Statistics.HealthInsurance`).
- 🐛: Không.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167
- 📗: Không thay đổi cấu trúc CSDL. Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: `Reports.exe` đồng bộ phiên bản DLL QĐ 3556 mới nhất (`FrmQD3176`, `FrmQD130`, `FrmCheck4210_130`).

## [v.3.26.1207.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tổng hợp sửa lỗi rà soát QĐ 3556/4750: bảo vệ ClsCommon.AddFileIfHasData khi dt12 == null; bổ sung MA_LK cho XML12 & mở tab Bảng 12 trên FrmQD3176/FrmQD130; áp dụng V_QD3556_DIEN_BIEN_LS cho XML5; kiểm tra thêm xml130.bang1.t_vtyt tại XmlSchemaGuard3556.
- 🐛: Khắc phục crash NullReferenceException khi dt12 == null, lỗi đổ nhầm MA_DINH_CHI_THAI = "1" cho hồ sơ SKSS không phải phá thai (FrmThongTinSKSS, XML07, XML11), thứ tự ưu tiên XML4750_GIAY_CHUYEN_TUYEN và mặc định XML4750_PP_DIEU_TRI ngoại trú ("Nội khoa").
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167#issuecomment-57096 (hdhiswork/TOLAPTRINH#167)
- 📗: Không phát sinh bảng/cột mới (yêu cầu đã chạy script QĐ 3556 trong mô tả). Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: Reports -> Xuất dữ liệu theo QĐ 3176 / QĐ 130 (xem tab Bảng 12, xuất XML130/3556/4750) và các luồng liên quan SKSS/XML chạy ổn định.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-reports-frmqd3176-bang11-bang12-qd3556.jpg)
- ✨: [Statistics.HealthInsurance] XML4210: thuốc / vật tư có tỷ lệ thanh toán 50%, 80% đưa phần ngoài tỷ lệ vào BN tự trả (`t_bntt`), không vào BN cùng chi trả.
- 🐛: [Statistics.HealthInsurance] Sửa lỗi XML4210 thuốc tỷ lệ 50% lấy phần BN tự trả vào cột `t_bncct`, đối soát XML130 báo màu vàng: `FrmQD4210.addAutoIncrementColumnSTT` chỉ áp `t_bncct = thanh_tien - t_bhtt` (LOI#234) cho dịch vụ kỹ thuật.
- ☑: [hdhiswork/LOI#1109](https://i.dh-his.com/hdhiswork/LOI/issues/1109)
- 📗: Không thay đổi CSDL, không thêm tham số. Mô tả: [Mo-ta-loi-1109-xml4210-thuoc-vattu-tyle-50-80-bn-tu-tra.md](../../Mo-ta-he-thong/XML4210/Mo-ta-loi-1109-xml4210-thuoc-vattu-tyle-50-80-bn-tu-tra.md)
- 📕: Reports -> Xuất dữ liệu theo QĐ 4210 -> Xem: thuốc tỷ lệ 50% có `t_bncct` = 0, `t_bntt` = phần ngoài tỷ lệ; Kiểm tra và cập nhật hồ sơ XML130 không còn màu vàng.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1109/debug-image-reports-frmqd4210-bang2-thuoc-tyle50.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1109/debug-image-reports-frmcheck4210-130-hople.png)
- ✨: [DataHelper, Statistics.HealthInsurance] XML4210: bệnh nhân trái tuyến được hưởng cùng tuyến (`tuyen = 0, tuyenxml = 1`) giữ nguyên phần cùng chi trả (`t_bncct`) theo tỷ lệ hưởng trên thẻ, không áp dụng quy tắc trái tuyến QĐ 1677 (`bncct = 0`) / Stent 2 (`40/60`).
- 🐛: [DataHelper, Statistics.HealthInsurance] Sửa lỗi XML4210 lấy sai số tiền bệnh nhân cùng chi trả (`t_bncct = 0`) cho bệnh nhân trái tuyến hưởng cùng tuyến (`tuyen = 0, tuyenxml = 1`, `ma_lydo_vvien = "3"`): đồng bộ cờ `!laTraiTuyenHuongCungTuyen` tại `FrmQD4210.addAutoIncrementColumnSTT` và `Xml4210Adapter.getXML2_3` (cùng 8 điểm gọi).
- ☑: [hdhiswork/LOI#1107](https://i.dh-his.com/hdhiswork/LOI/issues/1107)
- 📗: Không thay đổi cấu trúc CSDL, không thêm tham số. Mô tả: [Mo-ta-loi-1107-xml4210-bn-trai-tuyen-huong-cung-tuyen-t-bncct.md](../../Mo-ta-he-thong/XML4210/Mo-ta-loi-1107-xml4210-bn-trai-tuyen-huong-cung-tuyen-t-bncct.md)
- 📕: Reports -> Xuất dữ liệu theo QĐ 4210 -> Xem -> Kiểm tra và cập nhật hồ sơ XML130: bệnh nhân `tuyen = 0, tuyenxml = 1` hiển thị đúng `t_bncct` và đối soát XML130 khớp 100%.
![Đối soát XML130 BN 2026033650 sau sửa](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1107/debug-image-reports-frmcheck4210-130-sau.png)
![Đối soát XML130 5 hồ sơ sau sửa](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1107/debug-image-reports-frmcheck4210-130-danhsach-sau.png)
- ✨: [DH.ThongTinKSK, OTH.Adapter, DanhMucV2] Xuất và gửi dữ liệu theo Công văn 3220 (`FrmCV3220`): bổ sung 3 `CheckEdit` Radio tự loại trừ (`ckDagui`, `ckChuagui`, `ckTatca`, mặc định `ckTatca`) lọc hồ sơ đã gửi / chưa gửi theo từng tab đang thao tác; chuyển cột `thu_truong_dvi` về kiểu text read-only chỉ chọn qua `F2` / `Enter` / `DoubleClick` mở `DanhMucV2.FrmChonV1` lọc Ban Giám Đốc (`is_bgd = true`) hoặc xóa trắng bằng `Delete`, đồng bộ lấy họ tên không chức danh (`holot_thuan + ten`).
- 🐛: Ngăn xóa bớt hoặc sửa tay làm sai tên cột `thu_truong_dvi` trước khi ký gửi XML; đồng bộ `chkChonTatCa` và cập nhật trạng thái `dagui` ngay sau khi gửi thành công trên danh sách đang lọc.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1019 | https://i.dh-his.com/hdhiswork/YEUCAU/issues/1033
- 📗: `current.bnnoitru` (`manv_daidien_giayravien`), `current.psxml3220`. Mô tả: [Mo-ta-Chon-truong-khoa-dai-dien-va-loc-ho-so-cv3220.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-Chon-truong-khoa-dai-dien-va-loc-ho-so-cv3220.md)
- 📕: Reports -> Tiện ích -> Gửi dữ liệu CV 3220 -> chọn Tình trạng gửi (`Tất cả` / `Chưa gửi` / `Đã gửi`) để lọc theo tab; bấm `Chỉnh`, chọn ô `thu_truong_dvi`, nhấn `F2` / `Enter` / double-click để chọn hoặc `Delete` để xóa trắng.
![](https://i.vgy.me/sINcwS.png)

## [v.3.26.1204.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32612040-NasDHSolutions.json)</sup></sup></sub>
- ✨: QĐ 3556/QĐ-BYT (Phát hành đồng bộ `Reports.exe` kèm `Statistics.dll`, `Statistics.HealthInsurance.dll`, `DataHelper.dll`, `DH.PublicCLS.dll`, `OTH.Adapter.dll`, `OTH.Entity.dll`): đổi nhãn menu `iQD3176` thành `"Xuất dữ liệu QĐ 3176 / 3556/QĐ-BYT"`, nhãn động trên `FrmQD3176` / `FrmQD130` / `FrmCheck4210_130`, bổ sung cột `CHUAN_XML`, `MA_BENH_KHAC`, `T_BNCCT_LK`, `NGAY_VAO_NOI_TRU`, hiển thị `MA_LOAI_KCB` / `MA_DOITUONG_KCB` nhiều mã (`01;02`, `01;03`, `2;...`), diễn biến lâm sàng Bảng 5, và xuất kèm XML12 (`GetBang12`).
- 🐛: Khắc phục lỗi truyền thiếu tham số `stMaLK` / `LoaiKCB()` khi gọi `GetBang12` và `Xml130Adapter.GetBang1` thiếu SELECT `ma_benh_khac`, `t_bncct_lk`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167
- 📗: Chạy script cập nhật cấu trúc CSDL QĐ 3556 trong mô tả trước khi bật QĐ 3556 (cột `CHUAN_XML` chỉ hiển thị trên lưới, không đưa vào Excel/XML). Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: `Reports.exe` -> BC tổng hợp -> Xuất dữ liệu QĐ 3176 / 3556/QĐ-BYT (xem lưới Bảng 1, Bảng 5, Bảng 7, kiểm tra `CHUAN_XML` và xuất XML).
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-reports-frmqd3176-luoibang1-qd3556.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-reports-frmreports-menuxuatxml31763556.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-reports-frmqd3176-bang1-mabenkhac-tbncctlk-chuanxml.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-reports-frmqd3176-bang1-madoituongkcb-ngayvaonoitru.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-reports-frmqd3176-bang1-maloaikcb-nhieuma.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-reports-frmqd3176-bang5-dienbienlamasang.jpg)

## [v.3.26.1127.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611270-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.ThongTinKSK, OTH.Adapter, DanhMucV2] Xuất và gửi dữ liệu theo Công văn 3220 (`FrmCV3220`): bổ sung 3 `CheckEdit` Radio tự loại trừ (`ckDagui`, `ckChuagui`, `ckTatca`, mặc định `ckTatca`) lọc hồ sơ đã gửi / chưa gửi theo từng tab đang thao tác; chuyển cột `thu_truong_dvi` về kiểu text read-only chỉ chọn qua `F2` / `Enter` / `DoubleClick` mở `DanhMucV2.FrmChonV1` lọc Ban Giám Đốc (`is_bgd = true`) hoặc xóa trắng bằng `Delete`, đồng bộ lấy họ tên không chức danh (`holot_thuan + ten`).
- 🐛: Ngăn xóa bớt hoặc sửa tay làm sai tên cột `thu_truong_dvi` trước khi ký gửi XML; đồng bộ `chkChonTatCa` và cập nhật trạng thái `dagui` ngay sau khi gửi thành công trên danh sách đang lọc.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1019 | https://i.dh-his.com/hdhiswork/YEUCAU/issues/1033
- 📗: `current.bnnoitru` (`manv_daidien_giayravien`), `current.psxml3220`. Mô tả: [Mo-ta-Chon-truong-khoa-dai-dien-va-loc-ho-so-cv3220.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-Chon-truong-khoa-dai-dien-va-loc-ho-so-cv3220.md)
- 📕: Reports -> Tiện ích -> Gửi dữ liệu CV 3220 -> chọn Tình trạng gửi (`Tất cả` / `Chưa gửi` / `Đã gửi`) để lọc theo tab; bấm `Chỉnh`, chọn ô `thu_truong_dvi`, nhấn `F2` / `Enter` / double-click để chọn hoặc `Delete` để xóa trắng.
![](https://i.vgy.me/sINcwS.png)

## [v.3.26.1126.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611262-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611262-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611262-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DataHelper, Statistics.HealthInsurance] XML4210: bệnh nhân trái tuyến được hưởng cùng tuyến (`tuyen = 0, tuyenxml = 1`) giữ nguyên phần cùng chi trả (`t_bncct`) theo tỷ lệ hưởng trên thẻ, không áp dụng quy tắc trái tuyến QĐ 1677 (`bncct = 0`) / Stent 2 (`40/60`).
- 🐛: [DataHelper, Statistics.HealthInsurance] Sửa lỗi XML4210 lấy sai số tiền bệnh nhân cùng chi trả (`t_bncct = 0`) cho bệnh nhân trái tuyến hưởng cùng tuyến (`tuyen = 0, tuyenxml = 1`, `ma_lydo_vvien = "3"`): đồng bộ cờ `!laTraiTuyenHuongCungTuyen` tại `FrmQD4210.addAutoIncrementColumnSTT` và `Xml4210Adapter.getXML2_3` (cùng 8 điểm gọi).
- ☑: [hdhiswork/LOI#1107](https://i.dh-his.com/hdhiswork/LOI/issues/1107)
- 📗: Không thay đổi cấu trúc CSDL, không thêm tham số. Mô tả: [Mo-ta-loi-1107-xml4210-bn-trai-tuyen-huong-cung-tuyen-t-bncct.md](../../Mo-ta-he-thong/XML4210/Mo-ta-loi-1107-xml4210-bn-trai-tuyen-huong-cung-tuyen-t-bncct.md)
- 📕: Reports -> Xuất dữ liệu theo QĐ 4210 -> Xem -> Kiểm tra và cập nhật hồ sơ XML130: bệnh nhân `tuyen = 0, tuyenxml = 1` hiển thị đúng `t_bncct` và đối soát XML130 khớp 100%.
![Đối soát XML130 BN 2026033650 sau sửa](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1107/debug-image-reports-frmcheck4210-130-sau.png)
![Đối soát XML130 5 hồ sơ sau sửa](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1107/debug-image-reports-frmcheck4210-130-danhsach-sau.png)

## [v.3.26.1126.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611261-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Statistics.HealthInsurance] XML4210: thuốc / vật tư có tỷ lệ thanh toán 50%, 80% đưa phần ngoài tỷ lệ vào BN tự trả (`t_bntt`), không vào BN cùng chi trả.
- 🐛: [Statistics.HealthInsurance] Sửa lỗi XML4210 thuốc tỷ lệ 50% lấy phần BN tự trả vào cột `t_bncct`, đối soát XML130 báo màu vàng: `FrmQD4210.addAutoIncrementColumnSTT` chỉ áp `t_bncct = thanh_tien - t_bhtt` (LOI#234) cho dịch vụ kỹ thuật.
- ☑: [hdhiswork/LOI#1109](https://i.dh-his.com/hdhiswork/LOI/issues/1109)
- 📗: Không thay đổi CSDL, không thêm tham số. Mô tả: [Mo-ta-loi-1109-xml4210-thuoc-vattu-tyle-50-80-bn-tu-tra.md](../../Mo-ta-he-thong/XML4210/Mo-ta-loi-1109-xml4210-thuoc-vattu-tyle-50-80-bn-tu-tra.md)
- 📕: Reports -> Xuất dữ liệu theo QĐ 4210 -> Xem: thuốc tỷ lệ 50% có `t_bncct` = 0, `t_bntt` = phần ngoài tỷ lệ; Kiểm tra và cập nhật hồ sơ XML130 không còn màu vàng.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1109/debug-image-reports-frmqd4210-bang2-thuoc-tyle50.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1109/debug-image-reports-frmcheck4210-130-hople.png)

## [v.3.26.1126.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611260-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.ThongTinKSK] CV3220 (cả 7 mẫu CT03, CT04, CT06, CT07, Điều trị nội trú, Điều trị vô sinh, Sức khỏe mẹ): bệnh nhân không có số CCCD thì loại giấy tờ = 0 trên form và XML gửi cổng.
- 🐛: [DH.ThongTinKSK] Sửa lỗi cổng BHXH báo `SO_CCCD không được bỏ trống` khi bệnh nhân đã chọn loại giấy tờ (vd 1 - CCCD) nhưng không có số: `CV3220Adapter.sql_LOAI_GIAYTO_CCCD_BY_TT25` kiểm tra số trước, không có số → `'0'`.
- ☑: [hdhiswork/YEUCAU#1057](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1057)
- 📗: Không thay đổi CSDL, không thêm tham số. Mô tả: [Mo-ta-yeucau-1057-cv3220-loai-giay-to-0-khi-khong-co-so-cccd.md](../../Mo-ta-he-thong/BHXH/Mo-ta-yeucau-1057-cv3220-loai-giay-to-0-khi-khong-co-so-cccd.md)
- 📕: Báo cáo -> Tiện ích -> Gửi dữ liệu CV3220 -> Xem: dòng không có số CCCD có `loai_giayto = 0`. Hồ sơ đã gửi bị lỗi: chọn lại, bấm **Ký và gửi XML** (không dùng **Gửi lại** vì gửi lại XML đã ký cũ).
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1057/debug-image-reports-frmcv3220-giayravien-loaigiayto-0.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1057/debug-image-reports-frmcv3220-xml-ct03-loaigiayto-0.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1057/debug-image-reports-cv3220-test-4-kieu-bc.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1057/debug-image-reports-cv3220-test-xml-7-mau.png)

## [v.3.26.1117.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611171-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Reports] Bổ sung và đồng bộ tính năng ghi nhận người thực hiện, ngày kết quả công khám bảng XML3 theo QĐ 3176/4750 (BV TMĐ TG)
- 🐛: Đồng bộ cập nhật từ OTH.Entity, OTH.Adapter và OTH.XForms.v.1.0 cho phân hệ Báo cáo
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/993
- 📗: Lưu cấu hình EOptionBHXH vào current.coderun
- 📕: Phân hệ Báo cáo đồng bộ dữ liệu xuất XML 4750/3176 với người thực hiện và ngày kết quả công khám
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-993/debug-image-admin-xfrmbkxuatxml4750-xml03-congkham.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-993/debug-image-admin-xfrmoptionbhxh-cauhinh-xml3.png)

## [v.3.26.1117.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Sổ chẩn đoán hình ảnh (Báo cáo -> Sổ chẩn đoán, form dùng chung Statistics.Books.FrmSoChanDoanHinhAnh): cột 'Nhân viên thực hiện y lệnh' hiển thị người trả kết quả + toàn bộ bộ ekip đã chọn khi thực hiện (giống XML3.NGUOI_THUC_HIEN), bỏ trùng tên, cách nhau '; '. Phát hành Reports kèm DLL: DataHelper 1.26.1116.0 (SoAdapter.GetSoChanDoan) - cùng thay đổi đã phát hành ở Diagnose 3.26.1116.0.
- 🐛: Khắc phục Sổ chẩn đoán hình ảnh trên Reports chỉ hiện 1 nhân viên (tài khoản trả kết quả) trong khi XML3.NGUOI_THUC_HIEN đã xuất đủ bộ ekip.
- ☑: [hdhiswork/YEUCAU#1009](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1009) - đề xuất của tester: [#issuecomment-53505](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1009#issuecomment-53505 (hdhiswork/YEUCAU#1009))
- 📗: Không thay đổi CSDL. Mô tả: [Mo-ta-yeucau-1009-so-cdha-nhanvien-ekip.md](../../Mo-ta-he-thong/DIAGNOSE/Mo-ta-yeucau-1009-so-cdha-nhanvien-ekip.md)
- 📕: Báo cáo -> Sổ chẩn đoán -> chọn thời gian -> Xem: CLS có chọn bộ ekip hiện 'người trả KQ; thành viên ekip...'; CLS không có ekip hiện như cũ.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1009/debug-image-diagnose-frmsochandoanhinhanh-nhanvien-ekip.png)

## [v.3.26.1113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611130-NasDHSolutions.json)</sup></sup></sub>
- 🐛: [DH.ThongTinKSK] Khắc phục lỗi Giấy ra viện CV 3220 (CT03) và Tóm tắt hồ sơ bệnh án (CT04) không lấy được họ tên cha/mẹ cho bệnh nhân trẻ em dưới 7 tuổi có thẻ BHYT diện khác TE (như thẻ dân tộc thiểu số AK).
- ✨: [DH.ThongTinKSK] Chuẩn hóa điều kiện trích xuất họ tên cha/mẹ theo chuỗi quan hệ `loaiqh`, bỏ điều kiện ràng buộc đối tượng BHYT trẻ em `dtuong.bhyt=2`.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1088
- 📗: CSDL `tra_tracu_giayravien_13112026` - Bảng `psdangky` (trường `loaiqh`, `hotenqh`) và `psxml3220` (CT03/CT04).
- 📕: [Reports] Người dùng mở chức năng Giấy ra viện CV 3220 từ phân hệ Báo cáo, hệ thống tự động điền đầy đủ họ tên cha hoặc mẹ đối với trẻ em dưới 7 tuổi để cổng BHXH tiếp nhận hợp lệ.
![Hiển thị họ tên mẹ trên FrmCV3220](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1088/debug-image-reports-frmcv3220-giayravien-hotenchame.png)
![Quy trình xuất dữ liệu CV3220](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1088/debug-image-reports-fullflow-frmcv3220-giayravien.png)

## [v.3.26.1109.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung tính năng cho phép cập nhật lại Người đại diện (thủ trưởng đơn vị) trực tiếp trên lưới CT03 Giấy ra viện (FrmCV3220) qua MultiColumnCombo tìm kiếm nhanh (Type-ahead search), quản lý trạng thái nút Chỉnh/Lưu/Bỏ qua, khóa chuyển tab im lặng, chặn sửa dòng đã gửi cổng BHXH, cập nhật theo transaction và tự động ghi nhật ký hệ thống.
- 🐛: Khắc phục lỗi runtime NotSupportedException trên GridEXDropDown; khắc phục lỗi hardcode thẻ THU_TRUONG_DVI lấy cố định {giamdoc} trên Cổng CV 3220; chuẩn hóa ghi nhật ký hệ thống hiển thị chính xác tên tài khoản Quản Trị Hệ thống và module DHG.Hospital Reports.
- ☑: [YEUCAU Issue #924](https://i.dh-his.com/hdhiswork/YEUCAU/issues/924)
- 📗: Cập nhật manv_daidien_giayravien trong current.bnnoitru, truy vấn kết hợp current.dmnhanvien.
- 📕: [Mo-ta-CV3220-cap-nhat-nguoi-dai-dien-giay-ra-vien.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-CV3220-cap-nhat-nguoi-dai-dien-giay-ra-vien.md)
![](https://i.vgy.me/Pup1HL.png)

## [v.3.26.1106.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611061-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.DALCLS] [Đợt 2] Hiệu chỉnh lấy ngày giờ chỉ định ưu tiên theo trường chidinhcls.ngaykcb (COALESCE(ls.ngaykcb, ls.ngaycd) AS ngaycd) trên Sổ thủ thuật / phẫu thuật.
- 🐛: Khắc phục trường hợp bệnh nhân nội trú có chỉnh sửa ngày giờ thực hiện thủ thuật làm lệch thời gian hiển thị so với form điều trị nội trú Treatment (Comment #52118).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1002#issuecomment-52118 (hdhiswork/YEUCAU#1002)
- 📗: Đảo thứ tự ưu tiên trường ngaykcb và ngaycd trong current.chidinhcls.
- 📕: Mở phân hệ Báo cáo viện phí / Báo cáo CLS -> Sổ thủ thuật / phẫu thuật -> Tra cứu bệnh nhân nội trú để kiểm tra mốc thời gian chỉ định khớp với y lệnh.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1002/debug-image-report-frmsophauthuatthuthuat-dalieu.png)

## [v.3.26.1106.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611060-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.ReportCLS/DH.DALCLS] Bổ sung hiển thị và xuất báo cáo ngày/giờ chỉ định, ngày/giờ bắt đầu và ngày/giờ kết thúc trên giao diện Sổ thủ thuật / phẫu thuật (FrmSoPhauThuat_ThuThuat).
- 🐛: Khắc phục việc thiếu trường thời gian chỉ định và thời gian hoàn tất thủ thuật phục vụ công tác đối soát hồ sơ bệnh án theo yêu cầu BV YHCT Cần Thơ.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1002
- 📗: Sử dụng các trường ngaycd từ current.chidinhcls và ngaygiobd, ngaygiokt từ current.phauthuat.
- 📕: Mở phân hệ Báo cáo viện phí / Báo cáo CLS -> Sổ thủ thuật / Sổ phẫu thuật -> Tra cứu theo đợt điều trị hoặc khoảng thời gian.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1002/debug-image-report-frmsophauthuatthuthuat-xem.png)

## [v.3.26.1105.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Báo cáo Công văn 3220 và Sổ xuất viện -> Excel (CV 4811/BHXH): số BHXH lấy theo số đã nhập ở thông tin bệnh nhân (10 hoặc 12 chữ số), không có thì lấy theo thẻ BHYT (thẻ 17 ký tự -> đủ 12 số). Cập nhật DLL DH.ThongTinKSK, DataHelper.
- 🐛: Khắc phục số BHXH bị trống với bệnh nhân không có thẻ (thu phí) có nhập số BHXH, và bị cắt còn 10 số với thẻ 17 ký tự (Giấy ra viện, Tóm tắt HSBA, Giấy xác nhận điều trị nội trú, Excel CV 4811).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/894 (báo cáo: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/302)
- 📗: Cập nhật DLL liên quan: DH.ThongTinKSK (DAL/CV3220Adapter.cs), DataHelper (Books/SoAdapter.cs). Không thay đổi CSDL. Mô tả: [Mo-ta-CV3220-CV4811-so-bhxh-theo-du-lieu-nhap.md](../../Mo-ta-he-thong/BHXH/Mo-ta-CV3220-CV4811-so-bhxh-theo-du-lieu-nhap.md)
- 📕: Report -> Tiện ích -> Gửi dữ liệu Công văn 3220/BHXH-CNTT -> Xem; Report -> Các loại sổ -> Sổ xuất viện -> Xem -> Excel (CV 4811/BHXH): kiểm tra cột số BHXH trước khi gửi cổng.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-894/debug-image-reports-frmreports-cv3220-ct03-fullflow.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-894/debug-image-reports-frmreports-soxuatvien-fullflow-excel-cv4811-ma-sobhxh.png)

## [v.3.26.1104.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32611040-NasDHSolutions.json)</sup></sup></sub>
- ✨: Báo cáo Công văn 3220: Cập nhật đồng bộ thư viện DH.ThongTinKSK (1.26.1104.0) - Giấy chứng nhận nghỉ việc hưởng BHXH (CT07) và Giấy xác nhận nghỉ dưỡng thai (CT06) lấy mã/tên ICD của phòng khám đầu tiên có ICD, khớp chẩn đoán in trên giấy nghỉ ốm
- 🐛: Khắc phục lỗi CV3220 trống mã ICD và tên ICD (lưới và XML gửi cổng BENH_ICD10_ID, BENH_ICD10_TEN) khi bệnh nhân đăng ký phòng đầu tiên nhưng được chuyển sang phòng khác khám
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1078 (phân tích: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/292)
- 📗: Cập nhật DLL liên quan: DH.ThongTinKSK (DAL/CV3220Adapter.cs). Không thay đổi CSDL; câu SQL không dùng LATERAL, chạy được PostgreSQL 9.2
- 📕: Report -> Tiện ích -> Gửi dữ liệu Công văn 3220/BHXH-CNTT -> Xem -> tab Giấy chứng nhận nghỉ việc hưởng BHXH: cột mã/tên ICD có giá trị. Phiếu đã gửi cổng thiếu ICD trước bản này: kiểm tra lại và gửi lại nếu cổng yêu cầu. Chi tiết tài liệu: [Mo-ta-CV3220-nghi-huong-bhxh-thieu-icd-chuyen-phong.md](../../Mo-ta-he-thong/BHXH/Mo-ta-CV3220-nghi-huong-bhxh-thieu-icd-chuyen-phong.md)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1078/debug-image-reports-frmreports-cv3220-ct07-fullflow.png)

## [v.3.26.1013.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Báo cáo & Giấy báo tử: Cập nhật đồng bộ thư viện DH.ThongTinKSK xử lý riêng biệt ánh xạ tình trạng tử vong (TINH_TRANG_TV) theo chuẩn Công văn 3220/BHXH-CSYT Phụ lục 2 mục 24 khi nhấn nút "Ký và gửi XML CV3220" (tử vong trên đường cấp cứu mã 1, tại CSKCB mã 0); mọi chức năng và nút gửi cũ giữ nguyên
- 🐛: Khắc phục lỗi Cổng BHXH từ chối tiếp nhận XML Giấy báo tử ("Lỗi: Đọc và xử lý file thất bại") do trường TINH_TRANG_TV mang giá trị 2 ngoài quy định XSD khi gửi qua nút Ký và gửi XML CV3220
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1036
- 📗: Cập nhật DLL liên quan: DH.ThongTinKSK (FORMS/FrmGiayBaoTu.cs). Không thay đổi CSDL; dữ liệu lưu trữ 1 và 2 lịch sử được bảo toàn nguyên vẹn
- 📕: Nghiệp vụ Giấy báo tử (Reports -> Giấy báo tử): Nút "&Gửi" theo chuẩn cũ giữ nguyên. Khi click nút "Ký và gửi XML CV3220", dữ liệu tự động chuyển đổi tinhtrangtv == 2 thành 1 (tử vong trên đường cấp cứu) và ngược lại thành 0 theo chuẩn CV3220. Chi tiết tài liệu: [Mo-ta-CV3220-giay-bao-tu-tinh-trang-tu-vong.md](../../Mo-ta-he-thong/BHXH/Mo-ta-CV3220-giay-bao-tu-tinh-trang-tu-vong.md)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1036/debug-image-reports-frmgiaybaotu-tinhtrangtv.png)

## [v.3.26.1009.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610090-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Bổ sung lại mã CSKCB 79426 - Viện Y Dược Học Dân Tộc (TP HCM) vào danh sách đơn vị MaBVBH
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/953
- 📕: Cấp key bản quyền HIS cho Viện Y Dược Học Dân Tộc sử dụng phân hệ theo hợp đồng

## [v.3.26.1008.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610080-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung mã CSKCB 79426 - Viện Y Dược Học Dân Tộc (TP HCM) vào danh sách đơn vị theo hợp đồng MaBVBH_ByHopDong
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/953
- 📕: Cấp key bản quyền HIS cho Viện Y Dược Học Dân Tộc sử dụng phân hệ theo hợp đồng

## [v.3.26.1007.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610071-NasDHSolutions.json)</sup></sup></sub>
- ✨: Chuẩn hóa toàn bộ các câu lệnh truy vấn nạp dữ liệu báo cáo thống kê bệnh viện, sổ phẫu thuật thủ thuật, giấy ra viện sử dụng OTH.Common.ClsSqlOidHelper.CastOid(...) và đồng bộ build Reports.exe phòng ngừa lỗi tràn số OID > 2.14 tỷ
- 🐛: Khắc phục triệt để lỗi OverflowException / ArgumentException khi nạp báo cáo tổng hợp, sổ thủ thuật và giấy ra viện trên các cơ sở dữ liệu có OID vượt ngưỡng 2.14 tỷ
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/161
- 📗: Toàn bộ các bảng baocao, thongke, sophauthuat, giayravien truy vấn cột oid được ép kiểu CAST(oid AS bigint) AS oid
- 📕: Phân hệ Báo cáo Thống kê Bệnh viện (Reports) - Báo cáo số liệu viện phí, dược, khám chữa bệnh và biểu mẫu hành chính. Chi tiết tài liệu: [Mo-ta-chuan-hoa-cast-oid-sang-bigint-toan-he-thong.md](../../Mo-ta-he-thong/PGDATABASE/Mo-ta-chuan-hoa-cast-oid-sang-bigint-toan-he-thong.md)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-bang-ke-bien-lai.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-chi-tiet-hoa-don-thu-phi.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-dong-bo-hoa-don-1.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-dong-bo-hoa-don-2.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-medicine-frmchecktoncuoi-ton-cuoi.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-medicine-frmchecktrunglo-trung-lo.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-medicine-frmtkthekho-the-kho-duoc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-secondstore-frmtkthekhotutruc-tu-truc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-prescription-frmcanlamsang-chi-dinh-cls.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-prescription-frmratoa-toa-thuoc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frminphieukcb-kcb-ngoaitru.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frmketoa-ke-toa-tong-hop.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frmphucvu-phuc-vu.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frmxacnhan-xac-nhan-toa-thuoc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-admin-xfrmmau192021-mau-21.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-admin-xfrmeditchungtu-chung-tu.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-admin-xfrmeditchungtu-chung-tu-vtyt.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-monitor-goi-so.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-bhxh-frmbctonghop-ngoaitru-mau21.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-bhxh-xfrmbkxuatxml4750-thuoc-bhyt.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-list-frmdanhmuc-dmdoituong.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-list-frmdanhmuc-dmphankhu.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-treatment-thtoant-du-tru.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-treatment-chungtu-noi-tru.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-cls-chidinhcls-xet-nghiem.png)

## [v.3.26.1007.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp chuẩn hóa giao diện bản quyền DH.HIS Reports khi kích hoạt DHHIS_BANQUYEN
- 🐛: Đồng bộ tiêu đề DH.HIS Reports trên tab Form Home và thanh trạng thái chứa logoDH
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34#issuecomment-47093 (hdhiswork/DUAN#34)
- 📗: Không thay đổi CSDL
- 📕: Chuẩn hóa nhận diện thương hiệu DH.HIS theo biến môi trường DHHIS_BANQUYEN = 1

## [v.3.26.1006.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610061-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hỗ trợ lấy tên trưởng khoa theo họ lót không chức danh cho Giấy ra viện (CT03) CV3220
- 🐛: Khắc phục lỗi gửi cổng BHXH báo sai tên trưởng khoa do dính chức danh/học hàm
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/952
- 📗: current.dmnhanvien (holot_thuan, holot, ten, macc_hanhnghe_cv2348)
- 📕: Chức năng gửi dữ liệu theo công văn 3220 (FrmCV3220 tab CT03 - Giấy ra viện)
- Thực hiện theo mô tả [Mô tả CV3220 giấy ra viện họ lót không chức danh](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-CV3220-giay-ra-vien-ho-lot-khong-chuc-danh.md)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-952/debug-image-reports-frmcv3220-giayravien-holotkcd.png)

## [v.3.26.1006.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ nhận diện thương hiệu DH.HIS theo biến môi trường DHHIS_BANQUYEN=1: nạp thư viện LibraryApp mới, tự động đổi hình nền đăng nhập FrmDangNhap theo tông màu y tế background_dh, chuẩn hóa thanh trạng thái Status Bar 4 ô với biểu tượng logoDH và gán tiêu đề Form Home DH.HIS Reports.
- 🐛: Khắc phục lỗi kiểm tra kết nối ClsConnection.v_conn trong FrmDangNhap, đảm bảo phân hệ khởi chạy an toàn khi kiểm thử hoặc ngoại tuyến.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34#issuecomment-46526 (hdhiswork/DUAN#34)
- 📗: Không thay đổi cấu trúc bảng hay dữ liệu PostgreSQL, cơ chế bản quyền chạy độc lập hoàn toàn với CSDL.
- 📕: Khi biến môi trường DHHIS_BANQUYEN=1:
  1. Giao diện đăng nhập FrmDangNhap chuyển sang hình nền nhận diện DH.HIS, loại bỏ thương hiệu cũ DHG Pharma.
  2. Tiêu đề Form Home chuyển thành DH.HIS Reports.
  3. Thanh trạng thái Status Bar chuẩn hóa 4 ô: Tháng làm việc: MM/YYYY | Tài khoản đăng nhập: Fullname | [logoDH] Bản quyền © 2020-2026 thuộc về DH | Phiên bản: <version>.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmdangnhap-giaodien-default.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmdangnhap-giaodien-dhhis.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmhome-tieude-12phanhe.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-statusbar-thanhtrangthai-dhhis.png)

## [v.3.26.1001.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610011-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610011-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610011-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Yêu cầu - Khắc phục MissingMethodException hàm toSerializeXmlBHXHAutoCDDataByGPT khi ký số/xuất XML TT12 (BV Ô Môn) #941 (Tester phản hồi tại comment #45648)
- 📕: Bổ sung overload 4 tham số tại OTH.Common đảm bảo tương thích ngược nhị phân cho các module DLL/EXE cũ khi xuất XML ký số (XuatXML_KySo); duy trì bảo toàn nguyên vẹn 100% ký tự Unicode tổ hợp NFD cho các danh mục mẫu 03, 04, 05 Thông tư 12 khi xuất XML.
- Thực hiện theo mô tả [Mô tả xuất XML mẫu 03, 04, 05 TT12 đúng ký tự](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Thong-tu-12-BTC/Mo-ta-xuat-xml-mau-03-04-05-tt12-dung-ky-tu-issue-941.md)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/941
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-941/debug-image-admin-frmdm03_thuoc-xuatxml-tt12.png)

## [v.3.26.1001.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32610010-NasDHSolutions.json)</sup></sup></sub>
- 🐛: [DH.XML4750] Xuất XML mẫu 03, 04, 05 TT12 đúng ký tự theo thông tin đã nhập (BV Ô Môn)
- 📕: Bảo toàn 100% nguyên trạng ký tự Unicode tổ hợp (NFD) và độ dài chuỗi khi xuất XML danh mục Thông tư 12 mẫu 03 (Thuốc), mẫu 04 (VTYT), mẫu 05 (CLS). Khắc phục triệt để lỗi hàm CleanDanglingU0300 ép chuẩn hóa FormC làm co rút chuỗi ký tự (Ví dụ: "Việt Nam" 9 ký tự bị co thành 8 ký tự), đảm bảo Cổng tiếp nhận Giám định BHYT so khớp đúng từng ký tự và không còn bị từ chối.
- Thực hiện theo mô tả [Mô tả xuất XML mẫu 03, 04, 05 TT12 đúng ký tự](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Thong-tu-12-BTC/Mo-ta-xuat-xml-mau-03-04-05-tt12-dung-ky-tu-issue-941.md)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/941
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-941/debug-image-admin-frmdm03_thuoc-xuatxml-tt12.png)

## [v.3.26.0925.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609250-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Đóng gói các DLL OTH.Entity.dll, OTH.Adapter.dll mới nhất — khắc phục lỗi XML1 thiếu thông tin giấy chuyển tuyến (GIAY_CHUYEN_TUYEN) đối với đối tượng KCB 1.3 (bệnh nhân có giấy chuyển viện đến tiếp nhận ngoại trú/nội trú).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1009
- 📕: Thực hiện theo mô tả [BỔ SUNG THÔNG TIN GIAY_CHUYEN_TUYEN TRONG XML1 ĐỐI VỚI ĐỐI TƯỢNG KCB 1.3](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Mo-ta-bo-sung-giay-chuyen-tuyen-xml1-doi-tuong-1.3.md)

![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1009/debug-image-admin-xfrmbkxuatxml4750-giaychuyentuyen13.png)

![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1009/debug-image-admin-xfrmbkxuatxml4750-chuoixml-chitiet.png)

## [v.3.26.0923.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: `Sửa lỗi missing FROM-clause entry for table "cls" khi xem Sổ Phẫu thuật - Sổ Thủ thuật khi tham số phanloaipt.baocao = 1`
- ☑: `https://i.dh-his.com/hdhiswork/LOI/issues/1004`
- 📗: `current.ekippt, current.phauthuat, current.dmcls, current.dmloaipt`
- 📕: `Báo cáo -> Sổ phẫu thuật / Sổ thủ thuật: hiển thị danh sách và ekip bình thường không lỗi`
- Thực hiện theo mô tả: [Mô tả sửa lỗi Sổ Phẫu thuật - Thủ thuật missing cls](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Mo-ta-Sua-loi-so-phau-thuat-thu-thuat-missing-cls.md)

![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1004/debug-image-report-frmsophauthuatthuthuat-xem.png)

## [v.3.26.0916.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi XML bằng API cho mẫu 09/BH Hồ sơ điều chỉnh theo TT 12/2026/TT-BTC #727
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/727
- 📕: Fix lỗi hồ sơ gửi cổng thiếu kyQT dẫn đến lỗi kyQT không hợp lệ

## [v.3.26.0912.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609120-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp cấu hình BuildZip|AnyCPU (xuất bin\BuildZip) + Pre/PostBuildEvent gọi visualstudio-external-tool.js; đồng bộ Resources/DH.ModuleClient.exe bản mới qua syncModuleClientExe khi build DH.ModuleClientV2
- 🐛: ClsMain bỏ qua kiểm tra cập nhật DH.ModuleClient khi debug (Debugger.IsAttached) và thoát ngay sau luồng cập nhật, tránh chạy lọt xuống nhánh chính
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/845
- 📗: public.module (đọc version qua DH.ModuleClient khi khởi động)
- 📕: Khởi động Reports đúng luồng cập nhật, bản debug F5 không còn kích updater
- Thực hiện theo mô tả [Mô tả bổ sung cấu hình AppUpdate Postgres App tách biệt DB HIS chính](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Mo-ta-bo-sung-cau-hinh-appupdate-postgres-app-tru-db-his-chinh.md)

![](https://images-worker.tlt11.workers.dev/i/01a08e79-8ad8-7ce3-944c-604c313576cc)
![](https://images-worker.tlt10.workers.dev/i/01a08e79-d157-7b05-94ff-19611903d50b)
![](https://images-worker.tlt02.workers.dev/i/01a08f3b-912b-7723-8dc2-6350fb2e951c)

> ⚠️ **Lộ trình triển khai an toàn:** bản client cũ không biết CSDL remote (chỉ đọc `{DB}_app` local). Phải publish bản mới bằng **cách cũ** cho mọi trạm xong, rồi mới tạo/bật remote (`EOptionAdmin.Enabled = true`), sau đó mới publish tiếp lên remote. Không bật remote khi còn trạm cũ.
- Hướng dẫn cấu hình & vận hành [Mo-ta-huong-dan-cau-hinh-va-van-hanh-appupdate-remote-db.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Mo-ta-huong-dan-cau-hinh-va-van-hanh-appupdate-remote-db.md)

## [v.3.26.0911.9]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609119-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609119-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609119-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp cấu hình BuildZip|AnyCPU (xuất bin\BuildZip) + Pre/PostBuildEvent gọi visualstudio-external-tool.js; đồng bộ Resources/DH.ModuleClient.exe bản mới qua syncModuleClientExe khi build DH.ModuleClientV2
- 🐛: ClsMain bỏ qua kiểm tra cập nhật DH.ModuleClient khi debug (Debugger.IsAttached) và thoát ngay sau luồng cập nhật, tránh chạy lọt xuống nhánh chính
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/845
- 📗: public.module (đọc version qua DH.ModuleClient khi khởi động)
- 📕: Khởi động Reports đúng luồng cập nhật, bản debug F5 không còn kích updater
- Thực hiện theo mô tả [Mô tả bổ sung cấu hình AppUpdate Postgres App tách biệt DB HIS chính](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Mo-ta-bo-sung-cau-hinh-appupdate-postgres-app-tru-db-his-chinh.md)

![](https://images-worker.tlt11.workers.dev/i/01a08e79-8ad8-7ce3-944c-604c313576cc)
![](https://images-worker.tlt10.workers.dev/i/01a08e79-d157-7b05-94ff-19611903d50b)
![](https://images-worker.tlt02.workers.dev/i/01a08f3b-912b-7723-8dc2-6350fb2e951c)

> ⚠️ **Lộ trình triển khai an toàn:** bản client cũ không biết CSDL remote (chỉ đọc `{DB}_app` local). Phải publish bản mới bằng **cách cũ** cho mọi trạm xong, rồi mới tạo/bật remote (`EOptionAdmin.Enabled = true`), sau đó mới publish tiếp lên remote. Không bật remote khi còn trạm cũ.

## [v.3.26.0909.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609090-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Printer & OTH.Entity, OTH.Adapter, OTH.XForms.v.1.0] Bổ sung tùy chọn cấu hình trong Form Option BHXH (`XFrmOptionBHXH`) cho phép xác định `MA_DOITUONG_KCB (1.16, 1.17)` theo toàn bộ mã ICD (mặc định) hoặc chỉ theo mã ICD bệnh chính.
- 🐛: [Printer & OTH.Adapter] Khắc phục lỗi Cổng BHXH từ chối hồ sơ khi xác định mã đối tượng KCB 1.16/1.17 dựa trên chẩn đoán phụ trong khi chẩn đoán chính không thuộc cấp chuyên môn 1.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/911
- ☑: https://i.dh-his.com/tolaptrinh-ai/loi/issues/26
- 📕: Cập nhật nạp thư viện OTH mới phục vụ in ấn phiếu KCB và đồng bộ dữ liệu giám định BHXH (HospitalPrinter.exe).
- Thực hiện theo mô tả [TÙY CHỌN XÁC ĐỊNH MÃ ĐỐI TƯỢNG KCB (1.16, 1.17) THEO ICD CHÍNH TRONG FORM OPTION BHXH](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Mo-ta-xac-dinh-ma-doi-tuong-kcb-116-117-theo-icd-chinh.md)
  ![](https://images-worker.tlt22.workers.dev/i/01a080ee-1446-74e7-91b0-f92d16f8247e)

## [v.3.26.0908.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609080-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật lại tên các nút QĐ3176 theo mô tả [XML130/Cap-nhat-tieu-de-form-doi-soat-XML3176.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Cap-nhat-tieu-de-form-doi-soat-XML3176.md).
![](https://lh3.googleusercontent.com/pw/AP1GczPYnEjjF5YGofEhJSAH6ROxwdf33jBHD4Re8L1IGvh7XAMeNxR0ic8uSUE34rqPrwJgVhsCP3RuRa9uMG0wcT_-tvbVU9Cw5Fsv_lAVkmxhpHgQKNIEwFq-KiHvFSMPAyggPel50X2V9SgKjBda_KrW=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPWPR5AGCqgOJmrDo2D86OIXtMyRpjjxPb87NQCkyTy9G_WPIQMiN3agDwe7tvDwemOshpcAE38lhO7uqQ-jppxld0m-Jjfp2-nLcCfrr5wlkAYojAyIaZEeZjhvWqcs0ZKx9-_r_hty-H8DVUhyOQT=w1655-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/685#issuecomment-34662 (hdhiswork/YEUCAU#685)

## [v.3.26.0907.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609071-NasDHSolutions.json)</sup></sup></sub>
- 🐛: LỖI - Số ngày điều trị trên form chỉ định CLS Prescription và Mô tả ma_loai_kcb_QD1804: MA_LOAI_KCB = 02 và 08 thiếu cách lấy SO_NGAY_DTRI #986

	+ Cập nhật: Report

	Fix lỗi BA_NGOAITRU không lấy được SO_NGAY_DTI khi MA_LOAI_KCB = '08'

	![](https://i.vgy.me/UMf04j.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/986

## [v.3.26.0907.0]()
- 🐛: LỖI - Số ngày điều trị trên form chỉ định CLS Prescription và Mô tả ma_loai_kcb_QD1804: MA_LOAI_KCB = 02 và 08 thiếu cách lấy SO_NGAY_DTRI #986

	+ Cập nhật: Report

	Fix lỗi BA_NGOAITRU không lấy được SO_NGAY_DTI khi MA_LOAI_KCB = '08'

	![](https://i.vgy.me/UMf04j.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/986

## [v.3.26.0904.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609041-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Reports & Statistics] Tích hợp `LibraryApp.ClsBanQuyen.ApplyMainForm` tại `FrmReports_Load` và tự động nạp `background_dh` qua `Utilities.Forms.FrmHome`, tự động đổi tiêu đề thành `DH.HIS Reports`, nạp ảnh nền `background_dh.png` ngay từ bước khởi động ban đầu, cập nhật bản quyền DH và tự động quét ẩn nhóm Trợ giúp (expMain.Groups["help"]) khi `DHHIS_BANQUYEN=1`.
- 🐛: Khắc phục việc menu Trợ giúp chưa bị ẩn trên Janus ExplorerBar và ảnh nền FrmHome phải đợi sau khi đăng nhập mới hiển thị.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34
- 📗: Độc lập 100% CSDL PostgreSQL, không dùng `current.system`.
- 📕: Thực hiện theo mô tả [Bổ sung key chức năng riêng quản lý nâng cấp version DHG.Hospital thành DH.HIS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUC-NANG-RIENG/DUAN34_NangCap_Version_DHHIS_BanQuyen.md).
![](https://images-worker.tlt11.workers.dev/i/01a06c84-03bb-7822-95fb-13cabe1c9edd)

## [v.3.26.0904.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609040-NasDHSolutions.json)</sup></sup></sub>
﻿- 🐛: [Reports & DataHelper, Statistics.Books] Sửa lỗi hiển thị ngày giờ cột Tử vong trên Sổ tử vong (lấy nhầm giờ ra viện) và Sổ Vào viện - Ra viện - Chuyển viện (bị trống dữ liệu khi bệnh nhân tử vong ravien = 3).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/989
- ☑: https://i.dh-his.com/tolaptrinh-ai/loi/issues/18
- 📗: Đọc dữ liệu thời điểm tử vong từ current.bnnoitru.ngaytv qua COALESCE(nt.ngaytv, nt.ngaygiotv) AS ngaygiotv trong DataHelper.Books.SoAdapter.
- 📕: Mở phân hệ Report -> Các loại sổ -> Chọn Sổ tử vong hoặc Sổ Vào viện - Ra viện - Chuyển viện -> Bấm Xem/In, cột Tử vong hiển thị chính xác ngày giờ tử vong của bệnh nhân.
- Thực hiện theo mô tả [HIỂN THỊ ĐÚNG NGÀY GIỜ TỬ VONG TRÊN SỔ TỬ VONG VÀ SỔ VÀO VIỆN - RA VIỆN - CHUYỂN VIỆN](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/NOITRU/Mo-ta-hien-thi-dung-ngay-gio-tu-vong-cac-loai-so.md)
  ![](https://images-worker.tlt37.workers.dev/i/01a06a87-1f2c-7fb5-92da-9a5c810d1bbc)

## [v.3.26.0902.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32609020-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - XML 3176 mã loại KCB 02 bệnh án ngoại trú ngày không lấy được thông tin Quá trình bệnh lý (BV Ô Môn) #984
	
	+ Cập nhật: Report

	+ Nguyên nhân: BANT ngày chưa lấy thông tin từ current.tongketba --> bổ sung lấy thông tin cho BANT ngày

	![](https://i.vgy.me/2BrSSp.png)

	
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/984

## [v.3.26.0827.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Xây dựng chức năng tiếp nhận, tạo lập mẫu 09/BH hồ sơ điều chỉnh, ký số, gửi cổng tiếp nhận theo thông tư 12/2026/TT-BTC #696
- 🐛: Ngày y lệnh chỉ nhận ký tự số và <= 12 ký tự
- 🐛: Khi nhập thông tin và chọn bỏ qua phần mềm vẫn giữ thông tin hiện tại đã nhập
- 🐛: Khi điều chỉnh thông tin -> thực hiện lưu phần mềm load lại thông tin của bệnh nhân đầu tiên -> fix hiện đúng thông tin bệnh nhân đang thực hiện chỉnh
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/696

## [v.3.26.0825.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608251-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Reports: Phiếu kết quả liên thông KSK lái xe sai giới tính (PK Minh Quang) #979
![](https://i.vgy.me/o3VGxD.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/979

## [v.3.26.0825.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608250-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Reports: Phiếu kết quả liên thông KSK lái xe sai giới tính (PK Minh Quang) #979
![](https://i.vgy.me/phw9qE.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/979

## [v.3.26.0820.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - XML3176 BANT đợt lấy mã bệnh kèm theo cấu hình lấy chẩn đoán ra viện
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/885
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3176/BO_SUNG_OPTION_BHXH_LAY_CHAN_DOAN_BANT_DOT.md
- 📕: Cập nhật thư viện : Bổ sung option lấy chẩn đoán kèm theo và chẩn đoán ra viện khi xuất XML và xử lý theo option khi xuất XML1

![](https://i.vgy.me/nf5TEP.png)

## [v.3.26.0819.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608190-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng load dữ liệu `XML4750/XML3176` `bang1.ngay_vao_noi_tru` theo `bang1.ma_loai_kcb là 05 hoặc 08` theo mô tả: [XML130/QD3176/bang1.ngay_vao_noi_tru.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3176/bang1.ngay_vao_noi_tru.md).
![](https://lh3.googleusercontent.com/pw/AP1GczPy7DKJxeeL23ICtX91dnnpk8rHXJLIkv-m1rY6noxowcLvHaQdxZQoT1yUXZkBh6Qt5DW12EzxieIXjqSVs5q9SaHLhlGKxrIfzPLRlrUbki1Fb6CMhbaRTfFLDBL3eFddIwAkAm4XMxmg_3qoIPEN=w1555-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPI07rkWYwhrFa8k3jK6ayX0Tno0u5k82v-buG3g3dlzYBBfoBrAuCEi_3V2P8_iXp3HPVSsMbp8vpxSqO6KOdTMF-CSvEGvwpw0vsYx3TAShJ9il9FiCFzAz-mEYjdAGwpMn7-O4d0swL_jKxsOsEP=w1555-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/882#issuecomment-33248 (hdhiswork/YEUCAU#882)

## [v.3.26.0811.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608111-NasDHSolutions.json)</sup></sup></sub>
- ✨: Lỗi - Admin, Reports thêm dữ liệu vào 6 bảng danh mục theo thông tư 12 (BV QDY) #951

	Fix lỗi 6 danh mục Thông tư 12

	![](https://i.vgy.me/FAnRLZ.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/951
<<<<<<< HEAD

## [v.3.26.0811.0]()
- ✨: Lỗi - Admin, Reports thêm dữ liệu vào 6 bảng danh mục theo thông tư 12 (BV QDY) #951

	Fix lỗi 6 danh mục Thông tư 12

	![](https://i.vgy.me/FAnRLZ.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/951
=======

## [v.3.26.0810.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608101-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608101-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608101-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi XML4750/XML3175 `bang3.NGAY_KQ` lấy sai giờ trả kết quả.
![](https://lh3.googleusercontent.com/pw/AP1GczNZuEVEcnlaX0nFPuw9244OJGJBD_SHp-_ga2R6a4Gn3Zk6txUT4eHKylw_U11bYM6Uuq2R-0ZDrpT4kf0Zz1NJpISg9sPnGToVDHS9S5Wz3DwRJUUAxXtullL7az69428JRBf6rfwX-qSAc_im2yfh=w1555-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/952#issuecomment-31851

## [v.3.26.0810.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Reports: Bổ sung thêm cột mã đơn thuốc #848
- ✨: Cho phép copy mã đơn thuốc bằng(`ctrl + C`)
![](https://i.vgy.me/3REjB8.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/848

## [v.3.26.0805.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608050-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sổ thủ thuật, phẫu thuật khi xuất báo cáo tháng bị quá chậm gây treo hệ thống.
![](https://lh3.googleusercontent.com/pw/AP1GczO1cO-pzvKH6iJpTvR3nz94JjKHnIPJmzEoimi_K289zHAh0zARfcTJC3HbEopudHWfOKCZto-rIaR0OJR_sUU7ocbKB8DI2x1XbkdEzk7QgEd6OryepkknK-2_Oi6zlL_sSwYukbR0VQNWxjze-oDk=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/959#issuecomment-31849

## [v.3.26.0803.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32608030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Reports: Bổ sung thêm cột mã đơn thuốc #848
![](https://i.vgy.me/6mm4Gn.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/848

## [v.3.26.0731.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607310-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Admin: Thông tư 12 lỗi không thêm được dữ liệu từ danh mục
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/940
- 📕: Sai logic khi kiểm tra trường hợp chọn dòng đang chọn hoặc chọn theo danh sách gây ra lỗi
- 📕: Cập nhật thư viện fix lỗi không chọn được từ danh mục

![](https://i.vgy.me/ilgBrk.gif)

## [v.3.26.0730.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607301-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi ghi nhận tên vật tư y tế không đúng so với danh mục VTYT khi xuất XML3176.
![](https://lh3.googleusercontent.com/pw/AP1GczN2WVvSYY-yl-zL62HGdqkZNa45We2MNOy3382zIZzic_wYU2x-gQqiyGu2qgFKi75m6orLgwY6zlWQT5bKl_WvAokaitSsn4XPMQcjWoYSNn5LeOUE9r-9oj5Z1bKNm0LptDHBJkLCzVVOwCfaQJ_u=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOXWsQzfe2-8oQ9DG811y75vBcCg1lKbcuWDGdejR4l3H0_Pj3R_mE26t58kPCRbtQUJRMn7B7NLTdlRnjpiwg5PpNW3yHZq9Jgn7_z6nwwhbVOYh5wWl0sIViPFml7kVttukETx0Ug1J4hApcNK0Vj=w1046-h497-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/933#issuecomment-31585

## [v.3.26.0730.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607300-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi load dữ liệu sổ phẫu thuật, thủ thuật khi tham số `rp.so_tt_pt = 1`.
![](https://lh3.googleusercontent.com/pw/AP1GczMO3Bk2ubURadVDiGXVhGiFVrm0YUYz4q_b0wBx3vXLgODCe8I_ol3edYcJ0Wf8OdhK8Phvyhf-h8eByQIFmiMXOrQ33njjQMW4VwIk37JAjhMeXUckRTY2LJW52PQ4b2FV8GLc3x5DrGj8E1i0Vruj=w1578-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOoF8FcX0gRgGxIUadBvYDyCAtfVGbKrVrilUkbO46uYNMXhsCkh6Yf0WIEjoCIyDawqEMwkwoLE5p2sILx7BGSQ14w9bEsDZbhoeOyh0PpnvzefSA7ni3F9F0F4PbLTRo6DfD-ULLt2Nr7nokT7Pi7=w1578-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/929#issuecomment-31583

## [v.3.26.0729.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607290-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi xuất XML cột `ma_loai_kcb`
1. BN có BANT đợt khám bệnh thuộc phụ lục I, có toa thuốc, không có CLS trừ công khám => ma_loai_kcb = 05. (Hiện tại phần mềm ghi nhận ma_loai_kcb = 02)
![](https://lh3.googleusercontent.com/pw/AP1GczPOti77N8jbpENFMuWaSB4skAxd0_Rwiii87xMlIFZ_oV5mJrLhAyBmhGGqbhIhzEqe3rlouJNrepuUkoHMwu9uwze1SzQijmCxuzP0WhKaajmyfHgcQU7xCluditsqnyKUjjXzGoJFV1EbTt6h9jzs=w1555-h879-s-no-gm?authuser=0)
2. BN có BANT đợt khám bệnh thuộc phụ lục I, có hoặc không toa thuốc, có CLS khác công khám => ma_loai_kcb = 08 (Hiện tại phần mềm ghi nhận ma_loai_kcb = 02)
![](https://lh3.googleusercontent.com/pw/AP1GczPrclyZ8FPZ4TVhR0yjqq8qePKvWRoe-ErTusr1K8Pzw1OplZu33JtCNJpVhPG_nfnRv689vuBs59euvVcC245zjr4rSbLsLvguz-2ihW9IgqkP3qGoP2augJtnRZDdrDt8iN-NA-QZAJ-PHmvT-e8j=w1555-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/839#issuecomment-31482

## [v.3.26.0728.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607280-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung xuất ma_loai_kcb theo cập nhật mô tả [XML130/QD4570/ma_loai_kcb_QD1804.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_loai_kcb_QD1804.md): 
![](https://lh3.googleusercontent.com/pw/AP1GczOa0AWjFF78unZDpPPcSXkectC30WoyPUhy3kOdG7bU_91Jr_aFgIdB0yuKTG7O6l0ihxO6poQq3skkA5VnPfEFg9BoIMWZeMuIpW6jKcYfRHJghzFM88hMuEVdA-_ywIsqhjepVmqClSgePepXDjG4=w1025-h837-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN68_UmJiyuPSWhsM6ACxTF_7OvO3mjwPk912ETBaGVL4M41oF9hf_5kHEx3CQ26uGzVidXtntmqsuHNGcpWnmHbcGS1GZJocwwmNfGyQ7Q183-Hu5yoGdjMInrb56IhiU3Fw_LXI6WGJuEBQuSD6QQ=w1028-h555-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNaFOCXcFohOr5kyC_z_n6AuRObYQyQ_QvvmrZMHNNDZRcYFHXqxmfN9TgeQzF2IVhUk7x161N6rNwlAjy9esYHwNjJwbHn9rZonfNjReYarB8nat5bKsOYjTy4y3matxVKWSZ7wikvBEwrNu25HE5j=w1554-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/839#issuecomment-31428

## [v.3.26.0723.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607231-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật cách tính mức hưởng khi xuất XML và phiếu 01 đối với người bệnh bệnh án ngoại trú theo mô tả: [XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md)
![](https://lh3.googleusercontent.com/pw/AP1GczNg8SjTo5N5ju8W1O73C6DXgSi7tEm4tgTawvHpCpPfKSdMdl48NRoHhb6nc5Ox1kqxuJOJmxSR3KC-b5MN0byKRyvfZRNJiDEmuskpimlcW4cx-dCv7o4JpGXLNB0BYBcfBGieT-XuromB8Qzjvk-Y=w1555-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOClubb2ZiyJ5Zt-iScibElpXumHM-q204ZZL-QiZ39eYT82CtcVQ6rvVWwpWJ6jzBTVRaXoWKoU9wu9WmdRbK5nIked_IFymQjJVNaMBVcwqXQkwpJp6j7hywGxaazXzQEl-LAg0FE2JGZewrxkAhK=w1555-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPoCXu4xtcxhSLjejbw9sTNDsz-5lVrs-73EsmZI6AU6y641PIVHmoMziMi9WiM6QDkguWhUwS_CYR_diotl_KrY3PfZnQ61NMNbMdnBgwFuPTxgnA9ZcPoBIO8OQMlq91UYghDy4e0pkvy-umsGp3q=w1555-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMWT7v9h_BS942DtGp7rP334bzBW2vmW03nxO4OVxkjK9OjfXe0oYdx9wRQMRRyhx_4da0-Q9BbLQiYpuxswC8QCZ6-nUJfGHUwNS1JYs-J0LuCawERXySXw4pD9pdavPYC7yDQ6fJy4FZG1ssULFD8=w763-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/852#issuecomment-31238

## [v.3.26.0723.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607230-NasDHSolutions.json)</sup></sup></sub>
- ✨: cầu - Cấp key HIS và Buiding các module triển khai cho Phòng khám đa khoa Thánh Tâm (TP. HCM (tỉnh Bình Dương cũ))- Yêu
- ✨: **_Bổ sung key theo Hợp đồng: `74167`._**
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/851#issuecomment-31292

## [v.3.26.0721.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607211-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607211-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607211-NasDHSolutions.json)</sup></sup></sub>

- ✨: Xuất dữ liệu XML ma_loai_kcb theo mô tả [XML130/QD4570/ma_loai_kcb_QD1804.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_loai_kcb_QD1804.md).
![](https://lh3.googleusercontent.com/pw/AP1GczMYCP5XTSV4X6YPWI8I5Md_65BN9IPKPgpADRQmYSjR90eUsUW3JIeNgjPxILvDis_9BkLh0sCe73a7h00B1zpLxZ9RAhpCP2pHbaSzBV2Ji6TwQEOkYqJfoCqhKNw-ondO6ibrg3W95HhBz0WYRpvk=w1555-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/839#issuecomment-31029

## [v.3.26.0721.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607210-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Reports: Xem toa theo bác sĩ load dư số lượng thuốc #927
![](https://i.vgy.me/pnwoAK.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/927

## [v.3.26.0714.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607140-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Reports: Xem toa Tổng hợp theo bác sĩ phần mềm báo lỗi #921
![](https://i.vgy.me/PNpFHD.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/921
- 📕: Nguyên nhân:
- Do tạo thêm cột để nhận giá trị sáng, trưa, chiều , tối được truyền vào để hiển thị lên form `Xem toa khám bệnh -> Theo phòng khám - Bác sĩ`.
- form `Xem toa khám bệnh -> Tổng hợp theo bác sĩ` củng sử dụng chung hàm, nhưng chưa truyền sáng, trưa, chiều , tối vào dẫn đến lỗi.
![](https://i.vgy.me/bGtCNO.png)

## [v.3.26.0713.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607130-NasDHSolutions.json)</sup></sup></sub>

- ✨: Sử dụng UserControl `MaMayControl` cho phép chọn nhiều mã máy khi thực hiện CLS/TT/PT. Hỗ trợ xuất XML theo nhiều mã máy.
![](https://lh3.googleusercontent.com/pw/AP1GczMUKP9wfiT0u17bkprQXhuhdWdDwzLO6j8FzehyQtFM6AZ7mduluBq0M-6vIZgG9nIdwN6pwuzREvRAF7fdIUM6kPNMNbxDU5d2bYJm2mrOaowoTw6Qf6RAdScHHo6_BwADbBfPiscrrQhwMDiX9wt9=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/706#issuecomment-30270

## [v.3.26.0710.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607101-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607101-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607101-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - Báo cáo Phẫu thuật/Thủ thuật bổ sung chi tiết theo ekip #805
	- Cập nhật: thêm chức năng tùy chọn
		
	![](https://i.vgy.me/BNxDZT.gif)

	- Bảng kê:

	![](https://i.vgy.me/2QdWk1.png)	
	![](https://i.vgy.me/lnJrr5.png)	
	![](https://i.vgy.me/wBd0S6.png)
	
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/805
<<<<<<< HEAD

## [v.3.26.0710.0]()
- ✨: YÊU CẦU - Báo cáo Phẫu thuật/Thủ thuật bổ sung chi tiết theo ekip #805
	- Cập nhật: thêm chức năng tùy chọn
		
	![](https://i.vgy.me/BNxDZT.gif)

	- Bảng kê:

	![](https://i.vgy.me/2QdWk1.png)	
	![](https://i.vgy.me/lnJrr5.png)	
	![](https://i.vgy.me/wBd0S6.png)
	
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/805
=======

## [v.3.26.0709.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607090-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi XML 2, 3 hiển thị mức hưởng trên Form chưa đúng (47.5 -> hiển thị =48).
![](https://lh3.googleusercontent.com/pw/AP1GczMWpz_l6C4NMpoLpIX5LEGAOM3tNeH2DaFZyJVYwVZmp7wFH8MrfEESd5IRFhbJwP6U9ZsmJFnXjLsbaz3YPJAb1ZSGfQu6P_hv5nPBGR1A3Y6ruIgCPpMvhddE0IorS_iHtogoAm6zxu5xo7DSF_r_=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPj_agZK7UJTFGxo9IOzsz3Kew_56kth80QoypUT6MwpOMXIwqd7Ekpc4oMTb3U2AZqXvTOjiz4Te51b4Yuh5jH4EO0nQ0gp0CZVmFKfK9hlF933ZLCcr4p4fLnHxh5VgU3dO1BBxXhxfnZu4MayUJh=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/814#issuecomment-30513

## [v.3.26.0708.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607080-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng lấy trạng thái trái tuyến theo Nghị định 188/2025/NĐ-CP và tiếp nhận/hiệu chỉnh người bệnh trái tuyến theo mô tả [XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md).
![](https://lh3.googleusercontent.com/pw/AP1GczO_fJRQBv5k_s0-lc_PHUHXeGLuCHgg1Ke97h_R-F-U7pkplwTTVXN9I71oJID0Aux5x8kntznMyRQPwoGbufvr-xl9lSPJ9c0Dcf7EABkhaAGihdEpPFStIDIHeW38LPKkLVRZQoeWkyuNzdnkqIkN=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPnUH1e0pIf4iTQinNtyVV89nWM5QlytYWsqZlvB4K6FgJtvab31BpLekuDOERZliyyTpJmASC3ge8OWRbMXkZPQJ7ZNVS8lP67WrzZvHr2v8SnzrdrX9vXv5q-Ou4rxivWJEiwq5hoWN0bUedSplfv=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczO3qBAE6MYgL1tj7w2ysjIqs0FiRpAY56Z5N0PI6kMxVsKrntVy0HgMHmGaHTD4Gq5z_wRrFDTiUoGHnulQ_1sYTm7rxqK869saapSQZWdfGUT5Twmhjgy0GoaD9_CqMALC79--ElfL9RA39RKAAg-I=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/814#issuecomment-30246

## [v.3.26.0706.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607060-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi
1. Ngoại trú -> Danh sách nhập viện
![](https://lh3.googleusercontent.com/pw/AP1GczMQqdGf-qNeziYgv25SvvdPGzcwj5OUvyAnUI8a2r-82eGuRt6hl54MxrB3hoY_j7dxhZqWb32meHN89FxZ8cU5g_JasVqvAsi2pass3TOR1Qn9f8CkVEoff9OhQEQk5yWy812IiMbUeDoHUAxIorK1=w1481-h824-s-no-gm?authuser=0)
2. Ngoại trú -> Danh sách bệnh án ngoại trú
![](https://lh3.googleusercontent.com/pw/AP1GczMKl6Ot_HI_o3A0qeBrO5dxKDnn2ZIfWPPzFaBGC1eIPe4VvGClgtiXGdtlKFjQhuPfAnKK1gpch69BfHpidIljNuOg55DKnG_5d0tDiW9DnpcdjeIyWI9MB3kSL1mac5blBI_kuSAuj-Ghm9-7eOTE=w1465-h803-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/904#issuecomment-30366

## [v.3.26.0703.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32607030-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi
1. **Nguyên nhân**: tại thư viện `HosReg.Code.dll` => Class `HosReg.Code.Classes.ClsBaoCao` => Hàm `mcboLoaiBc_ValueChanged(object sender, EventArgs e)` đang ghi nhận thời gian kết thúc luôn lấy **ngày 1** của tháng kết thúc. Ví dụ tháng kết thúc là tháng 6 của quý 2 đang là: `this.cboNgayKT.Value = new DateTime(nam, 6, 1);`, nên kết quả là `01/06/2026`.
2. **Cách xử lý điều chỉnh**: Tại hàm `mcboLoaiBc_ValueChanged(object sender, EventArgs e)` điều chỉnh lại cách gán giá trị thời gian kết thúc lấy **ngày cuối cùng của tháng**. Ví dụ tháng kết thúc là tháng 6 của quý 2 là: `this.cboNgayKT.Value = new DateTime(nam, 6, DateTime.DaysInMonth(nam, 6));`, thì kết quả sẽ là `30/06/2026`.
3. Kết quả: các báo cáo thống kê:
```
Reports -> Ngoại trú:
-> Lượt đăng ký theo địa phương
-> Lượt đăng ký theo giới tính
-> Lượt khám theo phòng
-> Lượt khám theo bác sĩ
-> Phân loại bệnh
-> Thống kê bệnh theo nhóm
-> Danh sách nhập viện
-> Danh sách chuyển viện
-> Thống kê bệnh - chi tiết
-> Danh sách bệnh án ngoại trú
-> Chỉ định CLS - chi tiết
-> Chỉ định CLS -> Tổng hợp
```
![](https://lh3.googleusercontent.com/pw/AP1GczPj1SXmT2RbvQjfXoNKWXT1M5Kt7axRo9U-EHGdRXYY4uio4oCjzF3S1YyprIvpFDlnhsa4Sk5JLKOCT1NLrcyOCYtZo7ntYRWm4y9bBBPTdMflaL4FgSLflF811nlbbQgPHx0o2CFPgsXJmFgaDosC=w1460-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczONRtIMX6c9GouhDUidKAmPCIcg93JcwMckmSYG9Zz8nBXdVi6iRv4zaMPZ94cwDZ6T_7fCP-aGJpoWJg9fZ_S0MHd3bG6jXBflGPpeZhbwxpoh3pWscX3G3V2hsLkdK3pYGtQMlZo49guxCOa3-X1C=w1460-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/904#issuecomment-30228

## [v.3.26.0619.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32606190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32606190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32606190-NasDHSolutions.json)</sup></sup></sub>

- ✨: Tích hợp `UserControl`: [PatientFilter](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/code-docs/UserControl-PatientFilter.md) lên các báo cáo theo mô tả [XML130/Thong-tu-12-BTC/Tong-hop-chi-phi-KCB-BHYT-Thong-tu-12-BTC.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Thong-tu-12-BTC/Tong-hop-chi-phi-KCB-BHYT-Thong-tu-12-BTC.md).
1. Lọc mã bệnh nhân/mã liên kết khi xuất dữ liệu XML4750
![](https://lh3.googleusercontent.com/pw/AP1GczOjBH08PXAEOgyE5iM-pPxEOedueEPVQwTu4un4wjbxobt1A34Erb9O-W8xLHQbIMW1LlLWRzeOzkogKQsuJ4Qi0Ib04NGeNXsGRCpV9Ug5ILQTE0nqrkQo6xGf2KNeyRNhs0f4yMzkq10KZasGxoLW=w1654-h879-s-no-gm?authuser=0)
2. Lọc mã bệnh nhân/mã liên kết khi xuất dữ liệu XML3176
![](https://lh3.googleusercontent.com/pw/AP1GczNuy8KjcBt_uIPZ27-3mUz2dOLQDl1jyBxTlOLoXGntB0Ig6Zl5YeeeYtA_Rr0ANthtsCdSyaSpX0WBGtOUd9r2sSZb8F0_0GzaNnEnVCgZeKp6YDJ65Wj2OKlOM7K7-XdgHhh4BaCLwBN7Q25ca1K-=w1654-h879-s-no-gm?authuser=0)
3. Lọc mã bệnh nhân/mã liên kết khi xuất dữ liệu Mẫu 01/BH và Mẫu 02/BH - Thông tư 12
![](https://lh3.googleusercontent.com/pw/AP1GczN93l6drafjJWmHggUPcCRvcf_rv1RGqYUIvkaRRVg4EfvVvksVh3GPTkSvA7GQLTPjquNJKejcIQazXW2wgIofjx9RRjkVTlcFA9SRMs5BiVf4yH2_P-ZrWnhEWZiJAPh_HNQwuCqDZlVcRZAXJ0l1=w1578-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/803#issuecomment-29697

## [v.3.26.0615.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32606150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32606150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32606150-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Mẫu PDF 02/BH báo cáo quí có ký số theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/715

- 🐛: Lỗi - Mẫu in 01/BH, 02/BH không lấy được thời gian lên mẫu in khi chọn Loại BC là BC Quí
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/888

![](https://i.vgy.me/Is4h9b.png)

## [v.3.26.0603.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32606030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32606030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32606030-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi xuất XML3176 sai TEN_DICH_VU bảng 3.
![](https://lh3.googleusercontent.com/pw/AP1GczM-vqLWU9GBLU8mctZdzYrBOXegZ1NB--7O64ToTAnBr8Xjs30NJqsVWgeSGdooSIHbLM-2tPO6TLWY8UYl5rtLG4QN0Jyc_H5UjabLDPxBNddvkyEHIsGQO49eVO_HBsym1WESWh9B1xGwUFq3rkrr=w1635-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/877#issuecomment-28888

## [v.3.26.0528.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605280-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cột `maba` theo báo cáo `Chỉ định CLS - Dịch vụ`:
1. Điều chỉnh code tại thư viện `HosReg.DataAccess.Adapters.DmBenhNhanAdapter.cs`, bổ sung cột `maba` vào hàm `GetChiDinhCLSCt` phần code `[Theo bệnh nhân]`, chi tiết:
![](https://lh3.googleusercontent.com/pw/AP1GczNuXU_6rzp78p1L0U5YjzEt8RWjEsxu0Qb22gw2C5J_j1LwCbYHCeCYpVnvYr0_rmCF6DNYoF_6hXSqd5T381ksS-CX0ew16u4PLHouNUsQQdrp0eRDiC8I5QBrPxLfmAhPQCdi5TKMZbeULoh-zFbV=w1817-h653-s-no-gm?authuser=0)
2. Kết quả:
![](https://lh3.googleusercontent.com/pw/AP1GczPZx94fGU1iVTkihhiDQIdLSXwh7hIWnenrxgC6Vp8tTIdOt7_zwJi05NgYKg-nVmCSxQyRAqr63-mnqEF7VAQvuhjeqGSFUbZ1BB16PyzE1UY4jxF4g54nPjJN7O8pCagZtMsZWd07zXBVnTQYvM5b=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMlnP-QGyBZ68sG4pmLbfs7-6b0-KIb9U56s07T5ma4XKs77VDnA3jiQLqC1ko8yZcM28TrFOkW-dsF6X5iEECMoHKZANC549Dr72_6GF8RlIynE_615e2pW0h1Fc04hlL8qVPI2pfdNohJ2u5Lq2ZT=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/762#issuecomment-28671

## [v.3.26.0527.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Admin, Reports Điều chỉnh chức năng thêm danh mục 6 bảng theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/742

- ✨: Lỗi - Admin/Reports: Xuất file XML 6 bảng danh mục TT12 chưa ghi nhận thẻ <DEN_NGAY/>
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/875

- Cập nhật thư viện xử lý lỗi mất thẻ DEN_NGAY

![](https://i.vgy.me/Ocmo7c.png)
![](https://i.vgy.me/DWkfuU.png)
![](https://i.vgy.me/1zOstU.png)
![](https://i.vgy.me/hy2ITD.png)
![](https://i.vgy.me/uxSSFJ.png)
![](https://i.vgy.me/UQ6MI1.png)

## [v.3.26.0526.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605263-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605263-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605263-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Admin, Reports Điều chỉnh chức năng thêm danh mục 6 bảng theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/742

- ✨: Yêu cầu - Admin/Reports: Mở rộng mẫu 04/DM trường số lưu hành cho phép lưu đến 50 ký tự
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/781

- 📕: Cập nhật thư viện Fix lỗi Form 3-4-5 và mở rộng cột SO_LUU_HANH Form 4

![](https://i.vgy.me/zuWfPG.png)

![](https://i.vgy.me/IuxedT.png) 

![](https://i.vgy.me/lI8Fc6.png)

## [v.3.26.0526.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605262-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605262-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605262-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi XML 3176 tính sai tiền BNTT đối với stent 2.
![](https://lh3.googleusercontent.com/pw/AP1GczOuZxAnaRGDirOUhY7gpCmkfuph_ZvRxQhpcY00Vwx5_F-H_Ys62WNkBzitv6kGzbJNHwypQUJblMJTgnP4SxJLTapcQhvTmlgUhQgd_qAp8AKNVBdwN6bgmog6bUIvXp7impu9wzp4ijSS9Qevdyaw=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/869#issuecomment-28419

## [v.3.26.0526.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605261-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi XML 3176 tính sai tiền BNTT đối với stent 2.
![](https://lh3.googleusercontent.com/pw/AP1GczN56sqkpBuhY15F-e_W5agrqf7jHqCCNnZSWy6FcSbyIyJOWsscDVks1CEm638ZEHvOxz8FfYCxnD80bmBvFtDzJ3hSzWyzxzwrYPhMjqJ3YNlOK0UnwMX-CZY7Rqs3cOus6A3wUsjTGz2vmfpR1Puw=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/869#issuecomment-28419

## [v.3.26.0526.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605260-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Bổ sung cấu hình mã khoa XML 3 hồ sơ khám nội trú
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/769
- Cập nhật thư viện xuất/đối soát XML hỗ trợ thay thế mã khoa XML3.MA_KHOA cho công khám thuộc hồ sơ nội trú

![](https://i.vgy.me/CC3mkH.png)

## [v.3.26.0525.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605250-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Admin, Reports Điều chỉnh chức năng thêm danh mục 6 bảng theo thông tư 12/2026/TT-BTC
- 🐛: Fix bổ sung khi chọn nhiều dòng để xuất Excel/XML thì luôn thiếu 1 dòng, nếu chỉ chọn 1 dòng thì báo chưa chọn dữ liệu cho Form 1 đến Form 4
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/742
- 📕: Cập nhật thư viện bổ sung chức năng xuất XML ký số từ File Excel

Form 1

![](https://i.vgy.me/7jsCwB.png)

Form 2

![](https://i.vgy.me/gzmK2A.png)

Form 3

![](https://i.vgy.me/ILHvxo.png)

Form 4

![](https://i.vgy.me/XLFgXu.png)

Form 5

![](https://i.vgy.me/TGQBWN.png)

Form 6

![](https://i.vgy.me/RLFskC.png)

- Lỗi sai số lượng xuất Excel/XML so với số dòng chọn trên lưới

![](https://i.vgy.me/JnYzxm.png)

## [v.3.26.0521.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605210-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi sổ thủ thuật không lấy được thẻ BHYT của bệnh nhân bệnh án ngoại trú thanh toán ngày.
![](https://lh3.googleusercontent.com/pw/AP1GczM5lSy33ipS21vQrENM638wLgqjRhErO9LhO_XJa1MXAeJGVTIEkFckaL2x_YN1_NZ0hchOUV24JgWGBh2Rpycl5IrgYSZekSVfv26eCdhW6imeL3tQlv7_KHFyFP3RamgOqcWCzr529x532fsVBNbw=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/862#issuecomment-28259

## [v.3.26.0520.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605200-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi tại chức năng tách file XML Mẫu 01/BH sau khi ký, lỗi: `Ký sai, file gốc có thể đã bị chỉnh sửa`.
![](https://lh3.googleusercontent.com/pw/AP1GczM__-Yu2yu8C_-09250VYzcQsG3J4nh4PmAI_JnZc68sY-XPdSScw6QQ3pgybYED2Gx8yRt5Uonxz6706EN7i5_LeRoEnCvSyZ5-zyGXEQerwhcxvwIYVJ-lL07PDEG2udwYjyVsLxZNGLoHqmjPP_q=w1801-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/753#issuecomment-28111

## [v.3.26.0519.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605192-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605192-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605192-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cấu hình `XML01.NGAY_VAO_NOI_TRU` đối với hồ sơ có `XML01.MA_LOAI_KCB = 02`.
![](https://lh3.googleusercontent.com/pw/AP1GczMvPFIsymuz1Q_pxf-tz2GKYCqVt7Fl_Jxt4W_GSR3nc8wVNR8g6WzmkYUZhD_nnHVEwVjQrBUb2X31RRuOkEsO1AQLJy-i-5nxzRchDzKk6gVVBn2wWf4ECM9DfYEmUbxxh8nn1pAhrPANUe1j-4L4=w1248-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOvRCb6rtiRtmrg2jB6O1k98st-RCOCC4WSz1__TfkpT_CH3fRqudTuVUumE_WjNbnN_waFIkgzr3UxwTkncomQoiaBgx8oZ6R-ySWMevt3iyg3Ymvtar2AlOfWtCD1KFbSgAOv1Rr9XL0Sy26pkRbr=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/855#issuecomment-27975

## [v.3.26.0519.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605191-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605191-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605191-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Báo cáo sổ chẩn đoán hình ảnh, sổ xét nghiệm khi in báo lỗi (BV Cái Răng) #859
![](https://i.vgy.me/lcduST.png)
![](https://i.vgy.me/TUJajp.png)
![](https://i.vgy.me/c3HECX.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/859

## [v.3.26.0519.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605190-NasDHSolutions.json)</sup></sup></sub>

- ✨: Xuất XML04.MA_BS_DOC_KQ theo cấu hình lấy Ekip TT/PT từ mô tả [DIAGNOSE/Vuong_mota_chucnang_lap_ekip_thuchien_module_Diagnose.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DIAGNOSE/Vuong_mota_chucnang_lap_ekip_thuchien_module_Diagnose.md), [XML130/QD4570/Table xml130.bang04 - [Phụ lục - Mô tả XML130 - Bổ sung QĐ 4750].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang04%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md), [XML130/QD3176/Table xml3176.bang04 - [Phụ lục - Mô tả XML3176].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3176/Table%20xml3176.bang04%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML3176%5D.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNrES4WLNZwaoXm_Fqcrt3V2qUv6qkjbdMrMiFmxsa_XObvV0d9cMQuJ3-bDiNVZ3xClujyQ5wqYxaXOGWaBoqAX5F5YN-QdD5GmF8-toB8QIzZTkGqEWleiZ6wGw2FlEFG-iOnSlLxDf90gXcVRQVk=w1576-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/713#issuecomment-27926

## [v.3.26.0515.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605150-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi xuất XML3176 lệch tên bệnh nhân.
![](https://lh3.googleusercontent.com/pw/AP1GczPNXTgxlN_7ARWqS-nNMLj2e1qKhX121ve1kqoiomMj440__uhydTwfmj_d6Sa8LXGPgIL4Vbkvh4TnJJAB_AMmil91XzwLCINHzSIjdrJGetTrIbN4p4vyoDyq8LwsCE0sVVatKEjf2xCOWVtl5YOR=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/851#issuecomment-27927

## [v.3.26.0514.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605142-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605142-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605142-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi sai tên bệnh nhân mẫu 01/BH TT12 so với XML3176.
![](https://lh3.googleusercontent.com/pw/AP1GczPyGD2LJ6he9KFBfGU2ZKNRJLPNmTA3XwUuPWlDm3tlyOJSqPQTttsuXdk4SItrQJTH4-BOVStZhqzqX2ZrU5nRCnMKHuwHzdC03bD81kyYOD12v3Gq2rmKwjDHObZtcHgfmNfnzbwj7Vmt3LgkNmXt=w1588-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/851#issuecomment-27749

## [v.3.26.0514.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605141-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Reports chức năng gửi giấy chứng sinh không bắt buộc phải có thông tin cha (BV Thốt Nốt) #743
	- Cập nhật:
		- Fix lỗi thông tin XML giấy chứng sinh có ký tự đặc biệt

		- Thông báo khi ký không thành công:

		![](https://i.vgy.me/yayPMn.png)
		![](https://i.vgy.me/ypBQzO.png)
		
		- Ký thành công:

		![](https://i.vgy.me/Hxu5Ji.png)


- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/743
<<<<<<< HEAD

## [v.3.26.0514.0]()
- ✨: Yêu cầu - Reports chức năng gửi giấy chứng sinh không bắt buộc phải có thông tin cha (BV Thốt Nốt) #743
	- Cập nhật:
		- Fix lỗi thông tin XML giấy chứng sinh có ký tự đặc biệt

		- Thông báo khi ký không thành công:

		![](https://i.vgy.me/yayPMn.png)
		![](https://i.vgy.me/ypBQzO.png)
		
		- Ký thành công:

		![](https://i.vgy.me/Hxu5Ji.png)


- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/743
=======

## [v.3.26.0513.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605130-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi xuất XML Mẫu 01/BH chia file vượt tham số dung lượng tối đa.
![](https://lh3.googleusercontent.com/pw/AP1GczMYuYEMIS2wg4ZNhsSOdlAfP_sqiGmT43o6iFhBVGLDcrxpe5DxJ5nZLwSvEHhSE8FXovkJaaaMlfBfB11LV3PkhCZGF2Mf3zEDeu4t-0vXKM8SfuN8aIu66CLhMPgyEWgtgt_1aF9M03BXSoNsd0Rv=w1575-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/753#issuecomment-27775

## [v.3.26.0512.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605122-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605122-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605122-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung: Báo cáo Hoạt động thủ thuật phẫu thuật group theo từng khoa
![](https://lh3.googleusercontent.com/pw/AP1GczPC-qg7JzGhrd8K7RbRLCbfrFK7yThHAwQcnb0GoZHLJ_ymWFtqulGjnCjY13iasbrSl3ZRy4oGeltNUZeQjf4bd1u104FBWQJynEiqZrmbLJfn36MVk5gV2Sg3xCOa0qk2dHpZkA_ZhEnXnyQW4RfM=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/758#issuecomment-27543

## [v.3.26.0512.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605121-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi xuất file XML Mẫu 01/BH Thông tư 12 sau khi chia file.
![](https://lh3.googleusercontent.com/pw/AP1GczOpQ4QLWD3bR-_QzL80p6Gzcwijk_8KoYyaBlVieNxcMfkJhhYSvuBOzFFjWoRCdkfuhxyLfkciP_ytCnSCvZVjI93t2SUcpDRGnNlK33ID7d3s5I0lRGtbcpGM2RzEnk3OANLwXInURXzZp_sUivev=w1809-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/753#issuecomment-27713

## [v.3.26.0512.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605120-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng chia nhỏ file XML ký số 01/BH theo thông tư 12. Theo mô tả [XML130/Thong-tu-12-BTC/Tong-hop-chi-phi-KCB-BHYT-Thong-tu-12-BTC.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Thong-tu-12-BTC/Tong-hop-chi-phi-KCB-BHYT-Thong-tu-12-BTC.md)
![](https://lh3.googleusercontent.com/pw/AP1GczNv6vz0bw7LPNjWJtyzU8bn-WSLHMcUbqICH_PqA_-lEjPgXjSgm4FC3_tCIK3w0hvLdOIE580IB5H2kjdMRZ5eF84N9Mmrr4aIeGaafsAtWlLbrE9IpPXveZ_Vzx9NxZeInNyabb225szM0UcE08Y3=w1248-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczONU2dkXZd2qirK3OfoQMAe15YQnIy9plIOM2VTUrQdV97YJ_0lcmM0cWArrEknWJ8sRc4ysDwtqJalJs3KXHYggSvzL1whtb9apVt1YvfkqpLENEe8WcyQsx4kURjsOPqhbJs9zscCiK0GHUQKcPlV=w1594-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPtAblCTyT-QR7Xk6McxMPO0I-BU9l6eZdepkLZwX0jhP-XuMG317KbJhqAaWo6x081-e1439g3Aaot5ayajJJLF3BtgJJbi0lYjaP22iQMTTqAE3eOVTADHAkO5Si66eRYRRNPDpXTZCERAAbAiVmZ=w1030-h318-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOThHAx3V7mpnVzgkZQXulw6vyBDUDO98e57m5CC5a7HVInsYtUqTfvZus3r3GNtXcvhkKVLhEWrsnYnrPxZLq1YVLZDwN26uZCPYG0teg6awv-Ys9kQ67Q8TDQKVQ5phVz2pHzxMskIh6LcUDNWtyc=w1604-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/753#issuecomment-27492

## [v.3.26.0511.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605112-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605112-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605112-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Reports: Xem, chỉnh dữ liệu khám sức khỏe lái xe Đã gửi PK Minh Quang #840
	- Nguyên nhân và fix lỗi Xem, chỉnh dữ liệu khám sức khỏe lái xe Đã gửi

		- Sức khỏe lái xe có 2 hàm: chưa gửi và đã gửi: hàm chưa gửi có bổ sung cột mabn, hàm đã gửi thì chưa

		![](https://i.vgy.me/VJrU4R.png)
		![](https://i.vgy.me/4EzOeT.png)

		- Bổ sung thông tin vào hàm đã gửi:

		![](https://i.vgy.me/LcSa9H.png)

		- Kết quả kiểm tra:

		![](https://i.vgy.me/odz89K.png)
		![](https://i.vgy.me/9mfhyy.png)
		![](https://i.vgy.me/JsnT2G.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/840

## [v.3.26.0511.1]()
- 🐛: Lỗi - Reports: Xem, chỉnh dữ liệu khám sức khỏe lái xe "Đã gửi" (PK Minh Quang) #840
	- Nguyên nhân và fix lỗi Xem, chỉnh dữ liệu khám sức khỏe lái xe "Đã gửi"

		- Sức khỏe lái xe có 2 hàm: chưa gửi và đã gửi: hàm chưa gửi có bổ sung cột mabn, hàm đã gửi thì chưa

		![](https://i.vgy.me/VJrU4R.png)
		![](https://i.vgy.me/4EzOeT.png)

		- Bổ sung thông tin vào hàm đã gửi:

		![](https://i.vgy.me/LcSa9H.png)

		- Kết quả kiểm tra:

		![](https://i.vgy.me/odz89K.png)
		![](https://i.vgy.me/9mfhyy.png)
		![](https://i.vgy.me/JsnT2G.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/840

## [v.3.26.0511.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605110-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix mất ký tự % khi load dữ liệu do Extension mặc định tự xoá ký tự %
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/843

![](https://i.vgy.me/qhH48M.png)

## [v.3.26.0505.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605051-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu độ dài cột `xml130.dm_06_thietbi.so_luu_hanh` lên tối đa 255 ký tự theo cập nhật cổng BHXH
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/832

## [v.3.26.0505.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32605050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Reports chức năng gửi giấy chứng sinh không bắt buộc phải có thông tin cha (BV Thốt Nốt) #743
	- Cập nhật:
		- Gửi giấy chứng sinh: cảnh báo khi thiếu thông tin cha (không chặn)

		![](https://i.vgy.me/I8jNtM.gif)
		![](https://ibb.co/n86cCs9n)


- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/743

## [v.3.26.0428.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604280-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Reports: Chức năng Khám sức khỏe lái xe đề án 06 cho phép chỉnh lại giới tính
- 🐛: Fix thiếu thông tin khi ghi nhật ký chỉnh sửa thông tin khám sức khoẻ đề án 06
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/737

![](https://i.vgy.me/RqeG7m.png)

## [v.3.26.0424.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604241-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Reports: Chức năng Khám sức khỏe lái xe đề án 06 cho phép chỉnh lại giới tính
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/737

- Cập nhật lại thông tin tại dmbenhnhan khi có chỉnh thông từ từ Form khám sức khoẻ đề án 06 :
+ holot, ten, gioitinh, diachi, cmnd(CCCD), ngaycap, noicap
-Ghi nhật ký chỉnh sửa.

![](https://i.vgy.me/gmDiJu.png)

![](https://i.vgy.me/lzP6En.png)

## [v.3.26.0424.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604240-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi lệch tiền tiền BHTT và BNCCT giữa XML và bảng kê 6556.
![](https://lh3.googleusercontent.com/pw/AP1GczP0O8fRJo1VLSVE6I9141u55E1qfxhOOIVo_NOrpkPs8ofLxRTEQvO0W5rCtf1GedX8WV_BKJNXGv3hWHw67_I61gUYoaNq3zbmOstAjF-b1JdAbb72uO821NyTsnUReXgw-ycTRlrNKfLlDJqKT1BV=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/723#issuecomment-26863

## [v.3.26.0423.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604233-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604233-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604233-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi ký số và gửi giấy chứng tử theo công văn 3220.
![](https://lh3.googleusercontent.com/pw/AP1GczNuTcL3PoVxNqnopw1dzhUye0iiQNSUaLBEmyrjB7OCdfdliYVfsrvXlalu9Z8iDjQGJHqxpend8PcS2qe-H1Ez4GDk6rOutgl8xlRe0_IPaEfaHslBX4brEA01Arc6f-_JeZYHY7OJ6qZuVWjSAw4-=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/822#issuecomment-26813

## [v.3.26.0423.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604232-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604232-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604232-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi hồ sơ đã gửi, click Ký và gửi XML CV3220 phần mềm báo lỗi
![](https://lh3.googleusercontent.com/pw/AP1GczNd9nOa1E5nGcBvjozog7O2MhfB5IOo1cRHqh5viW5eP4ktL3k8BL-9o9OKwp-JxKqTpacbpToIe64wXNPaSREP1VK9m2iL0qH41R3GcHwbQuQkcKLuQNzVlaxYaBwYDfcaUYgzdzzGc5fR0avQoF0V=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/822#issuecomment-26525

## [v.3.26.0423.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604231-NasDHSolutions.json)</sup></sup></sub>


- 🐛: Sửa lỗi Chức năng đối soát hồ sơ hiển thị hs màu vàng (do lệch tiền với xml 4210) và chạy cập nhật thì báo lỗi.
![](https://lh3.googleusercontent.com/pw/AP1GczM5LOT1PD0mB2rHUoQxZJLoESNPQb1j9XpJQSp4LNpUetweqvJY2a5kApeUrCGb0dDcIrfDOThjxRoq3IFrJq3SHQ_oriZnJxK_iRDAuHZ8VLljgi7tJsTt69h7_iu_lIvro2EV58yHgURRWTos6swA=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/723#issuecomment-26648

## [v.3.26.0423.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604230-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi hồ sơ đã gửi, click Ký và gửi XML CV3220 phần mềm báo lỗi
![](https://lh3.googleusercontent.com/pw/AP1GczNd9nOa1E5nGcBvjozog7O2MhfB5IOo1cRHqh5viW5eP4ktL3k8BL-9o9OKwp-JxKqTpacbpToIe64wXNPaSREP1VK9m2iL0qH41R3GcHwbQuQkcKLuQNzVlaxYaBwYDfcaUYgzdzzGc5fR0avQoF0V=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/822#issuecomment-26525

## [v.3.26.0422.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604220-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi hồ sơ đã gửi, click Ký và gửi XML CV3220 phần mềm báo lỗi
![](https://lh3.googleusercontent.com/pw/AP1GczNd9nOa1E5nGcBvjozog7O2MhfB5IOo1cRHqh5viW5eP4ktL3k8BL-9o9OKwp-JxKqTpacbpToIe64wXNPaSREP1VK9m2iL0qH41R3GcHwbQuQkcKLuQNzVlaxYaBwYDfcaUYgzdzzGc5fR0avQoF0V=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/822#issuecomment-26525

## [v.3.26.0417.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604171-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ tính tiền chí phí gói VTYT vượt 45 tháng lương cơ bản theo mô tả: [XML130/Goi-VTYT-theo-thang-luong-co-ban.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Goi-VTYT-theo-thang-luong-co-ban.md)
![](https://lh3.googleusercontent.com/pw/AP1GczOYWb6yRPIcnqcldCAPhLoQct3DUO21JRSLqWFTRjgfoAzJiFA4YDbmLngmsuQJQi_lWNcxdMI8_WyM7pgqfOZOAtz4-8YrrhWjrS31PCrTaMLmWOETBxe46MriXxmo9rjJyeqJGBVL1X6CgNiW-107=w1658-h879-s-no-gm?authuser=0)
https://i.dh-his.com/hdhiswork/YEUCAU/issues/723#issuecomment-25824

## [v.3.26.0417.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604170-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi chức năng xuất XML 3176 hiện thị số thứ tự không liên tục.
![](https://lh3.googleusercontent.com/pw/AP1GczM5vGE8gtwFpEA5w-OJEOD6gTaXVY0SnKVr2pjlsAKuC8zxHwc87QlYxyEHwQ94JK2a-stkgwi2yAu8E9gQfF-laSyLGV4_Kjoa3vuZ2l8AwtDSYJrZkZxPTujVacbNg8idKUpxd0Gs8WfSGKzrf1mz=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOM3wa72_IyjQ2sMk2wU9f_eeNG1sB3FR7Vp0EZ6d1M4plLcfABUC3by7pqUQSIRHXOGTS69d033alGJ3eBFWx58pDoZsAaxmYkhG-WQVnS5jYtpglHWJztKEeJNFNHTLQJMIZQnXx_3QdihV_-zeIK=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOxhmEITUefuxkMb4tQivWrVu4hFhnXuxbFtZq2JykbkRDuOueKZmeeKelXOJ1B_n2UNCcLQi5t5scToYhyzu1iXZvt-UUxGvnN80AOD8CARD0c-0J0QHOozEBQQTiHvgK7cSBjMlP-MZ31rboH0GuD=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczM7-uRW31591VwogF7MbQsOytSEDC8l3yKzDuiAVx5vDokIFK8loNBTtOQhNsGi5moiXJ2a4bjhSnB9v8qPuYufPYklq-uiuf1b-_VCb4NLFZuTmscRJVTdVTj9vbX1e_TY1V_fIhelXdqZ7E1w-PlF=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/812#issuecomment-26263

## [v.3.26.0416.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604161-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604161-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604161-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi chức năng xuất XML 3176 hiện thị số thứ tự không liên tục.
![](https://lh3.googleusercontent.com/pw/AP1GczPf8yL7EGmzi7u1u73ZnJGNi5eCeMe8SnPIpkKNJzscCW-N-bSTQqT5Ll-yvaM0oz3YrufEgKobOuDsCfqQo81gjyx6hyn7W8hwviGD2IeK-y0c26pu44w7mppPbEWOwrr5gdJ0_42Dfqo8B2NgSEJj=w1129-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMvht_cARSYTkhdPhHmc5EFkKpFkdSZPMBPvMTvJ-9l9CFsX_-Y8kQj4i_55TCLXUri1vM7RWNHREVmKMqauxAmDzfBEsMiHi234213Zhopq4FbcDz2PCv_7ycyCTnNphnNUxNkGq7nBvIEORetW_Qf=w1129-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOxA7ESvCTjTH-6giiiBQDbZQTfJkpbkEJf2YPxgRTIgsVoMYVhOjJoJnKO-bdy29BlCVnMMiO6swFMmSOj4LZ5t5mSrhPgGzOrgPPQJQQVHtqmUs2xrIbCGXwOw1Y85cyLQN3E-h7pW9I4jwey2JP2=w1129-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNSYk9wejzsPpxMQTVcFIeMGfQ8UcYviiATe86kMZbwr45WDGpWMCsV2FtkNqlqbZ9amQcWuqpC6khp4HgxNT3MqvciS0nePrVj9PQVSFxVFLMk7kS2LNSHvIhpotmTHzQJF4sQMSHeSiPu4JmRfviV=w1129-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/812#issuecomment-26179

## [v.3.26.0416.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604160-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ tính tiền chí phí gói VTYT vượt 45 tháng lương cơ bản theo mô tả: [XML130/Goi-VTYT-theo-thang-luong-co-ban.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Goi-VTYT-theo-thang-luong-co-ban.md)
![](https://lh3.googleusercontent.com/pw/AP1GczOGSEEd85eAui3Vr2iCdzGTqiaeo5jotwYeibxWxTLRFLU828r4o6KbxjlB99tT7uZEwVWnJcuP2Q6erJ3EqEyWRxp-SiKFkRk4GwyDtfuPv_o1jK_qMIPkFHZOnMN8uSVyk9EoAihpsUYoor5NK-8z=w1287-h870-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN1ublVWsMEoAakb-M4i0XkCxxkfWAXKhhrJUXltuHMk_zHFf_1RB7KyeIh1CdCiwek6R20qUv7TgrCAB95FNIiB_AMra34wq6UMqwk8bYLgpOz1ppIMhLNLyb7mAnVLnCjxIcOsknsw4bZLPDRFbdx=w1654-h879-s-no-gm?authuser=0)
https://i.dh-his.com/hdhiswork/YEUCAU/issues/723#issuecomment-25824

## [v.3.26.0415.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604150-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ tính tiền chí phí gói VTYT vượt 45 tháng lương cơ bản theo mô tả: [XML130/Goi-VTYT-theo-thang-luong-co-ban.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Goi-VTYT-theo-thang-luong-co-ban.md)
![](https://lh3.googleusercontent.com/pw/AP1GczPFLTCiJi2h6F5iijH5kAm5DvbJ32MyS4VJc7PyAnaW0N6WKKYr-FhxFAq0OYrl5DAHrmxtw1Mg_Aff-PL4xYJCdVWwyIgBW_8t3DvR-tRfB9qewxoHj_rC7hXIVg0mlvMQk488BkjFB0r74GcyLV8c=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/723#issuecomment-25824

## [v.3.26.0414.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604140-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật ghi nhận cột XML3.GOI_VTYT theo mô tả [XML130/QD3176/Table xml3176.bang03 - [Phụ lục - Mô tả XML3176].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3176/Table%20xml3176.bang03%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML3176%5D.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNowh1ZSigttw1Vm8QCz1ydqpJkDicIqNfpB_0KBi0tdOWdKVYXeW7y2nmZzJ5lgUofEHx7EOP_UVkEB2er7Rj3xC-j03wkrGCT-3LUPHzk9IrOGreZRB4Ryw8zyBwNpG9nAJlBwVheliH150zQpVOE=w1275-h693-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPFLTCiJi2h6F5iijH5kAm5DvbJ32MyS4VJc7PyAnaW0N6WKKYr-FhxFAq0OYrl5DAHrmxtw1Mg_Aff-PL4xYJCdVWwyIgBW_8t3DvR-tRfB9qewxoHj_rC7hXIVg0mlvMQk488BkjFB0r74GcyLV8c=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOFPozEI-WpMIdjrQHYHfom6ThW4YmA45gcgT8PQc6i3I1W-YLh8TqZn24boKNy6gNkefxghaDoOHBwZu8dXy6ksGfoGFQTVb-shLGy1v_zB3HsLBBacenOyE8ifmJfEeXDFlMFh_EShc1mH-QyaQQE=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOYNIsNFkIr0o27Yn1QCwT-JR7jFv1DcTGySoa1HxOuE4PPDOgikwzC4kYpAcOyNo3pvJJjfEc9z9crRW09WuKJjC_iRzh5FDlP_MFgjuhuUUohRAPuHwa-faSzc31FNS5etLrl_4-XgkDaOoD-9PM6=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/798#issuecomment-25972

## [v.3.26.0410.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604100-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Reports: Xem toa thuốc Parameters sang, trua, chieu, toi chưa load được giá trị #809
![](https://i.vgy.me/Az8FtJ.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/809

## [v.3.26.0409.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32604090-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa Lỗi - Bản in báo cáo quí mẫu C79 theo TT102 không hiển thị thời gian.
![](https://lh3.googleusercontent.com/pw/AP1GczNdeSbVDvLiXo_dLFzK6Lq4fnBbucwQWX7EB22YgH02G4Haif0tvM31S6be5viOQQ24avTM7MIxjT80kqvVahdfotynL3_5lAXvpqHepi5wpC3iioEreWZYjvx-0SkjSpSuaQOrYe6n10KMANGs7Cl0=w1663-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMr2BdRJddJXuSWgnfkOYQVKfanDZz6AfiMbyB8SenMigvWqEbwAgbwOcyqigYpe7mIT7Be-fT_xsE1OoVzWVu6Z-W_ffMZvU9yLmXfG-b_W__1YFgmW7OjXslPGwJ6z4WQlgdi5kkLv9nMK1dfwPXu=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/808#issuecomment-25943

## [v.3.26.0331.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603310-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật ghi nhận cột XML3.GOI_VTYT theo mô tả [XML130/QD3176/Table xml3176.bang03 - [Phụ lục - Mô tả XML3176].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3176/Table%20xml3176.bang03%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML3176%5D.md).
![](https://lh3.googleusercontent.com/pw/AP1GczMxG9dRtJ_yjqbFHehdL0npcYF5lFUmHLVjrbmN1MXNdrp5ncudoOXVyZMmZN-XUAHb6xG3q5qPiTr3IHdWxnQm_PJqkFxd0pD8tnF4HltwkdraTzxbBiDLiB2h2oZ5lzMZagzSHbwZJooYR_akiHme=w793-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOvYw_57KUN5gqDGbozTsDSQFr4oNzYLwJqSToLp14yPhSLVaCCUBklgb_vgHbbQ60tW43fT8q7LkFIXIkot_xShl-Jw1jTWDimtY1bqktGRmKSps9YtGl4jIFPX0VwspDUlaIGQuzi75Nq_cgYtRhX=w1288-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/798#issuecomment-25667

## [v.3.26.0330.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603301-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi XML3176 ghi nhận sai trường GOI_VTYT so với qui định QĐ 3176.
![](https://lh3.googleusercontent.com/pw/AP1GczObQW1U_B2Xek1XnDuhY98zYYcjMvYW3KZ8WPQOPTvxsmojX8tyMMVNth33-myKccvvOb6Y7IfDw4vC5GmT0U6iq_Jlu1HjNy2YlefqfvIRGnTSB0MEbp3zO9E2sZqqEQrd6qdQsVuR77skMVASF0Sq=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/798

## [v.3.26.0330.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603300-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng lọc danh sách các hồ sơ đã gửi CV3220.
![](https://lh3.googleusercontent.com/pw/AP1GczO84E3xu8vBPI7axp81BMQvkDmlulUaZCUgPzWKj4b-QtVCxwh1YR2R93Ab28iBjFqNgfo_3A5gKw0Povl0x-rLUFdJxcciBmZPcJ_OBb93-yv4q034DcvwkM92BdgCOXbEl4764gZ8j0teSgy7HsnH=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/717

## [v.3.26.0327.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603271-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603271-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603271-NasDHSolutions.json)</sup></sup></sub>


- 🐛: Thay đổi cấu trúc mẫu XML 01/BH theo thông tư 12/2026/TT-BTC. Mẫu mới: [XML130/Thong-tu-12-BTC/MAU_01BH.xml](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Thong-tu-12-BTC/MAU_01BH.xml)
![](https://lh3.googleusercontent.com/pw/AP1GczORbi6LFEt_tL7CIo564C9rOlF0Osaumhz21CBNMdoIXnRPe455znhRTFQk8nG27msT_Q2DTJR70V6ddk1M5Dj6iZuIGceyc1YKDkmlwWFIV9CqZ4pemchQVNtf2Y4e5GHkAmN0lZBxDPcQ1A4Tw2O0=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPV86Ua1twYpcEgyE7qiVbq14hByuBz9urY30hi6G8i0irhnI1Yow15PtlsMekCCyrj2sebO7GJdOMm8zR78JBM1jbGdTzGmkzw7UqPzzl9w1IoRb1PWU3WbcjCGNatAwICRFyn99_NRamNh1S7wGK3=w1709-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/720

## [v.3.26.0327.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603270-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi Giấy chứng sinh
	- Giấy chứng sinh, nút [Ký XML] chưa bắt các thông tin ràng buộc.
![](https://lh3.googleusercontent.com/pw/AP1GczOvNajFhET8awoT-eM9Lf301edXQuMJWPNoccqXdBLlDD7tFKpt9AsHtW2lNcSrEtwf1ZcJ1vmpzvQGFj1iHAZ7cYZXV4PbihU1rdOChNfxO4-8bfOAjD3AOxqNgg0fzhLRwD7dbkuFrsHwaYQg_Xei=w1654-h879-s-no-gm?authuser=0)
	- Đăng nhập tài khoản chưa có thông tin tài khoản ký số, nhưng ký XML giấy chứng sinh vẫn báo thành công, thông tin ký số chưa đúng! (TK: Nguyen Thi Loan: ntloan)
![](https://lh3.googleusercontent.com/pw/AP1GczPJ1EHVrb3gJcTuyf6ft58pn_knRfCPpSqeNHDLVyD5vQbC_rC6ZID2b0MUCspT3mBgcoleDtEN0POlwhjqmw77dQiJKjUSgcwCqVTNeO1Ip6HSdEy_VxxIK-l4CAUpTRLu1_P2hW22rQkjXcjAT0Ob=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/788

## [v.3.26.0326.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603262-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603262-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603262-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Xây dựng chức năng tiếp nhận, tạo lập mẫu 09/BH hồ sơ điều chỉnh, ký số, gửi cổng tiếp nhận theo thông tư 12/2026/TT-BTC
- Bổ sung Menu trên phân hệ Reports theo thứ tự: Danh Mục (các form danh mục đang thực hiện ở Admin), Tổng hợp chi phí (đang có), Điều chỉnh chi phí (form mới). Xử lý thống nhất tên menu giữa 2 phân hệ: Reports và Admin, tên bám sát với tên mà TT12 qui định.
![](https://files.catbox.moe/nzctyr.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/696

## [v.3.26.0326.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603261-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Xây dựng chức năng tiếp nhận, tạo lập mẫu 09/BH hồ sơ điều chỉnh, ký số, gửi cổng tiếp nhận theo thông tư 12/2026/TT-BTC
- Bổ sung Menu trên phân hệ Reports theo thứ tự: Danh Mục (các form danh mục đang thực hiện ở Admin), Tổng hợp chi phí (đang có), Điều chỉnh chi phí (form mới). Xử lý thống nhất tên menu giữa 2 phân hệ: Reports và Admin, tên bám sát với tên mà TT12 qui định.
![](https://files.catbox.moe/71lwui.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/696

## [v.3.26.0326.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603260-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi ký số và gửi hồ sơ giấy chứng sinh.
1. Ký XML báo thành công, nhưng không hiển thị thông tin ký số:
![](https://lh3.googleusercontent.com/pw/AP1GczOOzSQyYqGAU04m8BvZRUuQVwMWLVavcSQ8ZhbQcVRfp8G1ftWyNGIdBN8nujKCfWoFCz9sHxRiVq29GcLA9pI-YoaczXF1CK_xCIOMwt-JgF5zlDGN3NjoyxodxH8duNMAtUZAuLRLwURvNuOhBsbV=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPapjww0OF19oK_xVVLhQsXuGPSphRmlxDLkSqu7fefNwyMO5s1Tiapl_0VOOdWqk8hg6O4caTEuQoMOkfjJqdwWHgDXTuQfNw4tSk4LTzJa4oHT1NfRkDpRsJCA2xMCnWlBRZVEgeVdd97JWV01XeV=w1654-h879-s-no-gm?authuser=0)
2. Không lưu được thông tin khi thao tác chỉnh giấy chứng sinh:
![](https://lh3.googleusercontent.com/pw/AP1GczOxIjl0brkJcw30UJaJPRgI6aLKKTvwG2yvGSlUlcc38b-X_NwQZbFBOAkmTB_MRsRArv8GmpGmG8r5iprpVchEj1Y9Tpm8Tg7lVIeEvKufGU6AgqQqMDV2fJSkhfeX9wikMZimurHIzxhoU7SAOuHn=w1661-h879-s-no-gm?authuser=0)
3. Ký và gửi XML CV3220 có ràng buộc trường thông tin không được trống, nút Gửi thì chưa ràng buộc:
![](https://lh3.googleusercontent.com/pw/AP1GczMcDdueys1GjbtwcWdBISK0gbdTKgJyVcmFQFR-RRoS1fKUXhWN2sH0dLPWi1ZI-v0gpLgW0-VyTWG33pPVVacfi4H-XLq84rCuY3_X6B4E3KQHFe2lCSF6D3LJoiFrNn_0ooXdAcdafihoWflZokcb=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/788

## [v.3.26.0324.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603240-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi ký số giấy khám sức khỏe.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/788

## [v.3.26.0323.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603230-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi
1. Ký Giấy chứng sinh:
![](https://lh3.googleusercontent.com/pw/AP1GczPEs4Ea4SybU6BHuwsL2QVDT9XrQu7YF-ChILup33zoPAUBit-XyJnBSKdUtsAiX7wc02EpUeJm3KbGqv73qg9M-njnk3PKmV4ofqx7KvftQ_Z7jErmNixQEHRLw3qjoLRYZCKzo5LCmW9o1bAqUKHE=w1654-h879-s-no-gm?authuser=0)
2. Ký Giấy khám sức khỏe lái xe:
![](https://lh3.googleusercontent.com/pw/AP1GczOH7ASYRxIOm1fLRMclCr9EYELfnyi51J1idefsvC8iRn2zEzeZPQVrt4OOUgPk4-xgEGy-W2pCTFvqpjNyqISzQhp5o7FAmy1xUTB-NowoPeBspO8k8mG6DintREDEPtg_44-VVXqIUCm7Y_JUBke0=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/788

## [v.3.26.0319.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603191-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603191-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603191-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Reports: In phiếu kết quả liên thông KSK lái xe (PK Minh Quang) #701
	- Rebuild 2
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/701

## [v.3.26.0319.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603190-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Reports: In phiếu kết quả liên thông KSK lái xe (PK Minh Quang) #701
	- Rebuild
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/701

## [v.3.26.0318.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603180-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Reports: In phiếu kết quả liên thông KSK lái xe (PK Minh Quang) #701
	- Cập nhật và fix lỗi in đã gửi, mẫu trang in:

	![](https://files.catbox.moe/ip5mvc.gif)

	P/s: @chauthanhtra  test kỹ lại dùm anh hén
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/701

## [v.3.26.0316.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Reports: In phiếu kết quả liên thông KSK lái xe (PK Minh Quang) #701
	- Cập nhật và fix bỏ thông báo và giữ nguyên danh sách được chọn:

	![](https://files.catbox.moe/1axj02.gif)


- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/701

## [v.3.26.0313.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Reports: In phiếu kết quả liên thông KSK lái xe (PK Minh Quang) #701
	- Cập nhật và fix lỗi trang in:

	![](https://i.vgy.me/II8hXW.gif)

	P/s: trang in có ký số (đang cập nhật)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/701

## [v.3.26.0312.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603120-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Treatment/Reports: Bổ sung tham số cấu hình mã thủ trưởng đơn vị load trên form giấy chứng sinh #684
	- Cập nhật lấy tham số ma_ttdv nếu tham số ma_ttdv_gcs chưa có:	 

     ![](https://i.vgy.me/JiJjGW.png)

     ![](https://i.vgy.me/Cy81Sl.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/684

## [v.3.26.0311.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603111-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Treatment/Reports: Bổ sung tham số cấu hình mã thủ trưởng đơn vị load trên form giấy chứng sinh #684
	- Cập nhật:
	 
     ![](https://i.vgy.me/kWFgr0.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/684

## [v.3.26.0311.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603110-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi Form xuất dữ liệu Mẫu số 01/BH, Mẫu số 02/BH không hiển thị 2 số lẻ thập phân ở cột Chi phí KB, CB BHYT.
![](https://lh3.googleusercontent.com/pw/AP1GczO4UWnh6AymThvEohXgM8Rhq0mdOpXqSK64ONKd4R6_u56l0As3nzuFZJxrtFmqHycGL_vsV4qkzUoI7uTWS4Eo6yOUdRQjfY6OxUOZScEaK-D0tIKE2YzIQ4zsgYFNvM9RTpAO7fBClXH_Gaewdm9U=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczM3fQuGMG0RTrM64uVFkn6rej01I-6E9ByAzBaB26m5u3DuztbzLkGIUUq9ftMg_yNuwJgoJ64kmfce7JvlC1xGhLCYq4-61d9fm_R6M3NOL4-s46S_-xDYpvOs00Jz-SepFWVz3t6cB0eeFe7438eo=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/689
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/123

## [v.3.26.0310.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603100-NasDHSolutions.json)</sup></sup></sub>


- ✨: Bổ sung chức năng xuất Excel Thông tư 12 Mẫu số 01/BH.
![](https://lh3.googleusercontent.com/pw/AP1GczNiZYUa4_I4sXDLALubEria-054RjezdL_xlPC7GkERLDacodhrbXcZHXRj9uBQuYpAnilInovHozqGghonEvFgdGil6yJaG1Hh2LlSi3V7EvkiepcJ-BhJeqmVlNC8mmLss2spGyJtQSNfku3pHxd4=w1654-h879-s-no-gm?authuser=0)

- ✨: Bổ sung chức năng xuất Excel Thông tư 12 Mẫu số 02/BH.
![](https://lh3.googleusercontent.com/pw/AP1GczO6BS8fF23rno7TlbHsWet5u6xkWmO9xdaK2WM5pVfWMN3SdSV6Np3BnK-Gv7QiK04HncnO-gxSeSK6vmLPpCjDiCeyWtqCevapzOaqoKTIOFZKjGLO4PJsCN0W28HZaB-IdBV9dmbUDGY8YJQ1hrTv=w1654-h879-s-no-gm?authuser=0)

- ✨: Bổ sung chức năng xuất XML Thông tư 12 Mẫu số 01/BH.
![](https://lh3.googleusercontent.com/pw/AP1GczMBTb-ulA98IkUmk-tiZZ6sE8aQVXpXiELQ8ZvWFiBXJ_rVTPrYI_DeiczCLHCQCXrI7LhC_p67jyD7FeTFKIn-3ELk3sJZnhNpJSE8NFcAhAAhvrf0O227zMl1i2LtwVBq2XOrtUz9xP54HqAyLYe8=w1654-h879-s-no-gm?authuser=0)

- ✨: Bổ sung chức năng xuất XML (ký số) Thông tư 12 Mẫu số 01/BH.
![](https://lh3.googleusercontent.com/pw/AP1GczOBwdsjae72x3skWVifwc-Lixy5FNa-E6-B-8O1FHUfni2OlBg4Aedh5qpVWOBWXivpYV70v-iQ_7AlsyWrCGOujzcMTiRs-Je9LQJo2CcS3osqLjV6jYYXGyar4MAVchskm5jBfGt3zqUOcoOSsItn=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/123
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/689

## [v.3.26.0308.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603080-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung Mẫu số 01/BH và Mẫu số 02/BH theo Thông tư 12/2026/TT-BTC.
![](https://lh3.googleusercontent.com/pw/AP1GczMtWAABmXE21cJcTkhIWOeGHLXiiH-KGc59KbEfIwVSagBz4V0NN0a5n8PxT897gEicHp7TYK65-ZQQpSyfL0V0jgRDgptpbG8XwzRzn5LpcjfUweQsh2EixF81h484scqkkTh7eXR472ZV0L3rrE6T=w1863-h705-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMHABLqGOvLi7DXi0FOORn0E_XpCu48KxGKk9PMKHDHebL5FjvWsR8r_VcAFZbRKi0L_xZXamcVBgsWtRqnssl7xhOan31Zb6yZBk0rdPKOnStVtT16U_8lrcJUdD4ZhfEFffPauGuoC9p6gIoQwy-r=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMYGSfs9PRM0LQSIVs5CfgvdJFAFwxLiCEDV3k8qm36it0J2U-76_X_2ycN0aBNRpD7zFYrxHGbeodC5iuqSjiAQigIDsIpbNQeSV_2lHRw759nwq8Kgi3sT_n262G9CVy4S12JmHiERqJY0HL98qxG=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPhXIO2wdNHxSuOn6Nic6qtedK1RXZduikZZpB2flD6klwXQiO5nL_Fa3qoAmP9kxDKbS_4DJSFSWk6F8TQNID13ZHPl3sgDZFF49CGpWLLHe5OQh1qVrXvu5envylouiwso0PK6zxVmjsI00UmZvi4=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMbEZafwKdwG6tBJ1hhqnMRjurAszP8yFKTCLWy1XQExu8oJNVpctMIe-qQbgj9oqJR8dscbNpGle4yzUw3Gxmy-A2-3fCF0t7A_dyEjhcSfwYm22d9vrW97l_QBxXQPDwcU00jqD-i8T8Ran7Fv7xq=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/123
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/689

## [v.3.26.0305.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603050-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi file XML xuất 3176 gửi VAS lỗi.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/773

## [v.3.26.0304.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603040-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi `Xuất excel CV3131 (bổ sung) BC Quí-năm -> Báo cáo điều trị nội trú -> Mẫu 21/BYT`
![](https://lh3.googleusercontent.com/pw/AP1GczMyOGV6p6OBf_PrEOWPbweYzfvMJqsvc6Lo7nm9yDhlzMjcBDUIZhE_aAK_TM97NzFM43RgZBEGtZ96fGwLdYFL3DmqsFyBVleB0RA5tUXNmsKLALj_2J2FTfj9-uJW-KT0IUB-J92pYVAOa6S_PiSZ=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNqkCPxCmlD1p28BwElQrNlyZ_Hggn0d-KxdGCzzDCTLNTF2_---mHXv_gb7zO16ly1siyhsPOJHXVJKefLcMtLlJ9dhMNJieBoa_38w1P4rWo0qarsUq_4icmBpMVXrUW2EUyA9mBvJCOAKRidlfzx=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/765

## [v.3.26.0303.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603032-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603032-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603032-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi XML1 cột LY_DO_VV lấy double phần hỏi bệnh của phòng khám đầu tiên.
![](https://lh3.googleusercontent.com/pw/AP1GczPcPjwQCzeuTG-cPZwrxRX9o0NwkThhCJ3ndBXXhUIzDnoP6mIVjcvfe6InXwU5I0X9BcodAOZzUNRuKO4XlOZ-JG8bHVkizFXfUN1TIz0Q1M2Y7XLR4a_DRkofW2T0uim_AZ26CR0Ut0D7EuX0ByGB=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/761

## [v.3.26.0303.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603031-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi `Xuất excel CV3131 BC Quí-năm -> Báo cáo điều trị nội trú -> Mẫu 21/BYT`
![](https://lh3.googleusercontent.com/pw/AP1GczMyOGV6p6OBf_PrEOWPbweYzfvMJqsvc6Lo7nm9yDhlzMjcBDUIZhE_aAK_TM97NzFM43RgZBEGtZ96fGwLdYFL3DmqsFyBVleB0RA5tUXNmsKLALj_2J2FTfj9-uJW-KT0IUB-J92pYVAOa6S_PiSZ=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNqkCPxCmlD1p28BwElQrNlyZ_Hggn0d-KxdGCzzDCTLNTF2_---mHXv_gb7zO16ly1siyhsPOJHXVJKefLcMtLlJ9dhMNJieBoa_38w1P4rWo0qarsUq_4icmBpMVXrUW2EUyA9mBvJCOAKRidlfzx=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/765

## [v.3.26.0303.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32603030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register,Reports: Thống kê bệnh nhân đăng ký khám bệnh qua KIOS #472
	- Cập nhật Report: Fix lỗi lệch dữ liệu
		
		![](https://i.vgy.me/LYJMMT.png)
		![](https://i.vgy.me/GuD7s0.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/472

## [v.3.26.0227.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602271-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602271-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602271-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register,Reports: Thống kê bệnh nhân đăng ký khám bệnh qua KIOS #472
	- Cập nhật Reports:
		
		![](https://i.vgy.me/kTuWNn.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/472

## [v.3.26.0227.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602270-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi Chức năng Xuất excel (dữ liệu) trên lưới.
![](https://lh3.googleusercontent.com/pw/AP1GczO3vFZpc48Y-f3tCrZbSbZfr6snLRzADhidFm94alqCEHbiVrBEDkZif301x0IWhhrAdNwrNqNyhdHyAdDfQ0FgwHP3OuHG1sH91ji8eMkvbrVaDp84L6GSTphWAadl6XPC6z-LPqSG9HsQcUDYN-Pf=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/763

## [v.3.26.0225.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602251-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - XML3176: cột MA_BENH_KT và CHAN_DOAN_RV tự động loại bỏ các khoảng trắng dư thừa mã ICD khi có khoản trắng
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/687

![](https://i.vgy.me/5YyH6R.png)

## [v.3.26.0225.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602250-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung checkbox tùy chọn gửi hồ sơ XML theo 3220 và sửa lỗi Ký và gửi XML.
![](https://lh3.googleusercontent.com/pw/AP1GczOkz05IVWhcWx5XICm3Ak9DzhpwGxK-2z8zcbMGGSFHbHv7nf8DUYlQzujy_gtjC_o5k6TPhfisMbKCbnH6FsYoAwTONEHEjYxIFdGrWh-hzI9xzsokRw7-cRJDcuxMMDlP1PG8BblGNzkx3YGOOJ-m=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczP4PjsldY1B8XHcYmH4e_NB_Y9eqNG7wlGCeZI-1Oyk5_5FkuNdjzWt1s0fcfBdLX6-wwmUJBBeKYxyb-cXdBOH14eAbozld_npxkAn0keniaLLnS1hHI1XyJHE47QNCmouDKzRYtUqpa35W3nlILau=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczP_VZiEo4hyEYFSvhMldolVaLd2tt6Vhr63iSpRvwbLdk5UIe2wxqZAmoQLwyOByvYHLkiFW0VaRO2vtSgk5L6SZXLmha3gl_6x3ZpuAt21Un45_9k1XCZYA2M--HBZfYHRiESLEK5PnmVUJNjiLVrA=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOB_O6bcacc1SU5SsF5FJZ3mJLCD0D0uZeczmZVAqgW2GUkt6kgznMZsYvdnKmhT8diq4iuhvk70Qnqa3Pct_7NHZnXnedRjOgT91CERPsQQG2eXgd9eKIaKAR6tpj_1M2-cIU6KrpIMVqfSmbDvug8=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/691
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/755

## [v.3.26.0224.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602244-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602244-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602244-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Xem hoặc in toa thuốc lấy sai thông tin para taikhamngaykhi, thiếu thông tin liều dùng, lỗi tachtoa #733
![](https://i.vgy.me/qeIFm7.png)
![](https://i.vgy.me/Np8V06.png)
![](https://i.vgy.me/yF7Qmf.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/733

## [v.3.26.0224.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602243-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602243-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602243-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin chức năng gửi tự động XML3 sai tên cls so với danh mục (BV DDKTP CT) - LOI - dh-issue- #730
- 🐛:  ***Xử lý không loại bỏ các ký tự rác (không thể hiện trong unicode) đối với trường TEN_DICH_VU, đảm bảo giống danh mục gửi cổng BHXH.***
- ![](https://images-worker.tlt31.workers.dev/i/019c8e89-0e51-7527-a862-b2a2c76555c8)
![](https://images-worker.tlt34.workers.dev/i/019c8e88-d3d4-754b-bcb5-421444e46ef5)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/730

## [v.3.26.0224.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602242-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602242-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602242-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - ADMIN - QĐ 3176: XML1 - CHAN_DOAN_RV không có dữ liệu - LOI - dh-issue- #749
- 🐛:  ***Chỉ lấy bản ghi có kqcdoan không rỗng, thay vì chỉ lấy bản ghi mới nhất bất kể có dữ liệu hay không, đối với trường hợp cấu hình sử dụng chỉ lấy phòng khám cuối.***
- 🐛: Thay đổi chính: Thêm .Where(x => !String.IsNullOrEmpty(x.kqcdoan)) trước OrderByDescending để lọc ra các bản ghi có kết quả chẩn đoán, sau đó mới sắp xếp theo ngày và lấy bản ghi mới nhất — đảm bảo CHAN_DOAN_RV luôn có dữ liệu ![](https://images-worker.tlt33.workers.dev/i/019c8e4c-729c-7ce3-815e-97fe1e0a58d4)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/749

## [v.3.26.0224.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602241-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin chức năng gửi tự động XML3 sai tên cls so với danh mục (BV DDKTP CT) - LOI - dh-issue- #730
- 🐛:  ***Chỉnh lỗi mất dấu Tiếng  Việt khi xuất XML4750.*** ![](https://images-worker.tlt36.workers.dev/i/019c8dd1-d764-71df-8881-3e0813f253dd)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/730

## [v.3.26.0224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602240-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi mẫu C79 TT102 hiển thị sai nhóm theo đối tượng
![](https://lh3.googleusercontent.com/pw/AP1GczNIiZn0yHJf7VRxORqE2Rg6lyblCx_XPbtzl5J7dazmILpxZpaZEZ9307ggShWyZsml2s0rTOfipq6D7aICrAUXI5StL3sOMcePIXhd3iaryB07U2Rw_iWNurRyQhnipgDu6L8IVaKBUmF5iSHcirF2=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMMNEFhmjfGophB7CX1Y1CSf8uOu9GoE_kCuxrpceJWwkUnGLcICBNaAL7-GBqG0_uxh55LtdpYmZqgUXmSGJb6XFADQTAFUp8RWAjho3-YYisaOJzWMMAAsCeC34qmLfR7U5fcUzUSqWedlMmoRnYG=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/747

## [v.3.26.0223.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Xem hoặc in toa thuốc lấy sai thông tin para taikhamngaykhi, thiếu thông tin liều dùng, lỗi tachtoa
- 🐛: Reports còn lỗi xem toa thuốc theo phòng khám
- 🐛: Reports lấy sai thông tin dùng thuốc xem toa tổng hợp theo bác sĩ
- 🐛: Reports In toa thuốc sai thông tin dùng thuốc
![](https://i.vgy.me/RsVdZl.png)
![](https://i.vgy.me/DeN3KV.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/733

## [v.3.26.0210.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602100-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi mẫu 20 (QĐ 1399) lệch số liệu so với mẫu 20 (CV 3762) tại form xuất dữ liệu XML4750/3176.
![](https://lh3.googleusercontent.com/pw/AP1GczO-tUS0TTwBB8Sh9-qf6DvSiMzcXmCKDd88CDGjafxRp0L-O8ErQ-Ksz6ZcZGDasZXUgQuNebbzoLonFPDJN9MWfnhChartw_OmNvYkCPW8B4u8LNSaHk-PIqtHgMHb78UIkX-4A22MO9L9iFB0XKnI=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMx8C1JlJMKe1Tbk0itZ2r1ruPZGZngGKdGJtJ484Kb5OuOuzGhuO1TDVBj6_mf2_xYRpP8w1ZuSxwZIM71N3lF2EsR32wkIMyuz5tot009WITWE4_fmP--gmALhg4gPB46JK9kVfFYGCYAv6SLUpo_=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN8esPCfYM4VDsH8UMICnk2HRWMaDuG6rtUTTRVWBJO_LUd7EOhN5o8iHDeCgyLiSL0oxn-97BIrTcjirCAa1myKAZ29c_Pun9_tgcxwXPTJR7xvZcq4LQrs0FQKWYlBweMOAYKPl4HZZEWWMKmX0pX=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/739

## [v.3.26.0209.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602090-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Reports Báo cáo cận lâm sàng lọc kho báo lỗi (BV Ô Môn) #740
	- Cập nhật:

		![](https://i.vgy.me/K7GSGr.gif)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/740

## [v.3.26.0205.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602050-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Xem hoặc in toa thuốc lấy sai thông tin para taikhamngaykhi, thiếu thông tin liều dùng, lỗi tachtoa
![](https://i.vgy.me/gzJF8t.png)
![](https://i.vgy.me/rWh9Sd.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/733

## [v.3.26.0202.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602021-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602021-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602021-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Admin bổ sung Tùy chọn Xuất XML3176 - XML1 cột SO_NGAY_DTRI lấy theo QĐ4750 - YEUCAU - dh-issue- #673
- ✨:  ***Điều chỉnh XML13 theo 3176 (Bỏ: PP_DIEU_TRI, PP_DIEUTRI, MA_NOI_DEN,MA_NOI_DI).***
- ✨:  ***Điều chỉnh XML13 theo 3176 (Lấy lại: TEN_THUOC, TEN_DICH_VU).***
- ✨:  ***Điều chỉnh XML11 theo 3176 (MA_BS: lấy theo cchn trưởng khoa).***
- Lưu ý: XML07.MA_BS (đã lấy theo cchd) ![](https://images-worker.tlt22.workers.dev/i/019c1dfd-a247-7f9b-b2e0-9fa9683c261a)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/673#issuecomment-23355

## [v.3.26.0202.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602020-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: Ngoại trú-> Xem toa khám bệnh->Theo phòng khám BS.
![](https://lh3.googleusercontent.com/pw/AP1GczNG3sZDUmLtZ-1k77Q8ylA7RxNUc94QS7ZV_SRv85x41ca1blJ4-EspTnhAE1H5snJ9cjTD2woDmgqn5roWMn2JQ8StbqjxlAdSTeMk8nAaAHC5cv3XQ1DSWeFFc0-uWqWy_9Mr5mx3JT8b0tTtOVBX=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/725

## [v.3.26.0201.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32602010-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Admin bổ sung Tùy chọn Xuất XML3176 - XML1 cột SO_NGAY_DTRI lấy theo QĐ4750 - YEUCAU - dh-issue- #673
- ✨:  ***Bổ sung tùy chọn để cấu hình số ngày điều trị mặc định theo mã loại kcb.***
- ![](https://images-worker.tlt30.workers.dev/i/019c1835-896c-7d68-b946-01cb0f65b5ee)
![](https://images-worker.tlt28.workers.dev/i/019c1836-e3ef-7e31-9be0-9b2d1a52bb9f)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/673

## [v.3.26.0128.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601280-NasDHSolutions.json)</sup></sup></sub>

- ✨: Form đối soát: Bổ sung cột [Đặt lại trạng thái CHƯA gửi BHXH]: Khi thực hiện các chức năng `Cập nhật XML130 Hồ sơ được chọn`, `Cập nhật XML130 Hồ sơ chưa đúng (màu vàng)`, `Cập nhật XML130 Tất cả hồ sơ trên lưới` theo mô tả: [XML130/QD4570/kiem-tra-4210-130.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/kiem-tra-4210-130.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNtz1D4KTQ83X7pi65iyxttDT4hL4VXx80xOhPBtb2bhe4kfULnqJM1HGvVijoDuFfFjtJ-H9PswVVt2XEBux_QkcZtF_y-j2J-hiX5KGgrQNlTHOiS2InHJ_WaEIkDdGwhGRE-ddmhqaEa7niEuFOO=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/659

## [v.3.26.0127.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601270-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Tổng hợp sửa lỗi chức năng gửi dữ liệu CV3220:
1. Giấy chứng sinh: bổ sung các trường ràng buộc khi gửi dữ liệu CV3220.
![](https://lh3.googleusercontent.com/pw/AP1GczPZLY1_VHk354ouMTp4c-4G2irdeYOmK2Qq-5HUjK2UDSru9SngcjqQ1njVWI3DBHgkhK4bYtJSZfUljZNL6BqWmcz37Fv0xTghO-yfWrkSUNIsdsTEDNE8ZUeeZglggKfdLZwof9KpCjtnHWbXziU_=w1654-h879-s-no-gm?authuser=0)

2. Giấy ra viện: Sửa lỗi sai định dạng cột `ngoaitru_tungay` và `ngoaitru_denngay`, bỏ chức danh cột `thu_truong_dv` và `ten_truongkhoa`:
![](https://lh3.googleusercontent.com/pw/AP1GczO69GNSFtne59kLp722SiXI-ozojKXE6428bUjkd1zg3yAvKkhiPLjv5wLhO5CfSpWcR_ArDl1a_ezr-7JWWZUVpnhykY_JEIriRzsZIyB-1DoCoebSE0TZu-0iBXQ9_BXx25ftX9l75sebd7bi3w-p=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOzBxAYcecFx2c4YldBB9BTi6Hcrjz8eeEERWJGf7EGY8HG2GotWfPn-_MRE1mY6CIlFJyR4fmlM2cxaiOqSR47k-lMwkZvebCR2_TjTuZtPdP0t_eVgne1XP1muYjMek0s6su0HIjlQYDcuHxHRK31=w1654-h879-s-no-gm?authuser=0)

3. Giấy chứng nhận nghỉ việc hưởng BHXH: Sửa lỗi sai định dạng cột `ngay_sinh`, bỏ chức danh cột `thu_truong_dv` và `ten_nguoi_hanh_nghe`: 
![](https://lh3.googleusercontent.com/pw/AP1GczOCQvrAvkQbrwxQqr769VAmsWm0AZ3YLij7R7HQvd84EXSkj425e5uFmtEvYmpohWP_DgCrwloexU8mc0HihExJu7TCzFhcG_8S5wu3R5ZIDET7jCsaDG6McAxy5LL_rti5i-Ci3iOdMfQgbnyiHFhn=w1654-h879-s-no-gm?authuser=0)

4. Giấy xác nhận điều trị nội trú: bỏ chức danh cột `ten_bs`:
![](https://lh3.googleusercontent.com/pw/AP1GczNZMiVYvV-QNRV4uocKfxEGXlIdv5PCfy3qiwEgGwzr6DYM_RFvAeDYUZgdPeHiHZZdsTZ9SRo0HKJZ5kwZoSLXH02OeWksnGe6jfKUKoz2vrSsXTHJvHXnaWlv96yNg7hjytSp1XdAt974BrpgUZeC=w1654-h879-s-no-gm?authuser=0)

5. Giấy xác nhận quá trình điều trị vô sinh của lao động nữ: bỏ chức danh cột `ten_bs`:
![](https://lh3.googleusercontent.com/pw/AP1GczMimWouUVQYYHvdgjDE4NU0LiudSvAr1yTnWRO-vbSMyYsVXHAAHSgZS4641UyytnkatB1Vy-udMKT-dQllTMwviHq6xKYn5vltJVERIOEi1rtiDpMPCRhLYy_Q-Gu1Ag2PCwY3mJkfkz0OGGGro9rx=w1654-h879-s-no-gm?authuser=0)

6. Giấy xác nhận người mẹ không đủ sức khỏe để chăm sóc con: bỏ chức danh cột `ten_bs`: 
![](https://lh3.googleusercontent.com/pw/AP1GczPuOH9C0bWpTnpepexoLmU33G4bHlup9usd0abUR9qZVnDvyEQrQe1DTZ29OAq9att6gzpL1QpvyYidkiKykLgIukv5jR4FGxhRxv7Tjl5921xiWDxTZY4SNQ4nnbpmGARyHo8hDJiXKzdidPuYpza6=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/674

## [v.3.26.0125.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601250-NasDHSolutions.json)</sup></sup></sub>

- ✨: Chức năng nhập thông tin giấy chứng sinh đề án 06 đối tượng thu phí: Đối tượng thu phí không bắt buộc nhập thông tin CCCD.
![](https://lh3.googleusercontent.com/pw/AP1GczN9KYL4xcXp0YOFCHtMOc9uXUHsWa0bA5wy0xU7chgKA3CjYJyU_9sSMZc0uFUM0UMpPKwDW87BtzPPm2pFsXmXnXgTHDZTnDy7H-mUU1FDPU3z1DUM7ISzl87BqrZVX4zr5sXEDUC_UecgiD4CRp5U=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/627

## [v.3.26.0119.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601190-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi ký và gửi hồ sơ giấy chứng sinh và lỗi CAP_LAN_DAU bị trống
![](https://lh3.googleusercontent.com/pw/AP1GczMnlF7nKHcD2HGphdTu411pZragnixKqjqVkuLZ9lVRS2DOJ-XZgW9oGLGNX7i4UPOBclNN2uF0t4AdBXrfpE4DD6bLmoWqE48EvKGziDig2R5owBngi3wQqxbORDLx7WVNfoHFKXruiEJMbOCkmF1P=w1654-h879-s-no-gm?authuser=0)

- 🐛: Giấy ra viện => Tên trưởng khoa bỏ chức danh
![](https://lh3.googleusercontent.com/pw/AP1GczO4Slek4a6sskIdth1z3ClrNEL6ElfxGTtFEuBoluwRRm5aoG5CVD12juah-rJwGgAswQFee2PJhIdKl4kn1kUNG-Gw55PMCzP2F_XjvlVpjv0w84GNx3SUKZq8YedQeg0HQMAY4h2vbt4l5yz14qPy=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/674

## [v.3.26.0115.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601151-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi chức năng in toa khi toa thuốc có thuốc nghiện/hướng thần.
![](https://lh3.googleusercontent.com/pw/AP1GczNU7DOItniNXQkDCO6M-Ud6lX4c4W58tcfdbAv_yyJHYkAg5_lQPRjLH8_j6Hirgs1OfxixEhXUHbvO8q2HO90YB3dsVClVnAxiuCmV2zyEvQBPnf34ol8A3aQaTeBiqoxiU8y5dx9lnLB0W2ESs6Uw=w610-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN3acmuJ1TWc-VkAr6g_LiPwqJhnbfg2vx9UncW3UcyAyHUYO3nDytbAniIDtj03qzJuowVBpPZ3FpOIZAHoM7tn_M_FbeO40471S5mMrnUrVP8xkN6GetHrkdXUPOp7BC9XCUP9GFSLkL6CVqi0Wrt=w610-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/595

## [v.3.26.0115.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601150-NasDHSolutions.json)</sup></sup></sub>

- ✨: Mẫu C79: cập nhật bổ sung theo mô tả [XML130/QD4570/Mô tả XML130 - Module Reports xuất XML theo Quyết định 4750 và Mẫu C79 lấy từ dữ liệu XML4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/M%C3%B4%20t%E1%BA%A3%20XML130%20-%20Module%20Reports%20xu%E1%BA%A5t%20XML%20theo%20Quy%E1%BA%BFt%20%C4%91%E1%BB%8Bnh%204750%20v%C3%A0%20M%E1%BA%ABu%20C79%20l%E1%BA%A5y%20t%E1%BB%AB%20d%E1%BB%AF%20li%E1%BB%87u%20XML4750.md).
==> Cột 11: Quỹ BHYT trả tại tỉnh, thành phố
==> Cột 12: Quỹ BHYT trả tại Trung ương
![](https://lh3.googleusercontent.com/pw/AP1GczPFaiEbnnGvg7Ue-yGGMfw85w4iCWbMTAuS0J1qqzsuGwFU1Y-YVwUajQ6FmENEOvIZgndHXSk9OmmD4r_P27fVBrcBkfpm_lTFvjOExmWmtYheDtmaP2Ke-LbLKOSGyikTSvU4rM_rQUTF-dVRWMvF=w1113-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPzUaNKL_0uWMoLvLePo8_s7daboM2JoiE1XgpRtmZo5cwkLnm6xbolVNtnUQmt9sFvB60k1HWTW2TK8ipduXh8NIv8SyT0aUM5sSCQp2Tqc8QRggG-DSjovs21PGs5vtrF6hhgC9QQvODOB7vJiQ5G=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/611

## [v.3.26.0114.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601141-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Reports xml4750 ghi nhận sai số thứ tự XML5 (BV Ô Môn) - LOI - dh-issue- #692
- 🐛:  ***Chỉnh lỗi XML05.STT không tăng theo số lượng dữ liệu.*** ![](https://images-worker.tlt49.workers.dev/i/019bbb36-c06f-7812-a219-a9b98587132b)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/692

## [v.3.26.0114.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601140-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Cập nhật thư viện Fix lỗi báo cáo lượt khám theo BS, Sổ PT/TT
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/683

![](https://files.catbox.moe/n6hsb1.png)
![](https://files.catbox.moe/58t11p.png)
![](https://files.catbox.moe/7tlh5n.png)

## [v.3.26.0113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601130-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Lệch số liệu báo cáo lượt khám bệnh theo bác sĩ giữa các module (BV QDY CT)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/683

![](https://files.catbox.moe/xqnk7d.png)

![](https://files.catbox.moe/8hb1e0.png)

## [v.3.26.0111.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601110-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi Thuốc không cấu hình loại toa bị in 2 toa khác nhau.
![](https://lh3.googleusercontent.com/pw/AP1GczOYDhrhpSa_sxUL0BZ90OilAjTibgkIgXMf8mgTsPEMNMhHtIhkWmsORpo72l5HnVJzDCh4I8PTA3CHhaCZwK4-hhd7Y9achfake3PlqOe1lgIUODaAkS61NoGOu1b8M_kCCcHEJ30XhFAZgIGGlzu7=w1059-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczM6AEuJqUaLfPL6Ux9Jy-pm4Pk4F1qIRHdoR5rHmJQEyVCx9eP7s-TLz8FKIYlS5wQlEZtgYubLwHxmNapp-7uKUGnaOX4hrcYra_liYp7EBT8T2r5ZNXovgntO7EZF3KdnuAeIQp9YyJrpTU9oDZ0Q=w1050-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/595

## [v.3.26.0110.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601100-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung toa thuốc ARV theo mô tả [ARV/Thuoc-ARV-quy-toan-cau.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/ARV/Thuoc-ARV-quy-toan-cau.md).
![](https://lh3.googleusercontent.com/pw/AP1GczONJ4IdkH3NLQN991ltUp_zt3pa1rGddotGauVcAw1szDZ6fxaZSds_0Kko2w3N9zHC4SoT3YbpUovc1tAKM4tHrB8DyRT2xv1DlcaZfrTCWpoMZEC5aQUJ2TWALSunHYmOhZq0mQlt-cgj-wc57O7J=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPwWjgU5MfqCXeVdrAjrL-IgrISTzl8UkZQYXZpr3k1h3C1KIDAxOyWnn1T6NZPPYriBGVjGZqCQcmFweW3ph0Mbb4MDZNJ4ohaGO_dpcKz187Fs9uII4hjTJ69ke8UMVZFsgOKYqotKg-zvK7t0Ibn=w610-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/595

## [v.3.26.0107.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32601071-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Treatment/Reports: Load tự động mã tỉnh cư trú, mã xã cư trú giấy chứng sinh #633
	- Cập nhật

	![](https://i.vgy.me/cqmRoK.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/633
<<<<<<< HEAD

## [v.3.26.0107.0]()
- ✨: Yêu cầu - Treatment/Reports: Load tự động mã tỉnh cư trú, mã xã cư trú giấy chứng sinh #633
	- Cập nhật

	![](https://i.vgy.me/cqmRoK.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/633
=======

## [v.3.25.1230.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512303-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512303-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512303-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Tích hợp CKS Viettel (Token) với XML thanh toán BHYT. #616
![](https://i.vgy.me/5aZ1Vh.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/616
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/626

## [v.3.25.1230.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512302-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512302-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512302-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Admin chức năng xuất XML 4750 bổ sung XML13.ten_dich_vu đối với bệnh nhân không có chi phí cls (BV Ô Môn) - YEUCAU - dh-issue- #622
- ✨:  ***Bổ sung cấu hình mặc định khi XML13 không có dịch vụ được chỉ định.***
- ![](https://images-worker.tlt30.workers.dev/i/019b6d8a-2fe5-700a-beaf-95dfb1066e14)![](https://images-worker.tlt27.workers.dev/i/019b6d8e-87ab-7509-bbdd-855462d2ed2f)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/622#issuecomment-21413

## [v.3.25.1230.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512301-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi gửi loại hồ sơ 39 đã ký số công văn 3220 theo mô tả [BHXH/Cong-van-3220-BHXH-CNTT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Cong-van-3220-BHXH-CNTT.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNbtwpZXQLPyePZmRSTGO5Ugu1MJzJJXP_jDdQ4-Fknn4-dM6UwL7aMz7yX8tlzQ8pnSuhzW9X9Htskq-IkudVuX8DY5qMjxwQQCFJGT6I8X5bJWFwV_oUOi17yLFZxh921Vby_2ItqwJlepwsU09G5=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNCcHVssJEda5WiLaOPE0GQoDDyIkHV2r2nFdqkUseeskpjahf8eVMM1GckYXDDIn7uBQGqEM65uLO8JM8NW9V4CINNzgzh_TWWQdTemj0CY0yxmxp4l0zBAK0tmCSpWKXxfE_Xy7M0gPUIpi7IjpYN=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/674

## [v.3.25.1230.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512300-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi gửi loại hồ sơ 39 đã ký số công văn 3220 theo mô tả [BHXH/Cong-van-3220-BHXH-CNTT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Cong-van-3220-BHXH-CNTT.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNbtwpZXQLPyePZmRSTGO5Ugu1MJzJJXP_jDdQ4-Fknn4-dM6UwL7aMz7yX8tlzQ8pnSuhzW9X9Htskq-IkudVuX8DY5qMjxwQQCFJGT6I8X5bJWFwV_oUOi17yLFZxh921Vby_2ItqwJlepwsU09G5=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/674

## [v.3.25.1229.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512290-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng ký số XML4750/3176 khi xuất dữ liệu XML4750/3176.
![](https://lh3.googleusercontent.com/pw/AP1GczMQDez9jpufR-KjsoK9f6s7GQWafs_vrQ0ipw0tInchtXKhakjtdtO3O4Kd9HyexlODxXll1tbENfDtIWVr28Q8CEOX2aQiR0BukmVkCb7R835OQ5lwYlQ7fqPiP79nggXv2qSmfXws0nI44-DzOl7G=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOoo1E20sEbBN3mBr3JqAtR-0fN_w5axRLeddj2a9zfN3ZjXc85nNM2tDxwZ8Ysd7p8wZ6Zr9DuI59AE9hQetLUo7_a_inHiH-F6zyI080LFQbWHYdN90SfMlHoN0qpH14F5tFxYks_zXHHNSBQnRzH=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMWgZmbLiI8FElqSj-t1hekzt4hTFHIOvKMv9n_cd4jGdbQ55B_NqeEC-y4nMwBKlqpGyNRIKgay8A7J6eTxooImF7EiE8dJQ1PXM-JSAMP-UH077R34bPFChlZjK9lSe1bSX7933kZvOkXU7vUNmEC=w1864-h850-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/626

## [v.3.25.1228.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512280-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Bổ sung chức năng cập nhật thông tin bổ sung hồ sơ bệnh án theo mô tả [BHXH/Cong-van-3220-BHXH-CNTT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Cong-van-3220-BHXH-CNTT.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNyP4Q6HSGRQCfsWwMBom3WkX_cY-sTN6ZymEEzCfhR8qFQCypi9xoaK8vIG5ixkP3TD5qm0ETri7KepgRywwzKWstG7LmyScBV5KiMUPuKHSEWNg8tpNaifOuycH4HH5OLJSO9NWuIZG-IALwaufj1=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOYlkjXLWlCXOyUnPtY1b762E6zZYyjeetD6TD7WmnQU1BOJIBKbEJxe23GEKmhnvWgseo-wBo-mw_DfrC-B4-Mfp8qHPm-CbD2zWUeK_nfgphfjmOzNQP-OXY4lxJrB-1jIYCYCAjEF8XdDSiDP7E7=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNenMdZ5SL9ASPcVjG1VraopJUjWZ7fndqFnYD2Uyz-M3v_kdtRRw4g9pO-6aJE5LLxremgOuKpiuAZXFZLo3PJDRjbWJFlF3cSm_rlqc0mzZ36_OgdJrcph3DxDi2uX51FOlkmfiFhKCOxFIInQIVr=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/604
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/605
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/606

## [v.3.25.1225.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512252-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512252-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512252-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi sai ma_benh_chinh và ma_benh_kt khi xuất XML4750 theo mô tả [XML130/QD4570/Table xml130.bang01 - [Phụ lục - Mô tả XML130 - Bổ sung QĐ 4750].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang01%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md).
![](https://lh3.googleusercontent.com/pw/AP1GczPB_YJHh5zgpqIAHZi0Ax-CsKYdMn4H5rxWhxV_QPQEDCwKrsXlEY4csNCPKshK9gFGOhcm9YNZB4lE1dWM75joy-Up2IcQnV35l_V-htSj5DXBQ-w9fTiMNhc-l29Y5ODaIPC92qNwrv6VIvz-tBOH=w1663-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/614

## [v.3.25.1225.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512251-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi ký và gửi XML giấy chứng sinh, giấy báo tử theo CV3220.
![](https://lh3.googleusercontent.com/pw/AP1GczPCvw9_4dG7fGnKdVW6HjquRwnPArtdkKAjW0V0SZ8-Cou9jTIUhqswoQh3MI-zJ7Jqc5VAmopGv0-Ym0c6_coyNoTB7VdV6fnuBj445oujKmPd6badE9A3EBt15Dkr3IS4Mi0AMl6eVmCmcj0vnrE8=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/674

## [v.3.25.1225.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512250-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi ký và gửi hồ sơ XML theo công văn 3220.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/674

## [v.3.25.1224.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512242-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512242-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512242-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi chức năng xuất XML4750 khi in phiếu 01 ngoại trú.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/614

## [v.3.25.1224.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512241-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Form Khám sức khỏe Lái xe đề án 06: Sửa lỗi không tự sinh ra Số Giấy khám và lỗi bấm sang hồ sơ khác thì hồ sơ đang bấm Chỉnh sẽ hiển thị Số giấy khám.
![](https://lh3.googleusercontent.com/pw/AP1GczMSHEnca9VQhqsFCLoXo0QDPdGH0sHN0bfVa5jUANeVQFZlVY0YBjhi-0wJjvItEIQJLxd7sk1ZT9_fIorCoc1_D7uK8RtqS7Gfav7Oqyt1CNwoHAcKUxVq-h-btrW9VAaUb53TH3_gVgXkQ-XB0PZX=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/672

## [v.3.25.1224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512240-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Form Khám sức khỏe Lái xe đề án 06: Sửa lỗi không tự sinh ra Số Giấy khám và lỗi bấm sang hồ sơ khác thì hồ sơ đang bấm Chỉnh sẽ hiển thị Số giấy khám.
![](https://lh3.googleusercontent.com/pw/AP1GczMSHEnca9VQhqsFCLoXo0QDPdGH0sHN0bfVa5jUANeVQFZlVY0YBjhi-0wJjvItEIQJLxd7sk1ZT9_fIorCoc1_D7uK8RtqS7Gfav7Oqyt1CNwoHAcKUxVq-h-btrW9VAaUb53TH3_gVgXkQ-XB0PZX=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/672

## [v.3.25.1223.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512230-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cấu hình lấy chẩn đoán theo phòng khám đối với khám ngoại trú khi xuất XML4750 theo mô tả [XML130/QD4570/Table xml130.bang01 - [Phụ lục - Mô tả XML130 - Bổ sung QĐ 4750].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang01%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md).
![](https://lh3.googleusercontent.com/pw/AP1GczMHUM0iTM8gf48O0TICFZBwpqtfvH6tnYAwfxp9M6reFnk6XV86zfrf4qjHk2HNxDTRZH0WUURy_wgwnOXcvIpF4RnKF272xdOhs8epDfuoT8PYpoM4T2ytkxrVreenzZkmsiRag-XFTfzxgoBey3-J=w954-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/614

## [v.3.25.1219.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512192-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512192-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512192-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bản tóm tắt hồ sơ bệnh án CT04: Bổ sung dữ liệu các cột đối với bệnh án ngoại trú khi xuất dữ liệu CV3220.
![](https://lh3.googleusercontent.com/pw/AP1GczPFX65cC5pEQfoA9t-5nt9sroNLiwcozwVSTLaREyJXgbWXF9hAEFuIYZcasgzUPwiFx0a5A2LRWELxruu6ciYQhZHj68p1Pcg3OP51SsRNX5_frC4mjSfc2BmQBFk1uJKwBc2J3H1c9hQYigSY4cu-=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNPc9ntQPcbAdIVuF4Z5UheNoIemesd9CJVDo3jkm5c7QVeHkNK_NFa9GpN0SD8q92CR-8W1_-yb9pXs7TZLw43zuiFxpgpO10KMolh79Qxc_2F0axivvxkBDuWf6kr58HtPFGxZEWGM8Oo3Oi9GrrD=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/600

## [v.3.25.1219.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512191-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512191-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512191-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Hỗ trợ chức năng bổ sung chỉ số chuẩn đoán hình ảnh đối với XML4
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/585

![](https://i.vgy.me/PPSmCH.png)

## [v.3.25.1219.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512190-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi bảng 2 thiếu dữ liệu cột ngay_th_yl khi load dữ liệu XML4750.
![](https://lh3.googleusercontent.com/pw/AP1GczMwa0ycld0fUs6mUUnWPYalunBNekoZzaCoBv9ZboRk5MziJJwI3JWQfrWh94cW0arAm0r1twDzZeYe9IHilYD6TF2Z-j5IVXNcJzARBoJh6mAXFTOpAopc6vR-DSbwlULn8UJGiJT6GNut9YQCM6AP=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/668

## [v.3.25.1218.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512180-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật bổ sung bản tóm tắt hồ sơ bệnh án của bệnh án ngoại trú. 
![](https://lh3.googleusercontent.com/pw/AP1GczPVjPQLywkmKrdjAKJ6HoLZe0buIHw6G_MBnKMk-GfXYY8-cn8niSL0k7ju2A0Np4GWvg1R7sbzxNR2bgXIc2CTNw1CCbeUjsxntT5KMLGFdL3S5gbg5MBmzMvM-W45nik_bKULccfqNcE5bUHp5auv=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/600

## [v.3.25.1217.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512170-NasDHSolutions.json)</sup></sup></sub>

- ✨: Điều chỉnh theo mô tả [BHXH/Cong-van-3220-BHXH-CNTT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Cong-van-3220-BHXH-CNTT.md)
1. Giấy ra viện:
![](https://lh3.googleusercontent.com/pw/AP1GczNTd1lAqk3oGO-ZO2HQEZcVTTZXX7MMMDWXwB4nMfbw5AjCI2sP0jsJU7Gl7iuJURWHqtoyNV8ueMqGdZKpvS6uTKOUvbCvMkaExJKHYEj_XEEOeisiK709EclFiLcMi5o33ndKsoXYo8-r7Eg-yqMB=w1654-h879-s-no-gm?authuser=0)
2. Bản tóm tắt hồ sơ bệnh án:
![](https://lh3.googleusercontent.com/pw/AP1GczM2GxC6HstzEHYkrJW4sversdfp96VcvwlOuWWACr7dyMSJs4anyDChVm-2gyl73-iphHvgfRcTB9C4sF_Hg6iWhuL_AJdy_l9CkIEKdQW92Zffr_n2qTdL8zkVT_EzvmCGHFFX4TWu4Iw11W6mnHb6=w1654-h879-s-no-gm?authuser=0)
3. Giấy chứng nhận nghỉ việc hưởng BHXH:
![](https://lh3.googleusercontent.com/pw/AP1GczMlYl1jEF_fHbRkSQDk92ssv6vLNR5sGWMdzRJ2TQ5OjRkqOvaN5_5L1V_U7oFeTGKmZbSb1QIC2ESk7p77es-iwvBjV9ns1dZKXCOJbXHXi64vV6R7eK3WIrKzyqLPQBe4cFOd_aSMQTgMnvz77dNh=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/599
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/600
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/603

## [v.3.25.1216.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512160-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng load dữ liệu và ký số theo Công văn 3220/BHXH-CNTT theo mô tả: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Cong-van-3220-BHXH-CNTT.md.
1. Ký số CV3220: Giấy chứng sinh:
![](https://lh3.googleusercontent.com/pw/AP1GczMPxp36orzl6j1prXw8I1JEwOlTMAVcb3rigXJrAtzaXOYzAyWHXHlP_k7PR4ONXa67dnFR8Cjb5krh2-iJrIRm9UAxnKqyZkUfMxCzYpLJMpGaj0wSZbK-rLkdicBppIzF4hPAp7aFGWXdLP_Hdlhe=w1654-h879-s-no-gm?authuser=0)
2. Ký số CV3220: Giấy báo từ:
![](https://lh3.googleusercontent.com/pw/AP1GczPHeo6zbOe9dVKf2xCiuzZ4HDM-BVPRQ58UsS8rPygxLgmXLAAGg0WpgnxUJCUCK-52M4bVc0aXUZ18yp9MTNitb0T_hty6RINRFAUdwjCdAxGGLsI9IFfxrDBGxo8Q1sVZMVp8bKh0SzkHM_iBBgw6=w1654-h879-s-no-gm?authuser=0)
3. Ký số CV3220: Giấy ra viện:
![](https://lh3.googleusercontent.com/pw/AP1GczMiSG9Hmb-6t8Yef8zEzr6RwhRXoMilUHTSQufK2Phw-HU2B-x9QH40bJ7mg7NfZOqPNYSYtSz4mxNt35c4npRwi4VZRXYEypPfOQMq2K1aMqPf1az8VFi8vNaiHpa9waKP_orOkT0mfQjfDG6_1DvN=w1654-h879-s-no-gm?authuser=0)
4. Ký số CV3220: Bản tóm tắt hồ sơ bệnh án:
![](https://lh3.googleusercontent.com/pw/AP1GczOEi5RZMQkZ5qnVUBFNsFE6yZP4SsK37bih-tZIQao1NYmWwZcZmLpYiaRERLIh9AWofRLNcU59O24-5Ut2qq6Xj_V1qEyENNW0ie6zh6SuQcQzKfCL8RoaOL11ObIEi9rqOhGEgjdfoIMLWjR5Xdo-=w1654-h879-s-no-gm?authuser=0)
5. Ký số CV3220: Giấy xác nhận nghỉ dưỡng thai:
![](https://lh3.googleusercontent.com/pw/AP1GczMVt5TO5DGZB9hAandeGt0afgGZpo4eaLfqFYGwHUf8fegK4aWZk29J9n22XtA6v8WVF0l26eu61YLCgAoiKuXXcF0ddE2eiabMWy6cyFiQ2jVtOUQlg4or7jFYhAJXqpCRcVGJwJkqBSaa9EB4Tvci=w1654-h879-s-no-gm?authuser=0)
6. Ký số CV3220: Giấy chứng nhận nghỉ việc hưởng BHXH:
![](https://lh3.googleusercontent.com/pw/AP1GczMKtDfWX1OpkPIJU_AnKxaeelqhqw5lQrGEwIF50Xya9fj70u2SIrWEsnW-HDAXVE6c1IiM2BskkBRMDKw89z_-EqzJwvCfQTGHvCes9NstSOrDHwmws6norQFicuPEM1QFU_xUjODgPLTdXXCOz4UT=w1654-h879-s-no-gm?authuser=0)
7. Ký số CV3220: Giấy xác nhận quá trình điều trị nội trú:
![](https://lh3.googleusercontent.com/pw/AP1GczPaToZVKIEL4DzXmbNDEXLQZN3VbqqnaDS8VYD4GHP4Xa84lIDkHZohbUbpGsj6rVazFprvQhs2ii7K9m3OlnmjcByYcIxw80V71mhAVOnnS7etyiR3meANkAhSvxgn9sqRC8gdRzcJVGH7MG9JjEWw=w1654-h879-s-no-gm?authuser=0)
8. Ký số CV3220: Giấy xác nhận quá trình điều trị vô sinh của lao động nữ:
![](https://lh3.googleusercontent.com/pw/AP1GczM_eSYs9XOVsLU910bYDr-2yZGiOBvv4ueUI9zRX5i_YQIp0rgSDBbm9R-8DRo2KBTOFphTVvGcXfioz9ZCII65SABdHeE08cAgY7Tk7oGxVJNdQptvgcqIrJqYNFDqaxPhqZI1pU4UjBg_CCCSYFnK=w1654-h879-s-no-gm?authuser=0)
9. Ký số CV3220: Giấy xác nhận người mẹ không đủ sức khỏe để chăm sóc con:
![](https://lh3.googleusercontent.com/pw/AP1GczPo1qgChT0YQMoSVIDEVRHnuvwa1R63ySUWG0pB6OkuDHUkVCAO2arzH-zAsBiirrQAC3Noy74zxEANReBaGwqd3ITOkGAn7sjAZzBnqXCSRPxDOn2o-RKfdYk90tx1EO4Nph4GZpV_jhXMBKEFMMJD=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/599
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/600
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/602
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/603
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/604
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/605
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/606

## [v.3.25.1207.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512070-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi cách tính stent thứ 3, thứ 4 theo mô tả [XML130/Stent-thu3-thu4-CV24-2025.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Stent-thu3-thu4-CV24-2025.md).
![](https://lh3.googleusercontent.com/pw/AP1GczOokXTyvtd0HsDRcMMwn97xBIk0JQrM1g3TPTgdHQ7ECkwS9VJhb-VoIcaexwGYN_NQ2gjwV2rr2NG1h5mkWRBTMZrmfAwNFMJqPiwyz6CBsfBt5eqwwgxEle5jzh26Zrfq5oDb17M6BM31aJtY_tV9=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/580

## [v.3.25.1206.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512060-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung ghi nhận chẩn đoán đầu tiên cập nhật theo mô tả [XML130/QD4570/bang1.chan_doan_vao.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/bang1.chan_doan_vao.md).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/586

## [v.3.25.1204.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512040-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi cách tính stent thứ 3, thứ 4 theo mô tả [XML130/Stent-thu3-thu4-CV24-2025.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Stent-thu3-thu4-CV24-2025.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNOapjaIRlxVjQkcTJOSO8TNZGmzwlupqj0YPsWYHOklqTt1mSAgxhkua9NsWZtnv3dxWlvCE9FD4S1aXpFPttg0D3mBMYjiRc7iy0tIpyKSAMowTAdPRzneFxGDfbCIdtAjcT-Lm8k8vTubZDTWhqk=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPYY9gMUGbsLQBzjprLl5hrZlJXLKwW5i-C12lS4k74lBRQG7plr3ETeCtsq9kH2SiSajY0ddjfnVyI7f_92YfKTi8yaYe-PHDpKCluD70b-5IgzQpoluaCNiAQCtzJdxqnvpBTWy14RoQK-Z_lm5P4=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/580

## [v.3.25.1202.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512022-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512022-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512022-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cách tính stent thứ 3, thứ 4 theo mô tả [XML130/Stent-thu3-thu4-CV24-2025.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Stent-thu3-thu4-CV24-2025.md).
![](https://lh3.googleusercontent.com/pw/AP1GczMi7oYbvvcsQEEbD_caW4KKURaDsJMww5KXskFymT8pQjcSQF0RLdUuogRXFUuDwuCe4KHwqd-HFfH1nkiWBMNb_3bJrPssvzlw9N5sCQIEbucZE0MM90S6RqkQBMQATtaUTB-RDQ2LFkxGELHzsGEs=w1658-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/580

## [v.3.25.1202.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512021-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512021-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512021-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi module Reports -> Đối soát hồ sơ XML130 theo QD4210 -> Kiểm tra và cập nhật hồ sơ XML130 load dư những hồ sơ màu vàng.
![](https://lh3.googleusercontent.com/pw/AP1GczOKABJKq0JPw1D4u2C5SVHZEynTNP2kKCBl9uKU6MbIM8BbVDk5QGWkqynMNB_HknOLLAMzwnhXUtXW2HeKziUaPRQDBjWTvl72arSLdk_-3mGvcBe6FZCn1hK8FWW6KeR9FCUA3rwaGpTfDCbpVCNR=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNt1kRDtG9BWLAbYoimuxG14MUFIk6MVxI-faxcFKWBArV439u6XkZaazqHBxJv4WOwyElxIPVaFAqEvlyCknoGxoJPajgKM1ZUsioNpw30wFxFZvvTpFiy-T4tGMBFu7w52zIol-eKRrDQ_IDV1G4T=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/647

## [v.3.25.1202.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32512020-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi module Reports -> Đối soát hồ sơ XML130 theo QD4210 -> Kiểm tra và cập nhật hồ sơ XML130 load dư những hồ sơ màu vàng.
![](https://lh3.googleusercontent.com/pw/AP1GczOKABJKq0JPw1D4u2C5SVHZEynTNP2kKCBl9uKU6MbIM8BbVDk5QGWkqynMNB_HknOLLAMzwnhXUtXW2HeKziUaPRQDBjWTvl72arSLdk_-3mGvcBe6FZCn1hK8FWW6KeR9FCUA3rwaGpTfDCbpVCNR=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNt1kRDtG9BWLAbYoimuxG14MUFIk6MVxI-faxcFKWBArV439u6XkZaazqHBxJv4WOwyElxIPVaFAqEvlyCknoGxoJPajgKM1ZUsioNpw30wFxFZvvTpFiy-T4tGMBFu7w52zIol-eKRrDQ_IDV1G4T=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/647

## [v.3.25.1128.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511280-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cách tính stent thứ 3, thứ 4 theo mô tả [XML130/Stent-thu3-thu4-CV24-2025.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Stent-thu3-thu4-CV24-2025.md). Lưu ý: các stent từ thứ 2, 3 và 4 phải cùng mã hàng hóa.
![](https://lh3.googleusercontent.com/pw/AP1GczOWfuIqlBRZQdJ6Fc68ArBbN1EVhB8hGu-FYmAHGcMBFGmsXVEXYFh1WkGh2P3g8b6uLExBmQ0azgerW73JKvsw2sjHfjfJe41t80Bagq-m_O0mYysQBbnSCGZzXCnC25DVX4CJcx3rf8-8nYavZYJW=w1656-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/580

## [v.3.25.1126.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511264-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511264-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511264-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Reports chức năng ký XML giấy chứng sinh đề án 06 (BV Thốt Nốt)
![](https://i.vgy.me/z5angT.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/639

## [v.3.25.1126.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511263-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511263-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511263-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Reports chức năng ký XML giấy chứng sinh đề án 06 (BV Thốt Nốt)
![](https://i.vgy.me/z5angT.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/639

## [v.3.25.1126.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511262-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511262-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511262-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cấu hình lấy chẩn đoán ra viện đối với hồ sơ khám ngoại trú theo cập nhật mô tả [XML130/QD4570/Table xml130.bang01 - [Phụ lục - Mô tả XML130 - Bổ sung QĐ 4750].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang01%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNhYsTQTp-ge_cJROeHuypsTut15xZ9ywWirItIbXe92eIsKXj6H75tQTyYAjSKl5mIw2CnyM5bTdlFLmnOBPegp_PRIqwT5ceVURkpzgMalLEiNnCt1zHmdlV96r3V-S1_3Eq_Zgfmuhs25eLJU02I=w1160-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMjE1vzgDUT7hg6Iuz3m0M64YdToJ50nCfzCTXD_Os-pSM0fguTl4J5x5d5VjDroYPxqlTupQhBabeZqA0pKeUZACM1cNiE4diPxJD6Y9TegPsiGG8geGUWs5R24g5qhQ10VACnD9XdgvgEOn8-4mV2=w1246-h494-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN2lWfBJHlTRHgnppLwh_f_cB7NhM_tR73us4A-blHwI-Vi0UuhOO6XmwOxqhN_G44UBLDzsGnxvtE9KU2Y7tVNaCR_kievD0aeeY7wJDDJ-kgTpW2llSvRCwNBK80uRxvkapSH1xYvsPsLSoo9FtDJ=w1658-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/576

## [v.3.25.1126.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511261-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Reports chức năng ký XML giấy chứng sinh đề án 06 (BV Thốt Nốt)
![](https://i.vgy.me/z5angT.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/639

## [v.3.25.1126.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511260-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cấu hình lấy chẩn đoán ra viện đối với hồ sơ khám ngoại trú theo cập nhật mô tả [XML130/QD4570/Table xml130.bang01 - [Phụ lục - Mô tả XML130 - Bổ sung QĐ 4750].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang01%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNhYsTQTp-ge_cJROeHuypsTut15xZ9ywWirItIbXe92eIsKXj6H75tQTyYAjSKl5mIw2CnyM5bTdlFLmnOBPegp_PRIqwT5ceVURkpzgMalLEiNnCt1zHmdlV96r3V-S1_3Eq_Zgfmuhs25eLJU02I=w1160-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMjE1vzgDUT7hg6Iuz3m0M64YdToJ50nCfzCTXD_Os-pSM0fguTl4J5x5d5VjDroYPxqlTupQhBabeZqA0pKeUZACM1cNiE4diPxJD6Y9TegPsiGG8geGUWs5R24g5qhQ10VACnD9XdgvgEOn8-4mV2=w1246-h494-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN2lWfBJHlTRHgnppLwh_f_cB7NhM_tR73us4A-blHwI-Vi0UuhOO6XmwOxqhN_G44UBLDzsGnxvtE9KU2Y7tVNaCR_kievD0aeeY7wJDDJ-kgTpW2llSvRCwNBK80uRxvkapSH1xYvsPsLSoo9FtDJ=w1658-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/576

## [v.3.25.1121.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511210-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Điều chỉnh cột bang3.ngay_kq theo mô tả XML4750.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/627

## [v.3.25.1120.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511201-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511201-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511201-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật lại định dạng kiểu ngày giờ khi gửi MedproPKH (theo yêu cầu của Medpro).
![](https://lh3.googleusercontent.com/pw/AP1GczPE5XKYjnC0boMtYAyWwikerD84rskSxVp0u9nahdkhlLo1X_pi7iy5Pq7cCXuyMt-E1J4AWjm1yjeVakajPW94J0RTldNCWoPIVBFDXQ15zm1vrgX76PnSwI6XVeZKm5ENEAsDaZFRE4uURx4btlLz=w1654-h879-s-no-gm?authuser=0)

## [v.3.25.1120.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511200-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi xuất dữ liệu XML4750 không lấy được ngày kết quả XML3.
![](https://lh3.googleusercontent.com/pw/AP1GczN2sAcCYM0ZNjKv7pWgQZ_tM2fruHvN46ua-nI0bj7bu5PWoHrCMIQMppJn1yQptI5E6IWud7ZkN3TJX_kLw2HKv1R1sOwQa_sb2fQb1nVEByzqIuDOjtJRT16abC_xRAsd2PsB16kiIiFJ3727fpQI=w1656-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/627

## [v.3.25.1114.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511141-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi thống kê báo cáo các mẫu ngoại trú như 79, 25 khi gọp chung với BANT.
![](https://lh3.googleusercontent.com/pw/AP1GczNP6FMM6n55YxhxCfFJBMfrU2coqOymET_0FlIfbaHaiBAiyTW104fy5RHv-IoXjF945X9kni8LJThPg5fkN8dCmI4_huUH6_aj3WSl_wBwiZCGwW378riUOupJfUSR8yGAnudbbvjRvEXcieZfqlKC=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNyRVSYW39sk4Uyk6iMx6LZib4h0TJThQG_ZK7buxXde8U8iFSv2hFjA0MDbyuqE4lSvC8w_ElkwTThYCInxEY4uLWURCpcaDOgrjJvGa7Bc76jZlnhv7Io2u1XjMHKtk-OdMqlG0GksSLRVPrFBncr=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNaLQPOyO1oX5-aGBKxjGZ9anmLzRfvujeaPwBA63U5OLnbX33pVnhXI0KcuCis33rpfFbcMKrhGLpnXYCm-1pOi3x6B3NOvTPok7pz4AUQX0lbuJtLTMaOsAO4Q6gZrGWG2yiyW1aAdYu4swi9YRNk=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN6QoSKq4CMuKylr6nYXJzvFG2l4HQn0qc5OHKn0SQulvoAUyEFxgKU3kRS8UbJhgttq2Eua3SdiVhx8UQZWJNFJ4tKESZtVNQ5Sg22mWOwC8GiK46ZsBf9Q2PfvAullLOkwDUpv1tfd534c0C5iA0p=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNnKU5OMK7n06vrgI09xqBSxZpwI268twr-Y5ImlW1xkir-7bLPNUNcAiROu5bixcgPBMs8-xLhY8Bk-ziy5apXywazYBTiBT5fo6l_XqccZhXjHICDplD-vsRqP0KG1hpyi42V29VO_tur2Fss31Gj=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/620

## [v.3.25.1114.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511140-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng gửi dữ liệu MedproPKH.
![](https://lh3.googleusercontent.com/pw/AP1GczNWIgmcHDoIo1pfPtitw43bFB1fKHmL7RN0G1oNAo0LsPEr7NxgcjRnOfb5_VFXQwhG6tunoGIrPGDa5vhQHJjL0bA2hiQ5la7j2BIwj70HCdbovC8WlY89VrlYIBGxY9krRQjPT6VpQT-rYj8_OvHK=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN8MsN0T7mZER0kLxcxuObWOJeYjb7RyCS1QWd4pVsroWc9fBbTnX-Ok-rFD0eEK0kNU9-WfrNvb86a7mFhVQ6tXVvUNjMHi0kSrrats6L4l8G-gSf_UDk9Aa4BB0cONEfCzBMwIe1jPPI5si5ZmosZ=w1654-h879-s-no-gm?authuser=0)

## [v.3.25.1113.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511131-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng gửi dữ liệu MedproPKH.
![](https://lh3.googleusercontent.com/pw/AP1GczNWIgmcHDoIo1pfPtitw43bFB1fKHmL7RN0G1oNAo0LsPEr7NxgcjRnOfb5_VFXQwhG6tunoGIrPGDa5vhQHJjL0bA2hiQ5la7j2BIwj70HCdbovC8WlY89VrlYIBGxY9krRQjPT6VpQT-rYj8_OvHK=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN8MsN0T7mZER0kLxcxuObWOJeYjb7RyCS1QWd4pVsroWc9fBbTnX-Ok-rFD0eEK0kNU9-WfrNvb86a7mFhVQ6tXVvUNjMHi0kSrrats6L4l8G-gSf_UDk9Aa4BB0cONEfCzBMwIe1jPPI5si5ZmosZ=w1654-h879-s-no-gm?authuser=0)

## [v.3.25.1113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511130-NasDHSolutions.json)</sup></sup></sub>

- ✨: Khi xuất `Mẫu 03 - Giấy ra viện` nếu cột `SO_CCCD` trống thì cột `LOAI_GIAYTO=0`.
![](https://lh3.googleusercontent.com/pw/AP1GczNodP_R4U9PCPCpOb4mUEjizJL0AeXIvhoLrxcTHzI0r-Ixag-tbsnL4hvvvp2_V4tqcq4w5l_VTf_m8ubqZdpY8qRvJBE8zdQ-4AXSIWtFo1YMOWMMHMx4FIVYqDlvwg7M4A2qIjVK78oLDXqXcUV1=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/522
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/552

## [v.3.25.1112.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511122-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511122-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511122-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - Phiếu Phẫu thuật: Chọn Mã máy nhưng không hiển thị tên máy - XML3 không load được MA_MAY - LOI - dh-issue- #617
- 🐛:  ***Chỉnh lỗi không lấy được XML03.MA_MAY (Lý do, trong danh mục không lưu dạng Upper, mà lúc lập phiếu, lưu dữ liệu trong bảng current.phauthuat lại Upper lên).*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/12/DESKTOP-2FLMTI6-explorer-2025-11-12-18h41p24.397.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/617

## [v.3.25.1112.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511121-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung thêm yêu cầu này cho các mẫu:
1. BC tổng hợp ==> Báo cáo khám Ngoại trú ==> Báo cáo tổng hợp
![](https://lh3.googleusercontent.com/pw/AP1GczPXrXYq9wedHHBO8WfBh0QA1HQjve2tZJY-3X_4pOv69rdnGnLFXJj_QvGx8kXoYl4vtdvbz13JRwcrwhUNzSn3nHIhlaFuricikl18EcNOkXZEMIGb7N_sov1KFuCxQc2gt6l4iK3uFvwKcW5x1zT-=w1654-h879-s-no-gm?authuser=0)

2. BC tổng hợp ==> Báo cáo khám Ngoại trú ==> Báo cáo y vụ
![](https://lh3.googleusercontent.com/pw/AP1GczMp0iTLemJcsWSYdu4IiPUmLRPXbiM_doWikbXA9l-RHihxFVP0IKpdAgHZdWt-8MMQIwdbuh_yue5BEgE3EslPEELC3OVp3CnG6M77y72NXmTLuG4bUiWO9nb1U7QavI7QA1fygJA77NuMfBbix1YM=w1654-h879-s-no-gm?authuser=0)

3. BC tổng hợp ==> Báo cáo điều trị Nội trú ==> Báo cáo tổng hợp
![](https://lh3.googleusercontent.com/pw/AP1GczM51OviYrHbj3Br2ypM0O3W7EpLXw1vE1Ju-b7aAonueKVRYIex8GhDrykY20CnT8R17GlKcX5VjDWvZG2NjO4nNxx45Z788Pk1MMSsH2LqPrYU5Og5I2gmWAe-RItGWORqjSuSxeEP9-zRi9pjD1Ih=w1654-h879-s-no-gm?authuser=0)

4. BC Quí - năm ==> Báo cáo khám Ngoại trú ==> BC Tổng hợp
![](https://lh3.googleusercontent.com/pw/AP1GczNGx6z8FNOnmU9M9h2jARNMYgtFOoFYxcROgrmsxDUpkECpf-KbuRpk1n2bEjOz-XSH9Dq-XaKG6J4Z8WJMI6d3kE7C3PWI0zQKCMOwo9v_8DNr5bh6c6MOiutgH6subggLdFHRk4fMlEWWX02Tvjh6=w1654-h879-s-no-gm?authuser=0)


5. BC Quí - năm ==> Báo cáo khám Ngoại trú ==> BC Y vụ
![](https://lh3.googleusercontent.com/pw/AP1GczPt7QNrUgN8iQ-d8hA7FiXFAnaQv1zeX_cBAekaCcyS5LkZsGuQPPF3eSe-WBGedwEfI2W7PXx7jo2JCEka7bLXJ3KVyYOILTnmxoD7P8QAvUSFkfDkrbeWAsZWCRcxd3iJJGq4GBkO_bPdycRPdqt4=w1654-h879-s-no-gm?authuser=0)

6. BC Quí - năm ==> Báo cáo điều trị Nội trú ==> Báo cáo tổng hợp
![](https://lh3.googleusercontent.com/pw/AP1GczNfKua5a76nHIDPhSxFd9j-caSno3es1PFsi6DP5gWsl71hC1RmLuyzjfVahsNT57ZcCMCt8EX_DmAymjy2OArvRuLHJKv_N9uVrEQRCj8rOAJBVULtdRlBn13yW884owcq0NiqOGdO3suFLdQZzCQC=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/512

## [v.3.25.1112.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511120-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi load dữ liệu sổ xuất viện.
![](https://lh3.googleusercontent.com/pw/AP1GczP1PKfjo90U0TTo1d_zunbYIEXzwShxGzmxV4pEYA1bxM4aO8ILF-1ybedkYBy1zU9H5avUM2eP4ayIqEF3fDk7E_w1hoNwzDTfPyx1OhJgVIU4lHRXfC5HyVqfxmhrK5B1sQQOy5_sfheRYEw2bioO=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/522

## [v.3.25.1108.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511080-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ xuất loại giấy tờ theo mô tả [THONG-TIN-BENH-NHAN/Xuat-Excel-Tom-tat-ho-so-benh-an.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Xuat-Excel-Tom-tat-ho-so-benh-an.md).

![](https://lh3.googleusercontent.com/pw/AP1GczPiQEfWLWLXCfYyTyeNQPPKeXG3XXVzQGv2n9yKUxHkC84Xj1C0GiIXqqfV-1wJ9TqRfEJZ3Tw6DXiYABXl1UysrTj232vniF9mjwdrJPlG4uNZzWo8PV5xi7klHmHrsCOzO5qxAdBdIB04hmXhWjka=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNuV_glY37HY97oKRFJl331AMwBvH_maznlNBe_-WSfCvlVk_EpvMDEmNEhkvs5_PyXM-B9-rZPjd_FW_QyCQy1PFWfd-AE1mywKQ6RTBeMOLE6nMRlrkTVv9pgexWP6d7CDmZ6pUtvJBfQsk7pljrO=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/552
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/522

## [v.3.25.1106.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511061-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng ghi nhận chẩn đoán sơ bộ theo mô tả [XML130/QD4570/bang1.chan_doan_vao.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/bang1.chan_doan_vao.md) khi xuất XML4750, cột `bang1.chan_doan_vao`:
![](https://lh3.googleusercontent.com/pw/AP1GczPPLQrg0O_KsVekrxgR9tetGMZFB8cz3ZO0F2-XRMzE5pbP4k4iLOGBkRgNa1g-jOBAi87YUCT-fV-POUTmsrpBmhku72u0ZfjOtijSmDSNnumpAavw8QldzxlZfkGk42Utj8P56slLr9kSFcYo6vWL=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/553

## [v.3.25.1106.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511060-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi xuất các mẫu BHYT theo tham số `rp.matinh`.
![](https://lh3.googleusercontent.com/pw/AP1GczNDB6J8wgBp1mAM1S2die5mPIsOOH5u_cx09B8MX8GjvrUJ_pCCDw9xWqCJq1DgDrbzPnLjEFI5Bxeow7yU5ZspQNg8PNWmlZG3bH2_hfpJPG4_Uzckslc3uyUjBL8nynlxquOZvxm4WJdAWsguJ73p=w1079-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczP_l38joeNjDiMb0BcWzgCIE3b0H0suJ7VUCJeqkttV9UKuCZXAHa4TAQuTt5sV-sMI6dcyp2gle4ya8ppeLGPgbiqn0uDigmJFmqCCvNxxBin7RbzsSkgLfjVFbGGwDQTnVW0EGWfDAk0QprSYWyB0=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/512

## [v.3.25.1104.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511042-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511042-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511042-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi `MA_DOITUONG_KCB = 1.3`: psdangky.trangthaichuyentuyen=2 -> mã 1.3 nhưng phần mềm xuất mã khác.
![](https://lh3.googleusercontent.com/pw/AP1GczM-wVtPzqsiA6dPz1NmR36ddrJr9UJbrfWGZC6o8mWKNG29FORdmpaNfmJ2mXf62kn5kU1QTyUlBzwolkGdOaRxZLGJ3h9TwF8Nx48G-kEOSWzddSKUT988HLbd_lHdE1Olz4wNOexV8Umm-O7HFFYo=w909-h319-s-no-gm?authuser=0)

- 🐛: Cập nhật Mô tả: [XML130/QD4570/ma_doituong_kcb_qd3276.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md). Chi tiết tại tại sheet `[MA_DOITUONG_KCB_3276]` của [Google Sheet: MA_DOITUONG_KCB_3276](https://docs.google.com/spreadsheets/d/1BJ-fbwLxY8W1kzgqmW-xd6CwgVw1g28TUTcZxblSans/edit?pli=1&gid=1845462824#gid=1845462824). Gồm:
1. Tại `MA_DOITUONG_KCB = 1.18`: Thêm điều kiện của ngoại trú `&& system.tuyenbv = 3`
![](https://lh3.googleusercontent.com/pw/AP1GczNvX7qZxsC5btnpJNggc1WqF9pTulC15OANKj0lSJm-GV2lqvzxJaqncr9sTphOM38iNKKOZ83N7cqfVCGEHaKklggV-vh6zPCtRg7MIn3UoB65Byl7k7dkHBBOZ3dYpswo5rzHIGMq6q38LNQq8xoj=w1239-h210-s-no-gm?authuser=0)
2. Tại `MA_DOITUONG_KCB = 3.2`: Điều chỉnh điều kiện của nội trú `system.tuyenbv = 3`
![](https://lh3.googleusercontent.com/pw/AP1GczM00wHVkCVMbD3l3d05KKfvXfI3EyqWMbIGgWIrclUEZ9qaKxi-WN_xU9KpLFEAj81GRUTgm0asyBHq3EFWQsn0ezb-xQ7vUT4I5TlQ0e4TpJZRL6nzGMbWT1YJYOcHKeEMaAoNyCoIMX7p-99h5ziO=w1299-h127-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/537

## [v.3.25.1104.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511041-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - XML13: Ten_dich_vu tối đa 4000 ký tự - LOI - dh-issue- #524
- 🐛:  ***Xử lý lại XML13.TEN_DICH_VU (không lấy tên vật tư).***
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/04/DESKTOP-2FLMTI6-explorer-2025-11-04-15h05p11.457.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/04/DESKTOP-2FLMTI6-explorer-2025-11-04-15h03p50.125.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/524

## [v.3.25.1104.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511040-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Prescription không ghi nhận phần trăm cùng chi trả khi tổng tiền bảo hiểm lớn hơn 15% mức lương cơ sở - LOI - dh-issue- #606
- 🐛:  ***Chỉnh lỗi tính sai tiền Miễn cùng chi trả (khi không có check mienchitra, mà lại có ngày miễn chi trả ngaymienct). Xét đồng thời 2 điều kiện, phải có check mienchitra.***
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/04/DESKTOP-2FLMTI6-explorer-2025-11-04-09h46p16.603.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/606#issuecomment-18290

## [v.3.25.1103.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511030-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung Xuất file Mẫu 03 (Giấy ra viện) gửi cổng BHXH theo định dạng XLSX
![](https://lh3.googleusercontent.com/pw/AP1GczPsG8mbcorZnGrbDOZJ4uyV_MwZvRlr8E01ZKi20BpiyWmG8UJ6IdkpaO7knfX5Ipe0Dk-yw3EPxmHrVgOafVDCIRfl2ZI8Hdp9QjGm96TRdUNzcF4LThIcx5_AeUzNp8rxqjdP6gDQLOF5HPWJdl4d=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/550

## [v.3.25.1101.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511011-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511011-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511011-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật lại code theo yêu cầu
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/01/DESKTOP-2FLMTI6-sidekick-2025-11-01-11h21p24.897.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/512

## [v.3.25.1101.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32511010-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Chỉnh lỗi khi XML4210, lấy hồ sơ 1 bệnh nhân theo mã bệnh nhân, nhưng chức năng đối soát lại lấy những hồ sơ khác

## [v.3.25.1031.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510310-NasDHSolutions.json)</sup></sup></sub>

- ✨: Thay đổi cách tính bệnh nhân nội tỉnh, ngoại tỉnh trong các mẫu báo cáo BHYT theo mô tả [BHXH-THONGTUYEN/BHYT/Xac-dinh-the-BHYT-trong-tinh.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/BHYT/Xac-dinh-the-BHYT-trong-tinh.md)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/512

## [v.3.25.1029.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510290-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật `ma_doituong_kcb` theo [Quyết định 3276/QĐ-BYT](https://gofile.me/78TQg/twkbxNC6l) và theo mô tả [XML130/QD4570/ma_doituong_kcb_qd3276.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md) khi xuất dữ liệu XML4750/XML3176.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/537

## [v.3.25.1028.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510280-NasDHSolutions.json)</sup></sup></sub>

- ✨: Điều chỉnh ngày kết quả trên các sổ kết quả khớp với ngày kết quả của xuất XML4750/XML3176.
![](https://lh3.googleusercontent.com/pw/AP1GczOa2oYrlGMrT6lxzTnniAgA_wjUsnUvOCOaDTj51LLzwcUwZVexOKn04xYOUswAcDGODsxJgYReVTdnSX1m8ptHl8qdO4kcAiXqCWbx1vaB4WLnD05mv_nkfB2zg2MmYlu7taz9fKNlNRs2swyg_5D_=w1581-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMA-m-3xDmrNC74DBGgab4bZA3Zrafz9RYywtp_o2rNfOqmTTG1J4DxPYn_vtR1U4sQzfKcpD-qbNrH6wiLOSKaLr6ANMxr5vIDaHdmwCRNe-f96n8c_uGCfq3P99n0d15MTJhBnEPlkOQ2b6DOEr3w=w1588-h879-s-no-gm?authuser=0)

![](https://lh3.googleusercontent.com/pw/AP1GczMvA6w08ZHlAvFlO55X9cCsnkEXgDVHe900SigD91zK0OgRGD8O3_u9eTtkQkHOckBmKhRD50XpXIWloYDM7uY-10t8vWBMlGGBA7gdE6wdMT0a8gYCTF6OvWUj6ciQaxkoHmiiO6OYyPWN01C1UZXc=w1573-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPG3LsHpnCJWI4mZJYH2ep6kK9KL2L-zCxExNg1LW6vqI4RztuHcdh6MatjcD-Il-9emx-z3YQ6UCxRuC8YJfxLT56s-9w3upAQB4778BN2ppzF8cE9lAMigtoevcpIJDAg4DhjwBHbV8dsr2b7jjZc=w1584-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/68

## [v.3.25.1024.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510240-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Cập nhật chức năng xuất excel mẫu 07 gửi cổng BHXH báo cáo phiếu nghĩ ốm (BV Thạnh Trị) - YEUCAU - dh-issue- #533
- ✨:  ***Chỉnh lỗi sai thứ tự `loai_giayto` và `so_cccd`, áp dụng đối với phiếu nghỉ ốm và dưỡng thai*** ![](https://i.vgy.me/FWSn9D.png) ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-24-08h07p51.743.png)
- ✨: ***Mặc định xuất Excel bằng `xlsx` trên phiếu nghỉ ốm***
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/533

## [v.3.25.1023.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510230-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Cập nhật chức năng xuất excel mẫu 07 gửi cổng BHXH báo cáo phiếu nghĩ ốm (BV Thạnh Trị) - YEUCAU - dh-issue- #533
- ✨:  ***Chỉnh lỗi sai thứ tự `loai_giayto` và `so_cccd`.*** ![](https://i.vgy.me/FWSn9D.png)
- ✨: ***Mặc định xuất Excel bằng `xlsx`***
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/533

## [v.3.25.1021.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510210-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Mục quan hệ phần mềm cho chọn chữ Ba - Cha, Mẹ, Má - YEUCAU - dh-issue- #523
- ✨:  ***Chỉnh lỗi, họ tên quan hệ không theo mô tả trường hợp xuất bằng chức năng (bỏ chức danh).*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-DebugReports-2025-10-21-10h17p34.703.png) ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-21-10h18p00.548.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/523

## [v.3.25.1020.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510200-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - LOAI_GIAYTO tự động lọc theo điều kiện (Các mẫu xuất file gửi cổng: Giấy nghỉ ốm - Giấy nghỉ dưỡng thai, Giấy ra viện) - YEUCAU - dh-issue- #522
- ✨:  ***Chỉnh LOAI_GIAYTO theo và phân loại theo độ dài `cmnd`, nếu rỗng sẽ là 0.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-%25pn-2025-10-20-14h53p15.379.png) ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-%25pn-2025-10-20-14h32p53.501.png)
![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-20-14h47p19.121.png) 
![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-20-14h52p04.450.png)
![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-20-14h41p05.087.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/522

## [v.3.25.1018.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510181-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Mục quan hệ phần mềm cho chọn chữ Ba - Cha, Mẹ, Má - YEUCAU - dh-issue- #523
- ✨:  ***Đối với đối tượng Trẻ em xử lý nếu không có chữ Bố, Ba, Cha trong loại quan hệ sẽ đưa Họ tên quan hệ vào thông tin Mẹ.*** ![](https://i.vgy.me/mYOMvZ.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/523#issuecomment-17170
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/505#issuecomment-17167

## [v.3.25.1018.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510180-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Mẫu số 03 Giấy ra viện - Bổ sung trường dữ liệu xuất excel gửi cổng BH - YEUCAU - dh-issue- #505
- ✨:  ***Đổi tên field: TENBENHICD10, lấy thêm chẩn đoán phụ.*** ![](https://i.vgy.me/5C7PgJ.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/505#issuecomment-17167

## [v.3.25.1013.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510131-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Mẫu số 03 Giấy ra viện - Bổ sung trường dữ liệu xuất excel gửi cổng BH - YEUCAU - dh-issue- #505
- ✨:  ***Bổ sung field: `LOAI_GIAYTO`.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-13-18h19p28.979.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/505

## [v.3.25.1013.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510130-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Reports: BV Tâm Thần ĐT: Thống kê thời gian khám bệnh ngoại trú báo lỗi - LOI - dh-issue- #570
- 🐛:  ***Chỉnh lỗi khi xem dữ liệu.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-13-15h57p13.291.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/570

## [v.3.25.1010.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510100-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Mẫu số 03 Giấy ra viện - Bổ sung trường dữ liệu xuất excel gửi cổng BH - YEUCAU - dh-issue- #505
- ✨:  ***Bổ sung các field dữ liệu theo yêu cầu: SO_CCCD	NGAYCAP_CCCD	NOICAP_CCCD	BENHICD10	TENBENHNICD10.***![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-09-08h53p57.527.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/505

## [v.3.25.1009.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510090-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Mẫu số 03 Giấy ra viện - Bổ sung trường dữ liệu xuất excel gửi cổng BH - YEUCAU - dh-issue- #505
- ✨:  ***Bổ sung các field dữ liệu theo yêu cầu: SO_CCCD	NGAYCAP_CCCD	NOICAP_CCCD	BENHICD10	TENBENHNICD10.***![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-09-08h53p57.527.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/505

## [v.3.25.1007.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510070-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật/thay đổi `ma_doituong_kcb` theo mô tả: [XML130/QD4570/ma_doituong_kcb_qd2010.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd2010.md)
=> Thay đổi thứ tự ưu tiên:
![](https://lh3.googleusercontent.com/pw/AP1GczPIMIp3Zb2ii38ELIOeOPdf4tItbeMP-Rldxngmg0drpRa5D2r4GIHgP0AYd5YOlQs8kA6bRkXiPJ44QJrfg6BRn9_z73ZEDUr2yW0eiXPnYzUTHMq8QTjDoiIABDmSVd4_xZ51yjElmzVh-EjVuG9C=w1534-h608-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczPdmIv7XLQM1x2scHDonWeZwE1Kly-gaUqU22lw6-HSM99W--4zD7wBbBt4Aqltnc1oIr7_KFHaXnx7J_hGCK-SComzeuxBQNUYadWhFwKZZTX8_-4TAZxDWIfKrRKbsAUaoslLKVJ80gAIacLhUdtw=w1658-h879-s-no-gm?authuser=1)

=> Thay đổi điều kiện đối với `ma_doituong_kcb = 1.2`:
![](https://lh3.googleusercontent.com/pw/AP1GczPEUwlFeHlv2oHFVrZMcrTcisPnUyeKpiAeQeW04QEB4UOz_7vZqeJ0pmoV5bpeHHBJCVsk2sNt-fT8rXINLRRp4_jHkQQp1Okkq6y9kOgLEd0dDJt0W-UGsSRDCIM_TXQaHv7JVLTFPv289CZxXE-3=w1397-h387-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczMA6L-UhO2XZcuUVDUkai-ey5fuITAE9_v6oDWVxgW3lz_CWBQFihi_BVLeRpJb7oCFY2GUG6v0pNP2s015Fmz-XTgJ-6IDdOE5tUecWDo_2nWvFVpTIO88VZXaHkX4XQVaSesUcMlz7KPTxSPyJzx7=w1654-h879-s-no-gm?authuser=1)

=> Thay đổi điều kiện đối với `ma_doituong_kcb = 1.7 và 1.11`:
![](https://lh3.googleusercontent.com/pw/AP1GczNyDlPSKW7kQLRJG-xWgy6L3y3-SyJItWCeAZN8zsth4L6ZMnQbIxuNuuYdKPPApEnR7aOpWGGSiDOxEvRwafbCboQOHXiZOZF35kbyZaBNcx44ijW27oQhg5hj7HBKUClxC8HjynKIWWdC4a_Kybn9=w1411-h604-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczNg4qBeCX-B8tT1-SbdJRa2dsnRuTj8JmjGs2snT86nJYVkQuJ4OP339Nz9epgR87R-GHHQa7CiuIkEFNr1MRvow1bGGjSJgG--iC8NMTYShliA81Me209qHY1XOxLIwbgnpWucw3riMcRVhzwheCBP=w1654-h879-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczNAC6VQj7bD-4EIzmLabFfMQrbzy-HUPAcjbsmR30lrgcPK-zmF02j_VGcFgzz82Zt_iAkDfNCh4RIdO95BQ7DJT0O2WGCJs5ESJ25Jvp4Nqisz-ODKV4WIdTouSxO2nmArBk1TLlOlmhglxlYmZvC9=w1658-h879-s-no-gm?authuser=1)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/376

## [v.3.25.1003.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510031-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin: XML1 lấy sai Tiền bảo hiểm thanh toán và tiền bệnh nhân cùng chi trả - LOI - dh-issue- #550
- 🐛:  ***Chỉnh lỗi tính sai chi phí đồng chi trả khi theo tham số baohiem.tinhvuotmuc=1.***  ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-03-15h13p38.426.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/550

## [v.3.25.1003.0]()
- 🐛:  Lỗi - Admin: XML1 lấy sai Tiền bảo hiểm thanh toán và tiền bệnh nhân cùng chi trả - LOI - dh-issue- #550
- 🐛:  ***Chỉnh lỗi tính sai chi phí đồng chi trả khi theo tham số baohiem.tinhvuotmuc=1.***  ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-03-15h13p38.426.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/550

## [v.3.25.1002.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510021-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510021-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510021-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi mất tên người bệnh trên form xuất XML4750/3176.
Cập nhật cấu trúc:
![](https://lh3.googleusercontent.com/pw/AP1GczPS2MdTLWxt0v0T3U0xfBbAOvL6KUl6n-Ua_FqQek5V8j-1DxA1DEk982-IBl0t6yrxzZrqdW6Yjvd54vdlTw4LpHET1Zq7syQ1WCyO2E0jlKhLULMX6B3HS1BSUSvWOZWHkWVBic7BUz2H15iCpIn7=w713-h155-s-no-gm?authuser=0)
Sửa lỗi đặt lại tháng quyết toán:
![](https://lh3.googleusercontent.com/pw/AP1GczP0b8KbAFn721xRm_nGBIu_8h8pgPaYXEud16H5a9LZWqc1CGUD64L6zBSWiU-xYB8XwMWE2QxGGUODNSfECxDsuuGQl5N4Frw1HPqKd-B1wg3RxNP-r17PAWVjMHvhHeOlzih7EIhArxmyHe_ai3QF=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/539

## [v.3.25.1002.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32510020-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung giấy chứng sinh theo Quyết định 2919/QĐ-BYT theo mô tả: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Giay-chung-sinh/Giay-chung-sinh-quyet-dinh-2919.md
![](https://lh3.googleusercontent.com/pw/AP1GczNm6PqgrUX4uo0-0vtJeNxR5Lhc33f_OD-TWRWx3bCNgFz2Omrlo9wwd-jXHb6PNHNqwjL0AkQy-Bax0aA87i8rkqylSosgtFJJ2byjz8YBC7lgnfjLGVu5nLMugvzeri8ieo08ZZoD0HbVq47qeTH9=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/483

## [v.3.25.0926.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32509261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32509261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32509261-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu: Xuất XML 4750 hỗ trợ tính lại XML3 cột tiền Bệnh nhân tự trả đối với Stent2 - YEUCAU - dh-issue- #308
- ✨:  ***Tính tiền theo mô tả.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/09/DESKTOP-2FLMTI6-sidekick-2025-09-26-13h51p34.351.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/308

## [v.3.25.0926.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32509260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32509260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32509260-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Reports: PK Minh Quang: Form Thông tin khám sức khỏe lái thể hiện sai ngày khám, ngày kết luận, ngày khám lại #530
![](https://i.vgy.me/XyYO7X.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/530

## [v.3.25.0925.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32509250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32509250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32509250-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Reports: PK Minh Quang: Form Thông tin khám sức khỏe lái thể hiện sai ngày khám, ngày kết luận, ngày khám lại #530
![](https://i.vgy.me/1t9vLm.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/530

## [v.3.25.0922.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32509221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32509221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32509221-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Reports: Chức năng khám sức khỏe lái xe ghi nhận sai ngày khám bệnh của bệnh nhân #517
	- Cập nhật:
	![](https://i.vgy.me/LuFdnY.gif)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/517
<<<<<<< HEAD

## [v.3.25.0922.0]()
- 🐛: Lỗi - Reports: Chức năng khám sức khỏe lái xe ghi nhận sai ngày khám bệnh của bệnh nhân #517
	- Cập nhật:
	![](https://i.vgy.me/LuFdnY.gif)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/517
=======

## [v.3.25.0908.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32509080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32509080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32509080-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - XML3 VTYT khi xuất có ngày kết quả và mã máy (BV Tam Nông)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/478

- Fix Report cập nhật lại cột XML3.STT sai khi đổ dữ liệu lên Form

![](https://i.vgy.me/WS3Z8y.png)

![](https://i.vgy.me/dzLaJS.png)

## [v.3.25.0821.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508210-NasDHSolutions.json)</sup></sup></sub>

- ✨: Kết nối Medpro PKH dữ liệu SYT Cần Thơ.
- Cập nhật cấu trúc:
![](https://lh3.googleusercontent.com/pw/AP1GczNgzZG0rs95pxck5xkue1rI8FdJ7eZgcTEC3O0A_KDsJdKZJMFlWESTJCX002qtzWxQVH-lH_vW7Rah-lH_opFGP_97M37gZ0xWRaa9NVTp1Kl6Yl1VpBIeql9Cd6omBjl1xzgessQZ-r9aOh37YpFI=w719-h157-s-no-gm?authuser=0)

- Cấu hình tham số: Các giá trị này liên hệ Medpro để được cung cấp
![](https://lh3.googleusercontent.com/pw/AP1GczNY-EpKPQgjQUVEBdS4dyXc6u23JhzVA2svIaRgBTb57zh3nKO1suezsGFAUsv5rP-5MsBPtXfkO2WtDgBvefE5P_xMJgkKLMtWGkiOIGv9-q9HkJuI1YIdrA42YO0YpDni0dj_1Sl8bKBiLs8GiSnU=w1079-h879-s-no-gm?authuser=0)

- Sử dụng:
![](https://lh3.googleusercontent.com/pw/AP1GczNWIgmcHDoIo1pfPtitw43bFB1fKHmL7RN0G1oNAo0LsPEr7NxgcjRnOfb5_VFXQwhG6tunoGIrPGDa5vhQHJjL0bA2hiQ5la7j2BIwj70HCdbovC8WlY89VrlYIBGxY9krRQjPT6VpQT-rYj8_OvHK=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN8MsN0T7mZER0kLxcxuObWOJeYjb7RyCS1QWd4pVsroWc9fBbTnX-Ok-rFD0eEK0kNU9-WfrNvb86a7mFhVQ6tXVvUNjMHi0kSrrats6L4l8G-gSf_UDk9Aa4BB0cONEfCzBMwIe1jPPI5si5ZmosZ=w1654-h879-s-no-gm?authuser=0)

## [v.3.25.0820.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508200-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - BV Phụ Sản: Cập nhật danh mục mã đối tượng khám bệnh chữa bệnh theo QĐ 2010/QĐ-BYT - YEUCAU - dh-issue- #376
- ✨:  ***Cập nhật theo mô tả [ma_doituong_kcb_qd2010.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd2010.md).*** 
- ![](https://live.staticflickr.com/65535/54707350475_f09e427448_b.jpg)
- ![](https://live.staticflickr.com/65535/54707214108_b164970a2c_c.jpg) ![](https://live.staticflickr.com/65535/54733205091_8408f3406f_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/376

## [v.3.25.0818.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508181-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Bổ sung NGAY_TH_YL XML2 theo 4750 và 3762 (BV CLM và Châu thành BT) - YEUCAU - dh-issue- #144
- ✨:  ***Bổ sung module theo yêu cầu.*** ![](https://live.staticflickr.com/65535/54728447039_1556299f66_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/144

## [v.3.25.0818.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508180-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin - Reports XML1 4750 không lấy được GIAY_CHUYEN_TUYEN đối với BANT thanh toán ngày (BV Cái Răng) - LOI - dh-issue- #434
- 🐛:  ***Chỉnh lỗi chức năng đối soát hồ sơ.*** ![](https://live.staticflickr.com/65535/54727871046_119d247861_b.jpg) ![](https://live.staticflickr.com/65535/54727870756_ba530a03fe_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/434

## [v.3.25.0815.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508150-NasDHSolutions.json)</sup></sup></sub>
- 🐛: LỖI - REPORT - Báo cáo Tình hình bệnh tật tử vong (Thông tư 37/2019/TT-BYT) - Biểu 14/BCH
![](https://i.vgy.me/1e2cDK.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/424

## [v.3.25.0806.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508062-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508062-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508062-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - BV Sa Đéc: XML 130 sai số tiền và số lượng thuốc khi bệnh nhân có chỉ định số lượng 3 số thập phân - LOI - dh-issue- #422
- 🐛:  ***Chỉnh lỗi cập nhật hồ sơ.*** ![](https://live.staticflickr.com/65535/54702205607_b0521541cb_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/422

## [v.3.25.0806.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508061-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - BV Phụ Sản: Báo cáo lượt đăng ký theo địa phương không thống kê được số liệu - LOI - dh-issue- #425
- 🐛:  ***Chỉnh lỗi lấy danh sách chi tiết theo số lượng theo danh mục địa phương 2 cấp.*** ![](https://live.staticflickr.com/65535/54702059257_a30f48946f_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/425

## [v.3.25.0806.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508060-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Lỗi Void DH.XML4750.HOSO..ctor khi in bảng kê - cập nhật tháng kế toán, cập nhật đối chiếu hồ sơ XML - LOI - dh-issue- #448
- 🐛:  ***Chỉnh lỗi code không cập nhật được xml.***![](https://live.staticflickr.com/65535/54703098515_0557950e96_b.jpg) ![](https://live.staticflickr.com/65535/54702968608_51f46006dc_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/448

## [v.3.25.0804.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508041-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - BV Sa Đéc: XML 130 sai số tiền và số lượng thuốc khi bệnh nhân có chỉ định số lượng 3 số thập phân - LOI - dh-issue- #422
- 🐛:  ***Tăng số chữ số làm tròn đối với tiền thuốc, vtyt lên 3 con số.*** ![](https://live.staticflickr.com/65535/54698688405_7329156e63_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/422

## [v.3.25.0804.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32508040-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin - Reports XML1 4750 không lấy được GIAY_CHUYEN_TUYEN đối với BANT thanh toán ngày (BV Cái Răng) - LOI - dh-issue- #434
- 🐛:  ***Chỉnh lỗi không lấy được giay_chuyen_tuyen khi có chuyển viện đối với BANT thanh toán ngày lưu thiếu maba trong bảng chuyenvien.*** ![](https://live.staticflickr.com/65535/54697493202_52f3c99dd9_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/434

## [v.3.25.0731.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507310-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - BV Phụ Sản: Báo cáo lượt đăng ký theo địa phương không thống kê được số liệu - LOI - dh-issue- #425
- 🐛:  ***Xử lý lấy thông tin báo cáo theo danh mục địa phương 4750.*** ![](https://live.staticflickr.com/65535/54690443524_ddfcc23af4_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/425

## [v.3.25.0730.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507301-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Reports - Admin: Chức năng Kiểm tra và cập nhật hồ sơ XML130 lệch số tiền - LOI - dh-issue- #362
- 🐛:  ***Tính lại Tổng chi đối với 4210 khi so sánh với 130 (Chỉ BHYT).*** ![](https://live.staticflickr.com/65535/54688413261_8c8fa58002_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/362

## [v.3.25.0730.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507300-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - XML3 cột Nguoi_thuc_hien load thêm CCHN của Bác sĩ trực (Bác sĩ đọc kết quả) - YEUCAU - dh-issue- #223
- ✨:  ***Chỉnh lỗi lấy sai người thực hiện, trường hợp chidinhcls.nguoi_thuc_hien đã lưu CCHN.*** ![](https://live.staticflickr.com/65535/54688528174_7b743c0b9f_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/223

## [v.3.25.0724.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507240-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Reports Mẫu 79 tt102 sai tổng tiền theo nhóm chi phí (BV Lao ST) 
- 🐛: Phát sinh lỗi lệch tiền giữa tổng tiền so với chi tiết theo nhóm chi phí
![](https://i.vgy.me/0VH3x7.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/403

## [v.3.25.0721.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507212-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507212-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507212-NasDHSolutions.json)</sup></sup></sub>

- ✨: Yêu cầu - Report hỗ trợ xuất Excel bảng 1,2,3 một lần ra 3 bảng cùng 1 file #355
![](https://lh3.googleusercontent.com/pw/AP1GczO0WCfXOpSNhRzCOxDX0_p93SjFYdfCwkfw_vkxK1WX6kC28itQ57exMYTrVUK9xqAmFNrFvRyUbrlWioUoTxEyW73XiENDYiEqa65TAZna_52F0dUoACOcRiFnu8eec9NaabkLXO3zXw7jlqYs5VJD=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMLpWK_FvYfhyCOL3qTUDz5newBzajhuOOzTH5bQYLjjmE7B3VRj4VRQiPFZ34R2ZhDFqMJHlbW-SuolsvC6rl9y4G-LtVUrnQ3WnexJ4IXrNsLRgvvN53zYV1LU3h8pbNJELAWebYJrH0vUfVU8u2c=w1424-h717-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOKHdUDv6x9k7cPi9zu67NJSJZse9xtOCbxC-1s7q_1c5meZ_oWs0JObOdRKcxU5L0YMjMnjLkC_6OYTDXaPJRbxkfpUiwm3vGGCc_iRnr8e4zvoH7rggZLuamtfabZLTaBZJC0kWoiZ2I_N8sysXVF=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPMfVrzmhQVXs0l9OYYYMk-hA5oeh8qaW_DMlOuyQ6avslzAD-kgQKwxlpB08fyzhWgmJ5LA6VVa1NZIuWRp3xW5fVWiTn0ca-AsvC8xUYcrAkge_-Ph1UmyPYYOPIdOzkuxALp-85EdQLrdZm-CftP=w1424-h732-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/355

## [v.3.25.0721.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507211-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507211-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507211-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - XML3 cột Nguoi_thuc_hien load thêm CCHN của Bác sĩ trực (Bác sĩ đọc kết quả) - YEUCAU - dh-issue- #223
- ✨:  ***Thực hiện XML03.NGUOI_THUC_HIEN theo mô tả [QD4570/XML03.NGUOI_THUC_HIEN.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/XML03.NGUOI_THUC_HIEN.md).*** ![](https://staging-jubilee.flickr.com/65535/54668781689_51c3e753a3_c.jpg)![](https://staging-jubilee.flickr.com/65535/54668868520_e47197ae00_b.jpg) ![](https://staging-jubilee.flickr.com/65535/54668770278_4fd7a8c602_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/223

## [v.3.25.0721.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507210-NasDHSolutions.json)</sup></sup></sub>
﻿- 🐛: Lỗi - Reports Mẫu 79 tt102 sai tổng tiền theo nhóm chi phí (BV Lao ST)
![](https://i.vgy.me/4rkyy1.png)
![](https://i.vgy.me/etMswn.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/403

## [v.3.25.0719.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507190-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Bổ sung Danh mục địa phương theo Công văn số 1027/CTK-CSCL (gọi tắt Danh mục theo CV 915/CTK-CSCL) - YEUCAU - dh-issue- #346
- ✨:  ***Chỉnh thông tin trên các chức năng Báo Tử, Chứng sinh, Khám sức khỏe lấy thông tin theo danh mục địa phương 2 cấp.*** ![](https://staging-jubilee.flickr.com/65535/54664204271_7d06775088_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/346

## [v.3.25.0718.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507180-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Bổ sung Danh mục địa phương theo Công văn số 1027/CTK-CSCL (gọi tắt Danh mục theo CV 915/CTK-CSCL) - YEUCAU - dh-issue- #346
- ✨:  ***Bổ sung chức năng sử dụng danh mục 2 cấp trên chức năng Giấy chứng sinh, chỉnh lỗi ký XML bắt mã huyện khi sử dụng địa phương 2 cấp.***
- ![](https://staging-jubilee.flickr.com/65535/54662512470_2ca2da1037_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/346

## [v.3.25.0717.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507170-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Reports chức năng xem toa khám bệnh (BV Da liễu)
![](https://i.vgy.me/VEZtZl.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/413

## [v.3.25.0711.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507112-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507112-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507112-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bảng kê 6556 bệnh nhân ngoại trú BV Tim Mạch Cần thơ #294
	- Cập nhật:
	![](https://i.vgy.me/xz3jYW.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/294

## [v.3.25.0711.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507111-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bảng kê 6556 bệnh nhân ngoại trú BV Tim Mạch Cần thơ #294
	- Cập nhật:
	![](https://i.vgy.me/xz3jYW.png)
<<<<<<< HEAD

## [v.3.25.0711.0]()
- ✨: Yêu cầu - Bảng kê 6556 bệnh nhân ngoại trú BV Tim Mạch Cần thơ #294
	- Cập nhật:
	![](https://i.vgy.me/xz3jYW.png)
=======

## [v.3.25.0703.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507031-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Cập nhật MA_LOAI_RV khi xử trí Chuyển viện theo yêu cầu - YEUCAU - dh-issue- #285
- ✨:  ***Xử lý theo mô tả [XML01.MA_LOAI_RV.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/XML01.MA_LOAI_RV.md).*** ![](https://live.staticflickr.com/65535/54630180893_2f2ecef2f4_c.jpg) 
- ✨:  ***Bổ sung chức năng chọn ma4750 trên danh mục xử trí.*** ![](https://live.staticflickr.com/65535/54629136822_e86f8729b0_b.jpg)
- ✨:  ***Xuất XML theo cấu hình.*** ![](https://live.staticflickr.com/65535/54629112902_952fc57ba5_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/285

## [v.3.25.0703.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32507030-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Reports - Admin: Chức năng Kiểm tra và cập nhật hồ sơ XML130 lệch số tiền - LOI - dh-issue- #362
- 🐛:  ***Bỏ kiểm tra cột t_bntt giữa 4210 và 130, lý do lưu dữ liệu xml là lưu đầy đủ chi phí kể cả pham_vi=2, nên việc so sánh giữa 4210 và 130 không còn hợp lý.*** ![](https://live.staticflickr.com/65535/54629991409_b318fa7cd7_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/362

## [v.3.25.0626.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32506260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32506260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32506260-NasDHSolutions.json)</sup></sup></sub>

- ✨: Reports: tại form xuất `XML4750/3176` => `bang2.ngay_th_yl = bang2.ngay_yl` (nếu `bang2.ngay_th_yl` rỗng).
![](https://lh3.googleusercontent.com/pw/AP1GczPTqL0idrCmJyU1rCm-SAB_redi559oW1B5z7sixqVjd2VZL4GkvSAyOTptrtnCHrNP2hdc8J3cKYm_atkQ-UkWkrAoXOIQzBQIn0jkF1TC_ZfwQNOncZHwWE9eEyrtuNVdJE_bCWZwfYCUN-ASKee1=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/144

## [v.3.25.0614.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32506140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32506140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32506140-NasDHSolutions.json)</sup></sup></sub>

- ✨: PK Phương Nam

## [v.3.25.0613.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32506130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32506130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32506130-NasDHSolutions.json)</sup></sup></sub>

- ✨: Form `Giấy khám sức khỏe lái xe (CV 1171/BYT-KCB, ngày 08/3/2023)`: Cập nhật hạng bằng lái theo `Phụ lục 03: Bảng chuyển đổi giữa hạng giấy phép lái xe cũ và hạng giấy phép lái xe mới (Điều 89, Luật Trật tự, an toàn giao thông đường bộ 2024)`.
![](https://iili.io/FqnmjdQ.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/318

## [v.3.25.0609.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32506090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32506090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32506090-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - PK Minh Quang: Không chỉnh được thông tin bệnh nhân khám sức khỏe lái xe đã ký số đã gửi hồ sơ
![](https://i.vgy.me/2elVHS.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/350

## [v.3.25.0602.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32506020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32506020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32506020-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - gửi giấy khám sức khỏe đề án 06 (BV Thanh Bình)
![](https://i.vgy.me/XXp5Xx.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/329

## [v.3.25.0521.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505210-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Reports: Cột nhom_mau không được đánh số. - LOI - dh-issue- #324
- 🐛:  ***Đánh dấu số vào lưới XML01.*** ![](https://live.staticflickr.com/65535/54535165431_2c39b3670a_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/324

## [v.3.25.0519.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505191-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505191-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505191-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu: Thay đổi cách tính stent thứ 2 ở các module (Reports - Admin - Services -Treatment) - YEUCAU - dh-issue- #232
- ✨:  ***Chỉnh lỗi sai thanh_tien_bh.*** ![](https://live.staticflickr.com/65535/54529635929_a9d30f0a27_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/232

## [v.3.25.0519.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505190-NasDHSolutions.json)</sup></sup></sub>

- ✨: Sổ chẩn đoán hình ảnh: điều chỉnh cột [Ngày thực hiện] thành [Ngày đọc kết quả].
![](https://i.ibb.co/3YTkRT8c/image.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/240

## [v.3.25.0517.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505171-NasDHSolutions.json)</sup></sup></sub>

- ✨: Sổ chẩn đoán hình ảnh bổ sung thêm cột Giờ thực hiện y lệnh và Người thực hiện Y Lệnh
![](https://live.staticflickr.com/65535/54524027552_843c8a3503_b.jpg)
![](https://live.staticflickr.com/65535/54525245340_7088d91752_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/240

## [v.3.25.0517.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505170-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu: Thay đổi cách tính stent thứ 2 ở các module (Reports - Admin - Services -Treatment) - YEUCAU - dh-issue- #232
- ✨:  ***Xử lý XML03.*** 
  - ***Bổ sung mô tả cách ghi nhận đối với VTYT (ma_nhom = 10) và có dmthuoc.stent = 2 thì t_trantt = 18.000.000***
  - ***Bổ sung mô tả cách ghi nhận đối với VTYT (ma_nhom = 10) và có dmthuoc.stent = 2 thì vẫn tính THANH_TIEN_BH = SO_LUONG * DON_GlA_BH * TYLE_TT_DV/100 * TYLE_TT_BH/100.***
  - ***Bổ sung mô tả cách ghi nhận đối với VTYT (ma_nhom = 10) và có dmthuoc.stent = 2 thì tyle_tt_bh = 100.***
- ![](https://live.staticflickr.com/65535/54525106753_40e000f815_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/232

## [v.3.25.0515.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505150-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - PK Đông Tây: Reports lỗi chức năng Tổng hợp toa theo bác sĩ
![](https://i.imgur.com/brJ2pD2.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/289

## [v.3.25.0513.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505131-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Prescription chức năng nhập viện chuyển toa thuốc tủ trực ngoại trú đã thu (BV Đặng Thùy Trâm) #286
	- Cập nhật report: hỗ trợ cập nhật lại những hồ sơ bị sai 
		+ Vào xuất xml 130:
		![](https://i.imgur.com/GFUw7c8.png)

		+ Đối soát hồ sơ với xml 4210, chạy cập nhật
		![](https://i.imgur.com/IzEuDKg.png)

		+ Kết quả:
		![](https://i.imgur.com/k7zs9Fv.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/286
<<<<<<< HEAD

## [v.3.25.0513.0]()
- 🐛: Lỗi - Prescription chức năng nhập viện chuyển toa thuốc tủ trực ngoại trú đã thu (BV Đặng Thùy Trâm) #286
	- Cập nhật report: hỗ trợ cập nhật lại những hồ sơ bị sai 
		+ Vào xuất xml 130:
		![](https://i.imgur.com/GFUw7c8.png)

		+ Đối soát hồ sơ với xml 4210, chạy cập nhật
		![](https://i.imgur.com/IzEuDKg.png)

		+ Kết quả:
		![](https://i.imgur.com/k7zs9Fv.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/286
=======

## [v.3.25.0510.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505100-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - BV Ô Môn: XML9 lấy sai thông tin con (lấy dữ liệu con đã xóa) - LOI - dh-issue- #292
- 🐛:  ***Xử lý XML09 lấy theo trạng thái xoa = 0.*** ![](https://i.imgur.com/dTgBqtG.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/292#issuecomment-7438

## [v.3.25.0509.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505090-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi: Lệch thành tiền ở Admin, Treatment và Report BV Ung Bướu CT #279
	- Treament:
	![](https://i.imgur.com/8VAq7Oo.png)

	- Amdmi:
	![](https://i.imgur.com/pNETWAt.png)

	- Report:
	![](https://i.imgur.com/Yt6fxFC.png)

	- Chạy đối soát nếu lệch số liệu:
	![](https://i.imgur.com/sCnSaOC.png)
	![](https://i.imgur.com/0ocTVFz.png)
	![](https://i.imgur.com/RSzjvBA.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/279

## [v.3.25.0505.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505051-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - SẢN NHI TRÀ VINH - Đăng ký nhận bệnh BHYT có mã nơi ĐKBĐ 84001 thì mặc định Đúng Tuyến
- ✨: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Tiep-nhan-benh-dung-tuyen-BV-tuyen-tinh.md
- ✨: ![](https://i.imgur.com/NG1PhhF.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/107

## [v.3.25.0505.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32505050-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - SẢN NHI TRÀ VINH - Đăng ký nhận bệnh BHYT có mã nơi ĐKBĐ 84001 thì mặc định Đúng Tuyến
- ✨: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Tiep-nhan-benh-dung-tuyen-BV-tuyen-tinh.md
- ✨: ![](https://i.imgur.com/NG1PhhF.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/107

## [v.3.25.0423.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504232-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504232-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504232-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Mẫu C79-HD theo XML4750/XML3176 sửa lỗi sai tổng tiền khi in.
![](https://i.imgur.com/tFzfaP7.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/249

## [v.3.25.0423.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504231-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Form `Thống kê thời gian khám bệnh ngoại trú`: Sửa lỗi bị trống `Thời gian trung bình [1]`.
![](https://i.imgur.com/d5fzV01.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/247

## [v.3.25.0423.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504230-NasDHSolutions.json)</sup></sup></sub>
- ✨:  TK - Triển khai 12 trạm xã Châu Thành - Đồng Tháp - TRIENKHAI - dh-issue- #12
- ✨:  ***Bổ sung key bản quyền theo danh sách.***
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/12

## [v.3.25.0422.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504221-NasDHSolutions.json)</sup></sup></sub>

- ✨:  TK - Triển khai 12 trạm xã Châu Thành - Đồng Tháp - TRIENKHAI - dh-issue- #12
- ✨:  ***Bổ sung key bản quyền theo danh sách.***
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/12

## [v.3.25.0422.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504220-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Form `Thống kê thời gian khám bệnh ngoại trú`: Sửa lỗi tính sai thời gian khám trung bình.
![](https://i.imgur.com/g2n3rGb.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/247

## [v.3.25.0421.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504211-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504211-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504211-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi XML 4750, C79, 21 khi bệnh nhân có CLS thanh BHYT có check lấy giá DV.
![](https://i.imgur.com/MBKgtk5.png)
![](https://i.imgur.com/XqiI8g0.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/249

## [v.3.25.0421.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504210-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Report Hỗ trợ cập nhật những tùy chọn có sẵn để người dùng thao tác nhanh chóng các thông tin theo đề án 06
- ✨: Bổ sung form chọn bác sĩ kết luận
![](https://i.imgur.com/86n3xSK.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/171

## [v.3.25.0420.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504200-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi báo cáo `Thống kê thời gian khám bệnh ngoại trú`: Thời gian trung bình lớn hơn thời gian lớn nhất trong cột thống kê.
![](https://i.imgur.com/16aMfpm.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/247

## [v.3.25.0419.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504190-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi lệch tổng tiền giữa mẫu 79 và mẫu 20, mẫu 21 theo công văn xml130.
![](https://i.imgur.com/3RQ5haq.png)
![](https://i.imgur.com/I7i0aid.png)
![](https://i.imgur.com/NmG5jEK.png)
![](https://i.imgur.com/S4OyGCm.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/254

## [v.3.25.0416.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504163-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504163-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504163-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Report Hỗ trợ cập nhật những tùy chọn có sẵn để người dùng thao tác nhanh chóng các thông tin theo đề án 06
![](https://i.imgur.com/8LA3hTZ.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/171

## [v.3.25.0416.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504162-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504162-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504162-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi XML4210, C79 sai tiền T_BNTT khi bệnh nhân có công khám lần 2 30% và có phát sinh cùng chi trả.
![](https://i.imgur.com/G9p0xP4.png)
![](https://i.imgur.com/kyZVwpe.png)
![](https://i.imgur.com/FROhJuW.png)
![](https://i.imgur.com/aGRCFBa.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/234

## [v.3.25.0416.1]()

- 🐛: Sửa lỗi XML4210, C79 sai tiền T_BNTT khi bệnh nhân có công khám lần 2 30% và có phát sinh cùng chi trả.
![](https://i.imgur.com/G9p0xP4.png)
![](https://i.imgur.com/kyZVwpe.png)
![](https://i.imgur.com/FROhJuW.png)
![](https://i.imgur.com/aGRCFBa.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/234

## [v.3.25.0416.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504160-NasDHSolutions.json)</sup></sup></sub>

- ✨: Sổ phẫu thuật/Sổ thủ thuật: sắp xếp theo ngày giờ phẫu thuật.
![](https://i.imgur.com/pXSulFv.png)
![](https://i.imgur.com/3DEVjGP.png)
![](https://i.imgur.com/Ji0HumG.png)
![](https://i.imgur.com/OvWi6Hu.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/172

## [v.3.25.0415.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504151-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: Sổ chẩn đoán hình ảnh không thể hiện kết quả loại CLS chức năng hô hấp.
![](https://i.imgur.com/Tgn3VYy.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/229

## [v.3.25.0415.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504150-NasDHSolutions.json)</sup></sup></sub>

- ✨: Sổ phẫu thuật/Sổ thủ thuật: sắp xếp theo ngày giờ phẫu thuật.
![](https://i.imgur.com/HwG8rtb.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/172

## [v.3.25.0414.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504140-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi lệch MA_LOAI_KCB trên XML4750 giữa Admin và Reports.
![](https://i.imgur.com/bngZQpM.png)
![](https://i.imgur.com/QEAxO9V.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/227

## [v.3.25.0413.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504130-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi Chức năng Đối soát hồ sơ so với XML4210 - Cập nhật hồ sơ XML130 chưa đúng (màu vàng).
![](https://i.imgur.com/WpduqPQ.png)
![](https://i.imgur.com/pSVuHw6.png)
![](https://i.imgur.com/qpnw4nV.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/232

## [v.3.25.0412.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504121-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Mẫu C79-HD theo XMl4750/XML3176: sửa lỗi bệnh án nội trú ban ngày không xuất hiện trong nhóm B (điều trị nội trú).
![](https://i.imgur.com/rWNMnbd.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/230

## [v.3.25.0412.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504120-NasDHSolutions.json)</sup></sup></sub>

- ✨: Sổ phẫu thuật/Sổ thủ thuật: sắp xếp theo ngày giờ phẫu thuật.
![](https://i.imgur.com/IDhDFt9.png)
![](https://i.imgur.com/2DkWf73.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/172

## [v.3.25.0409.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504090-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Form xuất XML4750/XML3176: Sửa lỗi `mã đối tượng 3.5 và 9` xuất hiện `trong chi phí trong phạm vi BHYT`.
![](https://i.imgur.com/jnZa3ky.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/217

## [v.3.25.0408.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504082-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504082-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504082-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi: Report Gửi thông tin ký số Giấy chứng sinh lấy sai mã thủ trưởng đơn vị
- 🐛: Khi lấy mã thủ trưởng đơn vị bị thiếu số 0 ở đầu mã
![](https://i.imgur.com/JswQU2k.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/213

## [v.3.25.0408.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504081-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi mẫu 21 tổng hợp xuất Excel đơn giá không tỷ lệ ghi nhận đơn giá = 0.
![](https://i.imgur.com/JYYIzkc.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/212

## [v.3.25.0408.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504080-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: Chức năng `Đối soát hồ sơ XML130 theo XML4210 dữ liệu theo chi phí ngoài phạm vi BHYT trong XML130 bị mất`.
![](https://i.imgur.com/3VcEHB2.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/210

## [v.3.25.0407.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504070-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Mẫu C79-HD (xuất dữ liệu từ form XML4750/XML3176): Sửa lỗi tính sai cột [15] và cột [18].
![](https://i.imgur.com/7VrCooZ.png)
![](https://i.imgur.com/8ActjLs.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/208

## [v.3.25.0403.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32504030-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Form xuất dữ liệu `XML4750/XML3176`: Sửa lỗi `[Đặt lại] ngay_ttoan`.
![](https://i.imgur.com/rM6DjQi.png)
![](https://i.imgur.com/R9haL8d.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/73

## [v.3.25.0331.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503310-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Cấp số giấy khám sức khỏe tự động theo đề án 06 (BV Thanh Bình)
- ✨: Khi click nút chỉnh, đối với trường hợp chưa có số giấy ksk, tiến hành lấy số tiếp theo
![](https://i.imgur.com/GQUw3Ba.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/83

## [v.3.25.0330.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503300-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ bổ sung chức năng chuyển tháng/năm quyết toán. Chi tiết theo mô tả [XML130/Cap-nhat-du-lieu-XML130.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Cap-nhat-du-lieu-XML130.md).
![](https://i.imgur.com/3wSF0bY.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/73

## [v.3.25.0329.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503290-NasDHSolutions.json)</sup></sup></sub>

- ✨: Thay đổi cách tính `các cột từ 1 đến 10` khi xuất mẫu `C79-HD` dữ liệu `XML4750/XML3176`. Theo mô tả: [XML130/QD4570/Mô tả XML130 - Module Reports xuất XML theo Quyết định 4750 và Mẫu C79 lấy từ dữ liệu XML4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/M%C3%B4%20t%E1%BA%A3%20XML130%20-%20Module%20Reports%20xu%E1%BA%A5t%20XML%20theo%20Quy%E1%BA%BFt%20%C4%91%E1%BB%8Bnh%204750%20v%C3%A0%20M%E1%BA%ABu%20C79%20l%E1%BA%A5y%20t%E1%BB%AB%20d%E1%BB%AF%20li%E1%BB%87u%20XML4750.md).
![](https://i.imgur.com/wnDI6ne.png)
![](https://i.imgur.com/9KCb6FB.png)

➡️ Chọn: `Lấy giá trị theo XML1.T_TONGCHI_BH/XML2.THANH_TIEN_BH/XML3.THANH_TIEN_BH`
![](https://i.imgur.com/jPcfCNl.png)
![](https://i.imgur.com/BqFFbbL.png)

➡️ Chọn: `Lấy giá trị theo XML1.T_TONGCHI_BV/XML2.THANH_TIEN_BV/XML3.THANH_TIEN_BV`
![](https://i.imgur.com/r0QIoGX.png)
![](https://i.imgur.com/D3Zbn9w.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/139

## [v.3.25.0328.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503280-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi `Mẫu 21 (tổng hợp)` sai lệnh số liệu.
![](https://i.imgur.com/b1sL3ay.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/192

## [v.3.25.0319.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503191-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503191-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503191-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi khi xem `Mẫu C79-HD (theo XML4750/XML3176)`.
![](https://i.imgur.com/H0Apxdd.png)
![](https://i.imgur.com/uorJlWJ.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/167

## [v.3.25.0319.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503190-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi khi xem `Mẫu C79-HD (theo XML4750/XML3176)`.
![](https://i.imgur.com/8aO7fGY.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/167

## [v.3.25.0317.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503170-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Lệch tiền XML4750 và Bảng kê 6556 (BV Ung Bướu) #114
      - Module Lỗi: Reports.
	  - Diễn giải lỗi: XML3 trường DON_GIA_BV chưa đúng (cls mã CA18283 đơn giá 6,000,000 -> XML hiển thị 3,000,000)

	  ![](https://i.imgur.com/WICXo2a.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/114

## [v.3.25.0314.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503140-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung thuộc tính cấu hình `Chi phí chênh lệch VTYT (tại bang3)` và `Chi phí chênh lệch dịch vụ, kỹ thuật (CLS, tại bang3)` đối với `mẫu C79-HD (dữ liệu theo XML4750/XML3176)`. Chi tiết theo mô tả: [XML130/QD4570/Mô tả XML130 - Module Reports xuất XML theo Quyết định 4750 và Mẫu C79 lấy từ dữ liệu XML4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/M%C3%B4%20t%E1%BA%A3%20XML130%20-%20Module%20Reports%20xu%E1%BA%A5t%20XML%20theo%20Quy%E1%BA%BFt%20%C4%91%E1%BB%8Bnh%204750%20v%C3%A0%20M%E1%BA%ABu%20C79%20l%E1%BA%A5y%20t%E1%BB%AB%20d%E1%BB%AF%20li%E1%BB%87u%20XML4750.md).
![](https://i.imgur.com/9DqatSb.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/74

## [v.3.25.0313.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503130-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi mẫu C79-HD (TT102/2018/TT-BTC) XML130 (BV Hồng Ngự) bản in mất cột mã bệnh.
![](https://i.imgur.com/rIOPNy2.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/145

## [v.3.25.0312.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503121-NasDHSolutions.json)</sup></sup></sub>

- ✨: Chức năng xuất dữ liệu `XML4750` và `XML3176` các chi phí trong và ngoài phạm vi. Theo mô tả: [XML130/Xuat-du-lieu-XML4750-va-XML3176.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Xuat-du-lieu-XML4750-va-XML3176.md)
![](https://i.imgur.com/vwvFjuN.png)
![](https://i.imgur.com/u4X2Rqw.png)
![](https://i.imgur.com/DJNwo3E.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/55

## [v.3.25.0312.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503120-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Lệch tiền XML4750 và Bảng kê 6556 (BV Ung Bướu) #114
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/114

## [v.3.25.0311.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503110-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Sa Đéc: Không lập được giấy chứng tử theo đề án 06 khi bệnh nhân nhập viện khác tháng tử vong ra viện
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/115

![](https://i.imgur.com/rV6fEzk.png)
![](https://i.imgur.com/FVoAU5k.png)

## [v.3.25.0310.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32503100-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi: Report Báo cáo Tổng hợp-> Danh sách ekipt PT/TT chọn tất cả xem báo lỗi
![](https://i.imgur.com/70B6xGp.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/113

## [v.3.25.0227.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502271-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502271-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502271-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix Lỗi - Report - Hiển thị dư tiền VTYT trong mẫu 21
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/91

![](https://i.imgur.com/DkBbh3z.png)
![](https://i.imgur.com/LjRp1es.png)

## [v.3.25.0227.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502270-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - XML4750 bảng 13 trường TEN_DICH_VU (BV Tam Nông) - LOI - dh-issue- #83
- 🐛:  ***Xử lý khi xuất XML4750 và 3176, trường nào có ký tự đặc biệt sẽ tự động thêm CDDATA đáp ứng đúng chuẩn XML.*** ![](https://i.imgur.com/O5V5aEu.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/83

## [v.3.25.0226.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502260-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - xuất Excel cv 3360 mẫu 79/80 - 19, 20, 21 (BV Ung Bướu) - YEUCAU - dh-issue- #61
- ✨:  ***Cập nhật chi tiết chi phí theo kho theo mô tả <a href='https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/M%C3%B4%20t%E1%BA%A3%20XML130%20-%20Module%20Reports%20xu%E1%BA%A5t%20XML%20theo%20Quy%E1%BA%BFt%20%C4%91%E1%BB%8Bnh%204750%20v%C3%A0%20M%E1%BA%ABu%20C79%20l%E1%BA%A5y%20t%E1%BB%AB%20d%E1%BB%AF%20li%E1%BB%87u%20XML4750.md'>XML130/QD4570/Mô tả XML130 - Module Reports xuất XML theo Quyết định 4750 và Mẫu C79 lấy từ dữ liệu XML4750.md</a>.*** ![](https://i.imgur.com/RGi8YGt.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/61

## [v.3.25.0223.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502230-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - xuất Excel cv 3360 mẫu 79/80 - 19, 20, 21 (BV Ung Bướu) - YEUCAU - dh-issue- #61
- ✨:  ***Xử lý ngay_vao, t_tongchi trên chức năng [Excel CV3360 - (Cổng update 27/8/2019)] trên Form 130 và 3176 theo Mô tả <a href='https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/M%C3%B4%20t%E1%BA%A3%20XML130%20-%20Module%20Reports%20xu%E1%BA%A5t%20XML%20theo%20Quy%E1%BA%BFt%20%C4%91%E1%BB%8Bnh%204750%20v%C3%A0%20M%E1%BA%ABu%20C79%20l%E1%BA%A5y%20t%E1%BB%AB%20d%E1%BB%AF%20li%E1%BB%87u%20XML4750.md'>XML130/QD4570/Mô tả XML130 - Module Reports xuất XML theo Quyết định 4750 và Mẫu C79 lấy từ dữ liệu XML4750.md</a>.*** ![](https://i.imgur.com/61Ldm9y.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/61

## [v.3.25.0221.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502211-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502211-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502211-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - XML4750 bảng 13 trường TEN_DICH_VU (BV Tam Nông) - (dh-issue/LOI/#83)
- 🐛: ***Bổ sung CDDATA khi xuất XML13.`TEN_DICH_VU`, `QT_BENHLY`,`TEN_THUOC`, `DIA_CHI`,`TOMTAT_KQ`,`DAU_HIEU_LS`*** ![](https://i.imgur.com/yRaFV7F.png) ![](https://i.imgur.com/R4essfP.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/83

## [v.3.25.0221.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502210-NasDHSolutions.json)</sup></sup></sub>
- 🐛: LỖI - XML4 - DON_VI_DO: Đơn vị đo % không hiển thị - (dh-issue/LOI/#76)
- 🐛: ***Chỉnh lỗi mất XML04.DON_VI_DO, những hồ sơ đã ghi nhận sai phải thực hiện đối soát lại.*** ![](https://i.imgur.com/8JNfwKW.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/76

## [v.3.25.0219.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502190-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung báo cáo Sổ giải phẫu bệnh sinh thiết vào menu [Các loại sổ] => [Sổ xét nghiệm].
![](https://i.imgur.com/oy7Cebw.png)
![](https://i.imgur.com/jto0Z2N.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/58

## [v.3.25.0218.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502180-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Reports: Form xuất dữ liệu XML4750 và XML3176 bổ sung chức năng load dữ liệu theo loại KCB, tách excel 3360 theo dung lượng được cấu hình theo tham số
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/47

![](https://i.imgur.com/lqvNIZB.png)
![](https://i.imgur.com/as237sY.png)

## [v.3.25.0217.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502170-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi mẫu C79 (Form xuất XML 4750 và XML 3176) hiển thị sai tiền bệnh nhân tự trả và cột chi phí ngoài phạm vi BHYT.
![](https://i.imgur.com/PDrQHO4.png)
![](https://i.imgur.com/tbQay9o.png)
![](https://i.imgur.com/MwpBI0A.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/74

## [v.3.25.0213.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502130-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi form [Danh sách trẻ sơ sinh (Công văn 4811/BHXH-CNTT)].
![](https://i.imgur.com/MjIwj8H.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/9

## [v.3.25.0212.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502121-NasDHSolutions.json)</sup></sup></sub>

- ✨: Form xuất dữ liệu trẻ sơ sinh (Công văn 4811/BHXH-CNTT):<br/>
➡️ Bổ sung dữ liệu trẻ có mẹ không thuộc đối tượng BHYT (mẹ không có số BHXH).<br/>
➡️ Bổ sung cột [MABN_ME].<br/>
➡️ Bổ sung chức năng lọc dữ liệu (xem ảnh).<br/>
![](https://i.imgur.com/RBBxp0Y.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/9

## [v.3.25.0212.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502120-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BC chỉ định cls dịch vụ lệch số lượng giữa danh sách chi tiết và số lượng tổng hợp (BV Ô Môn)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/64

![](https://i.imgur.com/OePAQS5.gif)

## [v.3.25.0206.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502061-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lôi - XML130 tính sai chi phí đối với bệnh nhân có nhập chứng nhận miễn khi chi phsi điều trị ở 2 năm (BV Tim Mạch CT) - (dh-issue/LOI/#60)
- 🐛: Chỉnh lỗi chưa tính ngày kết thúc miễn chi trả ![](https://i.imgur.com/ZLbMeAK.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/60

## [v.3.25.0206.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32502060-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi và cập nhật theo mô tả [XML130/QD4570/Mô tả XML130 - Module Reports xuất XML theo Quyết định 4750 và Mẫu C79 lấy từ dữ liệu XML4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/M%C3%B4%20t%E1%BA%A3%20XML130%20-%20Module%20Reports%20xu%E1%BA%A5t%20XML%20theo%20Quy%E1%BA%BFt%20%C4%91%E1%BB%8Bnh%204750%20v%C3%A0%20M%E1%BA%ABu%20C79%20l%E1%BA%A5y%20t%E1%BB%AB%20d%E1%BB%AF%20li%E1%BB%87u%20XML4750.md): Thay đổi cách tính cột: `t_bntt = bang1.t_tongchi_bh - bang1.t_bhtt - bang1.t_nguonkhac` khi xuất `Excel3360`.
![](https://i.imgur.com/n7Zqvrj.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/59

## [v.3.24.1228.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412280-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Kiểm thử công cụ build
- ☑: https://i.dh-his.com/test/LOI/issues/4

## [v.3.24.1227.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Các module add mã chính thức 96176 Phòng khám đa khoa Y Đức Sài Gòn - YEUCAU
- ☑: https://i.dh-his.com/test/YEUCAU/issues/4

## [v.3.24.1225.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412250-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng xuất dữ liệu XML theo QĐ 3176.
![image](https://github.com/user-attachments/assets/f8facfdc-035b-447a-9c6a-2f9c87f1fb25)
![image](https://github.com/user-attachments/assets/c8c6741d-2724-4d1b-ab6d-d0a5bc77f4ba)
- ☑: https://github.com/dhhiswork/To_lap_trinh/issues/7

## [v.3.24.1223.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412232-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412232-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412232-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix Lỗi - Báo cáo tổng hợp chi phí theo quá trình điều trị (BV Ô Môn) #93
	- Cập nhật:
		![](https://i.imgur.com/JGl7Mpa.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/93

<<<<<<< HEAD

## [v.3.24.1223.1]()
- 🐛: Fix Lỗi - Báo cáo tổng hợp chi phí theo quá trình điều trị (BV Ô Môn) #93
	- Cập nhật:
		![](https://i.imgur.com/JGl7Mpa.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/93

## [v.3.24.1223.0]()
- 🐛: Fix Lỗi - Báo cáo tổng hợp chi phí theo quá trình điều trị (BV Ô Môn) #93
	- Cập nhật:
		![](https://i.imgur.com/JGl7Mpa.gif)

- ☑: https://github.com/dhhiswork/Loi/issues/93
=======

## [v.3.24.1220.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Các module add mã tạm 96151 Phòng khám đa khoa Sài Gòn Y Đức ·
- ☑: https://github.com/dhhiswork/YeuCau/issues/60

## [v.3.24.1219.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412190-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi xuất dữ liệu XML4210.
![image](https://github.com/user-attachments/assets/7c1ce04c-03e0-440a-8900-0728812210fc)
- ☑: https://github.com/dhhiswork/Loi/issues/100

## [v.3.24.1213.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412130-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi load danh sách Khám sức khỏe lái xe bị chậm.
- ☑: https://github.com/dhhiswork/Loi/issues/82

## [v.3.24.1210.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412100-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - ADMIN 4750 - XML3: PP_VO_CAM Công khám và Xét nghiệm đều lấy mã PP_Vo_Cam=4 ·
- 🐛: Bỏ cấu hình mặc định PP_VO_CAM=4 nếu không ![](https://i.imgur.com/qV5Z3Tn.png)
- ☑: https://github.com/dhhiswork/Loi/issues/77

## [v.3.24.1205.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32412050-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: Mẫu 20 tổng hợp thiếu chi phí thuốc BA ngoại trú quyết toán cuối đợt.
![image](https://github.com/user-attachments/assets/86f9c29a-7731-4570-a1cf-8a74cda00c89)
- ☑: https://github.com/dhhiswork/Loi/issues/71

## [v.3.24.1129.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411293-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411293-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411293-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Reports XML4210 và XML4750 MA_BENHKHAC VÀ MA_BENH_KT ghi nhận luôn mã bệnh YHCT (PK Đông Tây) ![](https://i.imgur.com/AbsLJUr.png). 
- 🐛: Lưu ý: Những hồ sơ đã lưu sai phải dùng chức năng đối soát để cập nhật lại.
- ☑: https://github.com/dhhiswork/Loi/issues/58

## [v.3.24.1129.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411292-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411292-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411292-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Số 10: Phần mềm lấy sai XML1.SO_NGAY_DTRI bệnh nhân bệnh án nội trú ban ngày 
- 🐛: Chỉnh lỗi sai ngày điều trị khi ma_loaikcb=04 ![](https://i.imgur.com/U7KYnpz.png)
- ☑: https://github.com/dhhiswork/Loi/issues/56

## [v.3.24.1129.1]()
- 🐛: Lỗi - BV Số 10: Phần mềm lấy sai XML1.SO_NGAY_DTRI bệnh nhân bệnh án nội trú ban ngày 
- 🐛: Chỉnh lỗi sai ngày điều trị khi ma_loaikcb=04 ![](https://i.imgur.com/U7KYnpz.png)
- ☑: https://github.com/dhhiswork/Loi/issues/56

## [v.3.24.1129.0]()
- 🐛: Lỗi - BV Số 10: Phần mềm lấy sai XML1.SO_NGAY_DTRI bệnh nhân bệnh án nội trú ban ngày 
- 🐛: Chỉnh lỗi sai ngày điều trị khi ma_loaikcb=04 ![](https://i.imgur.com/U7KYnpz.png)
- ☑: https://github.com/dhhiswork/Loi/issues/56

## [v.3.24.1128.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411282-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411282-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411282-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Admin load sai danh sách đối tượng KHÔNG BHYT
- 🐛: Chỉnh lỗi ghi nhận sai giá trị XML01.T_TONGCHI_BH khi tạo XML4750 (những trường hợp có PHAM_VI=2). Những trường hợp đã ghi nhận sai phải dùng Chức năng đối soát, nếu không có hồ sơ đối soát phải dùng module mới để in lại phiếu 01.
- ![](https://i.imgur.com/KIRuxe5.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/27

## [v.3.24.1128.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411281-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - XML4750 BANT thanh toán ngày có toa thuốc ghi nhận sai mã loại KCB (BV Ô Môn)
- 🐛: Chỉnh lỗi sai MA_LOAI_KCB khi bệnh nhân có Công khám và VTYT ![](https://i.imgur.com/cF8Ey30.png)
- ☑: https://github.com/dhhiswork/Loi/issues/50

## [v.3.24.1128.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411280-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật các mẫu 25/26/79/80 (các mẫu quyết toán BHYT có xác định trong tỉnh và ngoài tỉnh) xác định trong tỉnh/ngoài tỉnh dựa vào tham số `thetrongtinh`.
- ☑: https://github.com/dhhiswork/YeuCau/issues/14

## [v.3.24.1127.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411270-NasDHSolutions.json)</sup></sup></sub>

- ✨: Form xuất XML4750: loại bỏ những mã liên kết có kết thúc là `.BH2`.
- ☑: https://github.com/dhhiswork/Loi/issues/44

## [v.3.24.1126.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411262-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411262-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411262-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - XML01 không lấy được MA_BENH_KT ![](https://i.imgur.com/YnuM5Wm.png)
- ☑: https://github.com/dhhiswork/Loi/issues/43

## [v.3.24.1126.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411261-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - XML5_4750 load thiếu thông tin thủ thuật (BV Quảng ngãi)
- 🐛: Chỉnh lỗi lấy thiếu thông tin phẫu thuật, thủ thuật ![](https://i.imgur.com/pki39Uk.png)
- 🐛: Những dữ liệu XML4750 đã có phải thực hiện đối soát để cập nhật lại XML mới
- ☑: https://github.com/dhhiswork/Loi/issues/41

## [v.3.24.1126.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411260-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng phân quyền menu `Xuất dữ liệu QĐ 4210/QĐ-BYT` và `Xuất dữ liệu QĐ 130/QĐ-BYT (Cập nhật theo QĐ 4750/QĐ-BYT)`.
![image](https://github.com/user-attachments/assets/ae04ab94-2970-472f-9ed4-b182d54fcca0)
![image](https://github.com/user-attachments/assets/163a3932-1e04-4133-9c39-a98b1fd6533b)
- ☑: https://github.com/dhhiswork/YeuCau/issues/16

## [v.3.24.1125.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411251-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - PK Minh Quang: Hỗ trợ trường hợp thẻ BH của quân đội, công an có mã tỉnh đăng ký thẻ và 2 ký tự đầu mã nơi đăng ký ban đầu khác với 2 ký tự đầu mã BV KCB
- ✨: Cập nhật chức năng xuất XML4750.MA_DOITUONG_KCB. theo mô tả [ma_doituong_kcb](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb.md) 
- ✨: ![](https://i.imgur.com/dplvjO9.png) ![](https://i.imgur.com/fr4UZa4.png) ![](https://i.imgur.com/KmIFZSm.png) ![](https://i.imgur.com/HXrTVv4.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/14

## [v.3.24.1125.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411250-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Chỉnh lỗi tính sai  MIEN_CUNG_CT đối với thẻ BHYT thứ 2 ![](https://i.imgur.com/CdWCyus.png)
- 🐛: Những hồ sơ đã thanh toán phải dùng chức năng đối soát hồ sơ đó, để tính lại đúng chi phí
- ☑: https://github.com/dhhiswork/Loi/issues/24

## [v.3.24.1122.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411220-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật chức năng xuất Excel 3360 dữ liệu XML4750, thay đổi cách tính cột: `t_bntt`.
![image](https://github.com/user-attachments/assets/9be8534d-b0a2-431b-a4a9-6fff07c6ea5b)
- ☑: https://github.com/dhhiswork/YeuCau/issues/4

## [v.3.24.1119.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411191-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411191-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411191-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Trường XML1.MA_BENH_YHCT không lấy được mã yhct đã chỉ định (BV Hồng Ngự)
- 🐛: ***Cập nhật chức năng đối soát hồ sơ không lưu lại được MA_BENH_YHCT trên XML01,03***
- ☑: https://github.com/dhhiswork/Loi/issues/14

## [v.3.24.1119.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411190-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: Mẫu C79-HD (dữ liệu XML4750) bản in không lấy được tiền VTYT.
![image](https://github.com/user-attachments/assets/1a387a0b-c73c-4e5c-ad2b-174f0a479437)
- ☑: https://github.com/dhhiswork/Loi/issues/3

## [v.3.24.1118.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411181-NasDHSolutions.json)</sup></sup></sub>
- 🐛: ***Lỗi - XML03.NGAY_TH_YL lớn hơn XML01.NGAY_RA***
- ✨: Thực hiện kiểm tra đối với trường hợp tự động thêm NGAY_TH_YL (gây lỗi), những trường hợp XML03.NGAY_TH_YL > XML01.NGAY_RA, sẽ lấy XML03.NGAY_TH_YL = XML03.NGAY_YL ![](https://i.imgur.com/A2mIzkD.png) ![](https://i.imgur.com/JVx4b4C.png)
- ☑: https://github.com/dhhiswork/Loi/issues/4

## [v.3.24.1118.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411180-NasDHSolutions.json)</sup></sup></sub>
- 🐛: **Lỗi - XML3 không lấy được MA_BENH_YHCT (BV Hồng Ngự)**
- 🐛: **Chỉnh lỗi không lấy được MA_BENH_YHCT trên XML03** ![](https://i.imgur.com/EKpNRUo.png)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/33

## [v.3.24.1117.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411170-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: Mẫu 25aCT và 25aTH thống kê dữ liệu bệnh nhân chưa in phiếu (psdangky.dain = 0).
![image](https://github.com/user-attachments/assets/14c5f137-3977-4286-9d0c-253122d81ac0)
![image](https://github.com/user-attachments/assets/3c488305-7d55-4f79-b430-02883416c74b)
![image](https://github.com/user-attachments/assets/3f2f70d2-eb25-41f5-b431-210626217cf0)
![image](https://github.com/user-attachments/assets/70fee2f1-f593-4087-adfc-249bd00fd179)
 - ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/40

## [v.3.24.1115.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411150-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: form XML130 ==> Xuất mẫu C79-HD thiếu chi phí máu.
![image](https://github.com/user-attachments/assets/c158b75d-7ba2-4917-955f-b5bcde4d1732)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/47

## [v.3.24.1114.2]()

- 🐛: **_Lỗi - BN BHYT load qua tiêu chí Không BHYT_**
- 🐛: Trường hợp hồ sơ đã ghi nhận sai phải dùng chức năng kiểm tra chi phí giữa XML4210 và XML130 mới cập nhật đúng trạng thái của hồ sơ lại.
- ![](https://i.imgur.com/K9rVM6E.png) ![](https://i.imgur.com/I9txJ9v.png)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/6

## [v.3.24.1114.1]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411141-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411141-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411141-NasDHSolutions.json)</sup></sup></sub>
- 🐛: **💼**: **_Lỗi - XML3 không lấy được MA_BENH_YHCT (BV Hồng Ngự)_**
- 🐛: Chỉnh lỗi thiếu mã YHCT khi xuất XML4750 ![](https://i.imgur.com/QyV1wmb.png)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/33

## [v.3.24.1114.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411140-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411140-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411140-NasDHSolutions.json)</sup></sup></sub>
- 🐛: **💼**: **_Lỗi - Không hiên thị tên BYT trên mẫu 19_**
- 🐛: ***Chỉnh lỗi không ghi nhận mahh khi lưu trữ hồ sơ XML4750 trên XML02,XML03***. Trường hợp những hồ sơ chưa lưu được mahh, thì thực hiện chức năng kiểm tra hồ sơ giữa 4210 và 4750 để cập nhật lại.
- ![](https://i.imgur.com/SJoH7Ap.png) ![](https://i.imgur.com/oBRMKPJ.png)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/38

## [v.3.24.1105.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411050-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411050-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411050-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: Xuất Excel mẫu 21 (CV285) tại form xuất dữ liệu XML4750 bị sai đơn giá, tỷ lệ và thành tiền.
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/34

## [v.3.24.1103.1]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411031-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411031-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411031-NasDHSolutions.json)</sup></sup></sub>

- ✨: Form xuất XML4750 => Mẫu 21 (285): Bổ sung chức năng xuất Excel (xem hình).
![image](https://github.com/user-attachments/assets/b99de11b-e95c-49ba-b6f7-725f2777de6b)
- ☑: https://github.com/dh-his/Phieu_Yeu_Cau/issues/8

## [v.3.24.1103.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411030-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411030-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411030-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung danh sách cấu hình khóa thời gian khám nhân viên thực hiện y lệnh.
- ☑: https://github.com/dh-his/Phieu_Yeu_Cau/issues/21

## [v.3.24.1101.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411010-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411010-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32411010-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Form xuất XML4750: Nếu mẫu 19, 20, 21 không có dữ liệu thì khi bấm vào tab để xem thì phần mềm báo lỗi.
- ☑: https://github.com/dh-his/Phieu_Yeu_Cau/issues/4

## [v.3.24.1031.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32410310-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32410310-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32410310-NasDHSolutions.json)</sup></sup></sub>

- ✨: Form XML4750, chức năng load dữ liệu C79-HD: Điều chỉnh `Số tiền từ nguồn khác của chi phí thanh toán từ nguồn tập trung như thuốc kháng HIV` của mẫu `C79-HD` cột 16 (thay đổi từ `t_bncct` sang `t_nguonkhac`). Chi tiết theo [Mô tả XML130 - Module Reports xuất XML theo Quyết định 4750 và Mẫu C79 lấy từ dữ liệu XML4750](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/M%C3%B4%20t%E1%BA%A3%20XML130%20-%20Module%20Reports%20xu%E1%BA%A5t%20XML%20theo%20Quy%E1%BA%BFt%20%C4%91%E1%BB%8Bnh%204750%20v%C3%A0%20M%E1%BA%ABu%20C79%20l%E1%BA%A5y%20t%E1%BB%AB%20d%E1%BB%AF%20li%E1%BB%87u%20XML4750.md)
![image](https://github.com/user-attachments/assets/7e90ad16-36f7-4938-8530-0374fe2760ca)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/5

## [v.3.24.1030.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32410300-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32410300-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32410300-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi form Cấu hình Excel 3360 cho dữ liệu XML4750: Cấu hình xong xem lại thì hiển thị sai.
- ☑: https://github.com/dh-his/Phieu_Yeu_Cau/issues/5

## [v.3.24.1029.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32410290-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32410290-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32410290-NasDHSolutions.json)</sup></sup></sub>

- ✨: Form xuất XML4750: Bổ sung chức năng cấu hình và xuất `Excel3360` cho các cột: `ngay_sinh`, `ma_lydo_vvien`, `ket_qua_dtri` và `ma_loaikcb`.
- ☑: https://github.com/dh-his/Phieu_Yeu_Cau/issues/5

## [v.3.24.1028.3]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32410283-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32410283-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32410283-NasDHSolutions.json)</sup></sup></sub>

- ✨: Form xuất XML4750: Hỗ trợ xuất mẫu C79, mẫu 19, mẫu 20 và mẫu 21 theo các hồ sơ chọn ở bảng 1.
- ☑: https://github.com/dh-his/Phieu_Yeu_Cau/issues/6

## [v.3.24.1028.2]()

- ✨: Form xuất XML4750: Hỗ trợ xuất mẫu C79, mẫu 19, mẫu 20 và mẫu 21 theo các hồ sơ chọn ở bảng 1.
- ☑: https://github.com/dh-his/Phieu_Yeu_Cau/issues/6

## [v.3.24.1028.1]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32410281-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32410281-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32410281-NasDHSolutions.json)</sup></sup></sub>

- ✨: Form xuất XML4750: Bổ sung chức năng cấu hình xuất `Excel3360` cho các cột: `ngay_sinh`, `ma_lydo_vvien`, `ket_qua_dtri` và `ma_loaikcb`.
![image](https://github.com/user-attachments/assets/de1ba007-6ab2-4185-8465-0d6635015f22)
![image](https://github.com/user-attachments/assets/8d47c0e0-0ad4-4fa1-9bad-230cd0f2d978)
- ☑: https://github.com/dh-his/Phieu_Yeu_Cau/issues/5

## [v.3.24.1028.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32410280-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32410280-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FReportsexe%2F32410280-NasDHSolutions.json)</sup></sup></sub>

- ✨: Form XML4750: Bổ sung chức năng xuất Excel lưới mẫu 19, 20, 21.
- ☑: https://github.com/dh-his/Phieu_Yeu_Cau/issues/4

## [v.3.24.1022.0]()

- 🐛: Sửa lỗi: Form xuất XML4750 - XML9 không lấy được thông tin dữ liệu.
![image](https://github.com/user-attachments/assets/bc345b88-3b3e-419a-87dd-5eed1c6125ee)
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/143

## [v.3.24.1021.1]()
- ✨: **💼**: **_Yêu cầu - xuất XML4750 lấy trường MA_KHOA thể hiện mã đơn vị khám cuối đầu tiên_**
- ✨: Bổ sung MA_KHOA khi xuất XML4750 theo mô tả [XML130/QD4570/Table xml130.bang01 - [Phụ lục - Mô tả XML130 - Bổ sung QĐ 4750].md](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang01%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md) ![](https://i.imgur.com/K4Xe3P5.png) ![](https://i.imgur.com/5XsjI6c.png) ![](https://i.imgur.com/0GAJdas.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/709

## [v.3.24.1021.0]()
- 🐛: **💼**: **_Lỗi - XML4750 trường ngày vào = ngày nhập viện_**
- 🐛: Chỉnh lỗi lấy sai thông tin XML01.NGAY_VAO ![](https://i.imgur.com/eO4JTOU.png)
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/144

## [v.3.24.1020.0]()

- ✨: Hỗ trợ xuất mẫu 19, 20, 21 từ dữ liệu XML4750. 
![image](https://github.com/user-attachments/assets/bdc9370c-d4c6-4436-942d-4a5248e5fa46)
![image](https://github.com/user-attachments/assets/b40188b8-6ff0-47d0-9c35-84e56831bb79)
![image](https://github.com/user-attachments/assets/9701b84e-cfa5-4503-b848-e87d90550fa0)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/689

## [v.3.24.1017.1]()
- ✨: **💼**: **_Lỗi - CHỨC NĂNG KIỂM TRA CẬP NHẬT CHI PHÍ 4210 CẬP NHẬT THIẾU HỒ SƠ NGOẠI TRÚ_**
- ✨: Chỉnh lỗi khi Đối soát hồ sơ đối Nội trú ![](https://i.imgur.com/YHMXGYD.png)
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/141

## [v.3.24.1017.0]()
- 🐛: **💼**: **_Lỗi - CHỨC NĂNG KIỂM TRA CẬP NHẬT CHI PHÍ 4210 CẬP NHẬT THIẾU HỒ SƠ NGOẠI TRÚ_**
- 🐛: ***Chỉnh lỗi chức năng Đối soát hồ sơ giữa 4210 và 4750 không có hồ sơ trên bảng kê 4750 trên module Admin*** ![](https://i.imgur.com/T3iIhTl.png) 
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/141#issuecomment-2418348830

## [v.3.24.1016.2]()
- 🐛: **💼**: **_Lỗi - CHỨC NĂNG KIỂM TRA CẬP NHẬT CHI PHÍ 4210 CẬP NHẬT THIẾU HỒ SƠ NGOẠI TRÚ_**
- 🐛: Chỉnh lỗi khi thực hiện thao tác Đối soát hồ sơ ![](https://i.imgur.com/OpDeZn9.png) ![](https://i.imgur.com/TbFcgdH.png)
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/141

## [v.3.24.1016.1]()
- 🐛: **💼**: **_Yêu cầu - Hỗ trợ xuất dữ liệu XML4750 và Mẫu 79/80 đối với bệnh nhân điều trị nội trú ban ngày ma_loai_kcb = 04 (BV YHCT)_**
- 🐛: ***Chỉnh lỗi thiếu XML08 khi xuất ma_loai_kcb=04*** ![](https://i.imgur.com/4WLomgU.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/701

## [v.3.24.1016.0]()

- ✨: Form XML4750: Bổ sung điều kiện xuất `Excel3360 (theo 4210)` đối với cột `ma_loaikcb` đối với `ma_loai_kcb = '04'`.
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/701

## [v.3.24.1015.5]()
- ✨: **💼**: **_Yêu cầu - Hỗ trợ xuất dữ liệu XML4750 và Mẫu 79/80 đối với bệnh nhân điều trị nội trú ban ngày ma_loai_kcb = 04 (BV YHCT)_**
- ✨: ***Hỗ trợ `ma_loai_kcb` theo mô tả*** ![](https://i.imgur.com/wMyG7C0.png)
- ✨: Mô tả [ma_loai_kcb](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_loai_kcb.md)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/701

## [v.3.24.1015.4]()
- ✨: Thực hiện [Mô tả Người nuôi dưỡng cho thông tin con](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/M%C3%B4%20t%E1%BA%A3%20Ng%C6%B0%E1%BB%9Di%20nu%C3%B4i%20d%C6%B0%E1%BB%A1ng%20cho%20th%C3%B4ng%20tin%20con.md).
- 🐛: Xuất XML09 theo mô tả trên ![](https://i.imgur.com/BFEmLM2.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/697

## [v.3.24.1015.3]()
- ✨: **💼**: **_Yêu cầu - Cập nhật tháng quyết toán (BV Thốt Nốt)_**
- ✨: ***Chỉnh lỗi không cập nhật được các hồ sơ bị thiếu (Có trên 4210 mà không có trong 4750)*** ![](https://i.imgur.com/qwyaAGG.gif)
- ✨: Tính những hồ sơ hợp lệ không so sánh tiền `t_bncct`, Cập nhật lại mô tả [kiem-tra-4210-130.md](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/kiem-tra-4210-130.md)
- ✨: Cập nhật lại ngày 02/10/2024 ![](https://i.imgur.com/cJAb0vQ.png) ![](https://i.imgur.com/FrJDosQ.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/683

## [v.3.24.1015.2]()

- 🐛: Sửa lỗi - NGOẠI TRÚ - LƯỢT KHÁM THEO BÁC SĨ THỐNG KÊ THEO GIỜ KHÔNG LOAD SỐ LIỆU. ![](https://i.imgur.com/t8sD0Yj.png)
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/133

## [v.3.24.1015.1]()
- ✨: **💼**: **_Yêu cầu - XỬ LÝ CÁC HỒ SƠ SAI \"NGOAI_TRU_XUAT_VIEN\"_**
- ✨: ***Chỉnh lỗi không cập nhật được hồ sơ BANT sai (không khớp giữa 4210 và 4750)*** ![](https://i.imgur.com/DDvhL01.png) ![](https://i.imgur.com/zDXkLFq.png) ![](https://i.imgur.com/Yi8Bty7.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/704

## [v.3.24.1015.0]()

- 🐛: Sửa lỗi - NGOẠI TRÚ - LƯỢT KHÁM THEO BÁC SĨ THỐNG KÊ THEO GIỜ KHÔNG LOAD SỐ LIỆU. ![](https://i.imgur.com/t8sD0Yj.png)
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/133

## [v.3.24.1014.0]()

- 🐛: Form XML4750: Sửa lỗi xuất Excel 3360, sai cột tiền t_thuoc và t_vtyt so với mô tả [XML130 - Module Reports xuất XML theo Quyết định 4750 và Mẫu C79 lấy từ dữ liệu XML4750](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/M%C3%B4%20t%E1%BA%A3%20XML130%20-%20Module%20Reports%20xu%E1%BA%A5t%20XML%20theo%20Quy%E1%BA%BFt%20%C4%91%E1%BB%8Bnh%204750%20v%C3%A0%20M%E1%BA%ABu%20C79%20l%E1%BA%A5y%20t%E1%BB%AB%20d%E1%BB%AF%20li%E1%BB%87u%20XML4750.md)
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/140

## [v.3.24.1012.1]()
- ✨: **💼**: **_Yêu cầu - Bổ sung và điều chỉnh chức năng Kiểm tra chi phí so với XML130_**
- ✨: ***Xử lý ghi nhận số lượng hồ sơ xảy ra lỗi trong quá trình cập nhật, tránh tình trạng phải thực hiện lại những hồ sơ đã cập nhật thành công.***
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/698

## [v.3.24.1012.0]()
- ✨: **💼**: **_Yêu cầu - Bổ sung và điều chỉnh chức năng Kiểm tra chi phí so với XML130_**
- ✨: ***Thêm chức năng đối soát hồ sơ 130 so với 4210***. Chức năng này chỉ load 4210 bảng 1 để giảm thời gian lấy dữ liệu ![](https://i.imgur.com/9ooHscL.png)
- ✨: Bổ sung chi tiết mô tả chức năng tại: [Mo-ta-he-thong/XML130/QD4570/kiem-tra-4210-130.md](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/kiem-tra-4210-130.md)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/698

## [v.3.24.1011.1]()
- ✨: **💼**: **_Yêu cầu - Bổ sung và điều chỉnh chức năng Kiểm tra chi phí so với XML130_**
- ✨: ***Thay đổi Tiêu đề các chức năng Kiểm tra hồ sơ XML130*** ![](https://i.imgur.com/Z3XkRxv.png) ![](https://i.imgur.com/11FGvDP.png)
- ✨: Bổ sung chi tiết mô tả chức năng tại: [Mo-ta-he-thong/XML130/QD4570/kiem-tra-4210-130.md](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/kiem-tra-4210-130.md) ![](https://i.imgur.com/KlhYT6o.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/698

## [v.3.24.1011.0]()

- 🐛: Sửa lỗi `Bảng 3` XML4750 không hiển thị dữ liệu cột `[don_gia_bh]`. ![image](https://github.com/user-attachments/assets/de2c020d-8138-4079-b659-38eec065cb42)
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/139

## [v.3.24.1010.3]()
- 🐛: **💼**: **_Lỗi - GHI NHẬN SAI THÁNG QUYẾT TOÁN KHI IN BẢNG KÊ BỆNH NHÂN THÁNG CŨ_**
- 🐛: Chỉnh lỗi liên quan tới xuất XML4750 trên báo cáo Admin, Reports ![](https://i.imgur.com/1DKpyWX.png) ![](https://i.imgur.com/bn684Rf.png)![](https://i.imgur.com/ryo2V1I.png)![](https://i.imgur.com/NUJNtfn.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/172

## [v.3.24.1010.2]()
- 🐛: **💼**: **_Lỗi - BA TRẢ VỀ ĐIỀU TRỊ KẾT THÚC TẠI THÁNG MỚI GHI NHẬN SAI THÔNG TIN TRÊN 4750_**
- 🐛: Kiểm soát hồ sơ XML trường hợp trả về điều trị, cho xuất viện, thay đổi tháng ra viện ![](https://i.imgur.com/gGSup0k.png) ![](https://i.imgur.com/pqBY5NR.png) ![](https://i.imgur.com/4tT8wcp.png)
- ☑: https://github.com/dh-hos/dhg.hosptaltreatment/issues/276

## [v.3.24.1010.1]()
- 🐛: **💼**: **_Lỗi - BA TRẢ VỀ ĐIỀU TRỊ KẾT THÚC TẠI THÁNG MỚI GHI NHẬN SAI THÔNG TIN TRÊN 4750_**
- 🐛: Kiểm soát hồ sơ XML trường hợp trả về điều trị, cho xuất viện, thay đổi tháng ra viện ![](https://i.imgur.com/gGSup0k.png) ![](https://i.imgur.com/pqBY5NR.png) ![](https://i.imgur.com/4tT8wcp.png)
- ☑: https://github.com/dh-hos/dhg.hosptaltreatment/issues/276

## [v.3.24.1010.0]()

- ✨: Form xuất XML130 (QĐ4750): Bổ sung chức năng click phải xuất Excel mẫu C79-HD. ![image](https://github.com/user-attachments/assets/ae2d6275-7da0-4328-bf43-83ebc586637c)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/689

## [v.3.24.1009.2]()
- 🐛: **💼**: **_Lỗi - BANT ĐỢT KẾT THÚC KHÔNG CÓ HỒ SƠ KHI XUẤT 4750 _**
- 🐛: ***Chỉnh lỗi lấy thiếu hồ sơ trên so với báo cáo QĐ130*** ![](https://i.imgur.com/Hwdlwxq.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprescription/issues/349

## [v.3.24.1009.1]()

- 🐛: Sửa lỗi `bang2.cach_dung` có chứa thẻ <![CDATA[......]]>. ![image](https://github.com/user-attachments/assets/00c1a449-de0d-41ba-a051-2b5bd5bda7a1)
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/138

## [v.3.24.1009.0]()
- ✨: **💼**: **_Mô tả và thực hiện hỗ trợ gởi bệnh nhân BANT thanh toán ngày XML1.ma_loai_kcb_**
- ✨: Thực hiện theo mô tả tham số ***`ma_loai_kcb.ba_ngoai_ngay`*** ![](https://i.imgur.com/FuxGUHO.png) ![](https://i.imgur.com/24t6x0q.png)
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/84

## [v.3.24.1008.0]()
- 🐛: **💼**: **_Lỗi - Admin, Report XM3 4750 không lấy được mã DỊCH VỤ khi cho Vật tư kèm theo**
- 🐛: ***Chỉnh lỗi: XML03.MA_DICH_VU, XML03.TEN_DICH_VU thiếu đối với những VTYT đánh theo CLS,DV*** ![](https://i.imgur.com/SkH5ZCH.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/103

## [v.3.24.1007.0]()

- ✨: Form xuất XML4750: Bổ sung chức năng load dữ liệu theo danh sách mã liên kết từ file Excel. Lưu ý: File Excel phải chứa cột [ma_lk] hoặc [malk] hoặc [Mã liên kết].
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/679

## [v.3.24.1005.0]()

- ✨: Form xuất XML4750: Bổ sung chức năng load dữ liệu theo danh sách mã liên kết từ file Excel. ![image](https://github.com/user-attachments/assets/0b19c880-9fad-49c3-bd7b-49b8f1d71a83)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/679

## [v.3.24.1004.4]()
- 🐛: **💼**: **_Lỗi - Report XML130 bảng 2 double số lượng thuốc_**
- 🐛: Chỉnh lỗi XML4750.bang2,3 bị tăng số lượng thuốc. ![](https://i.imgur.com/QgoL17P.png)
- ✨: ***Bổ sung chức năng xóa Hồ sơ XML4750 thừa (không nằm trong danh sách của 4210, chỉ áp dụng khi chọn Combo `Tất cả`, và không tìm theo Mã bệnh nhân, và chọn tất cả đối tượng )***
- ✨: ***Bổ sung cảnh báo khi có xóa hồ sơ thừa*** ![](https://i.imgur.com/Ba106vn.png)
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/135

## [v.3.24.1004.3]()
- 🐛: **💼**: **_Lỗi - Report XML130 bảng 2 double số lượng thuốc_**
- 🐛: Chỉnh lỗi XML4750.bang3 bị tăng số lượng CLS và VTYT. ![](https://i.imgur.com/X06MDoL.png)
- Lưu ý: nếu cập nhật bản mới vẫn còn, thì vào chức năng ***`Kiểm tra chi chí lại`***
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/135

## [v.3.24.1004.2]()
- 🐛: **💼**: **_Lỗi - Report XML130 bảng 2 double số lượng thuốc_**
- 🐛: Chỉnh lỗi XML4750.bang2 bị tăng số lượng thuốc. ![](https://i.imgur.com/QgoL17P.png)
- Lưu ý: nếu cập nhật bản mới vẫn còn, thì vào chức năng ***`Kiểm tra chi chí lại`***
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/135

## [v.3.24.1004.1]()
- ✨: **💼**: **_Lỗi - BANT theo ngày khi kết thúc bệnh án thì tạo thêm XML130 có mã bệnh án làm tăng số lượng XML Reports (trùng dữ liệu XML)_**
- ✨: ***Bổ sung chức năng xóa hồ sơ thừa so với danh sách hồ sơ 4210 trên chức năng kiểm tra chi phí***
- ![](https://i.imgur.com/diz3Crb.png) ![](https://i.imgur.com/Jvc3xOV.png) ![](https://i.imgur.com/yBv8fyT.png) ![](https://i.imgur.com/dV92tXP.png) ![](https://i.imgur.com/NM5DcTh.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprescription/issues/341

## [v.3.24.1004.0]()

- 🐛: Sửa lỗi xuất Excel 3360 (form xuất XML4750) sai chi phí cột `t_cdha`.
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/134

## [v.3.24.1003.0]()
- 🐛: **💼**: **_Lỗi - XML130 không cấn trừ được thuốc trả_**
- 🐛: Chỉnh lỗi cấn trừ sai thuốc trả trên XML03 ![](https://i.imgur.com/YQG3XVy.png)
- ***Lưu ý, phải thực hiện công cụ sai chi phí lại trên Reports thì XML4750 mới tính lại đúng.***
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/132
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/101

## [v.3.24.1002.0]()
- 🐛: **💼**: **_Lỗi - CLS thuộc loại thủ thuật vẫn load vào xml4 4750(bv Ung Bướu)_**
- 🐛: Loại bỏ những CLS thuộc kho TT, PT ra ngoài danh sách XML04 ![](https://i.imgur.com/yrSEyJW.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/100

## [v.3.24.0930.1]()
- ✨: **💼**: **_Yêu cầu - Bổ sung nội dung diễn biến vào XML5.dien_bien_ls đối với xml4750 (BV Châu Thành Đồng Tháp) _**
- ✨: Thay đổi DIEN_BIEN_LS theo mô tả ![](https://i.imgur.com/e1MAHv7.png)
- ![](https://i.imgur.com/J4qyYT1.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/658

## [v.3.24.0930.0]()
- 🐛: **💼**: **_Lỗi - XML4 4750 không lấy được MA_BS_DOC_KQ cls thủ thuật (BV Ung Bướu)_**
- 🐛: Chỉnh lỗi không lấy được MA_BS_DOC_KQ đối với các dịch vụ có thực hiện PT, TT ![](https://i.imgur.com/aVRnMUl.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/99

## [v.3.24.0925.0]()

- 🐛: Sửa lỗi double số lượng hồ sơ từ lần click [Kiểm tra chi phí so với XML 130] (trên form xuất dữ liệu XML4210).
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/99

## [v.3.24.0924.0]()

- ✨: Bổ sung chức năng cho phép cập nhật chi phí đối với người bệnh có hồ sơ XML130 không hợp lệ (`ma_doituong_kcb = 3.5` mà có chi phí `t_bncct`).
![image](https://github.com/user-attachments/assets/06ef36ef-31c6-4555-9c13-b46e9d0358e8)
![image](https://github.com/user-attachments/assets/d4b25887-cc82-4c52-a09e-b973b3fa9e99)
Lưu ý: dữ liệu hiện tại Bệnh viện cung cấp không đầy đủ thông tin. Nên chạy trên dữ liệu thực tế tại bệnh viện để kiểm chứng.
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/99

## [v.3.24.0918.1]()
- 🐛: **💼**: **_CHỨC NĂNG: KIỂM TRA CHI PHÍ GIỮA 4210 VAD QĐ 130 LỖI_**
- 🐛:![](https://i.imgur.com/BK7ZoSw.png)
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/132

## [v.3.24.0918.0]()
- 🐛: **💼**: **_Hỗ trợ khách hàng - Không cập nhật được XML4750_**
- 🐛: Chỉnh năng lưu lại XML4750 mới, không xóa được thông tin các XML cũ trước đó.
- ![](https://i.imgur.com/80JsJBI.png) ![](https://i.imgur.com/RH0z4TX.png) ![](https://i.imgur.com/0Hfyv5R.png)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/100

## [v.3.24.0915.0]()

- 🐛: Sửa lỗi mẫu 21 ngoại trú thiếu số liệu so với bảng 3 dữ liệu XML4210.
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/130

## [v.3.24.0914.0]()

- ✨: Bổ sung xuất Excel 3360 tại form XML4750 theo 4750 và 4210. ![image](https://github.com/user-attachments/assets/0b705eaf-3075-4bef-abbe-b6bec849f7ca)
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/292
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/127
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/95
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/577

## [v.3.24.0913.0]()

- ✨: Bổ sung trường hợp xuất Excel 3360 người bệnh chỉ có năm sinh.
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/577
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/126

## [v.3.24.0912.0]()

- ✨: Form xuất dữ liệu XML4750 - Bổ sung chức năng tùy chọn (trước khi load dữ liệu) cho phép người dùng chọn load chi phí. ![image](https://github.com/user-attachments/assets/b40a5077-4bf0-48a0-8a65-b70b51a724f0)
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/129

## [v.3.24.0911.0]()
- 🐛: **💼**: **_Yêu cầu - Admin và Report thống nhất cách lấy XML để đơn vị đối chiếu số lượng hồ sơ_**
- 🐛: Thống nhất lấy THANG_QT, NAM_QT giống 4210 (nội trú, bệnh án ngoại trú theo đợt lấy theo thangrv, namrv trong bnnoitru)
- 🐛: Chức năng kiểm tra hồ sơ sai giữa 4210 và 4750 theo THANG_QT và NAM_QT. ![](https://i.imgur.com/5FrT7sv.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/627

## [v.3.24.0910.6]()
- ✨: **💼**: **_💼 Reports - Hỗ trợ lấy XML4750 mới nhất cho tất cả hồ sơ đã lấy theo danh sách 4210 ⏳Dự kiến : 2024-09-11_**
- ✨: Thêm chức năng kiểm tra sai chi chi phí đối với tất cả hồ sơ 4210 theo danh sách đã lấy lên ![](https://i.imgur.com/0Catr61.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/642

## [v.3.24.0910.5]()
- ✨: Bổ sung chức năng cập nhật ngay_ttoan, thang_qt và nam_qt theo yêu cầu: 
> * Thực hiện 2 option cho việc cập nhật ngay_ttoan như sau:
> 1. Đặt tháng trong ngay_ttoan theo thang_qt đã đặt (theo danh sách hồ sơ đang thống kê).
> 2. Cho đặt lại ngay_ttoan (người dùng tự chọn) tương tự như chức năng đặt lại thang_qt hiện có (theo danh sách hồ sơ đang thống kê).
![image](https://github.com/user-attachments/assets/35f762c5-12fc-44c5-a8a3-842f134044c7)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/636

## [v.3.24.0910.4]()
- ✨: Bổ sung chức năng cập nhật ngay_ttoan, thang_qt và nam_qt theo yêu cầu: 
> * Thực hiện 2 option cho việc cập nhật ngay_ttoan như sau:
> 1. Đặt tháng trong ngay_ttoan theo thang_qt đã đặt (theo danh sách hồ sơ đang thống kê).
> 2. Cho đặt lại ngay_ttoan (người dùng tự chọn) tương tự như chức năng đặt lại thang_qt hiện có (theo danh sách hồ sơ đang thống kê).
![image](https://github.com/user-attachments/assets/35f762c5-12fc-44c5-a8a3-842f134044c7)

## [v.3.24.0910.3]()
- ✨: Bổ sung chức năng cập nhật ngay_ttoan, thang_qt và nam_qt theo yêu cầu: 
> * Thực hiện 2 option cho việc cập nhật ngay_ttoan như sau:
> 1. Đặt tháng trong ngay_ttoan theo thang_qt đã đặt (theo danh sách hồ sơ đang thống kê).
> 2. Cho đặt lại ngay_ttoan (người dùng tự chọn) tương tự như chức năng đặt lại thang_qt hiện có (theo danh sách hồ sơ đang thống kê).
![image](https://github.com/user-attachments/assets/35f762c5-12fc-44c5-a8a3-842f134044c7)

## [v.3.24.0910.2]()

- ✨: Bổ sung chức năng cập nhật ngay_ttoan, thang_qt và nam_qt theo yêu cầu: 
> * Thực hiện 2 option cho việc cập nhật ngay_ttoan như sau:
> 1. Đặt tháng trong ngay_ttoan theo thang_qt đã đặt (theo danh sách hồ sơ đang thống kê).
> 2. Cho đặt lại ngay_ttoan (người dùng tự chọn) tương tự như chức năng đặt lại thang_qt hiện có (theo danh sách hồ sơ đang thống kê).
![image](https://github.com/user-attachments/assets/35f762c5-12fc-44c5-a8a3-842f134044c7)

- ✨: ![](https://i.imgur.com/eS7uh4L.png)
- ✨: **Chức năng kiểm tra hồ sơ**: Thực hiện lấy XML4750 lưu vào schema xml130 để hỗ trợ Reports lấy báo cáo

- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/636

## [v.3.24.0910.1]()

- ✨: Bổ sung chức năng cho phép đặt lại `tháng/năm` của các cột `ngay_ttoan`, `thang_qt`, `nam_qt` với các tùy chọn như hình. ![](https://i.imgur.com/kpBF3AV.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/636

## [v.3.24.0910.0]()

- ✨: Bổ sung chức năng cho phép đặt lại `tháng/nă`m của các cột `ngay_ttoan`, `thang_qt`, `nam_qt` với các tùy chọn như hình. ![](https://i.imgur.com/kpBF3AV.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/636

## [v.3.24.0909.1]()

- ✨: Điều chỉnh cách load dữ liệu XML4210; Điều chỉnh cách kiểm tra chi phí giữa XML4210 và XML4750, bổ sung cột [Hồ sơ trùng] của XML4750 ![image](https://github.com/user-attachments/assets/d43adb83-7504-459f-b05f-2a2db1b9e6ab)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/630
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/627

## [v.3.24.0909.0]()

- ✨: Bổ sung điều kiện để loại bỏ các hồ sơ không có chi phí.
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/123
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/122

## [v.3.24.0906.0]()

- 🐛: Điều chỉnh điều kiện cột `ngay_sinh` khi xuất dữ liệu `Excel 3360`, chỉ lấy 8 ký tự bên trái cột `bang1.ngay_sinh`.
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/126

## [v.3.24.0830.1]()

- 🐛: Sửa lỗi xuất Excel 3360 thiếu cột `tinh_trang_rv`.
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/125
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/577

## [v.3.24.0830.0]()

- ✨: Bổ sung chức năng load dữ liệu 4750 theo mã bệnh nhân. ![image](https://github.com/user-attachments/assets/a8378419-8594-4d20-a8bd-01afc44539fe)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/577

## [v.3.24.0826.0]()

- 🐛: Sửa lỗi xuất Excel 3360 (theo XML4750). ![image](https://private-user-images.githubusercontent.com/130281806/360785826-d8989015-914e-48e0-9519-94fa75d178e6.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjQ2MzM5ODksIm5iZiI6MTcyNDYzMzY4OSwicGF0aCI6Ii8xMzAyODE4MDYvMzYwNzg1ODI2LWQ4OTg5MDE1LTkxNGUtNDhlMC05NTE5LTk0ZmE3NWQxNzhlNi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwODI2JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDgyNlQwMDU0NDlaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1mMjUxNzhlYjRmM2EzNzU3OGQ0YzhlNTcwZTRkMTFiODNmNjFjZDE1Njk2MGI4YjExMGM4MDkzODE4ZWE4ZDZlJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.XLkcyrRsewFxdPXXkQ5TpWgyPs4JK-wTEsUguA3rbc8)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/577

## [v.3.24.0822.0]()

- 🐛: Sửa lỗi không load được dữ liệu XML4750.
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/577

## [v.3.24.0821.0]()

- 🐛: Sửa lỗi không load được dữ liệu XML4750.
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/577

## [v.3.24.0818.0]()

- ✨: Bổ sung báo cáo xuất XML130, xuất dữ liệu Excel 3360 và mẫu C79-HD theo QĐ4750.
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/580
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/577

## [v.3.24.0816.2]()

- 🐛: Sửa lỗi ghi nhận sai chi phí đối với thuốc nội trú có toa trả.
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/43
- ☑: https://github.com/dh-hos/dhg.hosptaltreatment/issues/231

## [v.3.24.0816.1]()

- 🐛: Sửa lỗi ghi nhận sai chi phí đối với thuốc nội trú có toa trả.
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/43
- ☑: https://github.com/dh-hos/dhg.hosptaltreatment/issues/231

## [v.3.24.0816.0]()

- 🐛: Sửa lỗi ghi nhận sai chi phí đối với thuốc nội trú có toa trả.
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/43
- ☑: https://github.com/dh-hos/dhg.hosptaltreatment/issues/231
<<<<<<< HEAD

## [v.3.24.0816.0]()

- 🐛: Sửa lỗi ghi nhận sai chi phí đối với thuốc nội trú có toa trả.
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/43
- ☑: https://github.com/dh-hos/dhg.hosptaltreatment/issues/231
=======

## [v.3.24.0811.0]()
- ✨: Yêu cầu - Hỗ trợ hàm kiểm tra thông tuyến theo Công văn 1923/BHXH-CNTT ngày 20/06/2024
- ✨: Mô tả thực hiện [Ham API tra cuu TT - theo CV 1923-BHXHVN.md
](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/Ham%20API%20tra%20cuu%20TT%20-%20theo%20CV%201923-BHXHVN.md)
- ✨:  + Chuyển hàm sử dụng thông tuyến KQNhanLichSuKCB2024 (Không theo cấu hình trên Admin)
- ✨:  + Sử dụng tài khoản kiểm tra theo tài khoản đăng nhập, điều kiện cụ thể để tài khoản có thể sử dụng tra cứu là có tài khoản BHXH cung cấp khác rỗng, có họ lót và Số CCCD
- ✨:  + Trường hợp tài khoản đăng nhập không hợp lệ, sẽ tìm theo tài khoản được cấu hình theo khoa, và theo bệnh viện trên Danh mục Nhân viên
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/565
>>>>>>> 320f8894a66e4d701e5c4dcec35b483d54ca6c04

## [v.3.24.0808.0]()

- 🐛: Sửa lỗi: XML 4210 tính sai tiền BNCCT và BHTT (BV Tim Mạch AG).
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/124

## [v.3.24.0712.0]()

- ✨: Sổ TT/PT theo [Mô tả thực hiện Thủ thuật/Phẫu thuật đối với Cận lâm sàng](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/M%C3%B4%20t%E1%BA%A3%20th%E1%BB%B1c%20hi%E1%BB%87n%20Th%E1%BB%A7%20thu%E1%BA%ADt-Ph%E1%BA%ABu%20thu%E1%BA%ADt%20%C4%91%E1%BB%91i%20v%E1%BB%9Bi%20C%E1%BA%ADn%20l%C3%A2m%20s%C3%A0ng.md)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/455

## [v.3.24.0710.0]()

- ✨: Mở chức năng báo cáo bệnh nhân HIV có thanh toán chi phí nguồn khác.
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/462
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/121

## [v.3.24.0708.0]()

- 🐛: Sửa lỗi khi load dữ liệu mẫu 21 ngoại trú và mẫu 21 tổng hợp.
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/119

## [v.3.24.0704.0]()

- 🐛: Fix lỗi mất menu báo cáo Quý/năm đối với đơn vị sử dụng tham số tknoitru = 0.
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/118

## [v.3.24.0703.0]()

- ✨: Thay đổi cách lấy các mã địa phương sang dmxa4750.
- ☑: https://github.com/dh-hos-code/DH.ThongTinKSK/issues/7

## [v.3.24.0701.0]()

- ✨: Thực hiện theo yêu cầu chi tiết tại: Biên bản họp `NAS: \DuLieuCongTy\Van Ban Ban Hanh\Bien ban hop\BienBanHop_20240627_Nhom.pdf`.
![image](https://github.com/dh-hos/Mo-ta-he-thong/assets/112069710/6a6f56f8-f21a-48b2-8afb-2238ce21279b). Chi tiết tại mô tả: [CÁCH GHI NHẬN GIÁ TRỊ CỘT XML3.MA_BENH (cột 26, bảng 3 - XML4210)](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML4210/M%C3%B4%20t%E1%BA%A3%20XML4210%20-%20XML3.MA_BENH.md)

## [v.3.24.0629.0]()

- ✨: Bổ sung tiêu chí thời gian xem báo cáo. ![image](https://github.com/dh-hos/To_Lap_Trinh/assets/112069710/3d202ebc-f532-46f0-8406-83ab4faf8610)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/373

## [v.3.24.0625.0]()

- 🐛: Sửa lỗi xuất báo cáo quí năm mẫu 26aTH.
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/117

## [v.3.24.0622.0]()

- ✨: Thay đổi cách tính chi phí theo quy trình trả thuốc/VTYT người bệnh nội  trú. Theo mô tả [MÔ TẢ QUY TRÌNH TRẢ THUỐC/VTYT NGƯỜI BỆNH ĐIỀU TRỊ NỘI TRÚ](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/M%C3%B4%20t%E1%BA%A3%20Quy%20tr%C3%ACnh%20tr%E1%BA%A3%20thu%E1%BB%91c-VTYT%20b%E1%BB%87nh%20%C3%A1n%20n%E1%BB%99i%20tr%C3%BA.md)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/406

## [v.3.24.0620.2]()

- ✨: Bổ sung form so sánh chi phí XML4210 với 4750.
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/372
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0620.1]()

- ✨: Bổ sung form so sánh chi phí XML4210 với 4750.
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/372
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
<<<<<<< HEAD

## [v.3.24.0620.0]()

- ✨: Bổ sung form so sánh chi phí XML4210 với 4750.
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/372
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
=======

## [v.3.24.0619.0]()
- 🐛: Fix lỗi trùng hồ sơ chuyển viện ![](https://i.imgur.com/Rw1iliX.png)
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/116

## [v.3.24.0617.0]()
- 🐛: Fix lỗi chọn ngày bắt đầu và kết thúc khi chọn combo loại báo cáo
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/116
>>>>>>> 10d3ac254f31862dc56dbae3b8cdf6d7bf3f8605

## [v.3.24.0613.1]()
- 🐛: Lỗi - Danh sách chuyển viện ngoại trú thống kê phiếu chuyển viện đã xóa
- ![](https://i.imgur.com/5be5ALe.png)
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/116

## [v.3.24.0613.0]()

- 🐛: Sửa lỗi lấy sai ma_lydo_vvien.
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/389

## [v.3.24.0612.0]()

- 🐛: Sửa lỗi lấy sai ma_lydo_vvien.
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/389

## [v.3.24.0611.1]()

- ✨: Thực hiện [CHỦ ĐỀ: CÁCH GHI NHẬN GIÁ TRỊ CỘT XML1.MA_LYDO_VVIEN (cột 16, bảng 1 - XML4210)](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML4210/Vinh%20-%20Mo%20ta%20XML4210%20-%20XML1.MA_LYDO_VVIEN.md), cập nhật điều kiện xét thứ tự thứ 7
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/389

## [v.3.24.0611.0]()

- ✨: Thực hiện [CHỦ ĐỀ: CÁCH GHI NHẬN GIÁ TRỊ CỘT XML1.MA_LYDO_VVIEN (cột 16, bảng 1 - XML4210)](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML4210/Vinh%20-%20Mo%20ta%20XML4210%20-%20XML1.MA_LYDO_VVIEN.md)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/389

## [v.3.24.0606.0]()

- ✨: Fix lỗi mất logo
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/68

## [v.3.24.0529.0]()

- ✨: Thực hiện theo mô tả [CÁCH GHI NHẬN GIÁ TRỊ CỘT XML1.MA_LYDO_VVIEN (cột 16, bảng 1 - XML4210)](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML4210/Vinh%20-%20Mo%20ta%20XML4210%20-%20XML1.MA_LYDO_VVIEN.md) để xác định MA_LYDO_VVIEN
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/12