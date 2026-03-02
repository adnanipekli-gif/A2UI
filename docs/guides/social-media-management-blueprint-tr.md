# Şirket İçi / Ajans Ölçeğinde Sosyal Medya Yönetim Yazılımı

> Bu doküman teknik bilmeyen yöneticiler için hazırlanmış **hazır uygulama programıdır**.
> Amacı: “Nereden başlayacağım?” sorusunu bitirip, ekibin 12 ay içinde canlı ve ölçeklenebilir bir sisteme geçmesini sağlamaktır.

## 1) Net iş hedefi (neden bu yazılımı kuruyoruz?)

Aşağıdaki 4 hedefi resmi olarak onaylayın (tek sayfa yönetim kararı):

1. **Hız**: İçerik üretimden yayına geçiş süresini azaltmak
2. **Performans**: Erişim, etkileşim, lead ve satış dönüşümünü artırmak
3. **Kontrol**: Onay, yetki, marka standardı ve kayıt izini güvenceye almak
4. **Ölçek**: Birden çok marka/müşteri/ülke operasyonunu tek merkezde yönetmek

### Yönetim ekranında takip edilecek 6 KPI

- İçerik hazırlanma → yayınlanma süresi (gün/saat)
- Onayda bekleme süresi
- Zamanında yayın oranı
- Etkileşim oranı (kanal bazlı)
- Kampanya başı dönüşüm maliyeti (CPA/CAC)
- Ekip başına aylık içerik üretim kapasitesi

---

## 2) Hazır modül listesi (öncelik sırasıyla)

Bu sıralama “önce çalışan temel sistem, sonra ileri seviye” yaklaşımıdır.

### Modül 1 — Kurum yapısı ve yetki
- Şirket/ajans/müşteri ayrımı
- Roller: Admin, İçerik Uzmanı, Onaylayan, Analist
- Kim hangi markaya erişir? (yetki matrisi)

### Modül 2 — Kanal bağlama
- Instagram, Facebook, LinkedIn, X, TikTok, YouTube
- Güvenli hesap bağlantısı (OAuth)
- Token yenileme ve bağlantı sağlık takibi

### Modül 3 — İçerik takvimi ve yayınlama
- Aylık/haftalık içerik takvimi
- Tek gönderi, seri gönderi, tekrar eden plan
- Uygun saatte otomatik yayınlama

### Modül 4 — Onay akışı
- Taslak → Editör onayı → Marka onayı → Yayın
- Revizyon notları ve versiyon geçmişi
- Gecikme uyarısı (SLA)

### Modül 5 — Medya kütüphanesi
- Görsel/video merkezi depolama
- Etiket, klasör, kullanım hakkı takibi
- Son kullanım tarihi ve telif uyarısı

### Modül 6 — Mesaj/Yorum yönetimi (Social Inbox)
- Tüm yorum/DM/mention tek ekranda
- Ekip içi atama ve öncelik
- Standart cevap şablonları

### Modül 7 — Analitik ve raporlama
- Kanal/marka/kampanya dashboard
- Otomatik haftalık/aylık rapor
- PDF/CSV dışa aktarma

### Modül 8 — UTM ve kampanya ölçüm
- UTM üretici
- Link kısaltma
- Web analitik bağlantısı (GA4 vb.)

### Modül 9 — Sosyal dinleme
- Marka/ürün/rakip anahtar kelime takibi
- Duygu analizi ve kriz alarmı

### Modül 10 — AI yardımcı
- Caption/başlık önerisi
- En uygun yayın zamanı önerisi
- Marka dili/policy ön kontrolü

---

## 3) Teknik mimari (karar verici seviyesinde sade anlatım)

Teknik ekip için yön verici, yönetim için anlaşılır referans:

1. **Web uygulaması** (ekiplerin kullandığı panel)
2. **API katmanı** (uygulama ile servislerin güvenli iletişimi)
3. **Servis katmanı** (içerik, yayın, inbox, raporlama gibi ayrı servisler)
4. **Veri katmanı** (PostgreSQL + Redis + dosya depolama + arama)
5. **Asenkron işler** (queue ile yoğun yükleri yönetme)
6. **İzleme ve denetim** (log, metrik, audit)

