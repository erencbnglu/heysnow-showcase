# HeySnow

HeySnow markası için geliştirdiğim başvuru platformu ve yönetim paneli. Model, iş birliği ve müşteri içeriği başvurularını tek merkezde toplar, ekibin değerlendirme sürecini uçtan uca yönetir.

**Rolüm:** Arayüz tasarımı, full-stack geliştirme ve yayın<br>**Durum:** Canlı ortamda, [heysnow.co](https://heysnow.co)

<p><picture>
  <source media="(max-width: 600px)" srcset="gorsel/heysnow-tel.png">
  <img src="gorsel/heysnow.png" width="100%" alt="HeySnow yönetim paneli: fotoğraflı model başvuruları, klasör sekmeleri, arama ve filtreler.">
</picture></p>

## Problem

Herkese açık formlar kişisel veri ve fotoğraf toplar. Sistemin kötüye kullanımı engellemesi, verilere erişimi yetkiyle sınırlaması ve ekibe yoğun başvuruyu hızlı değerlendirebileceği bir çalışma alanı sunması gerekir.

## Nasıl Çözdüm

### Değerlendirme akışı

Django'nun yönetim altyapısı üzerine markaya özel bir panel tasarladım. Ekip başvuruları filtreler, klasörlere ayırır ve sırayla değerlendirir. Toplu işlemler satır kilidiyle tek veritabanı işleminde yürür, geri alınabilir ve işlem geçmişine kaydedilir.

<p><picture>
  <source media="(max-width: 600px)" srcset="gorsel/heysnow2-tel.png">
  <img src="gorsel/heysnow2.png" width="100%" alt="HeySnow başvuru sayfası: fotoğraflar, kişi bilgileri ve klasöre taşıma, bilgisayar ve telefon görünümü.">
</picture></p>

### Yetki ve medya güvenliği

Yetkiler başvuru bölümü bazında tanımlanır. Fotoğraflar herkese açık adreslerden sunulmaz: Django her istekte yetkiyi doğrular, dosyayı Nginx iletir. Yetkisiz istekler dosyanın varlığını dahi öğrenemez.

### Form güvenliği

Dosya türü, uzantıya değil dosya içeriğine göre doğrulanır. İmzalı form damgası ve PostgreSQL kilitleriyle çalışan istek sınırları, eşzamanlı ve otomatik gönderimleri engeller. Bu sınırlar kişisel veriyi açık biçimde değil, HMAC-SHA256 özeti olarak tutar.

### Görsel işleme

Her fotoğraf için üç boyutta WebP kopya arka planda üretilir. Orijinaller değişmeden korunur, kopyalar konum bilgisinden arındırılır. Panel yalnızca ihtiyaç duyduğu boyutu yükler.

### Veri koruma

Açık rıza onayı, zamanı ve onaylanan metnin sürümüyle birlikte kaydedilir.

### Test

101 otomatik test; yetkilendirmeyi, dosya doğrulamasını, eşzamanlı istekleri, istek sınırlarını ve panel akışlarını kapsar.

## Teknolojiler

`Python` `Django` `PostgreSQL` `Pillow` `JavaScript` `Nginx` `Gunicorn`

<sub>Görsellerdeki kişiler ve bilgiler örnektir. Bu depo tanıtım amaçlıdır, kaynak kodu gizlidir.</sub>
