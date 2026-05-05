# KOBİ Bankacılığında Davranışsal Erken Uyarı Sistemi (EWS) ve Dinamik Risk Yönetimi

### İş Problemi: Geleneksel Sistemlerin Gecikmesi
Bankacılık sektöründe Erken Uyarı Sistemleri (EWS), genellikle müşterinin KKB skoruna, yıllık bilançosuna veya kredi taksitini geciktirip geciktirmediğine odaklanır. Ancak bir KOBİ'nin KKB skoru düştüğünde veya kredisini geciktirdiğinde, aslında zaten "kaybedilmiş" bir müşteriyle karşı karşıya kalınır. Geleneksel sistemler otopsi yapar, hayat kurtarmaz.

### Çözüm Vizyonu 1: Davranışsal ve Proaktif Veri İşleme
Bu proje kapsamında kurgulanan makine öğrenmesi modeli, müşterinin batık kategorisine düşmesini beklemeden, ticari reflekslerini aylar öncesinden analiz eden "davranışsal" bir mimariye sahiptir. Model;
*   **Nakit Akışı Sıkıntısı:** POS cirosundaki periyodik düşüş oranlarını,
*   **Likidite Darboğazı:** KMH (Kredili Mevduat Hesabı) limit doluluk ve kullanım agresifliğini,
*   **Piyasa İtibarı:** Karşılıksız çek yazdırma frekansını
anlık olarak izler. Bu sayede şube müdürüne, hasar büyümeden kredileri daraltma ve tahsilata başlama imkanı sunarak anapara zararını minimize eder.

### Çözüm Vizyonu 2: P&L Odaklı "Esnek Risk Ayarı"
Bu projeyi standart makine öğrenmesi algoritmalarından ayıran en büyük özellik, sistemin içine entegre edilen **Esnek Risk Ayarı (Class Weight)** kurgusudur. 
*   Modelde Tip 1 Hata (Fırsat Maliyeti / Müşteri Kaçırma) ile Tip 2 Hata (Anapara Zararı) için belirlenen ceza oranları piyasanın durumuna göre değiştirilebilir.
*   **Kriz Dönemlerinde:** Banka bu ayarı sıkılaştırarak defansa çekilebilir ve anapara korumasını maksimize eder.
*   **Büyüme Dönemlerinde:** Piyasa canlandığında ise bu ayar esnetilerek musluklar açılır, büyüme ve pazar payı desteklenir.

**Sonuç:** Bu proje ile analitik modelleme; sadece koddan ibaret statik bir araç olmaktan çıkarılmış, şubenin kâr-zarar (P&L) stratejisine ve piyasa döngülerine entegre edilmiş bir ürün yönetimi vizyonuyla kurgulanmıştır.
