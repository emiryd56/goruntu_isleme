Segmentasyon en basit haliyle görüntüyü anlamlı parçalara bölmektir.
### Amaç
1. **Tutarlı "Nesneleri" Birbirinden Ayırmak:** Görüntüdeki nesneleri arka plandan veya birbirinden ayırmak. Örneğin, bir yolda yürüyen insanları, ağaçları ve gökyüzünü ayrı ayrı segmentlemek (İnsanların elle etiketlediği "human segmentation" örneklerindeki gibi).
2. **İleriki İşlemler İçin Verimlilik Sağlamak (Süperpikseller - Superpixels):** Görüntüdeki milyonlarca pikselle çalışmak yerine, birbirine benzeyen pikselleri tek bir "süperpiksel" olarak gruplamak. Bu sayede yüz tanıma veya nesne tespiti gibi daha ileri düzey algoritmalar, pikseller yerine süperpikseller üzerinde çalışarak çok daha hızlı çalışır.
3. **Ortak Görsel Özelliklere Sahip Bileşenler Elde Etmek:** Görüntüyü, ortak özellikler (renk, doku, parlaklık vb.) paylaşan bölgeler cinsinden daha kompakt bir şekilde temsil etmek.

**Bölütleme:** Görüntüyü içsel özellikleri tutarlı olan parçalara bölmek

**Gruplama:** Birbiriyle tutarlı elemanları bir araya getirerek kümeler oluşturma.

### İnsan Görüsü

- Segmentasyon globaldir yani sadece pikselin kendi değerine bakılarak(local) yapılan bir işlem değildir.
##### Görünmez Tamamlamalar
İnsan zihni görüntüyü küresel algılar ve örtüşen nesneleri tamamlama eğilimindedir.

**Örtüşme(Occlusion):** Bir nesnenin diğerinin önünde olması.
**Özel Kontürler(Subtive Contours):** Gerçekte bir çizgi olmamasına rağmen zihnin sınır algılaması.
**Tanıdık düzen(Familiar configuration):** Daha önce gördüğümüz kalıpları tamamlarız.

### Gestalt Psikolojisi
Segmentasyon algoritmaları geliştirmeden önce insan görüsünü anlamamız gerekiyor.
- Temel fikir, bütün parçaların toplamından daha büyüktür. Piksellerin birbirleri ile ilişkilerinden birçok özellik çıkarabiliriz.
**Gestalt Gruplama Kuralları (Faktörleri):**

1. **Yakınlık (Proximity):** Birbirine yakın olan elemanlar, uzak olanlardan ziyade aynı gruba ait olarak algılanır. (Sıralanan noktaların, birbirine yakın olan çiftler olarak gruplanması gibi).
2. **Benzerlik (Similarity):** Birbirine benzeyen (aynı renk, boyut, şekil vb.) elemanlar aynı grupta algılanır. (Bir sürü kazın içinde aynı yöne bakanların bir grup oluşturması gibi).
3. **Ortak Kader (Common Fate):** Aynı anda aynı yöne hareket eden elemanlar bir grup olarak algılanır. (Birlikte uçan bir kuş sürüsü veya birlikte yürüyen bir insan kalabalığı).
4. **Süreklilik (Continuity):** İnsan gözü, kesintiye uğramayan ve en az direnç gösteren (yumuşak) çizgileri takip etme ve gruplama eğilimindedir. (Bir çizginin kesişme noktasında yön değiştirmek yerine düz devam ediyormuş gibi algılanması).
5. **Kapanış (Closure):** Eksik kenarları olan şekilleri tamamlama eğilimimizdir. Beyin, açık bir şekli kapalı bir bütün olarak algılar. (Bu durum, şeklin algılanan parlaklığını bile etkileyebilir!).
6. **Simetri (Symmetry):** Simetrik olan şekiller bir arada bir bütün olarak algılanır. (Birbirine benzemeyen iki simetrik parçanın bir arada bir nesne oluşturması).
7. **Tanışıklık / Önceden Bilme (Familiarity):** Daha önce bildiğimiz, tanıdık nesneleri tamamlama eğilimimizdir. (Daha önceki slaytlarda gördüğümüz, ortasından bölünmüş bir köpek figürünün arkada bir bütün olarak algılanması).
### Arka Plan Çıkarımı
Bu teknik, adından da anlaşılacağı üzere görüntüdeki "ilginç" kısımları (ön plan/foreground) bulmak için arka planın (background) nasıl göründüğünü bildiğimizi varsayar.

**Uygulama Adımları:**

