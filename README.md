# BulKazan

E-ticaret mağazaları için geliştirdiğim oyunlaştırılmış kampanya platformu. Ziyaretçi mağazada kısa bir dikkat oyunu oynar, kazandığı kuponu ödeme adımında kullanır.

**Rol:** Tek geliştirici; ürün tasarımı, mimari, geliştirme ve canlı ortam yönetimi<br>**Durum:** Canlıda, [bulkazan.ferbix.com](https://bulkazan.ferbix.com)

<p><picture>
  <source media="(max-width: 600px)" srcset="gorsel/bulkazan-tel.png">
  <img src="gorsel/bulkazan.png" width="100%" alt="BulKazan ekranları: ödüllerin bardakların altında gösterildiği oyun ve kazanılan kupon kodu.">
</picture></p>

## Öne Çıkanlar

- **Eşzamanlılık:** Aynı anda 200 talep gönderilen yük testinde kupon sınırı aşılmadı.
- **Performans:** Her mağaza sayfasında çalışan kritik sorgu, 20.000 oyunluk test verisinde 112 ms'den 1,1 ms'ye indi.
- **Güvenilirlik:** 470'ten fazla otomatik test; kupon sınırlarını, lisansı, suistimal korumasını ve uçtan uca oyun akışını sınar.

## Teknik Zorluk

Kupon dağıtan bir oyun, mağaza için doğrudan maliyettir. Sonucun tarayıcıdan değiştirilememesi, kupon sınırının yoğun trafikte aşılmaması ve aynı kişinin tekrar tekrar kupon alamaması gerekir.

## Mimari ve Çözümler

### Sunucu Otoritesi

Oyunun kurulumu ve sonucu sunucuda, kriptografik rastgelelikle belirlenir. Tarayıcı yalnızca ziyaretçinin seçimini iletir; sonucu etkileyemez.

### Eşzamanlılık Kontrolü

Kupon sınırı, kampanya satırı `SELECT ... FOR UPDATE` ile kilitlenerek tek veritabanı işleminde denetlenir. Böylece yoğun trafikte bile fazladan kupon dağıtılmaz.

### Suistimal Koruması

Hesap, e-posta, cihaz ve ağ düzeyindeki kurallar birlikte çalışır. Cihaz ve ağ kimlikleri HMAC-SHA256 özetiyle karşılaştırılır. Sınırlar, aynı mobil ağı paylaşan gerçek müşterileri engellemeyecek şekilde dengelendi.

### Sorgu Optimizasyonu

Mağaza sayfalarında çalışan sorguyu yalnızca gereken veriyi okuyacak şekilde yeniden tasarladım.

## Teknoloji Yığını

`TypeScript` `Next.js` `React` `PostgreSQL` `Prisma` `GraphQL` `Docker`

<sub>Bu depo ürünün tanıtım sayfasıdır; kaynak kodu gizlidir.</sub>
