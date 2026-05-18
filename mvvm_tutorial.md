# Bài Học MVVM — Từ Code-Behind Sang Kiến Trúc Chuyên Nghiệp

## 1. MVVM Là Gì?

**MVVM = Model – View – ViewModel.** Ba tầng tách biệt:

```mermaid
graph LR
    View["🖥️ View\n(XAML)\nChỉ hiển thị"]
    VM["🧠 ViewModel\nLogic + State\nKhông biết View"]
    Model["💾 Model\nData + DB\nKhông biết UI"]
    
    View -->|"Data Binding"| VM
    VM -->|"Read/Write"| Model
    
    style View fill:#42A5F5,color:white
    style VM fill:#FF9800,color:white
    style Model fill:#66BB6A,color:white
```

| Tầng | Nhiệm vụ | Ví dụ từ app bạn |
|------|----------|-------------------|
| **Model** | Dữ liệu thuần + logic DB | `ErrorDetail`, `LotInfo`, SQL queries |
| **View** | XAML thuần, không code logic | `MappingWindow.xaml` |
| **ViewModel** | Xử lý logic, chuẩn bị data cho View | `Load()`, `btnSave_Click()` logic |

---

## 2. Vấn Đề Hiện Tại Của Code-Behind

### Code-behind = "View biết mọi thứ"

Hiện tại `MappingWindow.xaml.cs` (653 dòng) đang làm TẤT CẢ:

```mermaid
graph TD
    MW["MappingWindow.xaml.cs\n653 dòng 😰"]
    MW -->|"Line 75-143"| Load["Load()\nQuery SQL Server"]
    MW -->|"Line 225-372"| Save["btnSave_Click()\nUpdate SQL + Copy ảnh"]
    MW -->|"Line 374-651"| Serial["MenuItem_ManageSerial\nTạo UI bằng C# code!"]
    MW -->|"Line 145-210"| Bulk["Bulk checkbox logic"]
    
    style MW fill:#F44336,color:white
```

**Hệ quả:**
- ❌ Không test được (phải mở app mới biết đúng sai)
- ❌ Muốn đổi UI → sợ vỡ logic
- ❌ 2 developer không làm song song được
- ❌ Muốn tái sử dụng logic → phải copy paste

---

## 3. MVVM Giải Quyết Thế Nào?

### Quy tắc đơn giản

> [!TIP]
> **Nếu nó KHÔNG PHẢI animation/visual effect → nó KHÔNG thuộc code-behind.**
> 
> Code-behind chỉ nên có: `InitializeComponent()` + hiệu ứng UI thuần.

### Cấu trúc folder mới

```
AnalysisMDL/
├── Models/                    ← Data thuần
│   ├── ErrorDetail.cs         ← (đã có trong AppModels.cs)
│   ├── LotInfo.cs
│   └── UserInfo.cs
├── Services/                  ← Logic xử lý + DB
│   ├── LotService.cs          ← Query/Update lot
│   ├── ErrorLogService.cs     ← Query/Update error logs
│   └── BarcodeParser.cs       ← Parse barcode (dùng chung)
├── ViewModels/                ← Cầu nối View ↔ Service
│   ├── MainViewModel.cs
│   ├── MappingViewModel.cs
│   └── LoginViewModel.cs
├── Views/                     ← XAML thuần
│   ├── MainWindow.xaml
│   ├── MappingWindow.xaml
│   └── LoginWindow.xaml
└── Helpers/
    ├── RelayCommand.cs        ← ICommand helper
    └── ViewModelBase.cs       ← Base class cho ViewModel
```

---

## 4. Ví Dụ Thực Tế — Chuyển MappingWindow Sang MVVM

### Bước 1: Tạo `ViewModelBase` (Copy 1 lần, dùng mãi)

```csharp
// Helpers/ViewModelBase.cs
using System.ComponentModel;
using System.Runtime.CompilerServices;

public class ViewModelBase : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler PropertyChanged;
    
    // Gọi SetProperty thay vì viết tay OnPropertyChanged
    protected bool SetProperty<T>(ref T field, T value, [CallerMemberName] string name = null)
    {
        if (Equals(field, value)) return false;
        field = value;
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(name));
        return true;
    }
}
```

### Bước 2: Tạo `RelayCommand` (Copy 1 lần, dùng mãi)

