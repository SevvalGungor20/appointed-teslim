# Appointed | Yapay zekâ kullanım günlüğü

**Kapsam**

İlk taslağı öğrenci kurdu, arayüzü Appointed’a uyarladı ve Vue kodunun büyük bölümünü yazdı. Aşağıdaki kayıtlar Claude Code’un geliştirme ve testlerde, Codex’in proje belgelerini düzenlerken üstlendiği işleri özetler.

**Kayıt yöntemi**

Codex bu günlüğü 22, 25 ve 26 Aralık 2026 tarihli çalışma notlarından derledi. Tırnak içindeki kullanıcı istemleri doğrudan aktarıldı, diğer talepler özetlendi. Test sonuçları çalışma sırasında denenen sürüme aittir.

## Taslakta eksik kalan ekranlar

- **İstem** — Taslağı referans site ve ödev gereksinimleriyle karşılaştırarak eksik ekranları belirle.
- **İşlem** — Öğrencinin hazırladığı tek sayfalık taslak incelendi. Menü bağlantıları izlendi ve sayfa listesi çıkarıldı.
- **Sonuç** — Hesap ve yardım ekranları plana eklendi. Menü ve yazı tipi farklılıkları nedeniyle öğrenci, görsel düzenlemelerde Appointed sitesini esas aldı.

## Ürün fotoğraflarının yerine çizim

- **İstem** — Katalogdaki ürün fotoğrafları için ödev kurallarına uygun alternatifler hazırla.
- **İşlem** — Ürünlere özgü SVG çizimleri üretildi. İlk sürümde görsel klasörünün tamamını silen [üretim betiği](scripts/generate-catalog.ts) düzeltildi.
- **Sonuç** — Temizleme işlemi eski SVG çıktılarıyla sınırlandı. Çizimlerin toplu incelemesinde bir kutunun gölgesinde gri bir blok tespit edildi.

## Testten geçen yanlış ürün bilgisi

- **İstem** — Katalog için ürün bilgilerini ve açıklamalarını hazırla.
- **İşlem** — Claude Code’un büyük boy olarak tanımladığı The Workbook kaynakla karşılaştırıldı. Ürünün kompakt olduğu doğrulandı ve açıklama düzeltildi.
- **Sonuç** — Veri biçimini denetleyen otomatik testler yanlış boyut bilgisini yakalamadı. Hata, ürün açıklamasının elle karşılaştırılmasıyla bulundu.

## “pen” aramasında önce planlayıcı çıkması

- **İstem** — Katalog aramasının sonuç sırasını kontrol et.
- **İşlem** — “pen” sorgusunda, açıklamasında bu sözcük geçen bir planlayıcı kalemlerden önce listelendi. Sıralamada ürün başlığına öncelik verildi.
- **Sonuç** — [API testine](api/api.test.ts) başlık eşleşmelerinin yalnızca açıklamada eşleşen ürünlerden önce geldiğini denetleyen bir kontrol eklendi.

## Firebase’i yerelde çalıştırmak

- **İstem** — Üyelik işlemlerini yerel verilerle denemek için Firebase emülatörünü çalıştır.
- **İşlem** — Java geçici klasöre erişemediği için emülatör başlatılamadı. [Başlatma betiğinde](scripts/emulators.ts) proje içindeki bir klasör geçici dizin olarak tanımlandı.
- **Sonuç** — Emülatörde kayıt, giriş ve çıkış denendi. Gerçek Firebase projesini, üyelik ayarlarını ve veritabanını öğrenci konsolda kurdu.

## Dar ürün kartlarında taşma

- **İstem** — Ürün kartlarını farklı genişliklerde kontrol et.
- **İşlem** — Dar sütunlarda renk seçeneklerinin komşu karta taştığı görüldü. [Ürün kartının](app/components/molecules/ProductCard.vue) renk alanı, kartın kendi genişliğine göre düzenlendi.
- **Sonuç** — Dar kartlarda renk seçeneklerinin yan ürüne taşması giderildi.

## The Notebook sayfasındaki seçenekler

- **İstem** — Öğrenci referans ekran görüntüsünü paylaşarak “bak interios kısmı var burda bu nedir” diye sordu. Karşılaştırmanın ardından “Evet, benzet” talimatını verdi.
- **İşlem** — Altı yerleşim farkı belirlendi. Galeri ve seçeneklerin görünümü düzenlendi. Galeride şerit oluşturan zemin rengi çizimlerden kaldırılarak sayfaya taşındı.
- **Sonuç** — Üç ürün sayfası altı ekran genişliğinde kontrol edildi. Yatay taşma görülmedi.

## Adres tamamlanınca kendiliğinden açılan ödeme ekranı

