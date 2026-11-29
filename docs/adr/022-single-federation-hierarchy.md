# ADR-022: Tek federasyon kiracı hiyerarşisi, salt okunur üye erişimi ve flag'li içerik akışı

| Alan | Değer |
|---|---|
| Durum | Kabul |
| Tarih | 2026-11-29 |
| Karar veren | Platform sahibi / Mimar |
| İlgili | PRD v1.2 §6.1, §6.4, §7.4, §9, §14.1, E23 (US-23.1…23.5), BR-FED-01…06, BR-AUTH-05; ADR-006, ADR-007, ADR-008, ADR-020; CLAUDE.md §0.1, §3.2, §4 |

## Bağlam
PRD v1.2'de Q4 kapandı: platformda **tek bir federasyon** var ve tüm dernekler ona bağlı. Bağımsız dernek yok.

Federasyonun üç ihtiyacı var:
1. Kendi sitesi ve paneli.
2. Üye derneklerin durumunu ve aktifliğini izlemek (US-23.3).
3. Duyuru ve etkinlikleri tüm dernek sitelerinde göstermek (US-23.4, feature flag arkasında).

Mevcut mimari düz bir kiracı modeli varsayıyor (ADR-006). CLAUDE.md §4 ve BR-AUTH-04'e göre bir kullanıcı yalnızca üyesi olduğu kiracının verisini görür. Federasyonun üye dernek verisine erişmesi bu kurala **bilinçli bir istisna** demek. Bu yüzden ADR gerekiyor.

Kısıtlar:
- 1–3 kişilik ekip.
- `@payloadcms/plugin-multi-tenant` kullanıcıya atanmış kiracılar üzerinden filtre uygular. Bir kiracıyı kullanıcıya atamak, o kiracıdaki her şeye erişim vermek demektir.
- Federasyon üye derneklerin kişisel verisine erişmemeli. Aksi halde ortak veri sorumluluğu ve DPA değişikliği gerekir (PRD §14.1).

## Karar

**1. Hiyerarşi**
- `tenants` koleksiyonuna iki alan eklenir:
  - `type`: `federation` | `association`, zorunlu, indeksli.
  - `parent`: `tenants` ilişkisi, indeksli. `association` için zorunludur ve federasyonu gösterir, `federation` için boştur.
- Hiyerarşi iki seviyede sabittir. Genel N-seviyeli ağaç kurulmaz.
- BR-FED-01 ve BR-FED-02 hem servis katmanında hem veritabanında zorlanır. Migrasyondaki özel SQL ile:
  - kısmi benzersiz index (`type = 'federation'` olan en fazla 1 satır),
  - `CHECK`: `type = 'association'` ise `parent` dolu, `type = 'federation'` ise boş olmalı.
- Yeni dernek oluştururken `parent` istemciden alınmaz, sunucuda tek federasyonun id'si atanır (CLAUDE.md §4).
- Federasyon kiracısı askıya alınamaz, arşivlenemez, silinemez (BR-FED-06). Bu, `tenancy` modülündeki durum geçiş servisinde kontrol edilir.

**2. Federasyon Yöneticisi erişimi**
- `federation_admin` rolü yalnızca federasyon kiracısında atanabilen bir membership rolüdür.
- Federasyon kiracısında Dernek Yöneticisi ile aynı yetkilere sahiptir.
- **Üye dernekler Federasyon Yöneticisinin kiracı listesine eklenmez.** `plugin-multi-tenant`'ın kiracı filtresi genişletilmez. Böylece standart Payload REST, GraphQL ve admin yolları üzerinden üye dernek koleksiyonlarına erişim imkânsız kalır.
- Üye dernek verisi yalnızca `modules/tenancy` içindeki **salt okunur, alan listesi sabit** servislerden okunur:
  - `listFederationMembers(federationTenantId, filters)`
  - `getFederationMemberSummary(federationTenantId, memberTenantId)`
- Bu servisler yalnızca önceden hesaplanmış sayaçları ve §6.4'teki alanları döndürür. Kişisel veri, taslak, iç belge, mesaj ve kullanıcı listesi döndürmez.
- Servis içinde `overrideAccess: true` gerekirse yalnızca açık `select` beyaz listesiyle kullanılır. Kod yorumunda bu ADR'ye referans verilir.
- Yeni merkezi erişim yardımcısı: `src/access/is-federation-admin.ts`. Koleksiyonlarda inline kontrol yazılmaz.
- Panel ekranları (FED-01, FED-02) Payload özel admin görünümü olarak, veriyi `app/api/tenancy/federation-members/route.ts` üzerinden alır. Bu route'ta sıra şöyledir: kimlik → `isFederationAdmin` → Zod → rate limit (CLAUDE.md §7).
- Her üye özeti görüntülemesi audit log'a `federation.member_viewed` olarak yazılır (BR-AUTH-05).

