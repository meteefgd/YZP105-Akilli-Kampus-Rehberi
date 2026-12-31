# Görev 2 – Tabela Tanıma Modelinin Analizi

**Hedef sınıf:** Kütüphane (K)

## 1. Doğru ve yanlış tahminler

| Örnek | Gerçek sınıf | Tahmin | Güven skoru | Sonuç | Sistem kararı (eşik %80) |
|---|---|---|---|---|---|
| 1 | K | K | %93 | Doğru | Otomatik kabul |
| 2 | L | K | %84 | **Yanlış** | Otomatik kabul |
| 3 | O | O | %92 | Doğru | Otomatik kabul |
| 4 | K | L | %55 | **Yanlış** | İnsan kontrolü |
| 5 | L | L | %95 | Doğru | Otomatik kabul |
| 6 | O | K | %52 | **Yanlış** | İnsan kontrolü |

- Doğru tahminler: 1, 3, 5
- Yanlış tahminler: 2, 4, 6

## 2. Accuracy (doğruluk oranı)

    Accuracy = Doğru tahmin sayısı / Toplam örnek sayısı
             = 3 / 6
             = 0,50 = %50

## 3. K sınıfı için Precision

Modelin K dediği örnekler: 1, 2 ve 6.

- TP (gerçekten K olanlar): Örnek 1 → 1 adet
- FP (K olmadığı hâlde K denilenler): Örnek 2 ve Örnek 6 → 2 adet

      Precision(K) = TP / (TP + FP)
                   = 1 / (1 + 2)
                   = 0,333 = %33,3

**Yorum:** Model "Kütüphane" dediğinde üç tahminden yalnızca biri doğrudur. Bu oranla kullanıcı kolayca yanlış yere yönlendirilebilir.

## 4. İnsan kontrolüne gönderilecek örnekler

Güven skoru %80'in altında olanlar:

- **Örnek 4** (%55)
- **Örnek 6** (%52)

İkisi de gerçekten yanlış tahmindir, yani eşik bu iki hatayı yakalamıştır. Otomatik kabul edilen dört örneğin (1, 2, 3, 5) üçü doğrudur; bu grubun doğruluğu 3 / 4 = %75'tir.

## 5. Yüksek güvenle yapılan yanlış tahmin

**Örnek 2:** Gerçek sınıf L (Laboratuvar) iken model %84 güvenle K (Kütüphane) demiştir. Skor %80'in üzerinde olduğu için bu hata insan kontrolüne gitmeden kabul edilir.

## 6. Yüksek güven skoru neden her zaman doğru sonuç demek değildir?

Güven skoru, modelin kendi seçenekleri arasında bir sınıfa ne kadar ağırlık verdiğini gösterir. Tahminin gerçekten doğru olduğunu kanıtlamaz. Başlıca nedenler:

- Eğitim verisi az veya dengesiz olabilir.
- Tabelalar birbirine benzeyebilir.
- Işık, açı, bulanıklık veya kısmen kapanan tabela modeli yanıltabilir.
- Model, eğitimde görmediği bir görüntüyü de bildiği sınıflardan birine koymak zorunda kalabilir.
- Skorlar kalibre edilmemiş olabilir; %84 güven, gerçekte %84 doğruluk anlamına gelmeyebilir.

Bu yüzden yalnızca eşik değerine güvenilmemeli, model gerçek test verileriyle düzenli olarak ölçülmelidir.

> Not: Altı örnek çok küçük bir test kümesidir. Bu oranlar modelin genel başarısı hakkında kesin bir sonuç vermez.
