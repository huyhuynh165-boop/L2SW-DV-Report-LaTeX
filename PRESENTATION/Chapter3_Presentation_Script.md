# Kịch Bản Thuyết Trình Chương 3 — Kiến Trúc UVM Testbench L2SW8G

- **Tệp trình chiếu:** `Marvell Presentation Template.pptx` (150 slide = **80 slide trình chiếu** + **70 slide tham khảo cá nhân**)
- **Kịch bản kiểm chứng:** `l2sw_x8ports_test` (8 port SGMII 1 Gbps, bypass chỉnh sửa header)
- **Người trình bày:** Huỳnh Nhựt Huy (2311149) — ĐH Bách Khoa TP.HCM (HCMUT)
- **Nguyên tắc hiển thị:** Kịch bản nói chỉ nằm trong tài liệu này (không chèn vào Speaker Notes của PPTX).

## Tổng Quan Thời Lượng (Pacing Summary)

| Phần | Số slide | Đầy đủ (80 slide) | Rút gọn (bỏ *Lướt nhanh*) | Slide *Lướt nhanh* bỏ qua |
| :--- | :---: | :---: | :---: | :--- |
| Mở đầu | 2 | 50 s (0.8 phút) | 2 slide — 50 s (0.8 phút) | — |
| Phần 1 — 3.1 Project Overview & Switch Core Pipeline | 8 | 320 s (5.3 phút) | 8 slide — 320 s (5.3 phút) | — |
| Phần 2 — 3.2–3.4 Elaboration, Factory & build_phase() | 14 | 464 s (7.7 phút) | 14 slide — 464 s (7.7 phút) | — |
| Phần 3 — 3.5–3.6 connect_phase(), Reset & Configure | 6 | 268 s (4.5 phút) | 6 slide — 268 s (4.5 phút) | — |
| Phần 4 — 3.7.1 Stage 5: TX Stimulus Path (T1–T3) | 20 | 538 s (9.0 phút) | 12 slide — 405 s (6.8 phút) | S070, S072, S076, S078, S080, S082, S086, S092 |
| Phần 5 — 3.7.2–3.7.3 RX Capture, Scoreboard & Reporting | 28 | 896 s (14.9 phút) | 20 slide — 763 s (12.7 phút) | S097, S105, S113, S119, S121, S125, S127, S137 |
| Kết thúc | 2 | 50 s (0.8 phút) | 2 slide — 50 s (0.8 phút) | — |
| **Tổng cộng** | **80** | **2586 s (43.1 phút / 43:06)** | **64 slide — 2320 s (38.7 phút / 38:40)** | **16 slide** |

### Phân Bổ Theo Mức Độ Sâu

| Mức độ | Số slide | Tổng thời lượng | Tỉ trọng |
| :--- | :---: | :---: | :---: |
| `Mở đầu` | 6 | 88 s (1.5 phút) | 3.4% |
| `Overview` | 12 | 359 s (6.0 phút) | 13.9% |
| `Chi tiết trọng tâm` | 18 | 855 s (14.2 phút) | 33.1% |
| `Chi tiết vừa` | 17 | 537 s (8.9 phút) | 20.8% |
| `Chi tiết sâu` | 8 | 396 s (6.6 phút) | 15.3% |
| `Lướt nhanh` | 16 | 266 s (4.4 phút) | 10.3% |
| `Chốt gọn` | 3 | 85 s (1.4 phút) | 3.3% |

> **Lưu ý về 70 slide tham khảo cá nhân (Bullet Cheat-Sheets):**
> Trong tệp PPTX có **70 slide bullet chi tiết** đi kèm ngay sau mỗi slide sơ đồ (không có trong kịch bản thuyết trình dưới đây):
> S006, S008, S010, S012, S014, S016, S019, S021, S023, S025, S027, S029, S031, S033, S035, S037, S039, S041, S043, S046, S048, S050, S052, S054, S057, S059, S061, S063, S065, S067, S069, S071, S073, S075, S077, S079, S081, S083, S085, S087, S089, S091, S093, S096, S098, S100, S102, S104, S106, S108, S110, S112, S114, S116, S118, S120, S122, S124, S126, S128, S130, S132, S134, S136, S138, S140, S142, S144, S146, S148.
> Khuyến nghị: Trong **WPS Office** hoặc **PowerPoint**, chọn 70 slide này → chuột phải → **Hide Slide** để khi bấm F5 trình chiếu chỉ đi liền mạch qua đúng **80 slide trực quan**, đồng thời vẫn giữ sẵn cheat-sheet tra cứu khi trả lời Q&A.
>
> **Chế độ Rút gọn (Fast-track ~38.7 phút):** Có thể bỏ qua **16 slide gắn nhãn `Lướt nhanh`** (S070, S072, S076, S078, S080, S082, S086, S092, S097, S105, S113, S119, S121, S125, S127, S137) khi bị giới hạn thời gian — nội dung cốt lõi và mạch chuyển cảnh vẫn giữ trọn vẹn.

---

## Mở đầu (2 slide — 50 s / 0.8 phút)

### S001 — L2SW8G UVM Testbench Architecture

- **Hình ảnh:** — | **Mức độ:** `Mở đầu` | **Thời lượng:** ~20 s | **Trạng thái PPTX:** Giữ nguyên slide gốc

Em xin kính chào thầy và các bạn. Hôm nay em xin trình bày **Chương 3: Kiến trúc môi trường kiểm chứng UVM** cho vi mạch **Ethernet Switch Layer 2 tám cổng L2SW8G**, phân tích xuyên suốt vòng đời mô phỏng trên kịch bản chuẩn **`l2sw_x8ports_test`**. Để thầy và các bạn dễ theo dõi lộ trình trình bày, em xin chuyển sang slide Agenda.

---

### S002 — Agenda: Từ Lõi Phần Cứng DUT Đến Vòng Đời UVM

- **Hình ảnh:** — | **Mức độ:** `Overview` | **Thời lượng:** ~30 s | **Trạng thái PPTX:** Giữ nguyên slide gốc

Nội dung bài trình bày được chia thành **năm phần nối tiếp từ phần cứng đến vòng đời UVM**. *(Chỉ từ trên xuống dưới theo 5 gạch đầu dòng)* Phần **3.1** giới thiệu tổng quan vi mạch L2SW8G, định dạng khung Ethernet IEEE 802.3 và 4 giai đoạn trong lõi `il2sw_core`. Phần **3.2 đến 3.4** đi qua khởi tạo tĩnh `testtop`, chuỗi override **UVM Factory** và pha `build_phase()`. Phần **3.5 đến 3.6** nói về đấu nối `connect_phase()` và nạp thanh ghi cấu hình DUT. Hai phần cuối **3.7** phân tích chi tiết đường phát **TX stimulus**, thu hồi **RX**, **reference model** và so khớp tại **`end_sb`**. Trước hết, em xin bắt đầu với **Mục 3.1**.

---

## Phần 1 — 3.1 Project Overview & Switch Core Pipeline (8 slide — 320 s / 5.3 phút)

### S003 — 3.1 Project Overview & Switch Core Pipeline

- **Hình ảnh:** — | **Mức độ:** `Mở đầu` | **Thời lượng:** ~15 s | **Trạng thái PPTX:** Giữ nguyên slide gốc

Bước vào **Mục 3.1**, em sẽ lần lượt đi qua tổng quan vi mạch **L2SW8G**, định dạng khung **Ethernet IEEE 802.3** và pipeline 4 giai đoạn bên trong lõi **`il2sw_core`**. Em xin bắt đầu với slide tổng quan chức năng và tính năng của chip.

---

### S004 — Tổng Quan Vi Mạch L2SW8G: Chức Năng & Tính Năng

- **Hình ảnh:** `L2SW8G_CHIP_OVERVIEW.png` | **Mức độ:** `Overview` | **Thời lượng:** ~35 s | **Trạng thái PPTX:** Cập nhật in-place
- **Nội dung 4 bullet trên slide:**
  > - **Layer 2 Switching:** Chuyển tiếp khung Ethernet theo địa chỉ MAC (không định tuyến L3).
  > - **Giao tiếp chip:** 8 cổng SGMII 1 Gbps song công (SerDes), PLLs & CPU bus.
  > - **MAC & Hiệu năng:** MAC learning/aging, Jumbo Frame MTU 9.612 B & per-port rate limiting.
  > - **QoS & Bảo vệ:** Traffic Management (hàng đợi/lập lịch), port-based QoS & Storm Control.

Trước tiên, em xin giới thiệu về **DUT L2SW8G** với trung tâm là khối **Switch core**. Về mặt chức năng, vì hoạt động ở **Layer 2 (Data Link)** của mô hình OSI, nhiệm vụ chính của chip là nhận các khung Ethernet đầu vào và phân tích địa chỉ **MAC** để chuyển tiếp chính xác sang cổng ra mà không cần can thiệp đến định tuyến **Layer 3 (tầng Network)**. *(Chỉ vào sơ đồ khối bên phải)* Nhìn chung, chip gồm bốn khối chính: ở trung tâm là lõi **Switch core** kết nối với **8 cổng SGMII 1 Gbps** thông qua 8 bộ **SerDes**; phía dưới là khối **PLLs** nhận clock tham chiếu để tạo các miền clock cho toàn chip, còn **CPU Interface** cho phép vi xử lý bên ngoài cấu hình vào các thanh ghi qua **CPU bus**.

---

### S005 — IEEE 802.3 Ethernet Frame & 4-Stage il2sw_core Pipeline

- **Hình ảnh:** `SLIDE_ETH_FRAME_AND_4STAGES_HL.png` | **Mức độ:** `Chi tiết trọng tâm` | **Thời lượng:** ~60 s | **Trạng thái PPTX:** Gộp S005 + S007 (high-level)
- **Ghi chú dưới sơ đồ:** *(Không có strip ghi chú — bố cục sơ đồ thuần 2 phần A & B)*

Tiếp theo, em xin trình bày cấu trúc **khung Ethernet chuẩn IEEE 802.3** và cách khung dữ liệu đi qua **4 giai đoạn xử lý bên trong lõi `il2sw_core`**. *(Chỉ vào Phần A ở phía trên)* Trên đường dây vật lý, đầu mỗi khung có **8 byte đồng bộ lớp L1** gồm **Preamble (7 B)** và **SFD (1 B)**, còn cuối khung là khoảng nghỉ **IPG (12 B)**. Phần lõi nằm ở giữa là **khung Ethernet L2** tối thiểu **64 byte**, gồm địa chỉ đích **`MAC_DA`**, địa chỉ nguồn **`MAC_SA`**, **`EtherType`**, vùng **`Payload (+ PAD)`** và **4 byte `FCS / CRC-32`** bảo vệ toàn vẹn dữ liệu từ `MAC_DA` đến hết tải. *(Chỉ xuống Phần B ở phía dưới, đi từ trái sang phải)* Khi đi vào lõi **`il2sw_core`** hoạt động trên **bus TDM 128-bit** (16 byte mỗi nhịp), khung lần lượt qua **4 giai đoạn phần cứng**: thứ nhất, **`u_port` (RxGMAC)** bóc bỏ phần đồng bộ L1 (`Preamble/SFD`, `PCS`), đóng gói khung L2 thành các nhịp TDM 128-bit và đẩy sớm theo cơ chế **cut-through** ngay khi gom đủ **16 byte đầu tiên**. Tiếp theo, luồng dữ liệu tách thành **hai nhánh song song**: khối **`u_plut` (LKUP)** chỉ đọc nhịp header **`B0`** kèm cổng vào `vpidi` để tra bảng EFP và băm khóa `{FID, MAC_DA}` tra bảng **MAC**, xuất ra cổng đích `ovport`, `oefp` và mức ưu tiên `CoS`; đồng thời khối **`u_pbuf` (TM/PBUF)** lưu đệm toàn bộ các nhịp beat trong **Shared RAM**, ánh xạ vào hàng đợi **CoS** và lập lịch xả theo từng cổng ra. Cuối cùng, gói đi qua **`u_pedi`** — ở kịch bản chuyển mạch L2 thuần khối này bypass chỉnh sửa và luôn cắt bỏ **4 byte FCS cũ** — trước khi **`u_port` (TxGMAC)** tính lại **`CRC-32` mới**, gắn lại `Preamble/SFD`, mã hóa `PCS 8b+K` kèm `IPG` và phát ra dây đích. Nắm rõ cấu trúc khung và pipeline 4 chặng này là cơ sở để em trình bày kiến trúc môi trường kiểm chứng UVM ở phần tiếp theo.

---

### S007 — Lõi il2sw_core xử lý khung qua bốn giai đoạn phần cứng

- **Hình ảnh:** `MINI_3_01_IL2SW_CORE_4STAGES.png` | **Mức độ:** `Overview` | **Thời lượng:** ~35 s | **Trạng thái PPTX:** Giữ nguyên slide gốc
- **Ghi chú dưới sơ đồ:**
  > **4 giai đoạn trong il2sw_core:** Thu khung → Tra cứu định tuyến → Lưu đệm & lập lịch → Biên tập & phát ra dây.

Tiếp theo, em xin giới thiệu bức tranh tổng quan về **4 giai đoạn xử lý gói tin bên trong lõi chuyển mạch `il2sw_core`**. *(Chỉ từ trái sang phải trên sơ đồ)* Toàn bộ lõi hoạt động trên nền **bus nội bộ TDM 128-bit** và chia thành bốn chặng chính: đầu tiên, khối **`u_port` (RxGMAC)** thu khung từ dây vật lý và chuyển sớm dữ liệu vào lõi theo cơ chế **cut-through**. Điểm nổi bật về kiến trúc nằm ở bước tiếp theo khi luồng dữ liệu được **tách song song**: khối **`u_plut`** chỉ đọc phần header để tra cứu định tuyến, trong khi khối **`u_pbuf`** đồng thời lưu đệm toàn bộ gói tin và lập lịch xả theo mức ưu tiên, giúp tối ưu độ trễ xử lý. Cuối cùng, khối **`u_pedi` và `TxGMAC`** biên tập gói khi cần, làm mới mã kiểm lỗi `CRC-32` và đóng khung phát ra cổng đích. Sau đây, em sẽ đi chi tiết vào sự biến đổi khung Ethernet ở từng giai đoạn, bắt đầu từ **Giai đoạn 1 — `u_port` (RxGMAC)**.

---

### S009 — Giai đoạn 1: u_port (RxGMAC) chuyển dòng byte sang TDM

- **Hình ảnh:** `MINI_3_01A_STAGE1_UPORT_RX.png` | **Mức độ:** `Chi tiết trọng tâm` | **Thời lượng:** ~45 s | **Trạng thái PPTX:** Giữ nguyên slide gốc
- **Ghi chú dưới sơ đồ:**
  > **Ý chính u_port (RxGMAC):** Bóc phần đồng bộ vật lý L1, đóng gói khung L2 sang bus TDM 128-bit và đẩy sớm theo cut-through.

Đi vào **Giai đoạn 1 — `u_port` (nhánh thu RxGMAC kèm tầng PCS)**, nhiệm vụ chính của khối này là cầu nối đưa khung Ethernet từ đường dây tốc độ 125 MHz vào bên trong bus lõi **TDM 128-bit**. *(Chỉ từ trái sang phải theo 3 khối trên sơ đồ)* Ở ngõ vào bên trái là khung vật lý hoàn chỉnh (ví dụ khung mẫu 65 B L2 kèm phần đồng bộ đầu/cuối và 12 B IPG). Khi đi qua **`u_port`**, khối thực hiện ba việc chính: Thứ nhất, **bóc bỏ toàn bộ phần đồng bộ vật lý L1** gồm `/S/`, `Preamble`, `SFD` ở đầu khung và `/T/R/` ở cuối khung — chỉ giữ lại nguyên vẹn phần khung L2. Thứ hai, **đóng gói dòng byte thành các nhịp beat TDM 128-bit** (tối đa 16 B/beat — với gói 65 B sẽ tạo thành 5 nhịp `B0..B4` kèm cờ đầu/cuối khung `SOP/EOP` và chỉ báo số byte hợp lệ `nob`). Thứ ba — cũng là điểm tối ưu độ trễ — `u_port` áp dụng cơ chế **cut-through**: ngay khi gom đủ **16 byte đầu tiên** (`B0` chứa trọn `MAC_DA`, `MAC_SA`, `EtherType` và 2 byte đầu payload), nhịp `B0` lập tức được đẩy song song sang cả `u_plut` và `u_pbuf` mà không cần đợi nhận hết phần đuôi `FCS`. Tiếp theo, em xin sang **Giai đoạn 2 — `u_plut` (LKUP)** để xem phần header trên nhịp `B0` được dùng tra cứu định tuyến như thế nào.

---

### S011 — Giai đoạn 2: u_plut (LKUP) tra tuyến & gắn metadata

- **Hình ảnh:** `MINI_3_01B_STAGE2_UPLUT_LKUP.png` | **Mức độ:** `Chi tiết trọng tâm` | **Thời lượng:** ~45 s | **Trạng thái PPTX:** Giữ nguyên slide gốc
- **Ghi chú dưới sơ đồ:**
  > **Ý chính u_plut (LKUP):** Chỉ đọc header để tra bảng EFP & MAC (DDR), xuất metadata định tuyến mà không sửa dữ liệu gói.

Tiếp theo ở **Giai đoạn 2 — `u_plut` (LKUP)**, vai trò của khối này là xác định gói tin sẽ đi ra cổng nào và với mức ưu tiên ra sao — hoàn toàn **không chỉnh sửa nội dung dữ liệu của gói**. *(Chỉ vào khối bên trái và đường nét đứt phía trên)* Vì vậy, `u_plut` chỉ nhận duy nhất **nhịp header đầu tiên `B0`** (chứa `MAC_DA`, `MAC_SA`, `VLAN/EtherType`) kèm cổng vào `vpidi`. Toàn bộ các nhịp tải `B1..B4` phía sau đi thẳng sang `u_pbuf` nên dữ liệu gốc được giữ nguyên vẹn. *(Chỉ vào 3 bước trong khối giữa)* Bên trong `u_plut` diễn ra ba bước nối tiếp: Thứ nhất, **EFP Lookup**: dùng `vpidi` tra bảng EFP để lấy điểm kết nối vào `iefp` và miền lọc địa chỉ MAC (`FID`). Thứ hai, **MAC Table Hash**: ghép và băm khóa `{FID, MAC_DA}` để tra bảng MAC trên bộ nhớ **DDR**, tìm ra cổng đích và `oefp`. Thứ ba, **Forwarding Decision**: chốt kết quả định tuyến gồm cổng đích `ovport`, `oefp`, mức ưu tiên `CoS` cùng các cờ chuyển tiếp (`ucast`, `drop`). *(Chỉ sang khối bên phải)* Đầu ra là một **sideband descriptor chứa metadata định tuyến** đi kèm song song với 5 nhịp dữ liệu đang nằm chờ trong `u_pbuf`. Tiếp theo, em xin sang **Giai đoạn 3 — `u_pbuf` (TM/PBUF)** để xem khối này dùng metadata đó để xếp hàng đợi và lập lịch xả gói như thế nào.

---

### S013 — Giai đoạn 3: u_pbuf (TM) lưu đệm và lập lịch hàng đợi

- **Hình ảnh:** `MINI_3_01C_STAGE3_UPBUF_TM.png` | **Mức độ:** `Chi tiết vừa` | **Thời lượng:** ~35 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Ý chính u_pbuf (TM/PBUF):** Giữ nguyên gói trong RAM chia sẻ, xếp hàng đợi theo mức ưu tiên CoS rồi lập lịch xả ra cổng đích.

