# SIMELVA Studio Releases

<p align="center">
  <img src="assets/simelva-studio-logo.png" width="96" alt="SIMELVA Studio logosu">
</p>

![SIMELVA Studio kapağı — iklimlendirme kabini ve dijital ikizinin temsili](assets/cover-simulate-beyond-reality.png)

**Simulate beyond reality**

Bu depo, SIMELVA Studio'nun herkese açık Windows x64 dağıtım sayfasıdır. SIMELVA Studio, laboratuvar düzeneklerinin dijital ikizleriyle sanal test, ölçüm karşılaştırması ve kalibrasyon sağlar.

[Windows x64 Setup](https://github.com/muratkorayozkan/simelva-studio-releases/releases/download/v0.20.0/SIMELVA-Studio-v0.20.0-Setup-win-x64.exe) · [Taşınabilir ZIP](https://github.com/muratkorayozkan/simelva-studio-releases/releases/download/v0.20.0/SIMELVA-Studio-v0.20.0-win-x64.zip) · [Tüm sürümler ve SHA-256 özetleri](https://github.com/muratkorayozkan/simelva-studio-releases/releases)

## Kurulum ve güncelleme

- **Setup** için yönetici onayı gerekir. Uygulama Program Files altına kurulur. Başlat menüsüne eklenir ve masaüstü kısayolu seçilebilir. Kaldırmak için Windows Ayarları’nda **Yüklü uygulamalar** bölümünü açın.
- **Taşınabilir ZIP** dosyasını yeni bir klasöre tamamen çıkarın ve SIMELVA-Studio.exe dosyasını çalıştırın. Her iki paket de .NET çalışma zamanını içerir.
- **Güncellemeleri denetle** yeni paketi indirir ve SHA-256 özetini kontrol eder. Eski kaynak deposuna bağlanan kurulumlarda [son sürümü](https://github.com/muratkorayozkan/simelva-studio-releases/releases/latest) elle indirin.

Setup kod imzası içermez. İndirdiğiniz dosyanın özetini PowerShell ile hesaplayıp aynı sürümdeki eşleşen .sha256 dosyasıyla karşılaştırabilirsiniz.

    Get-FileHash -Algorithm SHA256 .\SIMELVA-Studio-v0.20.0-Setup-win-x64.exe

## v0.20.0 · SO₂ korozyon düzeneği

- SO₂ sahnesinde harici kutunun iç ölçülerinden hacim ve saatlik atmosfer değişimi hesaplanır. İç devirdaim ayrı tutulur.
- **§6.9 · Hesap ve kanıtlar** ekranında maruziyet, kurutma, toparlanma ve tepki eşiği sınırları incelenebilir.
- **Boş şablon** ile CSV başlıklarını alın. **CSV incele** ile eksik zaman aralıklarını, sınır dışında geçen tahmini süreleri ve toplam SO₂ maruziyetini görüntüleyin.
- İlk ve son kontak direncini girerek değişimi mΩ ve yüzde olarak karşılaştırın. JSON kanıt dosyası analiz özetini saklar. Ham CSV’yi ayrıca koruyun.

Hesaplar fiziksel test kayıtlarının değerlendirilmesine yardımcı olur. Tek başına malzeme kaybını veya EN 54-20 uygunluğunu göstermez.

## v0.19.0 ile gelenler

| Alan | Değişiklik | Kullanım |
|---|---|---|
| Kabin içi akış | 2.100 parçacık, fanın ürettiği akışı ve DUT çevresindeki yön değişimlerini gösterir. | Testi başlatın veya oynatın. Maviden kırmızıya renk geçişi göreli hızı gösterir. Oynatma hızı renk ölçeğini değiştirmez. |
| ASD ve Bakır Serpantin | Dış taşınım ve montajlı TMP20 sensörünün gecikmesi birlikte tahmin edilir. | DUT ayarlarında 2–5 m/s aralığında başlangıç hızını girin ve hız tahmini düğmesine basın. Düğme iki alanı değiştirir. |
| Weiss ölçüm düzeltmesi | Kabin kontrolü ve sabit fan ayarındaki örnekleme debisi ölçümlere göre güncellendi. | **İklim ve DUT ayarları → Kabin kontrolü** bölümünde açıp kapatın. Karşılaştıracağınız koşularda aynı seçimi kullanın. |
| Nem ve yoğuşma | Askıdaki su damlacıkları ile yüzeyde biriken su ayrı izlenir. | Raporda sisin en yüksek ve son değerlerini, yüzey suyunu ve nem grafiğini birlikte inceleyin. |

**Eski senaryoları yeniden çalıştırırken** sıcaklık, debi ve sensör eğrileri değişebilir. Önceki raporu saklayın. Başlangıç hızını, serpantin ölçülerini, sensör gecikmesini ve kontrol ayarlarını karşılaştırın.

## Laboratuvar düzenekleri

| Düzenek | Kullanılabilen işlevler |
|---|---|
| İklimlendirme · Weiss ClimeEvent C/1000/40/3 | Sıcaklık ve nem programları, DUT tepkisi, 3B oynatma, ölçüm karşılaştırması ve rapor |
| Tepki Eşik Değeri ve Kalibrasyon · Lorenz Test Tüneli | 3B sahne, etkileşimli düzenek anatomisi ve fiziksel test kanıtları |
| SO₂ Korozyon · Zararlı Gazlar Test Düzeneği | Nüve kabini ve ayrı maruziyet kutusunun 3B görünümü, gereksinimler ve test kanıtları |

Lorenz için sanal hesap modeli ve SO₂ için malzeme hasarı tahmini geliştirme aşamasındadır.

## İlk sanal test

1. **Sahne** bölümünde Weiss kabinini seçin. **İç görünüm** ile kabini açın. Tam ekran için **F11**, geri dönmek için **Esc** kullanın.
2. **Test profili** bölümünde kuru sıcak, soğuk veya nemli sıcak şablonunu seçin. **Programı düzenle** ekranında rampa, bekleme ve kararlılık koşullarını kontrol edin.
3. **İklim ve DUT ayarları** bölümünde özel DUT, ASD veya ASD ve Bakır Serpantin seçin. Serpantinsiz ASD seçimi cihazın ısıl tepkisini hesaplar. Boru çıkışı ve TMP20 tahmini için serpantinli seçimi kullanın.
4. Testi başlatın. Sahne altındaki grafikten etkin fazı ve kalan süreyi takip edin. Oynatmayı 60×, 300× veya 600× hızında inceleyin. Duraklatıldığında akış gizlenir.
5. **Sonuçlar** bölümünde kabin kararlılığını, cihazın yüzey ve çekirdek sıcaklıklarını inceleyin. **Test raporunu kaydet** ile oluşturulan ZIP’i çıkarıp report.html dosyasını açın.

## Ölçüm, analiz ve raporlama

- **Ölçüm ve Kalibrasyon** bölümünde aynı koşuya ait Weiss, PLC ve ASD kayıtlarını içe aktarın. Ölçüm saatlerini hizalayın. Bir koşuda seçtiğiniz katsayıları farklı bir koşuda sınayın.
- **Duyarlılık analizi** ile serpantin ve sensör parametrelerindeki değişimlerin TMP20 yanıtına etkisini karşılaştırın. Morris analizi, hedef değişimin %90’ına ulaşma süresini etkileyen girdileri sıralar.
- **Test geçmişi** ekranında Ctrl ile iki koşu seçerek ortak zaman aralığını karşılaştırın. Rapor paketi grafikler, JSON senaryosu ve dakikalık CSV sonuçlarını içerir.
- **SIMELVA IQ** yerel modelle test sonuçları hakkında soruları yanıtlar. Türkçe veya İngilizce kullanım adımları için **F1** ile kılavuzu açın.

## Sonuçları yorumlama

Akış görünümü kabin içindeki dolaşımı temsil eder. Fiziksel CFD doğrulaması henüz yapılmadı. Sensör gecikmesi ve ısı transferi tahminleri düzeneğe bağlıdır. Sanal sonuçlar tek başına EN 54-20 uygunluğu veya fiziksel kalibrasyon kanıtı sağlamaz.

## Destek

[Güvenlik politikası](SECURITY.md) · [Davranış kuralları](CODE_OF_CONDUCT.md)

## Lisans

SIMELVA Studio © 2026 Murat Koray Özkan. [Tüm hakları saklıdır](LICENSE). [Üçüncü taraf bildirimleri](THIRD-PARTY-NOTICES.md) ve [çalışma zamanı lisansları](licenses) ayrıca yayımlanır.
