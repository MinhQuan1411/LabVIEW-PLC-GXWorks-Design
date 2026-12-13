# LabVIEW ⇄ PLC Mitsubishi qua MX OPC Server – Bài thiết kế giao diện giám sát (Buổi 5)

Bài thực hành **Thiết kế đồ hoạ / giao diện giám sát (Buổi 5)**. Nội dung là kết nối giao diện **LabVIEW** với **PLC Mitsubishi** (chương trình viết bằng **GX Works2**) thông qua **Mitsubishi MX OPC Server 6**. LabVIEW đọc và ghi trực tiếp các vùng nhớ của PLC: bit nội **M0, M1**, ngõ ra **Y0, Y1** và thanh ghi dữ liệu **D0**. Nhờ vậy có thể điều khiển và giám sát PLC từ máy tính, kể cả PLC chạy giả lập trên GX Simulator.

---

## 👥 Sinh viên thực hiện

| STT | Họ và tên | GitHub |
|:-:|---|---|
| 1 | Lại Đỗ Minh Quân | [@MinhQuan1411](https://github.com/MinhQuan1411) |
| 2 | Nguyễn Vũ Thanh | [@JustStarbon112](https://github.com/JustStarbon112) |
| 3 | Hồ Ấn Triệu | [@HoAnTrieu](https://github.com/HoAnTrieu) |
| 4 | Nguyễn Thị Thủy Tiên | [@ohgum998-max](https://github.com/ohgum998-max) |

## 1. Kiến trúc

```mermaid
flowchart LR
    subgraph LV["🧩 LabVIEW 2022 Q3"]
        VI["Untitled 1.vi<br/>Front Panel: nút · đèn · ô số"]
        SVAR["Shared Variables (Network)<br/>bind tới OPC1\Dev16\tag_…"]
        LIB["Untitled Library 1.lvlib<br/>OPC1 + 5 tag"]
    end
    subgraph OPC["🔗 MX OPC Server 6"]
        SRV["ProgID Mitsubishi.MXOPC.6<br/>localhost · thiết bị Dev16<br/>MXConfigurator"]
    end
    subgraph PLCG["🏭 PLC Mitsubishi"]
        GX["GX Works2 · plc.gxw (MAIN)<br/>M0 · M1 · Y0 · Y1 · D0<br/>thật hoặc GX Simulator"]
    end
    VI <--> SVAR
    LIB --- SVAR
    SVAR <-->|"Shared OPC"| SRV
    SRV <-->|"MX Component"| GX

    classDef input fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px,color:#0D47A1
    classDef ctrl fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B5E20
    classDef comm fill:#FFF8E1,stroke:#F9A825,stroke-width:2px,color:#E65100
    classDef proc fill:#EDE7F6,stroke:#5E35B1,stroke-width:2px,color:#311B92
    classDef store fill:#E0F7FA,stroke:#00ACC1,stroke-width:2px,color:#006064
    classDef out fill:#FFEBEE,stroke:#E53935,stroke-width:2px,color:#B71C1C
    class VI input
    class SVAR,LIB proc
    class SRV comm
    class GX ctrl
    style LV fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:5 3,color:#334155
    style OPC fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:5 3,color:#334155
    style PLCG fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:5 3,color:#334155
```

<sub>🟦 Đầu vào / cảm biến · 🟩 Vi điều khiển / bộ điều khiển · 🟨 Truyền thông · 🟪 Xử lý / AI · 🩵 Lưu trữ / Cloud · 🟥 Đầu ra / cơ cấu chấp hành</sub>

| Tag LabVIEW | Đường dẫn OPC | Vùng nhớ PLC | Kiểu dữ liệu |
|---|---|---|---|
| `tag_M0` | `OPC1\Dev16\tag_M0` | M0, rơ-le nội | Boolean |
| `tag_M1` | `OPC1\Dev16\tag_M1` | M1, rơ-le nội | Boolean |
| `tag_Y0` | `OPC1\Dev16\tag_Y0` | Y0, ngõ ra | Boolean |
| `tag_Y1` | `OPC1\Dev16\tag_Y1` | Y1, ngõ ra | Boolean |
| `tag_D0` | `OPC1\Dev16\tag_D0` | D0, thanh ghi dữ liệu | Số |

Theo tên vùng nhớ: M0/M1 thường đóng vai trò nút điều khiển từ giao diện (ví dụ Start/Stop), Y0/Y1 là trạng thái ngõ ra hiển thị bằng đèn, còn D0 là giá trị số đọc hoặc ghi (ví dụ đặt thời gian hay bộ đếm).

### Cấu hình các thành phần (đọc từ file project)
- **Shared Variable** loại *Network*, quyền **read/write**, bật bộ đệm (buffer 50), được **bind vào I/O Server OPC1**. Biến được publish trên máy có IP `192.168.44.1`, nên một máy LabVIEW khác trong mạng LAN cũng truy cập được.
- **I/O Server OPC1**: client OPC kiểu *Asynchronous*, server `Mitsubishi.MXOPC.6` chạy *Out of Proc* trên `localhost`, có tham số tần suất cập nhật và tần suất kết nối lại.
- **MX OPC Configurator** (`MXConfigurator.mdb`): khai báo thiết bị **Dev16**, gồm loại CPU, đường truyền Ethernet/Serial, số trạm, thời gian chờ.
- **GX Works2** (`plc.gxw`): project có chương trình `MAIN` (POU, task, nhãn, gán thiết bị), dùng bộ vùng nhớ của dòng Q/L (X, Y, M, L, B, D, W, R, ZR…).

## 2. Cấu trúc thư mục

| Đường dẫn | Nội dung |
|---|---|
| `labview/Untitled Project 1.lvproj` | Project LabVIEW (mở file này trước) |
| `labview/Untitled 1.vi` | VI giao diện điều khiển/giám sát |
| `labview/Untitled Library 1.lvlib` | Thư viện chứa I/O Server OPC1 và 5 Shared Variable |
| `plc/plc.gxw` | Project GX Works2 (chương trình ladder `MAIN`) |
| `opc/MXConfigurator.mdb` | Cấu hình thiết bị của Mitsubishi MX OPC Server |

Đã bỏ các file tạm và file khoá: `*.ldb` (khoá Access), `*.~db` (bản sao lưu tạm), `*.lvlps`, `*.aliases` (LabVIEW tự sinh lại).

## 3. Phần mềm cần có
- **LabVIEW 2022 Q3** (hoặc mới hơn) kèm module **LabVIEW DSC** (Datalogging and Supervisory Control), cần cho I/O Server OPC và bind Shared Variable.
- **Mitsubishi MX OPC Server 6** (kèm MX Component).
- **GX Works2**, và **GX Simulator2** nếu không có PLC thật.

## 4. Cách chạy
1. Mở `plc/plc.gxw` bằng GX Works2, ghi chương trình xuống PLC (hoặc *Debug → Start Simulation*).
2. Mở **MX OPC Configurator** và nạp `opc/MXConfigurator.mdb`. Kiểm tra thiết bị `Dev16` (loại CPU, cổng kết nối hoặc mô phỏng) cho khớp với PLC, rồi chạy MX OPC Server.
3. Mở `labview/Untitled Project 1.lvproj`. Nhấp phải vào `Untitled Library 1.lvlib` → **Deploy All** để triển khai OPC1 và các Shared Variable.
4. Mở `Untitled 1.vi` và bấm **Run**. Bấm nút trên giao diện, quan sát M0/M1 thay đổi trong PLC và đèn Y0/Y1, giá trị D0 cập nhật lại.

> Nếu biến báo lỗi kết nối, kiểm tra IP trong đường dẫn biến (`\\192.168.44.1\…`). Thay bằng `localhost` hoặc IP máy đang chạy LabVIEW.

## 5. Ưu điểm
- Dùng **OPC**, giao thức chuẩn công nghiệp. LabVIEW không phụ thuộc vào giao thức riêng của PLC, và có thể đổi sang PLC hãng khác chỉ bằng cách đổi OPC server.
- **Shared Variable bind trực tiếp** vào tag OPC, nên gần như không phải lập trình giao tiếp: kéo biến vào Front Panel là đọc/ghi được.
- Biến kiểu Network kèm bộ đệm, có thể chia sẻ cho nhiều máy trong LAN làm giám sát từ xa.
- Thử được hoàn toàn bằng **GX Simulator**, không cần phần cứng.

## 6. Nhược điểm / hạn chế
1. **Tên file mặc định** ("Untitled Project 1", "Untitled 1.vi", "Untitled Library 1"), không thể hiện nội dung. Thư mục gốc không có tài liệu mô tả ladder và giao diện.
2. Đường dẫn biến **ghi cứng IP `192.168.44.1`**, nên lỗi kết nối khi đổi máy hoặc đổi mạng.
3. Phụ thuộc nhiều phần mềm có bản quyền: LabVIEW, module DSC, MX OPC Server, GX Works2.
4. **OPC DA (cổ điển) dựa trên DCOM**: cấu hình bảo mật phức tạp khi chạy qua mạng, đã bị thay thế bởi OPC UA.
5. Chỉ có 5 tag, chưa có cảnh báo (alarm), ghi lịch sử (logging), phân quyền người dùng hay xử lý mất kết nối.
6. Không có ảnh chụp giao diện hoặc ladder trong repo. Muốn xem nội dung phải có đủ phần mềm.
7. File `.vi` và `.gxw` là định dạng nhị phân: không xem được thay đổi bằng git diff và khó review.

## 7. Hướng khắc phục & tối ưu
- Đặt lại tên có ý nghĩa (ví dụ `PLC_Monitor.lvproj`, `HMI_Main.vi`, `PLC_Tags.lvlib`). Thêm ảnh chụp Front Panel và ladder vào thư mục `docs/`. Lưu ý đổi tên ngay trong LabVIEW (*Save As*) để không gãy liên kết giữa các file.
- Dùng `localhost` hoặc alias trong file `.aliases` thay cho IP cứng.
- Chuyển sang **OPC UA** (MX OPC UA hoặc module OPC UA của LabVIEW), hoặc giao tiếp trực tiếp **MC Protocol/SLMP qua Ethernet** để bỏ phụ thuộc DCOM.
- Bổ sung **alarm & event, ghi lịch sử bằng Citadel/CSV, biểu đồ xu hướng (trend)**, kiểm tra chất lượng tag (*quality*) và tự kết nối lại khi mất kết nối.
- Viết theo kiến trúc **State Machine** hoặc **Producer–Consumer**, có xử lý lỗi. Xuất ladder ra PDF hoặc CSV để đọc được trên GitHub.

## 🔐 Lỗ hổng còn tồn tại & hướng khắc phục (dành cho người tải về sử dụng)

> Đánh giá tĩnh mã nguồn ngày 13/12/2026. Dự án phục vụ **học tập**, chưa được kiểm thử bảo mật để dùng trong môi trường thật. Nếu tải về sử dụng, hãy đọc bảng dưới và khắc phục các mục 🔴 trước khi triển khai.

| # | Lỗ hổng | Vị trí | Mức | Rủi ro | Cách khắc phục |
|:-:|---|---|:-:|---|---|
| 1 | OPC DA dựa trên DCOM, không mã hoá | MX OPC Server ⇄ `labview/Untitled Library 1.lvlib`, `opc/MXConfigurator.mdb` | 🔴 Cao | Cấu hình DCOM qua mạng thường phải nới lỏng quyền Windows → máy khác trong mạng có thể đọc/ghi tag PLC | Chạy LabVIEW và MX OPC Server trên cùng một máy; nếu cần qua mạng, dùng OPC UA có Security Policy và tài khoản |
| 2 | Chưa có dừng khẩn cấp và xử lý mất kết nối | `plc/plc.gxw` + VI | 🔴 Cao | Mất kết nối OPC khi ngõ ra đang ON thì PLC giữ nguyên trạng thái | Thêm watchdog/heartbeat trong PLC: mất tín hiệu quá N giây thì tắt ngõ ra; nút E-STOP nối cứng |
| 3 | Giao diện LabVIEW ghi trực tiếp ngõ ra PLC, không phân quyền | `labview/Untitled 1.vi` (5 tag) | 🟠 Trung bình | Ai ngồi trước máy HMI đều thao tác được; không có xác nhận trước lệnh quan trọng | Thêm đăng nhập/phân quyền (NI DSC User Accounts), hộp xác nhận, ghi log thao tác |
| 4 | File nhị phân `.vi`/`.gxw` không review được | toàn repo | 🟡 Thấp | Khó phát hiện thay đổi bất thường khi tải bản từ nguồn khác | Chỉ mở file từ repo gốc; kiểm tra bằng LabVIEW Compare / GX Works2 Verify |

### ✅ Checklist trước khi chạy

- [ ] Chạy thử với GX Simulator trước khi nối PLC thật.
- [ ] Không mở DCOM ra mạng chung.

---
*Bài thực hành Thiết kế đồ hoạ – Buổi 5 · LabVIEW 2022 Q3 (DSC), Mitsubishi MX OPC Server 6, GX Works2.*