Ở **Giai đoạn 3 — `u_pbuf` (TM/PBUF)**, khối này đảm nhận đồng thời việc **lưu đệm dữ liệu** và **lập lịch lưu lượng** trước khi đẩy gói ra ngõ đích. *(Chỉ vào hai khối bên trái)* Khối nhận hai luồng song song: phía trên là **5 nhịp dữ liệu TDM** từ `u_port` được ghi nguyên vẹn vào bộ nhớ đệm chia sẻ; phía dưới là **metadata điều khiển** từ `u_plut` gồm `oefp`, mức ưu tiên `CoS` và cờ `drop`. *(Chỉ vào ba khối con ở giữa)* Trong khi `Shared Packet Buffer RAM` giữ an toàn toàn bộ gói tin (không sửa payload hay FCS), nhánh `Egress Port & Queue Mapping` tra nhóm `LAGGRP` để ánh xạ sang cổng đích `vpido` và hàng đợi tương ứng theo `CoS` (trên cấu hình 8 cổng là dải `Q64..Q120`). Sau đó, `Egress Scheduler` phân xử các hàng đợi đang có gói để lập lịch xả ra khi làn ngõ ra sẵn sàng. *(Chỉ sang khối bên phải)* Đầu ra sang `u_pedi` là **nguyên vẹn 5 nhịp TDM** cùng nội dung payload và FCS chưa hề thay đổi. Sau đây, em xin chuyển sang **Giai đoạn 4 — `u_pedi` và `TxGMAC`** để hoàn tất quy trình biến đổi gói.

---

### S015 — Giai đoạn 4: u_pedi cắt FCS và TxGMAC tái tạo CRC-32

- **Hình ảnh:** `MINI_3_01D_STAGE4_UPEDI_TXGMAC.png` | **Mức độ:** `Chi tiết vừa` | **Thời lượng:** ~35 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Ý chính u_pedi & TxGMAC:** Biên tập header khi cần và bỏ FCS cũ; TxGMAC tính lại CRC-32 mới rồi đóng khung phát ra dây.

Khép lại pipeline của `il2sw_core` là **Giai đoạn 4 — `u_pedi` và nhánh phát `TxGMAC`**. *(Chỉ vào khối bên trái và giữa)* Ở ngõ vào bên trái là khung mẫu **5 nhịp TDM (65 B)** vẫn còn mang 4 byte **FCS gốc**. Khối **`u_pedi` (Packet Editor)** hỗ trợ sửa thẻ **VLAN** hoặc **QoS** khi được bật, nhưng trong kịch bản chuyển tiếp thuần của dự án thì phần biên tập này chạy **bypass**. Dù vậy, mặc định `u_pedi` luôn **cắt bỏ 4 byte FCS cũ**, nên khung tin rút xuống còn **4 nhịp (61 B)** kèm cờ báo yêu cầu tái tạo mã kiểm lỗi. *(Chỉ sang khối màu xanh bên phải)* Bước tiếp theo, **`TxGMAC`** tính lại **mã CRC-32 mới** phủ đúng dữ liệu sau biên tập, rồi bổ sung lại phần đồng bộ **L1 (`Preamble/SFD`)**, mã hóa **Clause 36 `8b+K`** và khoảng nghỉ **IPG 12 B** để phát khung hoàn chỉnh ra cổng đích. Như vậy chúng ta đã đi trọn vòng đời phần cứng bên trong DUT; tiếp theo em xin chuyển sang **Mục 3.2 – 3.4** để xem môi trường kiểm chứng **UVM** được dựng lên từng bước như thế nào.

---

## Phần 2 — 3.2–3.4 Elaboration, Factory & build_phase() (14 slide — 464 s / 7.7 phút)

### S017 — 3.2 – Stage 0: Static testtop Elaboration

- **Hình ảnh:** — | **Mức độ:** `Mở đầu` | **Thời lượng:** ~12 s | **Trạng thái PPTX:** Cập nhật tiêu đề & phụ đề tiếng Anh (riêng Stage 0)

Chuyển sang phần **3.2 — Stage 0**, em sẽ trình bày bước khởi tạo phần cứng tĩnh bên trong **`testtop`** tại **Time 0**, cách đăng ký cầu nối **`virtual interface`** và kích hoạt môi trường UVM bằng **`run_test()`**.

---

### S018 — Stage 0: Static testtop Assembly (Time 0)

- **Hình ảnh:** `PIC0.png` | **Mức độ:** `Overview` | **Thời lượng:** ~45 s | **Trạng thái PPTX:** Slide duy nhất cho toàn bộ Stage 0 (gộp ý S018 + S020)

Ở **Stage 0 (Time 0)** — giai đoạn khởi tạo tĩnh trong module đỉnh **`testtop`** — có **3 việc cốt lõi** diễn ra trước khi UVM chạy. *(Chỉ vào hàng dưới cùng và hàng 6 khối xanh đậm)* **Thứ nhất, lắp ghép phần cứng tĩnh:** trình mô phỏng tạo sẵn **DUT `l2sw_top`** và nối dây cố định vào các **`interface`** (bộ tín hiệu theo chức năng), gồm **`eup_if`** (bus CPU nạp thanh ghi), **8 cổng Ethernet `EVIP[0..7].phy_if`** (truyền nhận gói), **`rst_if`** & **3 `clock_if`** (reset và clock 25/50/125 MHz), **`misc_if`** (tín hiệu điều khiển phụ trợ) cùng **`l2sw_debug_log`** (đầu dò thụ động quan sát bus nội bộ). *(Chỉ lên hộp `Virtual IF Registry` ở giữa)* **Thứ hai, đăng ký kép `virtual interface`** (con trỏ phần mềm giúp các khối UVM động điều khiển được dây tín hiệu phần cứng) qua **2 kênh song song**: dùng **`uvm_config_db`** cho các interface hạ tầng (`eup_if`, `rst_if`, `3x clock_if`), và gán thẳng mảng 8 cổng **`phy_vif[0..7]`** cùng **`misc_vif`** vào biến cấp **`package`** để bộ phát/thu Ethernet (**EVIP**) truy cập nhanh. *(Chỉ lên vùng nét đứt bên trái và ô cam góc trên phải)* **Thứ ba, kích hoạt UVM:** lúc này không gian động **`uvm_test_top`** vẫn đang trống — chỉ khi khối **`initial`** gọi **`run_test()`** kèm **`+UVM_TESTNAME`** (tham số chọn tên testcase), toàn bộ cây kiểm chứng UVM mới bắt đầu được dựng ở **Stage 1** tiếp theo.

---

### S020 — Stage 0: Đăng ký kép virtual interface trước run_test()

- **Hình ảnh:** `MINI_3_S0_ELAB_VIF.png` | **Mức độ:** `Overview` | **Thời lượng:** ~25 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Hai kênh đăng ký vif:** Đưa interface hạ tầng qua uvm_config_db và mảng cổng qua biến package trước khi vào UVM.

Hình này tóm tắt **cơ chế đăng ký kép `virtual interface`** giúp các class động UVM truy cập được tín hiệu RTL tĩnh. *(Chỉ từ trái sang phải)* Từ lớp phần cứng tĩnh bên trái, testbench chia làm **hai kênh song song**: **Path 1** dùng **`uvm_config_db::set()`** cho các interface hạ tầng như `eup_if`, `rst_if` và ba `clock_if`; còn **Path 2** gán thẳng mảng 8 cổng **`phy_if`** và cặp **`misc_vif`** vào biến toàn cục tầng **`package`** để **EVIP** truy cập nhanh. *(Chỉ sang khối bên phải)* Hoàn tất bước này, **`run_test()`** đọc **`+UVM_TESTNAME`** và khởi động **Stage 1** ở slide tiếp theo.

---

### S021A — 3.3 – Stage 1: Constructor Chain & UVM Factory

- **Hình ảnh:** — | **Mức độ:** `Mở đầu` | **Thời lượng:** ~12 s | **Trạng thái PPTX:** Slide chuyển mục riêng cho Stage 1 (tiếng Anh)

Tiếp theo ở phần **3.3 — Stage 1**, em sẽ trình bày cách **`run_test()`** kích hoạt **chuỗi constructor 4 tầng** để tạo đối tượng test gốc **`uvm_test_top`** và nạp sẵn các quy tắc ghi đè kiểu vào **UVM Factory** trước pha **`build_phase()`**.

---

### S022 — Stage 1: 4-Level Constructor Chain & UVM Factory Overrides

- **Hình ảnh:** `PIC1.png` | **Mức độ:** `Overview` | **Thời lượng:** ~48 s | **Trạng thái PPTX:** Slide duy nhất cho toàn bộ Stage 1 (gộp ý S022 + S024)

Bước sang **Stage 1**, khi **`run_test()`** đọc tham số **`+UVM_TESTNAME=l2sw_x8ports_test`**, hệ thống tạo đối tượng test gốc **`uvm_test_top`** và chạy **chuỗi constructor `new()` qua 4 tầng kế thừa** từ cha xuống con. *(Chỉ từ trên xuống dưới ở cột bên trái)* **Tầng 1 (`atvn_test` + `l2sw_test`)** đăng ký `"uvm_test_top"` vào gốc `uvm_root`. **Tầng 2 (`l2sw_top_test`)** đăng ký **2 luật `set_type_override()`** (cơ chế ghi đè kiểu của UVM Factory giúp tự động thay class nền chung bằng class chuyên biệt mà không cần sửa code testbench) cho hạ tầng **bus CPU EUP** (`eup_cfg` và bộ lái `eup_mpc8323_driver` đúng chuẩn chip L2SW8G). **Tầng 3 (`l2sw_base_test #(...)`)** là lớp nền tham số hóa, đăng ký tiếp **11 luật override** cho toàn bộ cấu hình của kịch bản `x8ports`: gồm cấu hình tổng **`allcfg`**, mô hình thanh ghi **RGM** kèm **4 khối CSR**, và **3 cấu hình EVIP** (`trf_cfg`, `pkt_cfg`, `glb_cfg` quy định lưu lượng, định dạng gói và 8 cổng Ethernet). **Tầng 4 (`l2sw_x8ports_test`)** thiết lập cờ điều khiển cấp test như giới hạn chờ cấu hình và chế độ đợi thu đủ gói (`wait_rx_done_enable = 1`). *(Chỉ sang bảng xanh ở giữa và ô nét đứt dưới cột trái)* Điểm quan trọng chốt lại Stage 1: toàn bộ **13 luật override** đã nằm sẵn trong **UVM Factory**, trong khi các khối con như **`env`**, **`model`** và **`*_cfg`** vẫn đang là **`null`** (chưa cấp phát bộ nhớ) — đảm bảo khi sang **Stage 2 (`build_phase()`)**, mọi lời gọi `create()` đều nhận đúng phiên bản `x8ports` đã đăng ký.

---

### S024 — Stage 1: 13 luật type override sẵn sàng trước build

- **Hình ảnh:** `MINI_3_S1_FACTORY_CHAIN.png` | **Mức độ:** `Overview` | **Thời lượng:** ~20 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Sẵn sàng cho build_phase():** 13 type override đã nằm trong UVM Factory; env, model và config vẫn là null chờ pha build.

Khép lại **Stage 1**, *(Chỉ ngang qua 4 ô tầng kế thừa và thanh cam phía dưới)* chuỗi constructor 4 tầng đã ghi sẵn **13 luật `type override`** vào **UVM Factory Registry**. Điểm mấu chốt của thiết kế này là *(Chỉ sang hộp xanh dưới cùng bên phải)* toàn bộ **`env`**, **`model`**, **`config`** và **`sequence`** vẫn chưa được cấp phát — đảm bảo mọi lời gọi `create()` sau đó đều nhận đúng kiểu đã override. Ngay bây giờ, em xin bước vào **Stage 2 — `build_phase()`**.

---

### S025A — 3.4 – Stage 2: build_phase() (Canva Slide 10)

- **Hình ảnh:** — | **Mức độ:** `Mở đầu` | **Thời lượng:** ~12 s | **Trạng thái PPTX:** Slide chuyển mục riêng cho Stage 2 (tiếng Anh)

Chuyển sang phần **3.4 — Stage 2 (`build_phase()`)**, em sẽ trình bày cách testbench sinh bộ cấu hình kiểm chứng, dựng mô hình thanh ghi **RGM** và cấp phát toàn bộ cây thành phần UVM theo chiều từ trên xuống (**Top-Down**).

---

### S026 — Stage 2: build_phase() Builds Configs, RGM & l2sw_top_env (Canva Slide 11)

- **Hình ảnh:** `PIC2.png` | **Mức độ:** `Chi tiết trọng tâm` | **Thời lượng:** ~38 s | **Trạng thái PPTX:** Cập nhật tiêu đề tiếng Anh

Đây là bức tranh tổng thể của **Stage 2 — `build_phase()`**, nơi toàn bộ các đối tượng UVM từ trạng thái `null` ở Stage 1 chính thức được cấp phát theo chiều **Top-Down** (từ khối cha `uvm_test_top` xuống các khối con). *(Chỉ theo hàng hộp màu xanh dương ở phía trên)* Trước hết, bài test khởi tạo và **randomize** bộ cấu hình gồm **`evip_*_cfg`** (cấu hình 8 cổng Ethernet), **`allcfg`** (đối tượng cấu hình tổng dùng chung), **`rgm_glb`** (cấu hình mô hình thanh ghi) và **`clock/reset`**, rồi đẩy vào **`uvm_config_db`**. *(Chỉ sang cột đỏ bên trái và khung xanh lá lớn ở giữa)* Tiếp theo, testbench dựng hai nhánh lớn song song: nhánh **RGM `model`** (mô hình phần mềm đại diện cho các thanh ghi bên trong chip) và môi trường **`env : l2sw_top_env`** chứa bốn phân hệ cốt lõi gồm bus CPU **`eup`**, **`scb`** (scoreboard đối chiếu gói), **`evip`** (bộ phát/thu 8 cổng Ethernet) cùng bộ tạo **`clock/reset`**. Lưu ý ở Stage 2 các khối mới chỉ được **cấp phát trong bộ nhớ, chưa đấu nối dây TLM**. Sau đây, em xin phóng to luồng cấu hình ở slide kế tiếp.

---

### S028 — Stage 2: Parallel Config & RGM Flow via uvm_config_db (Canva Slide 12)

- **Hình ảnh:** `MINI_3_0_CFG_DATAPATH.png` | **Mức độ:** `Chi tiết trọng tâm` | **Thời lượng:** ~38 s | **Trạng thái PPTX:** Cập nhật tiêu đề tiếng Anh

Slide này phóng to cách `build_phase()` chuẩn bị dữ liệu cấu hình trước khi dựng môi trường, chạy theo **hai nhánh song song**. *(Chỉ vào hàng trên từ trái sang phải)* Ở nhánh trên, từ các tham số dòng lệnh **`Plusargs`** (như số gói `+NUM_TX_PKTS=2`, chế độ độ dài khung) và **`seed=1`**, testbench lần lượt sinh 4 lớp cấu hình: **`evip_glb_cfg`** (cố định 8 cổng, 8 luồng), **`evip_pkt_cfg`** (định dạng khung MAC_DA/SA, độ dài, FCS), **`evip_trf_cfg`** (tốc độ và phân bổ gói) rồi gom toàn bộ vào **`allcfg`** (đối tượng ngữ cảnh trung tâm). *(Chỉ vào hàng dưới và cột tím bên phải)* Song song ở nhánh dưới, **`rgm_glb`** kích hoạt **`model.build()`** để dựng bản đồ địa chỉ cho **67.828 thanh ghi CSR** của chip (gồm 5 khối hoạt động và 2 khối thụ động). Cuối cùng, tất cả được phát tán qua **`uvm_config_db::set()`** để làm **một nguồn sự thật duy nhất** cho **`evip`**, **`scb`**, **`dut_cfg_seq`** (chuỗi lệnh nạp cấu hình chip) và **`model`**. Tiếp theo, em xin trình bày cây thành phần UVM được dựng từ bộ cấu hình này.

---

### S030 — Stage 2: Chuỗi config 4 bước trên l2sw_x8ports_test

- **Hình ảnh:** `MINI_3_0B_CFG_4STEP_X8PORTS.png` | **Mức độ:** `Chi tiết trọng tâm` | **Thời lượng:** ~50 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Chuỗi config 4 bước:** Bốn lớp nối tiếp chốt cấu hình 8 cổng để evip, RGM và scoreboard cùng dùng chung.

Từ trái sang phải là bốn bước randomize nối tiếp của testcase l2sw_x8ports_test với seed bằng 1. *(Chỉ vào cột xanh lá và xanh dương)* Bước một evip_glb_cfg chốt tám port, tám flow, tám user và bật cả L1/L2. Bước hai evip_pkt_cfg định nghĩa khung Ethernet không VLAN, bật FCS và tăng chiều dài từ 65 lên 66 byte. *(Chỉ vào cột vàng và tím)* Bước ba evip_trf_cfg ánh xạ một-một user sang port, giới hạn hai gói mỗi cổng nên tổng cộng mười sáu gói. Bước bốn allcfg gói ba handle trên và dựng bản đồ chuyển tiếp vòng tám cổng sang cổng ảo tám đến mười lăm. *(Chỉ vào ba thanh phía dưới)* Nhờ tách rõ evip lo bơm gói còn allcfg làm single source of truth cho RGM và scoreboard, mình đổi testcase dễ dàng mà không sửa env hay RTL. Xong tham số, giờ mình dựng cây UVM theo chiều Top-Down trong testtop.

---

### S032 — Stage 2: Top-Down UVM Component Tree Inside testtop (Canva Slide 13)

- **Hình ảnh:** `MINI_3_0C_ENV_BUILD_TREE.png` | **Mức độ:** `Chi tiết trọng tâm` | **Thời lượng:** ~45 s | **Trạng thái PPTX:** Cập nhật tiêu đề tiếng Anh

Đây là **cây thành phần UVM** được dựng theo chiều **Top-Down** bên trong **`testtop`**. *(Chỉ từ đỉnh `uvm_test_top` rẽ sang cột đỏ bên trái)* Từ gốc **`uvm_test_top`**, nhánh trái màu đỏ là **RGM Register Model** gồm **5 khối thanh ghi hoạt động** (`glbl`, `gmac`, `ethmon`, `lkup`, `buff`) ánh xạ 67.828 thanh ghi của chip, còn hai khối không dùng (`edit`, `ethgen`) để chế độ thụ động (**`UVM_PASSIVE`**). *(Quét ngang 4 cột trong khung xanh bên phải)* Nhánh phải là môi trường **`env : l2sw_top_env`** đọc **`allcfg`** để cấp phát **4 phân hệ**: thứ nhất là **Clock & Reset** tạo xung reset và 3 miền clock 25/50/125 MHz; thứ hai là **CPU Bus `eup_agent`** đóng vai trò Control Plane để ghi/đọc thanh ghi cấu hình xuống chip qua bus 16-bit; thứ ba là **Scoreboard `scb`** làm bộ đối chiếu tự động; và thứ tư là **Ethernet VIP `evip`** đóng vai trò Data Plane phát và thu khung trên 8 cổng 1 Gbps. *(Chỉ vào thanh vàng ở đáy)* Kết thúc Stage 2, toàn bộ cây đã có mặt trong bộ nhớ nhưng **các cổng TLM chưa nối dây** và các sequence chạy traffic vẫn đang là `null`. Sau đây, em xin đi chi tiết nhanh hai khối trọng tâm là **Scoreboard** và **Ethernet VIP**.

