**-FOREST RANGER-**

**Sık Ormanlık Alanlarda Arama-Kurtarma Drone'u**

<img width="1672" height="941" alt="458E3060-932F-4EE7-8C4E-AE76A7A7F180" src="https://github.com/user-attachments/assets/0de387ca-f308-4218-9190-d2e124873da9" />

**Projenin Amacı**

Forest Ranger projesinin amacı, sık ormanlık alanlarda kaybolan veya mahsur kalan kişilerin bulunmasına yönelik teknolojik bir destek sistemi geliştirmektir.

Otonom uçuş, termal görüntüleme ve görüntü işleme teknolojilerinin bir araya getirilmesiyle arama-kurtarma çalışmalarına yardımcı olunması hedeflenmektedir.

**Sınırlamalar ve Uyarı**

"Bu GitHub deposu bir ders projesi konseptini temsil etmektedir.

Sistem uçuşa hazır, sertifikalı veya gerçek arama-kurtarma operasyonlarında kullanımı onaylanmış bir ürün değildir.

Gerçek operasyonlar için yetkili kurumların izinleri, eğitimli pilotlar, uygun güvenlik prosedürleri ve kapsamlı saha testleri gereklidir."


**B.1**

**Proje Özeti**

Forest Ranger, kaybolan veya mahsur kalan kişilerin bulunmasına yardımcı olmak amacıyla geliştirilen bir arama-kurtarma drone konseptidir.

RGB ve termal kameralar kullanarak ormanlık alanları tarar. Olası insan belirtilerini tespit ederek arama ekiplerine görüntü ve koordinat bilgisi iletir.

Projenin temel amacı, arama-kurtarma ekiplerinin çalışmalarını hızlandırmak ve geniş alanların daha verimli taranmasını sağlamaktır.

**Sistem Mimarisi**

Projede kullanılması planlanan temel donanım ve yazılımlar:

- **Uçuş Kontrolcüsü:** Pixhawk sınıfı kontrolcü
- **Flight Stack:** PX4
- **Yer Kontrol İstasyonu:** QGroundControl
- **Haberleşme:** MAVLink telemetri bağlantısı
- **Sensörler:** GNSS, IMU, pusula, barometre ve mesafe sensörleri
- **Kameralar:** RGB kamera ve termal kamera
- **Yardımcı Bilgisayar:** Raspberry Pi / NVIDIA Jetson

**B.2**

**MVP – Temel Özellikler**

MVP (Minimum Viable Product), bir projenin temel amacını gerçekleştirebilmesi için gereken en küçük çalışan sürümüdür.

Yani drone'un ilk sürümünde bulunması gereken en önemli 5 özelliği belirlememiz gerekiyor.
1. GPS ile otonom uçuş
- Drone ne yapabilmeli? Önceden belirlenen GPS noktalarına otomatik olarak gidebilmeli.
- Neden gerekli? Tarlanın farklı bölgelerini insan müdahalesi olmadan inceleyebilmek için gereklidir.
- Yazılımsal olarak nasıl gerçekleştirilir? PX4 veya ArduPilot uçuş yazılımı ve GPS modülü kullanılır. QGroundControl üzerinden görev noktaları belirlenir.
2. Kamera ile görüntü alma
- Drone ne yapabilmeli? Uçuş sırasında tarım arazisinin fotoğraflarını çekebilmeli.
- Neden gerekli? Bitkilerin gelişimini gözlemlemek ve sorunlu bölgeleri belirlemek için gereklidir.
- Yazılımsal olarak nasıl gerçekleştirilir? Drone'a kamera bağlanır. Kamera, uçuş kontrolcüsünden veya yardımcı bilgisayardan gelen komutlarla belirli noktalarda görüntü alacak şekilde ayarlanır.
3. Telemetri ile veri aktarımı
- Drone ne yapabilmeli? Konum, yükseklik ve pil bilgilerini yer kontrol istasyonuna gönderebilmeli.
- Neden gerekli? Operatörün drone'un durumunu sürekli takip edebilmesi için gereklidir.
- Yazılımsal olarak nasıl gerçekleştirilir? MAVLink protokolü ve telemetri modülü kullanılır.
4. Pil seviyesi kontrolü
- Drone ne yapabilmeli? Pil seviyesini sürekli kontrol etmeli ve pil azaldığında uyarı vermeli.
- Neden gerekli? Drone'un uçuş sırasında enerjisinin bitmesini ve düşmesini önlemeye yardımcı olur.
- Yazılımsal olarak nasıl gerçekleştirilir? Pil sensöründen alınan veriler uçuş kontrol yazılımı tarafından takip edilir. Belirlenen kritik seviyeye ulaşıldığında uyarı veya dönüş komutu verilir.
5. Failsafe güvenlik sistemi
- Drone ne yapabilmeli? GPS, kumanda veya haberleşme bağlantısı gibi önemli sistemlerde sorun oluştuğunda güvenli moda geçebilmeli.
- Neden gerekli? Olası kazaları ve kontrol kaybını önlemek için gereklidir.
- Yazılımsal olarak nasıl gerçekleştirilir? PX4 veya ArduPilot içerisindeki failsafe ayarları kullanılır. Arızanın türüne göre eve dönüş veya güvenli iniş davranışı belirlenir.

