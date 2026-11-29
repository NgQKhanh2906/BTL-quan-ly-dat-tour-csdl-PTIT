# Kế hoạch Thuyết trình, Demo Web Thật và Ngân hàng Câu hỏi Vấn đáp (15 phút)

- **Học phần:** Cơ sở dữ liệu (`INT1313`) — PTIT
- **Giảng viên hướng dẫn / chấm bảo vệ:** Cô Nguyễn Quỳnh Chi
- **Đề tài:** Hệ thống quản lý đặt tour du lịch các tỉnh thành tại miền Bắc (`QuanLyDatTour` / Web: `Bắc Việt Travel`)
- **Nhóm thực hiện:** Nhóm 14
  - Nguyễn Tất Đạt (`B24DCCN117`): ERD, ánh xạ lược đồ quan hệ, logic đặt tour (`F1`)
  - Nguyễn Tiến Thịnh (`B24DCCN546`): Thực thể, ràng buộc toàn vẹn, chuẩn hóa `3NF`, logic đánh giá (`F3`), biên tập báo cáo
  - Bùi Đức Tuân (`B24DCCN590`): Yêu cầu dữ liệu, quy tắc nghiệp vụ, logic quản lý/hủy đơn (`F2`), phiếu xác nhận (`R1`), slide thuyết trình
  - Nguyễn Quốc Khánh (`B24DCCN311`): CSDL MySQL, Data Diagram, tìm kiếm (`S1`), báo cáo doanh thu (`R2`), ứng dụng web `Bắc Việt Travel` và điều phối demo
