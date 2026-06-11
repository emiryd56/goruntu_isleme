- Kenarların en belirgin özelliği görselde yoğunluk değişimden kaynaklanmalıdır.
- Değişim deyince aklımıza türev gelir.
- Görseller 3 boyutlu fonksiyonlardır ve değişimler aracılığıyla kenarları tespit etmek için türev kullanırız.
- **Birinci Türev:** Değişim tamamı boyunca tepki verdiği için daha kalın kenarlar üretir.
- **İkinci Türev:** Değişim sadece başında ve sonunda tepki verdikleri ince ince kenarlar üretirler. Birinci türevlerden daha hassastırlar. Bu gürültüye karşı da daha hassas oldukları anlamına gelir.
## Gradyan
- **1. Gradyan Vektörü ve Matematiksel Tanımı** Bir f(x,y) görüntüsünün gradyanı, x ve y yönlerindeki birinci dereceden kısmi türevlerden oluşur
- **2. Gradyan Büyüklüğü (Kenar Gücü)** Gradyan vektörünün uzunluğu (büyüklüğü), o noktadaki yoğunluk süreksizliğinin veya kenarın "gücünü" verir
- **Bir noktadaki gerçek kenarın yönü, o noktadaki gradyan vektörünün (yoğunluk değişim yönünün) açısına her zaman diktir (ortogonaldir)**
## Gürültünün etkileri
- **Problem:** Görüntüde gürültü olduğunda, pikseller arasındaki küçük ve rastgele dalgalanmalar türev alındığında devasa boyutlara ulaşır. Gürültülü bir sinyalin türevi alındığında gerçek kenar (sinyalin ana değişimi) gürültü sinyalleri arasında tamamen kaybolur. İkinci türevde bu bozulma çok daha şiddetlidir.
- **Çözüm (Smoothing + Derivative):** Kenar bulmadan önce gürültüyü kaldırmak için görüntü **Gauss filtresi** ile düzleştirilir. Matematiksel olarak bunu iki adımda yapmak yerine, konvolüsyonun doğrusallık özelliğinden yararlanarak tek adımda yapabiliriz:

$$\frac{d}{dx} (f * g) = f * \frac{d}{dx}g$$

- Yani görüntüyü filtreleyip türev almak yerine, doğrudan **Gauss filtresinin türevini (Derivative of Gaussian - DoG)** hesaplayıp, bu maskeyi görüntüye uygulayabiliriz. Bu işlem hem zamandan kazandırır hem de gürültüyü tek hamlede bastırır.
## The Canny
- Canny kenar dedektörü, performansı en yüksek ve günümüzde en çok tercih edilen gelişmiş kenar tespit algoritmalarından biridir. Algoritma, karmaşık görüntü işleme süreçlerinden oluşur ve matematiksel olarak üç temel hedefe ulaşmak üzere optimize edilmiştir:

1. **Düşük hata oranı:** Görüntüdeki tüm gerçek kenarlar bulunmalı ve gürültü kaynaklı sahte kenarlar (spurious responses) en aza indirilmelidir.
2. **İyi konumlandırma (Lokalizasyon):** Tespit edilen kenar pikselleri, gerçek kenarın merkezine (orijinal konumuna) mümkün olan en yakın mesafede olmalıdır.
3. **Tekli kenar yanıtı:** Algoritma, gerçekte tek bir kenar olan kalın bir geçiş bölgesinde birden fazla pikseli işaretlememeli, sadece tek piksellik ince bir çizgi döndürmelidir.
- Canny algoritması aşağıda 4 adımı sırasıyla uygular:
 **1. Gauss Filtresi ile Yumuşatma (Smoothing)** Kenar tespitinde kullanılacak olan türev işlemleri gürültüye karşı çok hassas olduğundan, girdi görüntüsü ilk olarak 2-boyutlu dairesel bir Gauss fonksiyonu (filtresi) ile konvolüsyona sokularak yumuşatılır. Bu işlem, sahte kenarlar üretebilecek rastgele gürültüleri ve istenmeyen çok ince dokuları (örneğin tuğla veya kiremit yüzeyleri) bastırır.
 
 **2. Gradyan Büyüklüğü ve Yönünün Hesaplanması** Yumuşatılmış görüntü üzerinden x ve y yönlerindeki kısmi türevler alınır. Elde edilen bu yatay ve dikey türevler kullanılarak her piksel konumunda **gradyan büyüklüğü (kenar gücü)** ve **gradyan açısı (kenarın yönü)** hesaplanır. Bu türev hesaplamaları Sobel veya Prewitt gibi operatörlerin çekirdekleri ile yapılabilir.
 **3. Maksimum Olmayanları Bastırma (Nonmaxima Suppression)** Türev hesaplamalarından elde edilen ham kenarlar genellikle merkeze doğru güçlenen kalın ve bulanık sırtlar (ridges) halindedir. Bu adımın amacı kalın kenarları tek piksel kalınlığında ince çizgilere dönüştürmektir.