---

### S034 — Stage 2: Nhánh RGM (model) cấp phát 7 khối CSR

- **Hình ảnh:** `MINI_3_2A_RGM_FUNC.png` | **Mức độ:** `Chi tiết vừa` | **Thời lượng:** ~32 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Chỉ cấp phát ở Stage 2:** model.build() mới cấp phát 7 khối CSR (5 active, 2 passive); chưa nối TLM hay bus EUP.

Đầu tiên là nhánh RGM do model.build() dựng dưới uvm_test_top. *(Chỉ vào khung đỏ giữa)* Theo cờ trong rgm_glb bên trái, default_map cấp phát bảy khối CSR: năm khối active gồm glbl, gmac, ethmon, lkup và buff ánh xạ xuống lõi switch; riêng edit và ethgen giữ UVM_PASSIVE vì bài test chạy bypass chỉnh sửa header. *(Chỉ vào cột phải)* Nhớ rằng ở build_phase(), các khối này mới chỉ được cấp phát — chưa nối TLM, adapter hay bus EUP cho tới Stage 3. Kế tiếp là hạ tầng clock và reset trong env.

---

### S036 — Stage 2: Cấp phát phân hệ clock/reset trong env

- **Hình ảnh:** `MINI_3_2B_CLKRST_FUNC.png` | **Mức độ:** `Chi tiết vừa` | **Thời lượng:** ~30 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Chỉ cấp phát ở Stage 2:** l2sw_env mới cấp phát bộ phát reset và ba miền clock; kết nối xuống DUT chờ sang Stage 3.

Bốn hàng ngang trên sơ đồ là hạ tầng clock và reset trong lớp cha l2sw_env. *(Chỉ vào cột hai Allocated Generators)* Testbench cấp phát bốn bộ phát nền: một rst_gen tạo xung reset mức thấp và ba clock_gen cho ba miền tần số — 125 MHz Ethernet, 50 MHz CPU bridge và bus EUP, cùng 25 MHz hệ thống cho PLL. *(Chỉ vào cột ba Target VIF/IF)* Ở Stage 2, bốn khối này mới dừng ở bước cấp phát, chưa đấu nối vif hay đường xuống DUT cho tới Stage 3 và 4. Tiếp theo là bus CPU eup_agent.

---

### S038 — Stage 2: Cấp phát phân hệ CPU bus eup_agent

- **Hình ảnh:** `MINI_3_2C_EUP_FUNC.png` | **Mức độ:** `Chi tiết vừa` | **Thời lượng:** ~32 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Chỉ cấp phát ở Stage 2:** eup_agent mới cấp phát 4 khối Control Plane; kênh TLM với RGM chưa nối tới connect_phase().

Phân hệ eup_agent ở giữa đảm nhiệm Control Plane giao tiếp với CPU bridge ip1020. *(Chỉ vào bốn khối khung tím)* Bên trong cấp phát bốn khối con: sequencer phân phối giao dịch, eup_mpc8323_driver tách lệnh 32-bit thành hai chu kỳ 16-bit Big-Endian, monitor thụ động và ehost có khóa semaphore. *(Chỉ vào cột trái)* Riêng driver lấy sớm eup_vif ngay ở build_phase() để bắt lỗi sớm, nhưng toàn bộ kênh TLM giữa sequencer, driver và RGM vẫn chưa nối cho tới Stage 3 connect_phase(). Tiếp theo là khối kiểm tra trung tâm scoreboard.

---

### S040 — Stage 2: Scoreboard Allocation (11 Sub-Blocks + 8 QMs) (Canva Slide 14)

- **Hình ảnh:** `MINI_3_2D_SCB_FUNC.png` | **Mức độ:** `Chi tiết vừa` | **Thời lượng:** ~36 s | **Trạng thái PPTX:** Cập nhật tiêu đề & dòng ghi chú tiếng Anh
- **Ghi chú dưới sơ đồ:**
  > **Stage 2 allocation only:** Scoreboard allocates Expected, Actual, and end_sb blocks; TLM FIFOs are wired in Stage 3.

Phóng to phân hệ thứ ba là **Scoreboard `l2sw_scb`**, gồm **11 khối con** và **8 bộ quản lý hàng đợi (`QM`)** chia làm ba vùng rõ rệt. *(Chỉ vào khối xanh dương phía trên — `Expected Path`)* Phía trên là **nhánh Expected gồm 8 khối** đóng vai trò **Reference Model** (mô hình chuẩn bằng phần mềm): nhận bản sao gói đầu vào, tra cứu cấu hình từ **`allcfg`**, mô phỏng chuyển mạch, lập lịch **8 mức ưu tiên CoS** và tính lại **CRC-32** để dự đoán chính xác gói tin đầu ra kỳ vọng. *(Chỉ vào khối xanh lá phía dưới và cột `end_sb` bên phải)* Phía dưới là **nhánh Actual gồm 2 khối** nhận gói thực tế thu được từ ngõ ra DUT; cả hai nhánh hội tụ về khối so sánh cuối **`end_sb`** sử dụng **64 hàng đợi FIFO** (tách theo từng cặp user và cổng ra để tránh tắc nghẽn chéo) nhằm so khớp **từng byte một** và kết luận **PASS** hay **UVM_ERROR**. Lưu ý ở Stage 2 các khối này mới được cấp phát, còn các kênh **TLM FIFO** từ EVIP sẽ được đấu nối ở **Stage 3**. Tiếp theo là phân hệ **Ethernet VIP**.

---

### S042 — Stage 2: 8-Port Ethernet VIP Allocation (L2 & L1) (Canva Slide 15)

- **Hình ảnh:** `MINI_3_2E_EVIP_FUNC.png` | **Mức độ:** `Chi tiết vừa` | **Thời lượng:** ~35 s | **Trạng thái PPTX:** Cập nhật tiêu đề & dòng ghi chú tiếng Anh
- **Ghi chú dưới sơ đồ:**
  > **Stage 2 allocation only:** evip allocates the shared L2 layer and 8 L1 agents; TLM ports and TX taps are wired in Stage 3.

Cuối cùng trong Stage 2 là phân hệ **Ethernet VIP `evip` 8 cổng**, được thiết kế tách bạch làm **hai tầng L2 và L1**. *(Chỉ vào dải xanh tầng L2 phía trên)* Tầng **L2 dùng chung (`l2_env`)** gồm bộ điều phối tốc độ **`m_scheduler`** (cơ chế token bucket 3 bậc để kiểm soát lưu lượng phát) và **8 hàng phát `m_sequencer[0..7]`** (nơi chạy chuỗi sinh gói `test_seq` cho từng cổng). *(Chỉ vào khung tầng L1 phía dưới)* Tầng **L1** gồm **8 agent độc lập `m_agent[0..7]`** chuẩn 1000BASE-X, mỗi cổng có đủ bộ tạo xung **`m_clkgen`**, bộ chuyển gói L2 sang L1 **`l2tol1_seq`**, bộ lái phát gói **`m_driver`** kèm đầu trích **`TX tap`** (chụp bản sao gói phát gửi về Scoreboard) và bộ giám sát thu **`m_monitor`** (thu gói từ ngõ ra DUT kiểm tra CRC-32). Giống như Scoreboard, toàn bộ kết nối **TLM** và **`TX tap`** sẽ được nối ở **Stage 3 (`connect_phase()`)** ngay sau đây.

---

## Phần 3 — 3.5–3.6 connect_phase(), Reset & Configure (6 slide — 268 s / 4.5 phút)

### S044 — 3.5 – Stage 3: connect_phase() (Canva Slide 16)

- **Hình ảnh:** — | **Mức độ:** `Mở đầu` | **Thời lượng:** ~12 s | **Trạng thái PPTX:** Slide chuyển mục riêng cho Stage 3 (tiếng Anh)

Chuyển sang phần **3.5 — Stage 3 (`connect_phase()`)**, em sẽ trình bày cách testbench đấu nối toàn bộ các khối rời rạc ở Stage 2 thành một hệ thống khép kín theo chiều **Bottom-Up** và khóa cứng cấu trúc trước khi mô phỏng bắt đầu chạy.

---

### S045 — Stage 3: Bottom-Up Wiring & Topology Lock (Time 0) (Canva Slide 17)

- **Hình ảnh:** `PIC3.png` | **Mức độ:** `Chi tiết trọng tâm` | **Thời lượng:** ~52 s | **Trạng thái PPTX:** Slide duy nhất cho toàn bộ Stage 3 (gộp ý S045 + S047)

Ở **Stage 3 (`connect_phase()`)**, thời gian mô phỏng vẫn ở `0 ns`, nhưng thứ tự thực thi đảo ngược thành **Bottom-Up** (từ các khối lá nối ngược lên khối cha `uvm_test_top`) để đảm bảo mọi cổng bên trong sẵn sàng trước khi cấp trên nối dây. Toàn bộ kết nối trên sơ đồ chia làm **4 tuyến chính**: *(Chỉ vào cụm đỏ và cam bên trái)* **Thứ nhất, tuyến Control Plane (`RGM` ↔ `eup_agent`):** gắn bản đồ thanh ghi `default_map` của **RGM** vào **`eup_agent`** qua **`reg2eup`** (RAL adapter — bộ chuyển đổi lệnh ghi/đọc thanh ghi sang giao dịch bus CPU) và **`buff_fd`** (User Frontdoor — cầu ghi riêng cho các thanh ghi rộng tới 256-bit của khối đệm `buff`), đồng thời nối `sequencer` với `driver` bên trong `eup_agent`. *(Chỉ vào mũi tên xanh lá bên trong `evip`)* **Thứ hai, nội bộ Ethernet VIP:** nối tầng **L2 (`m_sequencer[0..7]`)** xuống **8 agent L1** để gói tin đi từ tầng sinh khung xuống dây vật lý. *(Chỉ vào hai đường mũi tên tím `TX tap` và `RX tap` nối lên `scb`)* **Thứ ba, đường dữ liệu kiểm chứng về Scoreboard:** **`TX tap`** (đầu trích ngõ phát) gửi bản sao gói đầu vào lên nhánh **Expected** để dự đoán, còn **`RX tap`** (đầu trích ngõ thu) gửi gói thực tế từ DUT lên nhánh **Actual**, cả hai hội tụ về **`end_sb`** để so khớp. *(Chỉ vào hàng nét đứt phía dưới cùng)* **Thứ tư, cầu nối `virtual interface`:** gắn hoàn chỉnh `eup_vif`, `phy_vif` TX/RX, `rst_vif` và `clk_vif` xuống trực tiếp chân phần cứng của **DUT `l2sw_top`**. *(Chỉ vào ô vàng góc trên phải)* Cuối pha, **`end_of_elaboration_phase()`** khóa cứng toàn bộ topology (độ sâu 3) — từ đây testbench sẵn sàng bước sang **Stage 4: Reset & Configure** để bắt đầu chạy thời gian mô phỏng.

---

### S047 — Stage 3: 4 mặt phẳng đấu nối TLM và RGM adapter

- **Hình ảnh:** `MINI_3_S3B_TLM_RGM_WIRING.png` | **Mức độ:** `Chi tiết trọng tâm` | **Thời lượng:** ~50 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Bốn mặt phẳng kết nối:** Khép kín Control RGM–EUP, nội bộ EVIP, nhánh TX/RX về scoreboard và cầu vif tới DUT.

Để dễ nhìn, slide này tách connect_phase() thành bốn mặt phẳng xếp từ trên xuống. *(Chỉ vào dải đỏ thứ nhất)* Mặt phẳng một là Control Plane: gắn adapter reg2eup có auto_predict bật sẵn và buff_fd cho thanh ghi rộng vào default_map, đồng thời nối sequencer với driver của eup_agent. *(Chỉ vào dải xanh lá thứ hai)* Mặt phẳng hai khép kín nội bộ EVIP, nối tám cầu l2tol1_seq chuyển gói L2 xuống sequencer và driver tầng L1. *(Chỉ vào dải xanh dương thứ ba)* Mặt phẳng ba nối tám cặp TLM FIFO tách bạch TX tap vào Expected và RX thực tế vào Actual, cùng hội tụ về end_sb. *(Chỉ vào dải xám thứ tư)* Cuối cùng là cầu nối vif xuống chân dữ liệu, CPU bus và clock/reset của DUT. Tiếp theo, mình xem chiến lược quản lý virtual interface.

---

### S049 — Stage 3: Hai kênh đăng ký và hai pha truy xuất vif

- **Hình ảnh:** `MINI_3_S3_CONNECT_VIF.png` | **Mức độ:** `Chi tiết trọng tâm` | **Thời lượng:** ~50 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Hai kênh, hai cửa sổ vif:** Đăng ký vif kép ở testtop; khối cần kiểm sớm lấy lúc Elaboration, khối nền lấy lúc Runtime.

Vì testbench ghép bốn thư viện VIP độc lập, việc truyền virtual interface được chia thành hai kênh đăng ký và hai cửa sổ truy xuất. *(Chỉ vào cột trái 1. Registration in testtop)* Từ testtop, kênh A dùng uvm_config_db::set() cho eup_if, rst_if và ba nguồn clock; kênh B gán trực tiếp mảng tám phy_vif cùng hai misc_vif vào biến toàn cục package để các khối truy cập gọn nhẹ. *(Chỉ vào khung tím 2A và khung vàng 2B bên phải)* Bên phải, đường nét đứt tách đôi hai thời điểm lấy vif: cửa sổ Elaboration phía trên lấy sớm eup_vif, phy_vif và evip_misc_if để bắt lỗi thiếu kết nối ngay khi dựng; còn cửa sổ Runtime phía dưới lấy trễ clock_vif trong run_phase(), reset_vif trong reset_phase() và l2sw_misc_if ở pre_configure_phase(). Xong cổng khóa này, mô phỏng bước sang Stage 4.

---

### S050A — 3.6 – Stage 4: Reset & Configure (Canva Slide 18)

- **Hình ảnh:** — | **Mức độ:** `Mở đầu` | **Thời lượng:** ~12 s | **Trạng thái PPTX:** Slide chuyển mục riêng cho Stage 4 (tiếng Anh)

Chuyển sang phần **3.6 — Stage 4 (Reset & Configure)**, em sẽ trình bày quá trình khởi động clock/reset, đồng bộ 8 cổng qua **PCS bypass** và nạp hơn **1.000 thanh ghi cấu hình** để đưa DUT vào trạng thái sẵn sàng nhận gói tin.

---

### S051 — Stage 4: Reset, PCS Bypass Link Sync & DUT Configuration (Canva Slide 19)

- **Hình ảnh:** `PIC4.png` | **Mức độ:** `Chi tiết trọng tâm` | **Thời lượng:** ~55 s | **Trạng thái PPTX:** Slide duy nhất cho toàn bộ Stage 4 (gộp ý S051 + S053)

Bước sang **Stage 4**, thời gian mô phỏng bắt đầu chạy để đưa DUT vào trạng thái sẵn sàng hoạt động, diễn ra theo **3 bước nối tiếp từ phải sang trái** ở dải trên cùng. Trong lúc đó, các tiến trình nền như **3 bộ tạo clock (`25/50/125 MHz`)** chạy song song, còn cờ **`TOKEN_STOP = 1`** (ô cam ở giữa) tạm khóa không cho phát gói tin trong lúc chip đang cấu hình. *(Chỉ vào `Step 1: reset_phase` góc trên phải rồi xuống `PCS_SYNC`)* **Bước 1 (`reset_phase`):** kéo rồi nhả reset **`RST_N`**, đồng thời **`l2sw_top_if_conn`** dùng lệnh **`force`** bật **PCS bypass** (nối thẳng bus song song 8b+K vào 8 cổng `pcs00..07` để bỏ qua tầng SerDes nối tiếp chạy mô phỏng rất chậm); nhờ đó cả 8 cổng nhanh chóng đồng bộ đường truyền và đạt **`PCS_SYNC`**. *(Chỉ vào `Step 2: pre_configure` màu tím)* **Bước 2 (`pre_configure`):** chờ tín hiệu reset nội bộ **`ip1020.mpcrst_`** (tín hiệu báo cầu nối CPU `ip1020` đã sẵn sàng nhận lệnh) ổn định để tránh mất dữ liệu khi ghi sớm. *(Chỉ sang `Step 3: dut_cfg_seq` và cột đỏ/cam bên trái)* **Bước 3 (`dut_cfg_seq`):** sau khi khóa mô hình thanh ghi **`RGM`**, chuỗi cấu hình chạy **19 bước nạp 1.057 thanh ghi CSR** qua **3 đường phối hợp**: **Path A (`reg2eup`)** ghi thanh ghi chuẩn ≤ 32-bit xuống bus CPU `eup_if`; **Path B (`User Frontdoors` + `ehost`)** chuyên xử lý các thanh ghi siêu rộng (trên 32-bit, tối đa 256-bit) của khối đệm **`buff`** bằng cách tự động chia nhỏ thành nhiều lệnh ghi 32-bit liên tiếp rồi đẩy thẳng xuống bus CPU qua **`ehost`**; và **Path C (`allcfg`)** đồng bộ sẵn bảng định tuyến sang cho **Scoreboard** (đang ở trạng thái chờ `Idle`). Hoàn tất Stage 4, em xin chuyển sang **Stage 5 — Luồng phát gói tin TX (`T1–T3`)**.

---

### S053 — Stage 4: Hai tuyến song song và 3 đường nạp dut_cfg_seq

- **Hình ảnh:** `MINI_3_S4_RESET_CFG.png` | **Mức độ:** `Chi tiết trọng tâm` | **Thời lượng:** ~55 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Hai tuyến & ba đường CSR:** run_phase() đồng bộ link song song chuỗi pha; dut_cfg_seq nạp CSR qua ba đường phối hợp.

Lưu đồ này làm rõ một điểm hay bị hiểu nhầm trong UVM: *(Chỉ vào dải xanh trên cùng)* các tiến trình nền run_phase() — gồm clock, ehost, driver và scheduler — không giữ objection và chạy song song ngay từ đầu với chuỗi pha tuần tự phía dưới. Nhờ PCS bypass nối thẳng tám cổng, ngay đầu configure_phase() cả tám cổng đã bắt tay ký tự rỗi và đạt PCS_SYNC OK ở hộp xanh bên phải. *(Chỉ vào ba cột phía dưới, nhấn vào cột 3)* Ở tuyến tuần tự, sau reset_phase() và pre_configure_phase() có timeout bảo vệ khoảng 100 micro-giây, riêng dut_cfg_seq chiếm hơn 97% tổng thời gian mô phỏng để nạp hơn một nghìn thao tác CSR qua ba đường phối hợp. Đường A đi qua adapter RAL reg2eup cho thanh ghi 32 bit trở xuống. Đường B dùng User Frontdoor buff_fd chia lát các thanh ghi rộng của buff rồi gọi thẳng ehost. Còn Đường C không xuống bus CPU mà tính sẵn bảng băm trên allcfg và xuất shared database cho scoreboard. Cấu hình xong, mình chuyển sang nhánh phát TX của Stage 5.

---

## Phần 4 — 3.7.1 Stage 5: TX Stimulus Path (T1–T3) (20 slide — 538 s / 9.0 phút)

### S055 — 3.7 – Stage 5: main_phase() (Canva Slide 20)

- **Hình ảnh:** — | **Mức độ:** `Mở đầu` | **Thời lượng:** ~12 s | **Trạng thái PPTX:** Cập nhật tiêu đề & phụ đề tiếng Anh (bao trùm toàn bộ Stage 5)