**B.3**

**Flowchart**

Flowchart, drone'un görevine başladığı andan görevi bitirdiği ana kadar izlediği adımları görsel olarak gösterir.

Aşağıdaki akış şeması tarım dronumuzun çalışma mantığını anlatmaktadır.

<img width="2766" height="1798" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/721f2cc7-ec61-4604-894f-8a94a284848d" />

Akış şemasının açıklaması:
1. Drone açılır ve sensörler kontrol edilir.
2. GPS ve diğer sistemlerin çalışıp çalışmadığına bakılır.
3. Pil yeterliyse uçuş başlatılır.
4. Drone belirlenen GPS noktalarına gider.
5. Her noktada kamera ile görüntü alır.
6. Uçuş verileri yer istasyonuna gönderilir.
7. Görev tamamlanmadıysa diğer noktaya geçilir.
8. Görev tamamlandığında drone başlangıç noktasına döner.
9. Güvenli iniş yaparak görevini bitirir.
Bir sorun oluşursa normal uçuş akışı durdurulur ve Failsafe sistemi devreye girer.


**B.4**
**Pseudocode**

Pseudocode, bir programın nasıl çalışacağını herhangi bir programlama dilinin kurallarına bağlı kalmadan günlük ve anlaşılır cümlelerle anlatmaktır.

Akıllı Tarım Takip Dronumuzun görev algoritması:




    BAŞLA

    Drone sistemlerini çalıştır.

    GPS bağlantısını kontrol et.
    Sensörleri kontrol et.

    EĞER GPS çalışmıyorsa
        Hata mesajı ver.
        Uçuşu başlatma.
    DEĞİLSE
        Pil seviyesini kontrol et.

    EĞER pil yeterli değilse
        Uçuşu başlatma.
        Güvenli durumda kal.
    DEĞİLSE
        Uçuş görevini başlat.

    Belirlenen GPS noktalarını sırayla takip et.

    HER GPS noktasında:
            Konumu kontrol et.
            Kamerayla görüntü al.
            Görüntüyü kaydet.
            Telemetri verilerini gönder.

    EĞER pil kritik seviyedeyse
                Görevi durdur.
                Güvenli dönüş veya iniş yap.
                GÖREVİ SONLANDIR.
            BİTTİ

    EĞER bağlantı kaybolursa
                Failsafe sistemini çalıştır.
                Güvenli moda geç.
                GÖREVİ SONLANDIR.
            BİTTİ
            SON

    Kalkış noktasına geri dön.
                Güvenli iniş yap.
               Görev verilerini kaydet.
             BİTTİ
             GÖREVİ BİTİR.

**B.5**

**Görev Akış Şeması**

Drone'un hazırlık, kontrol, kalkış, tarama ve görev sonu süreçlerini gösteriyor.