**3. Public üye dizini (US-23.5)**
- `modules/tenancy/queries.ts` içinde `getMemberAssociations(tenantId)` tanımlanır. İlk parametre federasyonun `tenantId`'sidir.
- Yalnızca `aktif` derneklerin ad, logo, şehir ve birincil domain bilgisi döner.
- Cache etiketi: `tenant:{federationId}:members`. Herhangi bir dernekte ad, logo, durum veya domain değişince bu etiket yenilenir.

**4. İçerik akışı (US-23.4)**
- Federasyonun `posts` ve `events` kayıtlarına `distributeToMembers` alanı (bool, indeksli) eklenir. Alan yalnızca federasyon kiracısında gösterilir ve kaydedilir. Dernek kiracısında sunucu bu değeri `false`'a zorlar.
- İçerik **kopyalanmaz.** Federasyon kiracısında tek kayıt olarak kalır (BR-FED-04).
- Dernek sitesindeki okuma `modules/content/queries.ts` içindeki `getFederationFeed(tenantId, …)` ile yapılır. İlk parametre derneğin `tenantId`'sidir. Fonksiyon şunları sunucuda yapar:
  1. Derneğin `parent` alanını çözer (istemciden federasyon id'si alınmaz).
  2. `federationFeed.enabled` (platform global ayarı) ve derneğin `tenant.settings.showFederationContent` flag'ini kontrol eder.
  3. Derneğin `aktif` olduğunu kontrol eder.
  4. Yalnızca `distributeToMembers = true` ve yayında olan federasyon kayıtlarını döndürür.
- Akış yalnızca federasyon → dernek yönündedir. Bir dernek, başka bir derneğin içeriğini bu yoldan okuyamaz.
- Cache etiketleri:
  - Akış içeren dernek sayfaları kendi etiketlerine ek olarak `tenant:{federationId}:feed` etiketini taşır.
  - Federasyon akış içeriğini yayınlar, değiştirir veya kaldırırsa bu tek etiket yenilenir. Tüm dernek sayfaları ≤ 60 sn'de güncellenir (BR-FED-05).
  - Bir dernek kendi flag'ini değiştirirse yalnızca `tenant:{id}:posts` ve `tenant:{id}:events` yenilenir. Global flag değişirse `tenant:{federationId}:feed` yenilenir.
- Akış detay sayfası mevcut `app/_sites/[tenant]/[locale]/…` ağacı içinde sunulur. Yeni üst seviye rota grubu açılmaz. Canonical URL federasyon sitesindeki asıl içeriği gösterir.

**5. Feature flag'ler**
- Global flag platform ayarlarında (SA-06), dernek flag'i `tenant.settings` içinde tutulur.
- Dernek özel kod dalı yazılmaz (CLAUDE.md §0.4). Davranış tamamen bu iki flag'e bağlıdır.

## Değerlendirilen seçenekler
| Seçenek | Artı | Eksi | Sonuç |
|---|---|---|---|
| A. Üye dernekleri Federasyon Yöneticisinin kiracı listesine "salt okunur" rolle eklemek | Hazır plugin mekanizması, az kod | Plugin kiracıyı atanınca tüm koleksiyonlara erişim verir. Taslak, mesaj ve kullanıcı listesi sızar. Her koleksiyonda rol bazlı istisna gerekir. İzolasyon yüzeyi 50 kiracıya genişler | ✗ |
| B. Federasyonu kiracı değil, platform rolü olarak modellemek ("mini süper admin") | Hiyerarşi alanı gerekmez | Federasyonun kendi sitesi, içeriği ve şablonu olamaz. Süper admin yetkilerine yakın bir rol, en riskli tasarım | ✗ |
| C. Genel N-seviyeli kiracı ağacı (bölge, alt federasyon) | Gelecekteki senaryolara açık | YAGNI. Tek federasyon kararıyla gereksiz. Sorgu, cache ve test karmaşıklığı | ✗ |
| D. Akış içeriğini her derneğe kopyalamak | Dernek sorguları değişmez | 50+ kopya, senkronizasyon ve silme tutarlılığı, depolama ve arama tekrarı. BR-FED-04 ile çelişir | ✗ |
| E. **İki seviyeli sabit hiyerarşi + dar kapsamlı salt okunur servisler + tek kayıtlı akış ve etiket** | İzolasyon yüzeyi küçük, kişisel veri erişimi yok, tek etiketle ≤ 60 sn güncelleme, yeni servis veya deploy yok | Özel admin görünümü ve route yazılması gerekir. `tenancy` modülünde federasyona özgü servisler | ✓ |

## Sonuçlar
**Olumlu**
- İzolasyon modeli korunur. Standart Payload yolları üzerinden bir dernek verisine yalnızca o derneğin kullanıcıları erişir. Federasyon erişimi tek, test edilebilir bir servis yüzeyinde toplanır.
- Federasyon kişisel veri işlemez, PRD §14.1'deki processor modeli ve DPA değişmez.
- Yeni modül, servis, bağımlılık veya deploy birimi yok. `tenancy` ve `content` modülleri genişler.

**Olumsuz / maliyet**
- Özel admin görünümleri (FED-01, FED-02) ve sayaç tablosu bakımı gerekir. Sayaçlar US-22.1 ile ortak kullanılır.
- Faz 1.5 RLS (ADR-007) politikası akışı hesaba katmalıdır. Public okuma rolünde, dernek bağlamındaki bir istek federasyonun `distributeToMembers = true` ve yayındaki satırlarını okuyabilmelidir. Örnek politika: `tenant_id = current_setting('app.tenant_id')::uuid OR (tenant_id = <parent> AND distribute_to_members AND status = 'published')`. RLS çalışmasında ayrıca tasarlanacak.
- Q11'de federasyona düzenleme veya dernek yönetimi yetkisi verilirse bu ADR'nin yerine yeni bir ADR yazılır. A seçeneğine kendiliğinden dönülmez.

**İzolasyon test paketine eklenecekler (`tests/isolation/`)**
- Federasyon Yöneticisi, üye derneğin her koleksiyonuna REST, GraphQL ve Local API üzerinden okuma ve yazma dener. Hepsi reddedilir (404 veya 403).
- `federation-members` route'u yalnızca §6.4 alanlarını döndürür. Kişisel veri alanı içeren bir yanıt testi kırar (sözleşme testi).
- Dernek A, akış yoluyla Dernek B'nin içeriğini göremez. Dernek bağlamında `getFederationFeed` taslak veya `distributeToMembers = false` kayıt döndürmez.
- Flag'ler kapalıyken akış boş döner. Askıdaki dernekte akış boş döner.
- İkinci federasyon oluşturma ve parent'sız dernek oluşturma reddedilir (DB kısıtı dahil).

**Etkilenen dokümanlar (ADR onaylanınca)**
- **CLAUDE.md §4** – eklenecek maddeler:
  - "Federasyon Yöneticisinin üye dernek erişimi yalnızca `isFederationAdmin` ve `modules/tenancy` salt okunur servisleri üzerinden yapılır. Üye dernekler hiçbir kullanıcının kiracı listesine federasyon rolü nedeniyle eklenmez."
  - "Federasyon akışı yalnızca `getFederationFeed` üzerinden okunur. Akış içeriği dernek kiracısına kopyalanmaz."
- **CLAUDE.md §4** – merkezi erişim yardımcıları listesine `isFederationAdmin` eklenir.
- **CLAUDE.md §5.2** – cache etiketi örneklerine `tenant:{id}:feed` ve `tenant:{id}:members` eklenir.
- **SAD:** §5 modül sorumlulukları (tenancy, content), §6 çok kiracılık (hiyerarşi alt bölümü), §6.3 izolasyon katmanları (federasyon satırı), §7 etiket şeması.
- **ADR-006:** Durum notuna "hiyerarşi ADR-022 ile eklendi" satırı. **ADR-007:** RLS politikası notu.

## Durum notları
- 2026-11-29: PRD v1.2 ile birlikte önerildi. Platform sahibinin onayı bekleniyor. Onaylanana kadar E23 story'leri Definition of Ready'yi geçmez.
- 2026-11-29: Platform sahibi kabul etti ("ADR-022 ve ADR-023'ü onaylıyorum"). CLAUDE.md §1, §4, §5.2 ve §14 ile SAD §3, §6.1, §6.3, §7 ve §10 güncellendi.