Chuyển sang phần **3.7 — Stage 5 (`main_phase()`)**, em sẽ trình bày bức tranh tổng thể của quá trình phát lưu lượng 8 cổng, thu hồi gói từ DUT, đối chiếu song song tại **Scoreboard** và tổng kết ở **`report_phase()`**.

---

### S056 — Stage 5: Closed-Loop Traffic Execution & Checking (Canva Slide 21)

- **Hình ảnh:** `PIC5.png` | **Mức độ:** `Overview` | **Thời lượng:** ~42 s | **Trạng thái PPTX:** Cập nhật tiêu đề tiếng Anh (bố cục sơ đồ thuần)

Đây là bức tranh tổng thể của **Stage 5 (`main_phase` → `report_phase`)**, nơi toàn bộ vòng kiểm chứng tự động vận hành khép kín. Lúc này nhánh cấu hình thanh ghi (**`RGM`** và **`eup_agent`** làm mờ bên trái) đã xong nhiệm vụ và chuyển sang nghỉ (**`Idle`**), nhường sân khấu cho **Data Plane**. *(Chỉ vào thanh đỉnh trên cùng từ trái sang phải)* Ở cấp điều phối, testbench hạ cờ **`TOKEN_STOP = 0`** (mở khóa bộ lập lịch **`m_scheduler`** để bắt đầu phát gói), chạy song song **8 chuỗi `test_seq[0..7]`** bơm tổng cộng **16 gói tin** theo vòng 8 cổng, sau đó đợi đồng bộ bằng **`wait_test_done()`** (đảm bảo toàn bộ gói đã đi hết qua chip và đối chiếu xong) rồi tổng kết ở **`report_phase()`**. *(Chỉ vào khối `evip`, mũi tên xuống DUT và hai mũi tên tím/đỏ đi lên `scb`)* Trọng tâm là **vòng kiểm chứng hai nhánh song song**: từ **`m_driver`**, **16 gói TX** vừa đi xuống phần cứng **DUT `l2sw_top`** qua `l2sw_top_if_conn`, vừa trích bản sao qua **`Ref tap`** (mũi tên tím) lên **nhánh Expected màu xanh** của Scoreboard để dự đoán đầu ra chuẩn; còn gói thực tế đi ra khỏi DUT được **`m_monitor`** thu lại qua **`RX tap`** (mũi tên đỏ) đẩy vào **nhánh Actual màu đỏ**. Cả hai hội tụ tại **`end_sb`** — so khớp đạt **16/16 gói trùng khớp (`0 Errors – PASSED`)**. Sau đây, em xin đi chi tiết vào **luồng phát gói TX (`T1–T3`)**.

---

### S058 — Stage 5 TX: Biến đổi gói từ test_seq đến DUT/TX tap

- **Hình ảnh:** `MINI_3_6A_TX_DATAFLOW.png` | **Mức độ:** `Overview` | **Thời lượng:** ~28 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Tổng quan luồng TX:** Gói đi từ L2 (test_seq) qua L1 (l2tol1_seq) đến m_driver, rồi rẽ hai nhánh vào DUT và TX tap.

Sơ đồ này tóm tắt hành trình một gói trên **luồng phát TX** qua **T1, T2, T3**. *(Chỉ từ trái sang phải hàng trên)* Ở **T1**, `test_seq[0..7]` tạo khung L2 (mẫu `65/66 B`). Sang **T2**, `l2tol1_seq[0..7]` gắn `Preamble/SFD` và `IPG 12 B`. Đến **T3**, `m_driver` (`125 MHz`) đổi thành luồng `8b+K`. *(Chỉ cột rẽ hai nhánh bên phải)* Ngõ ra rẽ đôi độc lập: nhánh dưới vào **RxGMAC** của DUT, nhánh trên trích **TX tap** sang `scoreboard`. *(Chỉ dải byte ở đáy)* Dải dưới cho thấy khung nở dần từ L2 đến `8b+K`. Tiếp theo là bước **T1(a): kiểm tra credit**.

---

### S060 — T1(a): Kiểm tra credit 3 bậc token bucket ở m_scheduler

- **Hình ảnh:** `MINI_3_7_T1A_CREDIT.png` | **Mức độ:** `Chi tiết sâu` | **Thời lượng:** ~45 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Cơ chế 3 bậc credit:** m_scheduler nạp token theo chu kỳ và chỉ cấp quyền phát khi cả 3 bậc User, Flow, Port đều đạt ngưỡng.

Đây là một trong những điểm thiết kế trọng tâm ở tầng phát L2: cơ chế **điều tiết lưu lượng bằng 3 bậc token bucket độc lập** trong `m_scheduler`. *(Chỉ vào khối phát xung bên trái)* Theo xung định kỳ `TOKEN_UD_PULSE` mỗi `800 ns` — tương đương 100 chu kỳ của clock `125 MHz` — hệ thống tự động nạp thêm `+80 B` cho bậc **User** và **Flow**, và `+100 B` cho bậc **Port**. *(Chỉ vào ba thùng token ở giữa)* Ba bậc này tách biệt rõ trần dung lượng để mô phỏng sát bộ định hình lưu lượng thực tế: **User** giữ tối đa `30k B` (800 Mbps), **Flow** tối đa `40k B` (800 Mbps), và **Port** tối đa `50k B` (1 Gbps), nhưng cả ba đều dùng chung **ngưỡng tối thiểu `20k B`**. *(Chỉ sang khối quyết định bên phải)* Trước khi sinh bất kỳ gói nào, `test_seq[i]` gọi hàm `srch_traffic_sched_port()` để kiểm tra điều kiện **AND đồng thời trên cả ba bậc**: chỉ khi cả ba đều đạt từ `20k B` trở lên thì mới được cấp quyền `Grant (p, f, u)`. Nếu bất kỳ bậc nào thiếu token, sequence sẽ tạm dừng thụ động chờ sự kiện `E_CREDIT_INCREASED` thay vì polling tốn tài nguyên CPU. Có quyền phát rồi, tiếp theo ở **T1(b)** `test_seq[i]` bắt đầu dựng **header L2 và tính kích thước payload**.

---

### S062 — T1(b): Khởi tạo header L2 và tính kích thước payload

- **Hình ảnh:** `MINI_3_7_T1B_HDR_SIZE.png` | **Mức độ:** `Chi tiết vừa` | **Thời lượng:** ~30 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Dựng header & LEN_INC:** make_packet() điền header cố định không VLAN và cộng trước +1 theo LEN_INC để cấp phát vùng payload.

Ở **T1(b)**, `make_packet()` dựng khung sườn L2 từ `evip_pkt_cfg`. *(Chỉ hàng trên từ trái sang phải)* Header gán `MAC_DA`, `MAC_SA`, `EtherType = 0x0600`; do tắt VLAN (`STAG/CTAG OFF`), phần cố định cả `FCS` là `18 B`. *(Chỉ khối cam `LEN_INC Adder`)* Điểm dễ nhầm là **`LEN_INC` cộng trước `+1`** từ `prev_data_len = 64`, nên hai gói đầu dài **`65 B` và `66 B`**. *(Chỉ mảng đáy)* Trừ `18 B`, `l2_data_unit` nhận `47 B` và `48 B`, chừa ô `FCS 4 B` chờ bước sau. Tiếp theo ở **T1(c)** là điểm trọng tâm: **nhúng `l2_pkt_id` và payload liên tục**.

---

### S064 — T1(c): Nhúng l2_pkt_id và điền payload tăng liên tục

- **Hình ảnh:** `MINI_3_7_T1C_ID_PAYLOAD.png` | **Mức độ:** `Chi tiết sâu` | **Thời lượng:** ~45 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Định danh & tải liên tục:** 2 B đầu payload gắn l2_pkt_id tăng từng gói; phần dữ liệu còn lại tăng 8-bit liên tục không reset.

Bước **T1(c)** là chìa khóa giúp testbench phát hiện chính xác lỗi **rơi gói, đảo thứ tự hay sai lệch từng byte** trong DUT. *(Chỉ vào 2 byte màu hồng đầu `l2_data_unit` ở hàng trên `PKT[0]`)* Khi bật `l2_pkt_id_en`, hàm `fill_stream_signature()` ghi **mã định danh `l2_pkt_id` dài 2 byte** theo chuẩn Big-Endian ngay đầu mảng tải. Với `seed = 1`, `PKT[0]` mang giá trị `0x69cc`, và *(chỉ mũi tên đỏ dọc `+1` xuống `PKT[1]`)* sang `PKT[1]` bộ đếm tự tăng thành `0x69cd`. Nhờ vậy chỉ cần nhìn hai byte này trên waveform hoặc log scoreboard là biết ngay thứ tự gốc của gói tin. *(Chỉ sang vùng màu vàng `PLD_INC` nối giữa hai hàng)* Điểm đặc biệt thứ hai nằm ở phần tải `VIP_PAYLOAD_TYPE_INC`: đối tượng `stream` **duy trì trạng thái bộ đếm tăng 8-bit liên tục xuyên suốt giữa các gói, hoàn toàn không reset**. Trên `PKT[0]`, payload chạy từ `0x33` đến `0x5f`; sang `PKT[1]`, byte đầu tiếp nối thẳng từ `0x60` đến `0x8d`. Nếu DUT lỡ lặp byte, mất byte hay tráo vị trí gói, chuỗi liên tục này sẽ bị đứt gãy ngay lập tức. Xong phần nội dung, tiếp theo ở **T1(d)** testbench sẽ **làm phẳng mảng byte và gắn mã kiểm lỗi `FCS`**.

---

### S066 — T1(d): Ghép mảng byte bằng pack() và tính FCS CRC-32

- **Hình ảnh:** `MINI_3_7_T1D_PACK_CRC.png` | **Mức độ:** `Chi tiết vừa` | **Thời lượng:** ~30 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Đóng gói & tính CRC-32:** pack() làm phẳng khung L2 trước khi fcs_calc() tính CRC-32 IEEE 802.3 và nối đuôi 4 B FCS.

Ở bước **T1(d)**, gói tin được chuyển từ cấu trúc hướng đối tượng thành mảng byte tuyến tính để sẵn sàng phát lên bus. *(Chỉ vào dải ô trên cùng)* Hàm `pack()` ghép nối tuần tự từ `MAC_DA`, `MAC_SA`, `EtherType`, `l2_pkt_id` đến hết payload — tạo mảng `61 B` cho `PKT[0]` và `62 B` cho `PKT[1]`. *(Chỉ vào khối tím `fcs_calc()` ở giữa)* Kế tiếp, `fcs_calc()` chạy thuật toán **CRC-32 chuẩn IEEE 802.3** với đa thức `0x04C11DB7` phủ toàn bộ mảng này, rồi *(chỉ mũi tên nối xuống ô `FCS` bên phải)* gắn 4 byte `FCS` vào đuôi gói — cho ra `37 02 3a d8` trên `PKT[0]` và `61 68 cf 40` trên `PKT[1]`. Như vậy ta có khung Ethernet L2 hoàn chỉnh `65 B` và `66 B`. Tiếp theo ở **T1(e)**, testbench **trừ token và đồng bộ bắt tay xuống tầng L1**.

---

### S068 — T1(e): Trừ token L2 và bắt tay đồng bộ sang tầng L1

- **Hình ảnh:** `MINI_3_7_T1E_DEDUCT_HANDSHAKE.png` | **Mức độ:** `Chi tiết vừa` | **Thời lượng:** ~32 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Trừ token & khóa đồng bộ:** trf_db_update() trừ đúng số byte L2 ở 3 bậc; wait_for_item_done() chờ phát xong mới tạo gói sau.

Bước cuối của giai đoạn T1 xử lý kế toán băng thông và đồng bộ nhịp phát. *(Chỉ vào khung bên trái)* Hàm `trf_db_update()` trừ credit trên cả ba bậc **User, Flow, Port**, nhưng lưu ý một nguyên tắc quan trọng: chỉ trừ **đúng kích thước khung L2** (`-65 B` rồi `-66 B`), không tính `Preamble`, `SFD` hay `IPG` của tầng vật lý — đồng thời giảm bộ đếm `user_trans_cnt` từ `2 → 1 → 0`. *(Chỉ sang sơ đồ bắt tay bên phải)* Tiếp theo, `send_request()` đẩy `PKT[0]` xuống `m_sequencer[i]`, rồi `test_seq[i]` dừng tại **`wait_for_item_done()`**. Nhờ khóa đồng bộ này, mỗi port chỉ bắt đầu tạo `PKT[1]` sau khi `PKT[0]` đã được phát xong hoàn toàn trên dây vật lý, tránh tràn hàng đợi. Tiếp theo là slide tổng hợp nhanh giai đoạn T1.

---

### S070 — Tổng hợp T1: Hình thành 16 khung L2 trên 8 cổng TX

- **Hình ảnh:** `MINI_3_6C_T1_PKT_FORMATION.png` | **Mức độ:** `Lướt nhanh` | **Thời lượng:** ~18 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Tổng kết giai đoạn T1:** Mỗi port xuất 2 gói L2 liền mạch tải; toàn bộ 8 port chuyển 16 khung sang giai đoạn T2.

Slide tổng hợp T1 này em xin lướt nhanh để chốt kết quả: *(chỉ từ trên xuống ba dải hình)* cả 5 bước vừa rồi ghép lại thành hai khung chuẩn trên mỗi port là `PKT[0]` (`65 B`) và `PKT[1]` (`66 B`) với `l2_pkt_id` tăng `+1` và payload liên tục. Nhân cho cả 8 port, T1 xuất ra **16 gói L2 tương đương `1.048 B`** sẵn sàng đi sang **Giai đoạn T2 — chuyển tầng L2 sang L1**, bắt đầu với bước kéo gói ở **T2(a)**.

---

### S072 — T2(a): l2tol1_seq[i] kéo khung L2 qua cổng TLM

- **Hình ảnh:** `MINI_3_7_T2A_PULL_L2.png` | **Mức độ:** `Lướt nhanh` | **Thời lượng:** ~15 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Cầu nối kéo gói L2→L1:** Mỗi port chạy thường trú l2tol1_seq[i] để liên tục kéo khung L2 qua cổng TLM sang tầng L1.

Sang **T2**, em đi nhanh các bước cơ học. *(Chỉ từ trái sang phải)* Ở **T2(a)**, `l2tol1_seq[i]` chạy thường trú trong vòng lặp `forever`, gọi `get_next_item()` qua `l2_seq_item_port` để kéo từng gói L2 xuống. Kế tiếp ở **T2(b)** là bước **bọc giao dịch L1**.

---

### S074 — T2(b): Bọc giao dịch L1 và gắn 8 B Preamble/SFD

- **Hình ảnh:** `MINI_3_7_T2B_L1_WRAP.png` | **Mức độ:** `Chi tiết vừa` | **Thời lượng:** ~28 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Thêm phần đồng bộ L1:** l2tol1_seq[i] tạo vỏ bọc eth_vip_l1_transfer và gắn thêm 7 B Preamble cùng 1 B SFD trước khung L2.

Ở bước **T2(b)**, khung Ethernet bắt đầu mang hình hài vật lý theo đúng chuẩn IEEE 802.3. *(Chỉ vào hộp tím phía trên)* Với mỗi gói L2 nhận về, `l2tol1_seq[i]` cấp phát một đối tượng `eth_vip_l1_transfer`. Do cấu hình `PHY_GX_KI` đặt `PREAMBLE_DISABLE = 0`, phần đồng bộ đầu khung được giữ nguyên. *(Chỉ xuống dải byte màu xanh lá và hồng phía trước khung L2)* Testbench chèn thêm **`7 B Preamble (0x55)`** và **`1 B SFD (0xD5)`** — tổng cộng `8 B` vào trước `MAC_DA`. Phần này không tham gia tính `CRC-32` nên chiều dài khung hoạt động tăng từ `65 B` lên **`73 B`** (và `66 B` lên `74 B` ở gói thứ hai). Tiếp theo ở **T2(c)** là bước **kiểm tra tự đệm tối thiểu 64 B**.

---

### S076 — T2(c): Kiểm tra tự đệm tối thiểu 64 B (auto-pad)

- **Hình ảnh:** `MINI_3_7_T2C_AUTOPAD.png` | **Mức độ:** `Lướt nhanh` | **Thời lượng:** ~16 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Kiểm tra tự đệm 64 B:** Tự chèn PAD và tính lại CRC-32 nếu khung ngắn dưới 64 B; gói mẫu ≥ 65 B nên đi thẳng qua.

Bước **T2(c)** em xin lướt nhanh vì là nhánh bảo vệ chuẩn IEEE 802.3. *(Chỉ vào nhánh cam trên và nhánh xanh dưới)* Trong `conv_upper2lower_trans()`, nếu khung L2 nhỏ hơn `64 B` thì hệ thống tự chèn `PAD (0x00)` và tính lại `CRC-32`. Ở testcase này cả `PKT[0]` (`65 B`) lẫn `PKT[1]` (`66 B`) đều vượt ngưỡng nên đi thẳng theo nhánh dưới với `PAD_EN = 0`. Tiếp theo là bước **chép dữ liệu, giữ metadata và gán IPG**.

---

### S078 — T2(d): Chép dữ liệu L2, giữ metadata và gán IPG 12 B

- **Hình ảnh:** `MINI_3_7_T2D_COPY_META_IPG.png` | **Mức độ:** `Lướt nhanh` | **Thời lượng:** ~16 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Giữ metadata & gán IPG:** Chép nguyên vẹn khung L2 kèm sideband metadata nguồn gốc và đặt khoảng nghỉ liên khung IPG 12 B.

Tương tự ở **T2(d)**, testbench hoàn thiện gói L1 bằng hai thao tác gọn: *(chỉ khối xanh giữa và hộp tím phía dưới)* chép nguyên vẹn khung L2 sang `l2_data[]` kèm trọn bộ **sideband metadata** (`port_id`, `flow_id`, `user_id`, cờ `PAD`, loại lỗi) để phục vụ `scoreboard` phía sau; đồng thời *(chỉ hộp nét đứt vàng bên phải)* ấn định khoảng nghỉ **`IPG = 12 B`** giữa hai khung liên tiếp. Sau đó em sang **T2(e)** xem cơ chế đẩy xuống driver.

---

### S080 — T2(e): Đẩy L1 xuống driver và trả item_done() 2 tầng

- **Hình ảnh:** `MINI_3_7_T2E_PUSH_ACK.png` | **Mức độ:** `Lướt nhanh` | **Thời lượng:** ~16 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Bắt tay ACK hai tầng:** Đẩy giao dịch L1 xuống m_driver và giữ chặn tới khi xong dây; ACK trả ngược mở khóa gói kế tiếp.

Bước **T2(e)** khép lại vòng bắt tay đồng bộ giữa hai tầng. *(Chỉ vào mũi tên ngang sang phải rồi vòng ngược sang trái)* `l2tol1_seq[i]` đẩy giao dịch L1 xuống `m_driver.m_gmii` rồi đứng chờ cho đến khi phát xong byte cuối cùng. Lúc đó, tín hiệu **`item_done()` dội ngược hai tầng** từ driver qua `l2tol1_seq[i]` về `test_seq[i]` để mở khóa sinh `PKT[1]`. Tiếp theo là slide tổng kết nhanh giai đoạn T2.

---

### S082 — Tổng hợp T2: Chuyển đổi khung L2 sang giao dịch L1

