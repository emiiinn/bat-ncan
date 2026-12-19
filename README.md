# Karayolu Mühendisliği Ödevi: Aşama 1 (R₁ = 50 m) ve Aşama 2

Selam Batın, ödevin çizimleri ve hesap raporu burada. Hepsini indirmek için yeşil **Code** düğmesine, sonra **Download ZIP**'e bas. ZIP'i açmadan içindeki dosyaları kullanma, önce klasöre çıkar.

> **Son teslim: 21 Aralık 2026, saat 12:00.** B Blok 2. kattaki ödev dolapları. Geç kalan ödev değerlendirilmiyor. Ayrıca dijital teslim var.

## Teslimden önce yapman gerekenler

- [ ] Raporu baştan sona oku. Hoca sorarsa hesapları ve aşağıdaki seçimleri senin anlatman gerekecek.
- [ ] **Genişletme formülünü ders notuyla karşılaştır** (aşağıda 1. madde).
- [ ] **R₁ = 50 m ve R₃ = 60 m için hoca onayını sor** (2. madde).
- [ ] DXF'lerden birkaçını AutoCAD'de aç ve bak. Çizimler AutoCAD'de denenmedi.
- [ ] PDF'leri **%100 / gerçek boyut** ayarıyla yazdır, sonra cetvelle kontrol et.
- [ ] **Paraflı geçici plan ve geçici boykesitini** bul. Bunlar ara teslimde sana geri verilen kağıtlar, bu repoda yok.
- [ ] Diğer müsveddelerini tek bir şeffaf dosyaya koy.
- [ ] Her kağıdı delgeçle del, telli dosyaya aşağıdaki sırayla tak.
- [ ] Dijital teslimi yap. Link, Aşama 2 slaytının ilk sayfasındaki "Teslim linki" yazısında.

## Klasörler

| Klasör | İçinde ne var | Ne için |
|---|---|---|
| `Rapor/` | Hesap raporu, 21 sayfa, İngilizce (Word ve PDF) | PDF'i yazdır, düzeltme gerekirse Word'ü kullan |
| `PDF/` | 18 pafta tek tek, ayrıca hepsi bir arada `All_Drawings.pdf` | Yazdırmak için |
| `DXF/` | Aynı 18 pafta | AutoCAD'de açıp düzenlemek için |
| `Orijinal/` | Senin ilk DWG dosyan (R₁ = 45 m), değiştirilmedi | Karşılaştırmak için |

Hoca DWG isterse DXF'i AutoCAD'de açıp **Farklı Kaydet > DWG** de.

## Dosyaya takma sırası

Sıra, Aşama 2 slaytının ilk sayfasındaki sıradır.

| Sıra | Slayttaki adı | Dosya | Kağıt | Ölçek |
|---|---|---|---|---|
| 1 | Kapak | Raporun 1. sayfası | A4 | |
| 2 | Hesaplar (şeffaf dosyaya koyma) | Raporun kalanı | A4 | |
| 3 | Sıfır çizgisi çalışması | `01_Zero_Polygon_Study` | A3 | 1/2000 |
| 4 | Geçki araştırması | `02_Alignment_Study` | A3 | 1/2000 |
| 5 | Kesin eksen hesabı | `05_Exact_Axis_Calculation` | A3 | 1/2000 |
| 6 | Klotoid detayı | `06_1`, `06_2`, `06_3` | A4 | 1/500 |
| 7 | Dever detayı | `07_1`, `07_2`, `07_3` | A4 | yatay 1/500, düşey 1/10 |
| 8 | Kesin plan | `08_Final_Plan` | A3 | 1/2000 |
| 9 | Kesin boykesit | `09_Final_Profile` | A3 | yatay 1/2000, düşey 1/200 |
| 10 | Enkesitler | `10_1` ile `10_5` arası | A4 | `10_1` 1/100, diğerleri 1/200 |
| 11 | Paraflı geçici plan ve boykesit | **Sende olan kağıtlar** | | |
| 12 | Diğer müsveddeler | **Sende olan kağıtlar** | | |

Yeni geçici plan ve boykesit (`03_Temporary_Plan_R50`, `04_Temporary_Profile_R50`, ikisi de A3) slayttaki listede yok. Bunları 11. sıradaki paraflı olanların hemen önüne koyman mantıklı olur. Paraflı kağıtların yerine geçmezler.

**Yazdırma kontrolü:** `01`, `02`, `03`, `05` ve `08` numaralı paftalarda iki artı işareti arası cetvelle tam **10 cm** olmalı. `All_Drawings.pdf` içinde A3 ve A4 karışık, yazıcıda kağıt boyutunu ona göre seç.

## Ne değişti? (R₁ = 45 m → 50 m)

| | Eski | Yeni |
|---|---|---|
| t₁ / D₁ / b₁ (m) | 45.94 / 71.65 / 19.34 | 51.09 / 79.61 / 21.48 |
| Yol uzunluğu | 615.56 m | 612.86 m |
| Eğim | %3.25 | %3.26 |
| 2. ve 3. kurba arası düz kısım | 59.56 m (kurala uymuyordu) | 60.17 m |

