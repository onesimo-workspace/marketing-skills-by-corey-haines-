# AI Ajanları İçin Pazarlama Skill'leri

Pazarlama görevlerine odaklanmış AI ajan skill'leri koleksiyonu. Conversion optimizasyonu, copywriting, SEO, analitik ve growth engineering konularında AI kodlama ajanlarından yardım almak isteyen teknik pazarlamacılar ve kurucular için hazırlanmıştır. Claude Code, OpenAI Codex, Cursor, Windsurf ve [Agent Skills spec](https://agentskills.io)'i destekleyen tüm ajanlarla çalışır.

> **Atıf:** Bu skill kütüphanesinin orijinali [Corey Haines](https://corey.co?ref=marketingskills) tarafından
> geliştirilmiştir ve MIT lisanslıdır (bkz. `LICENSE`). Bu repo, o çalışmanın Türkçeleştirilmiş bir
> uyarlamasıdır; **Claude Code ile Yazılım Geliştirme** kursunun Bölüm 5'inde örnek kütüphane olarak
> kullanılıyor. MIT lisansı gereği isteyen alıp kullanabilir, değiştirebilir, dağıtabilir.

## Skill Nedir?

Skill'ler, AI ajanlarına belirli görevler için uzman bilgisi ve workflow'lar veren markdown dosyalarıdır. Bunları projenize eklediğinizde, ajanınız bir pazarlama görevi üzerinde çalıştığınızı tanır ve doğru framework'leri ve en iyi pratikleri uygular.

## Skill'ler Nasıl Birlikte Çalışır?

Skill'ler birbirlerine referans verir ve ortak bağlam üzerine inşa edilir. `product-marketing-context` skill'i temeldir — her diğer skill, herhangi bir şey yapmadan önce ürününüzü, hedef kitlenizi ve konumlandırmanızı anlamak için bu dosyayı kontrol eder.

```
                            ┌──────────────────────────────────────┐
                            │      product-marketing-context       │
                            │   (tüm skill'ler önce bunu okur)     │
                            └──────────────────┬───────────────────┘
                                               │
    ┌──────────────┬─────────────┬─────────────┼─────────────┬──────────────┬──────────────┐
    ▼              ▼             ▼             ▼             ▼              ▼              ▼
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────────┐ ┌──────────┐ ┌─────────────┐ ┌───────────┐
│  SEO &   │ │   CRO    │ │İçerik &  │ │ Reklam &   │ │ Growth & │ │  Satış &    │ │ Strateji  │
│ İçerik   │ │          │ │  Copy    │ │  Ölçüm     │ │Retention │ │    GTM      │ │           │
├──────────┤ ├──────────┤ ├──────────┤ ├────────────┤ ├──────────┤ ├─────────────┤ ├───────────┤
│seo-audit │ │page-cro  │ │copywritng│ │paid-ads    │ │referral  │ │revops       │ │mktg-ideas │
│ai-seo    │ │signup-cro│ │copy-edit │ │ad-creative │ │free-tool │ │sales-enable │ │mktg-psych │
│site-arch │ │onboard   │ │cold-email│ │ab-test     │ │churn-    │ │launch       │ │customer-  │
│programm  │ │form-cro  │ │email-seq │ │analytics   │ │ prevent  │ │pricing      │ │ research  │
│schema    │ │popup-cro │ │social    │ │            │ │community │ │comp-alts    │ │           │
│content   │ │paywall   │ │video     │ │            │ │lead-magnt│ │comp-profile │ │           │
│aso-audit │ │          │ │image     │ │            │ │co-mktg   │ │directory    │ │           │
└────┬─────┘ └────┬─────┘ └────┬─────┘ └─────┬──────┘ └────┬─────┘ └──────┬──────┘ └─────┬─────┘
     │            │            │              │             │              │              │
     └────────────┴─────┬──────┴──────────────┴─────────────┴──────────────┴──────────────┘
                        │
         Skill'ler birbirine referans verir:
           copywriting ↔ page-cro ↔ ab-test-setup
           revops ↔ sales-enablement ↔ cold-email
           seo-audit ↔ schema-markup ↔ ai-seo
           customer-research → copywriting, page-cro, competitor-alternatives
```

Her skill'in tam bağımlılık haritası için **Related Skills** bölümüne bakın.

## Mevcut Skill'ler

<!-- SKILLS:START -->
| Skill | Açıklama |
|-------|----------|
| [ab-test-setup](skills/ab-test-setup/) | A/B test veya deney planlamak, tasarlamak, uygulamak ya da bir growth deneme programı kurmak istediğinizde. |
| [ad-creative](skills/ad-creative/) | Reklam yaratıcısı üretmek, iterasyon yapmak veya ölçeklendirmek istediğinizde — başlık, açıklama, ana metin veya tam reklam varyasyonları. |
| [ai-seo](skills/ai-seo/) | İçeriği AI arama motorları için optimize etmek, LLM'ler tarafından alıntılanmak veya AI cevaplarında görünmek istediğinizde. |
| [analytics-tracking](skills/analytics-tracking/) | Analitik takibi ve ölçüm kurmak, geliştirmek veya denetlemek istediğinizde. |
| [aso-audit](skills/aso-audit/) | App Store veya Google Play listing'i denetlemek veya optimize etmek istediğinizde. ASO için. |
| [churn-prevention](skills/churn-prevention/) | Churn'ü azaltmak, iptal akışları kurmak, save offer'lar ayarlamak veya başarısız ödemeleri kurtarmak istediğinizde. |
| [co-marketing](skills/co-marketing/) | Co-marketing partnerleri bulmak, ortak kampanyalar planlamak veya partnerlik fırsatları beyin fırtınası yapmak istediğinizde. |
| [cold-email](skills/cold-email/) | Cevap alan B2B cold email'leri ve takip dizileri yazmak istediğinizde. |
| [community-marketing](skills/community-marketing/) | Ürün büyümesini ve marka sadakatini artırmak için online topluluklar inşa edip kullanmak istediğinizde. |
| [competitor-alternatives](skills/competitor-alternatives/) | SEO ve satış desteği için rakip karşılaştırması veya alternatif sayfaları oluşturmak istediğinizde. |
| [competitor-profiling](skills/competitor-profiling/) | Rakipleri URL'lerinden araştırmak, profillemek veya analiz etmek istediğinizde. |
| [content-strategy](skills/content-strategy/) | İçerik stratejisi planlamak, ne içerik üreteceğine karar vermek veya hangi konuları işleyeceğinizi belirlemek istediğinizde. |
| [copy-editing](skills/copy-editing/) | Mevcut pazarlama metnini düzenlemek, gözden geçirmek veya iyileştirmek istediğinizde. |
| [copywriting](skills/copywriting/) | Herhangi bir sayfa için pazarlama metni yazmak, yeniden yazmak veya iyileştirmek istediğinizde — homepage, landing page, ürün sayfası, vb. |
| [customer-research](skills/customer-research/) | Müşteri araştırması yapmak, analiz etmek veya sentezlemek istediğinizde. |
| [directory-submissions](skills/directory-submissions/) | Ürününüzü startup, SaaS, AI, agent, MCP, no-code veya inceleme dizinlerine kaydettirmek istediğinizde. |
| [email-sequence](skills/email-sequence/) | Email dizisi, drip kampanyası, otomatik email akışı veya lifecycle email oluşturmak veya optimize etmek istediğinizde. |
| [form-cro](skills/form-cro/) | Signup/kayıt **olmayan** formları optimize etmek istediğinizde — lead capture, iletişim formları vb. |
| [free-tool-strategy](skills/free-tool-strategy/) | Pazarlama amaçlı (lead generation, SEO değeri) ücretsiz araç planlamak, değerlendirmek veya inşa etmek istediğinizde. |
| [image](skills/image/) | Pazarlama için görsel oluşturmak, üretmek, düzenlemek veya optimize etmek istediğinizde — blog görseli, sosyal medya grafiği, ürün görseli vb. |
| [launch-strategy](skills/launch-strategy/) | Ürün lansmanı, özellik duyurusu veya release stratejisi planlamak istediğinizde. |
| [lead-magnets](skills/lead-magnets/) | Email yakalama veya lead generation için lead magnet oluşturmak, planlamak veya optimize etmek istediğinizde. |
| [marketing-ideas](skills/marketing-ideas/) | SaaS veya yazılım ürününüz için pazarlama fikirleri, ilham veya strateji ihtiyacınız olduğunda. |
| [marketing-psychology](skills/marketing-psychology/) | Pazarlamaya psikolojik prensipler, zihinsel modeller veya davranış bilimi uygulamak istediğinizde. |
| [onboarding-cro](skills/onboarding-cro/) | Signup sonrası onboarding, kullanıcı aktivasyonu, ilk kullanım deneyimi veya time-to-value'yu optimize etmek istediğinizde. |
| [page-cro](skills/page-cro/) | Herhangi bir pazarlama sayfasında dönüşümleri optimize etmek, iyileştirmek veya artırmak istediğinizde. |
| [paid-ads](skills/paid-ads/) | Google Ads, Meta (Facebook/Instagram), LinkedIn, Twitter/X gibi platformlarda ücretli reklam kampanyaları için yardım istediğinizde. |
| [paywall-upgrade-cro](skills/paywall-upgrade-cro/) | Uygulama içi paywall, upgrade ekranı, upsell modal veya özellik kapısı oluşturmak veya optimize etmek istediğinizde. |
| [popup-cro](skills/popup-cro/) | Popup, modal, overlay, slide-in veya banner oluşturmak veya optimize etmek istediğinizde. |
| [pricing-strategy](skills/pricing-strategy/) | Fiyatlandırma kararları, paketleme veya monetizasyon stratejisi için yardım istediğinizde. |
| [product-marketing-context](skills/product-marketing-context/) | Ürün pazarlama bağlam dokümanı oluşturmak veya güncellemek istediğinizde. **Diğer skill'leri kullanmadan önce bunu çalıştırın.** |
| [programmatic-seo](skills/programmatic-seo/) | Şablonlar ve veri kullanarak ölçekli SEO sayfaları oluşturmak istediğinizde. |
| [referral-program](skills/referral-program/) | Referans programı, affiliate programı veya word-of-mouth stratejisi oluşturmak, optimize etmek veya analiz etmek istediğinizde. |
| [revops](skills/revops/) | Revenue operations, lead lifecycle yönetimi veya pazarlama-satış geçiş süreçleri için yardım istediğinizde. |
| [sales-enablement](skills/sales-enablement/) | Satış materyali, pitch deck, one-pager, itiraz cevaplama dokümanı veya demo script'i oluşturmak istediğinizde. |
| [schema-markup](skills/schema-markup/) | Sitenize schema markup ve structured data eklemek, düzeltmek veya optimize etmek istediğinizde. |
| [seo-audit](skills/seo-audit/) | Sitenizdeki SEO problemlerini denetlemek, gözden geçirmek veya tespit etmek istediğinizde. |
| [signup-flow-cro](skills/signup-flow-cro/) | Signup, kayıt, hesap oluşturma veya trial aktivasyon akışlarını optimize etmek istediğinizde. |
| [site-architecture](skills/site-architecture/) | Web sitenizin sayfa hiyerarşisi, navigasyonu, URL yapısı veya iç linklemesi planlamak veya yeniden yapılandırmak istediğinizde. |
| [social-content](skills/social-content/) | LinkedIn, Twitter/X, Instagram için sosyal medya içeriği oluşturmak, programlamak veya optimize etmek istediğinizde. |
| [video](skills/video/) | AI araçları veya programatik framework'ler kullanarak video içeriği oluşturmak, üretmek istediğinizde. |
<!-- SKILLS:END -->

## Kişisel Kullanım Workflow'u

Bu repo, kişisel template olarak yapılandırılmıştır. Her yeni pazarlama projesi için:

```bash
# 1. Yeni proje klasörü oluştur ve template'i çek
cd ~/Developer
git clone https://github.com/aryuksektepe/marketing-template.git yeni-proje-adi
cd yeni-proje-adi

# 2. (Opsiyonel) Git geçmişini temizle, sıfırdan başla
rm -rf .git

# 3. Claude Code'u burada aç
# CLAUDE.md ve skill'ler otomatik yüklenir

# 4. İlk olarak product-marketing-context skill'ini çalıştır
# .agents/product-marketing-context.md dosyası oluşur — diğer tüm skill'ler bunu kullanır

# 5. Proje bitince klasörü silebilirsin
cd ~/Developer && rm -rf yeni-proje-adi
```

## Orijinal Repoyu Güncel Tutma

Orijinal repo (`upstream`) güncellenince:

```bash
cd ~/Developer/marketing-skill
git fetch upstream
git merge upstream/main
git push origin main
```

## Kurulum (Alternatif Yöntemler)

### Seçenek 1: Claude Code Plugin

```bash
/plugin marketplace add aryuksektepe/marketing-template
/plugin install marketing-skills
```

### Seçenek 2: Clone ve Kopyala

```bash
git clone https://github.com/aryuksektepe/marketing-template.git
cp -r marketing-template/skills/* .agents/skills/
```

### Seçenek 3: Git Submodule

```bash
git submodule add https://github.com/aryuksektepe/marketing-template.git .agents/marketing-template
```

## Kullanım

Kurulumdan sonra ajanınızdan pazarlama görevleri için yardım isteyin:

```
"Bu landing page'in dönüşümlerini optimize etmeme yardım et"
→ page-cro skill'i kullanılır

"SaaS'ım için homepage metni yaz"
→ copywriting skill'i kullanılır

"Signup için GA4 takibi kur"
→ analytics-tracking skill'i kullanılır

"5'li hoşgeldin email dizisi oluştur"
→ email-sequence skill'i kullanılır
```

Skill'leri doğrudan da çağırabilirsiniz:

```
/page-cro
/email-sequence
/seo-audit
```

## Skill Kategorileri

### Conversion Optimizasyonu (CRO)
- `page-cro` — Herhangi bir pazarlama sayfası
- `signup-flow-cro` — Kayıt akışları
- `onboarding-cro` — Signup sonrası aktivasyon
- `form-cro` — Lead capture formları
- `popup-cro` — Modal ve overlay'ler
- `paywall-upgrade-cro` — Uygulama içi upgrade noktaları

### İçerik & Copy
- `copywriting` — Pazarlama sayfa metni
- `copy-editing` — Mevcut metni düzenleme
- `cold-email` — B2B cold outreach
- `email-sequence` — Otomatik email akışları
- `social-content` — Sosyal medya içeriği
- `image` — AI görsel üretimi ve optimizasyonu

### SEO & Keşfedilebilirlik
- `seo-audit` — Teknik ve on-page SEO
- `ai-seo` — AI arama optimizasyonu (AEO, GEO, LLMO)
- `programmatic-seo` — Ölçekli sayfa üretimi
- `site-architecture` — Sayfa hiyerarşisi, navigasyon, URL yapısı
- `competitor-alternatives` — Karşılaştırma ve alternatif sayfalar
- `schema-markup` — Structured data

### Reklam & Dağıtım
- `paid-ads` — Google, Meta, LinkedIn reklam kampanyaları
- `ad-creative` — Toplu reklam yaratıcısı üretimi
- `social-content` — Sosyal medya programlama ve stratejisi

### Ölçüm & Test
- `analytics-tracking` — Event tracking kurulumu
- `ab-test-setup` — Deney tasarımı

### Retention
- `churn-prevention` — İptal akışları, save offer'lar, dunning, ödeme kurtarma

### Growth Engineering
- `co-marketing` — Partner tespiti ve ortak kampanyalar
- `free-tool-strategy` — Pazarlama araçları ve hesap makineleri
- `referral-program` — Referans ve affiliate programları

### Strateji & Monetizasyon
- `marketing-ideas` — 140 SaaS pazarlama fikri
- `marketing-psychology` — Zihinsel modeller ve psikoloji
- `launch-strategy` — Ürün lansmanları ve duyurular
- `pricing-strategy` — Fiyatlandırma, paketleme ve monetizasyon

### Satış & RevOps
- `revops` — Lead lifecycle, scoring, routing, pipeline yönetimi
- `sales-enablement` — Satış deck'leri, one-pager'lar, itiraz dokümanları, demo script'leri

### Mobil Uygulama Odaklı Skill'ler
Mobil uygulamalar için özellikle değerli olan skill'ler:
- `aso-audit` — App Store / Play Store listing optimizasyonu
- `paywall-upgrade-cro` — Premium dönüşümü
- `onboarding-cro` — İlk açılış akışı, aktivasyon
- `churn-prevention` — Kullanıcı tutma
- `referral-program` — Viral büyüme
- `paid-ads` + `ad-creative` — Meta/Google reklam

## Lisans

[MIT](LICENSE) — İstediğiniz gibi kullanın.

Orijinal repo: [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)
"# marketing-skills-by-corey-haines-" 
