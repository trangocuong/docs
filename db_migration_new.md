# Tạo Database Mới + Migration Data Cũ

## 1. Kế Hoạch Tổng Quan

```mermaid
graph LR
    OldDB["🔴 ProductionDB (cũ)\nLotStatistics_V2\nErrorLogs_V2\n+ 5 bảng phụ"] 
    NewDB["🟢 ProductionDB_V3 (mới)\n8 bảng gọn gàng\nFK + Index"]
    Script["📜 Migration Script\nSELECT → INSERT\nTrong 1 Transaction"]
    
    OldDB -->|"Step 2: Copy data"| Script
    Script -->|"Step 3: Verify"| NewDB
    
    style OldDB fill:#F44336,color:white
    style NewDB fill:#4CAF50,color:white
    style Script fill:#FF9800,color:white
```

> [!IMPORTANT]
> **An toàn 100%:** Tạo DB MỚI hoàn toàn, **KHÔNG sửa DB cũ**. App cũ vẫn chạy bình thường. Khi nào app mới (MVVM) sẵn sàng thì đổi connection string.

---

## 2. Script Tạo Database Mới

```sql
-- =====================================================
-- BƯỚC 1: TẠO DATABASE MỚI
-- =====================================================
CREATE DATABASE ProductionDB_V3;
GO
USE ProductionDB_V3;
GO

-- =====================================================
-- BƯỚC 2: BẢNG LOOKUP (Tạo trước, vì các bảng khác FK vào)
-- =====================================================

-- 2A. PartNameMapping (giữ nguyên từ DB cũ — 700+ mã PNxxxx)
CREATE TABLE PartNameMapping (
    Id         INT IDENTITY(1,1) PRIMARY KEY,
    MappingKey NVARCHAR(500) NOT NULL UNIQUE,
    PNCode     NVARCHAR(20)  NOT NULL UNIQUE,
    CreatedAt  DATETIME DEFAULT GETDATE()
);

-- 2B. Users (nâng cấp từ Users_New)
CREATE TABLE Users (
    UserID      NVARCHAR(50) PRIMARY KEY,
    UserName    NVARCHAR(100),
    PasswordHash NVARCHAR(256) NOT NULL,
    Role        INT DEFAULT 1,     -- 0=Viewer, 1=OP, 3=Repair, 9=Admin
    IsActive    BIT DEFAULT 1,
    CreatedAt   DATETIME DEFAULT GETDATE(),
    LastLoginAt DATETIME           -- Thêm: theo dõi lần login cuối
);

-- =====================================================
-- BƯỚC 3: BẢNG CHÍNH
-- =====================================================

-- 3A. LotStatistics — Bảng lot (giữ nguyên data gốc + FK)
CREATE TABLE LotStatistics (
    Id                    INT IDENTITY(1,1) PRIMARY KEY,
    LotNo                 NVARCHAR(100) NOT NULL,
    StepSeq               NVARCHAR(10)  NOT NULL,       -- M050 / M055
    EqpId                 NVARCHAR(50)  NOT NULL,
    ReworkCnt             INT DEFAULT 0,
    RecycleLotId          NVARCHAR(100),
    PartNameId            INT NULL REFERENCES PartNameMapping(Id),
    Product               NVARCHAR(100),                -- data gốc từ Oracle
    FabSite               NVARCHAR(50),
    Tier                  NVARCHAR(50),
    OptCode               NVARCHAR(50),
    AssyLineId            NVARCHAR(50),
    LotOther              NVARCHAR(50),                 -- "MIX" hoặc vendor
    TkInQty               INT DEFAULT 0,
    LossQty               INT DEFAULT 0,
    TkOutQty              INT DEFAULT 0,
    TkInTime              DATETIME,
    TkOutTime             DATETIME NOT NULL,
    PreTkOutTime          DATETIME,
    EventTime             DATETIME,
    MappingStatus         INT DEFAULT 0,                -- 0=Chưa, 1=Xong, 2=Đang
    TransferStatus        INT DEFAULT 0,                -- 0→1→2→3
    MainAction            NVARCHAR(100),
    TotalSentToRepairQty  INT DEFAULT 0,
    CreatedAt             DATETIME DEFAULT GETDATE(),

    CONSTRAINT UQ_LotStatistics UNIQUE (LotNo, StepSeq, EqpId, ReworkCnt, TkOutTime)
);

CREATE INDEX IX_Lot_RecycleLotId  ON LotStatistics(RecycleLotId);
CREATE INDEX IX_Lot_TkOutTime     ON LotStatistics(TkOutTime);
CREATE INDEX IX_Lot_Status        ON LotStatistics(TransferStatus, MappingStatus);
CREATE INDEX IX_Lot_StepSeq       ON LotStatistics(StepSeq, TkOutTime);

-- 3B. ErrorLogs — Serial lỗi (1 FK thay 4 cột composite!)
CREATE TABLE ErrorLogs (
    Id              INT IDENTITY(1,1) PRIMARY KEY,
    LotStatisticsId INT NOT NULL REFERENCES LotStatistics(Id),
    RecycleLotId    NVARCHAR(100),                     -- Giữ lại cho query nhanh
    SerialNumber    NVARCHAR(100) NOT NULL,
    ErrorCode       NVARCHAR(100),                     -- Mã số gốc từ EDB (4102, 4203...)
    Descript        NVARCHAR(500),
    LogTime         DATETIME,
    Result_Mapping  NVARCHAR(100),
    Result_XRay     NVARCHAR(200),
    Result_Scope    NVARCHAR(200),
    Result_LCR      NVARCHAR(100),
    Result_LogCheck NVARCHAR(100),
    MappingAction   NVARCHAR(100),
    MappingComment  NVARCHAR(MAX),
    SavedImageName  NVARCHAR(256),

    CONSTRAINT UQ_ErrorLogs UNIQUE (LotStatisticsId, SerialNumber)
);

CREATE INDEX IX_ErrorLog_RecycleLotId  ON ErrorLogs(RecycleLotId);
CREATE INDEX IX_ErrorLog_MappingAction ON ErrorLogs(MappingAction)
    WHERE MappingAction IS NOT NULL;

-- =====================================================
-- BƯỚC 4: BẢNG AUDIT + HỆ THỐNG
-- =====================================================

-- 4A. TransferHistory — Nhật ký giao nhận (append-only, không mất lịch sử!)
CREATE TABLE TransferHistory (
    Id              INT IDENTITY(1,1) PRIMARY KEY,
    LotStatisticsId INT NOT NULL REFERENCES LotStatistics(Id),
    FromStatus      INT NOT NULL,
    ToStatus        INT NOT NULL,
    ActionBy        NVARCHAR(50),
    ActionAt        DATETIME DEFAULT GETDATE(),
    Note            NVARCHAR(500)
);

CREATE INDEX IX_Transfer_LotId ON TransferHistory(LotStatisticsId);

-- 4B. AppConfig — Cấu hình hệ thống
CREATE TABLE AppConfig (
    ConfigKey   NVARCHAR(50) PRIMARY KEY,
    ConfigValue NVARCHAR(MAX),
    Description NVARCHAR(200),             -- Thêm: mô tả để người sau hiểu
    UpdatedAt   DATETIME DEFAULT GETDATE()
);

-- 4C. ProcessedLots — Chống trùng cho NinjaCollector
CREATE TABLE ProcessedLots (
    Id         INT IDENTITY(1,1) PRIMARY KEY,
    LotId      NVARCHAR(100) NOT NULL,
    StepSeq    NVARCHAR(10),
    EqpId      NVARCHAR(50),
    ReworkCnt  INT DEFAULT 0,
    TkOutTime  DATETIME,
    ProcessedAt DATETIME DEFAULT GETDATE(),

    CONSTRAINT UQ_ProcessedLots UNIQUE (LotId, StepSeq, EqpId, ReworkCnt)
);

-- 4D. AppState — Trạng thái hệ thống
CREATE TABLE AppState (
    StateKey    NVARCHAR(50) PRIMARY KEY,
    StateValue  NVARCHAR(MAX),
    UpdatedAt   DATETIME DEFAULT GETDATE()
);

-- =====================================================
-- BƯỚC 5: SEED DATA MẶC ĐỊNH
-- =====================================================

-- Admin user
INSERT INTO Users (UserID, UserName, PasswordHash, Role)
VALUES ('admin', N'Quản trị viên', '240be518fabd2724ddb6f04eeb1da5967448d7e831c08c8fa822809f74c720a9', 9);

-- AppConfig defaults
INSERT INTO AppConfig (ConfigKey, ConfigValue, Description) VALUES
    ('List_Mapping', 'Pass,Fail', N'Dropdown: Kết quả Mapping'),
    ('List_XRay', '-,Pass,TAB FOREIGN MATERIAL,COMP BREAKAGE,CHIP FOREIGN MATERIAL,COMP SHORT,TAB BREAKAGE', N'Dropdown: Kết quả X-Ray'),
    ('List_Scope', '-,Pass,TAB FOREIGN MATERIAL,COMP BREAKAGE,CHIP FOREIGN MATERIAL,COMP SHORT', N'Dropdown: Kết quả Scope'),
    ('List_LCR', '-,MIX CHIP,Pass', N'Dropdown: Kết quả LCR'),
    ('List_LogCheck', 'MIX,-', N'Dropdown: Kết quả Log Check'),
    ('List_HoldReason', N'Lỗi ngoại quan,Lỗi test điện,Sai thông tin,Chờ confirm', N'Dropdown: Lý do giữ hàng'),
    ('List_ActionM050', N'Báo Cảnh Báo,Giữ hàng,Scrap', N'Dropdown: Action M050'),
    ('List_ActionM055', N'Giữ hàng,Scrap', N'Dropdown: Action M055');

-- AppState
INSERT INTO AppState (StateKey, StateValue) VALUES ('LastCheckTime', '2026-01-01 00:00:00');

PRINT N'✅ Database ProductionDB_V3 tạo thành công! (8 bảng)'
GO
```

