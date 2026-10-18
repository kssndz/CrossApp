# CrossOrder
Наскрізний проєкт з крос-платформного програмування.
Предметна область: Замовлення. Сутності: Customer, Product, Order, OrderLine.
Призначення: оформлення замовлень і підрахунок сум.
## Структура

```text
CrossApp/
├── .gitignore
├── CrossApp.sln
├── README.md
└── src/
    ├── Cli/
    │   ├── Cli.csproj           
    │   └── Program.cs
    └── Core/
        ├── Core.csproj
        ├── Dto
        ├── Domain
        ├── Storage
        └── EnvironmentInfo.cs      
```
## Запуск
dotnet build
dotnet run --project src/Cli --framework net10.0
## Середовище
.NET SDK 10.0, Microsoft Windows 10.0.26200

## Публікація
- framework-dependent версія:
  `dotnet publish src/Cli -c Release -r win-x64 --self-contained false`

- self-contained версія:
  `dotnet publish src/Cli -c Release -r win-x64 --self-contained true`
## Середовище
.NET SDK 10.0, Windows 11 x64

## Таблиця RID
| RID |                                     Режим | Розмір publish | Потрібен runtime |
|---|------------------------------------------:|---------------:|-----------------:|
| win-x64 |                            self-contained | 153 МБ |               ні |
| win-x64 |                       framework-dependent | 608 КБ |    так (.NET 10) |
| win-x64 |   self-contained з PublishSingleFile=true | 147 МБ |               ні |
| win-x64 |      self-contained з PublishTrimmed=true | 96,5 МБ |               ні |
| linux-x64 |                            self-contained | 254 МБ |               ні |