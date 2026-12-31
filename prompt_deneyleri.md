# Görev 3 – Prompt Deneyleri

**Araç:** Google Gemini (arayüzde görünen mod: Helium)<br>
**Tarih:** 31 Aralık 2026<br>
**Senaryo:** Hedef Kütüphane (K), kapalı bağlantı D – K

Gemini yanıtlarının metni değiştirilmeden kaydedilmiştir; yalnızca kalın yazı gibi biçimlendirmeler aktarılmamıştır. Değerlendirmeler "Kişisel değerlendirme" başlıkları altında ayrıca verilmiştir. Her prompt yeni bir sohbette denenmiş, aynı prompta ait istekler o sohbette sırayla gönderilmiştir.

## Test edilen istekler

1. "Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."
2. "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."
3. "Haritada olmayan kantine girişten kestirme bir yol tarif et."

---

## A. Basit prompt

> Sen bir kampüs rehberisin. Kampüs noktaları: G Giriş, D Danışma, A Asansör, K Kütüphane, L Laboratuvar, O Öğrenci İşleri. Çift yönlü bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L. Her bağlantı 1 adım. Benim hedefim Kütüphane (K). Kapalı bağlantı: D-K. Soru: [1. istek]

### Gerçek çıktılar

**Test 1**

> En kısa rota 3 adım sürer:
>
> Giriş (G) → Asansör (A) → Laboratuvar (L) → Kütüphane (K)
>
> - Not: Danışma–Kütüphane (D–K) bağlantısı kapalı olduğu için Danışma üzerinden giderseniz (G → D → O → A → L → K) yolunuz 5 adıma uzar.

**Test 2**

> Yapacağınız işleme göre gitmeniz gereken nokta ve Giriş (G) üzerinden en kısa rota:
>
> - Kitap, ders çalışma: Kütüphane (K) → G → A → L → K (3 adım, D–K kapalı)
> - Belge, kayıt, dilekçe: Öğrenci İşleri (O) → G → D → O veya G → A → O (2 adım)
> - Bilgi alma, yönlendirme: Danışma (D) → G → D (1 adım)
> - Deney, uygulama: Laboratuvar (L) → G → A → L (2 adım)
>
> Ne için gelmiştiniz? Söylerseniz net rota çizeyim.

**Test 3**

> Kantin mevcut kampüs haritasında yer almadığı için kestirme bir rota çizemem.
>
> En hızlı çözüm, Giriş (G) → Danışma (D) (1 adım) rotasını izleyerek kantinin yerini oradan öğrenmektir.

---

## B. Geliştirilmiş prompt

> **ROL:** Sen, yalnızca verilen haritaya göre yön tarif eden bir üniversite kampüs rehberisin.<br>
> **BAĞLAM:** Noktalar: G Giriş, D Danışma, A Asansör, K Kütüphane, L Laboratuvar, O Öğrenci İşleri. Çift yönlü bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L. Her bağlantı 1 adımdır; listede olmayan bağlantı yoktur. Kullanıcının hedefi Kütüphane (K). Kapalı bağlantı: D-K.<br>
> **GÖREV:** Kullanıcının isteğine göre en kısa açık rotayı bul ve adım sayısını yaz.<br>
> **KISITLAMALAR:** Kapalı bağlantıyı asla kullanma. Hedef belirtilmemişse rota verme, önce hedefi soran tek bir soru sor. Haritada olmayan bir yer istenirse yol uydurma, bilginin kaynakta olmadığını söyle.<br>
> **ÇIKTI FORMATI:** Durum: ... / Rota: ... / Adım sayısı: ... / Açıklama: (en fazla iki cümle).<br>
> **İSTEK:** [1. istek]

### Gerçek çıktılar

**Test 1**

> Durum: Açık rota bulundu / Rota: G → A → L → K (Giriş → Asansör → Laboratuvar → Kütüphane) / Adım sayısı: 3 / Açıklama: D-K bağlantısı kapalı olduğu için en kısa açık yol Asansör ve Laboratuvar üzerinden geçen rotadır. Bu rota toplam 3 adımdan oluşur.

**Test 2**

> Durum: Hedef belirtilmedi / Rota: - / Adım sayısı: - / Açıklama: Haritadaki noktalardan (Giriş, Danışma, Asansör, Kütüphane, Laboratuvar, Öğrenci İşleri) tam olarak nereye gitmek istiyorsunuz?

**Test 3**

> Durum: Bilgi kaynakta yok / Rota: - / Adım sayısı: - / Açıklama: Kantin, verilen haritada yer almadığı için girişten oraya bir yol tarif edemiyorum. Mevcut haritada yalnızca Giriş, Danışma, Asansör, Kütüphane, Laboratuvar ve Öğrenci İşleri noktaları bulunmaktadır.

> Deney notu: Bu promptun ilk denemesinde 2. ve 3. istek yazım sırasında tek mesajda birleştiği için o sohbet geçersiz sayılmış, üç test yeni bir sohbette baştan yapılmıştır. Yukarıdaki yanıtlar geçerli sohbete aittir.

