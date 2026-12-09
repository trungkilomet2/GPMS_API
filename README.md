# GPMS API

**Garment Production Management System** — backend API cho hệ thống quản lý
sản xuất may mặc, xây dựng trên ASP.NET Core 8 theo kiến trúc Clean
Architecture.

---

## Mục lục

- [Giới thiệu](#giới-thiệu)
- [Kiến trúc hệ thống](#kiến-trúc-hệ-thống)
- [Tính năng chính](#tính-năng-chính)
- [Công nghệ sử dụng](#công-nghệ-sử-dụng)
- [Cài đặt & Chạy](#cài-đặt--chạy)
- [Cấu hình](#cấu-hình)
- [API Overview](#api-overview)
- [Real-time](#real-time)
- [Testing](#testing)
- [Docker](#docker)

---

## Giới thiệu

GPMS là hệ thống quản lý quy trình sản xuất cho xưởng may. Từ lúc tiếp nhận
đơn hàng khách đến khi giao hàng, toàn bộ luồng được theo dõi qua một API
duy nhất: quản lý đơn hàng, lên kế hoạch sản xuất, phân công công đoạn,
chấm công, kiểm soát chất lượng, và giao hàng.

---

## Kiến trúc hệ thống

Dự án chia thành 4 layer theo Clean Architecture:

```
GPMS_BE.sln
├── GMPS.API            # Presentation layer
├── GPMS.APPLICATION    # Application layer (interfaces, services, DTOs)
├── GPMS.DOMAIN         # Domain layer (entities, constants)
└── GPMS.INFRASTRUCTURE # Infrastructure layer (EF Core, repos, integrations)
```

**Luồng phụ thuộc:**

```
API → APPLICATION → DOMAIN
      INFRASTRUCTURE → APPLICATION + DOMAIN
```

- `GPMS.DOMAIN` không phụ thuộc bất kỳ layer nào. Entities và constants
  được định nghĩa ở đây.
- `GPMS.APPLICATION` định nghĩa các interface repository và service. Không
  có implementation cụ thể nào.
- `GPMS.INFRASTRUCTURE` implement các interface trên bằng EF Core
  (SQL Server), Cloudinary, MailKit, và SignalR chat service.
- `GMPS.API` là điểm vào duy nhất — đăng ký DI, cấu hình middleware,
  expose REST endpoints và SignalR hubs.

**Unit of Work** được dùng để gom các thao tác database vào một transaction,
tránh partial commit khi xử lý đơn hàng phức tạp.

---

## Tính năng chính

### Quản lý đơn hàng
- Tạo đơn hàng từ khách hàng (cả guest và tài khoản registered)
- Duyệt / từ chối / huỷ đơn, lưu lý do từ chối
- Theo dõi lịch sử thay đổi trạng thái (`OHistoryUpdate`)
- Đính kèm hình ảnh sản phẩm qua Cloudinary

### Kế hoạch sản xuất
- Tạo production plan liên kết với đơn hàng
- Chia thành các `ProductionPart` (công đoạn)
- Phân công worker cho từng công đoạn theo kỹ năng (`WorkerSkill`)
- Ghi nhận work log và phát sinh issue log

### Sổ cắt vải (Cutting Notebook)
- Tạo và theo dõi sổ cắt vải, ghi log từng lần cắt
- Liên kết với `ProductionPartOrderSize` để quản lý số lượng theo size

### Quản lý nhân sự
- Phân quyền theo role: Admin, Owner, Manager, Worker
- Quản lý đơn xin nghỉ (`LeaveRequest`) với workflow duyệt/từ chối
- Phân role worker (`WorkerRole`) phục vụ phân công công đoạn

### Giao hàng
- Lên kế hoạch giao hàng, xác nhận biên nhận

### Hệ thống phụ trợ
- **Email**: gửi thông báo qua Gmail (MailKit + Google Gmail API)
- **Cloudinary**: upload và lưu trữ hình ảnh đơn hàng / template
- **AI Chatbox**: tích hợp OpenRouter (Gemini 2.5 Flash) làm trợ lý
- **Logging**: Serilog ghi log có cấu trúc vào SQL Server (`LOG_EVENTS`)
- **Comment**: comment trên order và production, real-time qua SignalR
- **Template**: định nghĩa template sản xuất (TemplateDefinition + steps)

---

## Công nghệ sử dụng

| Thành phần | Chi tiết |
|---|---|
| Runtime | .NET 8 / ASP.NET Core 8 |
| ORM | Entity Framework Core 8 (SQL Server) |
| Auth | JWT Bearer (`Microsoft.AspNetCore.Authentication.JwtBearer`) |
| Real-time | ASP.NET Core SignalR |
| Object mapping | AutoMapper 13 |
| Logging | Serilog + Serilog.Sinks.MSSqlServer |
| Image storage | Cloudinary (CloudinaryDotNet) |
| Email | MailKit + Google.Apis.Gmail |
| AI | OpenRouter API (Gemini 2.5 Flash) |
| Doc parsing | DocumentFormat.OpenXml |
| Containerization | Docker (multi-stage build) |
| API docs | Swagger / Swashbuckle |
| Testing | xUnit (controller tests + service tests) |

---

## Cài đặt & Chạy

### Yêu cầu

- .NET SDK 8.0
- SQL Server (hoặc dùng connection string đến remote)
- Docker (tuỳ chọn)

### Chạy local

```bash
git clone <repo-url>
cd GPMS_API

# Restore packages
dotnet restore GPMS_BE.sln

# Build
dotnet build GPMS_BE.sln

# Chạy API
dotnet run --project GMPS.API/GMPS.API.csproj
```

API mặc định chạy trên `http://localhost:5229`.  
Swagger UI: `http://localhost:5229/swagger`

### Chạy với Docker

```bash
docker compose up --build
```

Container expose port `5229` (map vào `8080` bên trong).

---

## Cấu hình

Toàn bộ cấu hình nằm trong `GMPS.API/appsettings.json`.  
Với môi trường production, nên override qua environment variables hoặc
secrets manager, **không** commit key thật vào repo.

```json
{
  "ConnectionStrings": {
    "GPMSDB": "Server=...;database=GPMS_SYSTEM;..."
  },
  "JWT": {
    "Issuer": "GPMS.API",
    "Audience": "GPMS.API",
    "SigningKey": "<your-secret-key>"
  },
  "Cloudinary": {
    "CloudName": "...",
    "ApiKey": "...",
    "ApiSecret": "..."
  },
  "Gmail": {
    "FromEmail": "..."
  },
  "OpenRouter": {
    "BaseUrl": "https://openrouter.ai/api/v1/",
    "Model": "google/gemini-2.5-flash",
    "ApiKey": "..."
  }
}
```

---

## API Overview

Tất cả endpoint đều có prefix `/api/`. Một số endpoint yêu cầu JWT Bearer
token, một số chỉ cho phép role cụ thể.

| Controller | Mô tả |
|---|---|
| `AccountController` | Đăng nhập, đăng ký, đổi mật khẩu |
| `UserController` | Quản lý nhân viên |
| `WorkerController` | Thông tin và phân công worker |
| `WorkerRoleController` | Quản lý vai trò thợ |
| `CustomerController` | Quản lý khách hàng |
| `OrderController` | Đơn hàng: tạo, duyệt, huỷ, từ chối |
| `OrderRejectController` | Lý do từ chối đơn |
| `ProductionController` | Kế hoạch sản xuất |
| `ProductionPartController` | Công đoạn sản xuất, phân công, work log |
| `CuttingNoteBookController` | Sổ cắt vải |
| `TemplateController` | Mẫu sản xuất |
| `LeaveRequestController` | Đơn xin nghỉ |
| `CommentController` | Bình luận trên đơn hàng / production |
| `ChatController` | AI chatbox (OpenRouter) |
| `EmailController` | Gửi email thông báo |
| `ImageController` | Upload ảnh lên Cloudinary |
| `PermissionController` | Phân quyền người dùng |
| `RoleController` | Quản lý role |
| `LogController` | Xem log hệ thống |

---

## Real-time

Hai SignalR hubs được mount:

- `/hubs/chat` — AI chat theo thời gian thực
- `/hubs/comments` — cập nhật comment trực tiếp không cần reload

Kết nối SignalR cần truyền JWT token qua query string `?access_token=<token>`
(hành vi được cấu hình trong `JwtBearerEvents.OnMessageReceived`).

---

## Testing

```bash
dotnet test Tests/GPMS.TEST.csproj
```

Test coverage bao gồm:

- **Controller tests**: `AccountController`, `OrderController`,
  `CommentController`, `LeaveRequestController`, `PermissionController`,
  `WorkerController`, `WorkerRoleController`, `UserController`
- **Service tests**: `AccountService`, `OrderService`, `CommentService`,
  `LeaveRequestService`, `WorkerService`, `WorkerRoleService`, `UserService`

---

## Docker

Multi-stage build tách biệt giai đoạn build và runtime, giữ image nhỏ gọn:

```dockerfile
# Build stage dùng dotnet/sdk:8.0
# Runtime stage dùng dotnet/aspnet:8.0
```

Layer caching được tối ưu bằng cách copy `.csproj` và chạy
`dotnet restore` trước khi copy source code.

---

## Ghi chú

- Database dùng **database-first** với EF Core — các model SQL Server
  được map sang domain entity qua AutoMapper
  (`SqlServerToEntityProfile` trong Infrastructure).
- Response cache được cấu hình sẵn hai profile: `NoCache` và `Any-60`
  (60 giây).
- Logging chỉ ghi vào SQL Server từ mức `Warning` trở lên, bỏ qua các
  source context của framework (`Microsoft.*`, `EntityFrameworkCore.*`).