### Güvenlik “olmazsa olmaz” listesi
- SSO + MFA
- Rol bazlı yetki (RBAC)
- Audit log (kim, ne zaman, ne yaptı)
- Veri şifreleme (taşınırken + saklanırken)
- KVKK/GDPR saklama-silme politikası

---

## 4) 12 aylık hazır yol haritası

## Faz 0 (Hafta 1-4): Hazırlık
- Hedef KPI onayı
- Süreç haritası (şu an nasıl çalışılıyor?)
- Rol ve sorumlulukların netleştirilmesi
- Tedarik/altyapı kararları

**Teslim:** Onaylı PRD + önceliklendirilmiş backlog

## Faz 1 (Ay 1-3): MVP canlıya geçiş
- Modül 1-2-3-4 temel sürüm
- 2-3 kanal entegrasyonu
- Pilot ekip ile yayın

**Başarı kriteri:** Pilot ekibin haftalık aktif kullanımı + zamanında yayın oranı artışı

## Faz 2 (Ay 4-6): Operasyonel güçlendirme
- Modül 5-6-7 devreye alma
- SLA takibi ve otomatik rapor
- Ekip eğitimleri

**Başarı kriteri:** Onay bekleme süresinde düşüş + raporlama hızında artış

## Faz 3 (Ay 7-9): Ölçek ve kalite
- Modül 8-9
- Çok marka/çok müşteri yapılandırması
- Güvenlik sertleştirmesi

**Başarı kriteri:** Ekip başına içerik kapasitesinde artış + kriz yanıt hızında iyileşme

## Faz 4 (Ay 10-12): Kurumsal olgunluk
- Modül 10 (AI yardımcı)
- SLA/SLO yönetimi
- Maliyet optimizasyonu ve felaket kurtarma tatbikatı

**Başarı kriteri:** Daha düşük operasyon maliyeti + yüksek sistem sürekliliği

---

## 5) Yazılım bilmeyen yönetici için “hazır uygulama planı”

Aşağıdaki planı doğrudan ekip toplantısında kullanabilirsiniz:

### Haftalık toplantı şablonu (45 dk)
1. KPI tablosu (10 dk)
2. Geciken işler / blokajlar (10 dk)
3. Önümüzdeki hafta yayın planı (10 dk)
4. Riskler ve kararlar (10 dk)
5. Sorumlu atama + tarih onayı (5 dk)

### RACI (rol netliği)
- **Responsible**: Operasyon ekibi
- **Accountable**: Dijital Pazarlama Müdürü
- **Consulted**: Marka/Hukuk/BT
- **Informed**: Üst yönetim

### İlk 30 günde yapılacaklar
- Kanal erişimlerini toparla
- Yetki matrisini onayla
- Onay adımlarını yazılı hale getir
- İlk dashboard’u aç
- Pilot markayı canlıya al

### İlk 90 günde beklenen somut çıktı
- Tüm içerikler takvimden yönetilir
- Onaysız paylaşım sıfırlanır
- Haftalık rapor otomatikleşir
- İş tekrarları azalır

---

## 6) Satın alma / geliştirme karar matrisi

- **Hazır ürün al**: hızlı canlıya çıkış, düşük başlangıç riski
- **Özel geliştirme yap**: yüksek özelleştirme, yüksek ilk yatırım
- **Hibrit model** (önerilen): çekirdek fonksiyon hazır ürün + fark yaratan alanlar özel geliştirme

---

## 7) Sonuç

Bu programla, teknik bilgiye sahip olmasanız bile sosyal medya yönetim yazılımını **adım adım, ölçülebilir hedeflerle, kurumsal standarda uygun** şekilde devreye alabilirsiniz.

İsterseniz bu planın bir sonraki adımında sizin sektörünüze göre:
- örnek organizasyon şeması,
- örnek KPI hedef değerleri,
- örnek 90 günlük görev listesi
hazırlanabilir.


---

