# ADR-023: Kodda tanımlı şablon kataloğu (tek şablon yerine)

| Alan | Değer |
|---|---|
| Durum | Kabul |
| Tarih | 2026-11-29 |
| Karar veren | Platform sahibi / Mimar |
| İlgili | PRD v1.2 §1, §7.2, §9 (Theme, Template), US-01.3, US-03.4, US-03.5, US-03.7, BR-TPL-01…04, R11; ADR-002, ADR-003, ADR-009; CLAUDE.md §0.3, §0.4, §1, §3.2, §5.4, §9 |

## Bağlam
ADR-009 ve CLAUDE.md §1, platformu **tek şablon** üzerine kurdu. Dernekler arasındaki fark yalnızca token'lardan (renk, font, köşe) ve 3 ana sayfa varyantından geliyordu.

Platform sahibi derneklerin birbirinden belirgin biçimde farklı tasarımlar arasından seçim yapabilmesini istiyor. PRD v1.2 bu nedenle şunları getirdi:
- **Şablon kataloğu:** MVP'de 3–4, Faz 2'de en fazla 10 şablon (BR-TPL-04).
- Kurulum sihirbazında şablon galerisi ve canlı önizleme (US-01.3 adım 4, US-03.7).

Bu, ADR-009'daki "tek şablon" ifadesiyle çelişiyor. Kısıtlar:
- 1–3 kişilik ekip (R11).
- Tek uygulama, tek deploy (CLAUDE.md §0.3).
- Dernek özel kod yasağı (§0.4).
- Route başı ≤ 120 KB istemci JS ve Lighthouse ≥ 90 (§9).
- Sürükle-bırak page builder kapsam dışı (PRD §4.2).

## Karar

**1. Şablon = kod.**
- Her şablon `apps/web/src/components/site/templates/<key>/` altında yaşayan bir sunum paketidir: header, footer, ana sayfa bölüm görünümleri, kart ve liste varyantları, sayfa iskeletleri.
- Şablonlar veritabanında saklanmaz, panelden oluşturulmaz veya düzenlenmez.
- Yeni şablon = kod + PR + sürüm. Kiracıya özel şablon yazılmaz. Katalogdaki her şablon tüm kiracılar için aynıdır.

**2. Şablon kayıt defteri (registry).**
- `modules/branding/templates/registry.ts` saf veri ve tip içerir, React import etmez. Her şablonun tanımında şunlar bulunur:
  - `key`
  - ad ve açıklama için i18n anahtarları
  - önizleme görselleri
  - desteklenen ana sayfa bölümleri
  - `options` için bir Zod şeması (ör. ana sayfa varyantı, header stili)
  - `status` (`active` | `deprecated`)
- Bileşen eşlemesi `components/site/templates/index.ts` içinde tutulur: `key → TemplateComponents`.
- Tüm şablonlar aynı `TemplateComponents` arayüzünü uygular. Böylece RSC page'ler şablondan bağımsız kalır: veriyi `queries.ts` üzerinden çeker ve seçili şablonun bileşenlerine verir.

**3. İçerik modeli şablondan bağımsızdır.**
- Şablona özel koleksiyon veya içerik alanı **eklenmez**.
- `Theme` koleksiyonunda yalnızca iki alan şablona bağlıdır:
  - `templateKey`: registry'den üretilen `select`.
  - `templateOptions`: JSON, kaydederken ilgili şablonun Zod şemasıyla doğrulanır.
- Eski `homepageLayout` ve `headerStyle` alanları `templateOptions` içine taşınır. Tablolar henüz oluşturulmadığı için bu bir migrasyon kırılması değildir. Oluşturulmuş olsaydı expand → migrate → contract uygulanırdı.
- Şablon değişikliği içerik silmez. Desteklenmeyen bölümler render edilmez ama `homepage_sections` içinde kalır (BR-TPL-01).

**4. Token'lar ortaktır.**
- ADR-009'daki token sistemi aynen geçerlidir: renk (primary, secondary, accent), font, radius ve türetilen tonlar.
- Şablonlar yalnızca token sınıflarını kullanır. Sabit HEX ve inline style yasağı sürer.
- Şablonlar arası görsel fark yerleşim, tipografi ölçeği, boşluk, kart biçimi ve token'ların nerede kullanıldığıyla sağlanır. Yeni renk girdisi eklenmez.
- Fontlar aynı self-host edilen 10 fonttan seçilir. Bir şablon varsayılan font çifti önerebilir.

**5. Ortak etkileşimli bileşenler paylaşılır.**
- Lightbox, takvim, mobil menü, dil seçici, `ConsentEmbed` ve arama kutusu gibi `'use client'` yaprak bileşenler `components/site/shared/` altında tek kopyadır.
- Şablonlar bunları yalnızca sunucu tarafı markup ve token tabanlı sınıflarla sarar. Böylece şablon sayısı arttıkça istemci JS artmaz.
- Şablona özel istemci bileşeni ancak gerekçeyle ve bütçe ölçümüyle eklenir.

**6. Önbellek ve önizleme.**
- Şablon veya şablon seçeneği değişince `tenant:{id}` etiketi yenilenir, çünkü layout tüm sayfaları etkiler. Diğer tema değişikliklerinde mevcut `tenant:{id}:theme` etiketi kullanılır.
- Canlı önizleme Next.js `draftMode` ile yalnızca oturum açmış yetkili kullanıcıya sunulur. Taslak tema ve şablon `ThemeVersion` taslağından okunur.
- Public yanıtlar önbelleklenebilir kalır. Önizleme public sayfayı `force-dynamic` yapmaz (CLAUDE.md §9).