- **Hình ảnh:** `MINI_3_6D_T2_L2_TO_L1.png` | **Mức độ:** `Lướt nhanh` | **Thời lượng:** ~18 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Tổng kết giai đoạn T2:** Khung PKT[0]/PKT[1] mở rộng thêm 8 B Preamble/SFD và 12 B IPG, bảo toàn metadata sang giai đoạn T3.

Chốt nhanh **Giai đoạn T2**: *(chỉ dải giữa và dải dưới)* `PKT[0]` mở rộng từ `65 B` lên **`73 B + 12 B IPG`**, còn `PKT[1]` từ `66 B` lên **`74 B + 12 B IPG`** — giữ nguyên nội dung L2, `FCS` và metadata. Từ đây giao dịch bước vào **Giai đoạn T3**: tuần tự hóa thành tín hiệu phần cứng bên trong `m_driver` ở `125 MHz`, mở đầu bằng **FSM trên bus GMII ở T3(a)**.

---

### S084 — T3(a): FSM 5 trạng thái phát bus GMII ở 125 MHz

- **Hình ảnh:** `MINI_3_7_T3A_GMII_FSM.png` | **Mức độ:** `Chi tiết vừa` | **Thời lượng:** ~34 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **FSM phát GMII 125 MHz:** drive_gmii_1000m() lái TX_EN/TXD qua 5 trạng thái và chuyển sớm origin_trans cho m_gmii.mon.

Bước vào **Giai đoạn T3**, khối `m_gmii` bên trong `m_driver` biến đối tượng L1 thành dạng sóng thực trên bus GMII với nhịp **1 byte mỗi cạnh lên `TXCLK_125M`** (tương đương `1 Gbps`). *(Chỉ theo 5 trạng thái hàng trên từ trái sang phải)* Hàm `drive_gmii_1000m()` đi lần lượt qua **`IDLE → PREAMBLE (7 chu kỳ 0x55) → SFD (1 chu kỳ 0xD5) → DATA (65 hoặc 66 chu kỳ) → IPG (12 chu kỳ)`**. *(Chỉ hai hộp chú thích phía dưới trạng thái)* Có hai mốc thời điểm rất hay: ngay ở `PREAMBLE`, driver **truyền sớm `origin_trans` sang `m_gmii.mon`** để nhánh TX tap có sẵn metadata; và ngay tại **byte cuối của `DATA`**, driver phát `item_done()` mở khóa tầng trên. Dạng sóng phía dưới thể hiện trọn vẹn trình tự `PKT[0]`, `12 B IPG` và `PKT[1]`. Tiếp theo em lướt nhanh qua khối thích ứng tốc độ **T3(b)**.

---

### S086 — T3(b): Thích ứng tốc độ 1:1 trong m_mac_rate_adapt

- **Hình ảnh:** `MINI_3_7_T3B_RATE_ADAPT.png` | **Mức độ:** `Lướt nhanh` | **Thời lượng:** ~14 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Truyền thẳng 1:1 @ 1 Gbps:** Ở chế độ 1000M, m_mac_rate_adapt chốt thẳng 1:1 tín hiệu GMII mỗi chu kỳ, tắt lặp byte 100M/10M.

Bước **T3(b)** em lướt nhanh: ở chế độ **`PHY_SPEED_1000M`**, `125 MHz` khớp sẵn `1 byte/clock`. *(Chỉ hộp xanh giữa)* Do đó `m_mac_rate_adapt` chốt thẳng **1:1** tín hiệu GMII sang PCS, tắt lặp byte của `100M/10M`. Tiếp theo là slide trọng tâm: **Clause 36 `8b+K` và PCS bypass**.

---

### S088 — T3(c): Đóng khung Clause 36 8b+K và bypass SerDes

- **Hình ảnh:** `MINI_3_7_T3C_PCS_8BK.png` | **Mức độ:** `Chi tiết sâu` | **Thời lượng:** ~48 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Mã hóa 8b+K & PCS bypass:** m_pcs_gx đổi Preamble/IPG sang ký tự điều khiển /S/, /T/, /R/, /I/ rồi bypass SerDes vào thẳng DUT.

Đây là cơ chế then chốt giúp mô phỏng toàn bộ switch 8 port nhanh gọn mà vẫn chính xác về mặt giao thức: **mã hóa Clause 36 `8b+K` kết hợp bypass SerDes** trong `m_pcs_gx`. *(Chỉ so sánh hai hàng trên GMII 8b và dưới PCS 8b+K từ trái sang phải)* Khối `tx_process()` bổ sung cờ `tx_kin` để phân biệt ký tự điều khiển (`K = 1`) với dữ liệu thường (`K = 0`). Cụ thể: ở trạng thái rỗi `IDLE` phát **`/I/` (`0xBC`, `comma = 1`)** để duy trì đồng bộ liên kết; **byte Preamble đầu tiên (`0x55`) bị thay bằng ký tự mở khung `/S/` (`0xFB`, `K = 1`)**; 6 byte Preamble còn lại, `SFD` và toàn bộ khung L2 đi thẳng 1:1 với `K = 0`; còn ở đầu khoảng nghỉ `IPG`, khung được **đóng đuôi bằng cặp `/T/` (`0xFD`) + `/R/` (`0xF7`)** rồi quay về chuỗi rỗi `/I/`. *(Chỉ sang hai khối bên phải: hộp xanh lá trên và hộp xám gạch mờ dưới)* Nhờ chọn giao diện **`PHY_GX_KI`**, testbench **bỏ qua hoàn toàn khối mã hóa/tuần tự hóa `SerDes 8b→10b`** tốn CPU và dùng cầu nối `force pcs0p_rx*` đưa thẳng luồng song song `8b+K` vào chân thu RxGMAC của DUT. Sau đường vào phần cứng, em xin chuyển sang nhánh song song thứ hai ở **T3(d): trích mẫu TX tap gửi `scoreboard`**.

---

### S090 — T3(d): Trích mẫu TX tap m_gmii.mon sang scoreboard

- **Hình ảnh:** `MINI_3_7_T3D_TX_TAP.png` | **Mức độ:** `Chi tiết trọng tâm` | **Thời lượng:** ~42 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **TX tap chuẩn cho Expected:** m_gmii.mon bắt byte thực tế trên dây GMII, ghép metadata từ origin_trans và đẩy vào drv2scb_fifo.

Slide **T3(d)** thể hiện nguyên lý cốt lõi của một self-checking testbench đáng tin cậy: **lấy mẫu tham chiếu trực tiếp trên dây thay vì lấy thẳng từ sequence**. *(Chỉ vào điểm rẽ nhánh tròn ngay sau `gmii_if.tx_if`)* Bộ giám sát nội bộ **`m_gmii.mon`** (chế độ `UVM_ACTIVE`) bám sát giao diện `gmii_if.tx_if` phía sau driver. Nhờ vậy nếu driver có lỡ bơm lỗi hay biến đổi byte nào, nhánh tham chiếu vẫn ghi nhận trung thực đúng gói thực sự đi vào DUT. *(Chỉ lần lượt qua 3 hộp trong khung tím phía dưới)* Quá trình diễn ra ba bước rất gọn: khi `TX_EN = 1`, monitor gom từng byte thực tế trên dây; ngay khi `TX_EN` hạ về `0` báo hết khung, hàm `frame_parser()` **hợp nhất byte thực tế với metadata từ `origin_trans`** (như `port_id`, `flow_id`, `user_id`, cờ `PAD`); và cuối cùng đẩy bản sao qua `item_collected_port` vào **`drv2scb_fifo[0..7]`** để kích hoạt tuyến dự đoán **Expected Path** của `scoreboard`. Cuối cùng là slide tổng hợp khép lại luồng phát TX.

---

### S092 — Tổng hợp T3: Luồng TX rẽ hai nhánh vào DUT và scoreboard

- **Hình ảnh:** `MINI_3_6E_T3_GMII_PCS_TX.png` | **Mức độ:** `Lướt nhanh` | **Thời lượng:** ~20 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Hai ngõ ra độc lập của TX:** Nhánh A ép 8b+K vào RxGMAC của DUT; nhánh B đẩy bản sao kèm metadata sang drv2scb_fifo của scoreboard.

Tổng kết nhanh **luồng phát TX**: *(chỉ `Exit A` và `Exit B` đáy phải)* **Exit A** đưa `8b+K` vào `pcs0p_rx*` của `il2sw_core.u_port` để qua DUT; **Exit B** gửi bản sao vào `drv2scb_fifo[0..7]` của `scoreboard`. Hai tuyến độc lập đã sẵn sàng. Tiếp theo em chuyển sang **3.7.2 – 3.7.3: RX Capture, Scoreboard và Reporting**.

---

## Phần 5 — 3.7.2–3.7.3 RX Capture, Scoreboard & Reporting (28 slide — 896 s / 14.9 phút)

### S094 — 3.7.2 – 3.7.3 RX Capture, Scoreboard & Reporting

- **Hình ảnh:** — | **Mức độ:** `Mở đầu` | **Thời lượng:** ~12 s | **Trạng thái PPTX:** Giữ nguyên slide gốc

Chuyển sang **Phần 5 — RX Capture, Scoreboard & Reporting**, em sẽ trình bày cách hệ thống thu hồi gói tin từ phần cứng DUT, đối chiếu với mô hình dự đoán bên trong `scoreboard`, và kết thúc mô phỏng an toàn. Trước tiên, ta nhìn vào bức tranh tổng quan luồng đối chiếu song song giữa nhánh **Actual** và nhánh **Expected**.

---

### S095 — Luồng RX đối chiếu song song Actual và Expected

- **Hình ảnh:** `MINI_3_6B_RX_SCB_DATAFLOW.png` | **Mức độ:** `Overview` | **Thời lượng:** ~30 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Kiểm chứng kép 11 khối:** 8 luồng theo port chạy song song giữa nhánh thực tế từ DUT và mô hình dự đoán, hội tụ tại end_sb.

Trên sơ đồ này là toàn bộ kiến trúc kiểm chứng kép gồm **11 phân khối** bên trong `scb : l2sw_scb` tại `main_phase`, vận hành đồng thời **8 luồng theo port `0..7`**. *(Chỉ vào nhánh phía trên)* Tuyến trên là **Expected Path** gồm 8 phân khối phần mềm từ `drv_if_sb` tới `cle_eg_sb`, lấy bản sao *TX tap* từ `m_gmii.mon` để tự tính ra khung *golden*. *(Chỉ vào nhánh phía dưới)* Tuyến dưới là **Actual Path** — dữ liệu thật đi qua lõi DUT ở giai đoạn **A1**, được bộ thu thụ động `m_monitor` bắt lại ở **A2**, rồi chuẩn hóa qua `mon_if_sb` và `cle_dut_eg_sb` ở **A3**. *(Chỉ sang khối bên phải cùng)* Hai tuyến hoàn toàn độc lập này cùng hội tụ so khớp từng byte tại tầng cuối `end_sb`. Sau đây, em xin đi lần lượt qua ba giai đoạn của nhánh **Actual**, bắt đầu từ **A1** trong lõi DUT.

---

### S097 — A1: Chuyển mạch gói qua lõi DUT il2sw_core

- **Hình ảnh:** `MINI_3_7_A1_DUT_OVERVIEW.png` | **Mức độ:** `Lướt nhanh` | **Thời lượng:** ~15 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Bốn chặng phần cứng:** Luồng 8b+K vào vpidi = i + 8 qua RxGMAC, u_plut, u_pbuf, u_pedi/TxGMAC rồi xuất tại vpido.

Ở **Giai đoạn A1**, phần đường ống lõi `il2sw_core` em đã giới thiệu chi tiết ở Mục 3.1 nên em xin lướt nhanh. *(Chỉ từ trái sang phải trên sơ đồ)* Luồng song song `8b+K` từ `m_driver` đi vào cổng nguồn `vpidi = i + 8` — ví dụ `PKT[0]` vào `pcs00` / `vport 8` — lần lượt qua `RxGMAC`, `u_plut` định tuyến `v8 → v9`, `u_pbuf` xếp hàng đợi `Q72`, rồi `u_pedi` cắt `4 B` FCS cũ để `TxGMAC` tính lại `CRC-32` mới. Khung hoàn chỉnh thoát ra ở chân `vpido` — ví dụ `pcs01_tx*` trên `PORT[1]` — sẵn sàng bước vào giai đoạn thu hồi **A2** tại `m_monitor`.

---

### S099 — A2: EVIP m_monitor thu hồi và kiểm định 5 bước

- **Hình ảnh:** `MINI_3_7_A2_OVERVIEW.png` | **Mức độ:** `Overview` | **Thời lượng:** ~28 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Chuỗi thu hồi thụ động:** m_monitor thu luồng 8b+K từ PCS đích, giải mã sang GMII, kiểm L1/CRC rồi đẩy vào mon2scb_fifo.

**Giai đoạn A2** là cầu nối chuyển tín hiệu vật lý trên chân PCS đích thành *transaction* UVM bên trong bộ thu thụ động `EVIP m_monitor`. *(Chỉ lượt qua 5 bước từ trái sang phải)* Quá trình gồm đúng 5 bước nối tiếp: **A2(a)** nối `force` hồi tiếp PCS từ DUT về VIP; **A2(b)** giải mã ngược Clause 36 sang GMII; **A2(c)** thích ứng tốc độ 1:1; **A2(d)** lấy mẫu thụ động và kiểm định 4 tiêu chí L1/`CRC-32`; cuối cùng **A2(e)** đóng gói `eth_vip_l1_transfer` đẩy vào `mon2scb_fifo[opid]`. Giờ em xin đi sâu vào bước đầu tiên — **A2(a)**, nơi `force` hồi tiếp đường PCS.

---

### S101 — A2(a): Nối force hồi tiếp từ PCS DUT về EVIP

- **Hình ảnh:** `MINI_3_7_A2_STEP_A.png` | **Mức độ:** `Chi tiết sâu` | **Thời lượng:** ~45 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Bỏ qua khối SerDes RX:** l2sw_top_if_conn force ba tín hiệu pcs0p_tx* vào pcs_gx_if và chốt link đồng bộ, sạch lỗi.

Ở **bước A2(a)**, ta thấy một thiết kế thực dụng quan trọng của testbench: **bỏ qua hoàn toàn khối SerDes RX** để bộ thu VIP đọc thẳng dữ liệu song song `8b+K` từ lõi DUT. *(Chỉ vào cầu nối `l2sw_top_if_conn` ở giữa)* Thay vì mô phỏng chuỗi nối tiếp 10-bit vừa tốn thời gian chạy vừa khó *debug*, module `l2sw_top_if_conn` dùng lệnh `force` nối trực tiếp ba đường ngõ ra PCS của từng cổng `p` — gồm `pcs0p_txclk`, `pcs0p_txd[7:0]` và `pcs0p_txk` — vào ba chân nhận `rx_clk`, `rx_dout`, `rx_kout` trên `phy_vif[p].pcs_gx_if`. *(Chỉ vào nhóm cờ trạng thái)* Đồng thời, nó chốt cứng `rx_link_sync = 1` để tầng PCS VIP luôn xem liên kết đã khóa đồng bộ, và giữ `rx_cg_error = rx_rd_error = 0` vì không có mã hóa đường truyền nối tiếp 10b. Nhờ cơ chế đối xứng với hướng phát TX này, kiểm thử tập trung hoàn toàn vào logic chuyển mạch của `il2sw_core`. Tiếp theo sang **A2(b)**, luồng `8b+K` này sẽ được giải mã ngược về GMII.

---

### S103 — A2(b): Giải mã ngược Clause 36 sang GMII RX

- **Hình ảnh:** `MINI_3_7_A2_STEP_B.png` | **Mức độ:** `Chi tiết vừa` | **Thời lượng:** ~28 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Dùng chung m_pcs_gx:** rx_process() bỏ qua giải mã 10b→8b, đồng bộ 2 chu kỳ rồi khôi phục RX_DV và 0x55 từ /S/.

Ở **bước A2(b)**, cần lưu ý một chi tiết kiến trúc của EVIP: bộ thu PCS dùng chung instance `m_driver.m_pcs_gx` và xử lý trong hàm `rx_process()`. *(Chỉ vào nhánh bị bỏ qua `rx_decode_process()`)* Vì dữ liệu đã ở dạng song song `8b+K`, hàm này bỏ qua hoàn toàn mạch giải mã `10b → 8b`. *(Chỉ vào hai tầng thanh ghi và máy trạng thái)* Tín hiệu đi qua 2 chu kỳ thanh ghi đồng bộ `rx_dout2` và `rx_kout2`, sau đó tách khung theo ký tự điều khiển Clause 36: gặp `/S/` (`0xFB`) thì dựng `RX_DV = 1` và khôi phục byte `Preamble` đầu tiên `0x55`, cho đi thẳng dữ liệu, rồi hạ `RX_DV = 0` khi gặp cặp kết thúc `/T/` (`0xFD`) và `/R/` (`0xF7`). Tiếp theo ở **A2(c)**, tín hiệu GMII này đi qua khối thích ứng tốc độ.

---

### S105 — A2(c): Thích ứng tốc độ 1:1 tại 125 MHz

- **Hình ảnh:** `MINI_3_7_A2_STEP_C.png` | **Mức độ:** `Lướt nhanh` | **Thời lượng:** ~15 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Chế độ 1 Gbps:** m_mac_rate_adapt chuyển thẳng RX_CLK và tín hiệu RX sang gmii_if.rx_if, không chèn chu kỳ lặp.

**Bước A2(c)** em xin lướt nhanh vì khá đơn giản: ở cấu hình **1 Gbps** (`PHY_SPEED_1000M`), xung `RX_CLK` chạy đúng **125 MHz** với bus rộng 8 bit/chu kỳ. *(Chỉ ngang qua khối `m_mac_rate_adapt`)* Do đó `m_monitor.m_mac_rate_adapt` chỉ đóng vai trò đường ống 1:1 trong suốt, chuyển thẳng `{RX_DV, RX_ER, RXD[7:0]}` sang `gmii_if.rx_if` mà không chèn chu kỳ lặp như ở tốc độ 10/100 Mbps. Bây giờ em xin đi sâu vào chốt kiểm định vật lý đầu tiên tại **A2(d)**.

---

### S107 — A2(d): Lấy mẫu thụ động và kiểm định 4 tiêu chí

- **Hình ảnh:** `MINI_3_7_A2_STEP_D.png` | **Mức độ:** `Chi tiết sâu` | **Thời lượng:** ~50 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Kiểm tra L1/CRC sớm:** m_gmii lấy mẫu cạnh xuống RX_CLK, rồi kiểm 4 tiêu chí L1 và CRC-32 trước khi chốt sạch lỗi.

**Bước A2(d)** là chốt kiểm định lớp vật lý và CRC sớm ngay trên `m_monitor.m_gmii` ở chế độ `UVM_PASSIVE`. *(Chỉ vào phần lấy mẫu cạnh xuống)* Trong lúc `RX_DV = 1`, hàm `transaction_collection_gmii_1000m()` lấy mẫu từng byte tại **cạnh xuống `RX_CLK`**, đồng thời theo dõi `RX_ER` — nếu `RX_ER = 1` sẽ gắn ngay lỗi `ETH_VIP_TRANS_ERR_CODE`. *(Chỉ vào 4 ô tiêu chí khi `RX_DV` hạ về 0)* Ngay cạnh xuống `RX_DV = 0`, `frame_parser()` và `ipg_checker()` đồng loạt rà soát **4 tiêu chí**: thứ nhất, bóc đủ **7 B `Preamble` (`0x55`) + 1 B `SFD` (`0xD5`)**; thứ hai, độ dài khung L2 nằm trong **`64–16.000 B`** và không có `RX_ER`; thứ ba, khoảng nghỉ **IPG** hợp lệ — ví dụ `PKT[1]` ghi nhận `IPG_LEN = 15`; và thứ tư, tính lại **`CRC-32`** khớp với đuôi **`FCS`** — như `37 02 3a d8` trên `PKT[0]` hay `61 68 cf 40` trên `PKT[1]`. Việc kiểm kép ngay tại monitor giúp khoanh vùng lỗi L1/CRC sớm trước khi chốt `ETH_VIP_TRANS_ERR_NONE` và chuyển sang bước đóng gói **A2(e)**.