- İşlem sırasında her bir pikseldeki gradyan (kenar normali) yönü, dört ana pusula açısından (yatay, dikey, +45° veya -45°) en yakın olana yuvarlanır.
- Daha sonra her bir pikselin gradyan büyüklüğü değeri, belirlenen yön çizgisi üzerinde yer alan iki komşu pikselinin değeri ile kıyaslanır.
- Eğer pikselin değeri komşularından daha küçükse (yani bölgesel bir maksimum değilse), o pikselin değeri sıfırlanarak "bastırılır". Eğeri komşularından büyükse değeri korunur. Böylelikle sadece kenarın tam merkezinden geçen en güçlü pikseller kalır.
 **4. Histerezis (Çift) Eşikleme ve Kenar Bağlantı Analizi** Maksimum olmayanların bastırılmasından sonra bile gürültüden kaynaklanan bazı sahte kenar pikselleri geriye kalmış olabilir. Canny, bunları ayıklamak ve kesik kenarları birleştirmek için tek bir eşik değeri kullanmak yerine **Yüksek (**TH​**)** ve **Düşük (**TL​**)** olmak üzere iki farklı eşik değerine dayanan **histerezis eşikleme** tekniğini kullanır. Optimal sonuçlar için yüksek eşiğin düşük eşiğe oranının 2:1 ile 3:1 arasında olması tavsiye edilir.

- Değeri TH​'den büyük olan pikseller **"güçlü (kesin) kenar"** pikselleri olarak listeye eklenir.
- Değeri TL​ ile TH​ arasında kalan pikseller ise **"zayıf kenar"** pikselleri olarak sınıflandırılır.
- Algoritma güçlü kenar piksellerinden başlayarak 8-komşuluk (connectivity) analizi yapar. Zayıf kenar pikselleri, **ancak ve ancak bir güçlü kenar pikseline doğrudan veya dolaylı olarak temas ediyorlarsa** geçerli kenar kabul edilerek korunurlar.
- Hiçbir güçlü kenara bağlı olmayan bağımsız zayıf pikseller ise gürültü oldukları varsayılarak tamamen silinir (sıfırlanır). Bu yaklaşım sayesinde hem gerçek kenarlardaki kopukluklar/boşluklar köprülenir hem de izole gürültüler temizlenir.


**Tekli kenar yanıtı (single edge point response)**, bir kenar tespit algoritmasının (özellikle Canny dedektörünün), gerçekte tek bir kenar olan bir bölgede birden fazla pikseli işaretlemek yerine, o kenar için yalnızca tek bir noktayı döndürmesi ilkesidir.

Bu yaklaşımın görüntü işlemede büyük önem arz etmesinin temel nedenleri şunlardır:

