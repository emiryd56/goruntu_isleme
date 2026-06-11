Görüntü piramitlerinin temeli çok çözünürlülük teoresine dayanır. Farklı ölçekler farklı işlemlere daha el verişlidir. İşimize gelen çözünürlük ile işlem yaparak verimlilik sağlanır. Piramidin tabanındaki (orijinal) görüntü en yüksek çözünürlüğe ve en yüksek uzamsal frekansa (detaylara) sahiptir. Yukarı doğru çıkıldıkça hem çözünürlük azalır hem de yüksek frekanslı (keskin) detaylar kaybolur. 3 başlıkta ele alalım.
### **Gaussian pyramid**
- Bir nesne tespiti yapacağımızı düşünelim. Görüntüdeki gözleri tespit etmek istiyoruz. Sabit boyutlu bir maskemiz var ise eğer gözün uzakta veya yakında olmasına göre başarımız değişir. Ayrıca çok yüksek çözünürlüklü bir görselde işlem yapmak çok maliyetli olur. Kabadan-inceye yaklaşımı ile önce gözün olması muhtemel olan yerleri bulup oralarda arama yapmak daha mantıklı olur bizim için. Görselin boyutunu direkt küçülttüğümüz zaman aliasing/karıncalanma olur yani görüntünün karakteri bozulabilir. Fakat boyutunu küçültmeden önce gauss filtresi ile blurlarsak bunun önüne geçeriz. Böylece görüntüyü pürüzsüz küçültmüş oluruz.
- **Downsampling (Altörnekleme):** Görseli küçültme işlemine denir. Genelde her adımda satır ve sütunların yarısı atılarak görüntü $1/4$ oranında (alan olarak) küçültülür. Teknik literatürde bu işleme **Decimation** da denir.
- **İşlem Sırası (Kritik Detay):** Piramitte bir üst seviyeye geçmek için önce **Gauss Filtresi (Bulanıklaştırma)** uygulanır, ARDINDAN **Downsampling (Pikselleri Seyreltme)** yapılır. Sıralama yer değiştirirse veya filtreleme yapılmazsa bahsettiğin _aliasing_ problemi oluşur.
### **Laplacian pyramid**
- Gauss piramidindeki her katman değişimindeki yüksek frekanslı detayları (kenarları) tutar. Ancak üst katmandaki görsel küçülmüş olduğu için alt katmandan direkt çıkartılamaz. Bu yüzden üst katmandaki küçültülmüş görsel, aralara sıfırlar eklenerek önce **büyütülür (Upsampling / $\uparrow 2$)** ve tekrar Gauss filtresiyle düzleştirilir. Boyutları eşitlenen bu yeni görsel, bir alt katmandaki orijinal görselden çıkartılarak o katmanın Laplacian detayı elde edilir.
- Detayları kaybetmeden görseli geri oluşturmak için kullanılır. 
- Çok büyük boyutlu bir tıbbi görüntüyü (örneğin bir Röntgen veya MR sonucunu) internet üzerinden uzak bir hastaneye göndermek istediğimizi düşünelim. Bant genişliğimiz düşükse, görüntünün tamamını yüksek çözünürlükte göndermek çok uzun sürecektir. Bunun yerine, karşı tarafa önce Gauss piramidinin en tepesindeki **küçük ve düşük çözünürlüklü (kaba) görüntüyü** göndeririz. Karşı taraf görüntüyü hızlıca açar. Ardından, biz sadece her katmandaki **Laplacian detaylarını (kenarlar, çizgiler, ince dokular)** paketleyip göndeririz. Karşı taraf bu küçük detayları, elindeki kaba görüntüyle birleştirerek orijinal devasa görüntüyü hiçbir bilgi kaybetmeden (lossless) kendi ekranında yeniden inşa eder (reconstruction). Böylece hem hız kazanırız hem de detayları kaybetmeyiz.
- $$L_i = G_i - \text{Upsample}(G_{i+1})$$
-  $L_i$: $i$. seviyedeki Laplacian detayı (Kenarlar ve yüksek frekanslar).
    
- $G_i$: Gauss piramidinin o anki katmanı.
    