Kurba 1'den sonraki bütün kilometreler, kotlar ve enkesit yerleri yeniden hesaplandı.

İlk teslimdeki şu hatalar da düzeltildi:
- B₂ siyah kotu 743.50 yazılmıştı. Aynı yerde doğrusu yaklaşık 742.76.
- D₂ planda 75.59 yazılmıştı, doğrusu 79.59.
- Δ₁ boykesitte 91.73°, planda 91.23° yazılmıştı. Doğrusu 91.23°.
- Boykesitteki yol uzunluğu (615.13), C'nin kilometresiyle (615.56) tutmuyordu.

## Bilmen gereken seçimler

**1. Genişletme formülü doğrulanmadı.** Ödev metninde adı geçen "Reference Guide" PDF'i elimizde yoktu. Şu formül slaytlardaki örnek sayılardan çıkarıldı:

`bg = n · (R − √(R² − l²)) + 0.05 · V / √R`, n = 2, l = 12 m, en çok 2.00 m

Sonuçlar: 2.000 / 1.645 / 2.000 m. Ders notundaki formül farklıysa en çok 2. kurba etkilenir, çünkü 1. ve 3. kurbada değer zaten üst sınırda. Değer değişirse rapor, dever paftaları ve kesin plan da değişmeli.

**2. İki yarıçap 100 m'den küçük.** R₁ = 50 m ve R₃ = 60 m. Aşama 1 slaytlarındaki hata listesi (Hata No 12) bunu **hata sayıyor**, yalnızca onay alınırsa kabul ediyor. Onayın yoksa teslimden önce mutlaka sor. 100 m bu araziye sığmıyor, nedeni raporun 2. bölümünde. Yarıçaplar küçük olduğu için üç kurbaya sırayla 30 / 40 / 30 km/h hız sınırı kondu.

**3. S₂ noktası 0.42 m kaydırıldı.** Ters yönlü kurbalar arasında en az 60 m düz kısım gerekiyor, eskisi 59.56 m'ydi.

**4. TS ve ST kilometreleri.** Slaytlardaki yöntem kullanıldı: TS = TO − L/2, ST = TF + L/2. C'nin kilometresi değişmiyor. 1/2000 planda eksen doğru ve daire olarak çizildi, gerçek klotoid eğrisi 1/500 paftalarda.

**5. Ters kurbaların arasında K noktası yok.** Aradaki mesafe (15.63 m ve 10.46 m) normal çatı eğimine dönmeye yetmiyor. Dever bir yönden diğerine doğrudan geçiyor, ortada platform yatay (M₁₋₂ ve M₂₋₃). Kenar eğimi burada klotoiddekinden daha dik: %1.28 ve %1.91.

**6. Bazı noktalar çizilmedi.** İki nokta arası 5 m'den azsa yalnızca önemli olanı kaldı. Örneğin H₁ (0+100), B₁'e 2.34 m uzakta olduğu için yok. Tam liste raporda.

**7. Düşey kurbanın yarısı projenin dışında.** P noktası C'de. Bu yüzden T₂ (0+778.13) yolun bitişinden sonra kalıyor ve C'de kırmızı kot 754.00 değil 750.59.

**8. Pafta adları İngilizce.** Slaytlar antetteki pafta adının doğru yazılmasını istiyor. `05`, `08` ve `09`'da Türkçesi de parantez içinde var. Hoca hepsinde Türkçe isterse DXF'te antetteki adı değiştir.

**9. Delgeç payı.** Bütün paftalarda solda 25 mm boşluk var.

## Neler kontrol edildi, neler edilmedi?

Kontrol edildi:
- Rapordaki tablolar, çizimlerdeki değerler ve hesaplar otomatik olarak karşılaştırıldı, 39 kontrolün hepsi geçti.
- Bütün PDF paftalarına ve rapor sayfalarına gözle bakıldı.
- Enkesit alanları ikinci bir yöntemle yeniden hesaplandı, en büyük fark 0.014 m².
- Bütün şev dipleri 20 m sınırının içinde (en uzağı 19.20 m), istinat duvarı gerekmiyor.
- Pafta numarası 5-1, nokta çifti 2'-2 (A = 2', C = 2) ve yön senin ilk DWG'nle aynı.

Kontrol edilmedi:
- DXF dosyaları AutoCAD'de açılmadı. Yalnızca başka bir programla hatasız okundukları görüldü.
- Genişletme formülü ders notuyla karşılaştırılmadı.
- Pafta ve nokta çiftinin sana verilen dağıtım listesine uyup uymadığına bakılamadı, liste elimizde yoktu.
- Çıktı alınıp kağıt üzerinde ölçülmedi.

Çizimler ve rapor yapay zekâ (Claude) yardımıyla hazırlandı. Son kontrol sende.