**7. Kalite kapısı (BR-TPL-02).** Bir şablon registry'de `active` olmadan önce CI'da şunlardan geçer:
- Her şablon × 8 hazır palet için token kontrast birim testleri (WCAG AA).
- Her şablon × temsilci palet seti için `@axe-core/playwright` taraması ve görsel regresyon (ana sayfa, haber detayı, etkinlik listesi; masaüstü + 375 px).
- Her şablon için Lighthouse CI (mobil): Performance ≥ 90, Accessibility/SEO ≥ 95, route başı istemci JS ≤ 120 KB.

**8. Yaşam döngüsü (BR-TPL-03).**
- `deprecated` şablon galeride gizlenir, onu kullanan kiracılar etkilenmez.
- Bir şablonu koddan kaldırmadan önce kullanan kiracılar Süper Admin onayıyla platform varsayılan şablonuna taşınır. Bu bir migrasyon veya job ile yapılır ve audit log'a yazılır.
- Kullanımda olan bir şablon kodu, kiracıları taşınmadan silinmez.

## Değerlendirilen seçenekler
| Seçenek | Artı | Eksi | Sonuç |
|---|---|---|---|
| A. Tek şablon + daha fazla varyant (mevcut ADR-009 genişletilir) | En az bakım | Sonuç "aynı sitenin renk varyasyonları" olarak kalır, ürün ihtiyacını karşılamaz | ✗ |
| B. Şablon başına ayrı Next.js uygulaması veya deploy | Tam bağımsız tasarım | Tek deploy kuralını (§0.3) ve modüler monoliti (ADR-002) ihlal eder, bakım N katına çıkar | ✗ |
| C. Veritabanında saklanan şablonlar veya panelden düzenlenebilir page builder | Kod değişmeden yeni tasarım | PRD §4.2 kapsam dışı, XSS ve sanitize yüzeyi, erişilebilirlik ve performans garantisi verilemez, teknik olmayan kullanıcı için karmaşık | ✗ |
| D. Hazır üçüncü taraf tema ve UI kütüphaneleri (her şablon farklı kit) | Hızlı başlangıç | CLAUDE.md §2 kilitli yığın dışı, bundle bütçesi, tutarsız erişilebilirlik | ✗ |
| E. **Kodda tanımlı katalog, ortak içerik modeli, ortak token'lar ve ortak istemci yaprakları** | Tek deploy, dernek özel kod yok, şablon başına test edilebilir, istemci JS sabit kalır | Her yeni şablon tasarım + uygulama + test maliyeti getirir. CSS boyutu şablon sayısıyla artar | ✓ |

## Sonuçlar
**Olumlu**
- Dernekler belirgin biçimde farklı görünen siteler seçebilir. Kod tabanı tek, içerik modeli tek kalır.
- Şablon değiştirmek veri taşıma gerektirmez.
- Kalite kapısı sayesinde her şablon erişilebilirlik ve performans bütçesini kanıtlar.

**Olumsuz / maliyet**
- Her şablon tasarım (ui-ux-designer), uygulama ve CI süresi ekler. Görsel regresyon matrisi şablon sayısıyla büyür. MVP'de 3–4 ile sınırlamak bu yüzden zorunludur (BR-TPL-04, R11).
- Tek Tailwind CSS çıktısı şablon sayısıyla büyür. Şablona özel sınıflar ortak primitive'lerden türetilir. CSS boyutu Lighthouse CI'da izlenir. 10 şablonda sorun çıkarsa şablon başına CSS bölme ayrı bir ADR konusudur.
- Ortak bileşenlerde yapılan bir değişiklik tüm şablonları etkiler. Görsel regresyon testleri bu riski karşılar.

**Etkilenen dokümanlar (ADR onaylanınca)**
- **CLAUDE.md §1:** "50+ derneğin tek şablon üzerinden" ifadesi "tek kod tabanındaki şablon kataloğundan seçerek" olarak değişir.
- **CLAUDE.md §5.4** – eklenecek maddeler:
  - "Public şablonlar `components/site/templates/<key>/` altında yaşar ve ortak `TemplateComponents` arayüzünü uygular."
  - "Şablona özel içerik alanı veya koleksiyon eklenmez."
  - "Etkileşimli yaprak bileşenler `components/site/shared/` altında tek kopyadır."
  - "Kiracıya özel şablon yazılmaz."
- **CLAUDE.md §9:** Lighthouse ve JS bütçesinin her aktif şablon için ayrı ölçüldüğü notu.
- **ADR-009:** Durum notuna "Tek şablon ifadesi ADR-023 ile değişti. Token kararı geçerliliğini korur." satırı (bu PR'da eklendi).
- **SAD:** §6.4 tema token'ları (şablon registry alt bölümü), §15 klasör yapısı (`components/site/templates`, `components/site/shared`), §16 test matrisi.
- **Skill'ler:**
  - `ui-ux-designer` D1 ilkesi ve token girdileri (bu PR'da güncellendi).
  - `playwright-ui-e2e` ve `load-performance-testing` için şablon matrisi notu (ilgili test altyapısı işinde).

## Durum notları
- 2026-11-29: PRD v1.2 ile birlikte önerildi. Platform sahibinin onayı bekleniyor. Onaylanana kadar US-03.4 ve US-03.7 Definition of Ready'yi geçmez. Şablon adları ve tasarım yönleri PRD Q14 ile belirlenecek.
- 2026-11-29: Platform sahibi kabul etti ("ADR-022 ve ADR-023'ü onaylıyorum"). CLAUDE.md §1, §5.4 ve §9 ile SAD §6.5, §14, §16 ve §26 güncellendi.
