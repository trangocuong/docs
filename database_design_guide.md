# Hướng Dẫn Thiết Kế Database — Từ Cơ Bản đến Chuyên Nghiệp

## Phần 1: Bài Học — Tại Sao App Chuyên Nghiệp Có Nhiều Bảng?

### 1.1. Vấn đề của bảng "gộp chung" (Denormalized)

Hệ thống hiện tại của bạn có cấu trúc:

```mermaid
erDiagram
    LotStatistics_V2 ||--o{ ErrorLogs_V2 : "1 Lot → N serial lỗi"
    LotStatistics_V2 {
        int ID PK
        string LotNo
        string StepSeq
        string EqpId
        int ReworkCnt
        string RecycleLotId
        string Product
        string AssyLineId
        string FabSite
        string LotOther
        string Tier
        string OptCode
        string PartName
        int TkInQty
        int LossQty
        int TkOutQty
        int MappingStatus
        int TransferStatus
        string MappingBy
        datetime MappingAt
        string ReceiveBy
        datetime ReceiveAt
        string TransferBy
        datetime TransferAt
        int TotalSentToRepairQty
    }
    ErrorLogs_V2 {
        string LotNo
        string StepSeq
        string EqpId
        int ReworkCnt
        string RecycleLotId
        string SerialNumber
        string ErrorCode
        string MappingAction
        string MappingComment
        string SavedImageName
        string Result_Mapping
        string Result_XRay
        string Result_Scope
        string Result_LCR
        string Result_LogCheck
    }
```

**Vấn đề cụ thể hiện tại:**

| # | Vấn đề | Ví dụ cụ thể |
|---|--------|---------------|
| 1 | **Không có FK thực** | `ErrorLogs_V2` join với `LotStatistics_V2` bằng 4 cột (`LotNo+StepSeq+EqpId+ReworkCnt`) thay vì 1 FK đơn giản |
| 2 | **Dữ liệu lặp ở ErrorLogs** | `RecycleLotId`, `LotNo`, `StepSeq`, `EqpId`, `ReworkCnt` lặp lại cho mỗi serial lỗi |
| 3 | **ErrorCode lặp** | Mỗi serial lưu text `"COMP BREAKAGE"` → nếu đổi tên phải update hàng triệu dòng |
| 4 | **Log hành động mất** | Ai nhận hàng? Khi nào chuyển? Chỉ lưu dòng cuối cùng (`MappingBy`, `TransferBy`), mất lịch sử |
| 5 | **PartNameMapping đã tốt** ✅ | 700+ mã PNxxxx cho tổ hợp Product+Fab+Tier+Opt — đã là normalization! |

---

### 1.2. Chuẩn hóa Database (Normalization) — Giải thích đơn giản

> [!TIP]
> **Quy tắc vàng:** Mỗi bảng chỉ lưu **một loại thực thể** (entity). Nếu 1 cột bị lặp lại nhiều lần → tách ra bảng riêng!

#### 1NF — Không có ô chứa nhiều giá trị

**App của bạn đã đạt 1NF rồi** ✅ — NinjaCollector insert mỗi chip 1 dòng riêng (`foreach chip → INSERT`), không gộp nhiều ErrorCode vào 1 ô.

Ví dụ về vi phạm 1NF (KHÔNG phải app bạn, chỉ để minh họa lý thuyết):
```
❌ Thiết kế sai: 1 dòng lot gộp tất cả lỗi
   LotNo="H0R..." | AllErrors="COMP BREAKAGE, CHIP MISSING, TAB SHORT"

✅ Thiết kế đúng (giống app bạn): mỗi serial lỗi 1 dòng riêng
   LotNo="H0R..." | Serial="ABC001" | ErrorCode="COMP BREAKAGE"
   LotNo="H0R..." | Serial="ABC002" | ErrorCode="CHIP MISSING"
```

> **Lưu ý:** Bảng `AppConfig` có lưu comma-separated (`"Pass,Fail,..."`) nhưng đó là **cấu hình dropdown**, không phải data sản xuất, nên hoàn toàn OK.

#### 2NF — Mọi cột phụ thuộc vào TOÀN BỘ Primary Key

**Ví dụ vi phạm 2NF (từ `ErrorLogs_V2`):**
```
ErrorLogs_V2 dùng composite key: (LotNo + StepSeq + EqpId + ReworkCnt + SerialNumber)

❌ Cột RecycleLotId chỉ phụ thuộc vào (LotNo+StepSeq+EqpId+ReworkCnt),
   KHÔNG phụ thuộc vào SerialNumber → vi phạm 2NF
✅ ĐÚNG: RecycleLotId thuộc về bảng cha (LotStatistics), không lặp ở bảng con
```
→ Giải pháp: dùng 1 FK `LotStatisticsId` (số INT) thay vì lặp 4 cột + RecycleLotId ở mỗi dòng serial.