- $G_{i+1}$: Gauss piramidinin bir üstündeki (daha küçük olan) katman.
### **Subband coding(Wavelet/QMF)**
- Alçak geçirgen ve yüksek geçirgen filtreler kullanılır
- Görsel mükemmel şekilde geri elde edilir.
- Dijital bir fotoğrafçılık uygulamasında veya internetteki devasa görselleri (örneğin uydu haritalarını) sıkıştırırken, görüntünün hem kaba halini hem de yatay, dikey ve çapraz detaylarını ayrı ayrı kontrol etmek isteriz. Görüntüyü öyle bir parçalamalıyız ki, hem verileri çok iyi sıkıştıralım hem de geri birleştirirken en ufak bir bulanıklık veya hata (artifact) oluşmasın. İşte burada devreye girer; görüntüyü alt frekans bantlarına ayırarak gereksiz bilgileri kolayca elememizi sağlar ve sonuçta **mükemmel (hatasız) bir geri elde etme (Perfect Reconstruction)** sunar.
    
- **Nasıl Bulunur? (Filtreleme ve Alt Bant Detayı):** Görsel hem satır hem de sütun bazında hem **Alçak Geçiren (Low-pass - L)** hem de **Yüksek Geçiren (High-pass - H)** filtrelerden geçirilir ve ardından downsample edilir. Bu işlem sonucunda görüntü 4 ana alt banda (subband) ayrışır:
    
    1. **LL (Low-Low):** Görüntünün küçültülmüş, kaba ama ana hatlarını içeren kısmıdır (Gauss piramidine benzer).
        
    2. **LH (Low-High):** **Yatay** kenarları ve detayları tutar.
        
    3. **HL (High-Low):** **Dikey** kenarları ve detayları tutar.
        
    4. **HH (High-High):** **Çapraz (köşegen)** yönlerdeki en keskin detayları ve gürültüyü tutar.
- **QMF (Quadrature Mirror Filter) Notu:** Alçak ve yüksek geçiren filtrelerin birbirinin aynadaki yansıması gibi tasarlanması sayesinde, geri reconstruction (birleştirme) esnasında filtrelemeden kaynaklı tüm matematiksel hatalar ve aliasing birbirini yok eder. "Mükemmel geri elde etme" ifadesinin sırrı bu filtre simetrisidir.
### **Steerable pyramid**
- **Gerçek Hayat Senaryosu (Gelişmiş Kenar ve Doku Analizi):** Otonom sürüş yapan bir aracın kamerasından gelen görüntüleri işlediğimizi düşünelim. Yol üzerindeki şeritlerin, trafik tabelalarının veya nesnelerin sadece nerede olduğunu değil; hangi açıyla durduklarını da (örneğin 30°, 45° veya 60° eğimli kenarları) çok hassas bir şekilde tespit etmemiz gerekir. Bir önceki yöntem olan Wavelet bize sadece katı bir şekilde Yatay, Dikey ve Çapraz (90° ve 45° katları) bilgileri verirken; **Steerable Pyramid** bize görüntüyü **istediğimiz herhangi bir yönde (oryantasyonda)** analiz etme özgürlüğü sunar. Tıpkı bir arabanın direksiyonunu (steering) istediğimiz açıya çevirebilmemiz gibi, filtrelerimizi de istediğimiz açıya döndürerek yön bağımsız kusursuz bir kenar/doku analizi yaparız.
    
- **Nasıl Bulunur? (Yönlü Filtreleme ve Değişmezlik Detayı):** Görüntü öncelikle hem farklı ölçeklere (çözünürlüklere) ayrılır hem de her ölçekte **yönsel (directional/oriented)** filtre setlerinden geçirilir. Bu piramidin en büyük avantajı **Linear Combination (Doğrusal Kombinasyon)** özelliğidir: Temel birkaç açıdaki (örneğin 0° ve 90°) filtre sonuçlarını matematiksel olarak belirli ağırlıklarla toplayarak, sistemi baştan çalıştırmadan arada kalan tüm ara açıların (örn. 37°) yön bilgisini sentezleyebiliriz.