- **Çoklu ve Sahte Yanıtların Önlenmesi:** Görüntüdeki kenarlar genellikle bulanık veya kalın geçişler şeklinde bulunur. Algoritmanın, yalnızca tek bir gerçek kenarın bulunduğu yerde birden fazla kenar pikseli tespit etmesi, o bölgedeki yerel maksimumların sayısını artırarak hatalı (kalın veya mükerrer) sınır çizgileri oluşturur. Tekli yanıt kuralı, bu karmaşayı önler.
- **Sonraki Aşamaları Kolaylaştırması:** Sınırların 1 piksel kalınlığında, tek ve ince çizgiler halinde olması; bölütlenmiş nesneleri sınıflandırma, özellik çıkarımı yapma ve özellikle parçalı kenarları birleştirme (**edge linking**) gibi sonraki ileri düzey görüntü işleme adımlarını doğrudan basitleştirir.
- **Konumlandırma (Lokalizasyon) Hassasiyeti:** Kenarın tek bir piksel hattına indirilmesi, tespit edilen kenar piksellerinin gerçek fiziksel kenarın merkezine olabilecek en yakın mesafede yer almasını (mesafenin minimize edilmesini) sağlar.
## Fitting
Görüntü üzerindeki noktalara matematiksel bir model uydururken karşımıza çıkan iki büyük problem vardır:

1. **Gürültü (Noise & Error):** Noktalar mükemmel bir çizgi üzerinde durmazlar; ölçüm hataları yüzünden sağa sola kaymışlardır.
    
2. **Aykırı Değerler (Outliers):** Görüntüde aradığımız çizgiye hiç ait olmayan, gürültüden veya başka nesnelerden kaynaklanan bambaşka pikseller de işin içine karışır.
    

### 1. Yöntem: En Küçük Kareler Yöntemi (Least Squares Fitting)

Eğer elimizdeki tüm piksellerin (noktaların) sadece tek bir çizgiye ait olduğundan **eminsek** (yani hiç outlier/aykırı değer yoksa), bu yöntemi kullanırız.

- **Matematiksel Mantık:** Çizgi formülümüz $y = mx + b$ olsun. Amacımız, her bir noktanın bu çizgiye olan dikey mesafelerinin karelerinin toplamını minimize eden $m$ (eğim) ve $b$ (ofset) değerlerini bulmaktır.
    
    $$\text{Minimize } \sum_{i} (y_i - (mx_i + b))^2$$
    
- **En Büyük Kusuru:** Least Squares yöntemi **outlier (aykırı değer) durumlarına karşı hiç dayanıklı değildir**. Çizgiyle alakası olmayan tek bir uzak nokta (outlier) bile karesi alındığı için hatayı devasa büyüterek çizginin yönünü tamamen saptırabilir.
### 2. Yöntem: RANSAC (RANdom SAmple Consensus)

Eğer görüntüde çok fazla gürültü ve aradığımız modelle alakası olmayan **çok sayıda aykırı değer (outlier)** varsa, Least Squares çuvallar. İşte bu durumların kurtarıcısı **RANSAC** algoritmasıdır. RANSAC bir "oylama ve uzlaşı" algoritmasıdır.

**Adım Adım Çalışma Mantığı:**

1. **Rastgele Seçim:** Görüntüdeki tüm kenar pikselleri arasından rastgele **minimum sayıda** nokta seçilir (Bir doğru uydurmak için rastgele 2 nokta seçilmesi yeterlidir).
    
2. **Model Oluşturma:** Bu seçilen noktalardan geçen geçici bir doğru denklemi hesaplanır.
    
3. **Destek Toplama (Inliers):** Diğer tüm piksellerin bu doğruya olan mesafesine bakılır. Belirlenen bir tolerans sınırının (threshold) altında kalan, yani doğruya yakın olan pikseller **"Inlier" (içeride kalan/modeli destekleyenler)** olarak sayılır ve bu doğruya "oy" verirler.
    
4. **Tekrar:** Bu işlem belirlenen bir iterasyon sayısı kadar (örneğin 1000 kez) rastgele noktalar seçilerek tekrarlanır.
    
5. **Şampiyonu Seçme:** En çok inlier desteği alan (en çok oyu toplayan) doğru, bizim **gerçek doğrumuz** olarak kabul edilir. Son adımda sadece bu inlier noktaları kullanılarak Least Squares ile çizgi kusursuzlaştırılır.
    

### RANSAC'ın Avantaj ve Dezavantajları

- **Avantajı:** %50'den fazla outlier (aykırı değer) içeren aşırı gürültülü görüntülerde bile ana çizgiyi mucizevi bir şekilde bulabilir.
    