<img width="1291" height="1841" alt="Analiz çıktısı 1" src="https://github.com/user-attachments/assets/efa25568-4f73-4e30-bd86-06ad0aa89be3" />



**Sistem ve Veri Akışı**

Pixhawk, PX4, Raspberry Pi / Jetson, kameralar, sensörler ve yer istasyonu arasındaki bağlantıları gösteriyor.


<img width="2006" height="1562" alt="mermaid-diagram-2" src="https://github.com/user-attachments/assets/3ddd1cbf-9143-4364-9c74-f5ec062b8852" />




**Güvenlik Yaklaşımı**

Sistemin güvenli çalışması için aşağıdaki durumlar dikkate alınmalıdır:

- GPS veya telemetri bağlantısının kesilmesi.
- Batarya seviyesinin kritik seviyeye düşmesi.
- Konum kestiriminde hata oluşması.
- Uçuş rotasının ağaçlar ve diğer engellerle kesişmesi.
- Termal görüntülerde yanlış pozitif tespitler oluşması.

Özellikle sık ormanlık alanlarda eve dönüş (RTL) rotası ağaçlarla kesişebileceğinden her saha için ayrıca değerlendirilmelidir.

Termal algılama tek başına kesin insan tespiti anlamına gelmez. Tespit edilen bulgular mutlaka operatör tarafından doğrulanmalıdır.

**B.6**

**Sorun ve Cozum Onerileri**

Projenin geliştirilmesi ve çalışması sırasında karşılaşılabilecek 5 olası sorun:

1. GPS sinyalinin kaybolması

Nedeni: Ağaçlar, yüksek binalar veya çevresel koşullar GPS sinyalini etkileyebilir.

Sisteme etkisi: Drone konumunu doğru belirleyemeyebilir ve yanlış rotaya gidebilir.

Çözüm: GPS bağlantısı sürekli kontrol edilmelidir. Konum bilgisi güvenilir olmadığında GPS'e bağlı otonom uçuş durdurulmalı ve uygun güvenli moda geçilmelidir.

2. Pilin hızlı tükenmesi

Nedeni: Drone'un fazla ağırlık taşıması, uzun süre uçması veya motorların fazla enerji harcaması.

Sisteme etkisi: Drone görevini tamamlayamadan enerjisi bitebilir.

Çözüm: Pil seviyesi sürekli takip edilmeli, uçuş süresi planlanmalı ve kritik pil seviyesinde güvenli dönüş veya iniş başlatılmalıdır.

3. Haberleşme bağlantısının kesilmesi

Nedeni: Drone ile yer kontrol istasyonu arasındaki mesafenin artması veya sinyal engelleri.

Sisteme etkisi: Operatör drone'un uçuş bilgilerini takip edemeyebilir ve yeni komut gönderemeyebilir.

Çözüm: Haberleşme bağlantısı sürekli izlenmeli ve bağlantı kesildiğinde önceden belirlenen Failsafe davranışı uygulanmalıdır.

4. Kameranın görüntü alamaması

Nedeni: Kamera bağlantısının kopması, donanımsal arıza veya yazılım hatası.

Sisteme etkisi: Tarım arazisinin görüntüleri alınamaz ve inceleme görevi eksik kalır.

Çözüm: Uçuştan önce kamera kontrolü yapılmalı ve görüntülerin kaydedilip kaydedilmediği kontrol edilmelidir.

5. Motor veya sensör arızası

Nedeni: Motorların aşırı ısınması, kablo bağlantılarının bozulması veya sensörlerin hatalı veri göndermesi.

Sisteme etkisi: Drone dengesini kaybedebilir ve uçuş güvenliği tehlikeye girebilir.

Çözüm: Uçuştan önce motorlar ve sensörler kontrol edilmeli, sensör verileri sürekli takip edilmeli ve ciddi arıza durumunda güvenli iniş uygulanmalıdır.


<img width="1536" height="1024" alt="2CF5DFD1-37F7-48A8-A725-BD60CF6A7067" src="https://github.com/user-attachments/assets/13d72c46-ce8e-4f4a-9f1d-aa44a16e51a8" />

