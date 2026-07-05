# EventHub - Etkinlik ve Workshop Yönetim Sistemi

## Kısa Açıklama

EventHub; kullanıcıların etkinlikleri keşfedip katılabildiği, organizatörlerin kendi etkinliklerini yönetebildiği ve yöneticilerin sistem genelinde denetim sağlayabildiği bir ASP.NET Core MVC uygulamasıdır. Kimlik ve rol yönetimi ASP.NET Core Identity, veri erişimi ise Entity Framework Core Code-First ile sağlanır.

## Projenin Amacı ve Motivasyonu

Bu takım projesi; gerçek bir etkinlik platformundaki üyelik, rol bazlı yetkilendirme, kontenjan ve sahiplik gibi iş kurallarını katmanlı bir MVC yapısı içinde uygulamak amacıyla geliştirildi. Controller'ları sade tutmak, form verilerini entity'lerden ayırmak ve tekrar kullanılabilir arayüz bileşenleri oluşturmak temel tasarım hedefleridir.

## Özellikler

- Admin, Organizer ve User rolleriyle kimlik doğrulama ve yetkilendirme
- Etkinlik listeleme, arama, kategoriye göre filtreleme ve detay görüntüleme
- Etkinliğe katılma, etkinlikten ayrılma ve favori yönetimi
- Organizatörler için etkinlik oluşturma, düzenleme, silme ve katılımcı listesi
- Yöneticiler için dashboard, kullanıcı/rol görüntüleme, kategori ve etkinlik yönetimi
- Organizatör sahiplik kontrolü
- Dolu, geçmiş tarihli veya daha önce katılım sağlanmış etkinliklere karşı kontroller
- Kontenjanı mevcut katılımcı sayısının altına düşürmeyi engelleme
- Kategori adlarında tekrar kontrolü
- DataAnnotations ve özel `FutureDate` doğrulaması
- Otomatik migration, isteğe bağlı örnek veri ve Docker Compose desteği

## Kullanılan Teknolojiler

- .NET 9 ve ASP.NET Core MVC
- ASP.NET Core Identity
- Entity Framework Core 9.0.5 ve SQL Server
- Razor Views, HTML5, CSS3, Bootstrap 5 ve JavaScript
- Docker ve Docker Compose

## Proje Mimarisi ve İş Akışı

Uygulama katmanlı monolitik bir yapıdadır:

- `Controllers`: HTTP istekleri, yönlendirme ve kullanıcı akışı
- `Services`: katılım, favori ve kontenjan gibi temel iş kuralları
- `Data` ve `Migrations`: DbContext, ilişkiler, migration ve başlangıç verileri
- `Models`: veritabanı varlıkları
- `ViewModels`: ekranlara özel veri taşıma ve form doğrulama modelleri
- `Views`: Razor görünümleri ve tekrar kullanılan `_EventCard` partial view'ı

```mermaid
flowchart LR
    U[Kullanıcı] --> C[Controllers]
    C --> S[EventService]
    C --> V[ViewModels ve Razor Views]
    S --> D[ApplicationDbContext]
    C --> D
    D --> E[(SQL Server)]
    I[ASP.NET Core Identity] --> D
```

Tipik katılım akışı: kullanıcı isteği `EventsController` tarafından alınır, `EventService` iş kurallarını kontrol eder, EF Core veriyi SQL Server'a yazar ve sonuç kullanıcıya `TempData` mesajıyla iletilir.

## Kurulum

Gereksinimler: Git, Docker Desktop veya yerel SQL Server. Docker kullanılmayacaksa .NET 9 SDK da gereklidir.

### Docker Compose ile

```powershell
git clone <REPOSITORY_URL>
cd EventHub
Copy-Item .env.example .env
```

`.env` içindeki tüm `CHANGE_ME` değerlerini benzersiz ve güçlü değerlerle değiştirin. Ardından:

```powershell
docker compose up --build
```

Uygulama `http://localhost:8080` adresinde açılır. SQL Server yalnızca yerel geliştirme amacıyla şifreli olmayan container ağı bağlantısı kullanır; production ortamında şifreli ve yönetilen bir veritabanı bağlantısı tercih edilmelidir.

