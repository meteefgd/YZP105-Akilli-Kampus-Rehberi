# Görev 1 – Rota ve Karar Kuralları

**Senaryo:** Çift grup. Başlangıç Giriş (G), hedef Kütüphane (K), kapalı bağlantı D – K.

## Kampüs haritası

Noktalar: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri)

| Nokta | Bağlı olduğu noktalar |
|---|---|
| G | D, A |
| D | G, K, O |
| A | G, L, O |
| K | D, L |
| L | A, K |
| O | D, A |

Bağlantılar çift yönlüdür ve her biri 1 adımdır.

## 1. Tüm bağlantılar açıkken en kısa rota

**G → D → K = 2 adım**

G ile K arasında doğrudan bağlantı olmadığı için 1 adımlık rota yoktur. Bu nedenle 2 adım en kısa sonuçtur.

## 2. D – K kapalıyken en kısa rota

**G → A → L → K = 3 adım**

D – K kapanınca K noktasına yalnızca L üzerinden ulaşılabilir. L noktasına da A üzerinden gidilir.

## 3. Adım sayılarının karşılaştırılması

| Durum | Rota | Hesap | Adım |
|---|---|---|---|
| Tüm bağlantılar açık | G → D → K | 1 + 1 | 2 |
| D – K kapalı | G → A → L → K | 1 + 1 + 1 | 3 |

Kapalı bağlantı yolu 1 adım uzatmaktadır.

## 4. BFS ve DFS karşılaştırması

| Ölçüt | BFS (genişlik öncelikli) | DFS (derinlik öncelikli) |
|---|---|---|
| Arama şekli | Başlangıca yakın noktaları katman katman gezer | Bir yolu sonuna kadar izler, sonra geri döner |
| Veri yapısı | Kuyruk | Yığın veya özyineleme |
| En kısa yol | Adım maliyetleri eşitse garanti eder | Garanti etmez |
| Bellek | Genellikle daha fazla | Genellikle daha az |

**D – K kapalıyken BFS:**

1. katman: D, A
2. katman: O, L
3. katman: K bulunur → G → A → L → K (3 adım)

**D – K kapalıyken DFS (önce D seçilirse):** G → D → O → A → L → K (5 adım). Bu geçerli bir yoldur ama en kısa yol değildir.

**Sonuç:** Bu problem için **BFS** daha uygundur. Bütün bağlantıların maliyeti 1 olduğundan BFS'nin hedefe ilk ulaştığı yol en kısa yoldur. Harita küçük olduğu için BFS'nin fazla bellek kullanması da sorun oluşturmaz.

## 5. IF–THEN karar kuralları

**Kural 1 – Bağlantının kapalı olması**

    IF rotadaki bir bağlantı kapalıysa
    THEN o bağlantıyı haritadan çıkar, BFS ile yeni en kısa rotayı hesapla
         ve kullanıcıya değişikliği bildir.

**Kural 2 – Hedefin belirtilmemesi**

    IF kullanıcı hedefini belirtmediyse
    THEN rota oluşturma, kullanıcıya ne yapmak istediğini veya
         nereye gitmek istediğini sor.

## 6. Kuralların senaryoda çalışması

- **Kural 1:** Kullanıcı girişten kütüphaneye gitmek ister. İlk rota G → D → K olur. D – K kapalı olduğu için kural çalışır, bağlantı çıkarılır ve yeni rota G → A → L → K (3 adım) olarak verilir.
- **Kural 2:** Kullanıcı yalnızca "Bana yol göster" der. Hedef bilinmediği için rota verilmez, soru sorulur. Kullanıcı "Kitap alacağım" derse hedef K olarak belirlenir. Ardından Kural 1 devreye girer ve G → A → L → K rotası önerilir.