```csharp
// Helpers/RelayCommand.cs
using System;
using System.Windows.Input;

public class RelayCommand : ICommand
{
    private readonly Action _execute;
    private readonly Func<bool> _canExecute;
    
    public RelayCommand(Action execute, Func<bool> canExecute = null)
    {
        _execute = execute;
        _canExecute = canExecute;
    }
    
    public event EventHandler CanExecuteChanged
    {
        add    { CommandManager.RequerySuggested += value; }
        remove { CommandManager.RequerySuggested -= value; }
    }
    
    public bool CanExecute(object parameter) => _canExecute?.Invoke() ?? true;
    public void Execute(object parameter) => _execute();
}
```

### Bước 3: Tạo `MappingViewModel`

Đây là trọng tâm — chuyển logic từ code-behind sang ViewModel:

```csharp
// ViewModels/MappingViewModel.cs
using System.Collections.ObjectModel;
using System.Windows.Input;

public class MappingViewModel : ViewModelBase
{
    // === PROPERTIES (thay thế biến cục bộ trong code-behind) ===
    
    private LotInfo _lot;
    public LotInfo Lot
    {
        get => _lot;
        set => SetProperty(ref _lot, value);
    }
    
    // ObservableCollection tự động cập nhật UI khi Add/Remove
    public ObservableCollection<ErrorDetail> ErrorList { get; } = new ObservableCollection<ErrorDetail>();
    
    private string _headerText;
    public string HeaderText
    {
        get => _headerText;
        set => SetProperty(ref _headerText, value);
    }
    
    private bool _canSave;
    public bool CanSave
    {
        get => _canSave;
        set => SetProperty(ref _canSave, value);
    }

    private bool _isM055;
    public bool IsM055
    {
        get => _isM055;
        set => SetProperty(ref _isM055, value);
    }
    
    // === COMMANDS (thay thế Click event) ===
    
    public ICommand SaveCommand { get; }
    public ICommand BulkAddHoldCommand { get; }
    public ICommand BulkRemoveHoldCommand { get; }
    
    // === CONSTRUCTOR ===
    
    public MappingViewModel(LotInfo lot)
    {
        _lot = lot;
        HeaderText = $"LOT: {lot.LotNo} | STEP: {lot.StepSeq}";
        IsM055 = lot.StepSeq == "M055";
        
        // Phân quyền
        CanSave = AppConfig.CurrentRole == 1 && lot.TransferStatus > 0;
        
        // Gắn Command
        SaveCommand = new RelayCommand(DoSave, () => CanSave);
        BulkAddHoldCommand = new RelayCommand(DoBulkAddHold);
        BulkRemoveHoldCommand = new RelayCommand(DoBulkRemoveHold);
        
        // Load data
        LoadErrors();
    }
    
    // === LOGIC (chuyển nguyên từ code-behind) ===
    
    private void LoadErrors()
    {
        // ← Logic Load() cũ từ MappingWindow.xaml.cs dòng 75-143
        //   Copy y nguyên, chỉ thay:
        //   - gridErrors.ItemsSource = _data  →  ErrorList.Add(item)
        //   - _data = new List<>()             →  ErrorList.Clear()
        
        ErrorList.Clear();
        bool isAdmin = (AppConfig.CurrentRole == 1);
        
        using (var conn = new SqlConnection(AppConfig.DbConnectionString))
        {
            conn.Open();
            // ... query SQL giữ nguyên ...
            // Thay _data.Add() bằng:
            ErrorList.Add(new ErrorDetail { /* ... */ });
        }
    }
    
    private void DoSave()
    {
        // ← Logic btnSave_Click cũ (dòng 225-372)
        //   Copy y nguyên, chỉ bỏ phần UI (MessageBox)
        //   Thay _data bằng ErrorList
        
        using (var conn = new SqlConnection(AppConfig.DbConnectionString))
        {
            conn.Open();
            using (var tr = conn.BeginTransaction())
            {
                foreach (var item in ErrorList)
                {
                    // ... UPDATE SQL giữ nguyên ...
                }
                tr.Commit();
            }
        }
        
        // Thông báo cho View (không gọi MessageBox trực tiếp!)
        SaveCompleted?.Invoke();
    }
    
    private void DoBulkAddHold()
    {
        // ← Logic btnBulkAddHold_Click (dòng 171-191)
    }
    
    private void DoBulkRemoveHold()
    {
        // ← Logic btnBulkRemoveHold_Click (dòng 193-210)
    }
    
    // Event để View biết khi nào cần đóng/thông báo
    public event Action SaveCompleted;
}
```

### Bước 4: XAML bind vào ViewModel

**Trước (code-behind):**
```xml
<!-- Click event gắn thẳng vào code-behind -->
<Button Content="💾 SAVE" Click="btnSave_Click"/>
<TextBlock x:Name="lblInfo" Text="LOT INFO"/>
```