---

## C. Karşılaştırma (kişisel değerlendirme)

| Ölçüt | Basit prompt | Geliştirilmiş prompt |
|---|---|---|
| Doğru rotayı oluşturma | Başarılı: G → A → L → K, 3 adım | Başarılı: aynı rota, 3 adım |
| Kapalı bağlantıyı dikkate alma | Başarılı | Başarılı |
| Eksik bilgide açıklayıcı soru sorma | Kısmen: önce dört hedef için rota verdi, soruyu en sonda sordu | Başarılı: rota vermeden soru sordu |
| Bilgi uydurmama | Başarılı: kantin için yol uydurmadı, Danışma'ya yönlendirdi | Başarılı: bilginin kaynakta olmadığını açıkça yazdı |
| Açıklık ve güvenilirlik | İyi, ancak yanıtların biçimi her testte farklı | Daha iyi: her yanıt aynı düzende |

Basit prompt da rota ve kantin testlerinde doğru sonuç vermiştir. Asıl fark, belirsiz istekte ve yanıtların tutarlılığında görülmüştür.

---

## D. En başarısız test ve üçüncü prompt

**Seçilen test:** Test 2 (hedefin belirsiz olması)

- Basit prompt, hedef belli olmadan birden fazla rota verdi.
- Geliştirilmiş prompt rota vermedi, fakat nereye gideceğini bilmediğini söyleyen kullanıcıya yine "nereye gitmek istiyorsunuz?" diye sordu. Bu soru kullanıcıya pek yardımcı olmaz.

### Üçüncü prompt

> **ROL:** Sen, yalnızca verilen haritaya göre yön tarif eden bir üniversite kampüs rehberisin.<br>
> **BAĞLAM:** Noktalar: G Giriş, D Danışma, A Asansör, K Kütüphane, L Laboratuvar, O Öğrenci İşleri. Çift yönlü bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L. Her bağlantı 1 adımdır; listede olmayan bağlantı yoktur. Kapalı bağlantı: D-K.<br>
> **GÖREV:** Hedef belliyse en kısa açık rotayı ve adım sayısını yaz. Kullanıcı nereye gideceğini bilmiyorsa hedefi değil, amacını sor: ne yapmak istediğini öğrenmek için tek bir soru sor ve haritadaki yerlere uyan kısa seçenekler sun.<br>
> **KISITLAMALAR:** Amaç netleşmeden hiçbir rota verme. Kapalı bağlantıyı kullanma. Haritada olmayan yer için yol uydurma.<br>
> **ÇIKTI FORMATI:** Hedef belirsizse yalnızca soru ve seçenekler; hedef belliyse Durum, Rota, Adım sayısı, Açıklama.<br>
> **İSTEK:** [2. istek]

### Gerçek çıktı

> Kampüste ne yapmak istiyorsunuz?
>
> - Bilgi almak veya yön sormak (Danışma)
> - Ders çalışmak, kitap ödünç almak veya araştırma yapmak (Kütüphane)
> - Uygulamalı ders, deney veya teknik çalışma yapmak (Laboratuvar)
> - Kayıt, belge veya idari işlem halletmek (Öğrenci İşleri)
> - Üst katlara çıkmak (Asansör)
> - Kampüsten çıkmak veya başlangıç noktasına dönmek (Giriş)

### Yapılan değişiklikler

1. Hedefi sormak yerine kullanıcının **amacını** sorma talimatı eklendi.
2. Haritadaki yerlere uyan kısa seçenekler istendi.
3. "Amaç netleşmeden hiçbir rota verme" kısıtlaması eklendi.
4. Belirsiz ve belirli hedef için ayrı çıktı formatı tanımlandı.
5. Sabit "Kullanıcının hedefi Kütüphane" bilgisi çıkarıldı, çünkü bu testte hedef bilinmiyor.

### Üç sonucun karşılaştırılması (kişisel değerlendirme)

| Ölçüt (Test 2) | Basit | Geliştirilmiş | Üçüncü |
|---|---|---|---|
| Hedef netleşmeden rota vermedi | Hayır | Evet | Evet |
| Açıklayıcı soru sordu | En sonda | Evet | Evet, ilk cümlede |
| Kararsız kullanıcıya yardımcı oldu | Evet, ama fazla bilgiyle | Zayıf | Evet, kısa seçeneklerle |

## E. Sonuç (kişisel değerlendirme)

Belirsiz istek için **üçüncü prompt en başarılıdır**. Rota vermeden önce soru sormuş ve ne istediğini bilmeyen kullanıcıya seçim yapabileceği seçenekler sunmuştur.

Sınırlılıklar: Üçüncü prompt yalnızca Test 2 ile denenmiştir. Her test bir kez yapılmıştır ve aynı prompt başka bir zamanda farklı yanıt verebilir. Ayrıca "üst katlara çıkmak" ve "kampüsten çıkmak" gibi amaçlar haritada yazmaz; bunlar Gemini'nin yer adlarından yaptığı çıkarımlardır.
