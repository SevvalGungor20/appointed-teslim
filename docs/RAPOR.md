# Proje raporu: Appointed ön yüzü

**Hazırlayan:** Şevval Güngör, 230101049
**Referans site:** https://appointed.co

## 1. Amaç ve kapsam
Kırtasiye mağazası appointed.co'nun kullanıcıya açık sayfaları ve pencereleri Nuxt ile yeniden geliştirildi: alışveriş
ve üç adımlı demo ödeme, üyelik ve hesap sayfaları, içerik sayfaları, blog ve bütün çekmece ile pencereler.

## 2. Mimari kararlar
- **Atomic Design:** 16 atom, 37 molekül, 50 organizma, 6 şablon ve 28 sayfa dosyası var. Atom ve moleküller store'a veya
  API'ye erişmez; veri prop ile girer, olay emit ile çıkar.
- **Render modları:** Nadiren değişen sayfalar SSG, filtreye ve kataloğa bağlı sayfalar SSR, kişiye özel sayfalar CSR.
- **Veri:** Katalog Express ve JSON'dan, kişisel veri Firebase'den gelir. Kişisel veriyi `firestore.rules` korur.

[README](../README.md) sayfa listesini, render seçimlerini ve veri akışını içerir.

## 3. Kendi çalışmam ve yapay zekâ desteği

İlk taslağı ben kurdum. Arayüzü Appointed’a benzetmek için sayfa düzeni ve görsel ayrıntılar üzerinde
çalıştım. Vue kodunun büyük bölümünü ben yazdım. Firebase projesini konsolda kurup kuralları yayımladım.

Claude Code’dan özellikle Firebase bağlantıları, testler ve hata ayıklama için destek aldım. Örneğin
ürün sayfasındaki farkları ekran görüntüsüyle gösterdim. Galeri ve renk seçeneklerinde ince ayar yaparken
yardım aldım. Sepet sorununda ise asistan düzeltmeyi ve iki testi yazdı. Kurulum, API ve bazı bileşenlerin
geliştirilmesinde de destek aldım. Codex ile README’yi, raporu ve yapay zekâ kullanım günlüğünü düzenledim.
[Çalışma günlüğü](../AI-LOG.md) bu örnekleri ve kontrolleri içerir.

## 4. Zorluklar ve yapay zekânın yetersiz kaldığı noktalar
| Hata | Nasıl bulundu | Çıkarılan ders |
|---|---|---|
| Görseller orijinal siteden indirilmişti, oysa ödev belgesi bunu yasaklıyor | Belgeyle madde madde karşılaştırma | Kurallar en başta kural dosyasına yazılmalı |
| Ana sayfada orijinalle aynı kalan metinler vardı | İki siteyi yan yana okuma | "Yeniden yazıldı" demek yetmez, karşılaştırmak gerekir |
| Adres formu dolunca ödeme adımına kendiliğinden atlıyordu | Tarayıcı denemesi | Testlerin geçmesi akışın doğru olduğunu göstermez |
| Buton durumu sunucuda ve tarayıcıda farklıydı (hydration mismatch) | Tarayıcı konsolu | SSR'da ilk HTML iki tarafta aynı olmalı |
| Açık menünün çizgisi görünmüyordu; `ref()` nesneyi proxy'ye sarıyordu | Ekran görüntüsü | Tip kontrolü her hatayı yakalamaz |
| Ürün açıklamalarında yanlış bilgiler vardı | Kaynakla elle karşılaştırma | Testler biçimi doğrular, anlamı değil |
| Girişten sonra buluttaki favoriler okunmuyordu | Birim testi | Eşzamansız durum değişimi test edilmeli |

## 5. Doğrulama
- Son sepet düzeltmesiyle 60 birim ve API testi geçti. Önceki emülatör denemesinde 9 Firebase testi geçti.
- Lighthouse mobil performans puanı beş sayfada 94 ile 98 arasında, erişilebilirlik 100.
- Sayfalar telefon, tablet ve masaüstü genişliklerinde tarandı; bulunan taşmalar düzeltildi.
- Üyelik, ödeme, adres ve yorum akışları Firebase emülatörüyle tarayıcıda denendi.

## 6. Orijinalden farklar ve sınırlar
- Orijinaldeki üç yazı tipi ücretli olduğu için Google Fonts'taki benzerleri kullanıldı.
- Ürün resimleri, logo ve afişler bu proje için çizildi; ürünler orijinaldeki gibi fotoğrafla görünmüyor.
- Ürünlerin 42'si orijinal katalogdakilere dayanıyor, 68'i ve üç marka uydurma.
- Ödeme demodur; vergi, kargo ve mağaza listesi örnektir, ödül puanları toplanmaz.
- Sipariş tutarı tarayıcıda hesaplanıyor. Gerçek bir mağazada bunu sunucu yapmalıdır.