#### 3NF — Không phụ thuộc bắc cầu

**ErrorCode đã là mã số gọn** (VD: `4102`, `4203` — từ EDB SCRAP_CODE), không phải text dài → **không cần tách ErrorCodes**.

Chỗ text lặp thực sự là **dropdown mapping results** trong `AppConfig`:
```
Result_XRay = "TAB FOREIGN MATERIAL"  ← text dài, lặp hàng nghìn lần
Result_XRay = "COMP BREAKAGE"         ← cùng text ở nhiều serial

→ CÓ THỂ tối ưu: bảng MappingResults { Id, Name, Category }
  ErrorLogs chỉ lưu ResultId thay text
→ NHƯNG: lợi ích nhỏ, trừ khi DB đã >1 triệu dòng
```

> [!NOTE]
> Với quy mô hiện tại, việc lưu text trực tiếp cho Result_XRay, Result_Scope... **vẫn OK**. Chỉ cần tách khi DB thật sự lớn và bạn muốn report/group theo loại lỗi.

> [!TIP]
> **Về Product/FabSite/Tier/OptCode:** Đây là 4 biến **độc lập**, cùng 1 Product có thể có nhiều FabSite, Tier, OptCode khác nhau → tạo thành **tổ hợp** (không phải quan hệ phụ thuộc). Bảng `PartNameMapping` (700+ mã PNxxxx) mà bạn đã tạo **chính là giải pháp lookup đúng** cho vấn đề này — mỗi tổ hợp duy nhất có 1 mã PN riêng. Đây đã là một dạng normalization!

---

### 1.3. Khi nào KHÔNG cần chuẩn hóa triệt để?

> [!IMPORTANT]
> **Denormalization có chủ đích** là kỹ thuật hợp lệ khi:
> - Hệ thống chủ yếu ĐỌC (read-heavy), hiếm khi GHI
> - Tốc độ query quan trọng hơn tiết kiệm dung lượng
> - Dữ liệu ít thay đổi (Product, FabSite hiếm khi đổi tên)

Hệ thống của bạn thuộc loại **write-once, read-many** (NinjaCollector ghi 1 lần, AnalysisMDL đọc nhiều lần). Nên **không cần chuẩn hóa quá mức** (đến 5NF), nhưng nên chuẩn hóa đến **3NF cho các bảng lookup** để dễ bảo trì.

---

## Phần 2: Đề Xuất Thiết Kế Database Mới

### 2.1. Sơ Đồ Tổng Quan

```mermaid
erDiagram
    PartNameMapping ||--o{ LotStatistics : "1 PN → N Lots"
    LotStatistics ||--o{ ErrorLogs : "1 Lot → N Serial lỗi"
    LotStatistics ||--o{ TransferHistory : "1 Lot → N lần chuyển"
    Users ||--o{ TransferHistory : "User thực hiện"
    
    PartNameMapping {
        int Id PK
        string MappingKey UK
        string PNCode UK
    }

    LotStatistics {
        int Id PK
        string LotNo
        string StepSeq
        string EqpId
        int ReworkCnt
        string RecycleLotId UK
        int PartNameId FK
        string Product
        string FabSite
        string Tier
        string OptCode
        int MappingStatus
        int TransferStatus
    }

    ErrorLogs {
        int Id PK
        int LotStatisticsId FK
        string SerialNumber
        string ErrorCode
        string MappingAction
        string MappingComment
    }

    TransferHistory {
        int Id PK
        int LotStatisticsId FK
        int FromStatus
        int ToStatus
        string ActionBy
        datetime ActionAt
    }

    Users {
        string UserID PK
        string UserName
        int Role
        bit IsActive
    }
```

### 2.2. So Sánh Cũ vs Mới

| Khía cạnh | Schema Cũ (hiện tại) | Schema Mới (đề xuất) |
|-----------|----------------------|----------------------|
| **Số bảng chính** | 2 (`LotStatistics_V2`, `ErrorLogs_V2`) | 4 (`LotStatistics`, `ErrorLogs`, `TransferHistory` + `PartNameMapping` giữ) |
| **Join ErrorLogs→Lot** | 4 cột composite key | 1 cột FK `LotStatisticsId` |
| **ErrorCode** | Mã số gốc từ EDB (giữ nguyên) | Giữ nguyên — đã là số gọn (4102, 4203) |
| **Product combo** | `PartNameMapping` 700+ mã | Giữ nguyên — đã là normalization |
| **Lịch sử giao nhận** | Ghi đè (`MappingBy`, `TransferBy`) | Append-only `TransferHistory` — không mất log |

### 2.3. Chi Tiết Từng Bảng Mới

---

#### 🟢 `PartNameMapping` — Giữ nguyên + nâng cấp nhẹ

