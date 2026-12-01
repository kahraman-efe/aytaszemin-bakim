# Aytaş Zemin Mühendislik – Web Sitesi Bakım ve İyileştirme

Bu depo, [aytaszemin.com](https://www.aytaszemin.com) için yaptığım bakım ve iyileştirme çalışmalarının kaydıdır. Sitenin kendisi WordPress + Elementor ile çalışmaktadır; bu depoda **site dosyaları veya yedekler yoktur**, yalnızca yapılan işlerin belgesi bulunur.

- **Altyapı:** WordPress, Elementor (ücretsiz sürüm), Hello teması, ElementsKit, MetForm, All in One SEO, LiteSpeed Cache, Imunify Security
- **Rolüm:** Site bakımı, içerik güncelleme, hata düzeltme

---

## 30.11.2026 – İlk bakım günü

### 1. Yedekleme
- cPanel üzerinden sitenin tam yedeği alındı (site dosyaları + veritabanı).
- **Tespit:** Sitede daha önce hiç otomatik yedek bulunmuyordu.

### 2. Genel ayarlar
| Sorun | Yapılan |
|---|---|
| Site sloganı WordPress'in varsayılanı olan "My WordPress Blog" olarak kalmıştı ve paylaşılan linklerde görünüyordu | Firmaya uygun bir sloganla değiştirildi |
| Saat dilimi UTC+0 idi (Türkiye'den 3 saat geri) | İstanbul olarak düzeltildi |

### 3. Altbilgi (footer)
| Sorun | Yapılan |
|---|---|
| Telif yazısı "Copyright © 2025 Aytas ... All rights reserved" (eski yıl, yanlış yazım, İngilizce) | "© 2026 Aytaş Zemin Mühendisliği. Tüm hakları saklıdır." olarak güncellendi |
| "Galeri" bölümü Elementor **Pro** gerektiren bir widget kullanıyordu, Pro lisansı olmadığı için ziyaretçilere boş görünüyordu | Pro widget kaldırıldı, yerine ücretsiz "Temel Galeri" ile 6 fotoğraflık galeri eklendi (3 sütun, tıklayınca büyüyen) |

### 4. WhatsApp iletişim butonu
- Sitede WhatsApp ile iletişim imkânı yoktu.
- **Joinchat** eklentisi kuruldu; sağ alt köşeye sabit WhatsApp butonu, karşılama mesajı ve hazır mesaj eklendi.
- Mobilde test edildi, çalışıyor.

### 5. İletişim formu
- İletişim sayfasında "formu gönderin" yazmasına rağmen **form yoktu.**
- **MetForm** ile yeni form oluşturuldu: Ad, Soyad, E-posta, Telefon, Mesaj.
- Tüm alanlar Türkçeleştirildi, başarı mesajı ve yöneticiye e-posta bildirimi ayarlandı.
- Ayarlanmamış reCAPTCHA alanı, formun gönderimini engellememesi için kaldırıldı.
- Form test edildi, çalışıyor.

---

## Tespit edilen ve sıradaki işler

### Hızlı düzeltmeler
- [ ] Makine parkuru sayfasındaki yazım hataları (Zoomline → Zoomlion, Furukowa → Furukawa, makinası → makinesi)
- [ ] Yarım kalan Google açıklamalarının (meta description) yeniden yazılması
- [ ] WhatsApp butonundaki İngilizce "Open Chat" yazısının Türkçeleştirilmesi
- [ ] Altbilgi menüsüne Referanslar ve Makine Parkuru'nun eklenmesi

### İçerik
- [ ] 20 referans projesine yıl ve teknik detay eklenmesi
- [ ] Hakkımızda sayfasına kuruluş yılı, proje sayısı ve sertifikaların eklenmesi
- [ ] Stok fotoğrafların gerçek şantiye fotoğraflarıyla değiştirilmesi

### Teknik / SEO
- [ ] Tüm görsellere alternatif metin (alt text) eklenmesi
- [ ] Bekleyen 12 WordPress/eklenti güncellemesinin kontrollü yapılması
- [ ] Düzenli otomatik yedekleme kurulması
- [ ] Site simgesinin (favicon) eklenmesi