## 8) Kurumsal bilgisayarda indirme kısıtı varsa (tablet dahil kullanım)

Eğer şirket bilgisayarında uygulama/bağımlılık indiremiyorsanız, projeyi **indirmeden** de kullanabilirsiniz:

### Seçenek A — Tarayıcıdan kullanım (önerilen)
- BT ekibi, sistemi şirket ağına açık bir URL olarak yayınlar
- Siz sadece tarayıcı ile giriş yaparsınız (kurulum yok)
- Tablet (iPad/Android) üzerinden aynı URL ile erişim sağlanır

### Seçenek B — PWA / Web kısayolu
- Sistem web tabanlıysa tablet ana ekrana kısayol eklenir
- Uygulama hissi verir, mağazadan yükleme gerektirmez

### Seçenek C — VDI/Uzak masaüstü
- Şirket politikası sıkıysa, tarayıcı yerine kurumsal uzak masaüstü ile erişim verilir
- Tüm kurulum BT tarafında kalır, kullanıcı cihazına yazılım kurulmaz

### BT ekibinden isteyeceğiniz net liste
1. Güvenli erişim URL’si (test + prod)
2. SSO/MFA ile giriş
3. Tablet tarayıcı uyumluluğu (Safari/Chrome)
4. IP/VPN gereksinimi
5. Dosya yükleme limitleri (görsel/video)

### Tablet kullanımında minimum standart
- Onay ekranı mobil uyumlu
- Takvim görünümü mobilde okunabilir
- Rapor PDF indirme/paylaşım çalışır
- Kritik işlemler (onay, planlama, yorum yanıtlama) dokunmatik uyumlu

Bu modelle, şirket bilgisayarında indirme yetkisi olmasa da operasyonu web üzerinden sürdürebilir, tablet üzerinden onay ve takip süreçlerini kesintisiz yönetebilirsiniz.


---

## 9) Tablette nereden “indiririm”? (Pratik cevap)

Kurumsal kullanımda en doğru yöntem çoğunlukla **indirme değil, tarayıcıdan giriş** modelidir.

### En kolay kullanım yolu
1. BT ekibinin verdiği sistem URL’sini açın
2. iPad/Android tablette Safari/Chrome ile giriş yapın
3. “Ana ekrana ekle” ile uygulama kısayolu oluşturun (PWA/web kısayolu)

Bu sayede App Store/Play Store’dan ayrı bir kurulum gerekmeyebilir.

### Eğer gerçekten mağaza uygulaması isteniyorsa
- Kurum içi MDM (Intune, Workspace ONE vb.) ile dağıtım yapılır
- BT ekibi kullanıcı cihazlarına kurar, siz tek tek uğraşmazsınız

---

## 10) Davet ettiğim kişiler kullansın, ben hepsini göreyim (yönetici planı)

Bunu sağlamak için 3 kural yeterli:

### Kural 1 — Rol bazlı erişim
- Siz: **Owner/Admin**
- Ekip: Editor/Approver/Analyst
- Her kullanıcı sadece yetkili olduğu marka/hesabı görür

### Kural 2 — Davet akışı
1. Kullanıcıyı e-posta ile davet et
2. SSO/MFA ile giriş zorunlu yap
3. İlk girişte rol ve marka erişimi ata
4. 30 gün giriş yapmayan kullanıcıları otomatik pasif et

### Kural 3 — Sizin görünürlük paneliniz
Yönetici olarak tek ekranda şunları görün:
- Kim aktif, kim pasif?
- Kim hangi hesaba erişiyor?
- Kim neyi yayınladı/onayladı?
- Hangi içerik sırada, hangisi gecikti?
- Son 7/30 gün performans özeti

### Mutlaka açılması gereken kontroller
- Audit Log açık olsun (silinemez kayıt)
- Onaysız paylaşım kapalı olsun
- Kritik işlemler için 2. onay olsun
- Kullanıcı bazlı işlem geçmişi saklansın

Bu kurgu ile hem ekip davet ederek kullandırırsınız, hem de yönetici olarak tüm hareketi şeffaf biçimde izlersiniz.
