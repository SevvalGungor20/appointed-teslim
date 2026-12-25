# Appointed: Nuxt ile e-ticaret ön yüzü

[appointed.co](https://appointed.co) sitesinin ön yüzünün eğitim amacıyla yeniden geliştirilmiş hali.
Appointed ile bağlantısı yoktur, ödeme demodur. Ürün resimleri bu proje için çizildi, bazı ürün ve markalar uydurmadır.

**Teknolojiler:** Nuxt 3, Vue 3 (Composition API), TypeScript, Pinia, Express, Firebase, Vitest

## Neden bu site?
- **Tasarımını beğendim:** Az renk kullanan, sade ve tutarlı bir görünümü var. Aynı kart, düğme ve başlıklar birçok
  sayfada tekrar ediyor.
- **Boyutu ödeve uygundu:** Koleksiyon, ürün, blog, yardım ve hesap sayfaları var, yani farklı sayfa türlerini
  denemeye yetiyor. Yine de tek kişinin bitirebileceği büyüklükte.

## Projedeki katkım

İlk taslağı kurdum, arayüzü Appointed tasarımına uyarladım ve Vue kodunun büyük bölümünü yazdım.
Firebase entegrasyonu, testler, bazı bileşenler ve görsel ayrıntılar için yapay zekâdan destek aldım.
[Çalışma günlüğünde](AI-LOG.md) kararlarımı ve aldığım desteği örneklerle anlattım.

## Çalıştırma
Node.js 22.22.3+, 24.15+ veya 26+ gerekir. Firebase emülatörü ayrıca **Java 25 veya üstünü** ister; emülatör
kullanılmayacaksa Java gerekmez.

1. `npm install`
2. `.env.example` dosyasını `.env` adıyla kopyala ve Firebase değerlerini gir. Boş bırakılırsa alışveriş çalışır,
   üyelik, yorumlar ve sipariş geçmişi çalışmaz.
3. `npm run dev`, sonra http://localhost:3000

| Komut | İşi |
|---|---|
| `npm run dev` | Express (4000) ve Nuxt (3000) birlikte |
| `npm run dev:emulator` | Aynısı, Firebase yerine bu bilgisayardaki emülatörle (Java 25+) |
| `npm run seed:emulator` | Açık emülatöre örnek veri: test üyesi, 2 sipariş, adres, sepet, yorumlar |
| `npm test` | Tüm birim ve API testleri (Vitest) |
| `npm run test:firebase` | Firebase ve güvenlik kuralı testleri (Vitest, Java 25+) |
| `npm run typecheck`, `npm run typecheck:api` | Tip kontrolü |
| `npm run generate:catalog` | Kataloğu ve ürün çizimlerini `scripts/catalog` içindeki tanımlardan yeniden üretir |
| `npm run build` | Üretim derlemesi (API'yi kendisi açar) |
| `npx nuxt generate` | Bütün siteyi statik HTML üretir; önce `npm run start:api` ayrı bir terminalde açılmalıdır |

Derlenmiş siteyi denemek için `npm run start:api` ve `npm run preview` ayrı terminallerde çalıştırılır.

**Test üyesi:** `npm run dev:emulator` açıkken `npm run seed:emulator` çalıştırılır. Üyenin e-postası ve şifresi
[scripts/seed-emulator.ts](scripts/seed-emulator.ts) dosyasının başındadır; yalnızca emülatörde vardır.

### Firebase ile deneme

- **Yerel deneme** için `npm run dev:emulator` çalışırken başka bir terminalde `npm run seed:emulator` çalıştır.
  Bu akış [emulator.env](emulator.env) ayarlarını kullanır. Emülatör kapanınca örnek veriler silinir.
- **Kendi Firebase projenle denemek** için web uygulaması oluştur, Authentication içinde e-posta ve şifreyle
  girişi etkinleştir ve Firestore veritabanı aç. [.env.example](.env.example) içindeki dört
  `NUXT_PUBLIC_FIREBASE_*` alanını web uygulamasının yapılandırmasından doldur. `.env` dosyasını Git’e ekleme.
- [firestore.rules](firestore.rules) içeriğini Firebase konsolunda Firestore → Rules bölümünde yayımla.
  Kurallar değiştiğinde yeniden yayımla. Aksi hâlde sepet, adres veya yorum kayıtları reddedilebilir.

## Klasörler
```
app/
  components/   atoms → molecules → organisms → templates (Atomic Design)
  pages/        dosya tabanlı yönlendirme
  layouts/      default, checkout, account, auth, print
  middleware/   auth, guest, cart-not-empty
  stores/       Pinia: auth, cart, catalog, order, ui, wishlist
  composables/  arayüzden ayrılmış mantık
  services/     Firebase bağlantısı ve sepet/favori eşitlemesi
  utils/        saf fonksiyonlar: fiyat, doğrulama, filtre
api/            Express uçları ve JSON verisi
shared/         Nuxt ve Express'in ortak tipleri ve kuralları
scripts/        katalog üretimi, derleme, emülatör, örnek veri
tests/          birim, API ve Firebase testleri
```

## Bileşenler ve veri akışı

Sayfalar katalog verisini Express’ten alır. Şablonlar yerleşimi, organizmalar etkileşimi yönetir.
Örneğin `ProductCard` kalbe tıklanınca olay gönderir. `ProductGrid` bu olayı işleyerek favorileri
günceller. Atom ve moleküller doğrudan API’ye veya Pinia’ya bağlanmaz.

| Pinia deposu | Sorumluluğu |
|---|---|
| `catalog` | Menü, marka ve koleksiyon listeleri |
| `auth` | Kullanıcı oturumu |
| `wishlist` ve `cart` | Favoriler, sepet satırları, adetler ve indirim |
| `order` | Onay ekranında gösterilen son sipariş |
| `ui` | Açık pencere veya çekmece |

`auth` korumalı sayfalarda misafiri girişe yönlendirir. `guest` oturum açan kullanıcıyı giriş ve
kayıt ekranlarından hesabına yönlendirir. `cart-not-empty` boş sepetle ödemeye geçilmesini önler.

## Sayfalar ve render modları
| Sayfa | Adres | Mod | Gerekçe |
|---|---|---|---|
| Ana sayfa | `/` | SSG | Herkese aynı, nadiren değişir |
| İçerik sayfaları (19) | `/pages/*` | SSG | Sabit metin |
| Gizlilik, koşullar, iade | `/policies/*` | SSG | Sabit metin |
| Blog yazısı (9), yazdırılabilir (4) | `/blog/*`, `/printables/*` | SSG | Sabit metin |
| Koleksiyon | `/collections/*` | SSR | Filtre adreste, arama motoru dolu HTML görmeli |
| Ürün | `/products/*` | SSR | Fiyat ve stok güncel, arama motoru görmeli |
| Arama | `/search` | SSR | Sonuç adresteki aramaya bağlı |
| Markalar, marka | `/brands`, `/brands/*` | SSR | Ürün sayısı ve liste katalogla değişir |
| Kampanyalar, kampanya | `/campaigns`, `/campaigns/*` | SSR | Kampanya ürünleri ve fiyatları güncel olmalı |
| Blog listesi | `/blog` | SSR | Kategori adreste |
| Sepet | `/cart` | CSR | Kişiye özel, sunucu bilmez |
| Ödeme (adres, kargo, ödeme), onay | `/checkout`, `/checkout/success` | CSR | Ödeme dolu sepet, onay son sipariş bilgisini kullanır |
| Giriş, kayıt, şifre sıfırlama | `/account/login`, `/account/register`, `/account/reset-password` | CSR | Yalnızca misafire açık |
| Profil, siparişler, sipariş, adresler, yorumlar | `/account`, `/account/orders`, `/account/orders/*`, `/account/addresses`, `/account/reviews` | CSR | Yalnızca üyeye açık |
| Favoriler, planlayıcı ve defter testi | `/wishlist`, `/planner-quiz`, `/notebook-quiz` | CSR | Kişiye özel ya da tamamen etkileşimli |
| Bileşen vitrini | `/styleguide` | SSR | Geliştirme sayfası, arama motoruna kapalı |

Seçim [nuxt.config.ts](nuxt.config.ts) içindeki `routeRules` ile yapılır.

Tablodaki adresler 28 sayfa dosyasını kapsar. Dinamik içeriklerin tam listeleri
[sayfalar ve politikalar](api/data/pages.json), [blog yazıları](api/data/posts.json) ve
[yazdırılabilir şablonlar](app/utils/printables.ts) dosyalarındadır.
Bulunamayan adresler ve diğer sayfa hataları [ortak hata ekranında](app/error.vue) gösterilir.

## API
Hepsi `http://localhost:4000/api` altında: `/health`, `/products`, `/products/:handle`, `/products/:handle/related`,
`/suggestions`, `/menu`, `/collections`, `/collections/:handle`, `/brands`, `/brands/:handle`, `/campaigns`,
`/campaigns/:slug`, `/banners`, `/content/:section/:slug`, `/posts`, `/posts/:slug` ve `POST /contact`.

`/products` süzgeçleri: `collection`, `q`, `color`, `brand`, `layout`, `monogram`, `available`, `minPrice`, `maxPrice`,
`sort`, `page` ve `limit`.

## Lighthouse
Derlenmiş site, geliştirildiği bilgisayarda ölçüldü (25.12.2026). Sonuç bilgisayara göre değişebilir.

| Sayfa | Mobil performans | Erişilebilirlik |
|---|---|---|
| Ana sayfa | 98 (masaüstü 100) | 100 |
| Koleksiyon, ürün | 94 | 100 |
| Blog listesi, içerik sayfası | 98 | 100 |

## Bilinen eksikler

- Ödeme yalnızca deneme kartıyla çalışır. Para çekilmez ve sipariş e-postası gönderilmez.
- Tutar tarayıcıda hesaplanır. Gerçek satışta sunucu tarafında yeniden hesaplanması gerekir.
- Vergi, kargo ve mağaza bilgileri örnektir. Ödül puanları birikmez.
- Ürünlerde fotoğraf yerine çizim, ücretli yazı tipleri yerine benzer ücretsiz fontlar kullanıldı.
- Arayüz İngilizcedir. Çoklu dil ve koyu tema desteği yoktur.

## Teslim belgeleri

- [Kısa proje raporu](docs/RAPOR.md)
- [Yapay zekâ kullanım günlüğü](AI-LOG.md)
- [Geliştirme ve ajan kuralları](AGENTS.md)