1. **Arka Plan Tahmini:** Görüntüdeki arka planın sabit olduğunu varsayarak bir arka plan modeli oluşturulur. (Bunun için hareketli ortalama - moving average yöntemi kullanılabilir, yani geçmiş karelerin ortalaması alınır).
2. **Çıkarma (Subtraction):** O anki kareden, tahmin edilen arka plan görüntüsü piksel piksel çıkarılır.
3. **Eşikleme (Thresholding):** Çıkarma işlemi sonucunda elde edilen mutlak değerler (farklar) kontrol edilir. Eğer bir pikselin farkı belirli bir eşik değerinden büyükse, o piksel "ön plan" (ilginç nesne) olarak işaretlenir.
4. **Temizleme (Morphological Operations):** Gürültüden kaynaklı yalnızca birkaç piksellerin ön plan olarak algılanmasını önlemek ve nesnelerin daha düzgün görünmesi için morfolojik işlemler (erosion, dilation gibi) kullanılarak görüntü temizlenir.
**Kareler Üzerinden Ortalama (Average over frames):** Geçmiş karelerin basit bir ortalaması alınarak arka plan tahmin edilir. Bu yöntem basittir ancak gölgeler veya ışık değişimleri karşısında yeterince sağlıklı (temiz) bir ön plan elde edemeyebilir.
    
**EM (Expectation-Maximization) Arka Plan Tahmini:** Daha gelişmiş bir istatistiksel yöntemdir. Arka planı daha akıllı bir şekilde modeller. Çıktılarına baktığımızda, basit ortalamaya göre çok daha iyi bir ön plan-arka plan ayrımı sağlar. Ayrıca **Eşik (Threshold) değerini düşük veya yüksek tutmanın** ön planı nasıl etkilediğini bu model üzerinde net bir şekilde görebiliyoruz (Düşük eşik fazla gürültü, yüksek eşik nesnenin kaybı anlamına gelir).

### Histogram Tabanlı Segmentasyon

Görselin histogramına bakılarak yoğunluk değerlerine göre gruplanır. Eğer görüntünün histogramı karmaşıksa kümeleme yöntemi kullanılır. Önce küme merkezleri seçerek SSD(Hata kareler toplamı) uygulanarak kümeleme yapılır.
**Tavuk-Yumurta Problemi:** Bu optimizasyon problemi bir döngüye dayanır:

1. Küme merkezlerini bilseydik, her pikseli en yakın merkeze kolayca atardık.
2. Piksellerin hangi kümeye ait olduğunu bilseydik, kümenin merkezini (ortalamasını alarak) kolayca hesaplardık.
### Kümeleme(clustering) ile Segmentasyon

##### Aşamalı(Agglerative) Kümeleme
1. Her piksel kendi içinde kümedir
2. Benzer küme çiftlerini bul
3. Ata kümede birleştir bu kümeleri
4. İşlemi tekrarla
**Artıları:** Uygulanması basittir, kümelerin şekli veriye göre uyum sağlar (adaptive) ve hiyerarşik bir sonuç verir.

**Eksileri:** Dengesiz (çok büyük veya çok küçük) kümeler oluşabilir, yine küme sayısını veya eşik değerini bizim belirlememiz gerekir ve anlamlı bir hiyerarşi için "ultrametrik" gibi özel ölçümler gerekir.

**Dendogram:** Kümelerin hiyerarşisini görsel olarak gösterir.

##### K-means Kümeleme
Yukarıdan aşağıya (top-down) çalışan, segmentasyonun vazgeçilmez algoritmasıdır. Tavuk-yumurta problemini iteratif (tekrarlayan) bir şekilde çözer.

**Algoritma Adımları:**

1. Küme merkezlerini (c1​,...,cK​) rastgele başlat.
2. **Atama:** Her pikseli (noktayı), kendisine en yakın olan küme merkezine ata.
3. **Güncelleme:** Her kümenin merkezini, o kümeye ait olan piksellerin ortalamasını alarak yeniden hesapla.
4. Küme merkezleri değişmeyi durana kadar 2. ve 3. adımları tekrarla.

**K-means Artıları ve Eksileri:**

- **Artıları:** Basit ve hızlıdır. Her zaman bir sonuca (yerel minimuma) yakınsar.
- **Eksileri:** Küme sayısı (K) önceden bilinmeli/seçilmeli. Başlangıç merkezlerine duyarlı (farklı başlangıçlar farklı sonuçlar verir). Aykırı değerlere (outliers) karşı çok hassastır. Sadece küresel (spherical) kümeleri iyi tespit eder.
##### Ortalam Kaydırma (mean shift) Segmentasyonu

K-means'te en büyük sorunlardan biri küme sayısını (K) önceden bilmek zorunda olmamız ve kümeleri varsayılan olarak küresel (spherical) kabul etmesiydi. Mean-Shift, bu sorunları ortadan kaldıran gelişmiş bir kümeleme tekniğidir.

**Algoritma Adımları**

1. Öznitelik uzayında bir başlangıç arama penceresi (search window) seçilir.
2. Pencerenin içinde kalan veri noktalarının ağırlıklı merkezi (kütle merkezi) hesaplanır.
3. Pencere, hesaplanan bu yeni merkeze kaydırılır (shift).
4. Pencere yer değiştirmeyi durdurana (yani yoğunluk tepe noktasına ulaşana) kadar 2. ve 3. adım tekrarlanır.
**Mean-Shift Artıları ve Eksileri:**

