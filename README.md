# YZP105 – Akıllı Kampüs Rehberi

**Proje sahibi:** Mete Gündoğdu<br>
**Öğrenci grubu:** Çift (öğrenci numarasının son rakamı 6)<br>
**Hedef:** Kütüphane (K)<br>
**Kapalı bağlantı:** D – K

## Çalışmanın amacı

Bu çalışmada kampüs ziyaretçilerine yol gösteren, yön tabelalarını tanıyan ve soruları cevaplayan bir yapay zekâ asistanı incelenmiştir. Rota bulma, tabela tanıma sonuçlarını değerlendirme, prompt geliştirme ve sistemin güvenilirliğini test etme adımları ele alınmıştır.

## Kullanılan yapay zekâ araçları

| Araç | Kullanım amacı |
|---|---|
| Google Gemini (arayüzde görünen mod: Helium) | Görev 3'teki prompt deneyleri. Kaydedilen yanıtların tamamı bu araçtan alınmıştır. |
| Claude | Deneylerin yürütülmesi ve metinlerin hazırlanmasında yardımcı araç |

## Kısa sonuçlar

| Konu | Sonuç |
|---|---|
| Tüm bağlantılar açıkken en kısa rota | G → D → K (2 adım) |
| D – K kapalıyken en kısa rota | G → A → L → K (3 adım) |
| Accuracy | %50 |
| Precision (K sınıfı) | %33,3 |
| İnsan kontrolüne giden örnekler | Örnek 4 ve Örnek 6 |
| Belirsiz hedef testinde en başarılı prompt | Üçüncü prompt |

## Dosyalar

- [rota_ve_kurallar.md](rota_ve_kurallar.md) – Görev 1: rotalar, BFS–DFS karşılaştırması, karar kuralları
- [model_analizi.md](model_analizi.md) – Görev 2: model sonuçlarının hesaplanması ve yorumu
- [prompt_deneyleri.md](prompt_deneyleri.md) – Görev 3: promptlar, gerçek çıktılar, karşılaştırma
- [bireysel_degerlendirme.md](bireysel_degerlendirme.md) – Görev 4: değerlendirme soruları