- **Dezavantajı:** Rastgele seçime dayalı (stochastic) olduğu için hesaplama süresi uzundur ve her çalıştırıldığında aynı sonucu verme garantisi yoktur.
## Hough
Hough dönüşümü (Hough transform), bir görüntüdeki piksellerin düz çizgi, çember veya diğer analitik şekillere sahip eğriler üzerinde bulunup bulunmadığını tespit etmek için kullanılan global bir yöntemdir. Çoğunlukla kenar bulma algoritmalarının ardından, birbirinden kopuk olan sınır veya kenar piksellerini anlamlı bir şekilde birleştirmek (edge linking) için tercih edilir.

Algoritmanın düz çizgileri tespit etme üzerine kurulu temel mantığı ve işleyişi şu adımlardan oluşur:
**1. Doğrunun Kutupsal (Normal) Gösterimi** xy-düzlemindeki doğruları ifade etmek için standart y=ax+b (eğim-kesişim) denklemini kullanmak, dikey doğrularda eğimin (a) sonsuza gitmesi problemi yüzünden bilgisayarlı işlemlerde zorluk yaratır. Bu nedenle Hough dönüşümü, doğruları kutupsal koordinatlarla tanımlar: xcosθ+ysinθ=ρ. Burada ρ, doğrunun orijine olan dik uzaklığını; θ ise bu dikmenin yatay eksenle yaptığı açıyı ifade eder.

**2. Parametre Uzayı (**ρθ**-düzlemi) ve Kesişimler** xy-düzlemindeki tek bir nokta (xk​,yk​), ρθ-düzlemine (parametre uzayına) yansıtıldığında, o noktadan geçebilecek tüm olası doğruları temsil eden **sinüzoidal bir eğri** oluşturur. Hough dönüşümünün en can alıcı özelliği şudur: Eğer xy-düzlemindeki birkaç nokta aynı doğru üzerinde yer alıyorsa, bu noktaların ρθ-düzlemindeki sinüzoidal eğrileri tek bir ortak noktada, yani (ρ′,θ′) noktasında kesişir.

**3. Akümülatör Hücreleri ile Hesaplama** Olası her kesişimi tek tek hesaplamak işlem yükü açısından imkânsız olacağından, algoritma ρθ-düzlemini **akümülatör hücreleri (accumulator cells)** adı verilen bir ızgaraya böler. Süreç şöyle işler:

- Başlangıçta tüm hücrelerin değeri sıfırdır.
- Görüntüdeki arka plan olmayan her bir kenar pikseli için, kabul edilen tüm olası θ açı değerleri formülde yerine konur ve karşılık gelen ρ değeri hesaplanır.
- Çıkan sonuca en yakın ρ ve θ değerlerine sahip hücrenin (A(i,j)) değeri bir artırılır.
- Görüntüdeki tüm noktalar tarandıktan sonra, bir hücrenin içindeki değerin K olması, xy-düzleminde o ρ ve θ parametreleriyle tanımlanan doğru üzerinde tam K adet pikselin bulunduğunu gösterir.

**4. Kenar Bağlama (Edge Linking) ve Şekil Tespiti** Yüksek oy sayısına (konsantrasyona) sahip hücreler, görüntüdeki belirgin doğruları veya kenarları temsil eder. Bu hücrelere karşılık gelen pikseller tespit edilir; eğer bu pikseller arasındaki boşluklar belirli bir eşik değerinden küçükse, pikseller birleştirilerek kopuk kenarlar kesintisiz bir doğruya dönüştürülür.

**Daha Karmaşık Şekillere Genellenmesi** Hough dönüşümü, yalnızca düz çizgiler için değil, g(v,c)=0 şeklinde analitik bir denklemle ifade edilebilen tüm şekiller için kullanılabilir. Örneğin, bir çember arandığında parametre uzayı çemberin merkez koordinatları (c1​,c2​) ve yarıçapı (c3​) olmak üzere 3 boyutlu bir küp yapısına dönüşür ve algoritma aynı akümülatör mantığıyla bu kez o parametreleri oyla