- **İstem** — Üç adımlı ödeme akışını tarayıcıda dene.
- **İşlem** — Adres eksikken URL’de `?step=payment` kaldığı için son alan doldurulduğunda ekran kendiliğinden ilerliyordu. [Adım geçişi](app/composables/useCheckout.ts) düzeltilerek açılamayan adım URL’den temizlendi.
- **Sonuç** — Birim testlerinin yakalamadığı hata tarayıcıda ortaya çıktı. Düzeltmeden sonra adresin tamamlanması tek başına ödeme ekranını açmadı.

## Açık menüde görünmeyen çizgi

- **İstem** — Üst menüyü referans görünümle karşılaştır.
- **İşlem** — Ekran görüntüsünde açık menünün alt çizgisi görünmüyordu. Vue’nun `ref()` ile oluşturduğu nesne, özgün menü öğesiyle aynı referansı taşımıyordu. [Üst menüde](app/components/organisms/SiteHeader.vue) `shallowRef` kullanıldı.
- **Sonuç** — Açık öğenin alt çizgisi görünür hâle geldi. Tip kontrolü bu görsel hatayı tespit etmemişti.

## Hızlı kaydırınca gizli kalan kartlar

- **İstem** — “gerçek sayfadaki animasyonları da gerçekleştir”
- **İşlem** — Ana sayfa başlıklarına ve kartlarına kaydırma sırasında belirme efekti eklendi. Hızlı kaydırmada bazı öğeler gizli kalınca [görünürlük gözlemcisinin](app/plugins/reveal.ts) izlediği alan yukarı doğru genişletildi.
- **Sonuç** — Tekrarlanan hızlı kaydırma denemelerinde gizli kalan öğe görülmedi.

## Giriş sırasında favorileri korumak

- **İstem** — Misafirin seçtiği favorilerin üye girişinde korunmasını kontrol et.
- **İşlem** — Oturum bilgisi iki aşamada geldiğinde ikinci bildirim işlenmiş sayılıyor ve buluttaki liste okunmuyordu. Eşitleme mantığı düzeltildi.
- **Sonuç** — [Hesap testleri](tests/account.test.ts) misafir listesinin hesaba aktarılmasını ve Firebase yüklenirken seçilen favorinin korunmasını kapsıyor.

## Defter önerilerinde eksik sonuç

- **İstem** — Defter önerilerini farklı cevap birleşimleriyle sına.
- **İşlem** — [Otomatik test](tests/content.test.ts) bütün cevap birleşimlerini taradı. Bir durumda üç yerine iki ürün önerildiği görüldü ve öneri mantığı düzeltildi.
- **Sonuç** — Test her cevap birleşiminde üç öneri döndüğünü ve önerilen ürünlerin katalogda bulunduğunu denetliyor.

## Firestore kurallarının denetlenmesi

- **İstem** — Sepet, adres ve yorum erişimlerini doğrula. Güncel Firestore kurallarını yayımla.
- **İşlem** — [Emülatör testlerinde](tests/firebase.test.ts) başka bir üyenin özel verilere erişimi ve yorum sınırları kontrol edildi. Asistanın tarayıcısında yayımlama işlemi engellendiği için kuralları öğrenci kendi tarayıcısından yayımladı.
- **Sonuç** — Dokuz Firebase testi geçti. Yayımdan sonra oturum açmadan yapılan kontrolde yorumlar okunabildi, özel verilere erişim reddedildi.

## Ödevdeki Nuxt sürümüne geçiş

- **İstem** — “Nuxt 3'e geçir”
- **İşlem** — Mevcut projede [Nuxt sürümü](package.json) 4.7.1’den 3.21.11’e geçirildi. Testler Vitest’e taşındı. Mevcut sayfa ve bileşen kodu korundu.
- **Sonuç** — Derleme, tip kontrolleri ve o aşamadaki 58 birim ve API testi geçti.

## Son denemede kaybolan sepet

- **İstem** — “bi tam çalıştır” · Öğrenci, tespit edilen sepet hatasının düzeltilmesini onayladı.
- **İşlem** — Sayfa hazır olmadan eklenen ürün yenilemede kayboluyor, üye girişinde de buluttaki sepet yeni ürünün üzerine yazabiliyordu. Claude Code [eşitleme kodunu](app/services/cart-sync.ts) düzeltti ve [iki test](tests/cart-sync.test.ts) ekledi.
- **Sonuç** — Düzeltme geri alındığında iki test de başarısız oldu. Düzeltilmiş sürümde toplam 60 birim ve API testi geçti.

**Proje belgelerinin düzenlenmesi · Codex**

- **İstem** — Öğrenci, kendi katkılarının ve yapay zekâ desteğinin ayrı anlatılmasını istedi.
- **İşlem** — Codex [README](README.md) ve [rapordaki](docs/RAPOR.md) katkı açıklamalarını düzenledi. Kaynak günlüğünü inceleyerek Nuxt sürüm geçişini ilk kurulumdan ayırdı.
- **Sonuç** — Günlükte yapay zekâ desteğine ilişkin 15 örnek, istem, işlem ve sonuç başlıklarıyla belgelendi.
