<p align="right"><a href="https://github.com/enesthedev/dotnet6-ef-minimal-api-example/blob/master/README.md" title="View this page in English" target="_blank">English</a></p>

<p align="center">
  <img src=".github/assets/logo.svg" alt="Pizza Store EF logosu" width="160">
</p>

<h1 align="center">Pizza Store EF API</h1>

<p align="center">
  Pizzaları Entity Framework Core ile SQLite'ta saklayan bir .NET 6 minimal API örneği.
</p>

<p align="center">
  <a href="#gereklilikler">Gereklilikler</a> ·
  <a href="#başlarken">Başlarken</a> ·
  <a href="#uç-noktalar">Uç noktalar</a> ·
  <a href="#proje-yapısı">Proje yapısı</a>
</p>

Bu proje, Microsoft Learn platformundaki .NET 6 eğitim modüllerinin kaynak kodlarını içerir. ASP.NET Core minimal API ile yazılmış, Swagger ile belgelenmiş küçük bir pizza CRUD API'sidir. Veriler Entity Framework Core (bir ORM) aracılığıyla SQLite veritabanında tutulur. Bellekte çalışan sürümün aksine, yaptığınız değişiklikler uygulama yeniden başlayınca kaybolmaz.

## Özellikler

- **Minimal API.** Tüm rotalar `Program.cs` içinde `MapGet`, `MapPost`, `MapPut` ve `MapDelete` ile tanımlanır. Controller yoktur.
- **Pizza için CRUD.** `Id`, `Name` ve `Description` alanları olan pizzaları listeleyin, okuyun, ekleyin, düzenleyin ve silin.
- **EF Core ile SQLite.** `PizzaDb`, `AddSqlite` ile kaydedilen bir `DbContext`'tir. `InitialCreate` migration'ı `Pizzas` tablosunu oluşturur.
- **Swagger arayüzü.** "PizzaStore EF API v1" OpenAPI belgesi Swashbuckle ile üretilir.

## Gereklilikler

| Araç | Sürüm |
|---|---|
| .NET SDK | 6.0 (`net6.0`) |
| Entity Framework Core (Sqlite, Design) | 6.0, `dotnet restore` ile yüklenir |
| Swashbuckle.AspNetCore | 6.2.3, `dotnet restore` ile yüklenir |
| `dotnet-ef` aracı | Migration'ı uygulamak için |
| SQLite | İşletim sistemi katmanında SQLite kütüphaneleri |
| Editör | C# geliştirmeye uygun herhangi bir IDE |

## Başlarken

```bash
git clone https://github.com/enesthedev/dotnet6-ef-minimal-api-example.git
cd dotnet6-ef-minimal-api-example
dotnet tool install --global dotnet-ef
dotnet ef database update
dotnet run
```

`dotnet ef database update` komutu `InitialCreate` migration'ını uygular ve proje klasöründe `Pizzas.db` dosyasını oluşturur. Uygulama açılışta migration çalıştırmaz, bu yüzden ilk istekten önce bu komutu bir kez çalıştırın. Ayrıntılar için Entity Framework belgelerine bakabilirsiniz.

Veritabanı dosyası `Pizzas` bağlantı dizesinden gelir. Bu ayar yoksa uygulama `Data Source=Pizzas.db` değerini kullanır. `*.db` dosyaları git tarafından yok sayılır.

`PizzaStoreEF` başlatma profili API'yi şu adreslerde açar:

- `https://localhost:7182`
- `http://localhost:5229`

Swagger arayüzü için `https://localhost:7182/swagger` adresini açın. OpenAPI belgesi `/swagger/v1/swagger.json` adresindedir.

## Uç noktalar

| Metot | Rota | Gövde | Dönüş |
|---|---|---|---|
| `GET` | `/` | | `Hello World!` |
| `GET` | `/pizzas` | | Tüm pizzalar |
| `GET` | `/pizza/{id}` | | Bu `id`'ye sahip pizza ya da `null` |
| `POST` | `/pizzas` | Pizza JSON | Yeni pizza ile `201 Created` |
| `PUT` | `/pizza/{id}` | Pizza JSON | `204 No Content`, bulunamazsa `404` |
| `DELETE` | `/pizza/{id}` | | `200 OK`, bulunamazsa `404` |

Bir pizza şöyle görünür:

```json
{ "id": 1, "name": "Margherita", "description": "Tomato, mozzarella and basil" }
```

## Proje yapısı

| Yol | İçerik |
|---|---|
| `Program.cs` | Servis kurulumu, Swagger ve tüm rotalar |
| `Pizza.cs` | `Pizza` modeli ve `PizzaDb` context'i |
| `Migrations/` | `InitialCreate` migration'ı ve model snapshot'ı |
| `Properties/launchSettings.json` | Başlatma profilleri ve portlar |
