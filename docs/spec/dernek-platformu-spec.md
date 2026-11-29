# DernekHub – Çok Kiracılı Dernek Web Platformu
## Ürün Gereksinim Dokümanı (PRD) ve İş Analizi Spesifikasyonu

| Alan | Değer |
|---|---|
| Doküman sürümü | v1.2 (Taslak) |
| Tarih | 29.11.2026 (v1.1: 12.11.2026, v1.0: 04.11.2026) |
| Hazırlayan | Product Owner / Business Analyst |
| Durum | Paydaş incelemesine açık |
| Çalışma adı | **DernekHub** (geçici; marka adı netleşince değiştirilecek) |

**Değişiklik günlüğü**

| Sürüm | Tarih | Değişiklik |
|---|---|---|
| v1.0 | 04.11.2026 | İlk taslak |
| v1.1 | 12.11.2026 | Q2, Q3, Q5, Q6, Q7 karara bağlandı (Bölüm 19): yalnızca Fransa → GDPR/CNIL, KVKK kapsam dışı; dil seti MVP'de FR (varsayılan)/TR/EN, Faz 2'de DE/NL, RTL yok; iş modeli ücretsiz (sponsorlu); içerik taşıma yok. E18, E21, E22 için Gherkin kabul kriterli user story'ler ve BR-AUD/BR-SUP/BR-PRV kuralları eklendi. |
| v1.2 | 29.11.2026 | Q4 karara bağlandı: platformda **tek federasyon** var, tüm dernekler ona bağlı, bağımsız dernek yok. Federasyon kiracı hiyerarşisi (§7.4), Federasyon Yöneticisi rolü (§6.1, §6.4) ve E23 epiği eklendi. Federasyondan derneklere içerik akışı feature flag'e bağlandı (US-23.4). "Tek şablon" yaklaşımı **şablon kataloğu** ile değiştirildi: MVP'de 3–4 şablon, Faz 2'de 10'a kadar (US-03.4, US-03.7). Kurulum sihirbazına şablon galerisi adımı eklendi, sihirbaz 9 adım oldu. Dil seti FR (varsayılan)/TR/EN olarak tüm dokümanda tutarlı hale getirildi (§7.3 URL tablosu). RLS zamanlaması ADR-007 ile hizalandı (Faz 1.5). Ek A kilitli stack ile hizalandı. Yeni kurallar: BR-FED-01..06, BR-TPL-01..04, BR-AUTH-05. Yeni açık sorular: Q11–Q14. |

---

## İçindekiler

1. Yönetici Özeti
2. Problem Tanımı ve Fırsat
3. Ürün Vizyonu, Hedefler ve Başarı Metrikleri
4. Kapsam, Varsayımlar ve Kısıtlar
5. Paydaşlar ve Personalar
6. Roller ve Yetki Matrisi
7. Kavramsal Mimari ve Çok Kiracılık (Multi-Tenancy) Modeli
8. Epikler, Kullanıcı Hikâyeleri ve Kabul Kriterleri
9. Veri Modeli
10. İş Kuralları
11. İçerik Yaşam Döngüsü (Durum Makinesi)
12. Ekran Envanteri
13. Fonksiyonel Olmayan Gereksinimler
14. Gizlilik ve GDPR Uyumu
15. Bildirimler ve E-posta Şablonları
16. Kotalar, Limitler ve Paketler
17. Yol Haritası ve Fazlar (MVP tanımı)
18. Riskler ve Önlemler
19. Açık Sorular
20. Sözlük
21. Ek A – Önerilen Teknoloji Yığını
22. Ek B – İzlenebilirlik Matrisi

---

## 1. Yönetici Özeti

DernekHub, **tek bir federasyona** bağlı 50'den fazla derneğin, **hazır şablon kataloğundan seçtikleri bir tasarımla** kendi kurumsal web sitelerini oluşturup yönetebileceği bir SaaS platformudur. Federasyonun kendisi de platformda bir kiracıdır: kendi sitesi vardır ve üye derneklerini tek ekrandan izler. Her dernek:

- katalogdan seçtiği şablon üzerinde kendi **logosu, renk kartelası ve içeriğiyle** markalanmış bir web sitesine,
- kendi **admin paneline**,
- haber, etkinlik, galeri ve belgelerini **kolayca yükleyip arşivleyebileceği** bir içerik yönetim sistemine

sahip olur. Platform yöneticisi (Süper Admin) tüm dernekleri tek merkezden yönetir. Ek olarak, tüm derneklerin etkinlik ve haberlerini bir araya getiren bir **Merkezi Portal** bulunur.

Temel değer önerisi: *"Teknik bilgi gerektirmeden, 15 dakikada yayında olan, profesyonel görünümlü dernek sitesi."*

---

## 2. Problem Tanımı ve Fırsat

### 2.1 Mevcut Durum (As-Is)
| # | Problem | Etkisi |
|---|---|---|
| P1 | Derneklerin çoğunun web sitesi yok veya güncel değil | Görünürlük düşük, yeni üye kazanımı zor |
| P2 | Mevcut siteler farklı ajanslar/gönüllüler tarafından yapılmış, bakımı yapılmıyor | Güvenlik açıkları, kırık sayfalar |
| P3 | İçerik paylaşımı yalnızca sosyal medyada (Facebook, Instagram, WhatsApp) | Kurumsal hafıza kayboluyor, arşiv yok |
| P4 | Gönüllü yöneticiler teknik değil, sık değişiyor | Şifreler/erişimler kayboluyor, bilgi devri olmuyor |
| P5 | Her dernek ayrı hosting/domain ücreti ödüyor | Gereksiz maliyet |
| P6 | Derneklerin ortak etkinliklerini görebileceği tek yer yok | Topluluk içi iletişim zayıf |
| P7 | Federasyon, üye derneklerin site durumunu izleyemiyor; ortak duyuruları tek tek iletiyor | Güncel olmayan siteler geç fark ediliyor, ortak mesajlar dağınık |
| P8 | Tek tip tasarım tüm dernekleri birbirine benzetir | Derneğin kimliği zayıflar, benimseme düşer |

### 2.2 Hedeflenen Durum (To-Be)
- Tüm dernekler tek platformda, standart kalitede, güvenli ve mobil uyumlu sitelere sahip.
- İçerik, telefondan dakikalar içinde yüklenebiliyor.
- Geçmiş tüm etkinlik, haber ve belgeler otomatik olarak aranabilir arşivde tutuluyor.
- Yönetim kurulu değiştiğinde erişim devri, kullanıcı ekleme/çıkarma ile saniyeler içinde yapılıyor.

---

## 3. Ürün Vizyonu, Hedefler ve Başarı Metrikleri

### 3.1 Vizyon
> Her derneğin dijital kimliğini ve kurumsal hafızasını koruyan, ortak bir topluluk platformu olmak.

### 3.2 İş Hedefleri (OKR biçiminde)

**O1 – Hızlı benimsenme**
- KR1.1: Lansmandan itibaren 3 ay içinde 50 derneğin aktif olması
- KR1.2: Yeni bir derneğin onboarding süresinin (davet → ilk yayın) < 1 gün olması
- KR1.3: Derneklerin %80'inin ilk 30 günde en az 5 içerik yayınlaması

**O2 – Kullanım kolaylığı**
- KR2.1: Bir haber yayınlama süresi ortalama < 3 dakika
- KR2.2: Destek talebi / aktif dernek / ay < 1
- KR2.3: Dernek admin memnuniyeti (CSAT) ≥ 4,3 / 5

**O3 – Güvenilirlik**
- KR3.1: Aylık erişilebilirlik ≥ %99,5
- KR3.2: Kiracılar arası veri sızıntısı = 0
- KR3.3: Sayfa yüklenme süresi (LCP) mobilde < 2,5 sn

### 3.3 Ürün KPI'ları (sürekli izlenecek)
| KPI | Tanım | Hedef |
|---|---|---|
| Aktif dernek oranı | Son 30 günde ≥1 içerik yayınlayan dernek / toplam | ≥ %70 |
| Aylık yayın sayısı | Tüm kiracılarda yayınlanan içerik adedi | Artış trendi |
| Ziyaretçi sayısı | Tekil ziyaretçi / dernek / ay | Raporlanır |
| Onboarding tamamlanma | Kurulum sihirbazını bitiren dernek oranı | ≥ %90 |
| Zaman-to-first-publish | Davetten ilk yayına kadar geçen süre | < 24 saat |

---

## 4. Kapsam, Varsayımlar ve Kısıtlar

