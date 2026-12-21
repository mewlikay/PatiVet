# PatiVet: Veteriner Klinik Otomasyonu – Proje Raporu

**Hazırlayanlar:** Mehlika Demir (253405042), Serra Usta (253405092)

## 1. Projenin Amacı
PatiVet, bir veteriner kliniğinin hasta kaydı, randevu, muayene, aşı takibi ve ödeme işlemlerini tek programda toplayan masaüstü uygulamasıdır.

**Teknolojiler:** Java 17, Swing (arayüz), JDBC, SQLite (veritabanı), Maven.

## 2. Sistemin İşleyişi
Açılış ekranında iki giriş yolu vardır: hayvan sahipleri için **online randevu portalı** ve **personel girişi**. Portalda sahip, TC Kimlik No ve telefonla tanınır; hekim ve boş saat seçip randevu alır, isterse kartla (demo) öder. Muayeneden sonra memnuniyet anketi doldurabilir.

Personel, rolüne göre farklı ekranlar görür:

- **Yönetici:** personel, çalışma saatleri, izinler, ödemeler, raporlar ve güvenlik ayarlarını yönetir.
- **Sekreter:** sahip ve hasta kaydı, randevu ve tahsilat işlerini yürütür; teşhis ve tedavi bilgilerini göremez.
- **Veteriner hekim:** kendi hastalarının muayene sonuçlarını girer ve aşı uygular.

## 3. Personel Giriş Bilgileri (örnek veriler)

| Kullanıcı adı | Şifre | Kişi | Rol |
|---|---|---|---|
| admin | admin123 | Klinik Yöneticisi | Yönetici |
| sekreter | 1234 | Ece Yılmaz | Sekreter |
| veteriner | 1234 | Dr. Deniz Aksoy | Veteriner hekim |
| burak | 1234 | Dr. Burak Tan | Veteriner hekim |
| melis | 1234 | Dr. Melis Er | Veteriner hekim |
| can | 1234 | Dr. Can Öztürk | Veteriner hekim |

*Bu hesaplar yalnızca deneme ve sunum içindir; gerçek kullanımda şifreler değiştirilmelidir.*

## 4. Veritabanı ve Güvenlik
Veritabanında **15 tablo ve 5 görünüm** bulunur (sahipler, hayvanlar, muayeneler, aşılar, ödemeler vb.). Şifreler tuzlanmış PBKDF2 özetiyle saklanır. 5 hatalı girişte hesap 5 dakika kilitlenir, 5 dakika işlem yapılmazsa ekran kilitlenir. Hasta kayıtlarına erişimler günlüğe yazılır; kart numarasının yalnızca son 4 hanesi saklanır.

## 5. Kullanılan Programlama Konuları
Kapsülleme, kalıtım, soyut sınıf, arayüz, çok biçimlilik, generics, koleksiyonlar, istisna yönetimi, thread, dosya işlemleri, transaction ve tasarım desenleri (Singleton, Factory, DAO).

## 6. Çalıştırma
Proje IntelliJ IDEA ile açılır, Maven bağımlılıkları yüklenir ve `Main.java` çalıştırılır. İlk açılışta `pativet.db` dosyası örnek verilerle otomatik oluşur.