---

### S109 — A2(e): Đóng gói eth_vip_l1_transfer gửi lên scb

- **Hình ảnh:** `MINI_3_7_A2_STEP_E.png` | **Mức độ:** `Chi tiết vừa` | **Thời lượng:** ~26 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Metadata chưa đầy đủ:** m_monitor chỉ gắn port_id = opid, để flow/user_id = 0 rồi đẩy qua item_collected_port vào scb.

Kết thúc giai đoạn A2, tại **bước A2(e)**, khung đạt chuẩn được đóng gói thành `eth_vip_l1_transfer`. *(Chỉ vào nhóm trường metadata)* Một điểm cần lưu ý ở đây là do `m_monitor` quan sát **thuần thụ động** dây vật lý bên ngoài — không phụ thuộc vào bộ phát TX — nên nó chỉ biết cổng thu `port_id = opid`, còn hai trường **`flow_id` và `user_id` tạm đặt bằng 0** và sẽ được `end_sb` khôi phục sau. *(Chỉ sang mũi tên TLM analysis)* Đối tượng được phát qua `item_collected_port` vào `scb.mon_if_sb.mon2scb_fifo[opid]`. Tiếp theo, em chuyển sang **Giai đoạn A3** để xem `scoreboard` chuẩn hóa đối tượng này như thế nào.

---

### S111 — A3: Tiếp nhận và chuẩn hóa thực tế trong scb

- **Hình ảnh:** `MINI_3_7_A3_OVERVIEW.png` | **Mức độ:** `Overview` | **Thời lượng:** ~28 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Phả hệ đối tượng 3 tầng:** mon_if_sb và cle_dut_eg_sb chuyển L1 transfer → SB_L2_TRANS → l2sw_sb_transaction qua 5 bước.

**Giai đoạn A3** là xử lý phần mềm thuần túy cho nhánh **Actual** bên trong `scoreboard`, gồm hai phân khối `mon_if_sb` và `cle_dut_eg_sb`. *(Chỉ theo chuỗi biến đổi lớp đối tượng)* Dữ liệu đi qua phả hệ **3 tầng**: từ `eth_vip_l1_transfer` chuyển thành `SB_L2_TRANS`, rồi bọc thành `l2sw_sb_transaction` chuẩn để đồng nhất kiểu dữ liệu với nhánh **Expected**. *(Chỉ lướt 5 bước A3(a)–A3(e))* Năm bước từ **A3(a)** đến **A3(e)** đảm nhiệm rút FIFO, chặn lỗi đầu vào, giải gói hai lượt, lọc khung điều khiển cấm và bàn giao vào `end_sb`. Ta đi nhanh vào bước đầu tiên **A3(a)**.

---

### S113 — A3(a): Rút gói từ FIFO không giới hạn mon2scb_fifo

- **Hình ảnh:** `MINI_3_7_A3_STEP_A.png` | **Mức độ:** `Lướt nhanh` | **Thời lượng:** ~16 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Tránh tràn bộ đệm:** Mỗi luồng opid rút gói từ mon2scb_fifo không giới hạn, tăng bộ đếm và kiểm IPG khi cần.

Ở **bước A3(a)**, cửa ngõ của `mon_if_sb` chạy song song theo từng cổng ra `opid`. *(Chỉ vào khối `mon2scb_fifo[opid]`)* Điểm đáng chú ý là `mon2scb_fifo` dùng `uvm_tlm_analysis_fifo` có **độ sâu không giới hạn**, đảm bảo không bao giờ tràn bộ đệm hay đánh rơi gói khi nhiều cổng dồn *burst* cùng lúc; mỗi gói rút ra đều tăng bộ đếm `i_trans_cnts[opid]` và kiểm IPG nếu bật cờ `+THROUGHPUT_EN`. Tiếp theo là cổng bảo vệ rất quan trọng tại **A3(b)**.

---

### S115 — A3(b): Cổng lọc lỗi L1 và FCS đầu vào mon_if_sb

- **Hình ảnh:** `MINI_3_7_A3_STEP_B.png` | **Mức độ:** `Chi tiết trọng tâm` | **Thời lượng:** ~40 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Chặn sớm khung hỏng:** Nếu err_type_e khác ETH_VIP_TRANS_ERR_NONE, mon_if_sb báo uvm_error và hủy gói ngay lập tức.

**Bước A3(b)** là thiết kế phòng thủ trước khi giải gói: `mon_if_sb` kiểm tra trực tiếp trường `err_type_e` mà `m_monitor` đã gắn ở A2(d). *(Chỉ vào nhánh rẽ lỗi màu đỏ trên sơ đồ)* Nếu `err_type_e` khác `ETH_VIP_TRANS_ERR_NONE` — tức gói dính bất kỳ lỗi nào như sai `Preamble/SFD`, chiều dài bất thường, cờ `RX_ER = 1` hay sai `CRC-32` — khối lập tức phát **`uvm_error`** và **hủy gói ngay tại cổng vào**, tuyệt đối không đẩy xuống tầng *unpack*. *(Chỉ sang nhánh sạch lỗi)* Nhờ tách bạch như vậy, ta tránh được lỗi dây chuyền hoặc *mismatch* giả ở tầng so khớp, đồng thời kỹ sư DV thấy ngay thông điệp chỉ đích danh lỗi gốc từ RTL. Chỉ những gói sạch lỗi mới bước sang cơ chế **double unpack** ở **A3(c)**.

---

### S117 — A3(c): Giải gói hai lượt tách l2_pkt_id và FCS

- **Hình ảnh:** `MINI_3_7_A3B_DOUBLE_UNPACK.png` | **Mức độ:** `Chi tiết sâu` | **Thời lượng:** ~50 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Cơ chế double unpack:** Lượt 1 dò VLAN và bóc header; lượt 2 bật fcs_en và l2_pkt_id_en để tách đúng đuôi gói.

**Bước A3(c)** là điểm kỹ thuật nổi bật nhất của `mon_if_sb`, thực hiện trong hàm `conv_phy2layer2_trans()` với cơ chế **giải gói hai lượt (*double unpack*)**. *(Chỉ vào lượt 1 bên trái)* Vì chưa biết trước gói có thẻ VLAN hay không, lượt 1 gọi `parser()` để dò VLAN — ở ví dụ này `vlan_tag1/2_en = 0` — rồi `unpack()` lần đầu để bóc `MAC_DA`, `MAC_SA` và `EtherType = 0x0600`. *(Chỉ vào bước nạp cờ ở giữa)* Nếu dừng ở một lượt, phần `l2_pkt_id` và `FCS` sẽ bị trộn lẫn vào *payload* gây sai so khớp. Vì vậy khối phải nạp tường minh `fcs_en = 1` và `l2_pkt_id_en = 1` từ `allcfg.evip_pkt_cfg`, kèm chuỗi truy vết `tracing_id_str`. *(Chỉ sang lượt 2 bên phải)* Sau đó `unpack()` lần thứ hai mới tách chuẩn xác `l2_pkt_id` (`0x69cc` ở `PKT[0]`, `0x69cd` ở `PKT[1]`) và `FCS` 32 bit (`0x3702_3ad8` và `0x6168_cf40`), tạo ra `SB_L2_TRANS`. Tiếp theo ta lướt nhanh hai bước cuối **A3(d)** và **A3(e)**.

---

### S119 — A3(d): Bọc giao dịch và lọc khung điều khiển cấm

- **Hình ảnh:** `MINI_3_7_A3_STEP_D.png` | **Mức độ:** `Lướt nhanh` | **Thời lượng:** ~18 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **An toàn tại cle_dut_eg_sb:** Nhận SB_L2_TRANS, bọc l2sw_sb_transaction và phát uvm_fatal nếu lọt SLOW_PROT hay ARP.

Ở **bước A3(d)**, phân khối `cle_dut_eg_sb` nhận `SB_L2_TRANS` qua `fifo[opid]` sâu 10, bọc vào giao dịch chuẩn `l2sw_sb_transaction` (`o_trans.l2_pkt`) và giữ nguyên chuỗi `tracing_id_str`. *(Chỉ vào chốt lọc `ethtype_e`)* Đồng thời nó đặt chốt an toàn: nếu phát hiện khung điều khiển như `SLOW_PROT` hay `ARP` lọt nhầm ra cổng dữ liệu, khối kích ngay **`uvm_fatal`** để dừng mô phỏng. Tiếp theo là bước cuối cùng của nhánh Actual — **A3(e)**.

---

### S121 — A3(e): Bàn giao gói thực tế vào end_sb.from_mon_fifo

- **Hình ảnh:** `MINI_3_7_A3_STEP_E.png` | **Mức độ:** `Lướt nhanh` | **Thời lượng:** ~18 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Sẵn sàng so khớp cuối:** l2sw_sb_transaction sạch lỗi vào from_mon_fifo[opid] sâu 10 để khôi phục ID và so khớp.

Khép lại nhánh **Actual**, tại **bước A3(e)**, đối tượng `l2sw_sb_transaction` đã sạch lỗi được đẩy vào `end_sb.from_mon_fifo[opid]` có độ sâu 10. *(Chỉ vào đầu vào `from_mon_fifo[opid]` của `end_sb`)* Mỗi cổng đích giữ một FIFO riêng để ghép đúng cặp với khung *golden*, khôi phục lại `user_id` và `flow_id`, rồi thực hiện so khớp từng byte. Ngay sau đây, em xin chuyển sang **nhánh Expected Path** — bắt đầu từ bước **E1(a): `drv_if_sb` giải gói hai lượt từ bản sao *TX tap***.

---

### S123 — E1(a): drv_if_sb giải gói hai lượt từ TX tap

- **Hình ảnh:** `MINI_3_7_E1_STEP_A.png` | **Mức độ:** `Chi tiết vừa` | **Thời lượng:** ~35 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Giữ ngữ cảnh gốc:** Khác nhánh DUT, TX tap mang sẵn định danh gốc để giải gói hai lượt và tạo chuỗi truy vết.

Vừa rồi ở nhánh thực tế, gói tin rời DUT đã đi đến cửa `end_sb`. Bây giờ, em xin chuyển sang nửa còn lại là **Expected Path** — tuyến mô hình tham chiếu 8 tầng chạy song song bằng phần mềm. *(Chỉ vào khối `drv2scb_fifo[ipid]` và `1. drv_if_sb`)* Điểm khác biệt lớn nhất so với `mon_if_sb` ở nhánh DUT chỉ thu byte thô trên dây là bản sao **TX tap** từ `m_gmii.mon` đã mang sẵn `port_id`, `flow_id` và `user_id` gốc. Nhờ đó, hàm `conv_phy2layer2_trans()` giải gói hai lượt: lượt đầu xác nhận không VLAN và tách header L2, lượt hai bóc tách `l2_pkt_id` cùng 4 byte `FCS` sang đối tượng `SB_L2_TRANS`, đồng thời tạo chuỗi `tracing_id_str` để truy vết xuyên suốt. Tiếp theo, gói đi qua bước `mac_sb`.

---

### S125 — E1(b): mac_sb tạo điểm móc kiểm tra Rx MAC

- **Hình ảnh:** `MINI_3_7_E1_STEP_B.png` | **Mức độ:** `Lướt nhanh` | **Thời lượng:** ~15 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Điểm móc Rx MAC:** Chuyển tiếp nguyên khung sạch lỗi trên làn ipid, sẵn sàng mở rộng kiểm tra hoặc tiêm lỗi L2.

Bước này em xin đi nhanh. *(Chỉ vào khối `2. mac_sb` trên làn `ipid`)* `mac_sb` đứng ở vị trí tương ứng 1-1 với khối phần cứng `RxGMAC` để làm điểm móc dự phòng cho các bài test hậu kiểm MAC hoặc tiêm lỗi L2 sau này. Trên bài `l2sw_x8ports_test` khung sạch lỗi, nó giữ nguyên toàn bộ gói và chuyển thẳng sang `clas_ig_sb`.

---

### S127 — E1(c): clas_ig_sb bọc khung vào l2sw_sb_transaction

- **Hình ảnh:** `MINI_3_7_E1_STEP_C.png` | **Mức độ:** `Lướt nhanh` | **Thời lượng:** ~18 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Chuẩn hóa vỏ giao dịch:** Bọc khung L2 vào l2sw_sb_transaction để các tầng sau gắn metadata mà không sửa dữ liệu gốc.

Tương tự, `clas_ig_sb` đóng vai trò chuẩn hóa kiểu dữ liệu rất gọn. *(Chỉ vào bước bọc `o_trans.l2_pkt`)* Khối lấy `SB_L2_TRANS` từ làn `ipid` và bọc nguyên vẹn vào vỏ chuẩn `l2sw_sb_transaction`. Nhờ lớp vỏ này, các tầng sau có thể gắn thêm metadata định tuyến và QoS mà không hề đụng chạm tới khung Ethernet gốc. Giờ ta sang điểm nhấn đầu tiên ở tầng tra cứu `lkup_sb`.

---

### S129 — E1(d): lkup_sb tra cứu allcfg và lọc đầu vào

- **Hình ảnh:** `MINI_3_7_E1B_LKUP_META.png` | **Mức độ:** `Chi tiết trọng tâm` | **Thời lượng:** ~45 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Tra cứu không qua CPU:** Đọc trực tiếp allcfg để gắn metadata định tuyến và lọc chấp nhận VLAN/EFP ngay đầu vào.

Khép lại giai đoạn E1, khối `4. lkup_sb` mô hình hóa trực tiếp bộ tra cứu `u_plut` của phần cứng. *(Chỉ vào nhánh đọc `allcfg` bên trên)* Điểm thiết kế rất hay ở đây là thay vì phải tốn chu kỳ đọc ngược bảng MAC và EFP qua bus CPU, `lkup_sb` truy cập thẳng cơ sở dữ liệu dùng chung `allcfg` (`user_infos[]`, `flow_infos[]`) đã được xuất bản từ `configure_phase`. *(Chỉ vào thẻ metadata mẫu của `PKT[0]`)* Nhờ vậy, chỉ trên một lần tra cứu, nó gắn trọn bộ ngữ cảnh chuyển mạch: với gói mẫu từ `PORT[0]`, hệ thống xác định rõ `user_id = 0`, cổng đích `opid = 1`, `iefp -> oefp`, `fid`, `cos` và hàng đợi phần cứng `Q_hw = 72`. Đồng thời, khối cũng áp lọc chấp nhận VLAN/EFP — nếu vi phạm luật đầu vào hoặc dính cờ `efp_drop` thì hủy gói ngay trước khi bước sang giai đoạn E2.

---

### S131 — E2(a): cle_ig_sb lọc điều khiển và đổi làn Unicast

- **Hình ảnh:** `MINI_3_7_E2A_LANE_SWITCH.png` | **Mức độ:** `Chi tiết trọng tâm` | **Thời lượng:** ~45 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Rẽ làn theo loại MAC:** Lọc khung cấm; Unicast đổi làn sớm ipid → opid, Multicast giữ ipid để chống lặp nguồn.

Mở đầu giai đoạn E2, khối `5. cle_ig_sb` thực hiện hai nhiệm vụ trọng tâm. *(Chỉ vào bộ lọc `ethtype_e` ở đầu khối)* Thứ nhất, nó rà soát khung điều khiển như `L2CP`, `ARP` hay `SLOW_PROT`; nếu lọt vào tuyến dữ liệu sẽ loại bỏ ngay kèm `uvm_error`. *(Chỉ vào hai nhánh rẽ Unicast và Multicast)* Thứ hai — và là điểm kiến trúc đáng chú ý nhất — nó tách luồng theo loại địa chỉ đích. Với gói **Unicast** hợp lệ, giao dịch được **đổi làn sớm từ `ipid` sang `opid`** ngay qua `put_port[opid]`, chẳng hạn `P[0]` sang `P[1]`. Ngược lại, gói **Multicast** được cố ý **giữ lại trên làn `ipid`**, bởi tầng `swf_sb` kế tiếp cần biết chính xác cổng nguồn để thực hiện chống lặp. Ta hãy xem ngay cơ chế đó ở `swf_sb`.

---

### S133 — E2(b): swf_sb nhân bản và lập lịch 8 hàng đợi CoS

- **Hình ảnh:** `MINI_3_7_E2B_SWF_QM.png` | **Mức độ:** `Chi tiết sâu` | **Thời lượng:** ~55 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Split-Horizon & QoS:** Chống lặp Multicast bằng clone() và lập lịch 8 hàng đợi CoS theo strict priority (7 → 0).

Đây là trái tim mô phỏng chuyển mạch và bộ đệm `u_pbuf` trong scoreboard: cặp khối `6. swf_sb` và 8 bộ quản lý hàng đợi `swf_qm_sb`. *(Chỉ vào khối `swf_lkup_transaction` và nhánh `ports_map`)* Sau khi kiểm tra lại cờ `efp_drop`, với gói **Multicast/EVC**, khối áp dụng nguyên tắc **Split-Horizon** — xóa bit cổng nguồn về `0` trong `ports_map` để chống phát ngược về cổng vào, rồi gọi `clone()` nhân bản tới mọi cổng đích còn lại. Với gói **Unicast** đã đổi làn sẵn, hệ thống ánh xạ vào hàng đợi phần mềm `qid = opid*8 + cos`; lưu ý nhỏ khi đọc log là `Q[8]` ở đây lệch đúng `64` so với `Q72` phần cứng do `PORT_OFFSET = 8`. *(Chỉ sang 8 FIFO `q_fifo[0..7]` bên phải)* Tiếp đó, từng `swf_qm_sb[opid]` gom gói vào 8 hàng đợi tương ứng `CoS 0..7` và xả theo luật **strict priority từ CoS 7 xuống CoS 0** mỗi nhịp `50 ns`, rồi vòng quét lấy mẫu mỗi `5 ns` đẩy sang `edit_sb`.

---

### S135 — E2(c): edit_sb bypass biên tập và tái tạo CRC-32

- **Hình ảnh:** `MINI_3_7_E2_STEP_C.png` | **Mức độ:** `Chi tiết vừa` | **Thời lượng:** ~30 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Bypass & tái tạo CRC-32:** Giữ nguyên header L2, kiểm tra đệm <64 B, gọi pack() tính lại CRC-32 khớp TxGMAC.

Rời hàng đợi ưu tiên, giao dịch sang `7. edit_sb` — mô hình hóa cặp `u_pedi` và `TxGMAC` ở đầu ra DUT. *(Chỉ vào nhánh bypass và bước `pack()`)* Trên `l2sw_x8ports_test`, vì không sửa thẻ VLAN hay QoS nên khối chạy ở chế độ **bypass** giữ nguyên header L2. Dù vậy, nó vẫn giữ bước kiểm tra ngưỡng tối thiểu Ethernet — tự đệm `0x00` nếu khung ngắn hơn `64 B` — và quan trọng nhất là gọi `pack()` **tính lại 4 byte `CRC-32`** để khớp tuyệt đối với `TxGMAC`, đồng thời xuất vết ra `SCB_EDI.log`. Tiếp theo là cửa cuối cùng của tuyến Expected.

