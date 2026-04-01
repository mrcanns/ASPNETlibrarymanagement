# 📚 Kütüphane Kitap Yönetim Sistemi

### ASP.NET Core MVC + Entity Framework Core (Code First)

---

## 🚀 Proje Hakkında

Bu proje, **ASP.NET Core MVC mimarisi** ve **Entity Framework Core (Code First)** yaklaşımı kullanılarak geliştirilmiş bir **Kitap Yönetim Sistemi** uygulamasıdır.

Kullanıcılar sistem üzerinden kitapları:

* ekleyebilir,
* listeleyebilir,
* güncelleyebilir,
* silebilir.

Proje, veritabanı ile entegre çalışan temel bir CRUD uygulamasıdır.

---

## 🧠 Kullanılan Teknolojiler

* ASP.NET Core MVC
* Entity Framework Core (Code First)
* SQL Server (LocalDB)
* Razor View Engine
* Bootstrap (UI için)

---

## 📦 Gerekli NuGet Paketleri

Projeyi çalıştırabilmek için aşağıdaki paketler gereklidir:

```bash
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Tools
dotnet add package Microsoft.EntityFrameworkCore.Design
```

---

## 📌 Özellikler

✔ Kitap listeleme (Read)
✔ Yeni kitap ekleme (Create)
✔ Kitap güncelleme (Update)
✔ Kitap silme (Delete)
✔ EF Core ile veritabanı yönetimi
✔ Code First yaklaşımı

---

## 🗂️ Proje Yapısı

```
📁 Models
   └── Book.cs

📁 Data
   └── AppDbContext.cs

📁 Controllers
   └── BooksController.cs

📁 Views
   └── Books/
       ├── Index.cshtml
       ├── Add.cshtml
       └── Update.cshtml
```

---

## 🔄 CRUD İşlemleri

| İşlem  | Açıklama                     |
| ------ | ---------------------------- |
| Create | Yeni kitap ekleme            |
| Read   | Kitapları listeleme          |
| Update | Kitap bilgilerini güncelleme |
| Delete | Kitap silme                  |

---

## ⚙️ Kurulum Adımları

### 1️⃣ Projeyi klonla

```bash
git clone https://github.com/mrcanns/ASPNETlibrarymanagement.git
zipten çıkartın
cd kutuphaneyonetimionpuan
cd kutuphaneyonetimionpuan
```

---

### 2️⃣ Bağımlılıkları yükle

```bash
dotnet restore
```

---

### 3️⃣ EF Core CLI aracını kur

```bash
dotnet tool install --global dotnet-ef
```

---

### 4️⃣ Migration oluştur

```bash
dotnet ef migrations add InitialCreate
```

---

### 5️⃣ Veritabanını oluştur

```bash
dotnet ef database update
```

---

### 6️⃣ Uygulamayı çalıştır

```bash
dotnet run
```

---

## 🗄️ Veritabanı Yapısı

### 📖 Book Tablosu

| Alan   | Tip     |
| ------ | ------- |
| Id     | int     |
| Title  | string  |
| Author | string  |
| Price  | decimal |
| Stock  | int     |

---

## 🔧 Yapılandırma

### appsettings.json

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=LibraryDb;Trusted_Connection=True;MultipleActiveResultSets=true"
}
```

---

## 🎯 Projenin Amacı

Bu proje ile:

* Entity Framework Core Code First yaklaşımı öğrenilmiştir
* Migration mantığı uygulanmıştır
* MVC mimarisi ile katmanlı yapı oluşturulmuştur
* Veritabanı ile entegre CRUD işlemleri geliştirilmiştir


---

## 👨‍💻 Geliştirici

* Ad Soyad: Mehmet Can Karagül
* GitHub: https://github.com/mrcanns/

---

## 📄 Lisans

Bu proje eğitim amaçlı geliştirilmiştir.