**Bảng này bạn đã thiết kế đúng!** 700+ mã PNxxxx, mỗi mã đại diện 1 tổ hợp duy nhất (Product+Fab+Tier+Opt). Đề xuất nâng cấp nhỏ: thêm cột tách nhỏ để query/filter nhanh hơn.

```sql
CREATE TABLE PartNameMapping (
    Id          INT IDENTITY(1,1) PRIMARY KEY,
    MappingKey  NVARCHAR(500) NOT NULL UNIQUE,  -- key tổ hợp gốc
    PNCode      NVARCHAR(20)  NOT NULL UNIQUE,  -- PN0001, PN0002...
    Product     NVARCHAR(100),  -- Thêm: tách ra để query/filter riêng
    FabSite     NVARCHAR(50),   -- Thêm: filter theo nhà máy
    Tier        NVARCHAR(50),   -- Thêm: filter theo tier
    OptCode     NVARCHAR(50),   -- Thêm: filter theo opt
    CreatedAt   DATETIME DEFAULT GETDATE()
);
```

**Lợi ích:** Lot chỉ lưu `PartNameId` (FK), khi cần filter "tất cả lot có FabSite=X" → query bảng nhỏ `PartNameMapping` thay vì scan toàn bộ `LotStatistics`.


---

#### 🟡 `TransferHistory` — Bảng nhật ký giao nhận (Audit Trail)

**Tại sao thêm?** Hiện tại `MappingBy`, `TransferBy` bị **ghi đè** mỗi lần cập nhật → mất toàn bộ lịch sử. `TransferHistory` **chỉ thêm, không sửa** (append-only).

```sql
CREATE TABLE TransferHistory (
    Id              INT IDENTITY(1,1) PRIMARY KEY,
    LotStatisticsId INT NOT NULL REFERENCES LotStatistics(Id),
    FromStatus      INT NOT NULL,   -- trạng thái trước
    ToStatus        INT NOT NULL,   -- trạng thái sau
    ActionBy        NVARCHAR(50),   -- UserID
    ActionAt        DATETIME DEFAULT GETDATE(),
    Note            NVARCHAR(500)
);

-- Index: xem lịch sử 1 lot
CREATE INDEX IX_TransferHistory_LotId ON TransferHistory(LotStatisticsId);
```

**Ví dụ query:** "Lot H0RUUV2610 ai nhận? Ai chuyển? Bao lâu từ khi bấm Mapping đến khi Repair nhận?"
```sql
SELECT * FROM TransferHistory WHERE LotStatisticsId = 123 ORDER BY ActionAt
```

---

#### 🔵 `LotStatistics` — Bảng lot chính (Giữ nguyên + FK)

Giữ hầu hết cấu trúc cũ, chỉ thay đổi:
- `PartName` text → `PartNameId` FK (vào bảng `PartNameMapping` đã có)
- Thêm `FOREIGN KEY` constraint thực sự
- Bỏ `MappingBy/At`, `ReceiveBy/At`, `TransferBy/At` → chuyển sang `TransferHistory`
- Giữ nguyên `Product`, `FabSite`, `Tier`, `OptCode` vì chúng là data gốc từ Oracle

```sql
CREATE TABLE LotStatistics (
    Id                    INT IDENTITY(1,1) PRIMARY KEY,
    LotNo                 NVARCHAR(100) NOT NULL,
    StepSeq               NVARCHAR(10)  NOT NULL,
    EqpId                 NVARCHAR(50)  NOT NULL,
    ReworkCnt             INT DEFAULT 0,
    RecycleLotId          NVARCHAR(100),
    PartNameId            INT REFERENCES PartNameMapping(Id),  -- FK vào bảng đã có
    Product               NVARCHAR(100),  -- giữ data gốc từ Oracle
    FabSite               NVARCHAR(50),
    Tier                  NVARCHAR(50),
    OptCode               NVARCHAR(50),
    AssyLineId            NVARCHAR(50),
    LotOther              NVARCHAR(50),
    TkInQty               INT DEFAULT 0,
    LossQty               INT DEFAULT 0,
    TkOutQty              INT DEFAULT 0,
    TkInTime              DATETIME,
    TkOutTime             DATETIME NOT NULL,
    PreTkOutTime          DATETIME,
    EventTime             DATETIME,
    MappingStatus         INT DEFAULT 0,
    TransferStatus        INT DEFAULT 0,
    TotalSentToRepairQty  INT DEFAULT 0,
    CreatedAt             DATETIME DEFAULT GETDATE(),

    CONSTRAINT UQ_Lot UNIQUE (LotNo, StepSeq, EqpId, ReworkCnt, TkOutTime)
);

CREATE INDEX IX_Lot_RecycleLotId ON LotStatistics(RecycleLotId);
CREATE INDEX IX_Lot_TkOutTime    ON LotStatistics(TkOutTime);
CREATE INDEX IX_Lot_Transfer     ON LotStatistics(TransferStatus, MappingStatus);
```