- **Artıları:**
    
    - **Küme sayısı gerekmez:** Algoritma veriye bakarak kendisi kaç tane mod (küme) olduğunu bulur.
    - **Küresel küme varsayımı yoktur:** Kümeler herhangi bir geometrik şekilde olabilir.
    - **Aykırı değere (outlier) dayanıklıdır:** Tek başına kalan uç noktalar kendi küçük kümelerini oluşturur, diğer kümeleri bozmaz.
    - **Tek parametre:** Sadece arama penceresinin boyutunu (bant genişliği / window size) belirlemek yeterlidir.
- **Eksileri:**
    
    - **Pencere boyutuna bağımlıdır:** Pencereyi çok küçük seçerseniz çok fazla küçük küme (aşırı segmentasyon), çok büyük seçerseniz ayrık nesneler birbirine karışır.
    - **Hesaplama maliyeti yüksektir:** Her nokta için ayrı ayrı yakınsama işlemi yapmak, K-means'e göre çok daha yavaştır.
    - **Yüksek boyutlarda ölçeklenmez:** Öznitelik uzayınızın boyutu (örneğin 24 boyutlu doku uzayı) arttıkça algoritma çok daha da yavaşlar ve verimsizleşir.

### Graf ile Segmentasyon

Bu yaklaşımın temelinde, görüntüyü bir grafa dönüştürmek ve ardından bu grafı parçalara ayırarak (keserek) segmentasyon yapmak yatar.

- **Düğümler (Vertices - V):** Görüntüdeki her bir piksel bir düğümüdür.
- **Kenarlar (Edges - E):** Birbirine yakın olan pikseller (komşu pikseller) arasında bir kenar (bağlantı) vardır.
- **Ağırlıklar (Weights - W):** Her kenarın bir ağırlığı vardır. Bu ağırlık, bağlanan iki pikselin **benzeşimini (affinity)** yani "aynı bölgeye ait olma olasılığını" temsil eder.
    - _Pikseller benziyorsa_ (renkleri, parlaklıkları yakınsa): Kenar ağırlığı **yüksek** olur. Bu kenarı kesmek zorlaşır.
    - _Pikseller benzemiyorsa_ (örneğin biri nesne, diğeri arka plan ise): Kenar ağırlığı **düşük** olur. Bu kenarı kesmek kolaylaşır.

##### Benzeşim (Affinity) Nasıl Hesaplanır?

1. **Özellik Vektörleri ile:**
    Wij​=exp(−∣∣zi​−zj​∣∣2/σ2). İki pikselin özellikleri (renk, konum vb.) arasındaki farkın üstel olarak azalmasıyla hesaplanır. Burada σ(sigma) ölçek faktörüdür: Küçük sigma sadece çok benzeyenleri gruplandırır, büyük sigma daha farklı olanları da aynı gruba alabilir.
2. **Sınır Olasılığı (Pb) ile:** İki piksel arasındaki çizginin bir kenar/sınır olma olasılığına (Probability of boundary) göre hesaplanır. Sınır olasılığı yüksekse benzeşim düşük olur.
#### Min Cut
**Mantık:** Graftaki kesim maliyetini (kesilen kenarların ağırlık toplamını) minimum yapacak kesimi bulmak.

- **Sorun (Dezavantaj):** Kesim maliyeti, kesilen kenar sayısıyla doğru orantılıdır. Bu yüzden algoritma, büyük ve anlamlı nesneleri ikiye bölmek yerine, görüntünün kenarlarındaki **küçük ve izole parçaları kesmeyi** tercih eder. Çünkü küçük bir parçayı ana gövdeden ayırmak için çok az sayıda (ve düşük ağırlıklı) kenarı kesmek yeterlidir. Bu da çok kötü, dengesiz bir segmentasyona yol açar.

#### Normalized Cut
**Mantık:** Kesim maliyetini, kesilen bölgenin **bütün grafla olan toplam bağlantısına oranlar**. Yani sadece kesilen kenarların toplamına değil, o bölgenin ne kadar "büyük" olduğuna da bakar.

- Ncut(A,B)= assoc(A,V) / cut(A,B)​ + assoc(B,V) / cut(A,B)​
- cut(A,B), A ve B arasındaki kesim maliyeti
- assoc(A,V), A'nın tüm piksellerle olan bağlantılarının toplamı
- Bu formül, küçük izole parçaların kesilmesini cezalandırır çünkü küçük bir parçanın tüm grafla olan bağlantısı zaten azdır, oran kötü çıkar. Bu sayede daha dengeli ve anlamlı segmentasyonlar elde edilir.

**Normalized Cut Artıları ve Eksileri:**

- **Artıları:** Küresel (global) bir optimizasyondur. Sadece yerel piksel komşuluklarına bakmaz, görüntünün geneline göre karar verir. Farklı özellikler (renk, doku, hareket) için esnek bir çerçevedir.
- **Eksileri:** Hesaplama maliyeti ve hafıza gereksinimi çok yüksektir (büçük görüntülerde bile matrisler devasa olur). Bölgeleri eşit büyüklükte olacak şekilde bölme eğilimi gösterir (bias towards equal segments), bu da her zaman istenen bir durum olmayabilir.

