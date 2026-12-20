# BulKazan

E-ticaret mağazaları için oyunlaştırılmış kampanya platformu. Ziyaretçi mağazada kısa bir dikkat oyunu oynar, kazandığı kuponu ödeme adımında kullanır.

**Rolüm:** Ürün tasarımı, yazılım geliştirme ve üretim altyapısı, tek geliştirici<br>**Durum:** Canlı ortamda, [bulkazan.ferbix.com](https://bulkazan.ferbix.com)

<p><picture>
  <source media="(max-width: 600px)" srcset="gorsel/bulkazan-tel.png">
  <img src="gorsel/bulkazan.png" width="100%" alt="BulKazan ekranları: ödüllerin bardakların altında gösterildiği oyun ve kazanılan kupon kodu.">
</picture></p>

## Problem

Kupon dağıtan bir oyun, mağaza için doğrudan maliyettir. Sonucun tarayıcıdan değiştirilememesi, kupon sınırının yoğun trafikte aşılmaması ve aynı kişinin defalarca kupon alamaması gerekir.

## Nasıl Çözdüm

### Sunucu otoritesi

Oyunun kurulumu ve sonucu sunucuda, kriptografik rastgelelikle belirlenir. Tarayıcı yalnızca ziyaretçinin seçimini iletir, sonucu belirleyemez.

### Eşzamanlılık kontrolü

Kupon sınırı, kampanya satırı `SELECT ... FOR UPDATE` ile kilitlenerek tek veritabanı işleminde denetlenir. Aynı anda 200 talep gönderilen testte sınır aşılmadı.

### Suistimal koruması

Hesap, e-posta, cihaz ve ağ düzeyindeki kurallar birlikte çalışır. Cihaz ve ağ kimlikleri HMAC-SHA256 özetiyle karşılaştırılır. Sınırlar, aynı mobil ağı paylaşan gerçek müşterileri engellemeyecek şekilde tasarlandı.

### Performans

Her mağaza sayfasında çalışan sorguyu yalnızca gereken bilgiyi okuyacak şekilde yeniden yazdım. Sorgunun süresi, 20.000 oyunluk test verisinde 112 ms'den 1,1 ms'ye indi.

### Test

470'ten fazla otomatik test; kupon sınırlarını, lisansı, suistimal korumasını ve uçtan uca oyun akışını sınar.

## Teknolojiler

`TypeScript` `Next.js` `React` `PostgreSQL` `Prisma` `GraphQL` `Docker`

<sub>Bu depo tanıtım amaçlıdır, kaynak kodu gizlidir.</sub>
