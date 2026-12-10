# Erken Oturum Niyeti Tahmini ve Maliyet Duyarlı Müdahale Karar Çerçevesi

**E-ticaret için hafif ve entegre edilebilir bir yaklaşım**

Bu proje, bir e-ticaret oturumunun yalnızca **ilk k tıklamasına** bakarak satın alma olasılığını tahmin eder ve bu olasılığı maliyetlerle birleştirerek **hangi müşteriye müdahale (ör. indirim kuponu) edilmesinin kârlı olduğuna** karar verir. Karar eşiği sabit 0,5 değildir; indirim oranı, kâr marjı, ürün fiyatı ve müdahale maliyetinden türetilir.

---

## İçindekiler
- [Problem](#problem)
- [Veri](#veri)
- [Yöntem](#yöntem)
- [Karar kuralı](#karar-kuralı)
- [Sonuçlar](#sonuçlar)
- [Sınırlılıklar](#sınırlılıklar)
- [Nasıl çalıştırılır](#nasıl-çalıştırılır)
- [Depo yapısı](#depo-yapısı)

---

## Problem

E-ticaret oturumlarının yalnızca yaklaşık **%7'si** satın almayla biter. İndirim gibi bir müdahale herkese verilirse, zaten satın alacak olan müşteriye de gereksiz indirim verilmiş olur ve kâr kaybedilir.

Araştırma soruları:
1. Oturumun yalnızca ilk birkaç olayıyla satın alma niyeti tahmin edilebilir mi?
2. Bu tahmin maliyetlerle birleştirilerek kârlı bir müdahale kararına dönüştürülebilir mi?
3. Karar ne kadar erken verilmeli (k kaç olmalı)?

---

## Veri

- **Kaynak:** [eCommerce behavior data from multi category store](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store) (REES46), yalnızca `2019-Oct.csv` (5,3 GB)
- **Büyüklük:** 42.448.762 olay · 9.244.421 oturum
- **Olay türleri:** `view`, `cart`, `remove_from_cart`, `purchase`
- **Satın alma içeren oturum oranı:** %6,81 · ortanca oturum uzunluğu 2 olay

> ⚠ Veri dosyaları boyutları ve lisans koşulları nedeniyle bu depoda **yer almaz**. Kaggle'dan indirilmelidir.

> ⚠ Veride müdahale/kontrol grubu bulunmadığından **müdahalenin gerçek etkisi (uplift) ölçülmemiştir**; etki varsayılmış ve senaryolarla duyarlılık analizi yapılmıştır.

---

## Yöntem

```
Ham olaylar → oturumlara ayırma → ilk k olaydan özellik çıkarma
→ zamana göre bölme → olasılık modeli (p) → maliyet duyarlı karar kuralı → net fayda değerlendirmesi
```

- **Erken tahmin kurgusu:** k ∈ {1, 2, 3, 5, 10}. Her k için en az k olayı olan ve ilk k olayda henüz satın alma yapmamış oturumlar kullanılır.
- **15 özellik:** olay sayıları, ürün ve kategori çeşitliliği, fiyat özetleri, geçen süre, ilk/son olay türü, saat, haftanın günü. Sipariş tutarı sızıntıyı önlemek için modele verilmez.
- **Zamana göre bölme:** eğitim 1–21 Ekim · doğrulama 22–26 Ekim · test 27–31 Ekim. Tüm seçimler doğrulamada yapılmış, test kümesi yalnızca bir kez kullanılmıştır.
- **Modeller:** lojistik regresyon, LightGBM, rastgele orman (karşılaştırma).
- **Ölçütler:** PR-AUC, ROC-AUC, Brier skoru, beklenen kalibrasyon hatası (ECE), net fayda.
- **Ortak küme:** k'leri adil karşılaştırmak için en az 10 olaylı oturumlar üzerinde ayrıca değerlendirme.

---

## Karar kuralı

Simgeler: **p** satın alma olasılığı · **M̂** değer tahmini (β × görüntülenen ürünlerin ortalama fiyatı) · **μ** marj · **δ** indirim oranı · **c₀** müdahale başına sabit maliyet · **Δ / ρ** varsayılan mutlak / göreli müdahale etkisi

| Etki varsayımı | Müdahale et ⇔ |
|---|---|
| Mutlak (Δ) | Δ(μ − δ)M̂ − p·δ·M̂ − c₀ > 0 |
| Göreli (ρ) | p·M̂·[ρ(μ − δ) − δ] − c₀ > 0 |

- Yüksek p'li müşteri zaten satın alacağı için ona indirim vermek zarardır; kural bunu dikkate alır.
- Değerlendirmede modelin p'si yerine gerçekleşen satın alma (y) ve gerçek sipariş tutarı kullanılır.
- **108 senaryo:** Δ ∈ {0,5; 1; 2} puan · ρ ∈ {%5; %10; %20} · μ ∈ {1; 0,3; 0,2} · δ ∈ {%5; %10; %15} · c₀ ∈ {0; 0,5}
- **Merkez senaryo:** Δ = 1 puan · μ = 1 · δ = %10 · c₀ = 0,5

---

## Sonuçlar

### Sınıflandırma (test kümesi, tüm oturumlar)

| k | Taban oran | PR-AUC (LightGBM) | PR-AUC (LR) | ROC-AUC (LightGBM) | ROC-AUC (LR) |
|---|---|---|---|---|---|
| 1 | 0,064 | 0,091 | 0,079 | 0,592 | 0,570 |
| 2 | 0,076 | 0,317 | 0,287 | 0,710 | 0,690 |
| 3 | 0,069 | 0,256 | 0,231 | 0,702 | 0,689 |
| 5 | 0,065 | 0,239 | 0,221 | 0,711 | 0,701 |
| 10 | 0,063 | 0,212 | 0,197 | 0,713 | 0,702 |

- k ≥ 2 için PR-AUC taban oranın yaklaşık 3,4–4,2 katıdır.
- Modeller ek kalibrasyon gerektirmeden iyi kalibredir (testte ECE ≤ 0,007).

### Net fayda (test, merkez senaryo, 1000 oturum başına)

| k | Hiç | Herkese | Rastgele | p ≥ 0,5 | Kural (sabit p) | Maliyet duyarlı LR | **Maliyet duyarlı LightGBM** |
|---|---|---|---|---|---|---|---|
| 1 | 0 | 370,6 | 160,8 | −0,1 | 590,6 | 558,7 | **655,5** |
| 2 | 0 | −67,3 | −34,8 | −362,7 | 130,0 | 546,7 | **581,0** |
| 3 | 0 | 95,5 | 51,6 | −118,0 | 187,8 | 432,1 | **446,2** |
| 5 | 0 | 104,0 | 58,5 | −44,1 | 150,5 | 283,0 | **288,8** |
| 10 | 0 | 60,3 | 34,4 | −4,8 | 77,1 | 115,0 | **118,6** |

*Değerler "birim" cinsindendir; veri setinde para birimi belirtilmemiştir.*

**Ana bulgular**
- Maliyet duyarlı politika her k'de en kârlı uygulanabilir politikadır.
- Sabit 0,5 eşiği her k'de zarar eder, çünkü indirimi zaten satın alacak müşterilere verir.
- **Ablasyon:** Aynı kural model olmadan (sabit p) çalıştırıldığında, modelin katkısı en yüksek k = 2'de, 1000 oturumda +451 birimdir.
- **Erkenlik ödünleşimi:** k büyüdükçe tahmin iyileşir, ancak kararın etkileyebileceği alıcı sayısı hızla azalır.
- **Duyarlılık:** Mutlak etki senaryolarında maliyet duyarlı LightGBM, k = 2 için 54 senaryonun 51'inde en iyi politikadır. 540 senaryo–k birleşiminin yalnızca 5'inde ihmal edilebilir bir kayıp vardır (en fazla −0,11).

### Dengesizlik yöntemleri (doğrulama, k = 3)

| Yöntem | PR-AUC | ECE | Net fayda |
|---|---|---|---|
| LightGBM, ağırlıksız | 0,276 | 0,001 | 417 |
| Rastgele orman | 0,274 | 0,003 | 410 |
| LightGBM, sınıf ağırlıklı | 0,275 | 0,346 | 13 |
| LightGBM + SMOTE | 0,242 | 0,320 | 0 |
| Sınıf ağırlıklı, olasılık düzeltmeli | 0,275 | 0,002 | 417 |
| SMOTE, olasılık düzeltmeli | 0,242 | 0,019 | 379 |

Sınıf ağırlığı ve SMOTE sıralamayı iyileştirmemiş, olasılıkları yaklaşık 5 kat şişirerek karar kuralını bozmuştur. Dengesizlik, veriyi yeniden dengeleyerek değil, maliyetten türetilen eşikle ele alınmıştır.

### Özellik seçimi (k = 3)

Permütasyon önemine göre seçilen **6 özellik** (görüntüleme sayısı, son olay türü, en düşük fiyat, en yüksek fiyat, geçen süre, saat), 15 özelliğe çok yakın sonuç vermiştir:

| Test kümesi | PR-AUC | ROC-AUC | ECE | Net fayda |
|---|---|---|---|---|
| 6 özellik | 0,251 | 0,696 | 0,004 | 441,0 |
| 15 özellik | 0,253 | 0,699 | 0,004 | 445,1 |

### Grafikler

| | |
|---|---|
| ![Erkenlik ödünleşimi](grafikler/sekil1_erkenlik.png) | ![Net fayda](grafikler/sekil2_net_fayda_k.png) |
| ![Ablasyon](grafikler/sekil3_ablasyon.png) | ![Kalibrasyon](grafikler/sekil4_kalibrasyon.png) |
| ![Dengesizlik](grafikler/sekil5_dengesizlik.png) | ![Duyarlılık](grafikler/sekil6_duyarlilik.png) |

---

## Sınırlılıklar

- Müdahale etkisi **ölçülmemiş, varsayılmıştır**; sonuçlar gerçek uplift değildir. Gerçek etkinin ölçülmesi için A/B testi gerekir.
- Etkinin tüm oturumlarda aynı olduğu kabul edilmiştir.
- Veri tek bir mağazaya ve tek bir aya (Ekim 2019) aittir.
- Her oturumda tek bir karar noktası varsayılmıştır.
- Ayrıntılı hiperparametre araması yapılmamıştır.

**Gelecek çalışmalar:** A/B testi ile gerçek etkinin ölçülmesi, uplift modelleri, çoklu karar noktası, farklı ay ve mağazalarla doğrulama, dizi modelleri (GRU/LSTM).

---