---

### S137 — E2(d): cle_eg_sb hậu kiểm và nạp hàng đợi kỳ vọng

- **Hình ảnh:** `MINI_3_7_E2_STEP_D.png` | **Mức độ:** `Lướt nhanh` | **Thời lượng:** ~18 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Chốt an toàn ngõ ra:** Nâng kiểm tra khung cấm lên uvm_fatal trước khi nạp gói kỳ vọng vào from_scb_fifo[opid].

Khép lại 8 tầng mô hình tham chiếu là `8. cle_eg_sb`. *(Chỉ vào chốt `uvm_fatal` và `from_scb_fifo[opid]`)* Ở cửa ra cuối cùng này, mức kiểm tra khung cấm được nâng từ `uvm_error` ở đầu vào lên **`uvm_fatal`**. Gói hợp lệ được đẩy vào `from_scb_fifo[opid]` sâu 100, sẵn sàng gặp gói thực tế bên trong khối hội tụ `11. end_sb`.

---

### S139 — 11. end_sb hội tụ hai luồng Expected và Actual

- **Hình ảnh:** `MINI_3_7_ENDSB_OVERVIEW.png` | **Mức độ:** `Chi tiết vừa` | **Thời lượng:** ~30 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Ba cơ chế hội tụ:** Kết hợp ma trận 64 FIFO anti-HOL, so khớp 4 nhánh user_compare() và hấp thụ lệch pha trễ.

Và đây là nơi cả hai nhánh hội tụ: khối **`11. end_sb`**. *(Chỉ vào hai đầu vào trái phải)* Phía Expected tới rất sớm nên được đệm trong `from_scb_fifo` sâu 100, còn phía Actual từ DUT đi vào `from_mon_fifo` sâu 10. Để kiểm chứng chính xác giữa hai luồng bất đồng bộ này, `end_sb` kết hợp **ba cơ chế cốt lõi**: ma trận **64 FIFO anti-HOL blocking**, thuật toán đối chiếu **4 nhánh `user_compare()`**, và cơ chế hấp thụ lệch pha độ trễ giữa phần mềm với phần cứng. Em xin bóc tách lần lượt từng phần, bắt đầu từ phân kênh 64 FIFO.

---

### S141 — end_sb(a): Phân kênh 64 FIFO và khôi phục user_id

- **Hình ảnh:** `MINI_3_7_ENDSB_DEMUX.png` | **Mức độ:** `Chi tiết trọng tâm` | **Thời lượng:** ~48 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Chống nghẽn & tìm user:** Tách 64 FIFO theo (user, port); gói Actual quét allcfg theo (MAC_DA, MAC_SA) tìm user_id.

Bước đầu tiên trong `end_sb` giải quyết hai bài toán thực tế rất quan trọng. *(Chỉ vào ma trận 64 FIFO `scb_u_fifo`)* Thứ nhất, nếu dồn chung một FIFO cho cả cổng ra, chỉ cần một gói của người dùng này bị trễ sẽ chặn toàn bộ các luồng khác — gọi là **Head-of-Line blocking**. Vì vậy, tiến trình `scb_u_process()` tách riêng **64 FIFO độc lập** theo cặp `(user_id, opid)` (`user_id*8 + opid`), giúp các luồng hoàn toàn không ảnh hưởng chéo nhau. *(Chỉ vào khối `search_user_id()` phía Actual)* Thứ hai, gói Actual từ dây vật lý lại không mang sẵn `user_id`. Khối bèn gọi `search_user_id()` quét `allcfg.user_infos[]` để đối chiếu cặp **`(MAC_DA, MAC_SA)`**, từ đó khôi phục chính xác `user_id` và trỏ thẳng vào đúng ô FIFO của gói đó. Tiếp theo, hàm `user_compare()` sẽ đối chiếu cặp gói như thế nào?

---

### S143 — end_sb(b): user_compare() 4 nhánh và tái đồng bộ

- **Hình ảnh:** `MINI_3_7_ENDSB_COMPARE.png` | **Mức độ:** `Chi tiết sâu` | **Thời lượng:** ~58 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Tự tái đồng bộ pkt_id:** Phân loại lỗi 4 nhánh; tự xả gói mất kèm warning để tránh mismatch dây chuyền.

Hàm `user_compare()` chính là nơi định đoạt chất lượng kiểm chứng nhờ phân loại rạch ròi 4 nhánh dựa trên mã tăng dần `l2_pkt_id`. *(Chỉ lần lượt 4 nhánh từ trên xuống)* Nhánh 1: nếu **FIFO kỳ vọng rỗng**, báo `uvm_error` ngay để bắt lỗi dư gói hoặc định tuyến nhầm cổng. Nhánh 2: nếu **`act.l2_pkt_id < exp.l2_pkt_id`**, báo `uvm_error` vì có gói bị lặp hoặc đảo thứ tự. *(Nhấn mạnh và chỉ vào Nhánh 3)* Điểm đắt giá nhất nằm ở Nhánh 3: khi **`act.l2_pkt_id > exp.l2_pkt_id`**, thay vì báo mismatch dây chuyền cho hàng loạt gói sau, hàm thực hiện **Self-Resync** — tự động xả các gói kỳ vọng bị mất, tăng bộ đếm `trans_drop_cnts` kèm `uvm_warning` để tái đồng bộ lại ngay với gói hiện tại. Cuối cùng ở Nhánh 4, khi hai mã bằng nhau, hệ thống kiểm tra toàn vẹn độ dài, thẻ VLAN, EtherType, `FCS` và so **byte-by-byte** toàn bộ `packet[]`. Ta cùng xem bức tranh hội tụ theo thời gian ở slide kế tiếp.

---

### S145 — end_sb(c): Hội tụ lệch pha và chốt 16/16 gói khớp

- **Hình ảnh:** `MINI_3_7_ENDSB_TIMELINE.png` | **Mức độ:** `Chi tiết trọng tâm` | **Thời lượng:** ~45 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Khớp sạch 16/16 gói:** Expected tới sớm chờ sẵn trong FIFO, đón Actual sau ~5 µs trễ DUT và chốt 16/16 MATCHED.

Nhìn trên trục thời gian này, anh chị và các bạn sẽ thấy rõ cách scoreboard hấp thụ độ trễ bất đối xứng. *(Chỉ vào thanh Expected ở trên và mũi tên DUT ở dưới)* Luồng phần mềm **Expected** đi xuyên 8 tầng mô hình tham chiếu gần như tức thời — chỉ mất vài nano-giây — rồi nằm chờ sẵn trong `scb_u_fifo`. Trong khi đó, gói thực tế đi qua phần cứng DUT mất độ trễ khoảng `5 µs`, và ngay khoảnh khắc rời cổng đích là được đón khớp lập tức. *(Chỉ vào hộp kết quả cuối)* Kết thúc kịch bản `l2sw_x8ports_test`, toàn bộ **16/16 gói tin (1.048 B)** trên đủ 8 cổng đều **MATCHED**, `drop = 0`, `mismatch = 0`, và tác vụ `flush_fifos()` ở cuối bài cũng xác nhận cả 64 FIFO đều rỗng hoàn toàn, không còn gói nào kẹt trong chip. Bây giờ em xin sang bước đồng bộ kết thúc và xuất báo cáo.

---

### S147 — wait_test_done() đồng bộ kết thúc và báo cáo

- **Hình ảnh:** `MINI_3_6_WAIT_DONE_FLOW.png` | **Mức độ:** `Chốt gọn` | **Thời lượng:** ~35 s | **Trạng thái PPTX:** Cập nhật in-place
- **Ghi chú dưới sơ đồ:**
  > **Thoát sạch 3 điều kiện:** Quét 20 µs kiểm tx_done và RX/SCB, có watchdog chống treo trước khi chạy report_phase.

Vì 8 sequence phát gói chạy bất đồng bộ qua `fork...join_none`, `l2sw_base_test` cần tác vụ **`wait_test_done()`** để chốt điểm thoát an toàn trước khi hạ `objection`. *(Chỉ vào vòng lặp 20 µs và cổng 3 điều kiện)* Cứ mỗi `20 µs`, testbench lấy mẫu `tx_done`, `tx_cnt`, `rx_cnt`, `scb_cnt` và chỉ cho thoát sạch khi thỏa đồng thời **3 điều kiện**: `tx_done`, `rx_cnt >= tx_cnt` và `rx_cnt >= scb_cnt`. *(Chỉ vào nhánh stall watchdog bên dưới)* Nếu `rx_cnt` đứng yên do gói kẹt trong DUT, **stall watchdog** sẽ cảnh báo sau `100 µs` và ép thoát báo lỗi sau `120 µs` thay vì treo mô phỏng. Khi thoát sạch, UVM đi qua shutdown rồi chạy **`report_phase()` theo chiều Bottom-Up**: quét `flush_fifos()`, in bảng từng cổng và chốt `TEST RESULT: PASSED` với `0` lỗi, `0` fatal.

---

## Kết thúc (2 slide — 50 s / 0.8 phút)

### S149 — Tổng Kết Chương 3: Điểm Mạnh Kiến Trúc UVM L2SW

- **Hình ảnh:** — | **Mức độ:** `Chốt gọn` | **Thời lượng:** ~35 s | **Trạng thái PPTX:** Giữ nguyên slide gốc

Để khép lại Chương 3, em xin tóm gọn **4 điểm mạnh cốt lõi** của kiến trúc testbench L2SW8G. *(Chỉ lần lượt 4 gạch đầu dòng)* Thứ nhất, **phân tách pha UVM chặt chẽ** giữa `build_phase()` và `connect_phase()`, tránh hoàn toàn phụ thuộc ngầm. Thứ hai, **một nguồn chân lý `allcfg`** dùng chung cho cả DUT lẫn scoreboard, giúp tái sử dụng cực nhanh sang các kịch bản mở rộng như `x4ports`. Thứ ba, **kiểm chứng kép 11 phân khối** đối chiếu byte-by-byte kèm 64 FIFO chống nghẽn đầu hàng và tự tái đồng bộ `l2_pkt_id`. Và thứ tư, **kết thúc mô phỏng an toàn** nhờ vòng quét `wait_test_done()` 3 điều kiện cùng watchdog bảo vệ. Xin cảm ơn thầy và các bạn đã lắng nghe, em xin mời thầy và các bạn đặt câu hỏi ở slide tiếp theo.

---

### S150 — Q&A

- **Hình ảnh:** — | **Mức độ:** `Chốt gọn` | **Thời lượng:** ~15 s | **Trạng thái PPTX:** Giữ nguyên slide gốc

Em xin chân thành cảm ơn thầy và các bạn đã theo dõi toàn bộ phần trình bày kiến trúc testbench Chương 3. Em rất mong nhận được góp ý và sẵn sàng trao đổi, giải đáp các câu hỏi ạ.

---

---

## Bản Đồng Bộ Canva (37 Slide — Phần 1: `l2sw_x8ports_test`)

- **Canva Design ID:** `DAHekWu29ns` (37 slide sau khi bổ sung Slide 35 `3.7.3 wait_test_done()` và Slide 36 `Part 1 Summary`)
- **Lưu ý bảo toàn:** Các Slide **4–19** giữ nguyên Speaker Notes mà bạn đã tự chỉnh trên Canva. Các Slide **1–3** và **20–37** dưới đây khớp 1:1 với Speaker Notes đã điền trên Canva.

### Canva Slide 1 — L2SW8G UVM Design Verification
Em xin kính chào thầy và các bạn. Hôm nay em xin trình bày đề tài Kiểm chứng thiết kế UVM cho vi mạch chuyển mạch Layer 2 tám cổng L2SW8G. Bài thuyết trình gồm hai phần chính: Phần 1 đi sâu vào kiến trúc môi trường kiểm chứng UVM và toàn bộ vòng đời mô phỏng trên kịch bản chuẩn `l2sw_x8ports_test`; tiếp nối ở Phần 2 là thiết kế và kiểm chứng kịch bản mở rộng 4 cổng `l2sw_x4ports_test`. Để thầy và các bạn dễ theo dõi lộ trình, em xin chuyển sang slide Agenda.

### Canva Slide 2 — Agenda: From L2SW8G Architecture to 4-Port Verification
Nội dung toàn bài trình bày được chia thành hai phần lớn. Phần 1 phân tích kiến trúc UVM testbench và toàn bộ vòng đời mô phỏng trên kịch bản 8 cổng `l2sw_x8ports_test`, đi qua năm mục: 3.1 giới thiệu tổng quan vi mạch L2SW8G, khung Ethernet IEEE 802.3 và 4 giai đoạn xử lý trong lõi `il2sw_core`; 3.2 đến 3.4 đi qua khởi tạo tĩnh `testtop`, UVM Factory override và pha `build_phase()`; 3.5 đến 3.6 trình bày đấu nối `connect_phase()`, đồng bộ PCS bypass và nạp thanh ghi DUT; 3.7.1 phân tích luồng phát TX stimulus (T1–T3); và 3.7.2 đến 3.7.3 là thu hồi RX, đối chiếu song song tại scoreboard `end_sb` cùng bước đồng bộ kết thúc `wait_test_done()`. Sau đó, Phần 2 sẽ trình bày kịch bản mở rộng 4 cổng `l2sw_x4ports_test` gồm các thay đổi thiết kế, cấu hình ngẫu nhiên có ràng buộc, log mô phỏng và waveform kiểm chứng. Trước hết, em xin bắt đầu với Mục 3.1.

### Canva Slide 3 — 3.1 – Project Overview & Switch Core Pipeline
Bước vào Mục 3.1, em sẽ lần lượt giới thiệu tổng quan về vi mạch L2SW8G, cấu trúc khung Ethernet chuẩn IEEE 802.3 và pipeline 4 giai đoạn xử lý bên trong lõi `il2sw_core`. Em xin bắt đầu với slide tổng quan chức năng của chip.

*(Slide 4–19: giữ nguyên Speaker Notes tùy chỉnh trên Canva)*

### Canva Slide 20 — 3.7 – Stage 5: main_phase()
Chuyển sang phần 3.7 — Stage 5 (`main_phase()`), em sẽ trình bày bức tranh tổng thể của quá trình phát lưu lượng 8 cổng, thu hồi gói từ DUT, đối chiếu song song tại Scoreboard và tổng kết ở `report_phase()`.

### Canva Slide 21 — Stage 5: Closed-Loop Traffic Execution & Checking
Đây là bức tranh tổng thể của Stage 5 (`main_phase` → `report_phase`), nơi toàn bộ vòng kiểm chứng tự động vận hành khép kín. Lúc này nhánh cấu hình thanh ghi (`RGM` và `eup_agent` làm mờ bên trái) đã xong nhiệm vụ và chuyển sang nghỉ (`Idle`), nhường sân khấu cho Data Plane. (Chỉ vào thanh đỉnh trên cùng từ trái sang phải) Ở cấp điều phối, testbench hạ cờ `TOKEN_STOP = 0` (mở khóa bộ lập lịch `m_scheduler` để bắt đầu phát gói), chạy song song 8 chuỗi `test_seq[0..7]` bơm tổng cộng 16 gói tin theo vòng 8 cổng, sau đó đợi đồng bộ bằng `wait_test_done()` (đảm bảo toàn bộ gói đã đi hết qua chip và đối chiếu xong) rồi tổng kết ở `report_phase()`. (Chỉ vào khối `evip`, mũi tên xuống DUT và hai mũi tên tím/đỏ đi lên `scb`) Trọng tâm là vòng kiểm chứng hai nhánh song song: từ `m_driver`, 16 gói TX vừa đi xuống phần cứng DUT `l2sw_top` qua `l2sw_top_if_conn`, vừa trích bản sao qua `Ref tap` (mũi tên tím) lên nhánh Expected màu xanh của Scoreboard để dự đoán đầu ra chuẩn; còn gói thực tế đi ra khỏi DUT được `m_monitor` thu lại qua `RX tap` (mũi tên đỏ) đẩy vào nhánh Actual màu đỏ. Cả hai hội tụ tại `end_sb` — so khớp đạt 16/16 gói trùng khớp (0 Errors – PASSED). Sau đây, em xin đi chi tiết vào luồng phát gói TX (T1–T3).

### Canva Slide 22 — 3.7.1 – Stage 5: Traffic Execution — TX Path (T1–T3)
Bước vào Mục 3.7.1 — luồng phát TX (T1 đến T3), em sẽ trình bày hành trình một gói tin từ khi mở khóa bộ lập lịch `m_scheduler`, tạo khung L2 ở T1, đóng gói vật lý L1 ở T2, cho tới tuần tự hóa GMII/PCS 8b+K và rẽ nhánh TX tap sang Scoreboard ở T3.

### Canva Slide 23 — Stage 5 TX: End-to-End Packet Flow (`test_seq` → DUT & TX Tap)
Sơ đồ này tóm tắt toàn bộ hành trình một gói tin trên luồng phát TX từ `test_seq` đến DUT và TX tap. (Chỉ vào thanh vàng phía trên) Khi vào `main_phase()`, bài test hạ cờ `TOKEN_STOP = 0` để mở khóa 8 luồng phát song song `test_seq[0..7]` và `l2tol1_seq[0..7]`. (Chỉ từ trái sang phải theo 4 cột) Ở T1, `test_seq` tạo khung Ethernet L2 (mẫu 65 và 66 byte, tổng 16 gói / 1.048 byte). Sang T2, `l2tol1_seq` bọc giao dịch L1, gắn 7 byte Preamble, 1 byte SFD và khoảng nghỉ IPG 12 byte. Đến T3, `m_driver` chạy ở 125 MHz biến dữ liệu thành bus GMII rồi mã hóa Clause 36 8b+K (bỏ qua SerDes). Tại cột T3 Outputs bên phải, luồng phát rẽ thành hai nhánh độc lập: nhánh dưới (Hardware Branch) bơm thẳng luồng 8b+K vào lõi DUT `il2sw_core.u_port` (RxGMAC); nhánh trên (Reference Branch — TX tap qua `m_gmii.mon`) trích bản sao thực tế trên dây kèm metadata đẩy vào `drv2scb_fifo[0..7]` của Scoreboard. Dải đáy minh họa khung dữ liệu nở dần từ L2 đến 8b+K. Tiếp theo, em xin đi vào chi tiết T1.

### Canva Slide 24 — Stage T1: L2 Ethernet Frame Formation (16 Packets Across 8 TX Ports)
Tại giai đoạn T1, `test_seq[0..7]` sinh ra các khung Ethernet L2 hoàn chỉnh qua 5 bước nối tiếp. (Chỉ qua dải 1 ở trên cùng từ trái sang phải) Bước 1 — Credit Grant: `m_scheduler` cấp quyền phát khi cả 3 bậc token bucket (User, Flow, Port) đều đạt ngưỡng 20k B; nếu thiếu token, sequence tạm chờ sự kiện `E_CREDIT_INCREASED`. Bước 2 — Header & Size: nạp `MAC_DA`/`SA`, `EtherType = 0x0600` (tắt VLAN) và cộng trước +1 theo `LEN_INC` từ 64 byte thành 65 byte (`PKT[0]`) rồi 66 byte (`PKT[1]`). Bước 3 — ID & Payload: nhúng mã định danh `l2_pkt_id` 2 byte tăng dần ở đầu tải và điền payload tăng 8-bit liên tục (`PLD_INC`) không reset giữa các gói để dễ phát hiện lỗi rơi hay đảo gói. Bước 4 — Pack & CRC-32: ghép mảng byte tuyến tính và tính mã kiểm lỗi FCS CRC-32 chuẩn IEEE 802.3 (đa thức `0x04C11DB7`). Bước 5 — Deduct & Send: `trf_db_update()` chỉ trừ đúng kích thước L2 (-65 B, -66 B) trên 3 bậc token, gửi gói xuống `m_sequencer[i]` và dừng tại `wait_for_item_done()`. (Chỉ xuống dải 2 và 3) Trên `PORT[0]`, `PKT[0]` dài 65 B mang ID `0x69cc`, payload `0x33..0x5f`, FCS `37 02 3a d8`; sang `PKT[1]` dài 66 B mang ID `0x69cd`, payload nối tiếp thẳng từ `0x60..0x8d` không reset. Tổng cả 8 cổng xuất ra 16 gói L2 (1.048 B) chuyển sang giai đoạn T2.