- **Slide Canva của nhóm:** [Học phần : Cơ sở dữ liệu - Bài thuyết trình](https://www.canva.com/design/DAHbcBal-20/2mDqPrDTX6HCkQKxlQdqxw/edit)

> **Lưu ý minh bạch về Slide Canva:** Đường link trên là link chỉnh sửa trên Canva yêu cầu quyền truy cập/đăng nhập ngoài hệ thống, nên tài liệu này không đọc trực tiếp nội dung từng trang trên Canva. Kịch bản slide ở Phần 2 bám sát cấu trúc 8 slide và báo cáo chính thức đã nộp (`Báo cáo BTL Cơ sở dữ liệu Nhóm 14.docx`). Tối nay trước khi ngủ, cả nhóm chỉ cần mở Canva đối chiếu nhanh theo Checklist 3 điểm dưới đây.

### Checklist 3 điểm tự rà trên Canva tối nay (5 phút)
1. **Nhớ chính xác số thứ tự trang Slide có ERD và Slide có Bảng / Data Diagram:** Vì cô sẽ yêu cầu lật lại đúng slide đó ngay lúc nhóm đang nói phần Chuẩn hóa `3NF`.
2. **Kiểm tra Slide Chuẩn hóa `3NF`:** Đảm bảo nội dung trên slide khớp 100% với Chương 4 báo cáo đã nộp: bảng `KhachHang` bản đầu (`MaKH, HoTen, Email, DiaChi, SoID, LoaiThe`) vi phạm `3NF` do `MaKH -> SoID -> LoaiThe`, sau đó tách thành `TheThanhToan(SoID, LoaiThe)` và `KhachHang(MaKH, HoTen, Email, DiaChi, SoID)`.
3. **Đồng bộ tên cột thực tế trên mọi Slide:** Không dùng tên cột nháp cũ (`SoThuTuChuyen`, `MaXe`, `PhiPhatHuy`, `NgayKhoiHanh`). Tên chuẩn đang cài trong MySQL và báo cáo đã nộp là: `LoaiChuyen`, `BienSoXe`, `NgayXuatPhat`, `DiemTour`, `DiemNhaNghi`, và các thuộc tính dẫn xuất `SoDem`, `TongTien`, `TienPhat`, `TienHoan` trong View `v_DonHang_ChiTiet`.

---

## Bảng số liệu chuẩn toàn nhóm phải nhớ đồng bộ

| Hạng mục | Số liệu chính xác (trùng khớp SQL, Diagram, Báo cáo, Web) |
| :--- | :--- |
| **Mô hình ERD (ký hiệu Chen)** | **11 thực thể** (`10` thực thể mạnh + `1` thực thể yếu `ChuyenTrungChuyen`), **12 mối liên kết** (toàn bộ `1 - N`) |
| **Lược đồ quan hệ / MySQL** | **12 bảng**, **13 khóa ngoại (`FK`)**, **56 ràng buộc khai báo** (`12 PK`, `13 FK`, `27 CHECK`, `4 UNIQUE`), **2 View** (`v_DonHang_ChiTiet`, `v_LichTrungChuyen`) |
| **Kiểm soát liên bảng** | **11 quy tắc (`RB22`–`RB32`)** trong `database/4_KiemTra_RangBuoc.sql` + Transaction trong tầng Python |
| **Dữ liệu mẫu gốc (`1_QuanLyDatTour_v3.sql`)** | **104 dòng** (`15 TinhThanh`, `4 TrangThaiDonHang`, `5 TheThanhToan`, `8 KhachHang`, `10 SDT_KhachHang`, `9 Tour`, `12 LichTrinh`, `9 NhaNghi`, `3 DonViVanTai`, `7 Xe`, `14 DonHang`, `8 ChuyenTrungChuyen`) |
| **Mốc thời gian Demo (`db.py`)** | `CHE_DO_DEMO = True` -> cố định **`23/10/2026 08:00:00`** để toàn bộ lịch trình tháng 10–12/2026 và ca kiểm thử khớp báo cáo |
| **Kỳ báo cáo doanh thu mặc định (`01/09/2026` – `31/12/2026`)** | **Trước demo:** `79.110.000 đ` (Dịch vụ `72.120.000 đ` + Phạt `6.990.000 đ`), `10` đơn hoạt động, `26` khách, `4` đơn hủy.<br>**Sau demo (Bước 2 + Bước 5 + Bước 6):** **`80.710.000 đ`** (Dịch vụ `72.120.000 đ` + Phạt `8.590.000 đ`), `10` đơn, `27` khách, `5` đơn hủy; điểm TB tour `T02` (Sa Pa) đổi `5.0 -> 4.5` (2 lượt) |

---

## Phần 1. Giải mã phong cách hỏi của cô Nguyễn Quỳnh Chi & Chiến lược ứng phó

Từ 4 ảnh ghi chú kinh nghiệm của các nhóm bảo vệ trước, có thể rút ra 4 đặc điểm chấm bài rất rõ của cô:

1. **Cô không hỏi lý thuyết chung chung mà hỏi thẳng vào chính thiết kế nhóm làm:** Cô nhìn thẳng vào ERD, Data Diagram và các bảng của nhóm để tìm chỗ bất thường hoặc chỗ có nhiều cách thiết kế rồi chất vấn ngay tại đó.
2. **Cô ngắt lời và hỏi ngay tại chỗ cô thấy có vấn đề:** Khi nhóm đang trình bày ERD hoặc bảng, hễ thấy thực thể lạ hoặc đường nối đáng ngờ, cô sẽ hỏi luôn ở slide đó chứ không đợi đến cuối giờ.
3. **Khi nói đến chuẩn hóa `3NF`, cô bắt quay ngược lại slide bảng / ERD để soi đối chiếu:** Cô kiểm tra xem lời giải thích chuẩn hóa có khớp với sơ đồ và bảng liên kết đã trình bày trước đó hay không.
4. **Quan điểm của cô: "Ánh xạ sang bảng thì khó sai, sai là sai thiết kế từ đầu":** Nếu một bảng có vấn đề ở bước chuẩn hóa hoặc ràng buộc, cô sẽ truy ngược về việc nhóm xác định thực thể, thuộc tính và mối liên kết ở ERD có hợp lý ngay từ đầu hay chưa.

### Nhận diện 3 điểm nóng trên bài Nhóm 14 mà cô gần như chắc chắn sẽ hỏi (suy từ 4 ảnh)

| Điểm nóng trên bài của Nhóm 14 | Vì sao cô sẽ dừng lại hỏi? | Giải pháp xử lý & câu rào trước |
| :--- | :--- | :--- |
| **1. Đưa `TrangThaiDonHang` thành một thực thể riêng trên ERD** | Nhiều sinh viên chỉ để `TrangThai` là thuộc tính của `DonHang`. Trên ERD của nhóm, `TrangThaiDonHang` đứng thành 1 thực thể riêng (`MaTrangThai, TenTrangThai, ThuTu`) nối `1 - N` tới `DonHang`. | Chủ động nói rõ 1 câu ở Slide ERD: đây là **thực thể danh mục tham chiếu (lookup entity)** lưu 4 trạng thái cố định kèm thứ tự hiển thị `ThuTu` và tránh lặp chuỗi ký tự ở hàng loạt đơn hàng, dễ ràng buộc `FOREIGN KEY`. |
| **2. Thực thể yếu `ChuyenTrungChuyen`** | Đây là thực thể yếu duy nhất trên ERD (viền đôi, mối liên kết xác định `CoChuyen` viền đôi, khóa bộ phận `LoaiChuyen` gạch đứt, nhưng lại có đường nối đơn từ `Xe`). | Giải thích rạch ròi 3 ý: (a) phụ thuộc tồn tại (`ON DELETE CASCADE` theo `DonHang`), (b) phụ thuộc định danh (khóa ghép `(MaDonHang, LoaiChuyen)`), (c) có thêm FK tùy chọn `BienSoXe` (`NULL` khi mới đặt chưa điều xe, `ON DELETE SET NULL`). |
| **3. Mâu thuẫn biểu kiến giữa ERD/Bảng đã tách `TheThanhToan` và mục Chuẩn hóa `3NF`** | **Đây chính là ý bạn Tất Đạt cảnh báo trong ảnh 3 và ảnh 4:** Trên ERD (Slide đầu) và Data Diagram, `TheThanhToan(SoID, LoaiThe)` đã tách sẵn thành thực thể/bảng riêng và `KhachHang` chỉ còn `SoID` (`FK`), không còn `LoaiThe`. Nhưng khi sang phần Chuẩn hóa `3NF`, nhóm lại trình bày: *"bảng `KhachHang` vi phạm `3NF` vì `MaKH -> SoID -> LoaiThe` nên tách bảng `TheThanhToan`"*! Nếu không giải thích khéo, cô sẽ bắt quay lại Slide ERD/Bảng rồi hỏi: *"Trên ERD và bảng lúc nãy các em tách sẵn rồi cơ mà, sao đến `3NF` lại bảo mới tách?"* | **Khuyến nghị dứt khoát: KHÔNG xóa phần `TheThanhToan` khỏi `3NF`** (vì đây là bằng chứng chuẩn hóa quan trọng nhất ăn 1,0 điểm Tiêu chí 4 trong báo cáo đã nộp). Thay vào đó, **rào trước đúng 1 câu ngay đầu Slide `3NF`**: *"Thưa cô, sơ đồ ERD và 12 bảng em vừa trình bày ở trên là kết quả **phiên bản hoàn thiện (`v3`) sau khi nhóm đã chuẩn hóa xong**. Còn ở đây nhóm em trình bày lại quá trình kiểm tra ngược từ thiết kế ban đầu (`v1`), khi mới đưa thuộc tính `SoID` và `LoaiThe` vào thẳng thực thể `KhachHang` trước khi tách thành `TheThanhToan` như sơ đồ cuối."* |

### Chiến thuật giữ nhịp 15 phút khi cô ngắt lời
- **Đừng để cháy giờ vì trình bày dài dòng phần lý thuyết:** Rút phần Slide còn **6 phút 30 giây** (thay vì 7 phút), giữ hẳn **6 phút** cho Demo Web thật + Workbench (điểm ăn tiền thực tế) và **2 phút 30 giây** đệm cho các câu cô ngắt ngang + hỏi đáp cuối giờ.
- **Khi cô ngắt lời để hỏi ngay trên Slide:** Người đang nói trả lời thẳng vào ý cô hỏi trong **20–30 giây** (ngắn gọn, đúng bản chất), không đọc lại cả đoạn văn. Nếu câu hỏi thuộc phần của thành viên khác, nói: *"Về ý này bạn [Tên] phụ trách thiết kế xin phép trả lời ngắn gọn ạ"* rồi chuyển tiếp mượt về lại slide đang nói.

---

## Phần 2. Timeline 15 phút & Kịch bản Lời nói chi tiết theo Slide (0:00 – 6:30)

| Mốc thời gian | Thời lượng | Phần việc | Người nói chính | Nội dung trọng tâm |
| :--- | :---: | :--- | :--- | :--- |
| `0:00 – 1:15` | `1:15` | Slide 1–3 | **Tuân** | Giới thiệu nhóm, bài toán, 15 tỉnh miền Bắc (sau sáp nhập), quy tắc nghiệp vụ & 5 mức phạt |
| `1:15 – 3:45` | `2:30` | Slide 4–5 | **Đạt** | ERD 11 thực thể, 12 mối liên kết; giải thích thực thể yếu, đa trị, dẫn xuất, phức hợp và `TrangThaiDonHang` |
| `3:45 – 6:00` | `2:15` | Slide 6–7 | **Thịnh** | Ánh xạ 12 bảng, 13 FK, 56 ràng buộc, Data Diagram; chuẩn hóa `3NF` (rào trước `v1 -> v3` ở `TheThanhToan`) |
| `6:00 – 6:30` | `0:30` | Slide 8 | **Khánh** | Giới thiệu kiến trúc Web thật `Bắc Việt Travel` (React + FastAPI tái sử dụng 100% CSDL 12 bảng) và vào Demo |
| `6:30 – 12:30` | `6:00` | Demo Live | **Khánh** (máy) + cả nhóm thuyết minh | 8 bước khép kín trên `http://127.0.0.1:8000` và MySQL Workbench (`4_KiemTra_RangBuoc.sql`) |
| `12:30 – 15:00` | `2:30` | Vấn đáp | **Cả nhóm** | Trả lời câu hỏi xoáy của cô Nguyễn Quỳnh Chi |

### Lời thoại chi tiết từng thành viên cho phần Slide

#### 1. Tuân (`0:00 – 1:15` — Slide 1, 2, 3)
> "Em chào cô ạ. Em là Bùi Đức Tuân, đại diện Nhóm 14 trình bày đề tài **Hệ thống quản lý đặt tour du lịch các tỉnh thành tại miền Bắc**. Nhóm em gồm 4 thành viên: bạn Đạt phụ trách ERD và nghiệp vụ đặt tour, bạn Thịnh phụ trách chuẩn hóa `3NF`, đánh giá và biên tập báo cáo, bạn Khánh phụ trách cài đặt CSDL MySQL, Data Diagram và điều phối web demo, còn em phụ trách nghiệp vụ quản lý đơn, phiếu xác nhận và slide.
>
> Hệ thống giải quyết 4 bài toán thực tế của công ty lữ hành tại **15 tỉnh thành miền Bắc**: tránh bán vượt số chỗ của lịch trình, quản lý lưu trú đúng tỉnh điểm đến và xe trung chuyển đón trả, tự động hóa công thức tính tiền và mức phạt hủy, cũng như thống kê doanh thu và xếp hạng nơi nghỉ.
>
> Quy tắc nghiệp vụ cốt lõi gồm 3 điểm:
> - Một là vòng đời 4 trạng thái đơn hàng: `DAT` (Đã đặt tour) chuyển sang `THANHTOAN`, rồi `HOANTHANH` sau khi kết thúc tour, hoặc rẽ nhánh sang `HUY`.
> - Hai là tổng tiền được tính động từ tiền tour cộng tiền phòng theo số đêm thực tế (`SoDem = NgayKetThuc - NgayXuatPhat`).
> - Ba là chính sách phạt hủy gồm 5 mức: miễn phí `0%` nếu hủy trong 24 giờ sau khi đặt và còn trước khởi hành từ 7 ngày trở lên; phạt `10%` nếu trước từ 15 ngày; `30%` từ 7 đến 14 ngày; `50%` từ 3 đến 6 ngày; và `100%` nếu hủy dưới 3 ngày.
> Tiếp theo, em xin mời bạn Đạt trình bày mô hình ERD ạ."

#### 2. Đạt (`1:15 – 3:45` — Slide 4, 5 — Chuẩn bị sẵn tâm thế cô hỏi ngắt ngang)
> "Thưa cô, em là Đạt. Trên Slide là sơ đồ ERD theo ký hiệu Chen gồm **11 thực thể** và **12 mối liên kết** đều ở dạng `1 - N`, xoay quanh thực thể trung tâm là `DonHang`.
>
> Cụ thể gồm 4 cụm chính: cụm Khách hàng (`KhachHang`, `TheThanhToan`), cụm Sản phẩm (`TinhThanh`, `Tour`, `LichTrinh`), cụm Đối tác (`NhaNghi`, `DonViVanTai`, `Xe`) và cụm Giao dịch (`TrangThaiDonHang`, `DonHang`, `ChuyenTrungChuyen`). Trong đó, `TrangThaiDonHang` được tách thành thực thể danh mục riêng để chuẩn hóa mã trạng thái và thứ tự hiển thị `ThuTu`, tránh lặp chuỗi trạng thái trong `DonHang`.
>
> Có 4 điểm thiết kế đặc biệt trên ERD:
> 1. **Thực thể yếu `ChuyenTrungChuyen`** (viền chữ nhật đôi) nối với `DonHang` qua mối liên kết xác định `CoChuyen` (hình thoi đôi): chuyến xe không thể tồn tại độc lập ngoài đơn hàng, mỗi đơn có tối đa 2 chuyến phân biệt bằng khóa bộ phận `LoaiChuyen` (`DON_TAI_NHA` hoặc `VE_NOI_NGHI`), và có thể liên kết tùy chọn với `Xe` khi đã điều xe.
> 2. **Thuộc tính đa trị `SDT`** của `KhachHang` (elip đôi) vì một khách có thể đăng ký nhiều số điện thoại.
> 3. **4 thuộc tính dẫn xuất** (elip nét đứt): `SoDem` ở `LichTrinh`, cùng `TongTien`, `TienPhat`, `TienHoan` ở `DonHang` — nhóm không lưu cứng trong bảng mà tính trực tiếp bằng View để tránh sai lệch.
> 4. **2 thuộc tính phức hợp**: `DanhGiaTour` (gồm `DiemTour`, `NhanXetTour`) và `DanhGiaNhaNghi` (gồm `DiemNhaNghi`, `NhanXetNhaNghi`).
> Tiếp theo, mời bạn Thịnh trình bày phần chuyển sang mô hình quan hệ và chuẩn hóa `3NF` ạ."

#### 3. Thịnh (`3:45 – 6:00` — Slide 6, 7 — Chú ý câu rào trước ở `3NF`)
> "Thưa cô, em là Thịnh. Từ 11 thực thể và 12 mối liên kết trên ERD, nhóm ánh xạ theo 4 quy tắc chuẩn sang mô hình quan hệ gồm **12 bảng** và **13 khóa ngoại** trên Data Diagram của MySQL Workbench:
> - 10 thực thể mạnh tạo 10 bảng tương ứng; các thuộc tính dẫn xuất không lưu; thuộc tính phức hợp tách thành các cột con (`DiemTour`, `NhanXetTour`, `DiemNhaNghi`, `NhanXetNhaNghi`).
> - Thuộc tính đa trị `SDT` tách thành bảng thứ 12 là `SDT_KhachHang(MaKH, SoDienThoai)` có khóa chính ghép và khóa ngoại thứ 13 trỏ về `KhachHang`.
> - Thực thể yếu `ChuyenTrungChuyen` nhận khóa chính ghép `(MaDonHang, LoaiChuyen)`.
> - Toàn bộ CSDL có **56 ràng buộc khai báo** (`12 PK`, `13 FK`, `27 CHECK`, `4 UNIQUE`) và **2 View** (`v_DonHang_ChiTiet`, `v_LichTrungChuyen`). Riêng cột `SoChoDaDat` ở `LichTrinh` được giữ lại có kiểm soát để MySQL thực thi ngay ràng buộc `CHECK (SoChoDaDat BETWEEN 0 AND SoChoToiDa)` chống bán quá chỗ.
>
> Sang phần kiểm tra chuẩn hóa `3NF`: **lưu ý với cô là sơ đồ ERD và Data Diagram ở slide trước là bản hoàn thiện sau khi đã chuẩn hóa**. Khi xét ngược lại từ thiết kế ban đầu lúc mới đưa thông tin thẻ vào bảng `KhachHang(MaKH, HoTen, Email, DiaChi, SoID, LoaiThe)`, nhóm phát hiện `SoID` không phải khóa ứng viên vì người thân trong gia đình có thể dùng chung một số thẻ, nhưng một `SoID` chỉ xác định duy nhất một `LoaiThe`. Như vậy phát sinh phụ thuộc bắc cầu **`MaKH -> SoID -> LoaiThe`** vi phạm `3NF`. Nhóm tách thành `TheThanhToan(SoID, LoaiThe)` và `KhachHang(..., SoID)` để đạt chuẩn `3NF` toàn bộ **12/12 bảng**, kiểm chứng ghép lại bằng `LEFT JOIN` ra đủ 8 khách hàng, không mất thông tin.
> Sau đây mời bạn Khánh giới thiệu nhanh ứng dụng web và chạy demo thực tế ạ."

#### 4. Khánh (`6:00 – 6:30` — Slide 8 — Cầu nối vào Demo Web thật)
> "Thưa cô, em là Khánh. Để bảo vệ hệ thống và minh họa trực quan hơn, ngoài bộ giao diện Streamlit gốc trong báo cáo, nhóm em đã đóng gói ứng dụng thành **Web hoàn chỉnh (`Bắc Việt Travel`)** dùng **React + FastAPI**, kết nối trực tiếp vào **cùng một CSDL MySQL 12 bảng `QuanLyDatTour`** và **tái sử dụng toàn bộ tầng truy vấn SQL, Transaction trong `db.py` và `services.py`**. Sau đây em xin phép demo khép kín 8 bước trực tiếp trên web và đối soát trên MySQL Workbench ạ."

---

## Phần 3. Kế hoạch Demo trực tiếp trên Web thật (`Bắc Việt Travel`) & MySQL Workbench (6:30 – 12:30)

### Checklist chuẩn bị 5 phút trước khi lên bảng
1. **Reset dữ liệu gốc trước khi trình bày:** Mở MySQL Workbench, chạy lại toàn bộ `database/1_QuanLyDatTour_v3.sql` (`Ctrl + Shift + Enter`) để dữ liệu về đúng 104 dòng mẫu (`14 DonHang`, chưa có `DH015`, `DH010` đang `DAT`, `DH004` chưa đánh giá).
2. **Mở sẵn 1 terminal duy nhất khởi chạy Web thật** tại `d:\Khanh\CSDL` (frontend đã được build sẵn tại `web_app/frontend/dist`, nên FastAPI phục vụ cả API lẫn giao diện trên cùng một cổng `8000`):
   ```powershell
   .\.venv\Scripts\python.exe -m uvicorn web_app.backend.main:app --host 127.0.0.1 --port 8000
   ```
   *(Kiểm tra biến môi trường `MYSQL_PASSWORD` đã khớp máy trình chiếu. Mở sẵn trình duyệt Chrome/Edge tại `http://127.0.0.1:8000`, phóng to 100%–110%, xác nhận thanh điều hướng có đủ 7 mục: `Tổng quan`, `Tra cứu lịch trình`, `Đặt tour`, `Quản lý & Hủy đơn`, `Đánh giá chuyến đi`, `Phiếu xác nhận`, `Báo cáo doanh thu`. Lưu ý `AuthContext.tsx` tự động cấp phiên quản trị mặc định nên không bị vướng màn hình đăng nhập khi chuyển trang).*
3. **Mở sẵn MySQL Workbench** với tab `database/4_KiemTra_RangBuoc.sql` và 1 tab query trống để test lỗi ràng buộc ở Bước 8.
4. **Chuẩn bị sẵn dữ liệu copy/gõ nhanh (hoặc dán sẵn ra Notepad)** để tránh gõ nhầm dưới áp lực thời gian:
   - Bước 2 (`KH006`): Họ tên `Vũ Thị Hà` | SĐT `0398765432`
   - Bước 3 (Test lỗi): SĐT sai `09123` hoặc bỏ trống địa chỉ đón
   - Bước 5 (Hủy `DH010`): Lý do `Khách bận công tác đột xuất`
   - Bước 6 (Đánh giá `DH004`): Nhận xét tour `Cảnh đẹp, lịch trình vừa sức.` | Nhận xét nơi nghỉ `Phòng ấm, sạch sẽ.`
5. **Dự phòng sự cố:** Nếu máy chiếu không chạy được `uvicorn` hoặc lỗi trình duyệt xuất PDF, mở ngay thư mục `tour_app` chạy `streamlit run app.py` (cổng `8501`), hoặc mở video demo dự phòng.

---

### Kịch bản 8 bước Demo Web thật & Thuyết minh song song (6 phút)

| Bước | Thời lượng | Trang Web / Công cụ | Thao tác tay của Khánh trên máy | Ai nói & Nói gì |
| :---: | :---: | :--- | :--- | :--- |
| **1** | `0:35` | **Tổng quan** (`/`) -> **Tra cứu lịch trình** (`/explore`) | - Chỉ nhanh 4 thẻ KPI trên `/` (`15` tỉnh, `9` tuyến tour, `9` lịch trình mở bán, đánh giá TB `4.5 / 5`).<br>- Bấm `Tra cứu lịch trình`.<br>- Thử nhập `Giá từ = 5000000`, `Giá đến = 1000000` -> chỉ dòng báo lỗi đỏ tức thời `"Giá đến phải lớn hơn hoặc bằng giá từ."`.<br>- Bấm `Đặt lại bộ lọc`, sau đó bấm nút **`Tour cao cấp (từ 10 triệu)`** -> hiện đúng 3 lịch trình **`LT08`**, **`LT09`**, **`LT12`**. | **Khánh:** Chỉ dùng duy nhất 1 câu `SELECT` có tham số `(@Loc IS NULL OR ...)` xử lý mọi tổ hợp 8 bộ lọc mà không cộng chuỗi (tránh SQL Injection). |
| **2** | `1:15` | **Đặt tour** (`/book`) | - Chọn lịch trình **`LT10`** (`Hà Giang - Đồng Văn - Mã Pì Lèng 4N3Đ`, khởi hành `26/11/2026 20:00`, còn `20` chỗ).<br>- Tăng `Số lượng khách` lên **`5`**.<br>- Ở mục Thông tin khách hàng: gõ Họ tên **`Vũ Thị Hà`**, SĐT **`0398765432`** -> đợi `0.3s` hiện khung xanh `"Tìm thấy tài khoản khách hàng cũ khớp thông tin"` -> bấm nút **`Dùng tiếp tài khoản cũ`** (`KH006`).<br>- Ở Dịch vụ lưu trú: chọn **`NN08 - Homestay Cao Nguyên Đá`**, tăng lên **`2` phòng**.<br>- Ở Xe trung chuyển: tích **`Xe đón tại nhà`** (địa chỉ tự điền `3 Hùng Vương, Lào Cai`), chọn ngày `26/11/2026`, giờ **`15:00`**; tích **`Xe về nơi nghỉ`**, chọn ngày `27/11/2026`, giờ **`10:00`**.<br>- Chỉ cột phải: Tiền tour `29.500.000 đ`, Tiền phòng `2.520.000 đ`, Tổng **`32.020.000 đ`** -> bấm **`Xác nhận đặt tour`**. | **Đạt:** Nơi nghỉ tự lọc theo tỉnh đến (`Tuyên Quang`), giá dự toán tính theo số đêm thực tế (`3` đêm). Khi xác nhận, backend kiểm tra trùng khách hàng cũ và chạy **1 Transaction** gồm: `INSERT DonHang` (`DH015`), `UPDATE LichTrinh` (trừ chỗ `LT10` còn `15`), `INSERT ChuyenTrungChuyen` (2 dòng). |
| **3** | `0:45` | **Đặt tour** (`/book`) | - Trên màn hình thành công bấm **`Đặt thêm tour khác`**.<br>- Chọn lịch trình **`LT06`** (`Hà Nội - Tràng An - Bái Đính 1 ngày`) -> chỉ vào khung Dịch vụ lưu trú thấy tự động ẩn và hiện thông báo `"Chuyến đi trong ngày không bao gồm lưu trú qua đêm."` (đảm bảo `RB25`).<br>- Tích **`Xe đón tại nhà`**, xóa trắng ô `Địa chỉ đón`, nhập SĐT sai `09123` rồi bấm **`Xác nhận đặt tour`** -> hiện khung cảnh báo đỏ chặn ngay trước khi chạm CSDL. | **Đạt:** Minh họa kiểm tra tính đúng đắn 2 lớp (Tiêu chí 5): Lớp 1 tại Form + Backend chặn lỗi nhập liệu; Lớp 2 tại `CHECK` của MySQL (sẽ test trực tiếp ở Bước 8). |
| **4** | `0:35` | **Phiếu xác nhận** (`/confirmations`) | - Mở mục `Phiếu xác nhận`, chọn đơn **`DH015`** vừa tạo (có thể chọn lướt `DH008` để cô thấy phiếu của đơn đã hủy cũng hiện tỷ lệ phạt `30%`).<br>- Thử xóa trống ô `Nhân viên lập phiếu` và bấm **`Tải phiếu xác nhận (PDF - A4 dọc)`** -> bị chặn và báo đỏ yêu cầu nhập người lập.<br>- Nhập lại tên nhân viên lập phiếu (`Bùi Đức Tuân`), bấm **`Tải phiếu xác nhận (PDF - A4 dọc)`**, mở file PDF vừa tải cho cô xem vừa khít **1 trang A4 dọc**. | **Tuân:** Đáp ứng Tiêu chí 7: nêu rõ người lập (nhân viên) và người nhận (khách hàng), gom nhiều SĐT bằng `GROUP_CONCAT`, chống XSS bằng `html.escape`, xuất PDF thật qua trình duyệt headless. |
| **5** | `0:55` | **Quản lý & Hủy đơn** (`/orders`) | - Bấm vào dòng đơn **`DH010`** (`Trần Thị Bình` - `LT05` - `4` khách - `16.000.000 đ`) để mở ngăn chi tiết bên phải.<br>- Bấm nút **`Hủy đơn hàng`** -> khung xem trước tự tính tại `23/10/2026 08:00`: còn **`22 ngày`**, mức phạt **`10%`**, giữ lại **`1.600.000 đ`**, hoàn khách **`14.400.000 đ`**.<br>- Chỉ nút `Xác nhận hủy đơn` đang bị khóa khi chưa nhập lý do hoặc chưa tích đồng ý.<br>- Nhập lý do `"Khách bận công tác đột xuất"`, tích `"Khách hàng đã đồng ý..."`, bấm **`Xác nhận hủy đơn`**. | **Tuân:** Hủy đơn chạy trong **1 Transaction** cập nhật 3 bảng: `DonHang` (`HUY`, `NgayHuy`, `LyDoHuy`), `LichTrinh` (trả lại `4` chỗ cho `LT05`), và `DELETE ChuyenTrungChuyen` (`RB30`). Điều kiện `WHERE MaTrangThai IN ('DAT', 'THANHTOAN')` kèm kiểm tra `rowcount` giúp 2 người bấm hủy cùng lúc cũng không hoàn chỗ 2 lần. |
| **6** | `0:35` | **Đánh giá chuyến đi** (`/reviews`) | - Chọn khách **`KH001 - Nguyễn Văn An`** -> hệ thống báo không có chuyến đi chờ đánh giá (vì `DH001` đã đánh giá, `DH007` chưa hoàn thành).<br>- Đổi sang **`KH004 - Phạm Thu Dung`** -> hiện đơn **`DH004`** (`Sa Pa 3N2Đ`, nơi nghỉ `Nhà nghỉ Sương Sớm`).<br>- Chọn `4` sao tour, gõ nhận xét `"Cảnh đẹp, lịch trình vừa sức."`, chọn `4` sao nơi nghỉ, gõ `"Phòng ấm, sạch sẽ."` -> bấm **`Gửi đánh giá chuyến đi`** -> lưu thành công và `DH004` biến mất khỏi danh sách chờ. | **Thịnh:** Chỉ đơn `HOANTHANH` và `NgayDanhGia IS NULL` mới được phép đánh giá (`chk_DonHang_DanhGia`), chống đánh giá 2 lần, và chỉ hiển thị đánh giá nơi nghỉ khi đơn có đặt nhà nghỉ (`chk_DonHang_DanhGiaNhaNghi`). |
| **7** | `0:45` | **Báo cáo doanh thu** (`/reports`) | - Giữ kỳ mặc định `01/09/2026` – `31/12/2026`.<br>- Chỉ 4 thẻ KPI đã nhảy số **trực tiếp từ dữ liệu vừa thao tác**: Tổng doanh thu **`80.710.000 đ`** (`72.120.000 đ` dịch vụ + `8.590.000 đ` phạt hủy), `10` đơn, `27` khách, `5` đơn hủy.<br>- Chỉ vào bảng: tour `T02` (Sa Pa) điểm TB vừa cập nhật từ `5.0` xuống **`4.5`**, và bảng xếp hạng nơi nghỉ đã xuất hiện thêm **`NN04 - Nhà nghỉ Sương Sớm` (`4.0` sao)**.<br>- Bấm **`Xuất báo cáo PDF (A4 ngang)`** và mở file PDF cho cô xem 2 ô chữ ký (`Người lập báo cáo` và `Ban Giám đốc duyệt`). | **Khánh:** Báo cáo dùng `GROUP BY t.MaTour, t.TenTour WITH ROLLUP` và `GROUPING()` để sinh dòng `TỔNG CỘNG` ngay trong MySQL; minh chứng toàn bộ thao tác ở các bước trước đã cập nhật live và đồng bộ trên cả Web lẫn PDF. |
| **8** | `0:35` | **MySQL Workbench** | - Chạy 2 câu lệnh thử vi phạm Lớp 2: (1) `UPDATE LichTrinh SET SoChoDaDat = 13 WHERE MaLichTrinh = 'LT08';` -> báo đỏ **`Error Code: 3819`** (`chk_LichTrinh_SoChoDaDat`); (2) `DELETE FROM KhachHang WHERE MaKH = 'KH001';` -> báo đỏ **`Error Code: 1451`** (ràng buộc khóa ngoại `RESTRICT`).<br>- Chạy toàn bộ file **`database/4_KiemTra_RangBuoc.sql`** -> kết quả trả về **0 dòng (rỗng)**. | **Khánh:** Sau toàn bộ thao tác đặt mới (`DH015`), hủy đơn (`DH010`) và đánh giá (`DH004`), cả 11 quy tắc liên bảng `RB22`–`RB32` đều sạch `0` lỗi vi phạm. Xin mời cô đặt câu hỏi vấn đáp ạ. |

---

## Phần 4. Bộ Câu hỏi Vấn đáp Dự đoán của Cô Nguyễn Quỳnh Chi & Đáp án Chuẩn (22 câu)

### Nhóm A. 3 Điểm nóng CHẮC CHẮN HỎI (Suy ra trực tiếp từ 4 ảnh lưu ý)

#### Câu A1 (Ảnh 3): "Tại sao nhóm lại đưa Trạng thái đơn hàng (`TrangThaiDonHang`) thành một thực thể riêng trên ERD? Sao không để là một thuộc tính `TrangThai` trong `DonHang` rồi dùng `CHECK` như `LoaiHinh` hay `LoaiThe`?"
- **Cách trả lời chuẩn xác:**
  > "Thưa cô, nhóm em tách `TrangThaiDonHang(MaTrangThai, TenTrangThai, ThuTu)` thành một thực thể danh mục (lookup entity) vì 3 lý do:
  > 1. Trên giao diện nghiệp vụ, trạng thái không chỉ có mã (`DAT`, `THANHTOAN`, `HOANTHANH`, `HUY`) mà còn gắn kèm tên hiển thị tiếng Việt (`Đã đặt tour`, `Đã thanh toán`,...) và thứ tự quy trình (`ThuTu = 1..4`) dùng để sắp xếp các trạng thái chuyển tiếp hợp lệ ở màn hình Quản lý đơn. Nếu gộp vào `DonHang` thì cả `TenTrangThai` và `ThuTu` sẽ lặp lại ở mọi đơn hàng hoặc phải hard-code ở tầng ứng dụng.
  > 2. Tách thành thực thể riêng có khóa ngoại `MaTrangThai` trỏ về `TrangThaiDonHang` giúp quản lý danh mục trạng thái tập trung trong CSDL, dễ mở rộng thêm trạng thái mới sau này (ví dụ `CHO_HOAN_TIEN`) mà không cần `ALTER TABLE DonHang` để sửa ràng buộc `CHECK`.
  > 3. Trong khi đó, `LoaiHinh` của `NhaNghi` (`Nhà nghỉ`, `Homestay`) hay `LoaiThe` của `TheThanhToan` (`Visa`, `MasterCard`, `ATM nội địa`) chỉ là nhãn phân loại đơn giản không có thuộc tính đi kèm (`ThuTu`, mô tả) nên nhóm giữ lại làm thuộc tính có `CHECK` cho gọn sơ đồ."

#### Câu A2 (Ảnh 3): "Hãy giải thích thực thể yếu `ChuyenTrungChuyen` trên ERD của nhóm. Tại sao nó là thực thể yếu, khóa chính là gì, và tại sao có đường nối sang `Xe`?"
- **Cách trả lời chuẩn xác:**
  > "Thưa cô, `ChuyenTrungChuyen` thỏa mãn đầy đủ cả 2 điều kiện của thực thể yếu:
  > 1. **Phụ thuộc tồn tại:** Một chuyến xe trung chuyển chỉ sinh ra để phục vụ một đơn đặt tour cụ thể. Nếu đơn hàng bị hủy hoặc bị xóa (`ON DELETE CASCADE`), chuyến trung chuyển không thể tồn tại độc lập.
  > 2. **Phụ thuộc định danh:** Bản thân `ChuyenTrungChuyen` không cần mã tự tăng riêng (`MaChuyen`), vì theo nghiệp vụ mỗi đơn chỉ có tối đa 2 chuyến thuộc 2 loại cố định là đón tại nhà (`DON_TAI_NHA`) và về nơi nghỉ (`VE_NOI_NGHI`). Nhóm dùng `LoaiChuyen` làm **khóa bộ phận** (gạch chân nét đứt trên ERD), kết hợp qua mối liên kết xác định viền đôi `CoChuyen` với khóa chủ `MaDonHang` để tạo khóa chính ghép **`(MaDonHang, LoaiChuyen)`**. Thiết kế này tự động chặn luôn việc một đơn vô tình tạo 2 chuyến đón tại nhà giống nhau.
  > 3. **Về đường nối sang `Xe` (`PhucVu`):** Khi khách vừa đặt tour trên web, đơn mới ghi nhận nhu cầu đón/trả và địa chỉ đón; việc gán biển số xe (`BienSoXe`) có thể do điều hành phân công sau. Do đó bên `ChuyenTrungChuyen` tham gia **một phần** (nét đơn) vào mối liên kết `PhucVu` với `Xe`, cột `BienSoXe` cho phép `NULL` và đặt `ON DELETE SET NULL`."

#### Câu A3 (Ảnh 3 & Ảnh 4): "Trên ERD và Lược đồ quan hệ lúc nãy các em đã tách `TheThanhToan` thành thực thể/bảng riêng rồi, sao đến phần `3NF` lại nói 'tách số ID thẻ và loại thẻ khỏi `KhachHang`'? Có mâu thuẫn không?"
*(Đây là câu cực dễ bị hỏi xoáy khi cô bắt quay lại slide ERD / Data Diagram lúc đang nghe `3NF`)*
- **Cách trả lời chuẩn xác:**
  > "Thưa cô, không mâu thuẫn mà đây là **kết quả của quy trình thiết kế lặp và đồng bộ ngược** trong đồ án ạ:
  > - Ở **phiên bản thiết kế ban đầu (`v1`)**, nhóm đặt luôn 2 thuộc tính `SoID` và `LoaiThe` vào thực thể `KhachHang(MaKH, HoTen, Email, DiaChi, SoID, LoaiThe)`.
  > - Khi kiểm tra đến dạng chuẩn `3NF`, nhóm phát hiện nhiều khách hàng là người thân cùng một gia đình có thể dùng chung một số thẻ `SoID` (nên `SoID` không phải khóa ứng viên của `KhachHang`), nhưng mỗi số thẻ `SoID` lại xác định duy nhất một loại thẻ (`SoID -> LoaiThe`). Do đó bảng `KhachHang` cũ bị phụ thuộc bắc cầu **`MaKH -> SoID -> LoaiThe`**, vi phạm `3NF` (gây dị thường cập nhật khi sửa loại thẻ, hoặc xóa khách cuối cùng thì mất thông tin thẻ).
  > - Nhóm quyết định tách bảng **`TheThanhToan(SoID, LoaiThe)`** và giữ `SoID` làm khóa ngoại trong `KhachHang`. Sau khi chốt phép tách ở bước chuẩn hóa, nhóm đã **cập nhật đồng bộ ngược lại lên ERD và Data Diagram bản cuối (`v3`)** để mọi tài liệu và script SQL khớp nhau 100%.
  > - Phép tách bảo toàn thông tin (Lossless-Join) theo định lý Heath vì giao của 2 bảng là `{SoID}` — chính là khóa chính của `TheThanhToan`. Khi chạy `LEFT JOIN KhachHang` với `TheThanhToan` trên `SoID`, hệ thống trả lại đúng **8 dòng khách hàng** như ban đầu mà không sinh bộ giả."
- **Câu hỏi phụ cô có thể hỏi nối tiếp ngay câu A3:** *"Vậy tại sao giữa `TheThanhToan` và `KhachHang` lại là `1 - N`, không phải `N - N`? Và trên ERD tại sao phía `TheThanhToan` lại vẽ nét đôi (tham gia toàn phần)?"*
  - *Trả lời:* Theo nghiệp vụ, mỗi khách hàng hiện tại chỉ lưu **1 thẻ mặc định** (`SoID` có thể `NULL` nếu khách chưa lưu thẻ -> nét đơn phía `KhachHang`), còn một thẻ có thể trả hộ cho nhiều người thân (`1` thẻ - `N` khách). Phía `TheThanhToan` vẽ nét đôi (tham gia toàn phần) vì hệ thống chỉ lưu các thẻ thực sự có ít nhất một khách hàng đang sử dụng, không lưu thẻ rác vô chủ — quy tắc này được hậu kiểm bằng ràng buộc **`RB32`** trong tệp `4_KiemTra_RangBuoc.sql`.

---

### Nhóm B. 8 Câu hỏi xoáy vào Thiết kế ERD & Bảng liên kết (Khi cô bảo quay lại xem bảng)

#### Câu B1: "Tại sao `Tour` lại có tới 2 mối liên kết (`XuatPhatTu` và `DenTai`) nối về cùng một bảng `TinhThanh`? Nếu khách đi tour nội tỉnh như Hải Phòng - Cát Bà thì có bị lỗi không?"
- **Trả lời:**
  > "Thưa cô, mỗi tour cần xác định cả điểm đầu và điểm cuối trên bản đồ miền Bắc nên bảng `Tour` có 2 khóa ngoại riêng biệt là `MaTinhXuatPhat` và `MaTinhDen`, cả hai cùng tham chiếu tới `TinhThanh(MaTinh)`. Thiết kế này hoàn toàn hỗ trợ cả tour liên tỉnh lẫn **tour nội tỉnh**, ví dụ trong dữ liệu mẫu có tour `T05` (*Hải Phòng - Cát Bà 2N1Đ*) với `MaTinhXuatPhat = 'HP'` và `MaTinhDen = 'HP'`. Nhờ tách 2 cột riêng, khi đặt tour ở `F1`, hệ thống chỉ lọc `NhaNghi` theo `MaTinhDen` nên không bị nhầm sang nhà nghỉ ở tỉnh xuất phát."

#### Câu B2: "Tại sao nhóm tách `Tour` và `LichTrinh` thành 2 thực thể/bảng riêng thay vì gộp chung?"
- **Trả lời:**
  > "Thưa cô, `Tour` là sản phẩm mẫu ổn định (tên tour, mô tả, tỉnh đi, tỉnh đến), còn `LichTrinh` là từng đợt khởi hành cụ thể theo ngày (giờ xuất phát, giờ kết thúc, điểm tập trung, giá theo mùa, tổng chỗ, chỗ đã đặt). Ví dụ tour `T01` (Hạ Long) có 2 đợt `LT01` và `LT04`; tour `T07` có `LT08` giá `11,5 triệu` ngày thường và `LT12` giá `12,9 triệu` dịp Tết Dương lịch. Nếu gộp vào một bảng sẽ lặp lại `TenTour`, `MoTa` cho mỗi đợt khởi hành, vi phạm chuẩn hóa và gây dị thường cập nhật."

#### Câu B3: "Trong `LichTrinh` có cột `SoChoDaDat` có thể tính bằng `SUM(SoLuongKhach)` từ `DonHang`. Lưu như vậy có vi phạm `3NF` không?"
- **Trả lời:**
  > "Thưa cô, xét trên phạm vi nội bộ bảng `LichTrinh`, mọi cột kể cả `SoChoDaDat` đều phụ thuộc trực tiếp vào khóa chính `MaLichTrinh` (không có phụ thuộc bộ phận hay bắc cầu bên trong bảng `LichTrinh`), nên bản thân bảng `LichTrinh` vẫn đạt `3NF`. Nhóm cố ý giữ `SoChoDaDat` theo kỹ thuật **dư thừa có kiểm soát (Controlled Redundancy)** vì MySQL không hỗ trợ `CHECK` chứa truy vấn con sang bảng `DonHang`. Có cột `SoChoDaDat` ngay trên `LichTrinh`, MySQL mới cài được ràng buộc cứng `chk_LichTrinh_SoChoDaDat CHECK (SoChoDaDat BETWEEN 0 AND SoChoToiDa)` để chặn đứng việc bán quá chỗ, đồng thời luôn cập nhật đồng bộ trong cùng `Transaction` khi đặt hoặc hủy đơn và kiểm tra chéo lại qua `RB26`."

#### Câu B4: "Tại sao thông tin Hủy đơn (`NgayHuy`, `LyDoHuy`) và Đánh giá (`DiemTour`, `NhanXetTour`, `DiemNhaNghi`, `NhanXetNhaNghi`, `NgayDanhGia`) lại để luôn trong bảng `DonHang`, không tách bảng con? Nhiều cột `NULL` thế có sao không?"
- **Trả lời:**
  > "Thưa cô, mỗi đơn hàng theo nghiệp vụ chỉ bị hủy tối đa **1 lần** và chỉ được đánh giá tối đa **1 lần** (quan hệ `1 : 0..1`). Khi các giá trị này khác `NULL`, chúng đều phụ thuộc hàm trực tiếp và duy nhất vào khóa chính `MaDonHang`, nên **không vi phạm `3NF`**. Nếu tách thành 2 bảng `HuyDon` và `DanhGia` có cùng khóa chính `MaDonHang`, mỗi khi truy vấn chi tiết đơn, phiếu xác nhận hoặc báo cáo doanh thu đều phải `LEFT JOIN` thêm 2 bảng không cần thiết. Để tránh dữ liệu rác trên các cột cho phép `NULL`, nhóm đã khóa chặt bằng 7 ràng buộc `CHECK` ngay trên `DonHang` (như `chk_DonHang_Huy`, `chk_DonHang_DanhGia`, `chk_DonHang_DanhGiaNhaNghi`, `chk_DonHang_NhanXet`)."

#### Câu B5: "Tại sao `TongTien`, `TienPhat`, `TienHoan` không lưu trong bảng `DonHang` mà tính trong View `v_DonHang_ChiTiet`? Lỡ sau này giá tour hoặc giá phòng tăng lên thì các đơn cũ trong View có bị nhảy tiền sai không?"
- **Trả lời:**
  > "Thưa cô, đây là câu hỏi rất thực tế ạ.
  > - Trong phạm vi đồ án hiện tại, `TongTien`, `TienPhat`, `TienHoan` là **thuộc tính dẫn xuất** phụ thuộc vào `GiaCoBan` của `LichTrinh` (vốn cố định theo từng đợt khởi hành) và `GiaPhongMoiDem` của `NhaNghi`. Nhóm không lưu cứng để tránh vi phạm `3NF` (phụ thuộc bắc cầu) và tránh tình trạng sửa `SoPhong` hay `SoLuongKhach` mà quên cập nhật lại `TongTien`, nên đưa toàn bộ công thức vào View `v_DonHang_ChiTiet` để luôn nhất quán theo thời gian thực.
  > - Còn nếu mở rộng lên hệ thống thương mại thực tế khi đối tác nhà nghỉ thay đổi giá phòng theo mùa, nhóm sẽ áp dụng cơ chế **Price Snapshot** (lưu thêm `DonGiaTourTaiThoiDiemDat` và `DonGiaPhongTaiThoiDiemDat` ngay lúc chốt đơn vào `DonHang`) để đóng băng đơn giá lịch sử của các đơn đã đặt."

#### Câu B6: "Một đơn hàng đặt 5 khách đi tour, nhỡ họ muốn ở 2 nhà nghỉ khác nhau hoặc vừa đặt `Homestay` vừa đặt `Nhà nghỉ` thì thiết kế hiện tại xử lý được không?"
- **Trả lời:**
  > "Thưa cô, theo phạm vi quy tắc nghiệp vụ Chương 1 của nhóm, mối liên kết `LuuTru` giữa `NhaNghi` và `DonHang` là `1 - N`, nghĩa là một đơn hàng chỉ chọn tối đa **1 cơ sở lưu trú** (hoặc không chọn nếu tự túc / đi tour 1 ngày), và có thể đặt nhiều phòng (`1 <= SoPhong <= SoLuongKhach`) tại cơ sở đó. Nếu thực tế mở rộng cho phép 1 nhóm khách chia ra ở nhiều nhà nghỉ khác nhau trong cùng một đơn, nhóm chỉ cần chuyển mối liên kết `1 - N` này thành bảng trung gian `ChiTietLuuTru(MaDonHang, MaNhaNghi, SoPhong)` mà không làm thay đổi cấu trúc các bảng còn lại."

#### Câu B7: "Tại sao ERD có 11 thực thể, 12 mối liên kết mà sang Data Diagram lại thành 12 bảng, 13 đường nối? Và tại sao các khóa ngoại lại dùng `ON DELETE RESTRICT`, `CASCADE`, `SET NULL` khác nhau?"
- **Trả lời:**
  > "Thưa cô:
  > - **Về số lượng:** 11 thực thể trên ERD ánh xạ thành 11 bảng, cộng thêm 1 bảng `SDT_KhachHang` sinh ra từ thuộc tính đa trị `SDT` của `KhachHang` nên có **12 bảng**. 12 mối liên kết `1 - N` tạo 12 khóa ngoại, cộng thêm 1 khóa ngoại từ `SDT_KhachHang` trỏ về `KhachHang` nên có **13 đường nối khóa ngoại** trên Data Diagram.
  > - **Về hành vi xóa (`ON DELETE`):**
  >   - Dùng **`CASCADE`** ở 2 bảng phụ thuộc hoàn toàn là `SDT_KhachHang` (theo `KhachHang`) và `ChuyenTrungChuyen` (theo `DonHang`): xóa cha thì chi tiết lệ thuộc xóa theo.
  >   - Dùng **`SET NULL`** ở `ChuyenTrungChuyen.BienSoXe` trỏ tới `Xe`: nếu thanh lý một chiếc xe thì chuyến trung chuyển vẫn giữ lịch sử, chỉ đưa biển số về `NULL` (chưa xếp xe).
  >   - Dùng **`RESTRICT`** ở các khóa ngoại giao dịch chính (`Tour`, `LichTrinh`, `KhachHang`, `NhaNghi`, `TrangThaiDonHang`, `TheThanhToan`) để bảo vệ lịch sử tài chính, không cho phép xóa nhầm tour hay khách đã phát sinh đơn hàng (như mã lỗi `1451` nhóm vừa test ở Workbench)."

#### Câu B8: "Tại sao bảng `TinhThanh` chỉ có 15 tỉnh miền Bắc và Đồng Văn lại nằm ở Tuyên Quang (`TQ`) mà không phải Hà Giang?"
- **Trả lời:**
  > "Thưa cô, nhóm cập nhật danh mục địa giới hành chính theo phương án sáp nhập tỉnh thành năm 2025 (miền Bắc còn 15 tỉnh thành: Hà Nội, Hải Phòng, Quảng Ninh, Cao Bằng, Lạng Sơn, Lai Châu, Điện Biên, Sơn La, Tuyên Quang, Lào Cai, Thái Nguyên, Phú Thọ, Bắc Ninh, Hưng Yên, Ninh Bình). Theo đó Hà Giang hợp nhất vào Tuyên Quang nên điểm đến Đồng Văn thuộc tỉnh `TQ`, còn Yên Bái hợp nhất vào Lào Cai, Hòa Bình/Vĩnh Phúc hợp nhất vào Phú Thọ. Dữ liệu `15` tỉnh trong `TinhThanh` phản ánh đúng phạm vi Chương 1 của đề tài ạ."

---

### Nhóm C. 5 Câu về Chuẩn hóa (`1NF`, `2NF`, `3NF`) & Ràng buộc toàn vẹn

#### Câu C1: "Trong 12 bảng, những bảng nào có khóa chính ghép? Chứng minh bảng đó đạt `2NF` và `3NF`."
- **Trả lời:**
  > "Thưa cô, có **2 bảng** dùng khóa chính ghép:
  > 1. `SDT_KhachHang(MaKH, SoDienThoai)`: Toàn bộ các cột đều nằm trong khóa chính, không có thuộc tính không khóa nào nên hiển nhiên đạt `2NF` và `3NF` (thực tế đạt luôn `BCNF`).
  > 2. `ChuyenTrungChuyen(MaDonHang, LoaiChuyen, DiaChiDon, ThoiGianDon, BienSoXe)`: Một đơn có thể có chuyến đón tại nhà và chuyến về nơi nghỉ với thời gian đón và biển số xe khác nhau (`DH001` đi `29A-11223` đón tại nhà, `14A-13579` về nơi nghỉ). Vì vậy phải biết đủ cả cặp `(MaDonHang, LoaiChuyen)` mới xác định duy nhất được `DiaChiDon`, `ThoiGianDon`, `BienSoXe` — không cột nào phụ thuộc riêng vào `MaDonHang` hay `LoaiChuyen`, nên đạt `2NF`. Giữa các cột không khóa cũng không có cột nào xác định cột nào nên đạt `3NF`."

#### Câu C2: "Bảng `DonViVanTai` có `SoDienThoai` đặt `UNIQUE`, bảng `TrangThaiDonHang` có `TenTrangThai` đặt `UNIQUE`. Như vậy có 2 khóa ứng viên thì có vi phạm `3NF` không?"
- **Trả lời:**
  > "Thưa cô, hoàn toàn **không vi phạm `3NF`** ạ. Điều kiện `3NF` cấm phụ thuộc bắc cầu từ khóa chính qua một thuộc tính **không phải khóa (non-prime attribute)**. Ở `DonViVanTai`, vì `SoDienThoai` là `UNIQUE` nên nó là một **khóa ứng viên (candidate key)**, tức là thuộc tính khóa (`MaDVVT <-> SoDienThoai`), chứ không phải thuộc tính không khóa bắc cầu. Tương tự `TenTrangThai` cũng là khóa ứng viên của `TrangThaiDonHang`."

#### Câu C3: "Phụ thuộc hàm `SoID -> LoaiThe` nhóm suy ra từ 5 dòng dữ liệu mẫu hay từ đâu? Nếu nhìn dữ liệu mẫu thấy không có 2 khách trùng thẻ thì sao?"
- **Trả lời:**
  > "Thưa cô, phụ thuộc hàm **luôn phải xác định dựa trên quy tắc nghiệp vụ (Business Rules)** và bản chất ngữ nghĩa của dữ liệu, không bao giờ chỉ dựa vào dữ liệu mẫu hiện có. Về nghiệp vụ ngân hàng, một số thẻ `SoID` cố định luôn gắn với duy nhất một loại thẻ (`Visa` bắt đầu bằng `4`, `MasterCard` đầu `5`, `ATM` đầu `9704`), và về nghiệp vụ đặt tour, người thân trong gia đình được phép dùng chung thẻ thanh toán. Do đó dù trong dữ liệu mẫu 8 khách hiện tại chưa có 2 dòng nào trùng `SoID`, phụ thuộc hàm `MaKH -> SoID -> LoaiThe` vẫn tồn tại theo quy tắc nghiệp vụ và bắt buộc phải tách `TheThanhToan`."

#### Câu C4: "Vì sao nhóm không viết `Trigger` hoặc `Stored Procedure` trong MySQL để kiểm tra 11 ràng buộc liên bảng `RB22`–`RB32`?"
- **Trả lời:**
  > "Thưa cô, nhóm ưu tiên bám sát trọng tâm của học phần Cơ sở dữ liệu là thiết kế chuẩn hóa `3NF`, khai báo đầy đủ 56 ràng buộc chuẩn (`PK`, `FK`, `UNIQUE`, `CHECK`) ngay trong định nghĩa bảng và xử lý truy vấn SQL + Transaction tường minh. Ngoài ra, trong MySQL việc viết nhiều Trigger dễ làm luồng cập nhật bị ẩn khi debug (ví dụ Trigger trên `DonHang` sửa `LichTrinh` khiến người đọc code khó theo dõi). Do đó nhóm kiểm soát liên bảng bằng bộ **Transaction nguyên tử** tại `services.py` kết hợp **kịch bản đối soát hậu kiểm `4_KiemTra_RangBuoc.sql` (`RB22`–`RB32`)**, và đưa việc bổ sung Trigger tự động đồng bộ vào phần Hướng phát triển ở Chương 9."

#### Câu C5: "Phân biệt 56 ràng buộc trong `1_QuanLyDatTour_v3.sql` với 11 ràng buộc `RB22`–`RB32` trong `4_KiemTra_RangBuoc.sql`."
- **Trả lời:**
  > "Thưa cô, 56 ràng buộc (`12 PK`, `13 FK`, `27 CHECK`, `4 UNIQUE`) là **ràng buộc khai báo mức DDL** — MySQL tự động cưỡng chế tức thời ngay tại thời điểm `INSERT`/`UPDATE`/`DELETE` trên từng bảng (ví dụ lỗi `1062`, `3819`, `1451`, `1452`). Tuy nhiên chuẩn SQL của MySQL không cho phép mệnh đề `CHECK` truy vấn sang bảng khác, nên 11 quy tắc liên bảng `RB22`–`RB32` (như ngày đặt < ngày xuất phát, nơi nghỉ cùng tỉnh điểm đến, `SoChoDaDat` khớp `SUM(SoLuongKhach)`, đánh giá sau `NgayKetThuc`, thẻ trong `TheThanhToan` phải có khách dùng) được tầng ứng dụng khóa trong Transaction và hậu kiểm bằng các câu `SELECT ... UNION ALL` trong tệp 4 — trả về 0 dòng nghĩa là toàn bộ CSDL sạch hoàn toàn."

---

### Nhóm D. 6 Câu về SQL, Transaction & Ứng dụng Web Demo (`Bắc Việt Travel`)

#### Câu D1: "Trong báo cáo nhóm chụp ảnh giao diện Streamlit (`tour_app`), nhưng hôm nay lại demo trên giao diện Web React (`Bắc Việt Travel`). Hai bản này có dùng chung CSDL và câu lệnh SQL không?"
- **Trả lời:**
  > "Thưa cô, **dùng chung 100% một CSDL MySQL `QuanLyDatTour` (12 bảng, 2 view)** và **gọi lại trực tiếp toàn bộ hàm kết nối, Transaction và câu lệnh SQL trong `tour_app/db.py` và `tour_app/services.py`** ạ. Nhóm giữ nguyên toàn bộ thư mục `tour_app/` (Streamlit) kèm bộ test tự động đã chụp trong báo cáo, đồng thời xây dựng thêm lớp FastAPI + React bên ngoài gọi trực tiếp vào `services.py` để thao tác mượt mà hơn, có ngăn trượt xử lý đơn và xuất thẳng file PDF khổ A4 thật."

#### Câu D2: "Khi 2 người cùng lúc bấm đặt 2 chỗ cuối cùng của một lịch trình, hoặc 2 nhân viên cùng lúc bấm hủy 1 đơn hàng, hệ thống xử lý thế nào để không bị đặt âm chỗ hay hoàn chỗ 2 lần?"
- **Trả lời:**
  > "Thưa cô, nhóm xử lý đồng thời ở cả 2 tình huống bằng cơ chế khóa giao dịch của InnoDB trong hàm `ghi()` (`db.py`):
  > 1. **Khi đặt tour (`F1`):** Câu lệnh `INSERT DonHang` và `UPDATE LichTrinh SET SoChoDaDat = SoChoDaDat + SoKhach` nằm trong cùng 1 `Transaction`. Khi người thứ hai cập nhật, tổng `SoChoDaDat` vượt `SoChoToiDa` sẽ kích hoạt lỗi `3819` từ `chk_LichTrinh_SoChoDaDat`, MySQL tự động từ chối và `db.py` gọi `ROLLBACK` hoàn tác cả lệnh `INSERT DonHang` trước đó.
  > 2. **Khi hủy đơn (`F2`):** Câu lệnh đầu tiên trong Transaction là `UPDATE DonHang SET MaTrangThai = 'HUY'... WHERE MaDonHang = %s AND MaTrangThai IN ('DAT', 'THANHTOAN')` kèm kiểm tra **`cur.rowcount == 0` -> ném lỗi `KhongCoDongNao` để `ROLLBACK`**. Khi nhân viên thứ nhất hủy xong, trạng thái đã thành `'HUY'`, nên giao dịch của nhân viên thứ hai cập nhật được 0 dòng và lập tức dừng, tuyệt đối không chạy xuống lệnh hoàn trả `SoChoDaDat` cho `LichTrinh` lần thứ hai."

#### Câu D3: "Giải thích công thức tính tiền phạt hủy tour. Nếu một khách đặt tour lúc 08:00 sáng, đến 18:00 chiều cùng ngày (sau 10 tiếng) xin hủy, nhưng chỉ còn 5 ngày nữa là tour khởi hành thì phạt bao nhiêu phần trăm?"
- **Trả lời:**
  > "Thưa cô, trong View `v_DonHang_ChiTiet` và câu truy vấn xem trước phạt, nhóm dùng cấu trúc `CASE ... WHEN` xét tuần tự từ trên xuống dưới. Nhánh miễn phí `0%` yêu cầu **đồng thời 2 điều kiện (`AND`)**: `TIMESTAMPDIFF(HOUR, NgayDat, NgayHuy) < 24` **VÀ** `DATEDIFF(NgayXuatPhat, NgayHuy) >= 7`. Trong tình huống cô nêu, tuy hủy trong vòng 24 giờ (`10` tiếng) nhưng chỉ còn `5` ngày trước khởi hành (`< 7` ngày) nên không thỏa mãn nhánh `0%`, mà rơi xuống nhánh `DATEDIFF >= 3` -> áp dụng mức phạt **`50%`** tổng giá trị đơn hàng ạ."

#### Câu D4: "Trong màn hình Tra cứu (`/explore` - `S1`), làm sao chỉ dùng 1 câu `SELECT` tĩnh mà lọc được cả 8 điều kiện tùy chọn lúc có lúc trống, lại lấy được cả điểm đánh giá trung bình?"
- **Trả lời:**
  > "Thưa cô, nhóm dùng 2 kỹ thuật trong câu truy vấn `S1.2`:
  > 1. **Bộ lọc tham số động không cộng chuỗi:** Mỗi điều kiện viết dạng `(@ThamSo IS NULL OR cot = @ThamSo)`. Khi người dùng bỏ trống ô nào trên web, Python truyền `None` (`NULL`), làm biểu thức `IS NULL` trả về `TRUE` và tự bỏ qua điều kiện đó; mọi tham số đi qua Placeholder `%(...)s` nên chống SQL Injection 100%.
  > 2. **Tính điểm đánh giá TB mà không làm mất tour mới chưa có đánh giá:** Nhóm gom nhóm phụ (`SELECT l.MaTour, ROUND(AVG(d.DiemTour), 1) AS DiemTB, COUNT(d.DiemTour) AS SoLuot ... GROUP BY l.MaTour`) rồi **`LEFT JOIN`** vào `Tour` theo `MaTour` (thay vì `INNER JOIN`) nên các tour mới chưa từng có đánh giá như `T04, T06, T07, T08, T09` vẫn hiển thị bình thường với trạng thái `Chưa có`."

#### Câu D5: "Trong Báo cáo doanh thu (`R2`), tại sao `GROUP BY t.MaTour, t.TenTour WITH ROLLUP` lại phải viết thêm dòng `HAVING GROUPING(t.TenTour) = 0 OR GROUPING(t.MaTour) = 1`?"
- **Trả lời:**
  > "Thưa cô, khi dùng `GROUP BY MaTour, TenTour WITH ROLLUP` (bắt buộc liệt kê cả `TenTour` để hợp lệ với chế độ `ONLY_FULL_GROUP_BY` mặc định của MySQL 8.0), MySQL sẽ sinh ra **3 cấp dòng**: (1) dòng chi tiết của từng cặp `(MaTour, TenTour)`, (2) một dòng tổng phụ trung gian cho riêng từng `MaTour` (trong đó `TenTour` bị biến thành `NULL` — `GROUPING(TenTour) = 1`, `GROUPING(MaTour) = 0`), và (3) một dòng `TỔNG CỘNG` cuối cùng (`GROUPING(MaTour) = 1`). Nhờ mệnh đề `HAVING GROUPING(t.TenTour) = 0 OR GROUPING(t.MaTour) = 1`, nhóm lọc bỏ sạch các dòng tổng phụ bị lặp trung gian, chỉ giữ lại đúng các dòng tour chi tiết và 1 dòng `TỔNG CỘNG` ở cuối bảng ạ."

#### Câu D6: "Hệ thống làm sao chặn việc khách đánh giá khi tour chưa đi xong, đánh giá 2 lần, hoặc không đặt nhà nghỉ mà lại chấm điểm nhà nghỉ?"
- **Trả lời:**
  > "Thưa cô, cả 3 trường hợp đều được khóa ở 2 lớp (Form/API + ràng buộc `CHECK` trong MySQL):
  > - **Chưa hoàn thành:** Truy vấn lấy đơn chờ đánh giá chỉ lọc `MaTrangThai = 'HOANTHANH'`, và `chk_DonHang_DanhGia` trong MySQL cấm ghi `DiemTour`/`DiemNhaNghi` nếu `MaTrangThai <> 'HOANTHANH'` (đồng thời ở `F2`, chỉ cho chuyển từ `THANHTOAN` sang `HOANTHANH` khi `NgayKetThuc < @HienTai`).
  > - **Đánh giá 2 lần:** Sau lần đầu, `NgayDanhGia` khác `NULL`; giao diện không liệt kê lại đơn đó và câu `UPDATE DonHang` kiểm tra `WHERE ... AND NgayDanhGia IS NULL` kèm `rowcount > 0`.
  > - **Không đặt nhà nghỉ mà chấm điểm nhà nghỉ:** Giao diện tự ẩn khối đánh giá lưu trú khi `MaNhaNghi` rỗng, và MySQL có ràng buộc `chk_DonHang_DanhGiaNhaNghi CHECK (DiemNhaNghi IS NULL OR MaNhaNghi IS NOT NULL)` cùng `chk_DonHang_NhanXet` bắt buộc có nhận xét thì phải có điểm."

---

## Phần 5. Phân công trả lời Vấn đáp, 5 Lỗi hay mất điểm & Checklist tối nay

### 1. Phân công "ai bắt bóng câu nào" khi cô hỏi
| Chủ đề cô hỏi | Người trả lời chính | Người hỗ trợ bổ sung |
| :--- | :--- | :--- |
| Bài toán nghiệp vụ, công thức phạt hủy, quản lý/hủy đơn (`F2`), phiếu xác nhận (`R1`) | **Tuân** | Khánh (SQL `F2.4`, `R1.2`) |
| ERD 11 thực thể, `TrangThaiDonHang`, thực thể yếu `ChuyenTrungChuyen`, form đặt tour (`F1`) | **Đạt** | Thịnh (ràng buộc `RB24`–`RB30`) |
| Ánh xạ 12 bảng, chuẩn hóa `1NF/2NF/3NF`, tách `TheThanhToan`, form đánh giá (`F3`) | **Thịnh** | Đạt (ERD bản đầu vs bản cuối) |
| MySQL `1_QuanLyDatTour_v3.sql`, 56 ràng buộc, `4_KiemTra_RangBuoc.sql`, Tìm kiếm (`S1`), Doanh thu (`R2`), Web React + FastAPI, Transaction & `ROLLBACK` | **Khánh** | Tuân / Thịnh |

### 2. 5 lỗi dễ mất điểm trước cô Nguyễn Quỳnh Chi cần tuyệt đối tránh
1. **Lúng túng khi cô bắt lật lại Slide ERD / Bảng:** Luôn nhớ số trang của Slide ERD và Slide Data Diagram trên Canva để mở ngay trong 2 giây.
2. **Nói nhầm tên cột của bản nháp cũ:** Không nói `SoThuTuChuyen`, `MaXe`, `PhiPhatHuy`, `NgayKhoiHanh`. Luôn nói đúng tên trong DB đang chạy: `LoaiChuyen`, `BienSoXe`, `NgayXuatPhat`, `TienPhat` (trong View).
3. **Đọc nhầm số liệu doanh thu cũ (`79.110.000 đ`) sau khi đã demo Bước 2 & 5:** Phải nhớ rõ trước demo là `79.110.000 đ` (`10` đơn, `26` khách, `4` hủy), sau demo Bước 2 + Bước 5 là **`80.710.000 đ`** (`10` đơn, `27` khách, `5` hủy) — đây chính là điểm cộng chứng minh web chạy live trên DB thật.
4. **Không giải thích được tại sao ERD đã tách `TheThanhToan` mà `3NF` lại nói tách bảng:** Bắt buộc nhớ câu rào trước của Thịnh (*"ERD/Data Diagram ở trên là bản hoàn thiện `v3` sau chuẩn hóa; phần `3NF` trình bày lại quá trình phân tích từ bản thiết kế ban đầu `v1`"*).
5. **Quên reset DB trước giờ bảo vệ:** Nếu trước đó đã chạy thử demo mà quên chạy lại `1_QuanLyDatTour_v3.sql`, lúc lên bảng `DH015` đã tồn tại sẵn, `DH010` đã bị hủy mất, `DH004` biến mất khỏi trang Đánh giá -> gãy toàn bộ kịch bản demo. **Luôn chạy lại `1_QuanLyDatTour_v3.sql` trước khi bước lên thuyết trình.**

### 3. Checklist 10 phút tổng duyệt tối nay trước khi đi ngủ
- [ ] Cả 4 thành viên mở `http://127.0.0.1:8000` sau khi reset `1_QuanLyDatTour_v3.sql`, chạy nháp trọn vẹn 1 vòng 8 bước trong đúng 6 phút và kiểm tra `4_KiemTra_RangBuoc.sql` ra 0 dòng.
- [ ] Mở lại Canva kiểm tra nhanh Slide ERD, Slide Data Diagram, Slide `3NF` xem có từ khóa nào lệch với tài liệu này không.
- [ ] Thử xuất 1 file PDF ở `/confirmations` và 1 file PDF ở `/reports` trên chính laptop mang đi thuyết trình ngày mai để chắc chắn Chrome/Edge headless hoạt động bình thường.
- [ ] Chốt giờ có mặt sớm 15 phút ngày mai để cắm máy chiếu, bật MySQL service, chạy `1_QuanLyDatTour_v3.sql` lần cuối và khởi động `uvicorn`.
