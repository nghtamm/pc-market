# 💻 Phần mềm quản lý chuỗi cửa hàng máy tính PC Market
Bài tập lớn: Lập trình .NET (Học kì 2 - Năm 3 - Học viện Ngân hàng)

## Mục lục
* [Thông tin cơ bản](#thông-tin-cơ-bản)
* [Techstack](#techstack)
* [Hướng dẫn sử dụng](#hướng-dẫn-sử-dụng)

## Thông tin cơ bản
Phần mềm quản lý cửa hàng máy tính PC Market với các tính năng chính:
- Đăng nhập tài khoản
- Quản lý thông tin sản phẩm và các danh mục sản phẩm
- Quản lý thông tin nhân viên cửa hàng
- Quản lý thông tin khách hàng
- Quản lý thông tin nhà cung cấp
- Tạo và xuất hóa đơn nhập hàng, hóa đơn bán hàng ra định dạng Excel
- Tìm kiếm thông tin hóa đơn nhập hàng, hóa đơn bán hàng
- Tạo báo cáo doanh thu theo ngày cụ thể hoặc theo khoảng thời gian

**Lưu ý**
- Phần mềm chỉ chạy trên Windows
- Dữ liệu được lưu trữ trên Microsoft SQL Server cục bộ, import từ file `Database/pc-market-script.sql`

**Nhóm tác giả**
- [Nguyễn Hoàng Tâm](https://github.com/nghtamm)
- [Nguyễn Huy Phước](https://github.com/DurkYerunz)
- [Bùi Tú Phương](https://github.com/phuong11032002)
- Trần Tiến Thịnh
- Nguyễn Thị Vóc

## Techstack
- Ngôn ngữ lập trình C#
- Windows Forms (.NET Framework 4.8.1)
- Microsoft SQL Server
- Excel (EPPlus, Office Interop)

## Hướng dẫn sử dụng
Yêu cầu: Windows, [.NET Framework 4.8.1](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net481), Microsoft SQL Server, Microsoft Excel

Khởi tạo Microsoft SQL Server bằng Docker, bỏ qua nếu đã cài SQL Server trên máy:
```bash
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=yourStrong(!)Password" -p 1433:1433 -d mcr.microsoft.com/mssql/server:latest
```

Chuẩn bị database:
- Chạy file `Database/pc-market-script.sql` bằng [SQL Server Management Studio](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms), [DBeaver](https://dbeaver.io/download/) hoặc bất cứ DBMS nào khác có hỗ trợ Microsoft SQL Server
- Sửa `connString` trong hàm `Connect()` tại `Classes/Functions.cs` cho khớp với SQL Server

```csharp
// SQL Server cài trên máy, đăng nhập bằng Windows Authentication
connString = "Server=localhost;Database=pc-market;Trusted_Connection=True;";

// SQL Server chạy bằng Docker, đăng nhập bằng tài khoản sa
connString = "Server=127.0.0.1;Database=pc-market;User Id=sa;Password=yourStrong(!)Password;";
```

Mở `pc-market.sln` bằng [Visual Studio](https://visualstudio.microsoft.com/) hoặc [JetBrains Rider](https://www.jetbrains.com/rider/), build và chạy project, sau đó đăng nhập bằng tài khoản `admin` / `admin`
