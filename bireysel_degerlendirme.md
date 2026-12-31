# Görev 4 – Bireysel Değerlendirme

Cevaplar, hedefin Kütüphane (K) ve kapalı bağlantının D – K olduğu kampüs rehberi senaryosuna göre verilmiştir.

## 1. Tabela tanıma için hangi makine öğrenmesi türü kullanılabilir?

**Denetimli öğrenme** kullanılabilir. Her tabela fotoğrafı K, L veya O gibi doğru etiketiyle modele verilir. Model bu örneklerden öğrenir ve yeni bir fotoğrafın hangi sınıfa ait olduğunu tahmin eder. Bu bir **çok sınıflı görüntü sınıflandırma** problemidir.

## 2. CNN ve aktarımlı öğrenme nasıl kullanılabilir?

**CNN**, görüntüdeki kenar, şekil, harf ve sembol gibi özellikleri katman katman öğrenir ve tabelanın sınıfını tahmin eder.

**Aktarımlı öğrenmede** ise büyük bir görüntü kümesiyle önceden eğitilmiş bir model (örneğin ResNet veya MobileNet) alınır. Son katmanı kampüs tabelalarının sınıflarına göre değiştirilir ve kampüs fotoğraflarıyla yeniden eğitilir. Kampüste az sayıda fotoğraf toplanabileceği için bu yöntem sıfırdan eğitmeye göre daha az veri ve zaman ister. Farklı ışık, açı ve uzaklıkta çekilmiş fotoğraflar kullanmak da başarıyı artırır.

## 3. ELIZA ile günümüzdeki büyük dil modelleri arasındaki temel fark nedir?

**ELIZA** (1966), anahtar kelimeleri bulup önceden yazılmış kalıplarla cevap veren kural tabanlı bir programdır. Veriden öğrenmez.

**Büyük dil modelleri** ise çok büyük metin verilerinden dil örüntülerini öğrenir ve bağlama göre yeni cevaplar üretir. Kampüs örneğinde ELIZA yalnızca yazılmış kalıplara uyan cümlelere cevap verebilirken, dil modeli aynı isteği farklı ifadelerle de anlayabilir. Buna karşılık dil modeli yanlış bilgi uydurabilir.

## 4. Hangi durumlarda kural tabanlı sistemler tercih edilebilir?

Kuralların açık ve sonucun kesin olması gereken durumlarda tercih edilir:

- D – K gibi kapalı bir bağlantıyı rotadan çıkarmak
- En kısa rotayı hesaplamak
- Hedef yazılmamışsa kullanıcıya soru sormak
- Haritada olmayan bir yer için rota vermemek
- Güven skoru %80'in altındaysa insan kontrolüne göndermek

Bu kararların nedeni kolayca açıklanabilir ve aynı girdi her zaman aynı sonucu verir.

## 5. Yanlış yönlendirme nasıl önlenebilir?

- Rotayı dil modeli yerine BFS hesaplamalı, dil modeli yalnızca sonucu anlatmalıdır.
- Önerilen her bağlantının haritada bulunduğu ve açık olduğu kontrol edilmelidir.
- Harita ve kapalı yol bilgileri güncel tutulmalıdır.
- Sistem bilmediği konuda "bu bilgi haritada yok" demelidir.
- Düşük güvenli tahminler insana gönderilmelidir. Örnek 2'deki gibi yüksek güvenli hatalar için de düzenli testler yapılmalıdır.
- Kullanıcılar yanlış yönlendirmeyi kolayca bildirebilmelidir.

## 6. Kişisel verileri korumak için hangi önlemler alınmalıdır?

- Yalnızca gerekli veri toplanmalıdır. Rota için ad veya öğrenci numarası gerekmez.
- Kullanıcıya hangi verinin neden toplandığı açıklanmalı, gerektiğinde açık rızası alınmalıdır (KVKK).
- Tabela fotoğraflarındaki yüz ve plakalar bulanıklaştırılmalıdır.
- Konum ve sohbet kayıtları şifrelenmeli, kısa süre saklanıp silinmelidir.
- Kayıtlara yalnızca yetkili kişiler erişebilmelidir.
- Dışarıdaki bir yapay zekâ servisine kişisel bilgi gönderilmemelidir.

## 7. Deneylerde karşılaşılan en önemli hata nedir?

En önemli hata **belirsiz hedef testinde** görüldü. Basit prompt, kullanıcı hedefini söylemeden dört farklı yer için rota verdi. Geliştirilmiş prompt rota vermedi, ancak nereye gideceğini bilmeyen kullanıcıya yine nereye gitmek istediğini sordu.

Üçüncü promptta hedef yerine amaç soruldu ve seçenekler sunuldu. Bu deney, promptta yalnızca "soru sor" demenin yetmediğini, **hangi sorunun sorulacağının** da belirtilmesi gerektiğini gösterdi.

## 8. Sistem hangi durumlarda insan kontrolüne ihtiyaç duyar?

- Tabela tahmininin güven skoru %80'in altındaysa (Örnek 4 ve Örnek 6)
- Model tahmini ile kullanıcının konumu veya harita birbiriyle çelişiyorsa
- İstenen yer haritada yoksa (kantin örneği)
- Bütün yollar kapalıysa veya hedefe ulaşılamıyorsa
- Kullanıcı sorulara rağmen hedefini netleştiremiyorsa
- Acil durum, sağlık sorunu veya erişilebilirlik ihtiyacı varsa
- Aynı konuda tekrar eden hata bildirimleri geliyorsa

Bu durumlarda kullanıcı Danışma'daki bir görevliye yönlendirilmelidir.