---

## 3. Script Migration Data Cũ → Mới

> [!CAUTION]
> **CHẠY SCRIPT NÀY SAU KHI ĐÃ TẠO DB MỚI THÀNH CÔNG.**  
> Script sẽ SELECT từ DB cũ → INSERT vào DB mới. DB cũ KHÔNG bị sửa.

```sql
USE ProductionDB_V3;
GO

-- =====================================================
-- MIGRATION: Copy data từ ProductionDB (cũ) sang V3
-- =====================================================
BEGIN TRANSACTION;
BEGIN TRY

    -- 1. MIGRATE PartNameMapping (700+ mã PNxxxx)
    INSERT INTO PartNameMapping (MappingKey, PNCode)
    SELECT MappingKey, PNCode
    FROM ProductionDB.dbo.PartNameMapping;

    PRINT N'✅ PartNameMapping: ' + CAST(@@ROWCOUNT AS NVARCHAR) + N' records';

    -- 2. MIGRATE Users
    INSERT INTO Users (UserID, UserName, PasswordHash, Role, IsActive, CreatedAt)
    SELECT UserID, UserName, Password, Role, IsActive, CreatedAt
    FROM ProductionDB.dbo.Users_New
    WHERE UserID <> 'admin';  -- Admin đã seed ở trên

    PRINT N'✅ Users: ' + CAST(@@ROWCOUNT AS NVARCHAR) + N' records';

    -- 3. MIGRATE LotStatistics (JOIN PartNameMapping để lấy FK)
    INSERT INTO LotStatistics (
        LotNo, StepSeq, EqpId, ReworkCnt, RecycleLotId,
        PartNameId, Product, FabSite, Tier, OptCode,
        AssyLineId, LotOther,
        TkInQty, LossQty, TkOutQty,
        TkInTime, TkOutTime, PreTkOutTime, EventTime,
        MappingStatus, TransferStatus, MainAction, TotalSentToRepairQty
    )
    SELECT 
        ls.LotNo, ls.StepSeq, ls.EqpId, ls.ReworkCnt, ls.RecycleLotId,
        pm.Id,  -- PartNameId FK (match bằng PNCode = PartName)
        ls.Product, ls.FabSite, ls.Tier, ls.OptCode,
        ls.AssyLineId, ls.LotOther,
        ls.TkInQty, ls.LossQty, ls.TkOutQty,
        ls.TkInTime, ls.TkOutTime, ls.PreTkOutTime, ls.EventTime,
        ls.MappingStatus, ls.TransferStatus, ls.MainAction, ls.TotalSentToRepairQty
    FROM ProductionDB.dbo.LotStatistics_V2 ls
    LEFT JOIN PartNameMapping pm ON pm.PNCode = ls.PartName;

    PRINT N'✅ LotStatistics: ' + CAST(@@ROWCOUNT AS NVARCHAR) + N' records';

    -- 4. MIGRATE ErrorLogs (JOIN LotStatistics mới để lấy FK Id)
    INSERT INTO ErrorLogs (
        LotStatisticsId, RecycleLotId, SerialNumber,
        ErrorCode, Descript, LogTime,
        Result_Mapping, Result_XRay, Result_Scope, Result_LCR, Result_LogCheck,
        MappingAction, MappingComment, SavedImageName
    )
    SELECT 
        ls_new.Id,      -- FK vào LotStatistics mới (1 số thay 4 cột!)
        el.RecycleLotId,
        el.SerialNumber,
        el.ErrorCode,   -- Giữ nguyên mã số gốc từ EDB
        el.Descript,
        el.LogTime,
        el.Result_Mapping, el.Result_XRay, el.Result_Scope, el.Result_LCR, el.Result_LogCheck,
        el.MappingAction, el.MappingComment, el.SavedImageName
    FROM ProductionDB.dbo.ErrorLogs_V2 el
    INNER JOIN ProductionDB.dbo.LotStatistics_V2 ls_old
        ON el.LotNo = ls_old.LotNo 
        AND el.StepSeq = ls_old.StepSeq 
        AND el.EqpId = ls_old.EqpId 
        AND el.ReworkCnt = ls_old.ReworkCnt
    INNER JOIN LotStatistics ls_new
        ON ls_new.LotNo = ls_old.LotNo 
        AND ls_new.StepSeq = ls_old.StepSeq 
        AND ls_new.EqpId = ls_old.EqpId 
        AND ls_new.ReworkCnt = ls_old.ReworkCnt
        AND ls_new.TkOutTime = ls_old.TkOutTime;

    PRINT N'✅ ErrorLogs: ' + CAST(@@ROWCOUNT AS NVARCHAR) + N' records';

    -- 5. MIGRATE TransferHistory (tạo 1 dòng từ audit cũ)
    INSERT INTO TransferHistory (LotStatisticsId, FromStatus, ToStatus, ActionBy, ActionAt, Note)
    SELECT ls_new.Id, 0, ls_old.TransferStatus, 
        COALESCE(ls_old.MappingBy, ls_old.ReceiveBy, ls_old.TransferBy),
        COALESCE(ls_old.MappingAt, ls_old.ReceiveAt, ls_old.TransferAt),
        N'Migrated from V2'
    FROM ProductionDB.dbo.LotStatistics_V2 ls_old
    INNER JOIN LotStatistics ls_new
        ON ls_new.LotNo = ls_old.LotNo 
        AND ls_new.StepSeq = ls_old.StepSeq 
        AND ls_new.EqpId = ls_old.EqpId 
        AND ls_new.ReworkCnt = ls_old.ReworkCnt
        AND ls_new.TkOutTime = ls_old.TkOutTime
    WHERE ls_old.TransferStatus > 0
        AND (ls_old.MappingBy IS NOT NULL OR ls_old.ReceiveBy IS NOT NULL OR ls_old.TransferBy IS NOT NULL);

    PRINT N'✅ TransferHistory: ' + CAST(@@ROWCOUNT AS NVARCHAR) + N' records';

    -- 6. MIGRATE ProcessedLots
    INSERT INTO ProcessedLots (LotId, StepSeq, EqpId, ReworkCnt, TkOutTime)
    SELECT LotId, StepSeq, EqpId, ReworkCnt, TkOutTime
    FROM ProductionDB.dbo.ProcessedLots;

    PRINT N'✅ ProcessedLots: ' + CAST(@@ROWCOUNT AS NVARCHAR) + N' records';

    -- 7. MIGRATE AppConfig (copy giá trị đã customize)
    INSERT INTO AppConfig (ConfigKey, ConfigValue, Description)
    SELECT ConfigKey, ConfigValue, N'Migrated from V2'
    FROM ProductionDB.dbo.AppConfig ac
    WHERE NOT EXISTS (
        SELECT 1 FROM AppConfig WHERE ConfigKey = ac.ConfigKey
    );

    PRINT N'✅ AppConfig: ' + CAST(@@ROWCOUNT AS NVARCHAR) + N' records';

    -- 8. MIGRATE AppState
    UPDATE AppState
    SET StateValue = (SELECT StateValue FROM ProductionDB.dbo.AppState WHERE StateKey = 'LastCheckTime')
    WHERE StateKey = 'LastCheckTime';

    PRINT N'✅ AppState migrated';

    COMMIT TRANSACTION;
    PRINT N'';
    PRINT N'🎉 MIGRATION HOÀN TẤT! Tất cả data đã copy sang ProductionDB_V3.';
    PRINT N'   DB cũ (ProductionDB) KHÔNG bị thay đổi.';

END TRY
BEGIN CATCH
    ROLLBACK TRANSACTION;
    PRINT N'❌ LỖI MIGRATION: ' + ERROR_MESSAGE();
    PRINT N'   Dòng: ' + CAST(ERROR_LINE() AS NVARCHAR);
    PRINT N'   Đã ROLLBACK — DB mới sạch, DB cũ nguyên vẹn.';
END CATCH
GO
```