### Yerel .NET ile

SQL Server bağlantısını ve ilk yönetici bilgilerini kaynak koda yazmak yerine ortam değişkenleriyle tanımlayın:

```powershell
$env:ConnectionStrings__DefaultConnection="Server=localhost,1433;Database=EventHubDb;User Id=sa;Password=<STRONG_PASSWORD>;Encrypt=False;TrustServerCertificate=True;MultipleActiveResultSets=true"
$env:SetupAdmin__Email="<ADMIN_EMAIL>"
$env:SetupAdmin__Password="<UNIQUE_ADMIN_PASSWORD>"
dotnet restore
dotnet run
```

Geliştirme adresleri `Properties/launchSettings.json` içinde tanımlıdır. Uygulama başlangıcında migration'lar otomatik uygulanır; manuel işlemler gerekirse:

```powershell
dotnet ef migrations add MigrationName
dotnet ef database update
dotnet ef migrations remove
```

## Kullanım

İlk yönetici hesabı, yalnızca yerel `.env` dosyasında veya güvenli deployment ayarlarında verdiğiniz `SetupAdmin` değerlerinden oluşturulur. Depoda hazır parola veya gerçek kullanıcı hesabı bulunmaz.

Başlıca rotalar:

| Yetki | Rotalar |
| --- | --- |
| Public | `/`, `/Events`, `/Events/Details/{id}`, `/Account/Login`, `/Account/Register` |
| User | `/MyEvents`, `/Favorites` ve katılım/favori işlemleri |
| Organizer | `/Organizer/Events` ve oluşturma, düzenleme, silme, katılımcı görüntüleme sayfaları |
| Admin | `/Admin/Dashboard`, `/Admin/Events`, `/Admin/Categories`, `/Admin/Users` |

Örnek kullanıcı ve etkinlik verileri varsayılan olarak kapalıdır. Yalnızca izole geliştirme ortamında `.env` içindeki `SEED_DEMO_DATA=true` ve güçlü `DEMO_USER_PASSWORD` değerleriyle etkinleştirin.

## Ekran Görüntüleri ve Diyagramlar

Mimari akış yukarıdaki Mermaid diyagramında gösterilmiştir. Proje raporundaki ekran görüntüleri kişisel veya test verisi içerebileceği için bu herkese açık paket içine alınmamıştır. Temizlenmiş ekran görüntüleri ileride anonim demo verileriyle eklenebilir.

## Neler Öğrendik

- ASP.NET Core MVC içinde sorumlulukların Controller, Service, ViewModel ve View katmanlarına ayrılması
- Identity ile rol bazlı erişim ve kaynak sahipliği kontrolü
- EF Core Code-First, ilişkiler, benzersiz indeksler ve migration yönetimi
- DataAnnotations ile sunucu ve istemci tarafı form doğrulaması
- Partial View kullanarak tekrar eden arayüz bileşenlerini azaltma
- Yapılandırma sırlarını kaynak koddan ayırma ve Docker tabanlı geliştirme ortamı hazırlama

## Gelecekteki İyileştirmeler

- Otomatik unit, integration ve uçtan uca testler
- Eş zamanlı katılım isteklerinde kapasite aşımını önleyen transaction/concurrency kontrolü
- E-posta doğrulama, parola sıfırlama ve hesap kilitleme politikaları
- Sayfalama, gelişmiş filtreleme ve bildirim sistemi
- Yerel görsel depolama veya güvenli bir medya servisi
- CI aşamasında secret scanning, bağımlılık ve statik kod analizi
- Anonim demo verileriyle güncel ekran görüntüleri

## Sorumluluk Reddi ve Etik Not

Bu proje eğitim ve portföy amacıyla hazırlanmış bir takım çalışmasıdır. Production güvenliği, yedekleme, izleme ve yasal uyumluluk gereksinimlerinin tamamını karşıladığı iddia edilmez. Gerçek kişi verileri, gerçek parolalar veya bağlantı bilgileri repoya eklenmemelidir. Katılımcı e-postalarına yalnızca yetkili yönetici ve ilgili organizatör erişebilmelidir; veriler yürürlükteki gizlilik mevzuatına uygun işlenmelidir.
