# 🎮 Oyun Kütüphanem

Farklı mağazalara (Steam, Epic Games, EA, Ubisoft, GOG, Amazon Games) dağılmış oyunlarımı tek yerde görmek için geliştirdiğim kişisel Windows masaüstü uygulaması. **C# · WPF · .NET 8**

> *A personal project: a Windows desktop app (C#, WPF, .NET 8) I built to see my games from six stores in one place. The interface is in Turkish. This repository is a showcase.*

Claude yardımıyla geliştirdim.

Mağaza hesaplarımın güvenliği için hiçbirine ya da API'lerine bağlanmayan, internet olmadan çalışan bir yapı tercih ettim.

![Kütüphane](docs/kutuphane.png)

## Neler yaptım?

- **Kütüphane:** Platforma, türe ve listeye göre filtreleme, ada ve çıkış tarihine göre sıralama, sayfalama
- **Listeler:** Favoriler, Oynananlar, Oynanacaklar ve birden fazla platformda sahip olduğum oyunlar
- **Bilgi kartı:** Türler, ortalama bitirme süresi, puan, açıklama ve aynı serinin diğer oyunları
- **İstatistikler:** Platform, tür ve çıkış yılı grafikleri; her satır ilgili oyunlara götürüyor
- **Ne oynasam?:** Tür ve süreye göre, çark animasyonuyla rastgele öneri
- **Elle oyun ekleme:** İsim, tarih, kapak görseli ve birden fazla platform
- **Tasarım:** Antrasit ve turkuaz tema, hafif 3D düğmeler, özel başlık çubuğu, yağan ve biriken karlı kış teması, ses efektleri
- **Kullanım kolaylığı:** Yazmaya başlayınca arama, `Ctrl+F`, `Ctrl+N`, `Esc`, `← →`, fare yan tuşlarıyla geri ve ileri

## Ekran görüntüleri

| Bilgi kartı | İstatistikler |
|---|---|
| ![Bilgi kartı](docs/bilgi-karti.png) | ![İstatistikler](docs/istatistikler.png) |

## Teknik notlar

- Harici NuGet paketi kullanmadım.
- Takılmaları önlemek için kapak görselleri arka planda çözülüyor ve sınırlı bir önbellekte tutuluyor.
- Her sayfada en fazla 50 kart oluşturuluyor; yeni sayfa hazır olunca tek seferde gösteriliyor.
- Kar efekti ve 3D görünüm, WPF çizimleri ve şablonlarıyla yapıldı.

```
GameLibraryApp/
├── Models/      oyun ve platform modelleri
├── Services/    veri saklama, seri eşleştirme, ses, kar, ortak arayüz kodu
├── Views/       kütüphane, istatistik, oyun ekleme, bilgi kartı, başlık çubuğu
└── Resources/   uygulama simgesi ve platform logoları
```

## Not

Platform adları ve logoları ilgili şirketlerin ticari markalarıdır. Kişisel ve ticari olmayan bir çalışmadır; bu şirketlerle bir bağlantım yoktur. Oyun listem ve kapak görselleri depoya dahil değildir.