### 4.1 Kapsam İçi (MVP + Faz 2)
- Çok kiracılı altyapı, alt alan adı ve özel domain desteği
- Tek federasyon + üye dernekler hiyerarşisi; federasyon yöneticisi paneli (E23)
- Şablon kataloğu (MVP: 3–4 şablon, Faz 2: 10'a kadar) ve dernek bazında marka/tema ayarları (logo, renk, font, kapak)
- Kurumsal sayfalar, haberler/duyurular, etkinlikler, galeri, belge arşivi
- Arşivleme, arama, etiket ve kategori yönetimi
- Rol tabanlı yetkilendirme ve kullanıcı yönetimi
- Çoklu dil (MVP: FR varsayılan, TR, EN; Faz 2: DE, NL)
- İletişim formu
- Merkezi portal (tüm derneklerin etkinlik/haber akışı)
- Süper admin paneli (kiracı yönetimi, kota, raporlama)
- Temel analitik (ziyaret, en çok okunan içerik)
- GDPR uyumu (CNIL yönergeleri; embed onayı, gizlilik metni, veri silme)

### 4.2 Kapsam Dışı (bu sürümde)
- Online bağış / ödeme alma (yalnızca harici bağış linki gösterilir) → Faz 3
- Üyelik aidatı takibi, üye CRM'i → Faz 3
- Etkinlik bilet satışı → Faz 3 (MVP'de yalnızca harici kayıt linki)
- Native mobil uygulama (web mobil uyumlu olacak; PWA Faz 3)
- Serbest sayfa tasarımcısı (sürükle-bırak page builder) → kapsam dışı, bilinçli olarak
- Forum, yorum, sosyal ağ özellikleri
- Derneklerin mevcut sitelerinden otomatik içerik taşıma (Q5 kararı: içerik sıfırdan girilir)
- Dernekten ödeme alma / faturalama (Q2 kararı: platform ücretsiz, sponsorlu)

### 4.3 Varsayımlar
| # | Varsayım |
|---|---|
| A1 | Dernekler Fransa'da faaliyet gösterir (Q3). Varsayılan içerik ve arayüz dili Fransızcadır; Türkçe ve İngilizce ek dil olarak kullanılır; dil seti kiracı bazında konfigüre edilir |
| A2 | Her dernekte en az 1 kişi akıllı telefon ve e-posta kullanabiliyor |
| A3 | Dernekler platformu ücretsiz kullanır; finansman sponsorlukla sağlanır (Q2 kararı). Paketler yalnızca kota/limit için kullanılır, dernekten ödeme alınmaz |
| A4 | İlk aşamada dernek başına ortalama 3 admin kullanıcı, yılda ~200 içerik, ~5 GB medya |
| A5 | Veriler AB içinde barındırılacak (GDPR) |
| A6 | Platformda **tek bir federasyon** vardır (Q4). Tüm dernekler bu federasyonun üyesidir; federasyona bağlı olmayan bağımsız dernek platforma alınmaz |

### 4.4 Kısıtlar
- Bütçe: düşük işletme maliyeti hedefi (başlangıçta aylık < 150 €)
- Ekip: küçük geliştirme ekibi (1–3 geliştirici)
- Tüm kiracılar **aynı kod tabanını** kullanacak; dernek özelinde kod geliştirilmeyecek
- Hukuki: GDPR (AB) ve Fransız hukuku (CNIL yönergeleri, LCEN – mentions légales) uyumu zorunlu. KVKK kapsam dışıdır (Q3 kararı: yalnızca Fransa).

---

## 5. Paydaşlar ve Personalar

### 5.1 Paydaşlar
| Paydaş | İlgi alanı | Etki |
|---|---|---|
| Platform sahibi / Süper Admin | Sürdürülebilirlik, maliyet, kalite | Yüksek |
| Federasyon (tek çatı kuruluş) | Üye derneklerin görünürlüğü ve aktifliği, ortak duyurular, kendi sitesi | Yüksek |
| Dernek yönetim kurulları | Kurumsal imaj, kolay kullanım | Yüksek |
| Dernek gönüllü editörleri | Hızlı içerik yükleme | Orta |
| Site ziyaretçileri (üyeler, halk, kurumlar) | Bilgiye kolay erişim | Orta |
| Belediyeler / resmi kurumlar | Derneğin faaliyetlerini doğrulama | Düşük |

### 5.2 Personalar

**Persona 1 – Ayşe, Dernek Başkanı (52)**
- Teknik bilgisi düşük, telefonu aktif kullanıyor (WhatsApp, Facebook).
- İhtiyaç: Derneğin profesyonel görünmesi, yönetim kurulu bilgilerinin güncel olması.
- Acı noktası: "Bilgisayardan anlamıyorum, birinin bana kurmasını beklemek zorunda kalıyorum."
- Başarı: Telefonla etkinlik fotoğraflarını yükleyip yayınlayabilmesi.

**Persona 2 – Emre, Gönüllü Editör (27)**
- Teknik bilgisi orta, haftada birkaç kez içerik giriyor.
- İhtiyaç: Toplu fotoğraf yükleme, taslak kaydetme, ileri tarihli yayın.
- Acı noktası: Her şeyi elle yeniden boyutlandırmak, aynı içeriği iki dile çevirmek.

**Persona 3 – Mali, Süper Admin / Platform Sahibi**
- Teknik bilgisi yüksek.
- İhtiyaç: Yeni derneği dakikalar içinde açmak, kotaları izlemek, sorunları tespit etmek, tüm siteleri tek seferde güncellemek.

**Persona 4 – Julie, Ziyaretçi (35, Fransız belediye çalışanı)**
- Derneğin faaliyetlerini, iletişim bilgilerini ve resmi belgelerini (tüzük, faaliyet raporu) arıyor.
- İhtiyaç: Fransızca içerik, hızlı ve net navigasyon.

**Persona 5 – Hakan, Dernek Üyesi (40)**
- Yaklaşan etkinlikleri takip etmek, geçmiş etkinlik fotoğraflarına bakmak istiyor.
- İhtiyaç: Takvim, "takvimime ekle", fotoğraf galerisi.

**Persona 6 – Nadia, Federasyon Genel Sekreteri (45)**
- Teknik bilgisi orta, bilgisayardan çalışıyor.
- İhtiyaç: Hangi derneğin sitesi güncel, hangisi boş, tek ekranda görmek; tüm derneklerin sitelerinde ortak duyuru yayınlamak; federasyon sitesini yönetmek.
- Acı noktası: "Derneklere tek tek WhatsApp'tan 'sitenizi güncelleyin' diye yazıyorum."

---

## 6. Roller ve Yetki Matrisi

### 6.1 Rol Tanımları
| Rol | Kapsam | Açıklama |
|---|---|---|
| **Süper Admin** | Platform geneli | Tüm kiracıları oluşturur, askıya alır, siler; global ayarlar; tüm verilere erişim (destek amaçlı, loglanır) |
| **Platform Destek** | Platform geneli (salt okunur + sınırlı) | Kiracı içeriklerini görüntüler, kullanıcıya şifre sıfırlama gönderir; içerik silemez |
| **Federasyon Yöneticisi** | Federasyon kiracısı + üye dernekler (salt okunur özet) | Federasyonun kendi sitesini Dernek Yöneticisi gibi yönetir; üye derneklerin listesini, durumunu ve aktiflik raporlarını görür; federasyon içerik akışını yönetir (US-23.4). Üye derneklerin içeriğini düzenleyemez, kişisel veriye erişemez (BR-FED-03, Q11) |
| **Dernek Yöneticisi (Tenant Admin)** | Tek kiracı | Kiracının tüm içeriklerini, kullanıcılarını, marka ve site ayarlarını yönetir |
| **Editör** | Tek kiracı | İçerik oluşturur, düzenler, yayınlar (ayara bağlı); kullanıcı ve marka ayarlarına erişemez |
| **Yazar (Katkıcı)** | Tek kiracı | İçerik oluşturur, taslak kaydeder, onaya gönderir; yayınlayamaz |
| **Ziyaretçi** | Public | Yayınlanmış içerikleri görüntüler, iletişim formu gönderir |

> Bir kullanıcı **birden fazla derneğe farklı rollerle** üye olabilir (ör. iki derneğin editörü). Giriş sonrası dernek seçici gösterilir.

### 6.2 Yetki Matrisi (C=Oluştur, R=Oku, U=Güncelle, D=Sil, P=Yayınla)

| Kaynak | Süper Admin | Destek | Dernek Yön. | Editör | Yazar | Ziyaretçi |
|---|---|---|---|---|---|---|
| Kiracı (dernek) kaydı | CRUD | R | R, U (kısıtlı alanlar) | – | – | – |
| Marka/tema ayarları | CRUD | R | RU | R | – | – |
| Site ayarları (menü, sosyal linkler) | CRUD | R | RU | R | – | – |
| Kullanıcılar (kiracı içi) | CRUD | R + şifre sıfırlama | CRUD | – | – | – |
| Kurumsal sayfalar | CRUDP | R | CRUDP | CRUP | CRU (taslak) | R (yayında) |
| Haberler/duyurular | CRUDP | R | CRUDP | CRUDP | CRU (kendi taslakları) | R |
| Etkinlikler | CRUDP | R | CRUDP | CRUDP | CRU (kendi taslakları) | R |
| Galeri / albümler | CRUDP | R | CRUDP | CRUDP | CRU | R |
| Belgeler | CRUDP | R | CRUDP | CRUDP | CRU | R (public olanlar) |
| Medya kütüphanesi | CRUD | R | CRUD | CRUD | CR + kendi yüklediklerini D | – |
| Yönetim kurulu / ekip | CRUD | R | CRUD | CRU | – | R |
| İletişim mesajları | R | R | RD | R | – | C |
| Kategori/etiket | CRUD | R | CRUD | CRU | R | R |
| Analitik | R (tüm) | R | R (kendi) | R (kendi) | – | – |
| Denetim kaydı (audit log) | R (tüm) | R | R (kendi kiracısı) | – | – | – |
| Domain yönetimi | CRUD | R | Talep oluşturur | – | – | – |
| Kota / paket | CRUD | R | R | – | – | – |
| Merkezi portal öne çıkarma | CRUD | – | Talep/opt-in | – | – | R |

### 6.3 Yetki İş Kuralları
- **BR-AUTH-01:** Bir kiracıda en az 1 aktif Dernek Yöneticisi bulunmak zorundadır; son yönetici silinemez/rolü düşürülemez.
- **BR-AUTH-02:** "Editör yayınlayabilir mi?" ayarı kiracı bazında açılıp kapatılabilir (varsayılan: açık). Kapalıysa editör içerikleri onaya gönderir.
- **BR-AUTH-03:** Süper Admin'in bir kiracı içeriğine her erişimi denetim kaydına "impersonation/support access" olarak yazılır.
- **BR-AUTH-04:** Bir kullanıcı yalnızca üyesi olduğu kiracıların verisini görebilir; URL manipülasyonuyla başka kiracıya erişim denemesi 404 döner ve loglanır.
- **BR-AUTH-05:** Federasyon Yöneticisi, BR-AUTH-04'ün tek istisnasıdır ve yalnızca §6.4'te listelenen üye dernek verilerini okuyabilir. Bu erişim merkezi erişim yardımcısı üzerinden yapılır; her üye dernek detay görüntülemesi audit log'a `federation.member_viewed` olarak yazılır.

### 6.4 Federasyon Yöneticisi Yetkileri (MVP)

| Kaynak | Federasyon kiracısında | Üye derneklerde |
|---|---|---|
| Federasyonun kendi içerikleri, sayfaları, teması, kullanıcıları | Dernek Yöneticisi ile aynı (CRUDP) | – |
| Üye dernek listesi (ad, slug, şehir, durum, şablon, son yayın tarihi, içerik sayısı) | – | R |
| Üye dernek aktiflik raporu (aylık yayın sayısı, son giriş tarihi, kurulum adımı) | – | R |
| Üye derneklerin yayındaki public içerikleri | – | R (public sitedeki kadar) |
| Taslaklar, iç belgeler, iletişim mesajları, kullanıcı listeleri, audit log | – | ✗ |
| Dernek oluşturma, askıya alma, silme | – | ✗ (Süper Admin yapar; federasyon talep eder – Q11) |
| Federasyon içerik akışı (US-23.4) | CRUDP | Flag açıksa dernek sitesinde R |

---

## 7. Kavramsal Mimari ve Çok Kiracılık Modeli

### 7.1 Genel Bakış

```
                    ┌──────────────────────────────┐
 Ziyaretçi ───────► │  Public Site (Next.js)       │ ◄── dernek-a.dernekhub.org
                    │  Host → Tenant çözümleme     │ ◄── www.dernek-a.fr (özel domain)
                    └──────────────┬───────────────┘
                                   │
 Dernek Admin ────► ┌──────────────▼───────────────┐
 Süper Admin  ────► │  Admin Paneli (Payload CMS)  │ ◄── admin.dernekhub.org
                    │  Tenant izolasyonu (RBAC)    │
                    └──────────────┬───────────────┘
                                   │
          ┌────────────────────────┼─────────────────────────┐
          ▼                        ▼                         ▼
   PostgreSQL (tek DB,      Nesne depolama (R2/S3)     E-posta servisi
   tenant_id; RLS Faz 1.5)  /tenant-id/... klasörleri  (Postmark)
                                   │
                                  CDN + görsel optimizasyon
```

### 7.2 Çok Kiracılık Kararları
| Karar | Seçim | Gerekçe |
|---|---|---|
| Veri izolasyonu | Tek veritabanı, her tabloda `tenant_id`, merkezi access yardımcıları + tek veri erişim modülü + CI izolasyon testleri; PostgreSQL Row Level Security Faz 1.5'te ikinci savunma hattı olarak eklenir (ADR-007) | 50–1000 kiracı için en düşük maliyet ve bakım yükü |
| Kiracı hiyerarşisi | Tek federasyon kiracısı + ona bağlı dernek kiracıları (`parent_id`); bağımsız dernek yok (§7.4) | Federasyonun üye derneklerini izlemesi ve ortak içerik yayınlaması (ADR-022) |
| Kod tabanı | Tek kod, tek deploy | Tüm siteler aynı anda güncellenir |
| Kiracı çözümleme | HTTP `Host` başlığı → `domains` tablosu → `tenant_id` | Alt alan adı ve özel domain aynı mekanizma |
| Medya | Tek bucket, `tenants/{tenant_id}/` önekleri | Kota hesaplama ve silme kolay |
| Tema | Kiracı katalogdan bir **şablon** seçer (MVP: 3–4, Faz 2: 10'a kadar); renk, font ve köşe tasarım token'ları (CSS değişkenleri) kiracı ayarlarından üretilir. Tüm şablonlar aynı içerik modelini kullanır | Şablon sayısı sınırlı ve kodda tanımlı, görünüm kiracıya özgü; dernek özel kod yok (ADR-023) |
| Önbellek | Kiracı bazlı cache tag'leri; içerik yayınlandığında ilgili sayfalar yeniden üretilir (ISR/on-demand revalidation) | Hızlı sayfa, anlık güncelleme |

### 7.3 URL Yapısı
Dil seti: **FR (platform varsayılanı), TR, EN** (US-10.1). Kiracının varsayılan dili önek almaz, diğer diller dil önekiyle sunulur. Aşağıdaki tablo varsayılan dili FR olan bir kiracıyı gösterir.

| Sayfa | FR (varsayılan) | TR | EN |
|---|---|---|---|
| Ana sayfa | `/` | `/tr` | `/en` |
| Hakkımızda | `/a-propos` | `/tr/hakkimizda` | `/en/about` |
| Haberler listesi | `/actualites` | `/tr/haberler` | `/en/news` |
| Haber detayı | `/actualites/{slug}` | `/tr/haberler/{slug}` | `/en/news/{slug}` |
| Etkinlikler | `/evenements` | `/tr/etkinlikler` | `/en/events` |
| Etkinlik detayı | `/evenements/{slug}` | `/tr/etkinlikler/{slug}` | `/en/events/{slug}` |
| Geçmiş etkinlikler (arşiv) | `/evenements/archives` | `/tr/etkinlikler/arsiv` | `/en/events/archive` |
| Galeri | `/galerie`, `/galerie/{album-slug}` | `/tr/galeri/...` | `/en/gallery/...` |
| Belgeler | `/documents` | `/tr/belgeler` | `/en/documents` |
| Yönetim kurulu | `/equipe` | `/tr/yonetim` | `/en/team` |
| İletişim | `/contact` | `/tr/iletisim` | `/en/contact` |
| Arama | `/recherche?q=` | `/tr/ara?q=` | `/en/search?q=` |
| Arşiv (yıl bazlı) | `/archives/{annee}` | `/tr/arsiv/{yil}` | `/en/archive/{year}` |
| Üye dernekler (yalnızca federasyon sitesi) | `/associations` | `/tr/dernekler` | `/en/associations` |

> Slug'lar dil bazında ayrı tutulur; sistem sayfa adları (`actualites`, `haberler`, `news`) dil dosyasından gelir.

### 7.4 Federasyon Hiyerarşisi

```
 Platform (Süper Admin, Platform Destek)
   └── Federasyon kiracısı (type = federation, tek kayıt)  ◄── federasyon sitesi + Federasyon Yöneticisi
         ├── Dernek A (type = association, parent = federasyon)
         ├── Dernek B
         └── … (50+)
```

- Hiyerarşi **iki seviyelidir**: tek federasyon ve ona bağlı dernekler. Alt federasyon, bölge veya üçüncü seviye yoktur (BR-FED-01, BR-FED-02).
- Federasyon kiracısı da bir derneğin sahip olduğu her şeye sahiptir: kendi sitesi, şablonu, içerikleri, kullanıcıları ve domaini. Ek olarak üye dernekleri izleme ekranları (E23) bulunur.
- Kiracı izolasyonu (BR-AUTH-04) dernekler arasında aynen geçerlidir. Tek istisna, Federasyon Yöneticisinin §6.4'te sınırlanan salt okunur özet erişimidir (BR-AUTH-05).
- Federasyondan derneklere içerik akışı (US-23.4) bir feature flag'e bağlıdır. İçerik federasyon kiracısında tek kayıt olarak durur, dernek sitelerinde yalnızca gösterilir. Dernek tablosuna kopyalanmaz.
- Merkezi portal (E16) federasyonun sitesi üzerinden sunulur. Portalın sahibi federasyondur (Q4).

---

## 8. Epikler, Kullanıcı Hikâyeleri ve Kabul Kriterleri

### 8.0 Epik Listesi ve Önceliklendirme (MoSCoW)

| ID | Epik | Öncelik | Faz |
|---|---|---|---|
| E01 | Kiracı (dernek) yönetimi ve onboarding | Must | MVP |
| E02 | Kimlik doğrulama ve kullanıcı yönetimi | Must | MVP |
| E03 | Marka ve tema özelleştirme | Must | MVP |
| E04 | Kurumsal sayfalar ve yönetim kurulu | Must | MVP |
| E05 | Haberler ve duyurular | Must | MVP |
| E06 | Etkinlikler ve takvim | Must | MVP |
| E07 | Medya kütüphanesi ve galeri | Must | MVP |
| E08 | Belge arşivi | Must | MVP |
| E09 | Arşivleme, kategori, etiket ve arama | Must | MVP |
| E10 | Çoklu dil | Should | MVP |
| E11 | İletişim formu | Must | MVP |
| E12 | Ana sayfa ve navigasyon yönetimi | Must | MVP |
| E13 | Alan adı (domain) yönetimi | Should | MVP (alt alan adı) / Faz 2 (özel domain) |
| E14 | SEO ve sosyal paylaşım | Should | MVP |
| E15 | İçerik iş akışı (taslak, onay, zamanlama, sürüm) | Should | MVP (taslak/yayın) / Faz 2 (onay, sürüm) |
| E16 | Merkezi portal | Should | Faz 2 |
| E17 | Analitik ve raporlama | Could | Faz 2 |
| E18 | Denetim kaydı (audit log) | Must | MVP |
| E19 | Bildirimler ve e-posta bülteni | Could | Faz 2 |
| E20 | Paket, kota ve faturalama | Could | Faz 2 / 3 |
| E21 | GDPR araçları | Must | MVP |
| E22 | Süper admin operasyon araçları | Must | MVP |
| E23 | Federasyon yönetimi ve içerik akışı | Must | MVP (hiyerarşi, panel, dizin) / Should, MVP sonu – flag arkasında (içerik akışı) |

Kabul kriterleri Gherkin (Given/When/Then – Diyelim ki/Eğer/O zaman) formatında yazılmıştır.

---

### E01 – Kiracı (Dernek) Yönetimi ve Onboarding

**US-01.1 – Yeni dernek oluşturma**
*Süper Admin olarak, yeni bir derneği platforma ekleyebilmek istiyorum, böylece derneğin sitesi hemen hazırlanabilsin.*

Alanlar: Dernek adı (zorunlu), kısa ad/slug (zorunlu, benzersiz, `a-z0-9-`, 3–40 karakter), resmi kayıt no (RNA / dernek sicil no, opsiyonel), şehir, ülke, varsayılan dil, desteklenen diller, ilk yönetici e-postası (zorunlu), paket (varsayılan: Ücretsiz).

Kabul kriterleri:
- Diyelim ki Süper Admin "Yeni Dernek" formunu doldurdu, eğer slug benzersizse ve "Oluştur"a basarsa, o zaman:
  - kiracı `aktif-kurulumda` durumunda oluşturulur,
  - kiracı `type = association` ile oluşturulur ve otomatik olarak federasyona bağlanır; federasyon seçimi formda gösterilmez (BR-FED-02),
  - `{slug}.dernekhub.org` alt alan adı otomatik tanımlanır,
  - varsayılan sayfalar (Ana sayfa, Hakkımızda, İletişim, Yönetim Kurulu) boş şablonla oluşturulur,
  - varsayılan tema (platform renkleri) atanır,
  - ilk yönetici e-postasına davet gönderilir (geçerlilik 7 gün).
- Eğer slug kullanımdaysa veya rezerve kelimelerden biriyse (`admin, www, api, app, mail, portal, static, cdn, help, destek`), form hata verir: "Bu kısa ad kullanılamaz."
- Slug oluşturulduktan sonra yalnızca Süper Admin değiştirebilir; değiştiğinde eski alt alan adı 90 gün 301 yönlendirmesi yapar.

**US-01.2 – Toplu dernek içe aktarma**
*Süper Admin olarak, 50 derneği CSV ile tek seferde ekleyebilmek istiyorum.*
- CSV kolonları: `ad, slug, sehir, ulke, dil, yonetici_email, yonetici_ad`.
- Sistem önce **ön izleme ve doğrulama** raporu gösterir (geçerli / hatalı satırlar).
- Hatalı satırlar atlanabilir; geçerliler oluşturulur; sonuç raporu indirilebilir.
- Davet e-postaları isteğe bağlı olarak hemen veya daha sonra toplu gönderilir.

**US-01.3 – Kurulum sihirbazı (onboarding wizard)**
*Dernek Yöneticisi olarak, ilk girişte adım adım rehberlik almak istiyorum, böylece sitemi kısa sürede yayına alabileyim.*

Adımlar:
1. Hoş geldiniz + şifre belirleme
2. Dernek bilgileri (ad, slogan, kuruluş yılı, kısa tanıtım ≤ 300 karakter)
3. Logo yükleme (+ otomatik renk önerisi: logodan baskın 2 renk çıkarılır)
4. **Şablon seçimi: şablon galerisi + canlı önizleme** (US-03.7)
5. Renk ve font seçimi (seçilen şablon üzerinde canlı önizleme)
6. İletişim bilgileri ve sosyal medya linkleri
7. Hakkımızda metni (hazır şablon metin ile, düzenlenebilir)
8. İlk haber veya etkinliği ekle (atlanabilir)
9. Önizleme → "Sitemi Yayına Al"

Kabul kriterleri:
- Her adım kaydedilir; kullanıcı yarıda bırakırsa kaldığı yerden devam eder.
- İlerleme çubuğu gösterilir (ör. 4/9).
- Adım 4'te bir şablon önceden seçili gelir (platform varsayılan şablonu). Kullanıcı hiçbir şey değiştirmeden "Devam" diyebilir. Şablon daha sonra Görünüm ekranından (ADM-14) değiştirilebilir.
- Adım 4'te önizleme, adım 3'te yüklenen logo ve logodan önerilen renklerle gösterilir. Logo yoksa metin logo kullanılır.
- Zorunlu minimum (yayına alma şartı): dernek adı, logo **veya** metin logo, en az 1 iletişim kanalı, Hakkımızda metni.
- "Sitemi Yayına Al" ile kiracı durumu `aktif` olur; öncesinde public site "Yakında" sayfası gösterir.

**US-01.4 – Kiracı durum yönetimi**
Durumlar: `aktif-kurulumda`, `aktif`, `askida`, `arsivlenmis`, `silinmek-uzere`.

| Geçiş | Kim | Etki |
|---|---|---|
| aktif → askıda | Süper Admin | Public site "Bu site geçici olarak kapalıdır" gösterir; admin girişleri engellenir (yöneticiler hariç salt okunur) |
| askıda → aktif | Süper Admin | Her şey geri gelir |
| aktif → arşivlenmiş | Süper Admin (dernek talebiyle) | Site salt okunur arşiv olarak yayında kalır, düzenleme kapalı |
| herhangi → silinmek-üzere | Süper Admin | 30 günlük bekleme; bu sürede geri alınabilir; sonra tüm veriler ve medya kalıcı silinir |

- Her geçiş için gerekçe zorunludur ve audit log'a yazılır.
- Askıya alma ve silme öncesi Dernek Yöneticilerine e-posta bildirimi gider.

**US-01.5 – Dernek veri dışa aktarma**
*Dernek Yöneticisi olarak, tüm içerik ve medyamı indirebilmek istiyorum (veri taşınabilirliği).*
- Çıktı: ZIP (JSON içerik + medya klasörü + belgeler).
- İşlem arka planda yürür; hazır olunca e-posta ile 72 saat geçerli indirme linki gönderilir.
- Ayda en fazla 3 dışa aktarma.

---

### E02 – Kimlik Doğrulama ve Kullanıcı Yönetimi

**US-02.1 – Davet ile kullanıcı ekleme**
*Dernek Yöneticisi olarak, ekip arkadaşlarımı e-posta ile davet edip rol atamak istiyorum.*
- Alanlar: e-posta, ad soyad, rol (Yönetici/Editör/Yazar), görünen unvan (opsiyonel).
- Davet linki 7 gün geçerli; tekrar gönderilebilir; iptal edilebilir.
- E-posta zaten sistemde kayıtlıysa yeni hesap açılmaz; kullanıcıya "X derneğine eklendiniz" bildirimi gider.
- Kiracı başına kullanıcı limiti pakete göre (Ücretsiz: 5).

**US-02.2 – Giriş**
- E-posta + şifre ile giriş.
- **Sihirli link (magic link)** ile şifresiz giriş seçeneği (teknik olmayan kullanıcılar için önerilir).
- "Beni hatırla": 30 gün; aksi halde oturum 12 saat hareketsizlikte sona erer.
- 5 hatalı denemeden sonra hesap 15 dakika kilitlenir; kullanıcıya e-posta bildirimi gider.
- Faz 2: Google ile giriş (opsiyonel).

**US-02.3 – Şifre politikası ve sıfırlama**
- Min. 10 karakter; sızdırılmış şifre listesine karşı kontrol (HaveIBeenPwned k-anonymity).
- Şifre sıfırlama linki 1 saat geçerli, tek kullanımlık.

**US-02.4 – İki faktörlü doğrulama (2FA)**
- Süper Admin ve Destek rolleri için **zorunlu** (TOTP).
- Dernek rolleri için opsiyonel; Dernek Yöneticisi kendi kiracısında zorunlu hale getirebilir.

**US-02.5 – Kullanıcıyı çıkarma / rol değiştirme**
- Kullanıcı kiracıdan çıkarıldığında oturumları anında sonlandırılır.
- Kullanıcının oluşturduğu içerikler silinmez; "yazar" alanı korunur, görünen ad "Eski üye" olarak anonimleştirilebilir (ayar).
- Yönetim kurulu değişimi senaryosu: "Yetki devri" butonu ile yeni yönetici davet edilir, kabul ettiğinde eski yöneticinin rolü seçime göre düşürülür/çıkarılır.

**US-02.6 – Çoklu dernek üyeliği**
- Birden fazla kiracıya üye kullanıcı, girişten sonra dernek seçici görür; panel üst barında dernek değiştirme menüsü bulunur.
- Aktif kiracı her ekranda net biçimde (logo + ad) gösterilir.

**US-02.7 – Profil**
- Ad, profil fotoğrafı, arayüz dili (TR/FR/EN), bildirim tercihleri.

---

### E03 – Marka ve Tema Özelleştirme

**US-03.1 – Logo yönetimi**
- Ana logo (SVG/PNG/JPG/WebP, max 5 MB, min 200 px yükseklik önerilir)
- Koyu zemin için alternatif logo (opsiyonel)
- Favicon (otomatik olarak logodan üretilir, ayrıca yüklenebilir)
- Sosyal paylaşım varsayılan görseli (1200×630; yoksa logodan otomatik üretilir)
- Logo yoksa "metin logo": dernek adı seçilen fontla gösterilir.

**US-03.2 – Renkler**
- Ana renk (primary), ikincil renk (secondary), vurgu rengi (accent) – renk seçici + HEX girişi.
- Sistem otomatik olarak açık/koyu tonları ve metin rengini üretir.
- **Erişilebilirlik kontrolü:** Buton/metin kontrastı WCAG AA (4,5:1) altındaysa uyarı gösterilir ve otomatik düzeltilmiş ton önerilir. Kaydetmeye engel değildir ama public sitede metin rengi otomatik okunabilir tona çekilir.
- "Logodan renk öner" butonu.
- Hazır 8 renk paleti (tek tıkla).
- Renk kartelası (ana, ikincil, vurgu) tüm şablonlarda aynıdır. Her şablon bu üç rengi kendi tasarımına göre kullanır. Şablon değiştirildiğinde renkler korunur.

**US-03.3 – Tipografi**
- Başlık fontu ve gövde fontu: önceden seçilmiş ~10 font arasından (Türkçe ve Fransızca karakterleri tam destekleyen: Inter, Poppins, Montserrat, Lora, Merriweather, Playfair Display, Nunito, Source Sans 3, Roboto Slab, Work Sans).
- Fontlar platform üzerinden self-host edilir (GDPR – Google sunucusuna istek atılmaz).

**US-03.4 – Şablon kataloğu ve düzen seçenekleri** *(v1.2: "3 ana sayfa varyantı" yerine şablon kataloğu)*
- Platform, birbirinden görsel olarak belirgin biçimde farklı şablonlardan oluşan bir **katalog** sunar. Bir şablon şunları tanımlar: header ve footer düzeni, ana sayfa bölümlerinin görünümü, kart ve liste stilleri, tipografi ölçeği, boşluk ve görsel oranları.
- **MVP: 3–4 şablon. Faz 2: 10 şablona kadar.** Şablon adları ve tasarım yönleri `ui-ux-designer` tarafından belirlenir (Q14).
- Her şablon kendi seçeneklerini sunabilir (ör. ana sayfa düzeni varyantı, ortalanmış veya sol logo). Bu seçenekler `template_options` içinde saklanır.
- Köşe yuvarlaklığı (keskin / yumuşak / yuvarlak), renkler ve fontlar tüm şablonlarda ortak token'lardır.
- Şablonlar dernek özel kod değildir. Tüm kiracılar katalogdaki aynı şablonları kullanır (CLAUDE.md Altın Kural 4).
- Açık/koyu mod desteği: Faz 2.

**US-03.5 – Canlı önizleme**
- Tüm tema değişiklikleri (şablon dahil) kaydetmeden önce masaüstü/mobil önizlemede görülebilir.
- "Yayınla" ile aktif olur; "Önceki temaya dön" (son 5 tema sürümü saklanır; şablon seçimi sürüme dahildir).

**US-03.6 – Özel CSS**
- Yalnızca Süper Admin tarafından, kiracı bazında açılabilen gelişmiş ayar (kapsam: Faz 2, güvenlik nedeniyle sanitize edilir).

**US-03.7 – Şablon galerisi ve şablon değiştirme**
*Dernek Yöneticisi olarak, hazır şablonlar arasından sitemin tasarımını kendi logom ve renklerimle önizleyerek seçmek istiyorum, böylece derneğime en uygun görünümü teknik bilgi olmadan bulabileyim.*

**Persona:** Ayşe   **Öncelik:** Must   **Faz:** MVP   **Efor:** M
**Bağımlılıklar:** US-03.2, US-03.4, US-03.5, US-01.3 (adım 4)

Kabul kriterleri:
- Diyelim ki Dernek Yöneticisi şablon galerisini (sihirbaz adım 4 veya ADM-14) açtı, o zaman katalogdaki aktif şablonlar kart olarak listelenir: ad, bir cümlelik açıklama, önizleme görseli. Seçili şablon işaretlidir.
- Eğer bir şablon kartına dokunursa, o zaman canlı önizleme o şablonla, derneğin **kendi logosu, renkleri, fontları ve mevcut içerikleriyle** açılır. İçerik yoksa örnek içerik gösterilir ve "Örnek içerik" etiketi görünür.
- Önizleme masaüstü ve mobil görünüm arasında değiştirilebilir. Önizleme public siteyi değiştirmez.
- Eğer "Bu şablonu kullan" ve ardından "Yayınla" seçilirse, o zaman public site 60 saniye içinde yeni şablonla görünür ve önceki tema sürümü saklanır (US-03.5).
- Şablon değiştirildiğinde hiçbir içerik, ayar veya ana sayfa bölümü silinmez. Yeni şablonun desteklemediği bir ana sayfa bölümü varsa, o zaman bölüm yalnızca gizlenir ve kullanıcıya yayından önce "Bu şablonda şu bölümler gösterilmez: …" uyarısı verilir (BR-TPL-01).
- Eğer seçilen renk kartelası yeni şablonda WCAG AA kontrastını sağlamıyorsa, o zaman US-03.2'deki uyarı ve otomatik düzeltme aynen uygulanır (BR-TPL-02).
- Pasif hale getirilmiş bir şablon galeride gösterilmez. O şablonu kullanan kiracılar etkilenmez (BR-TPL-03).
- Yetki: Dernek Yöneticisi ve Süper Admin değiştirir; Editör görüntüler (§6.2 marka/tema satırı). Federasyon Yöneticisi yalnızca federasyon kiracısının şablonunu değiştirir.
- İzolasyon: bir kiracının şablon değişikliği yalnızca o kiracının sitesini ve `tenant:{id}:theme` önbelleğini etkiler.
- Mobil (375 px): galeri tek sütun; önizleme tam ekran açılır, "Bu şablonu kullan" butonu altta sabit durur, dokunma alanı en az 44×44 px.
- Çoklu dil: şablon adları ve açıklamaları FR/TR/EN.
- Audit: `theme.template_changed` { eski key → yeni key }.
- Analitik olayı: `template_selected` { tenantId, templateKey, source: 'wizard' | 'appearance' }.

**Kapsam dışı:** Dernek tarafından şablon düzenleme veya yeni şablon oluşturma (sürükle-bırak page builder kapsam dışıdır, §4.2), şablonun bölümlerini serbestçe yerleştirme.

---

### E04 – Kurumsal Sayfalar ve Yönetim Kurulu

**US-04.1 – Sabit kurumsal sayfalar**
Varsayılan sayfalar: Hakkımızda, Misyon & Vizyon, Tarihçe, Yönetim Kurulu, Tüzük (belgeye link), İletişim, Gizlilik Politikası, Çerez Politikası, Mentions légales.
- Her sayfa: başlık, kapak görseli (opsiyonel), zengin metin içeriği, SEO alanları.
- Sayfalar menüde gösterilip gizlenebilir; sıra değiştirilebilir.

**US-04.2 – Özel sayfa oluşturma**
- Dernek, en fazla 20 ek sayfa oluşturabilir (ör. "Kurslarımız", "Gençlik Kolu").
- İçerik **blok tabanlı** düzenleyici ile: Metin, Başlık, Görsel, Görsel+Metin, Galeri, Video (YouTube/Vimeo embed – çerez onayına bağlı), Buton, Alıntı, Sık Sorulan Sorular (akordiyon), Belge listesi, Etkinlik listesi, Haber listesi, Harita, Ayırıcı.
- Serbest piksel yerleşimi yoktur (tasarım tutarlılığı).
- Alt sayfa (1 seviye) desteklenir.

**US-04.3 – Yönetim kurulu / ekip**
- Kişi kartı: ad soyad, unvan (Başkan, Başkan Yrd., Sekreter, Sayman, Üye, …), fotoğraf, kısa biyografi (≤ 500 karakter), e-posta (gösterilsin mi? – varsayılan hayır), sıra.
- **Dönem** kavramı: Yönetim kurulu dönemleri (ör. 2024–2026). Yeni dönem başlatıldığında eski dönem otomatik arşivlenir ve "Geçmiş Yönetim Kurulları" sayfasında görüntülenir.
- GDPR: Kişi fotoğrafı/biyografisi yüklenirken "Bu kişinin açık rızası alınmıştır" onay kutusu zorunlu.

**US-04.4 – İletişim bilgileri**
- Adres, telefon, e-posta, çalışma saatleri, harita konumu (OpenStreetMap; Google Maps opsiyonel ve çerez onayına bağlı), sosyal medya (Facebook, Instagram, X, YouTube, TikTok, LinkedIn, WhatsApp kanalı/grup linki), bağış linki (harici).

---

### E05 – Haberler ve Duyurular

**US-05.1 – Haber oluşturma**
*Editör olarak, telefonumdan hızlıca haber yayınlamak istiyorum.*

| Alan | Tip | Kural |
|---|---|---|
| Başlık | Metin | Zorunlu, 5–150 karakter |
| Slug | Metin | Başlıktan otomatik; Türkçe karakter dönüşümü (ç→c, ğ→g, ı→i, ö→o, ş→s, ü→u); düzenlenebilir; kiracı + dil içinde benzersiz |
| Özet | Metin | Opsiyonel, ≤ 300 karakter; boşsa içerikten ilk 160 karakter |
| Kapak görseli | Medya | Opsiyonel (önerilir); alt metin zorunlu |
| İçerik | Blok editör | Zorunlu |
| Kategori | Seçim (1) | Zorunlu; varsayılan "Genel" |
| Etiketler | Çoklu | Opsiyonel, max 10 |
| Tür | Seçim | Haber / Duyuru / Basın Bülteni |
| Öne çıkar | Bool | Ana sayfada üstte gösterilir (aynı anda max 3) |
| Sabitle | Bool | Liste başında kalır (Duyurular için) |
| Yayın tarihi | Tarih-saat | Varsayılan: şimdi; gelecek tarih → zamanlanmış yayın |
| Bitiş tarihi | Tarih-saat | Opsiyonel; duyurular için – sonra otomatik arşive geçer |
| Galeri bağlantısı | İlişki | Opsiyonel albüm bağlantısı |
| Dil | Seçim | Varsayılan kiracı dili; çeviri bağlantısı |
| SEO | Grup | Meta başlık, açıklama, sosyal görsel (opsiyonel, otomatik doldurulur) |

Kabul kriterleri:
- Eğer kullanıcı içerik yazarken sayfadan çıkarsa, o zaman "Kaydedilmemiş değişiklikler" uyarısı çıkar; ayrıca her 30 sn'de otomatik taslak kaydı yapılır.
- Eğer yayın tarihi gelecekteyse, durum `zamanlanmis` olur ve zamanı geldiğinde (±1 dk) otomatik yayınlanır.
- Yayınlanan haber 60 saniye içinde public sitede görünür (önbellek yenilenir).
- Mobilde: "Hızlı Haber" modu – başlık + fotoğraflar + kısa metin tek ekranda; kamera/galeri erişimi.

**US-05.2 – Haber listesi (public)**
- Sayfa başı 12 haber, sayfalama (veya "Daha fazla yükle").
- Filtre: kategori, etiket, yıl, tür.
- Sıralama: sabitlenenler → yayın tarihi azalan.

**US-05.3 – Haber detayı (public)**
- Kapak, başlık, tarih, kategori, okuma süresi, içerik, etiketler, paylaşım butonları (WhatsApp, Facebook, X, e-posta, link kopyala – izleyici çerezi olmadan basit link), ilgili haberler (aynı kategori, 3 adet), önceki/sonraki.

**US-05.4 – Duyuru bandı**
- Dernek, site genelinde üstte gösterilecek tek satırlık duyuru bandı tanımlayabilir (metin + link + başlangıç/bitiş tarihi + renk: bilgi/uyarı/acil).

---

### E06 – Etkinlikler ve Takvim

**US-06.1 – Etkinlik oluşturma**

| Alan | Tip | Kural |
|---|---|---|
| Başlık | Metin | Zorunlu |
| Slug | Metin | Otomatik, benzersiz |
| Kapak görseli / afiş | Medya | Opsiyonel; afiş dikey (A4 oranı) desteklenir |
| Açıklama | Blok editör | Zorunlu |
| Başlangıç tarih-saat | Tarih-saat | Zorunlu; kiracı saat dilimi (varsayılan Europe/Paris) |
| Bitiş tarih-saat | Tarih-saat | Opsiyonel; başlangıçtan sonra olmalı |
| Tüm gün | Bool | Saat alanlarını gizler |
| Çok günlü | Türetilmiş | Bitiş farklı günse otomatik |
| Tekrarlayan | Kural | Haftalık / aylık / özel (ör. "her cumartesi 14:00 Türkçe kursu"); bitiş tarihi veya tekrar sayısı zorunlu |
| Mekân tipi | Seçim | Fiziksel / Online / Hibrit |
| Mekân adı, adres | Metin | Fiziksel ise zorunlu |
| Harita | Konum | Adresten otomatik (geocoding) |
| Online link | URL | Online ise; "etkinlikten 1 saat önce göster" seçeneği |
| Kategori | Seçim | Kültür, Eğitim, Spor, Gençlik, Kadın, Dini, Sosyal, Toplantı/Genel Kurul, Diğer (kiracı düzenleyebilir) |
| Hedef kitle | Çoklu | Herkes, Üyeler, Çocuk, Genç, Kadın, Aile, Yaşlı |
| Ücret | Metin/Seçim | Ücretsiz / Ücretli (tutar metni) |
| Kayıt | Seçim | Gerek yok / Harici link / (Faz 3: dahili kayıt formu) |
| Kontenjan | Sayı | Opsiyonel, bilgi amaçlı |
| Organizatör / ortak dernekler | İlişki | Platformdaki diğer derneklerle ortak etkinlik (Faz 2) |
| Durum etiketi | Seçim | Planlandı / Ertelendi / İptal edildi / Doldu |
| Portalda göster | Bool | Merkezi portalda listelensin mi (varsayılan: evet) |

Kabul kriterleri:
- Eğer etkinlik "İptal edildi" olarak işaretlenirse, o zaman public sitede başlık yanında kırmızı "İPTAL" rozeti görünür, etkinlik silinmez.
- Etkinlik bitiş zamanı (yoksa başlangıç + 1 gün) geçtiğinde etkinlik otomatik olarak **Geçmiş Etkinlikler**'e taşınır (BR-ARCH-01).
- Geçmiş bir etkinliğe "Etkinlik sonrası rapor" eklenebilir: özet metin, fotoğraf albümü, katılımcı sayısı. Bu, arşivin en değerli parçasıdır.
- Tekrarlayan etkinliklerde tek bir tekrar (occurrence) iptal edilebilir/düzenlenebilir.

**US-06.2 – Takvim görünümü (public)**
- Liste görünümü (varsayılan), Ay görünümü, Hafta görünümü (masaüstü).
- Filtre: kategori, hedef kitle, ay.
- Her etkinlikte **"Takvimime ekle"** (.ics indir, Google Calendar linki).
- Derneğin tüm etkinlikleri için abone olunabilir **iCal feed** (`/etkinlikler.ics`).

**US-06.3 – Etkinliği kopyala**
- Mevcut etkinlikten kopya oluşturma (tarih hariç tüm alanlar).

---

### E07 – Medya Kütüphanesi ve Galeri

**US-07.1 – Medya yükleme**
- Sürükle-bırak, çoklu seçim (tek seferde max 50 dosya), mobilde kamera/galeri.
- Desteklenen: JPG, PNG, WebP, HEIC (iPhone – otomatik JPG/WebP'ye çevrilir), GIF, SVG (sadece logo alanı, sanitize edilir), MP4 (max 200 MB – Ücretsiz pakette kapalı; video için YouTube embed önerilir).
- Yükleme ilerleme çubuğu; ağ kesilirse kaldığı yerden devam (resumable upload).
- Görseller otomatik:
  - EXIF GPS verisi **silinir** (gizlilik),
  - yön (orientation) düzeltilir,
  - max 2560 px'e küçültülür, orijinal saklanmaz (kota tasarrufu) – ayar ile değiştirilebilir,
  - WebP/AVIF varyantları ve 5 boyut (thumb 200, sm 640, md 1024, lg 1600, xl 2560) üretilir.
- Kota aşımı yaklaşırken (%80, %95) uyarı; %100'de yükleme engellenir.

**US-07.2 – Medya kütüphanesi**
- Izgara ve liste görünümü, arama (dosya adı, alt metin, etiket), filtre (tür, tarih, yükleyen, kullanılmayan).
- Her medya: alt metin (erişilebilirlik – zorunlu öneri), başlık, açıklama, fotoğrafçı/telif bilgisi, odak noktası (crop için).
- "Nerede kullanılıyor?" bilgisi; kullanılan medya silinmeye çalışılırsa uyarı.
- Çöp kutusu: silinen medya 30 gün saklanır.

**US-07.3 – Albüm / galeri**
- Albüm: başlık, tarih, açıklama, kapak, fotoğraflar (sürükleyerek sıralama), bağlı etkinlik (opsiyonel), kategori.
- Albüm oluştururken doğrudan toplu yükleme.
- Public: albüm listesi (yıl filtresi), albüm detayı ızgara + lightbox (kaydırma, klavye, mobil swipe), indirme butonu (dernek ayarına bağlı – varsayılan kapalı).
- GDPR (droit à l'image): Albüm ayarında "Bu albümdeki kişilerin görüntü paylaşımına izin alınmıştır" onayı; çocuk içeren fotoğraflar için hatırlatma metni.

**US-07.4 – Video**
- YouTube/Vimeo link yapıştırma → otomatik önizleme; "privacy-enhanced" (youtube-nocookie) mod.
- Video galeri albümü.

---

### E08 – Belge Arşivi

**US-08.1 – Belge yükleme**
- Desteklenen: PDF, DOCX, XLSX, PPTX, ODT, JPG/PNG (taranmış belge). Max 25 MB/dosya.
- Alanlar: başlık (zorunlu), açıklama, belge türü (Tüzük, Faaliyet Raporu, Mali Rapor, Genel Kurul Tutanağı, Basın Bülteni, Form, Broşür, Diğer – kiracı genişletebilir), yıl/dönem, dil, görünürlük, etiketler.
- **Görünürlük:** Herkese açık / Yalnızca panel kullanıcıları (iç arşiv) / Link ile (tahmin edilemez URL).
- PDF'ler için ilk sayfa önizleme görseli otomatik üretilir; metin içeriği indekslenir (arama için).

**US-08.2 – Belge sürümleri**
- Aynı belgenin yeni sürümü yüklenebilir (ör. tüzük güncellemesi); public sitede son sürüm gösterilir, önceki sürümler "Geçmiş sürümler" altında (ayara bağlı).

**US-08.3 – Belgeler sayfası (public)**
- Türe göre gruplanmış liste, yıl filtresi, arama, dosya tipi/boyut bilgisi, indirme ve tarayıcıda görüntüleme.

**US-08.4 – İç arşiv**
- Panel kullanıcıları için yalnızca içeride görünen belge alanı (ör. yönetim kurulu kararları). Public siteye asla sızmaz; doğrudan URL ile erişim imzalı ve 10 dk geçerli linkle yapılır.

---

### E09 – Arşivleme, Kategori, Etiket ve Arama

**US-09.1 – Otomatik arşiv**
- Haberler: yayın tarihinden itibaren yıl/ay bazında arşivde; listede her zaman erişilebilir.
- Duyurular: bitiş tarihi geçince "aktif duyurular"dan düşer, arşivde kalır.
- Etkinlikler: bittikten sonra "Geçmiş Etkinlikler".
- Yönetim kurulu: dönem bitince "Geçmiş dönemler".

**US-09.2 – Arşiv sayfası (public)**
- `/arsiv`: yıllara göre zaman çizelgesi; her yıl için haber, etkinlik, albüm ve belge sayısı; tıklanınca o yılın tüm içerikleri.
- "Bu dernek X yılından beri Y etkinlik düzenledi" gibi otomatik istatistik kartı (kurumsal hafıza vurgusu).

**US-09.3 – Manuel arşivleme / yayından kaldırma**
- Editör bir içeriği "Arşivle" (yayında kalır, ana sayfa/listelerden düşer, arşivde ve aramada bulunur) veya "Yayından kaldır" (public'te 410 döner, panelde kalır) yapabilir.

**US-09.4 – Geçmiş içerik girişi (geriye dönük arşiv)**
- Editör, geçmiş tarihli içerik ekleyebilir (ör. 2015 etkinliği). Yayın tarihi geçmişe ayarlanabilir; içerik doğrudan arşive düşer, ana sayfada "yeni" olarak gösterilmez.
- Toplu geçmiş fotoğraf yükleme: klasör seçilir → yıl bazlı albümler (EXIF tarihine göre gruplama önerisi).

**US-09.5 – Kategori ve etiket yönetimi**
- Kategoriler içerik türü bazında (haber, etkinlik, belge, albüm); kiracı ekleyip düzenleyebilir; sıra, renk, ikon.
- Etiketler serbest; benzer etiket önerisi (yazım hatası birleştirme); etiket birleştirme aracı.

**US-09.6 – Arama (public)**
- Tek arama kutusu; haber, etkinlik, sayfa, albüm, belge (PDF metni dahil) içinde arar.
- Türkçe ve Fransızca dil-farkındalıklı arama (aksan/ı-i normalizasyonu: "dernek" = "Dernek", "cocuk" = "çocuk", "evenement" = "événement").
- Yazım toleransı (typo tolerance), sonuçlarda tür filtresi, vurgulanmış eşleşme.
- Sonuçlar < 300 ms.

**US-09.7 – Arama (panel)**
- Admin panelinde global arama (içerik, medya, belge), durum filtresi (taslak, zamanlanmış, yayında, arşiv).

---

### E10 – Çoklu Dil

**US-10.1 – Dil ayarları**
- Platformun desteklediği diller: **MVP: FR (platform varsayılanı), TR, EN**; **Faz 2: DE, NL** (genişletilebilir). Yeni bir dil ancak public ve admin arayüz çeviri dosyaları eksiksiz olduğunda açılır. RTL (Arapça) kapsam dışıdır (Q7 kararı).
- Kiracı: 1 varsayılan dil + en fazla 3 ek dil seçer.
- Arayüz metinleri (menü, butonlar, "Daha fazla oku", tarih formatı) platform çeviri dosyalarından gelir.

**US-10.2 – İçerik çevirisi**
- Her içerik için "Çeviri ekle" → aynı içeriğin başka dildeki sürümü (bağlı kayıt).
- Medya, tarih, konum gibi dil bağımsız alanlar çeviriler arasında paylaşılır.
- **Otomatik çeviri önerisi** (Faz 2): Tek tıkla makine çevirisi ile taslak oluşturma (DeepL API), kullanıcı kontrol edip yayınlar; "Otomatik çevrilmiştir" rozeti opsiyonel.
- Bir içeriğin ilgili dilde çevirisi yoksa: dil ayarına göre (a) gizle veya (b) varsayılan dildeki sürümü "Bu içerik yalnızca Türkçe mevcuttur" notuyla göster.

**US-10.3 – Dil değiştirici**
- Header'da dil seçici; aynı içeriğin karşılığına gider; yoksa o dilin ana sayfasına.
- `hreflang` etiketleri otomatik.
- Tarayıcı diline göre ilk ziyarette öneri bandı (zorla yönlendirme yok).

---

### E11 – İletişim Formu

**US-11.1 – Form**
- Alanlar: ad soyad, e-posta, telefon (opsiyonel), konu (seçim: Genel, Üyelik, Etkinlik, Basın, Gönüllülük, Diğer – kiracı düzenleyebilir), mesaj, GDPR onay kutusu (zorunlu, gizlilik politikası linki).
- Spam koruması: görünmez honeypot + oran sınırlama + gizlilik dostu CAPTCHA (Cloudflare Turnstile / Friendly Captcha). Google reCAPTCHA kullanılmaz.
- Gönderimde ziyaretçiye teşekkür mesajı + otomatik onay e-postası (opsiyonel).

**US-11.2 – Gelen kutusu (panel)**
- Mesaj listesi: okunmamış/okunmuş/yanıtlandı/arşiv, konu filtresi.
- Seçili kullanıcılara yeni mesaj e-posta bildirimi.
- "Yanıtla" → kullanıcının e-posta istemcisini açar (mailto) – MVP; panel içi yanıt Faz 2.
- Mesajlar 24 ay sonra otomatik silinir (GDPR – saklama süresi, kiracı 6–36 ay arası ayarlayabilir).

---

### E12 – Ana Sayfa ve Navigasyon Yönetimi

**US-12.1 – Ana sayfa bölümleri**
Dernek, ana sayfada hangi bölümlerin hangi sırada görüneceğini seçer (sürükle-bırak sıralama, aç/kapa):
1. Hero / kapak (görsel veya slayt – max 5 slayt; başlık, alt başlık, buton)
2. Kısa tanıtım (Hakkımızda özeti + "Devamı")
3. Öne çıkan haberler
4. Yaklaşan etkinlikler (max 6)
5. Son albümler
6. Rakamlarla dernek (üye sayısı, kuruluş yılı, etkinlik sayısı – manuel veya otomatik)
7. Faaliyet alanları (ikon + başlık + kısa metin, max 8)
8. Destekçiler / partnerler (logo şeridi)
9. Bağış / üye ol çağrısı (CTA bandı)
10. İletişim + harita
11. Sosyal medya akışı – **kapsam dışı** (gizlilik ve API kısıtları); bunun yerine sosyal medya butonları.

**US-12.2 – Menü yönetimi**
- Ana menü: max 7 üst öğe, 1 seviye alt menü.
- Öğe tipi: sistem sayfası, özel sayfa, kategori, harici link.
- Footer: 3 kolon (otomatik iletişim bilgileri + link grupları + sosyal medya), alt satır: telif, Mentions légales, gizlilik ve çerez linkleri, "DernekHub ile oluşturuldu" ibaresi (Ücretsiz pakette zorunlu).

---

### E13 – Alan Adı (Domain) Yönetimi

**US-13.1 – Alt alan adı**
- Her kiracıya otomatik `{slug}.dernekhub.org`; otomatik SSL.

**US-13.2 – Özel domain bağlama (Faz 2)**
- Dernek Yöneticisi panelden domain girer → sistem DNS talimatlarını gösterir (CNAME veya A kaydı).
- Sistem her 10 dk'da doğrular (72 saat boyunca); doğrulanınca SSL otomatik (Let's Encrypt) ve domain "birincil" yapılabilir.
- Birincil domain değişince diğerleri 301 ile yönlendirilir.
- `www` ↔ kök domain yönlendirmesi seçilebilir.
- Domain süresi dolarsa/DNS bozulursa Süper Admin'e ve dernek yöneticisine uyarı; site alt alan adından yayında kalır.

---

### E14 – SEO ve Sosyal Paylaşım

- Her sayfa için otomatik: `<title>`, meta description, canonical, Open Graph, Twitter Card, `hreflang`.
- Yapısal veri (JSON-LD): `Organization`/`NGO` (ana sayfa), `NewsArticle` (haber), `Event` (etkinlik – tarih, konum, durum dahil), `BreadcrumbList`.
- Otomatik `sitemap.xml` (dil bazında) ve `robots.txt`; kiracı askıdayken `noindex`.
- Otomatik OG görseli: kapak yoksa başlık + logo + renklerle dinamik görsel üretimi.
- 301 yönlendirme yöneticisi: slug değişince otomatik; eski siteden taşınan URL'ler için manuel yönlendirme listesi (CSV içe aktarma).
- RSS feed: haberler ve etkinlikler.

---

### E15 – İçerik İş Akışı

**US-15.1 – Durumlar** (detay: Bölüm 11)
`taslak → (onay-bekliyor) → zamanlanmis/yayinda → arsivlendi | yayindan-kaldirildi → cop-kutusu`

**US-15.2 – Onay akışı (Faz 2)**
- Kiracı ayarı açıksa Yazar/Editör içerikleri "Onaya gönder" ile yöneticiye iletir.
- Onaylayan yorum ekleyebilir, reddedebilir (gerekçe zorunlu) → içerik taslağa döner, yazara bildirim.

**US-15.3 – Önizleme**
- Taslak içerik için paylaşılabilir önizleme linki (7 gün geçerli, `noindex`).

**US-15.4 – Sürüm geçmişi (Faz 2)**
- Her kayıtta son 20 sürüm; farkları gör, eski sürüme dön.

**US-15.5 – Çöp kutusu**
- Silinen içerikler 30 gün çöp kutusunda; geri yüklenebilir; sonra kalıcı silinir.
- Kalıcı silmeyi yalnızca Dernek Yöneticisi yapabilir.

**US-15.6 – Eşzamanlı düzenleme**
- Bir içerik başka kullanıcı tarafından açıkken "X şu anda düzenliyor" uyarısı ve kilit (devralma seçeneğiyle).

---

### E16 – Merkezi Portal (Faz 2)

**US-16.1 – Portal ana sayfası** (`dernekhub.org` veya federasyonun domaini)
- Tüm aktif derneklerin dizini (logo, ad, şehir, faaliyet alanları) – harita görünümü ve liste.
- Birleşik etkinlik takvimi (yalnızca "Portalda göster" işaretli etkinlikler); filtre: şehir, kategori, dernek, tarih, hedef kitle.
- Son haberler akışı (dernek opt-in).
- Arama: dernek, etkinlik, haber.

**US-16.2 – Öne çıkarma**
- Süper Admin portal ana sayfasında etkinlik/haber öne çıkarabilir.
- Dernekler "Portalda öne çıkarma talebi" gönderebilir.

**US-16.3 – Ortak etkinlik**
- Bir etkinlik birden fazla dernek tarafından düzenleniyorsa, ana dernek ortak dernekleri ekler; ortak dernek onayladığında etkinlik onların sitesinde de görünür (tek kayıt, çoklu gösterim).

---

### E17 – Analitik ve Raporlama (Faz 2)

- Gizlilik dostu, çerezsiz analitik (Plausible/Umami tipi) – çerez onayı gerektirmez.
- Dernek paneli kontrol tablosu: son 30 gün ziyaretçi, sayfa görüntüleme, en çok okunan 10 içerik, trafik kaynakları, cihaz türü, ülke, en çok indirilen belgeler.
- Panel ana ekranı (dashboard): son içerikler, yaklaşan etkinlikler, okunmamış mesaj sayısı, depolama kullanımı, "Bu ay 0 içerik yayınladınız" gibi teşvik mesajları.
- Süper Admin raporu: kiracı bazında aktiflik, içerik sayısı, depolama, son giriş tarihi; "30 gündür aktif olmayan dernekler" listesi; CSV dışa aktarma.
- **Yıllık faaliyet raporu üretici (Faz 3):** Seçilen yılın etkinlik, haber ve fotoğraflarından otomatik PDF rapor (genel kurul ve belediye başvuruları için çok değerli).

---

### E18 – Denetim Kaydı (Audit Log)

- Kaydedilen olaylar: giriş/çıkış, başarısız giriş, kullanıcı ekleme/çıkarma/rol değişikliği, içerik oluşturma/yayınlama/silme, tema değişikliği, domain değişikliği, kiracı durum değişikliği, Süper Admin destek erişimi, veri dışa aktarma.
- Alanlar: zaman, kiracı, kullanıcı, eylem, hedef kayıt, önceki/yeni değer özeti, IP (kısaltılmış), user agent.
- Saklama: 13 ay. Değiştirilemez (append-only).
- Dernek Yöneticisi kendi kiracısının kaydını görüntüler ve filtreler.

**US-18.1 – Olayların kaydedilmesi**
*Platform olarak, kritik eylemleri değiştirilemez biçimde kaydetmek istiyorum, böylece bir olay sonrası kimin neyi yaptığı kanıtlanabilsin.*

Kabul kriterleri:
- Diyelim ki bir Editör "Dernek A" kiracısında bir haberi yayınladı, o zaman:
  - `action = content.publish`, `tenant_id = A`, `actor_user_id`, `target_type = posts`, `target_id`, kısaltılmış IP ve user agent ile bir kayıt oluşur,
  - `diff_summary` yalnızca değişen alan adlarını ve durum geçişini (`draft → published`) içerir; kişisel veri içermez (BR-AUD-02).
- Diyelim ki biri e-posta ile başarısız giriş denedi, o zaman `auth.login_failed` olayı e-posta **maskelenmiş** olarak (`a***@d***.fr`) kaydedilir.
- Eğer audit log yazımı başarısız olursa, asıl işlem geri alınmaz; hata Sentry'ye `tenantId` ile raporlanır ve kayıt job kuyruğu üzerinden yeniden denenir (BR-AUD-03).
- Eğer herhangi bir kullanıcı (Süper Admin dahil) bir audit kaydını API veya admin üzerinden güncellemeye ya da silmeye çalışırsa, istek 403 döner (BR-AUD-01).
- Diyelim ki Süper Admin kiracıya ait olmayan bir platform işlemi yaptı (ör. plan değişikliği), o zaman kayıt `tenant_id = null` ile platform olayı olarak yazılır.

**US-18.2 – Dernek Yöneticisinin kendi kaydını görüntülemesi**
*Dernek Yöneticisi olarak, derneğimin panelinde kimin neyi değiştirdiğini görmek istiyorum.*

Kabul kriterleri:
- Diyelim ki Dernek A yöneticisi "Etkinlik Kaydı" ekranını açtı, o zaman yalnızca `tenant_id = A` kayıtlarını, en yeni üstte, sayfalı olarak görür.
- Filtreler: tarih aralığı, kullanıcı, eylem türü, hedef türü. Filtre sonucu boşsa "Bu kriterlere uyan kayıt yok" mesajı gösterilir.
- Eğer Dernek A yöneticisi URL'yi değiştirerek Dernek B'nin kaydına erişmeye çalışırsa, 404 döner ve deneme loglanır (BR-AUTH-04).
- Eğer kullanıcı Editör veya Yazar rolündeyse, menüde ekran görünmez; doğrudan URL ile erişimde 403 döner (§6.2).
- Diyelim ki Süper Admin destek modunda bir işlem yaptı, o zaman bu kayıt Dernek A yöneticisine "Platform desteği" rozetiyle görünür (BR-AUTH-03).
- Mobil (375 px): liste kart görünümüne geçer; her kartta zaman, kullanıcı, eylem ve hedef okunur; filtreler alttan açılan panelde.
- Çoklu dil: eylem adları ve tarih/saat, kullanıcının arayüz dilinde (FR/TR/EN) ve kiracının saat diliminde gösterilir.

**US-18.3 – Global audit log ve saklama (SA-12)**
*Süper Admin olarak, tüm kiracıların kayıtlarını tek yerden aramak istiyorum.*

Kabul kriterleri:
- Diyelim ki Süper Admin SA-12 ekranında kiracı filtresi seçti, o zaman o kiracının kayıtlarını görür; filtre yoksa tüm kiracılar + platform olayları listelenir.
- Platform Destek rolü aynı ekranı salt okunur görür; dışa aktarma butonu yalnızca Süper Admin'de bulunur.
- Diyelim ki bir kaydın oluşturulmasının üzerinden 13 ay geçti, o zaman günlük `retention.purge` job'u kaydı kalıcı olarak siler (PRV-08). Silme işlemi de sayı olarak (kaç kayıt silindiği) bir platform olayı olarak kaydedilir.
- Eğer kiracı kalıcı olarak silinirse (BR-TEN-04), o kiracının audit kayıtları da silinir. Kiracı silme olayının kendisi `tenant_id = null` platform kaydı olarak 13 ay saklanır.

---

### E19 – Bildirimler ve E-posta Bülteni (Faz 2)

- Panel içi bildirimler (zil ikonu) + e-posta.
- Ziyaretçi e-posta aboneliği (double opt-in): yeni etkinlik/haber özetleri (haftalık özet veya anlık).
- Abonelikten tek tıkla çıkış; abone listesi dışa aktarma.
- Gelişmiş bülten tasarımı kapsam dışı; dernekler isterse Brevo/Mailchimp entegrasyonu (Faz 3).

---

### E20 – Paket, Kota ve Faturalama (Faz 2/3)

- Paketler ve limitler: Bölüm 16.
- Süper Admin kiracıya paket atar, kota istisnası tanımlar.
- ~~Faz 3: Stripe ile otomatik abonelik ödemesi, fatura üretimi.~~ Q2 kararıyla (ücretsiz, sponsorlu) kapsam dışı. Paketler yalnızca kota/limit amacıyla kullanılır.

---

### E21 – GDPR Araçları
Gereksinimlerin tam listesi Bölüm 14'te (PRV-01…11). Fotoğraf rızası (PRV-07) US-04 ve US-07'de, iletişim formu rızası (PRV-05) E11'de karşılanır. Aşağıdaki story'ler kalan araçları kapsar.

**US-21.1 – Veri İşleme Sözleşmesi (DPA) onayı**
*Platform olarak, her dernekle veri işleme sözleşmesini kayıt altına almak istiyorum (GDPR md. 28).*

Kabul kriterleri:
- Diyelim ki Dernek Yöneticisi kurulum sihirbazını (US-01.3) ilk kez açtı, o zaman ilk adımda DPA metni gösterilir ve "Okudum, kabul ediyorum" onayı alınmadan sonraki adıma geçilemez.
- Onay verildiğinde DPA sürümü, onaylayan kullanıcı, zaman ve kısaltılmış IP kaydedilir; olay audit log'a `compliance.dpa_accepted` olarak yazılır.
- Eğer DPA metni yeni bir sürümle güncellenirse, Dernek Yöneticileri bir sonraki girişte yeni sürümü onaylamaya yönlendirilir. Onaylanana kadar panel kullanılabilir kalır ancak üstte kalıcı bir uyarı gösterilir (BR-PRV-01).
- Editör ve Yazar DPA onayı veremez; bu adım yalnızca Dernek Yöneticisine gösterilir.
- DPA metni FR (hukuken bağlayıcı sürüm), TR ve EN (bilgi amaçlı) olarak sunulur; bilgi amaçlı sürümlerde bu durum açıkça belirtilir.
- Mobil (375 px): metin kaydırılabilir alanda okunur, onay butonu ekranın altında sabit durur.

**US-21.2 – Yasal metin şablonları**
*Dernek Yöneticisi olarak, gizlilik politikası, çerez politikası ve mentions légales sayfalarımın hazır gelmesini istiyorum.*

Kabul kriterleri:
- Diyelim ki kiracı oluşturuldu, o zaman Gizlilik Politikası, Çerez Politikası ve Mentions légales sayfaları platform şablonlarından (SA-06) dernek bilgileriyle (resmi unvan, RNA no, adres, yayın sorumlusu, barındırıcı bilgileri) otomatik doldurulur (PRV-04).
- Eğer şablonun ihtiyaç duyduğu zorunlu bir alan (ör. yayın sorumlusu adı) boşsa, sayfa yine oluşturulur ama panelde "Yasal sayfanızda eksik bilgi var" uyarısı gösterilir ve eksik alan vurgulanır.
- Dernek Yöneticisi metni düzenleyebilir. "Şablona geri dön" eylemi, düzenlemeleri kaybedeceğini onay penceresiyle bildirir.
- Platform şablonu güncellenirse, düzenlenmemiş sayfalar otomatik güncellenir. Düzenlenmiş sayfalarda ise "Yeni şablon sürümü mevcut" bildirimi gösterilir ve içerik kendiliğinden değişmez.
- Footer'daki yasal linkler her dil sürümünde mevcuttur. Bir yasal sayfanın ilgili dilde çevirisi yoksa varsayılan dildeki (FR) sürüm gösterilir (US-10.2 b).
- Yetki: düzenleme yalnızca Dernek Yöneticisi ve Süper Admin; Editör görüntüler.

**US-21.3 – Onaya bağlı embed'ler**
*Ziyaretçi olarak, üçüncü taraf içerikler bana sorulmadan çerez bırakmasın istiyorum.*

Kabul kriterleri:
- Diyelim ki bir haberde YouTube videosu var, o zaman sayfa ilk yüklendiğinde üçüncü taraf hiçbir istek yapılmaz; yerine "Bu içerik YouTube tarafından sağlanır. Yüklemek için tıklayın" yer tutucusu ve gizlilik politikası linki gösterilir (PRV-03).
- Eğer ziyaretçi "Yükle"ye tıklarsa, yalnızca o embed `youtube-nocookie.com` üzerinden yüklenir. Seçim çerezle değil, yalnızca o sayfa görünümü boyunca bellekte tutulur.
- Eğer embed URL'si izin verilen sağlayıcı listesinde değilse (YouTube, Vimeo, OSM harita), editör kaydederken "Bu kaynak desteklenmiyor" hatası alır.
- Yer tutucu klavyeyle odaklanabilir, Enter ile yüklenir ve erişilebilir bir ada sahiptir (WCAG 2.1 AA).
- Yer tutucu metni ziyaretçinin site dilinde (FR/TR/EN) gösterilir.

**US-21.4 – İlgili kişi talepleri (erişim / silme)**
*Dernek Yöneticisi olarak, bir kişi verilerini istediğinde veya silinmesini talep ettiğinde bunu birkaç tıkla yapabilmek istiyorum (GDPR md. 15, 17).*

Kabul kriterleri:
- Diyelim ki yönetici "Kişisel veri talepleri" ekranına bir e-posta adresi girdi, o zaman yalnızca kendi kiracısındaki iletişim mesajları ve (Faz 2) abonelik kayıtları listelenir (PRV-06).
- "Dışa aktar" seçilirse kayıtlar JSON + okunabilir PDF olarak hazırlanır. İndirme linki 72 saat geçerlidir (US-01.5 ile aynı mekanizma).
- "Sil" seçilirse onay penceresi silinecek kayıt sayısını gösterir. Onay sonrası kayıtlar **kalıcı** silinir (çöp kutusuna gitmez; BR-PRV-02) ve audit log'a e-posta maskelenmiş olarak yazılır.
- Eğer e-postayla eşleşen kayıt yoksa, "Bu e-posta adresine ait kayıt bulunamadı" mesajı gösterilir ve bu sonuç da audit log'a yazılır.
- Eğer yönetici başka bir kiracının verisini sorgulamaya çalışırsa (API manipülasyonu), sonuçlar boş döner. Kiracı sunucuda belirlenir, istekten alınmaz (CLAUDE.md §4).
- Yetki: yalnızca Dernek Yöneticisi. Editör, Yazar ve Platform Destek bu ekrana erişemez.
- Mobil (375 px): arama, sonuç listesi ve eylem butonları tek sütunda kullanılabilir.

**US-21.5 – Otomatik saklama süreleri**
*Platform olarak, kişisel verileri saklama süresi dolunca kendiliğinden silmek istiyorum.*

Kabul kriterleri:
- Diyelim ki bir iletişim mesajı kiracının saklama süresinden (varsayılan 24 ay, 6–36 ay arası ayarlanabilir) daha eski, o zaman günlük `retention.purge` job'u mesajı kalıcı siler (BR-MSG-01, PRV-08).
- Eğer yönetici saklama süresini kısaltırsa, değişiklik bir sonraki job çalışmasında uygulanır ve ayar ekranında "X mesaj bir sonraki gece silinecek" önizlemesi gösterilir.
- Eğer saklama süresi için 6'dan küçük veya 36'dan büyük bir değer girilirse, kayıt engellenir ve doğrulama mesajı gösterilir.
- Çöp kutusundaki içerik 30 gün sonra kalıcı silinir (CLAUDE.md §6).
- Job her çalışmada kiracı bazında silinen kayıt sayısını loglar. Log'a kişisel veri yazılmaz.

### E22 – Süper Admin Operasyon Araçları

- Kiracı listesi: arama, filtre (durum, paket, şehir, son aktivite), sütunlar (ad, slug, durum, kullanıcı sayısı, içerik sayısı, depolama, son giriş, oluşturulma tarihi).
- Kiracı detay: özet, kullanıcılar, kota kullanımı, domainler, audit log, notlar (iç).
- **Destek modu ("kiracı olarak görüntüle"):** Gerekçe girilerek, zaman sınırlı (60 dk) erişim; kiracı yöneticisine bilgi e-postası; audit log.
- Global duyuru: tüm dernek panellerinde banner (ör. "Yeni özellik: Takvim feed'i").
- Platform ayarları: desteklenen diller, font listesi, rezerve slug'lar, varsayılan sayfa şablonları, e-posta şablonları, yasal metin şablonları.
- Sağlık ekranı: hata oranları, kuyruk durumu (görsel işleme, e-posta), domain/SSL durumları.
- Şablon güncellemeleri: Yeni sayfa şablonu/bölüm eklendiğinde tüm kiracılara "yeni özellik" olarak sunulur; mevcut içeriği bozmaz.

**US-22.1 – Kiracı listesi (SA-01)**
*Süper Admin olarak, 50+ derneği tek ekrandan arayıp filtreleyebilmek istiyorum.*

Kabul kriterleri:
- Diyelim ki Süper Admin SA-01'i açtı, o zaman kiracılar şu sütunlarla, sayfalı olarak listelenir: ad, slug, durum, kullanıcı sayısı, içerik sayısı, depolama, son giriş, oluşturulma tarihi.
- Ad veya slug ile arama, aksan ve büyük/küçük harf duyarsızdır ("Ecole" araması "École"u bulur).
- Filtreler: durum, paket, şehir, son aktivite ("30 gündür giriş yok" gibi). Sonuç yoksa "Kriterlere uyan dernek yok" mesajı gösterilir.
- Sayaçlar (kullanıcı/içerik/depolama) önceden hesaplanmış değerlerden okunur. Liste 500 kiracıda p95 < 500 ms'de yüklenir (§13.1).
- Yetki: Platform Destek salt okunur görür; Dernek rollerindeki kullanıcılar için ekran yoktur (403).
- Mobil (375 px): tablo kart görünümüne geçer (ad, durum rozeti, depolama).
- Çoklu dil: ekran metinleri admin arayüz dilinde (FR/TR/EN).

**US-22.2 – Kiracı detayı (SA-03)**
*Süper Admin olarak, bir derneğin durumunu tek sayfada görmek ve durum işlemlerini yapmak istiyorum.*

Kabul kriterleri:
- Diyelim ki Süper Admin bir kiracıyı açtı, o zaman sekmeler gösterilir: Özet, Kullanıcılar, Kota kullanımı, Domainler, Audit log, İç notlar.
- Durum geçişleri US-01.4'teki tabloya uyar. Her geçiş için gerekçe zorunludur; gerekçe boşsa işlem butonu pasif kalır.
- Eğer izin verilmeyen bir geçiş denenirse (ör. `silinmek-uzere → arsivlenmis`), API 422 döner ve arayüzde bu seçenek hiç gösterilmez.
- İç notlar yalnızca Süper Admin ve Platform Destek tarafından görülür; kiracı kullanıcılarına hiçbir API yanıtında dönmez (izolasyon testi).
- Platform Destek, durum işlemi yapamaz; yalnızca not ekleyebilir ve kullanıcıya şifre sıfırlama gönderebilir (§6.1).

**US-22.3 – Destek modu (SA-04)**
*Süper Admin olarak, bir derneğin sorununu görmek için onun panelini gerekçe göstererek ve zaman sınırıyla görüntülemek istiyorum.*

Kabul kriterleri:
- Diyelim ki Süper Admin "Kiracı olarak görüntüle"ye tıkladı ve gerekçe girdi, o zaman 60 dakika geçerli bir destek oturumu başlar (BR-SUP-01).
  - Panelin üstünde kalıcı, kapatılamaz bir şerit gösterilir: "Destek modu – Dernek A – kalan süre 59 dk – Çık".
  - Dernek A'nın tüm Dernek Yöneticilerine N-13 e-postası gönderilir (gerekçe dahil).
  - `support.session_started` olayı audit log'a yazılır (BR-AUTH-03).
- Destek oturumundaki her yazma işlemi audit log'a `via_support_session = true` işaretiyle ayrıca kaydedilir.
- Eğer gerekçe 10 karakterden kısaysa, oturum başlatılamaz.
- Eğer kullanıcının 2FA'sı etkin değilse, destek modu başlatılamaz (US-02.4) ve kullanıcı 2FA kurulumuna yönlendirilir.
- Eğer 60 dakika dolarsa, oturum sunucu tarafında sonlandırılır. Kaydedilmemiş form varsa "Destek süresi doldu" mesajı gösterilir ve `support.session_ended` olayı yazılır.
- Destek modunda kullanıcı silme, rol değiştirme ve kiracı silme işlemleri yapılamaz (BR-SUP-02). Bu işlemler kiracı detayından (US-22.2) yapılır.
- Platform Destek rolü destek modunu yalnızca salt okunur başlatabilir. Tüm yazma işlemleri 403 döner.

**US-22.4 – Global duyuru (SA-08)**
*Süper Admin olarak, tüm dernek panellerine duyuru göstermek istiyorum.*

Kabul kriterleri:
- Diyelim ki Süper Admin FR/TR/EN metinleri, başlangıç-bitiş tarihi ve tür (bilgi/uyarı) ile bir duyuru oluşturdu, o zaman başlangıç tarihinden itibaren tüm kiracı panellerinin üstünde, kullanıcının arayüz dilinde bir banner gösterilir.
- Eğer kullanıcının dilinde metin yoksa FR metni gösterilir. FR metni zorunludur; FR boşsa duyuru kaydedilemez.
- Kullanıcı banner'ı kapatabilir; kapatma durumu kullanıcı bazında saklanır ve aynı duyuru tekrar gösterilmez.
- Bitiş tarihi başlangıçtan önceyse, kayıt engellenir.
- Aynı anda en fazla 1 aktif duyuru gösterilir (BR-SUP-03); yeni duyuru, çakışan eskiyi sonlandırıp sonlandırmayacağını sorar.
- Banner public sitede görünmez. Mobilde metin satır kaydırır ve kapatma butonu en az 44×44 px dokunma alanına sahiptir.

**US-22.5 – Platform ayarları (SA-06)**
*Süper Admin olarak, tüm kiracıları etkileyen varsayılanları kod değiştirmeden yönetmek istiyorum.*

Kabul kriterleri:
- Yönetilen ayarlar: desteklenen diller, font listesi, rezerve slug'lar, şablon kataloğunda aktif/pasif şablonlar ve platform varsayılan şablonu (BR-TPL-03), `federationFeed.enabled` flag'i (US-23.4), varsayılan sayfa şablonları, e-posta şablonları (SA-07), yasal metin şablonları (US-21.2), DPA metni ve sürümü (US-21.1).
- Diyelim ki Süper Admin rezerve slug listesine `blog` ekledi, o zaman yeni kiracı oluşturmada `blog` reddedilir (BR-TEN-01). Mevcut `blog` slug'lı bir kiracı varsa ekran bunu uyarı olarak gösterir; mevcut kiracı etkilenmez.
- Eğer bir dil, çeviri dosyaları eksikken etkinleştirilmeye çalışılırsa, işlem engellenir ve eksik anahtar sayısı gösterilir (US-10.1).
- Eğer kullanımda olan bir font listeden kaldırılırsa, onu kullanan kiracılar varsayılan fonta düşer ve bu kiracı sayısı onay penceresinde gösterilir.
- Her ayar değişikliği önceki/yeni değer özetiyle platform audit log'una yazılır.
- Yetki: yalnızca Süper Admin; Platform Destek salt okunur.

**US-22.6 – Sistem sağlığı (SA-10)**
*Süper Admin olarak, platformda bir sorun olduğunu derneklerden önce fark etmek istiyorum.*

Kabul kriterleri:
- Ekran şunları gösterir: son 24 saatteki hata oranı (Sentry), job kuyruğu durumu (bekleyen/başarısız sayısı ve iş türü: `media.process`, `email.send` …), domain/SSL durumları ve süresi 14 günden az kalan sertifikalar.
- Diyelim ki başarısız bir job var, o zaman Süper Admin job'u yeniden deneyebilir. İşlem audit log'a yazılır.
- Eğer bir dış veri kaynağına (ör. Sentry API) ulaşılamazsa, o panel "Veri alınamadı" durumunu gösterir; diğer paneller çalışmaya devam eder.
- Başarısız job listesinde kişisel veri (e-posta, IP) maskelenmiş olarak gösterilir.
- Yetki: Süper Admin ve Platform Destek (salt okunur; yeniden deneme yalnızca Süper Admin'de).

---

### E23 – Federasyon Yönetimi ve İçerik Akışı

Platformda tek bir federasyon vardır ve tüm dernekler ona bağlıdır (A6, §7.4). Bu epik federasyonun kendi kiracısını, üye derneklerini izlemesini ve derneklere ortak içerik yayınlamasını kapsar.

**US-23.1 – Federasyon kiracısının kurulması**
*Süper Admin olarak, federasyonu platformda bir kez tanımlamak istiyorum, böylece tüm dernekler ona bağlanabilsin.*

**Persona:** Mali   **Öncelik:** Must   **Faz:** MVP   **Efor:** S
**Bağımlılıklar:** US-01.1

Kabul kriterleri:
- Diyelim ki platformda henüz federasyon yok, eğer Süper Admin seed veya SA-02 ekranıyla `type = federation` kiracısını oluşturursa, o zaman kiracı oluşturulur, varsayılan sayfaları ve teması atanır, ilk Federasyon Yöneticisine davet gider (N-01).
- Eğer zaten bir federasyon kiracısı varsa ve ikincisi oluşturulmaya çalışılırsa, o zaman işlem engellenir ve "Platformda yalnızca bir federasyon olabilir" hatası gösterilir (BR-FED-01). API 422 döner.
- Federasyon kiracısı silinemez ve askıya alınamaz. Bu seçenekler SA-03'te gösterilmez, API 422 döner (BR-FED-06).
- Federasyon oluşmadan dernek oluşturulmaya çalışılırsa, o zaman SA-02 "Önce federasyonu tanımlayın" mesajını gösterir (BR-FED-02).
- İzolasyon: federasyon kiracısının içerikleri, diğer kiracılarla aynı kurallarla izole edilir. İzolasyon paketine federasyon kiracısı eklenir.
- Çoklu dil: hata mesajları FR/TR/EN i18n anahtarlarıdır.
- Audit: `tenant.created` olayı `tenant_type = federation` ile yazılır.

**US-23.2 – Federasyon Yöneticisi rolü ve davet**
*Süper Admin olarak, federasyon personelini Federasyon Yöneticisi olarak davet etmek istiyorum, böylece federasyon kendi sitesini ve üye takibini yönetebilsin.*

**Persona:** Mali, Nadia   **Öncelik:** Must   **Faz:** MVP   **Efor:** M
**Bağımlılıklar:** US-23.1, US-02.1

Kabul kriterleri:
- Diyelim ki Süper Admin federasyon kiracısında bir kullanıcıyı "Federasyon Yöneticisi" rolüyle davet etti, o zaman kullanıcı daveti kabul ettiğinde federasyon kiracısında Dernek Yöneticisi yetkilerine ve §6.4'teki üye dernek okuma yetkilerine sahip olur.
- Federasyon Yöneticisi rolü yalnızca federasyon kiracısında atanabilir. Bir dernek kiracısında bu rol seçeneği gösterilmez ve API 422 döner.
- Federasyon kiracısında en az 1 aktif Federasyon Yöneticisi bulunur. Son yönetici silinemez (BR-AUTH-01 ile aynı mantık).
- Federasyon Yöneticisinin aynı zamanda bir derneğin üyesi olması mümkündür. Bu durumda dernek seçicide (ADM-02) federasyon ve dernek ayrı ayrı listelenir.
- Federasyon Yöneticisi bir üye derneğin taslağını, iç belgesini, iletişim mesajını veya kullanıcı listesini API ile istemeye çalışırsa, o zaman 404 döner ve deneme loglanır (BR-FED-03, BR-AUTH-04).
- 2FA bu rol için önerilir, zorunlu değildir (US-02.4). Zorunluluk Q11 ile birlikte değerlendirilecek.

**US-23.3 – Üye dernekler paneli (FED-01, FED-02)**
*Federasyon Yöneticisi olarak, tüm üye derneklerin sitelerinin durumunu tek ekranda görmek istiyorum, böylece desteğe ihtiyacı olan derneklere ulaşabileyim.*

**Persona:** Nadia   **Öncelik:** Must   **Faz:** MVP   **Efor:** M
**Bağımlılıklar:** US-23.2, US-22.1 (önceden hesaplanmış sayaçlar)

Kabul kriterleri:
- Diyelim ki Federasyon Yöneticisi FED-01'i açtı, o zaman üye dernekler şu sütunlarla, sayfalı olarak listelenir: ad, şehir, durum, seçili şablon, son yayın tarihi, son 30 gün yayın sayısı, kurulum adımı (ör. 5/9), public site linki.
- Ad veya şehir ile arama aksan ve büyük/küçük harf duyarsızdır. Filtreler: durum, şehir, "30 gündür yayın yok", "kurulumu tamamlanmamış". Sonuç yoksa "Kriterlere uyan dernek yok" mesajı gösterilir.
- Bir derneğe tıklanınca FED-02 özet ekranı açılır: aylık yayın grafiği (son 12 ay), içerik sayıları (haber, etkinlik, albüm, belge), son giriş tarihi (kişi adı olmadan), yönetici sayısı. Görüntüleme `federation.member_viewed` olarak audit log'a yazılır (BR-AUTH-05).
- Ekranda kişisel veri gösterilmez: kullanıcı adları, e-postalar ve iletişim mesajları yer almaz (BR-FED-03).
- Liste CSV olarak dışa aktarılabilir. CSV yalnızca ekrandaki sütunları içerir.
- Sayaçlar önceden hesaplanmış değerlerden okunur. Liste 500 dernekte p95 < 500 ms'de yüklenir (§13.1).
- Yetki: yalnızca Federasyon Yöneticisi ve Süper Admin. Dernek rolleri için ekran yoktur (403).
- Mobil (375 px): tablo kart görünümüne geçer (ad, durum rozeti, son yayın tarihi).
- Çoklu dil: ekran metinleri admin arayüz dilinde (FR/TR/EN), tarihler federasyon saat diliminde.
- Analitik olayı: `federation_members_viewed` { tenantId }.

**US-23.4 – Federasyondan derneklere içerik akışı (feature flag)**
*Federasyon Yöneticisi olarak, bir duyuru veya etkinliği bir kez yayınlayıp tüm üye derneklerin sitelerinde göstermek istiyorum, böylece ortak mesajlar tek tek iletilmek zorunda kalmasın.*

**Persona:** Nadia, Hakan   **Öncelik:** Should   **Faz:** MVP sonu, flag arkasında   **Efor:** L (dikey dilimlere bölünecek: haber akışı → etkinlik akışı)
**Bağımlılıklar:** US-23.1, US-05.1, US-06.1

**Feature flag'ler:**
| Flag | Seviye | Kim değiştirir | Varsayılan |
|---|---|---|---|
| `federationFeed.enabled` | Platform (global) | Süper Admin | Kapalı |
| `showFederationContent` | Dernek kiracısı (`settings_json`) | Dernek Yöneticisi, Süper Admin | Q13'e göre belirlenecek (öneri: açık) |

Kabul kriterleri:
- Diyelim ki `federationFeed.enabled` açık, eğer Federasyon Yöneticisi bir haber, duyuru veya etkinliği "Üye derneklerin sitelerinde göster" seçeneğiyle yayınlarsa, o zaman içerik `showFederationContent` açık olan her derneğin sitesinde, ilgili listede (haberler veya etkinlikler) ve ana sayfa bölümünde, 60 saniye içinde görünür (BR-FED-04, BR-FED-05).
- Akış içeriği dernek sitesinde "Federasyondan" rozetiyle gösterilir. Detay sayfası dernek sitesinin şablonu ve renkleriyle açılır. Canonical URL federasyon sitesindeki asıl içeriği gösterir (SEO tekrar içerik önlemi).
- Akış içeriği federasyon kiracısında tek kayıt olarak durur. Dernek kullanıcıları bu içeriği düzenleyemez veya silemez. Panelde salt okunur listelenir (BR-FED-04).
- Eğer global flag kapalıysa, o zaman "Üye derneklerin sitelerinde göster" seçeneği federasyon panelinde gösterilmez ve hiçbir dernek sitesinde akış içeriği görünmez.
- Eğer bir dernek `showFederationContent` ayarını kapatırsa, o zaman akış içerikleri o derneğin sitesinden 60 saniye içinde kalkar. Diğer dernekler etkilenmez.
- Federasyon içeriği yayından kaldırır veya silerse, o zaman tüm dernek sitelerinden 60 saniye içinde kalkar. Dernek sitesindeki detay URL'si 410 döner.
- Akış içerikleri dernek sitesinin arama sonuçlarında ve arşivinde "Federasyondan" rozetiyle yer alır. Dernek sayaçlarına ve "Rakamlarla dernek" istatistiklerine dahil edilmez.
- Çoklu dil: akış içeriği derneğin sitesindeki dilde gösterilir. O dilde çeviri yoksa US-10.2'deki kiracı ayarı uygulanır (gizle veya FR sürümünü notla göster).
- Askıdaki veya kurulumdaki dernek sitelerinde akış içeriği gösterilmez (BR-TEN-02, BR-TEN-03).
- Bildirim: akış içeriği yayınlandığında dernek yöneticilerine panel bildirimi gider (Faz 2, E19). MVP'de bildirim yoktur.
- Gizlilik: akış yeni kişisel veri toplamaz.
- İzolasyon: bir dernek başka bir derneğin içeriğini akış yoluyla göremez. Akış yalnızca federasyon → dernek yönündedir (BR-FED-04). İzolasyon paketine eklenir.
- Analitik olayı: `federation_content_published` { tenantId, type, memberCount }.

**Kapsam dışı:** Dernekten federasyona veya dernekten derneğe içerik paylaşımı (ortak etkinlik için US-16.3), akış içeriğini dernek bazında düzenleme, belirli derneklere hedefleme (Faz 2 adayı).

**US-23.5 – Federasyon sitesinde üye dernek dizini**
*Ziyaretçi olarak, federasyonun sitesinde tüm üye dernekleri görmek ve sitelerine gitmek istiyorum.*

**Persona:** Julie, Hakan   **Öncelik:** Should   **Faz:** MVP   **Efor:** S
**Bağımlılıklar:** US-23.1

Kabul kriterleri:
- Diyelim ki ziyaretçi federasyon sitesinde "Üye dernekler" sayfasını (§7.3) açtı, o zaman yalnızca `aktif` durumdaki derneklerin logo, ad, şehir ve site linki listelenir (BR-PRT-01 ile aynı mantık).
- Şehre göre filtre ve ad araması bulunur. Sonuç yoksa "Dernek bulunamadı" mesajı gösterilir.
- Kurulumdaki, askıdaki veya arşivlenmiş dernekler listelenmez.
- Sayfa yalnızca federasyon kiracısında vardır. Bir dernek sitesinde bu URL 404 döner.
- Harita görünümü Faz 2'de E16 ile gelir.
- Mobil: tek sütun kart listesi. Çoklu dil: sayfa metinleri FR/TR/EN.

---

## 9. Veri Modeli

> Tüm kiracıya ait tablolarda `tenant_id` (FK, zorunlu, indeksli) bulunur. Ortak alanlar: `id (UUID)`, `created_at`, `updated_at`, `created_by`, `updated_by`, `deleted_at` (soft delete).

### 9.1 Varlık İlişki Özeti

```
Tenant(federation) 1──* Tenant(association)   (parent_id; tek federasyon)
Tenant 1──* Domain
Tenant 1──1 Theme (+ ThemeVersion *) ; Theme *──1 Template (kodda tanımlı katalog)
Tenant 1──1 SiteSettings
Tenant 1──* Membership *──1 User
Tenant 1──* Page / Post / Event / Album / Document / Media / Category / Tag
Tenant 1──* BoardTerm 1──* BoardMember
Tenant 1──* ContactMessage
Tenant 1──* Subscriber (Faz 2)
Tenant 1──* AuditLog
Post/Event/Page *──* Tag ; *──1 Category
Album *──* Media ; Event 0..1──* Album
Event 1──* EventOccurrence (tekrarlayan)
Document 1──* DocumentVersion
Her içerik: translation_group_id (aynı içeriğin dil sürümlerini bağlar)
```

### 9.2 Varlıklar

**Tenant (Dernek)**
| Alan | Tip | Not |
|---|---|---|
| id | UUID | PK |
| name | string(150) | Zorunlu |
| slug | string(40) | Benzersiz |
| type | enum | `federation`, `association`. Yalnızca bir `federation` kaydı olabilir (BR-FED-01) |
| parent_id | FK → Tenant | `association` için zorunlu ve federasyonu gösterir; `federation` için null (BR-FED-02). İndeksli |
| legal_name | string(200) | Resmi unvan |
| registration_no | string(50) | RNA / sicil no |
| founded_year | int | |
| city, country | string | country: ISO-3166 |
| timezone | string | Varsayılan Europe/Paris |
| default_locale | string(5) | Varsayılan fr |
| locales | string[] | ör. [fr, tr]; MVP değerleri: fr, tr, en |
| status | enum | aktif-kurulumda, aktif, askida, arsivlenmis, silinmek-uzere |
| plan_id | FK | |
| storage_used_bytes | bigint | Türetilmiş, periyodik |
| onboarding_step | int | |
| published_at | datetime | İlk yayına alma |
| settings_json | jsonb | Feature flag'ler (editor_can_publish, approval_flow, show_federation_content, …) |

**Domain**: id, tenant_id, hostname (benzersiz), type (subdomain/custom), is_primary, verification_status (bekliyor/dogrulandi/hata), ssl_status, verified_at, last_checked_at.

**User**: id, email (benzersiz), name, avatar_media_id, ui_locale, password_hash, mfa_enabled, mfa_secret (şifreli), last_login_at, status (aktif/kilitli/pasif), is_super_admin, is_support.

**Membership**: id, user_id, tenant_id, role (admin/editor/author/federation_admin – `federation_admin` yalnızca federasyon kiracısında), title, invited_by, invited_at, accepted_at, status (davet-edildi/aktif/cikarildi). Benzersiz: (user_id, tenant_id).

**Invitation**: id, tenant_id, email, role, token_hash, expires_at, accepted_at, revoked_at.

**Theme**: tenant_id, template_key (katalogdaki şablon anahtarı), template_options (jsonb – seçilen şablonun sunduğu varyantlar, ör. ana sayfa düzeni, header stili), logo_media_id, logo_dark_media_id, favicon_media_id, og_default_media_id, color_primary, color_secondary, color_accent, font_heading, font_body, radius, custom_css (Faz 2), version.
**ThemeVersion**: theme snapshot (jsonb, şablon anahtarı ve seçenekleri dahil), created_at, created_by – son 5 sürüm.

**Template (katalog)**: Veritabanı tablosu değildir. Kodda tanımlı, sürümlenen bir katalogdur: key, ad (i18n), açıklama (i18n), önizleme görselleri (masaüstü + mobil), desteklenen ana sayfa bölümleri, sunduğu seçenekler (template_options şeması), durum (aktif/kullanımdan kalkıyor). Süper Admin SA-06'da şablonları aktif veya pasif yapabilir, yeni şablon ekleyemez (yeni şablon = kod + sürüm).

**SiteSettings**: tenant_id, tagline (i18n), short_description (i18n), address, phone, email, opening_hours (i18n), geo_lat, geo_lng, socials (jsonb), donation_url, membership_url, homepage_sections (jsonb: sıra + açık/kapalı + ayarlar), menu (jsonb), footer (jsonb), announcement_bar (jsonb), contact_subjects (i18n list), contact_recipients (user_id[]), message_retention_months.

**Page**: id, tenant_id, locale, translation_group_id, title, slug, parent_id, type (system/custom), system_key (about/mission/history/board/contact/privacy/cookies), cover_media_id, blocks (jsonb), seo (jsonb), status, published_at, show_in_menu, sort_order.

**Post (Haber/Duyuru)**: id, tenant_id, locale, translation_group_id, type (news/announcement/press), title, slug, excerpt, cover_media_id, blocks, category_id, is_featured, is_pinned, status, published_at, expires_at, album_id, seo, reading_time (türetilmiş), view_count (türetilmiş), distribute_to_members (bool – yalnızca federasyon kiracısında anlamlı, US-23.4).

**Event**: id, tenant_id, locale, translation_group_id, title, slug, cover_media_id, poster_media_id, blocks, starts_at, ends_at, all_day, recurrence_rule (RFC 5545 RRULE), location_type (physical/online/hybrid), venue_name, address, geo_lat, geo_lng, online_url, online_url_reveal_minutes, category_id, audiences (enum[]), price_type, price_text, registration_type (none/external/internal), registration_url, capacity, event_status (scheduled/postponed/cancelled/full), show_on_portal, co_organizer_tenant_ids (Faz 2), distribute_to_members (bool – yalnızca federasyon kiracısında, US-23.4), report_blocks (etkinlik sonrası rapor), attendee_count, album_id, status, published_at, seo.
**EventOccurrence**: event_id, starts_at, ends_at, is_cancelled, override_json.

**Album**: id, tenant_id, locale, translation_group_id, title, slug, description, date, cover_media_id, event_id, category_id, consent_confirmed (bool), allow_download, status, published_at.
**AlbumItem**: album_id, media_id, sort_order, caption (i18n).

**Media**: id, tenant_id, filename, mime_type, size_bytes, width, height, duration, alt_text (i18n), caption, credit, focal_x, focal_y, variants (jsonb), storage_key, uploaded_by, folder, usage_count (türetilmiş), exif_taken_at (GPS hariç).

**Document**: id, tenant_id, locale, title, description, doc_type, year, visibility (public/internal/unlisted), unlisted_token, current_version_id, category_id, status, published_at.
**DocumentVersion**: id, document_id, media_id, version_no, notes, extracted_text (arama için), preview_media_id, created_at.

**BoardTerm**: id, tenant_id, name (ör. "2024–2026 Dönemi"), starts_on, ends_on, is_current.
**BoardMember**: id, term_id, full_name, role_title (i18n), photo_media_id, bio (i18n), email, show_email, consent_confirmed, sort_order.

**Category**: id, tenant_id, scope (post/event/document/album), name (i18n), slug, color, icon, sort_order.
**Tag**: id, tenant_id, name, slug.

**ContactMessage**: id, tenant_id, name, email, phone, subject, message, consent_at, ip_hash, status (yeni/okundu/yanitlandi/arsiv), spam_score, delete_after.

**Subscriber (Faz 2)**: id, tenant_id, email, locale, preferences, confirmed_at, unsubscribed_at, token.

**Redirect**: id, tenant_id, from_path, to_path, code (301/302), hits.

**AuditLog**: id, tenant_id (nullable – platform olayları), actor_user_id, action, target_type, target_id, diff_summary (jsonb), ip_truncated, user_agent, created_at.

**Plan**: id, name, max_users, max_storage_gb, max_custom_pages, max_locales, custom_domain_allowed, video_upload_allowed, remove_branding, price_monthly.

**ExportJob**: id, tenant_id, requested_by, status, file_key, expires_at.

---

## 10. İş Kuralları

| ID | Kural |
|---|---|
| BR-TEN-01 | Slug benzersiz, küçük harf, `a-z0-9-`, 3–40 karakter, rezerve kelime olamaz |
| BR-TEN-02 | Kiracı `aktif` olmadan public site "Yakında" sayfası gösterir ve `noindex` |
| BR-TEN-03 | Askıdaki kiracının içerikleri public'te görünmez, veriler korunur |
| BR-TEN-04 | Silme talebinden 30 gün sonra kalıcı silme; yedeklerde 35 gün sonra tamamen temizlenir |
| BR-AUTH-01..04 | Bölüm 6.3 |
| BR-CNT-01 | Slug, kiracı + dil + içerik türü içinde benzersizdir; çakışmada otomatik `-2` eklenir |
| BR-CNT-02 | Yayınlanmış içeriğin slug'ı değişirse eski URL'den 301 yönlendirme otomatik oluşturulur |
| BR-CNT-03 | Ana sayfada aynı anda en fazla 3 "öne çıkan" haber; 4. işaretlenirse en eskisinin işareti kaldırılır (kullanıcıya bilgi verilir) |
| BR-CNT-04 | Kapak görseli eklenen her medya için alt metin istenir; boş bırakılırsa uyarı (engelleyici değil); public'te başlık alt metin olarak kullanılır |
| BR-CNT-05 | Zamanlanmış içerik, yayın zamanında kiracı saat dilimine göre yayınlanır |
| BR-CNT-06 | Çöp kutusundaki içerik public'te 404/410 döner |
| BR-EVT-01 | Etkinlik `ends_at` (yoksa `starts_at` günü 23:59) geçince "geçmiş" sayılır |
| BR-EVT-02 | `ends_at` ≥ `starts_at` olmalı |
| BR-EVT-03 | Tekrarlayan etkinliklerin en fazla 2 yıl ileri tekrarı üretilir |
| BR-EVT-04 | İptal edilen etkinlik silinmez, rozetle gösterilir, JSON-LD `eventStatus=EventCancelled` |
| BR-EVT-05 | Online link, `online_url_reveal_minutes` ayarı varsa etkinlikten X dk öncesine kadar gizlenir |
| BR-ARCH-01 | Arşive düşen içerikler aramada ve arşiv sayfasında her zaman erişilebilir kalır |
| BR-ARCH-02 | Geçmiş tarihli yeni içerik ana sayfa "son haberler" bölümünde gösterilmez (yalnızca son 90 gün) |
| BR-MED-01 | Kiracı kota dolarsa yeni yükleme engellenir; mevcut site etkilenmez |
| BR-MED-02 | Kullanımda olan medya silinemez (önce bağlantılar kaldırılmalı) veya "yine de sil" ile silinir ve içeriklerden kaldırılır (yalnızca yönetici) |
| BR-MED-03 | GPS EXIF verisi her zaman silinir |
| BR-DOC-01 | `internal` belgeler hiçbir public listede, aramada, sitemap'te yer almaz |
| BR-LNG-01 | Varsayılan dildeki sürümü olmayan içerik yayınlanamaz (önce varsayılan dil) – kiracı ayarıyla esnetilebilir |
| BR-MSG-01 | İletişim mesajları kiracı saklama süresi sonunda otomatik silinir |
| BR-MSG-02 | Aynı IP'den 10 dk içinde en fazla 3 form gönderimi |
| BR-PRT-01 | Yalnızca `aktif` kiracıların `show_on_portal=true` içerikleri portalda görünür |
| BR-BRD-01 | Aynı anda yalnızca bir `is_current` yönetim kurulu dönemi olabilir |
| BR-AUD-01 | Audit log kayıtları hiçbir rol tarafından güncellenemez veya silinemez; yalnızca `retention.purge` job'u ve kiracı kalıcı silme akışı siler (DB düzeyinde UPDATE/DELETE yetkisi olmayan rol) |
| BR-AUD-02 | `diff_summary` kişisel veri içermez: yalnızca alan adları ve durum geçişleri yazılır; e-postalar maskelenir, IP kısaltılır |
| BR-AUD-03 | Audit log yazımının başarısız olması asıl işlemi geri almaz; kayıt kuyruk üzerinden yeniden denenir ve hata izlenir |
| BR-SUP-01 | Destek oturumu en fazla 60 dakikadır, gerekçe (≥ 10 karakter) ve etkin 2FA gerektirir; başlangıçta kiracının tüm yöneticilerine bildirim (N-13) gider |
| BR-SUP-02 | Destek oturumunda kullanıcı silme, rol değiştirme ve kiracı silme yapılamaz |
| BR-SUP-03 | Aynı anda en fazla 1 aktif global duyuru gösterilir |
| BR-PRV-01 | DPA'nın güncel sürümü onaylanmamış kiracıda panel kullanılabilir kalır ancak yöneticilere kalıcı uyarı gösterilir |
| BR-PRV-02 | İlgili kişi talebiyle yapılan silme kalıcıdır, çöp kutusuna gitmez; silme olayı maskelenmiş olarak audit log'a yazılır |
| BR-FED-01 | Platformda en fazla 1 adet `type = federation` kiracı bulunur; ikincisinin oluşturulması 422 ile reddedilir |
| BR-FED-02 | Her `association` kiracısının `parent_id` değeri zorunludur ve federasyon kiracısını gösterir; federasyon tanımlanmadan dernek oluşturulamaz; bağımsız dernek yoktur |
| BR-FED-03 | Federasyon Yöneticisi üye derneklerin yalnızca §6.4'teki özet verilerini ve yayındaki public içeriklerini okur; üye dernek içeriğini düzenleyemez; taslak, iç belge, iletişim mesajı, kullanıcı listesi ve audit log'a erişim 404 döner |
| BR-FED-04 | Federasyon akış içeriği federasyon kiracısında tek kayıttır; dernek sitelerinde yalnızca okunur gösterilir, dernek tablosuna kopyalanmaz; akış yalnızca federasyon → dernek yönündedir |
| BR-FED-05 | Akış içeriği yalnızca `federationFeed.enabled = true` ve derneğin `showFederationContent = true` olduğu durumda ve yalnızca `aktif` dernek sitelerinde görünür; yayın, kaldırma ve flag değişikliği ≤ 60 sn'de yansır |
| BR-FED-06 | Federasyon kiracısı askıya alınamaz, arşivlenemez ve silinemez |
| BR-TPL-01 | Şablon değişikliği içerik, ayar veya ana sayfa bölümü silmez; yeni şablonun desteklemediği bölümler gizlenir ve önceki şablona dönüldüğünde geri gelir |
| BR-TPL-02 | Katalogdaki her şablon, 8 hazır paletin her biriyle WCAG 2.1 AA kontrast ve axe testlerinden geçmeden ve performans bütçesini (§13.1, CLAUDE.md §9) karşılamadan aktif yapılamaz |
| BR-TPL-03 | Pasif yapılan şablon yeni seçimde gösterilmez, onu kullanan kiracılar etkilenmez; bir şablon katalogdan tamamen kaldırılırsa, onu kullanan kiracılar Süper Admin onayıyla platform varsayılan şablonuna geçer ve etkilenen kiracı sayısı onay penceresinde gösterilir |
| BR-TPL-04 | MVP katalogunda en az 3, en fazla 4 aktif şablon bulunur; Faz 2'de katalog en fazla 10 şablona çıkar |

---

## 11. İçerik Yaşam Döngüsü (Durum Makinesi)

```
               ┌────────────┐  onaya gönder   ┌─────────────────┐
  oluştur ───► │   TASLAK   │ ──────────────► │ ONAY BEKLİYOR   │ (Faz 2)
               └─────┬──────┘ ◄────────────── └───────┬─────────┘
                     │         reddet (gerekçe)       │ onayla
          yayınla    │                                 │
   (tarih ≤ şimdi)   ▼          (tarih > şimdi)        ▼
               ┌────────────┐ ◄──────────────── ┌──────────────┐
               │  YAYINDA   │   zamanı gelince  │ ZAMANLANMIŞ  │
               └─────┬──────┘                   └──────────────┘
          arşivle    │    yayından kaldır
          ┌──────────┼───────────────┐
          ▼                          ▼
   ┌────────────┐            ┌────────────────────┐
   │ ARŞİVLENDİ │            │ YAYINDAN KALDIRILDI│
   │ (görünür,  │            │ (public'te 410)    │
   │ listelerde │            └─────────┬──────────┘
   │ değil)     │                      │
   └─────┬──────┘                      │  sil
         └──────────────┬──────────────┘
                        ▼
                ┌──────────────┐   30 gün   ┌──────────────┐
                │ ÇÖP KUTUSU   │ ─────────► │ KALICI SİLME │
                └──────────────┘            └──────────────┘
```

| Durum | Public görünürlük | Listeler | Arama | Arşiv | Düzenlenebilir |
|---|---|---|---|---|---|
| Taslak | ✗ (önizleme linki hariç) | ✗ | ✗ | ✗ | ✓ |
| Onay bekliyor | ✗ | ✗ | ✗ | ✗ | Onaylayan |
| Zamanlanmış | ✗ | ✗ | ✗ | ✗ | ✓ |
| Yayında | ✓ | ✓ | ✓ | ✓ | ✓ (değişiklik anında yayına yansır; Faz 2'de "değişiklik taslağı") |
| Arşivlendi | ✓ (doğrudan URL) | ✗ | ✓ | ✓ | ✓ |
| Yayından kaldırıldı | ✗ (410) | ✗ | ✗ | ✗ | ✓ |
| Çöp kutusu | ✗ (410) | ✗ | ✗ | ✗ | Yalnızca geri yükle |

> Not: Etkinlikler için "geçmiş" bir durum değil, tarihten türetilen bir görünüm özelliğidir; geçmiş etkinlik "Yayında" durumunda kalır ve Geçmiş Etkinlikler listesinde gösterilir.

---

## 12. Ekran Envanteri

### 12.1 Public Site (her kiracı)
| Kod | Ekran | Notlar |
|---|---|---|
| PUB-01 | Ana sayfa | Bölüm bazlı, seçilen şablona göre (MVP: 3–4 şablon) |
| PUB-02 | Hakkımızda / kurumsal sayfa şablonu | |
| PUB-03 | Özel sayfa | Blok render |
| PUB-04 | Haber listesi | Filtre, sayfalama |
| PUB-05 | Haber detayı | Paylaşım, ilgili haberler |
| PUB-06 | Etkinlik listesi / takvim | Liste/ay/hafta |
| PUB-07 | Etkinlik detayı | Takvime ekle, harita, durum rozeti, rapor bölümü |
| PUB-08 | Geçmiş etkinlikler | Yıl filtresi |
| PUB-09 | Galeri (albüm listesi) | |
| PUB-10 | Albüm detayı + lightbox | |
| PUB-11 | Belgeler | Tür gruplu |
| PUB-12 | Yönetim kurulu (+ geçmiş dönemler) | |
| PUB-13 | İletişim | Form + harita |
| PUB-14 | Arşiv (yıl zaman çizelgesi) | |
| PUB-15 | Arama sonuçları | |
| PUB-16 | Yasal sayfalar (gizlilik, çerez, künye/mentions légales) | Şablondan otomatik |
| PUB-17 | "Yakında" / "Askıda" / 404 / 410 | Markalı |
| PUB-18 | Çerez onay bandı | Yalnızca gerekirse (embed kullanılırsa) |
| PUB-19 | Üye dernekler dizini | Yalnızca federasyon sitesinde (US-23.5) |

### 12.2 Dernek Admin Paneli
| Kod | Ekran |
|---|---|
| ADM-01 | Giriş / sihirli link / şifre sıfırlama / 2FA |
| ADM-02 | Dernek seçici |
| ADM-03 | Kurulum sihirbazı (9 adım; adım 4: şablon galerisi) |
| ADM-04 | Kontrol paneli (dashboard) |
| ADM-05 | Haberler: liste / oluştur-düzenle / hızlı haber (mobil) |
| ADM-06 | Etkinlikler: liste / takvim görünümü / oluştur-düzenle / etkinlik sonrası rapor |
| ADM-07 | Sayfalar: liste (ağaç) / düzenle (blok editör) |
| ADM-08 | Galeri: albümler / albüm düzenle (toplu yükleme, sıralama) |
| ADM-09 | Medya kütüphanesi / medya detayı |
| ADM-10 | Belgeler: liste / yükle / sürümler |
| ADM-11 | Yönetim kurulu: dönemler / üyeler |
| ADM-12 | Kategoriler & etiketler |
| ADM-13 | Gelen mesajlar |
| ADM-14 | Görünüm: şablon galerisi, logo, renk, font, şablon seçenekleri + canlı önizleme |
| ADM-15 | Site ayarları: genel, iletişim, sosyal, menü, footer, ana sayfa bölümleri, duyuru bandı, diller |
| ADM-16 | Kullanıcılar & davetler |
| ADM-17 | Domain ayarları |
| ADM-18 | Yönlendirmeler (redirect) |
| ADM-19 | Çöp kutusu |
| ADM-20 | Denetim kaydı |
| ADM-21 | Analitik (Faz 2) |
| ADM-22 | Veri dışa aktarma & gizlilik araçları |
| ADM-23 | Profilim |
| ADM-24 | Yardım merkezi (videolu kısa rehberler, SSS) |

### 12.3 Süper Admin Paneli
| Kod | Ekran |
|---|---|
| SA-01 | Kiracı listesi |
| SA-02 | Yeni kiracı / CSV içe aktarma |
| SA-03 | Kiracı detayı (özet, kullanıcılar, kota, domain, log, notlar, durum işlemleri) |
| SA-04 | Destek modu |
| SA-05 | Planlar & kotalar |
| SA-06 | Platform ayarları (diller, fontlar, rezerve slug, şablonlar, yasal metinler) |
| SA-07 | E-posta şablonları |
| SA-08 | Global duyurular |
| SA-09 | Platform raporları |
| SA-10 | Sistem sağlığı (kuyruklar, domain/SSL, hatalar) |
| SA-11 | Merkezi portal yönetimi (öne çıkarma, onaylar) – Faz 2 |
| SA-12 | Global audit log |

### 12.3a Federasyon Paneli (federasyon kiracısında, Federasyon Yöneticisi)
| Kod | Ekran |
|---|---|
| FED-01 | Üye dernekler listesi (US-23.3) |
| FED-02 | Üye dernek özeti (US-23.3) |
| FED-03 | Federasyon akış içerikleri (haber/etkinlik formunda "Üye derneklerin sitelerinde göster" + akış listesi; flag açıksa, US-23.4) |

> Federasyonun kendi sitesinin yönetimi ADM-xx ekranlarıyla aynıdır.

### 12.4 Merkezi Portal (Faz 2)
| Kod | Ekran |
|---|---|
| POR-01 | Portal ana sayfa |
| POR-02 | Dernek dizini (liste + harita) |
| POR-03 | Birleşik etkinlik takvimi |
| POR-04 | Haber akışı |
| POR-05 | Portal arama |

---

## 13. Fonksiyonel Olmayan Gereksinimler

### 13.1 Performans
| Metrik | Hedef |
|---|---|
| LCP (mobil, 4G) | < 2,5 sn (p75) |
| INP | < 200 ms |
| CLS | < 0,1 |
| Public sayfa TTFB (önbellekten) | < 200 ms |
| Admin panel ekran açılışı | < 1,5 sn |
| Arama yanıtı | < 300 ms |
| İçerik yayınından public görünürlüğe | < 60 sn |
| Görsel işleme (tek fotoğraf) | < 10 sn |
| Lighthouse skoru (public) | Performans ≥ 90, Erişilebilirlik ≥ 95, SEO ≥ 95 |

### 13.2 Ölçeklenebilirlik
- Hedef kapasite: 500 kiracı, 5.000 panel kullanıcısı, 1 M aylık sayfa görüntüleme, 2 TB medya – mimari değişikliği olmadan.
- Yatay ölçekleme: uygulama durumsuz (stateless); medya CDN üzerinden.

### 13.3 Erişilebilirlik ve Kullanılabilirlik
- WCAG 2.1 AA (public site ve admin panel).
- Klavye ile tam gezinme, ekran okuyucu etiketleri, odak göstergeleri, renk kontrastı otomatik kontrol.
- **Mobil öncelikli admin paneli:** Haber, etkinlik ve albüm oluşturma 375 px genişlikte sorunsuz.
- Admin arayüzü dilleri: TR, FR, EN.
- Her ekranda bağlamsal yardım (ℹ️ ipuçları) ve boş durum (empty state) rehberleri.
- Tarayıcı desteği: Chrome, Safari, Firefox, Edge – son 2 sürüm; iOS Safari 15+, Android Chrome.

### 13.4 Güvenlik
- OWASP ASVS Seviye 2 hedefi; OWASP Top 10'a karşı test.
- Kiracı izolasyonu: merkezi access yardımcıları + tek veri erişim modülü; PostgreSQL RLS Faz 1.5 (ADR-007); her sürümde otomatik **kiracılar arası erişim testleri** (CI'da zorunlu). Testler federasyon → dernek sınırını da kapsar (BR-FED-03, BR-FED-04).
- Tüm trafik HTTPS (HSTS); güvenlik başlıkları (CSP, X-Frame-Options, Referrer-Policy).
- Zengin metin ve SVG sanitize (XSS).
- Yükleme güvenliği: MIME doğrulama (içerik bazlı), virüs taraması (ClamAV) belgeler için, boyut sınırları.
- Hassas verilerin şifrelenmesi: dinlenme halinde (DB ve depolama), 2FA sırları uygulama düzeyinde şifreli.
- Oran sınırlama: giriş, form, API.
- Bağımlılık taraması (Dependabot/Snyk), yılda 1 harici pentest (Faz 2 sonrası).

### 13.5 Erişilebilirlik (Availability), Yedekleme, Felaket Kurtarma
| Metrik | Hedef |
|---|---|
| Uptime | ≥ %99,5 aylık |
| RPO (veri kaybı toleransı) | ≤ 24 saat (günlük yedek) + PITR ile ≤ 5 dk (Faz 2) |
| RTO (kurtarma süresi) | ≤ 4 saat |
| Yedek saklama | Günlük 14 gün, haftalık 8 hafta, aylık 6 ay; AB içinde ayrı bölge |
| Yedekten geri dönüş testi | 3 ayda bir |
| Planlı bakım | Gece 02:00–05:00 (Europe/Paris), 48 saat önceden duyuru |

### 13.6 Gözlemlenebilirlik
- Merkezi loglama (kiracı ID'li), hata takibi (Sentry), uptime izleme, kuyruk metrikleri.
- Alarm: hata oranı > %2 (5 dk), SSL bitimine < 14 gün, depolama > %80.

### 13.7 Bakım ve Sürüm Yönetimi
- CI/CD; staging ortamı; özellik bayrakları (feature flags) ile kiracı bazlı kademeli açılış.
- Veritabanı migrasyonları geriye uyumlu; sıfır kesintili deploy.
- Sürüm notları dernek panelinde "Yenilikler" bölümünde.

---

## 14. Gizlilik ve GDPR Uyumu

### 14.1 Roller
- **Dernek** = Veri sorumlusu (controller) kendi sitesindeki kişisel veriler için (iletişim mesajları, yönetim kurulu bilgileri, fotoğraflardaki kişiler, aboneler).
- **Platform** = Veri işleyen (processor) → Her dernekle **Veri İşleme Sözleşmesi (DPA)** onboarding sırasında elektronik onayla kabul edilir.
- Platform, panel kullanıcılarının hesap verileri için veri sorumlusudur.
- **Federasyon** = kendi sitesindeki kişisel veriler için veri sorumlusudur (dernekle aynı model). Federasyon Yöneticisi üye derneklerin kişisel verilerine erişmez (BR-FED-03). Bu nedenle dernek verisi için ortak sorumluluk doğmaz. Q11'de federasyona ek yetki verilirse bu bölüm ve DPA yeniden değerlendirilir.

### 14.2 Gereksinimler
| ID | Gereksinim |
|---|---|
| PRV-01 | Tüm veriler AB'de barındırılır; AB dışı alt işleyenler listelenir ve SCC ile güvence altına alınır |
| PRV-02 | Varsayılan olarak çerezsiz public site: analitik çerezsiz, fontlar self-host, harita OSM; zorunlu çerez yalnızca panel oturumu |
| PRV-03 | YouTube/Vimeo/Google Maps embed'leri kullanılırsa çerez onay bandı otomatik devreye girer; onaya kadar "İçeriği yüklemek için tıklayın" yer tutucusu |
| PRV-04 | Yasal metin şablonları (Gizlilik Politikası, Çerez Politikası, Mentions légales – LCEN) Fransız hukukuna göre, dernek bilgileriyle otomatik doldurulur, düzenlenebilir |
| PRV-05 | İletişim formunda açık rıza onay kutusu ve aydınlatma metni linki; rıza zaman damgası saklanır |
| PRV-06 | İlgili kişi talepleri (erişim, silme): Dernek Yöneticisi e-posta adresine göre mesaj/abone kayıtlarını bulup dışa aktarabilir veya silebilir |
| PRV-07 | Fotoğraf/kişi yüklemelerinde rıza teyidi onay kutuları (yönetim kurulu, albüm); çocuk fotoğrafları için uyarı metni |
| PRV-08 | Saklama süreleri: iletişim mesajları (varsayılan 24 ay), audit log 13 ay, silinen kiracı 30 gün + yedek 35 gün |
| PRV-09 | IP adresleri kısaltılarak/hash'lenerek saklanır |
| PRV-10 | Veri ihlali durumunda 72 saat içinde ilgili dernek yöneticilerine bildirim süreci (operasyonel prosedür) |
| PRV-11 | Platform düzeyinde Kayıt Tutma (Records of Processing – Art. 30) dokümanı |

---

## 15. Bildirimler ve E-posta Şablonları

| Kod | Tetikleyici | Alıcı | Kanal |
|---|---|---|---|
| N-01 | Davet gönderildi | Davetli | E-posta |
| N-02 | Davet kabul edildi | Davet eden | Panel + e-posta |
| N-03 | Sihirli giriş linki | Kullanıcı | E-posta |
| N-04 | Şifre sıfırlama | Kullanıcı | E-posta |
| N-05 | Hesap kilitlendi / şüpheli giriş | Kullanıcı | E-posta |
| N-06 | Yeni iletişim mesajı | Seçili alıcılar | E-posta + panel |
| N-07 | İçerik onaya gönderildi (Faz 2) | Yöneticiler | Panel + e-posta |
| N-08 | İçerik onaylandı/reddedildi (Faz 2) | Yazar | Panel + e-posta |
| N-09 | Zamanlanmış içerik yayınlandı | Oluşturan | Panel |
| N-10 | Depolama %80 / %95 / %100 | Dernek Yöneticileri | Panel + e-posta |
| N-11 | Domain doğrulandı / hata / SSL yakında bitiyor | Dernek Yöneticileri + Süper Admin | E-posta |
| N-12 | Kiracı askıya alındı / silinecek | Dernek Yöneticileri | E-posta |
| N-13 | Destek erişimi başlatıldı | Dernek Yöneticileri | E-posta |
| N-14 | Veri dışa aktarma hazır | Talep eden | E-posta |
| N-15 | 30 gündür içerik yok (teşvik) | Dernek Yöneticileri | E-posta (aylık max 1) |
| N-16 | Abonelik onayı / bülten (Faz 2) | Abone | E-posta |

- Tüm e-postalar kullanıcının arayüz dilinde; dernek kaynaklı e-postalar (N-06, N-16) dernek logosu ve renkleriyle markalı.
- Gönderen: `bildirim@dernekhub.org`, Reply-To: ilgili dernek e-postası. SPF, DKIM, DMARC yapılandırılmış.

---

## 16. Kotalar, Limitler ve Paketler

| Özellik | Ücretsiz (Başlangıç) | Standart | Pro |
|---|---|---|---|
| Panel kullanıcısı | 5 | 15 | Sınırsız |
| Depolama | 5 GB | 25 GB | 100 GB |
| Özel sayfa | 10 | 20 | 50 |
| Dil sayısı | 2 | 3 | 4 |
| Alt alan adı | ✓ | ✓ | ✓ |
| Özel domain | ✗ | ✓ | ✓ |
| Video yükleme (MP4) | ✗ | ✓ (200 MB/dosya) | ✓ |
| "DernekHub ile oluşturuldu" ibaresi | Zorunlu | Kaldırılabilir | Kaldırılabilir |
| Onay akışı, sürüm geçmişi | ✗ | ✓ | ✓ |
| Analitik | Temel | Tam | Tam |
| Otomatik çeviri | ✗ | 50 bin karakter/ay | 250 bin karakter/ay |
| Destek | Yardım merkezi | E-posta (48 saat) | Öncelikli (24 saat) |

> Q2 kararıyla platform ücretsizdir; paketler yalnızca kota ve limit içindir. Tüm dernekler tek federasyona bağlıdır (A6). Paket ataması Süper Admin tarafından yapılır.

Teknik limitler: tek dosya görsel 20 MB, belge 25 MB, video 200 MB; tek seferde 50 dosya; albüm başına 500 fotoğraf; içerik başına 100 blok.

---

## 17. Yol Haritası ve Fazlar

### 17.1 Faz 0 – Keşif & Tasarım (3–4 hafta)
- 5–8 dernekle görüşme, persona doğrulama
- Bilgi mimarisi, wireframe'ler, tasarım sistemi (tasarım token'ları), MVP şablon kataloğu (3–4 şablon) tasarım yönleri
- Teknik spike: multi-tenant CMS, domain çözümleme, görsel işleme
- Çıktı: tıklanabilir prototip, onaylı MVP backlog

### 17.2 Faz 1 – MVP (10–12 hafta)
**Kapsam:** E01 (CSV hariç toplu işlem opsiyonel), E02 (2FA süper admin zorunlu), E03 (özel CSS hariç; 3–4 şablonluk katalog ve şablon galerisi dahil), E23 (US-23.1–23.3 ve 23.5; US-23.4 içerik akışı MVP sonunda flag kapalı olarak), E04, E05, E06 (tekrarlayan etkinlik dahil), E07, E08, E09, E10 (manuel çeviri), E11, E12, E13 (yalnızca alt alan adı), E14, E15 (taslak/yayın/zamanlama/çöp kutusu/önizleme), E18, E21, E22 (temel).

**MVP "Definition of Done":**
- Kabul kriterleri karşılandı, birim + entegrasyon testleri, kiracı izolasyon testleri geçti
- WCAG AA otomatik denetim (axe) hatasız
- FR/TR/EN arayüz çevirileri tamam
- Yardım merkezi: her ana işlem için 1 kısa video/rehber

**Pilot:** 3 dernekle 2 haftalık pilot → geri bildirim → düzeltmeler.

### 17.3 Faz 1.5 – Yaygınlaştırma (4 hafta)
- CSV toplu onboarding, kalan derneklerin dalgalar halinde (her dalga 10 dernek) açılması
- Online eğitim oturumları (TR/FR), "dernek elçisi" programı

### 17.4 Faz 2 (8–10 hafta)
E13 özel domain, E15 onay akışı + sürüm geçmişi, E16 Merkezi Portal (federasyon sitesi üzerinden), federasyon içerik akışının pilot derneklerde flag ile açılması, şablon kataloğunun 10 şablona kadar genişletilmesi, E17 Analitik, E19 bülten, otomatik çeviri, ortak etkinlik, paketler ve kotalar.

### 17.5 Faz 3 (sonrası)
Online bağış (Stripe/HelloAsso), etkinlik kayıt formu ve bilet, üye yönetimi ve aidat, yıllık faaliyet raporu PDF üretici, PWA ve push bildirim, açık API ve webhooks.

### 17.6 Sürüm Planı Özeti
| Hafta | Kilometre taşı |
|---|---|
| H1–H4 | Keşif, prototip, teknik spike |
| H5–H8 | Altyapı, tenant, auth, tema, medya |
| H9–H12 | Haber, etkinlik, galeri, belgeler, sayfalar |
| H13–H14 | Arama, arşiv, çoklu dil, SEO, GDPR |
| H15–H16 | Stabilizasyon, pilot (3 dernek) |
| H17–H20 | Yaygınlaştırma (50 dernek) |
| H21–H30 | Faz 2 |

---

## 18. Riskler ve Önlemler

| # | Risk | Olasılık | Etki | Önlem |
|---|---|---|---|---|
| R1 | Dernekler içerik girmiyor, siteler boş kalıyor | Yüksek | Yüksek | Kurulum sihirbazı, hazır şablon metinler, mobil hızlı haber, teşvik e-postaları, dernek elçileri, eğitim |
| R2 | Kiracılar arası veri sızıntısı | Düşük | Çok yüksek | Uygulama filtresi + CI'da izolasyon testleri, RLS (Faz 1.5), pentest |
| R3 | Teknik olmayan kullanıcılar paneli karmaşık buluyor | Orta | Yüksek | Kullanılabilirlik testleri (pilot), sade arayüz, rol bazlı menü gizleme |
| R4 | Medya depolama maliyeti hızla artıyor | Orta | Orta | Otomatik sıkıştırma, orijinal saklamama, kotalar, video için YouTube |
| R5 | GDPR ihlali (izinsiz fotoğraf, çocuk görüntüsü) | Orta | Yüksek | Rıza onay kutuları, uyarı metinleri, DPA, şikâyet/kaldırma süreci |
| R6 | Her dernek "özel" talep ediyor, şablon dağılıyor | Yüksek | Orta | Net ürün ilkesi: konfigürasyon evet, özel kod hayır; talepleri backlog'da oylama |
| R7 | Yönetici değişiminde erişim kaybı | Orta | Orta | Yetki devri akışı, min. 2 yönetici önerisi, Süper Admin kurtarma süreci |
| R8 | Spam/kötüye kullanım (form, içerik) | Orta | Orta | Captcha, oran sınırı, içerik bildirme ve Süper Admin askıya alma |
| R9 | Küçük ekip – bakım yükü | Orta | Yüksek | Hazır CMS çatısı (Payload), yönetilen servisler, otomasyon |
| R10 | Finansman/iş modeli belirsizliği | Orta | Yüksek | Açık sorular bölümünde erken karar; federasyon sponsorluğu |
| R11 | Şablon sayısı arttıkça tasarım, test ve bakım yükü küçük ekibi aşar | Yüksek | Orta | MVP'de 3–4 şablon (BR-TPL-04); tüm şablonlar aynı içerik modeli ve token'ları kullanır; her şablon CI'da a11y, performans ve görsel regresyon kapısından geçer (BR-TPL-02) |
| R12 | Federasyon erişimi kiracı izolasyonunu delerek kişisel veri sızıntısına yol açar | Düşük | Çok yüksek | Salt okunur özet erişim (BR-FED-03), merkezi access yardımcısı, ADR-022, `federation.member_viewed` audit kaydı, izolasyon paketinde federasyon senaryoları |

---

## 19. Açık Sorular

| # | Soru | Sahibi | Karar tarihi |
|---|---|---|---|
| Q1 | Platformun marka adı ve ana domain ne olacak? | Platform sahibi | Faz 0 |
| Q2 | İş modeli: tamamen ücretsiz (sponsorlu), freemium, yoksa federasyon ödemeli mi? → **Karar (12.11.2026): Ücretsiz, sponsorlu.** Paketler yalnızca kota için; faturalama kapsam dışı (A3, §4.2). | Platform sahibi | ✅ Kapandı |
| Q3 | Dernekler hangi ülkelerde? (Yalnızca Fransa mı, Türkiye de var mı? → KVKK kapsamı, dil seti) → **Karar (12.11.2026): Yalnızca Fransa.** GDPR + CNIL + LCEN; KVKK kapsam dışı; varsayılan dil FR, saat dilimi Europe/Paris. | Platform sahibi | ✅ Kapandı |
| Q4 | Bir çatı kuruluş/federasyon var mı, Merkezi Portal'ın sahibi kim? → **Karar (29.11.2026): Tek federasyon var**, tüm dernekler ona bağlı, bağımsız dernek yok. Portalın sahibi federasyondur (A6, §7.4, E23). | Platform sahibi | ✅ Kapandı |
| Q5 | Derneklerin mevcut sitelerinden içerik taşıma (migration) gerekecek mi? Hangi platformlardan? → **Karar (12.11.2026): Hayır**, içerik sıfırdan girilir (§4.2). | BA | ✅ Kapandı |
| Q6 | Editörün varsayılan olarak yayın yetkisi olsun mu, yoksa onay akışı MVP'de mi olmalı? → **Karar: BR-AUTH-02** – kiracı bazında ayar, varsayılan açık; onay akışı Faz 2 (E15). | PO | ✅ Kapandı |
| Q7 | Varsayılan dil seti TR+FR yeterli mi; Arapça (RTL) ihtiyacı var mı? → **Karar (12.11.2026): MVP FR (varsayılan)/TR/EN; DE/NL Faz 2; RTL kapsam dışı** (US-10.1). | PO | ✅ Kapandı |
| Q8 | Online bağış ve etkinlik kaydı ne kadar acil? (Faz 3 yeterli mi?) | Paydaşlar | Faz 1 sonu |
| Q9 | Sosyal medya (Instagram/Facebook) içeriğinin otomatik çekilmesi istenecek mi? (API ve gizlilik kısıtları) | Paydaşlar | Faz 1 |
| Q10 | Destek kim tarafından verilecek ve hangi saatlerde? | Platform sahibi | Faz 1 |
| Q11 | Federasyon Yöneticisi üye derneklerde ne kadar yetkili olacak? Sadece görme ve raporlama mı (v1.2 varsayımı, BR-FED-03), yoksa içerik düzenleme veya dernek açma/askıya alma da mı? Federasyon Yöneticisi için 2FA zorunlu mu? | Platform sahibi | US-23.2 geliştirmesinden önce |
| Q12 | Federasyon, üye derneklerin seçebileceği şablonları veya renkleri kısıtlayabilecek mi? Federasyon logosu dernek sitelerinin footer'ında zorunlu mu? | Platform sahibi + federasyon | MVP şablon tasarımından önce |
| Q13 | `showFederationContent` dernek ayarının varsayılanı açık mı kapalı mı? (öneri: açık) Dernek bu ayarı kendisi kapatabilsin mi? | PO + federasyon | US-23.4'ten önce |
| Q14 | MVP'deki 3–4 şablonun adları ve tasarım yönleri neler olacak? (ör. Klasik, Modern, Topluluk, Kurumsal) | UI/UX + platform sahibi | Faz 0 sonu |

---

## 20. Sözlük

| Terim | Açıklama |
|---|---|
| Kiracı (Tenant) | Platformdaki her bir dernek (veya federasyon) ve ona ait veri alanı |
| Federasyon | Tüm derneklerin bağlı olduğu tek çatı kuruluş; platformda `type = federation` olan tek kiracı |
| Şablon (Template) | Katalogdan seçilen, sitenin düzenini ve görsel stilini belirleyen hazır tasarım; renkler ve fontlar token'larla kiracıya özgü olur |
| Feature flag | Bir özelliği kod değiştirmeden platform veya kiracı bazında açıp kapatan ayar |
| Multi-tenant | Tek bir uygulamanın birden çok kiracıya izole biçimde hizmet vermesi |
| Süper Admin | Platformun tamamını yöneten kullanıcı |
| Slug | URL'de kullanılan kısa, okunabilir ad (ör. `bahar-senligi-2026`) |
| Blok editör | İçeriğin metin, görsel, galeri gibi bloklardan oluşturulduğu düzenleyici |
| RLS | Row Level Security – veritabanında satır düzeyinde erişim kısıtlaması |
| ISR / revalidation | Statik sayfaların içerik değiştiğinde yeniden üretilmesi |
| OG (Open Graph) | Sosyal medyada link paylaşıldığında görünen başlık/görsel bilgisi |
| JSON-LD | Arama motorları için yapısal veri formatı |
| DPA | Veri İşleme Sözleşmesi (Data Processing Agreement) |
| RPO / RTO | Kabul edilebilir veri kaybı süresi / sistemin geri gelme süresi |
| RRULE | Tekrarlayan etkinlik kuralı standardı (iCalendar) |
| RNA | Répertoire National des Associations – Fransa dernek sicil numarası |

---

## 21. Ek A – Önerilen Teknoloji Yığını

> v1.2 notu: Bu ek yalnızca bilgi amaçlıdır. **Bağlayıcı teknoloji listesi `CLAUDE.md` §2 ve ADR'lerdir.** Aşağıdaki tablo o listeyle hizalanmıştır. Eski "alternatif" sütunu, seçilmemiş seçenekleri öneri gibi gösterdiği için kaldırıldı (gerekçeler SAD ve ADR'lerde).

| Katman | Seçim (kilitli) | Kaynak |
|---|---|---|
| Frontend (public) | Next.js (App Router), Tailwind CSS v4, CSS değişkenleriyle tema token'ları, şablon kataloğu | ADR-003, ADR-009 |
| CMS / Admin | Payload CMS 3 + `@payloadcms/plugin-multi-tenant` | ADR-004 |
| Veritabanı | PostgreSQL (Neon, AB bölgesi) | ADR-005, ADR-012 |
| Arama | PostgreSQL full-text (MVP) → Meilisearch (Faz 2) | ADR-011, ADR-021 |
| Medya depolama | Cloudflare R2 + `@payloadcms/storage-s3` + sharp | ADR-010 |
| Hosting | Vercel (fra1) + Neon (EU) + Cloudflare; Docker çıkış planı | ADR-012 |
| Özel domain + SSL | ADR-018'e göre | ADR-018 |
| E-posta | Postmark + React Email | ADR-014 |
| Analitik | Plausible (çerezsiz) | ADR-015 |
| Hata takibi | Sentry + pino → Better Stack | CLAUDE.md §2 |
| Kuyruk/arka plan işleri | Payload Jobs Queue + Vercel Cron | ADR-013 |
| Rate limit / önbellek | Upstash Redis | ADR-020 |
| Captcha | Cloudflare Turnstile | CLAUDE.md §2 |
| Çeviri (Faz 2) | DeepL API | ADR-021 |
| Kimlik doğrulama | Payload Auth (+ magic link, TOTP) | ADR-004 |

**Tahmini aylık işletme maliyeti (50 dernek):** ~40–150 € (hosting, DB, depolama, e-posta) – kullanım arttıkça ölçeklenir.

---

## 22. Ek B – İzlenebilirlik Matrisi (Problem → Epik)

| Problem | Çözen Epikler |
|---|---|
| P1 Site yok/güncel değil | E01, E03, E04, E12 |
| P2 Bakımsız siteler | Tek kod tabanı (Bölüm 7), E22, NFR 13.4 |
| P3 Arşiv yok | E05, E06, E07, E08, E09 |
| P4 Teknik olmayan, değişken gönüllüler | E01.3, E02.5, E05 (mobil), NFR 13.3 |
| P5 Ayrı maliyetler | Paylaşımlı altyapı, E13, E20 |
| P6 Ortak etkinlik görünürlüğü yok | E16, E23 (US-23.4, US-23.5) |
| P7 Federasyon, derneklerin site durumunu izleyemiyor; ortak duyuruları tek tek iletiyor | E23 |
| P8 Tüm sitelerin aynı görünmesi derneklerin kimliğini zayıflatır | E03 (US-03.4, US-03.7 şablon kataloğu) |

---

*Doküman sonu – v1.2 taslak. Açık sorular (Bölüm 19) netleştikçe güncellenecektir.*