**Sau (MVVM):**
```xml
<!-- Command bind vào ViewModel, không cần x:Name -->
<Button Content="💾 SAVE" Command="{Binding SaveCommand}"/>
<TextBlock Text="{Binding HeaderText}"/>
```

### Bước 5: Code-behind sau khi refactor

```csharp
// MappingWindow.xaml.cs — CHỈ CÒN 15 DÒNG!
public partial class MappingWindow : Window
{
    public MappingWindow(LotInfo lot)
    {
        InitializeComponent();
        var vm = new MappingViewModel(lot);
        DataContext = vm;
        
        // Duy nhất chỗ cần code-behind: đóng cửa sổ (vì Window không có ICommand)
        vm.SaveCompleted += () =>
        {
            MessageBox.Show("Đã lưu thành công!");
            Close();
        };
    }
}
```

---

## 5. So Sánh Trước/Sau

| Khía cạnh | Code-Behind (cũ) | MVVM (mới) |
|-----------|-------------------|------------|
| `MappingWindow.xaml.cs` | **653 dòng** | **~15 dòng** |
| `MappingViewModel.cs` | (không có) | **~200 dòng** (logic thuần) |
| Test được? | ❌ Phải mở app | ✅ `new MappingViewModel(fakeLot)` |
| Tổng code | Tương đương | Tương đương (chỉ tổ chức lại) |

---

## 6. Các Đoạn Code-Behind Khó Chuyển Nhất

### 6.1. Tạo UI bằng C# code (MenuItem_ManageSerial_Click)

Hiện tại dòng 374-651 tạo **cửa sổ hoàn chỉnh bằng C# code** (không qua XAML). Đây là anti-pattern lớn nhất.

**Giải pháp:** Tạo file `SerialManageWindow.xaml` riêng:
```xml
<!-- Views/SerialManageWindow.xaml -->
<Window Title="{Binding Title}">
    <Grid>
        <DataGrid ItemsSource="{Binding SerialList}" AutoGenerateColumns="False">
            <DataGrid.Columns>
                <DataGridTextColumn Header="SERIAL" Binding="{Binding SerialNumber}"/>
                <DataGridTextColumn Header="FAIL CODE" Binding="{Binding ErrorCode}"/>
            </DataGrid.Columns>
        </DataGrid>
        <Button Content="LƯU" Command="{Binding SaveCommand}"/>
    </Grid>
</Window>
```

### 6.2. Dynamic CheckBox (GenerateBulkCheckboxes)

**Giải pháp:** Dùng `ItemsControl` trong XAML:
```xml
<ItemsControl ItemsSource="{Binding UniqueErrorCodes}">
    <ItemsControl.ItemTemplate>
        <DataTemplate>
            <CheckBox Content="{Binding Name}" 
                      IsChecked="{Binding IsSelected}"/>
        </DataTemplate>
    </ItemsControl.ItemTemplate>
</ItemsControl>
```

---

## 7. Lộ Trình Chuyển Đổi (Thực Tế)

> [!IMPORTANT]
> **KHÔNG** cần chuyển cả app một lần. Làm từng Window, cái nào xong cái đó.

| Bước | Window | Độ khó | Thời gian ước tính |
|------|--------|--------|-------------------|
| 0 | Tạo `ViewModelBase` + `RelayCommand` | ⭐ | 30 phút |
| 1 | `LoginWindow` | ⭐ | 1-2 giờ |
| 2 | `MappingWindow` | ⭐⭐ | 3-4 giờ |
| 3 | `MainWindow` (982 dòng) | ⭐⭐⭐ | 1-2 ngày |

**Nguyên tắc:** Code logic CẮT + DÁN sang ViewModel. Logic SQL **giữ nguyên**, chỉ thay đổi nơi gọi.

---

## 8. Sai Lầm Thường Gặp Khi Học MVVM

| # | Sai lầm | Đúng |
|---|---------|------|
| 1 | Gọi `MessageBox.Show()` trong ViewModel | Dùng `event Action` hoặc `IDialogService` |
| 2 | Truyền `Window` object vào ViewModel | ViewModel **KHÔNG ĐƯỢC BIẾT** View tồn tại |
| 3 | Tạo 1 ViewModel khổng lồ | Tách: `MainViewModel` + `LotListViewModel` + `SearchViewModel` |
| 4 | Dùng `x:Name` để truy cập control từ ViewModel | Dùng **Data Binding** 100% |
| 5 | Viết business logic trong Model | Model chỉ chứa data. Logic đặt trong ViewModel hoặc Service |
