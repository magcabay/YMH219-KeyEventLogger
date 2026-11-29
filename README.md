# YMH219 - Key Event Logger (Eğitsel)

Windows Forms'ta klavye olaylarının (`KeyDown`, `KeyUp`) nasıl yakalandığını göstermek için hazırladığım eğitsel bir uygulama. **Sadece kendi penceresi aktifken** basılan tuşları zaman bilgisiyle listeler, basit istatistik çıkarır, zaman aralığına göre filtreler ve istenirse `.txt` dosyasına kaydeder.

**Ders:** Nesne Tabanlı Programlama (YMH 219)  
**Öğrenci:** Miraç Özcan AĞCABAY - Öğrenci No: 250541002

> **Güvenlik notu:** Bu uygulama gerçek bir keylogger değildir. Global keyboard hook kullanılmaz, arka planda veya gizli çalışmaz, başlangıçta otomatik açılmaz, başka uygulamalardan veri toplamaz ve hiçbir veriyi ağ üzerinden göndermez. Tuşlar yalnızca form odaktayken, formun `KeyPreview` özelliği ile yakalanır.

## Kullanılan Teknolojiler

| Teknoloji | Kullanım amacı |
|---|---|
| C# / .NET 8 (`net8.0-windows`) | Uygulama dili ve çalışma ortamı |
| Windows Forms (`KeyPreview`, `KeyDown`, `KeyUp`) | Tuş olaylarının yakalanması |
| `StreamWriter` (UTF-8) | Kayıtların dosyaya yazılması |
| LINQ | Filtreleme ve en sık kullanılan tuş istatistiği |

Harici NuGet paketi kullanılmamıştır.

## Proje Yapısı

| Dosya | Sorumluluk | Öne çıkan üyeler |
|---|---|---|
| `TusKaydi.cs` | Tek bir tuş olayı ve kayıt biçimi | `Zaman`, `TusAdi`, `OlayTipi`, `KombinasyonMetni()` |
| `KayitYoneticisi.cs` | Kayıt listesinin yönetimi | `Baslat()`, `Durdur()`, `Ekle()`, `Filtrele()`, `EnSikTuslar()`, `DosyayaKaydet()` |
| `Form1.cs` | Arayüz, butonlar ve klavye olayları | `TusuIsle()`, `DurumuGuncelle()`, `IstatistikGuncelle()` |

## Nasıl Çalışıyor?

1. `KeyPreview = true` olduğu için formdaki tuş olayları önce forma ulaşır.
2. Olay `KayitYoneticisi.Ekle()` metoduna gönderilir. Kayıt kapalıysa hiçbir şey saklanmaz.
3. Her olay için bir `TusKaydi` nesnesi oluşturulur: milisaniyeli zaman, olay tipi, tuş adı ve Ctrl/Alt/Shift durumu.
4. Liste ve istatistik paneli güncellenir. Filtre açıkken yeni kayıtlar saklanır ama listeye eklenmez.
5. Butona tıklandıktan sonra odak listeye verilir; böylece `Space` veya `Enter` butonu yanlışlıkla tetiklemez.

Örnek kayıt satırı:
```
[24.11.2026 21:15:42.318] KeyDown Ctrl+Shift+A
```

## Kurulum ve Çalıştırma

### Gereksinimler
- Windows 10 veya 11
- .NET 8 SDK (yalnızca derlenmiş uygulamayı çalıştırmak için .NET 8 Desktop Runtime yeterli)
- Visual Studio 2022 (".NET masaüstü geliştirme" iş yükü) veya `dotnet` komut satırı

### Visual Studio ile
1. Depoyu klonlayın:
   ```bash
   git clone https://github.com/magcabay/YMH219-KeyEventLogger.git
   ```
2. `KeyEventLogger.sln` dosyasını açın.
3. `F5` ile çalıştırın.

### Komut satırından
```bash
dotnet run --project KeyEventLogger
```

## Kullanım

1. **Başlat** butonuna basın; gösterge yeşile dönüp **KAYIT AÇIK** yazar.
2. Pencere aktifken tuşlara basın. Bırakma olayları da isteniyorsa **KeyUp olaylarını da kaydet** kutusunu işaretleyin.
3. **Durdur** ile kaydı kapatın.
4. Belirli bir zaman aralığı için başlangıç ve bitişi seçip **Filtrele**'ye, tüm listeye dönmek için **Tümünü Göster**'e basın.
5. **Dosyaya Kaydet** ile kayıtları `.txt` olarak saklayın.

## Temel Özellikler

- Başlat / Durdur ile kayıt kontrolü ve renkli durum göstergesi
- Tuş adı, kombinasyon ve milisaniyeli zaman bilgisi
- İsteğe bağlı `KeyUp` kaydı
- Onay sorarak tüm kayıtları temizleme
- Toplam tuş basma sayısı ve en sık kullanılan 8 tuş
- Zaman aralığına göre filtreleme (varsayılan aralık: açılış anının 10 dakika öncesi ve sonrası)
- Filtre açıkken yalnızca filtrelenmiş kayıtların dosyaya yazılması
- Dosyada başlık, oluşturma zamanı ve kayıt sayısı

## Hata Yönetimi

- Kaydedilecek kayıt yoksa bilgi mesajı gösterilir.
- Yazma izni yoksa (`UnauthorizedAccessException`) veya dosya hatası olursa (`IOException`) uygulama kapanmadan uyarı verilir.
- Filtrede başlangıç zamanı bitişten büyükse işlem yapılmaz.

## Uygulanan Ders Kavramları

- Sınıf tasarımı ve sorumlulukların ayrılması (veri, iş mantığı, arayüz)
- `List<TusKaydi>` koleksiyonu ve LINQ (`Where`, `GroupBy`, `OrderByDescending`)
- Klavye ve buton olayları, dosya işlemleri, istisna yönetimi

## Ekran Görüntüleri

![Kayıt açıkken](screenshots/ekran1.png)

![İstatistik ve filtre](screenshots/ekran2.png)

## Bilinen Sınırlamalar / Geliştirme Notları

- `Tab` gibi bazı tuşlar odak değiştirmek için kullanıldığından `KeyDown` olayına düşmeyebilir.
- Tuşlar `Keys` enum adıyla görünür (ör. rakamlar `D1`, bazı Türkçe harfler `Oem...`). İleride `KeyPress` ile karakter karşılığı eklenebilir.
- Tuş basılı tutulursa tekrar eden `KeyDown` olayları istatistiğe ayrı ayrı sayılır.
- Kayıtlar bellekte tutulur; uygulama kapanınca kaydedilmemiş kayıtlar kaybolur.