---

## 4. Kiểm Tra Sau Migration

```sql
USE ProductionDB_V3;

-- So sánh số lượng record
SELECT 'LotStatistics' AS [Table], COUNT(*) AS NewCount, 
    (SELECT COUNT(*) FROM ProductionDB.dbo.LotStatistics_V2) AS OldCount
FROM LotStatistics
UNION ALL
SELECT 'ErrorLogs', COUNT(*), 
    (SELECT COUNT(*) FROM ProductionDB.dbo.ErrorLogs_V2)
FROM ErrorLogs
UNION ALL
SELECT 'Users', COUNT(*),
    (SELECT COUNT(*) FROM ProductionDB.dbo.Users_New)
FROM Users
UNION ALL
SELECT 'PartNameMapping', COUNT(*),
    (SELECT COUNT(*) FROM ProductionDB.dbo.PartNameMapping)
FROM PartNameMapping;

-- Kiểm tra FK integrity (phải = 0)
SELECT 'Orphan ErrorLogs (phải = 0)' AS Check_Name, COUNT(*) AS Count
FROM ErrorLogs el
WHERE NOT EXISTS (SELECT 1 FROM LotStatistics ls WHERE ls.Id = el.LotStatisticsId);
```

---

## 5. Query So Sánh Cũ vs Mới

````carousel
**DB Cũ — 4 cột WHERE:**
```sql
SELECT * FROM ErrorLogs_V2 
WHERE LotNo = @ln 
  AND StepSeq = @step 
  AND EqpId = @eqp 
  AND ReworkCnt = @rw
```
<!-- slide -->
**DB Mới — 1 FK WHERE:**
```sql
SELECT * FROM ErrorLogs
WHERE LotStatisticsId = @lotId
```
````

---

## 6. Tóm Tắt

| Bước | Hành động | Rủi ro |
|------|-----------|--------|
| 1 | Tạo `ProductionDB_V3` (8 bảng) | ⚪ Không rủi ro (DB mới riêng) |
| 2 | Chạy Migration script | ⚪ DB cũ không bị sửa, có ROLLBACK |
| 3 | Kiểm tra count + FK | ⚪ Chỉ SELECT |
| 4 | Phát triển app MVVM mới trên DB V3 | ⚪ App cũ vẫn chạy trên DB cũ |
| 5 | Khi app mới OK → đổi connection string | 🟡 Cần test kỹ trước khi go-live |