### Canva Slide 25 — Stage T2: L2-to-L1 Framing, Auto-Pad & IPG Assignment
Ở giai đoạn T2, cầu nối `l2tol1_seq[0..7]` biến khung dữ liệu L2 thành giao dịch vật lý L1 chuẩn IEEE 802.3 qua 5 bước. (Chỉ vào dải 1 ở trên cùng) Bước 1 kéo khung L2 qua cổng TLM bằng `get_next_item()`. Bước 2 bọc khung vào đối tượng `eth_vip_l1_transfer` và gắn thêm 7 byte Preamble (`0x55`) cùng 1 byte SFD (`0xD5`) ở đầu khung. Bước 3 kiểm tra ngưỡng tối thiểu 64 byte (auto-pad) — vì cả hai gói mẫu 65 B và 66 B đều lớn hơn 64 B nên đi thẳng qua với `PAD_EN = 0`. Bước 4 sao chép nguyên vẹn khung L2 kèm metadata nguồn gốc (`port_id`, `flow_id`, `user_id`) và ấn định khoảng nghỉ liên khung `IPG = 12 byte`. Bước 5 đẩy giao dịch xuống `m_driver.m_gmii` rồi chờ bắt tay `item_done()` dội ngược hai tầng mới mở khóa gói tiếp theo. (Chỉ xuống dải 2 và 3) Nhờ vậy, `PKT[0]` mở rộng từ 65 B thành 73 B + 12 B IPG, còn `PKT[1]` từ 66 B thành 74 B + 12 B IPG, giữ nguyên nội dung L2 và metadata để đi sang T3.

### Canva Slide 26 — Stage T3: GMII/PCS 8b+K Serialization & Dual-Branch Exit
Tại giai đoạn T3, `m_driver` bên trong từng agent phát gói tin lên bus phần cứng ở nhịp 125 MHz (1 byte/chu kỳ, tương đương 1 Gbps). (Chỉ vào dải 1 ở trên cùng) Khối `m_gmii` chạy FSM 5 trạng thái (`IDLE → PRE → SFD → DATA → IPG`), chuyển tiếp 1:1 qua `m_mac_rate_adapt` (ở chế độ 1000M), rồi vào `m_pcs_gx` để mã hóa Clause 36 8b+K. Nhờ chọn giao diện `PHY_GX_KI`, testbench bỏ qua hoàn toàn tầng SerDes nối tiếp chạy chậm và force thẳng bus song song 8b+K vào chân RxGMAC của DUT. Song song đó, bộ giám sát `m_gmii.mon` (TX Tap) bắt trực tiếp từng byte thực tế trên dây GMII kèm metadata `origin_trans` (`port_id`, `flow_id`, `user_id`). (Chỉ xuống dải 2 — bảng biến đổi từng chu kỳ) Ở Clause 36 8b+K, trạng thái rỗi phát `/I/` (`0xBC`); byte Preamble đầu tiên (`0x55`) được thay bằng ký tự mở khung `/S/` (`0xFB`, `K=1`); dữ liệu L2 giữ nguyên với `K=0`; và khi hết khung đóng đuôi bằng cặp `/T/` (`0xFD`) + `/R/` (`0xF7`). (Chỉ xuống dải 3) Hai ngõ ra độc lập khép lại luồng phát TX: Exit A đưa 8b+K vào DUT `il2sw_core.u_port` (RxGMAC); Exit B đẩy bản sao sang `scb.drv_if_sb.drv2scb_fifo[0..7]` để kích hoạt nhánh Expected.

### Canva Slide 27 — 3.7.2 – 3.7.3: RX Capture, Scoreboard & Reporting
Chuyển sang Mục 3.7.2 – 3.7.3: Thu hồi gói RX, Scoreboard và Reporting. Em sẽ trình bày cách hệ thống thu hồi gói từ phần cứng DUT (nhánh Actual A1–A3), dự đoán đầu ra bằng mô hình tham chiếu (nhánh Expected E1–E2), đối chiếu từng byte tại `end_sb` và đồng bộ kết thúc an toàn bằng `wait_test_done()`.

### Canva Slide 28 — RX & Complete 11-Block Dual-Path Scoreboard Overview
Trên sơ đồ này là toàn bộ kiến trúc kiểm chứng kép gồm 11 phân khối bên trong scoreboard `l2sw_scb`, kết hợp 8 bộ quản lý hàng đợi `swf_qm_sb`, chạy song song 8 luồng theo từng cổng từ 0 đến 7. (Chỉ vào nhánh Expected phía trên) Nhánh trên là Expected Path gồm 8 khối phần mềm (chia thành E1 gồm 4 khối đầu vào 1–4 và E2 gồm 4 khối chuyển mạch/đầu ra 5–8), nhận bản sao TX Tap từ `m_gmii.mon` để tự tính trước gói kỳ vọng. (Chỉ vào nhánh Actual phía dưới) Nhánh dưới là Actual Path: gói thật đi qua lõi DUT ở A1, được bộ thu thụ động `m_monitor` bắt lại ở A2, rồi qua 2 khối chuẩn hóa `mon_if_sb` và `cle_dut_eg_sb` ở A3. (Chỉ sang khối xanh lá bên phải cùng) Hai luồng hoàn toàn độc lập này hội tụ tại khối `11. end_sb` với ma trận 64 FIFO chống nghẽn đầu hàng để so khớp từng byte và kết luận 16/16 MATCHED. Tiếp theo em xin đi qua từng chặng, bắt đầu từ A1.

### Canva Slide 29 — Stage A1: Hardware Packet Switching Through DUT `il2sw_core`
Ở Giai đoạn A1, phần đường ống lõi `il2sw_core` em đã giới thiệu ở Mục 3.1 nên em xin lướt nhanh. (Chỉ từ trái sang phải trên sơ đồ) Luồng song song 8b+K từ EVIP đi vào cổng nguồn `vpidi = i + 8` — ví dụ `PKT[0]` vào `pcs00` (`vport 8`) — lần lượt qua RxGMAC, `u_plut` định tuyến `v8` sang `v9`, `u_pbuf` xếp hàng đợi `Q72`, rồi `u_pedi` cắt 4 B FCS cũ để TxGMAC tính lại mã CRC-32 mới. Khung hoàn chỉnh thoát ra ở chân `vpido = 9` (`pcs01_tx*` trên `PORT[1]`), sẵn sàng bước vào giai đoạn thu hồi A2 tại `m_monitor`.

### Canva Slide 30 — Stage A2: Passive RX Capture, 8b+K Decode & L1/CRC Validation
Giai đoạn A2 là cầu nối chuyển tín hiệu vật lý trên chân PCS đích thành transaction UVM bên trong bộ thu thụ động EVIP `m_monitor`. (Chỉ qua dải 1 — 5 bước từ trái sang phải) Bước 1 — Force Return: `l2sw_top_if_conn` dùng lệnh `force` hồi tiếp trực tiếp 3 tín hiệu `pcs0p_tx*` của DUT về `pcs_gx_if`, bỏ qua SerDes RX, chốt `rx_link_sync = 1` và xóa cờ lỗi mã 10b. Bước 2 — PCS RX Decode: hàm `m_pcs_gx.rx_process()` đồng bộ 2 chu kỳ rồi tách khung theo Clause 36 — gặp `/S/` (`0xFB`) thì dựng `RX_DV = 1` và khôi phục byte `0x55`, gặp `/T/R/` thì hạ `RX_DV = 0`. Bước 3 — Rate Mirror: ở tốc độ 1 Gbps, `m_mac_rate_adapt` chuyển thẳng 1:1 sang `gmii_if.rx_if`. Bước 4 — Passive Parser: `m_monitor.m_gmii` lấy mẫu tại cạnh xuống `RX_CLK` và kiểm định 4 tiêu chí song song gồm Preamble/SFD, độ dài 64–16.000 B kèm `RX_ER`, tính lại CRC-32 và kiểm IPG. Bước 5 — TLM Broadcast: đẩy `eth_vip_l1_transfer` vào `mon2scb_fifo[opid]`. (Chỉ vào ghi chú cuối dải 3) Lưu ý quan trọng là bộ thu thụ động chỉ biết cổng đích `port_id = opid`, còn `flow_id` và `user_id` tạm để 0 để khối `end_sb` khôi phục sau. Tiếp theo ta sang A3.

### Canva Slide 31 — Stage A3: Actual-Path Error Gate, Double Unpack & SCB Ingest
Giai đoạn A3 là chuỗi xử lý phần mềm của nhánh Actual bên trong scoreboard, gồm hai khối `mon_if_sb` và `cle_dut_eg_sb`. (Chỉ qua dải 1 từ trái sang phải) Bước 1 rút gói từ `mon2scb_fifo[opid]` — FIFO không giới hạn độ sâu để không bị rơi gói khi burst. Bước 2 là cổng lọc lỗi L1 và FCS: nếu trường `err_type_e` khác `ETH_VIP_TRANS_ERR_NONE`, khối phát ngay `uvm_error` và hủy gói trước khi giải gói để tránh mismatch dây chuyền. Bước 3 là cơ chế Double Unpack trong `mon_if_sb`: lượt 1 dò VLAN và bóc header L2; lượt 2 bật rõ cờ `fcs_en` và `l2_pkt_id_en` từ `allcfg` để tách chính xác 2 B `l2_pkt_id` và 4 B FCS sang `SB_L2_TRANS`. Bước 4 bên trong `cle_dut_eg_sb` bọc vào giao dịch chuẩn `l2sw_sb_transaction` và đặt chốt an toàn — phát `uvm_fatal` nếu lọt khung điều khiển cấm như `SLOW_PROT` hay `ARP`. Bước 5 đẩy vào `end_sb.from_mon_fifo[opid]`. (Chỉ xuống dải 2 và 3) Dải giữa thể hiện phả hệ biến đổi 3 tầng đối tượng, còn dải dưới cho thấy khi gói Actual đến muộn khoảng 4,4 µs sẽ hội tụ ngay với gói Expected đã chờ sẵn trong `scb_u_fifo`. Tiếp theo em chuyển sang nhánh Expected bắt đầu từ E1.

### Canva Slide 32 — Stage E1: Expected-Path Ingress Reference Model (`drv_if_sb` → `lkup_sb`)
Bây giờ em chuyển sang nửa còn lại là nhánh Expected — mô hình tham chiếu 8 tầng bằng phần mềm chạy sớm hơn phần cứng DUT. Slide này tổng hợp 4 khối đầu vào thuộc giai đoạn E1 trên 8 làn `ipid` từ 0 đến 7. (Chỉ qua dải 1 từ trái sang phải) Bước 1 — `drv_if_sb` rút bản sao TX Tap từ `drv2scb_fifo[ipid]`; khác với nhánh Actual, gói ở đây giữ sẵn `port_id`, `flow_id`, `user_id` gốc nên sau khi Double Unpack tách `l2_pkt_id` và FCS vẫn bảo toàn trọn vẹn ngữ cảnh nguồn. Bước 2 — `mac_sb` đóng vai trò điểm móc dự phòng tương ứng RxGMAC (cho đi thẳng ở `x8ports`). Bước 3 — `clas_ig_sb` bọc dữ liệu vào vỏ chuẩn `l2sw_sb_transaction` để các tầng sau gắn metadata mà không sửa payload. Bước 4 — `lkup_sb` đọc trực tiếp cơ sở dữ liệu dùng chung `allcfg` (không tốn chu kỳ đọc ngược qua bus CPU) để tra EFP, mã miền FID, cổng đích `opid` và mức ưu tiên CoS. (Chỉ xuống dải 2 và 3) Dải giữa minh họa rõ khung 65 B được giữ nguyên tuyệt đối trong khi 6 trường metadata (`ipid`, `user_id`, `flow_id`, `opid`, `CoS`, `ucast/drop`) được gắn thêm để chuyển sang giai đoạn E2.

### Canva Slide 33 — Stage E2: Expected-Path Switching, 8-CoS Queuing & Egress Check
Tiếp theo là giai đoạn E2, tổng hợp 4 khối cuối từ 5 đến 8 của mô hình tham chiếu Expected. (Chỉ qua dải 1 từ trái sang phải) Bước 5 — `cle_ig_sb` lọc khung điều khiển cấm (như `SLOW_PROT`, `ARP`) và thực hiện đổi làn sớm từ `ipid` sang `opid` cho gói Unicast; riêng gói Multicast được giữ ở `ipid` để bước sau chống lặp nguồn. Bước 6 — cặp `swf_sb` và 8 bộ `swf_qm_sb` mô phỏng khối chuyển mạch và hàng đợi `u_pbuf`: nhân bản Multicast theo nguyên tắc Split-Horizon, xếp gói vào 8 hàng đợi ưu tiên CoS 0..7 và xả theo luật strict priority từ Q7 xuống Q0. Bước 7 — `edit_sb` mô phỏng cặp `u_pedi`/TxGMAC (chạy bypass chỉnh sửa, tự đệm nếu dưới 64 B và gọi `pack()` tính lại 4 B CRC-32). Bước 8 — `cle_eg_sb` hậu kiểm ở cửa ra với mức `uvm_fatal` rồi nạp vào `from_scb_fifo[opid]`. (Chỉ xuống dải 2 và 3) Trên ví dụ vòng 8 cổng 0→1, `swf_qm_sb[1]` xả `PKT[0]` và `PKT[1]` từ Q0, `edit_sb` tái tạo FCS khớp tuyệt đối TxGMAC và đến trước DUT khoảng 4,4 µs để chờ tại `end_sb`.

### Canva Slide 34 — Stage 11 (`end_sb`): Dual-Path Convergence, 64-FIFO Demux & Checking
Và đây là nơi cả hai nhánh hội tụ: khối `11. end_sb` (`l2sw_end_scb`). (Chỉ qua dải 1 từ trái sang phải) Bước 1 — 64-FIFO Anti-HOL Demux: tách riêng ma trận 64 FIFO `scb_u_fifo[uid*8 + opid]` theo cặp (`user_id`, cổng ra) để các luồng không gây tắc nghẽn chéo (Head-of-Line blocking) trong lúc gói Expected chờ gói Actual từ phần cứng. Bước 2 — Actual User Recovery: vì gói Actual từ dây vật lý chưa có `user_id`, hàm `search_user_id()` quét `allcfg.user_infos[]` theo cặp (`MAC_DA`, `MAC_SA`) để khôi phục đúng ô FIFO. Bước 3 — 4-Branch `user_compare()`: so sánh cặp gói theo mã tăng dần `l2_pkt_id` với 4 nhánh rạch ròi — FIFO kỳ vọng rỗng báo lỗi dư gói, `act_id < exp_id` báo lặp/đảo gói, `act_id > exp_id` thực hiện Self-Resync tự xả gói rơi kèm warning để tránh mismatch dây chuyền, và khi bằng nhau sẽ đối chiếu byte-by-byte toàn bộ payload và CRC-32. (Chỉ xuống dải 2 và 3) Dải giữa minh họa trực quan ma trận 8×8 FIFO và bảng so khớp từng byte trên `PORT[1]`, `uid=0`; dải cuối chốt kết quả 16/16 MATCHED, 0 Errors — TEST PASSED, và `flush_fifos()` xác nhận cả 64 FIFO đều rỗng hoàn toàn. Tiếp theo em xin sang bước đồng bộ kết thúc `wait_test_done()`.

### Canva Slide 35 — 3.7.3 – Completion Sync, Watchdog & `report_phase()`
Vì 8 sequence phát gói chạy bất đồng bộ qua `fork...join_none`, `l2sw_base_test` cần tác vụ `wait_test_done()` để chốt điểm thoát an toàn trước khi hạ objection và sang `report_phase()`. (Chỉ từ trái sang phải trên sơ đồ) Ở bên trái, khi các sequence phát xong, `wait_tx_done()` (lặp mỗi 20 µs) bật `tx_done = 1` và khóa lại `TOKEN_STOP = 1`. Tiếp theo ở giữa, `wait_rx_done()` cũng quét định kỳ mỗi 20 µs và chỉ cho thoát sạch khi thỏa đồng thời 3 điều kiện ở cổng trên: `rx >= tx`, `tx_done = 1` và `rx >= scb` rồi mới gọi `drop_objection()`. Ngược lại ở nhánh dưới, nếu số gói thu `rx` bị đứng yên do gói kẹt trong DUT, stall watchdog sẽ cảnh báo sau hơn 5 chu kỳ (WARN) và ép thoát báo lỗi sau hơn 6 chu kỳ (ERROR → Force Exit) thay vì treo mô phỏng. Cuối cùng ở bên phải, `report_phase()` chạy Bottom-Up: gọi `flush_fifos()` xác nhận không còn gói tồn đọng, tổng hợp qua `report_server` và chốt kết quả `TEST RESULT: PASSED (16/16 | 0 Err)`.

### Canva Slide 36 — Part 1 Summary: Architecture Takeaways & Transition to Part 2
Để khép lại Phần 1 về kiến trúc môi trường kiểm chứng UVM trên kịch bản 8 cổng `l2sw_x8ports_test`, em xin tóm gọn 4 điểm mạnh cốt lõi. (Chỉ lần lượt 4 gạch đầu dòng) Thứ nhất, phân tách pha UVM chặt chẽ giữa `build_phase()` Top-Down, `connect_phase()` Bottom-Up và khóa cứng topology trước khi chạy. Thứ hai, một nguồn cấu hình duy nhất `allcfg` dùng chung cho EVIP, RGM và Scoreboard giúp tái sử dụng nhanh sang bài kiểm thử 4 cổng. Thứ ba, kiểm chứng kép 11 phân khối độc lập với 64 FIFO chống nghẽn đầu hàng và cơ chế tự tái đồng bộ `l2_pkt_id` đạt 16/16 gói trùng khớp. Và thứ tư, kết thúc mô phỏng an toàn nhờ `wait_test_done()` 3 điều kiện cùng watchdog bảo vệ. Tiếp nối ngay sau đây ở Phần 2, em sẽ áp dụng trực tiếp kiến trúc testbench này để thiết kế và kiểm chứng kịch bản 4 cổng `l2sw_x4ports_test` cùng bằng chứng log và waveform.

### Canva Slide 37 — Thank you
Em xin chân thành cảm ơn thầy và các bạn đã theo dõi toàn bộ Phần 1 về kiến trúc kiểm chứng UVM của L2SW8G. Tiếp theo em xin mời thầy và các bạn chuyển sang Phần 2 (kịch bản 4 cổng `l2sw_x4ports_test`) hoặc đặt câu hỏi trao đổi ạ.