---

#### 🔵 `ErrorLogs` — Bảng serial lỗi (FK đơn giản)

Thay đổi lớn nhất: thay 4 cột composite key bằng 1 FK `LotStatisticsId`.

```sql
CREATE TABLE ErrorLogs (
    Id              INT IDENTITY(1,1) PRIMARY KEY,
    LotStatisticsId INT NOT NULL REFERENCES LotStatistics(Id),  -- 1 FK thay 4 cột
    RecycleLotId    NVARCHAR(100),                              -- giữ lại cho query nhanh
    SerialNumber    NVARCHAR(100) NOT NULL,
    ErrorCodeId     INT REFERENCES ErrorCodes(Id),              -- FK thay text
    Descript        NVARCHAR(500),
    LogTime         DATETIME,
    Result_Mapping  NVARCHAR(100),
    Result_XRay     NVARCHAR(100),
    Result_Scope    NVARCHAR(100),
    Result_LCR      NVARCHAR(100),
    Result_LogCheck NVARCHAR(100),
    MappingAction   NVARCHAR(100),
    MappingComment  NVARCHAR(MAX),
    SavedImageName  NVARCHAR(256),
    
    CONSTRAINT UQ_ErrorLog UNIQUE (LotStatisticsId, SerialNumber)
);

CREATE INDEX IX_ErrorLog_RecycleLotId ON ErrorLogs(RecycleLotId);
CREATE INDEX IX_ErrorLog_MappingAction ON ErrorLogs(MappingAction);
```

---

## Phần 3: Lộ Trình Nâng Cấp (Không Phá Hệ Thống Cũ)

> [!CAUTION]
> **KHÔNG** nên đại tu database một lần! Dữ liệu production đang chạy. Làm theo từng bước nhỏ.

### Giai đoạn 1 — Thêm bảng Lookup (An toàn, không ảnh hưởng code cũ)
1. Tạo bảng `Products` + `ErrorCodes`
2. Populate dữ liệu từ bảng cũ bằng `INSERT ... SELECT DISTINCT`
3. Thêm cột `ProductId`, `ErrorCodeId` vào bảng cũ (nullable)
4. Viết script auto-fill FK cho data cũ

### Giai đoạn 2 — Thêm TransferHistory (Append-only, an toàn)
1. Tạo bảng `TransferHistory`
2. Sửa code C# để ghi log mỗi khi `TransferStatus` thay đổi
3. Giữ cột cũ (`MappingBy`, `TransferBy`) song song, không xóa ngay

### Giai đoạn 3 — Cleanup khi viết lại App (MVVM)
1. Khi viết lại app mới → dùng schema mới hoàn toàn
2. Migration script chuyển data cũ → schema mới
3. Xóa bảng `_V2` cũ sau khi verify đã migration thành công

---

## Phần 4: Tổng Kết Phản Hồi 6 Vấn Đề

| # | Vấn đề | Phản hồi của bạn | Khuyến nghị |
|---|--------|-------------------|-------------|
| 1 | SQL Injection 🔴 | Cần fix | **Ưu tiên số 1.** Chỉ cần thay string interpolation → `SqlParameter`. Không cần viết lại app, sửa chỗ `LoadData()` là đủ. Ước tính: 30 phút. |
| 2 | UI Blocking 🟡 | Chờ viết lại app | ✅ OK. Khi viết lại dùng `async/await` + MVVM sẽ giải quyết tự nhiên. |
| 3 | No MVVM 🟡 | Cần hướng dẫn | Tôi có thể tạo **bài học MVVM cơ bản** dành riêng cho WPF, kèm ví dụ từ chính code AnalysisMDL. Hãy yêu cầu khi sẵn sàng. |
| 4 | Hardcoded Key/IV 🟡 | Build DLL C++/native | ✅ Hướng đi đúng. Lưu key trong native DLL + obfuscation sẽ khó reverse hơn nhiều. |
| 5 | Duplicate ParseBarcode 🟢 | Sẽ tách khi viết lại | ✅ OK. Khi viết lại → đặt trong 1 static class `BarcodeParser.cs` dùng chung. |
| 6 | No Connection Pooling 🟢 | Giống hướng #4 | ADO.NET default pool thực ra **đã đủ tốt** cho quy mô hiện tại. Chỉ cần tune nếu >50 concurrent users. |

> [!TIP]
> **Về SQL Injection (#1):** Dù để viết lại app sau, vẫn nên fix ngay vì đây là lỗ hổng bảo mật **đang active**. Tôi có thể giúp sửa nhanh chỉ phần `LoadData()` mà không ảnh hưởng gì khác.
