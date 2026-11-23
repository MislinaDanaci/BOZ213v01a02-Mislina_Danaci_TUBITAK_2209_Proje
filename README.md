# Mislina_Danaci_TUBITAK_Proje
[![Proje Videosu](https://img.youtube.com/vi/RPFZHS27wiw/hqdefault.jpg)](https://www.youtube.com/watch?v=RPFZHS27wiw)



Ders Planı Asistanı

Maarif Modeli'ne göre yazılmış ders planlarını inceleyen ve otomatik puana ne kadar güvenilebileceğini ölçen bir Python prototipi.

Durum: prototip (v0.3). Örnek (uydurma) verilerle çalışır. Ölçütler henüz Maarif programına göre değil, örnek ölçütlerdir. Gerçek öğrenci planıyla denenmemiştir.

İçindekiler
Bu proje ne?
Neden?
Nasıl çalışıyor?
Neler gerçek, neler simülasyon?
Kurulum ve çalıştırma
Gemini API anahtarı ve güvenlik
Dosya yapısı
Ölçütler (rubrik.json)
Güven kuralı
Araştırma tasarımı
Yol haritası
Sınırlılıklar
Etik ve veri
Yapay zekâ kullanımı
Kaynaklar
Bu proje ne?

BÖTE öğrencileri dönem boyunca [Öğretim İlke ve Yöntemleri] dersinde ders planı yazıyor. Yaklaşık 20 öğrenci ve 14 haftalık plan, toplamda yaklaşık 280 plan demek. Öğretim elemanının bunları tek tek okuması çok zaman alıyor.

Bu program bir planı bölümlerine ayırır, ölçütlere göre puanlar ve planın hangi bölümünde sorun olabileceğini öğretim elemanına gösterir. Program planı yazmaz ve düzeltme önermez. Karar öğretim elemanında kalır.

Çalışmanın asıl sorusu şudur: Programın puanlarına ne kadar güvenilebilir? Bunu, aynı planları öğretim elemanlarının puanlarıyla karşılaştırarak ölçeceğiz.

Neden?
Maarif Modeli ile öğretim programlarında kazanım yaklaşımının yerini öğrenme çıktısı, süreç bileşenleri ve öğrenme kanıtı gibi bölümler almıştır [9]. Bilişim Teknolojileri ve Yazılım dersinin 5-6. sınıf programı da bu yapıdadır [3, 4].
Adayların bu yeni yapıyı planlarına aktarmakta zorlanıp zorlanmadığı bilinmiyor. Bu, çalışmanın ilk aşamasında öğretim elemanlarıyla görüşülerek öğrenilecek.
Büyük dil modelleri ders planlarını puanlamak için kullanılabilir gibi görünüyor. Ancak aynı plan tekrar puanlandığında sonucun ne kadar değiştiği ve uzman puanlarıyla uyumu, Maarif programı bağlamında yapılan literatür taramamızda bir çalışmada incelenmiş olarak bulunamadı. Tarama [tarih] tarihinde yenilenecek.
Nasıl çalışıyor?
evet
hayır veya doğrulanmadı
Ders planı.txt .docx .pdf .zip
Yerel analizbölümleri ayırır
Puanlama
Kural motoru(taban çizgisi)
Gemini(isteğe bağlı)
Yerel açık model(denenmedi)
Aynı plan 3 kez puanlanırayrışma ve dalgalanmaölçülür
Bu ölçütte uzmanlayeterli uyum var mı?
Ölçüt için ipucu gösterilir
Öğretim elemanınayönlendirilir

Arayüzde beş şey yapılabilir:

Plan eklenir (dosya, zip, klasör, yapıştırma veya doğrudan yazma).
Yerel analiz sekmesi, plan yazıldıkça başlıkları ve kazanım cümlelerini canlı gösterir. Bu sekme internet gerektirmez.
Puan ve geri bildirim sekmesi, ölçüt başına puanı ve ipucunu gösterir. Programın emin olmadığı ölçütte "öğretim elemanına sor" yazar.
Uyum haritası sekmesi, uzman puanı yüklendiğinde her ölçüt için uzman-program uyumunu gösterir.
Rubrik sekmesinde ölçütler düzenlenir. Gemini'ye giden istem de bu ölçütlerden otomatik üretilir.
Neler gerçek, neler simülasyon?
Bileşen	Durum
Yerel analiz (başlık ayırma, kazanım fiili, kaba göstergeler)	Çalışıyor. Kural tabanlı ve kaba.
Kural motoru	Çalışıyor. Büyük dil modeli değildir, taban çizgisidir.
Gemini bağlayıcısı	Gerçek servisle bir çağrı başarıyla alındı. Sistematik test yapılmadı.
Yerel açık model (Ollama) bağlayıcısı	Yazıldı, denenmedi.
Uyum hesapları (ICC(2,1), ağırlıklı kappa, r)	Elle yazıldı, örnek veriyle çalıştı. Bir istatistik paketiyle çapraz doğrulama yapılacak.
Örnek planlar ve örnek uzman puanları	Simülasyon (24 plan). Uyum haritasındaki örüntü bulgu değildir.
Ölçütler	Örnek. Maarif programına göre yeniden yazılacak.
Kurulum ve çalıştırma

Gerekenler: Python 3.8 veya üstü. Arayüz için tkinter (Python ile gelir, IDLE'ı açabiliyorsanız vardır). Ek kurulum gerekmez. İsteğe bağlı: pypdf (PDF okuma), python-docx (DOCX okuma).

bash
git clone https://github.com/[kullanıcı-adı]/ders-plani-asistani.git
cd ders-plani-asistani
python ders_plani_asistani_arayuz.py

IDLE kullanıyorsanız ders_plani_asistani_arayuz.py dosyasını açıp F5'e basın.

İlk deneme (internet gerekmez):

Sol panelde Örnek veriyi yükle'ye basın. 24 örnek plan ve örnek uzman puanı yüklenir.
Tümünü analiz et + uyum haritası'na basın.
sekmede plan bazlı geri bildirimi, 4. sekmede uyum haritasını görün.
Bir planı seçip 1. sekmede kazanım cümlesini değiştirin (ör. "bilir" yerine "toplayabilir" yazın), 2. sekmede fiil düzeyinin canlı değiştiğini görün.
HTML rapor kaydet ile raporu alın.

Komut satırı demosu:

bash
python ders_plani_asistani_prototip.py
Gemini API anahtarı ve güvenlik

Gemini kullanmak istenirse motor listesinden Kural + Gemini API (bulut) seçilir.

Anahtarı arayüzdeki Gemini API anahtarı kutusuna yapıştırın. Anahtar dosyaya yazılmaz.
Alternatif olarak GEMINI_API_KEY ortam değişkenini kullanın.
Anahtarı koda, README'ye veya GitHub'a koymayın. Depoya göndermeden önce ders_plani_asistani_prototip.py içindeki GEMINI_API_ANAHTARI değerinin boş ("") olduğunu kontrol edin.
Gemini seçilirse plan metni Google'a gönderilir. Gerçek öğrenci planları için etik kurul izni, gönüllü onam ve anonimleştirme gerekir.
Model adları değişebilir. "Gemini model" kutusuna Google AI Studio'daki güncel adı yazın.
Dosya yapısı
ders-plani-asistani/
├─ ders_plani_asistani_arayuz.py     pencere (bunu çalıştırın)
├─ ders_plani_asistani_prototip.py   çekirdek: analiz, puanlama, uyum, rapor
├─ rubrik.json                       ölçütler (düzenlenebilir)
├─ ornek_veri/
│  ├─ ornek_planlar/                 plan_01.txt ... plan_24.txt (uydurma)
│  └─ uzman_puanlari_ORNEK.csv       örnek uzman puanları (simülasyon)
├─ ornek_cikti/                      hazır örnek rapor (simülasyon)
├─ README.md
└─ .gitignore
Ölçütler (rubrik.json)

Ölçütler koda gömülü değildir, rubrik.json dosyasındadır. Hem kullanıcı hem Gemini istemi bu dosyadan beslenir. Arayüzde 5. sekmeden düzenlenebilir.

Şu anki örnek ölçütler (Maarif programına göre değiştirilecek):

Ölçüt	Sorduğu soru
Kazanım niteliği	Kazanımlar gözlenebilir davranışla mı yazılmış?
Kazanım-etkinlik uyumu	Etkinlik kazanımdaki davranışı yaptırıyor mu?
Ölçme-değerlendirme uyumu	Ölçme kazanımları yokluyor mu?
Yöntem-teknik uygunluğu	Yöntem kazanıma ve sınıfa uygun mu?
Materyal-teknoloji kullanımı	Materyalin amacı ve kullanım anı açık mı?
Plan bütünlüğü	Temel başlıklar var mı?

Maarif sürümünde ölçütler resmî programın ögelerine (öğrenme çıktısı, süreç bileşenleri, öğrenme kanıtı, farklılaştırma, programlar arası bileşenler) dayandırılacak ve danışman ile uzman görüşüyle doğrulanacak.

Güven kuralı

Programın amacı her ölçütte yorum yapmak değildir. Bir ölçütte program ile öğretim elemanı yeterince örtüşmüyorsa program o ölçütte yorum yapmaz ve planı öğretim elemanına bırakır.

Aynı plan üç kez puanlanır. Sonuç çok değişiyorsa plan işaretlenir.
Birden fazla puanlayıcı varsa birbirlerinden çok farklı puan verdiklerinde plan işaretlenir.
Uzman puanı yüklendiğinde her ölçüt için ICC(2,1), ağırlıklı kappa ve r hesaplanır.
Şu anki geçici eşikler: program-uzman ICC ≥ 0,60 ve uzman-uzman ICC ≥ 0,50. Bu eşikler alanyazından türetilmedi, danışmanla belirlenecek.
Uzman verisi yoksa hiçbir ölçüt "doğrulanmış" sayılmaz.

Uyum yorumu için Koo ve Li (2016) kullanılacaktır [7].

Araştırma tasarımı

Çalışma tasarım tabanlı araştırma olarak yürütülür [8]. Program kısa turlarda geliştirilir, her turun sonunda öğrenilenler yazılır.

Araştırma soruları

Bir ders planı Maarif programına göre hangi ölçütlerle değerlendirilebilir?
Programın kendi metnini modele vermek, modelin puanlarını öğretim elemanı puanlarına yaklaştırıyor mu?
Aynı plan birkaç kez puanlandığında sonuç ne kadar değişiyor?
Kendi bilgisayarımda çalışan model ile Gemini arasında uyum, süre ve maliyet bakımından ne fark var?
Öğretim elemanları programı nasıl kullanıyor ve neyin değişmesini istiyor?
Tur	Ne yapılacak?	Ne toplanacak?
Hazırlık (1-3. ay)	Programı inceleme, 2-3 öğretim elemanıyla görüşme, ölçütleri yazma	Görüşme notları, ölçüt listesi
Tur 1 (4-6. ay)	24 örnek plan iki öğretim elemanınca puanlanır, programla karşılaştırılır	ICC, kappa, tekrar puanlama farkı
Tur 2 (7. ay)	Düzeltilmiş sürüm 3-5 kullanıcıyla denenir	Gözlem, görüşme, harcanan süre
Tur 3 (8. ay)	Son sürüm, sonuçların toparlanması	Sonuç raporu, tasarım ilkeleri
Yazım (9. ay)	Rapor ve makale taslağı	Rapor

Veri: İlk turda araştırmacının hazırladığı ve yapay zekâya yazdırılan örnek planlar kullanılır. Gerçek öğrenci planı için etik kurul izni ve öğrenci onayı alınacaktır.

Değişkenler: Bağımsız: puanlama yolu (kurallar, kendi bilgisayarımdaki model, Gemini) ve modele programın metninin verilip verilmemesi. Bağımlı: program-uzman uyumu, aynı planın üç puanı arasındaki fark, süre ve maliyet.

Yol haritası
[ ] Ölçütleri Maarif programına göre yeniden yazma (danışman ve uzman görüşüyle)
[ ] Program katmanı: BTY 5-6. sınıf programından öğrenme çıktısı, süreç bileşeni ve kod verisi
[ ] Kod geçerliliği kontrolü (planda yazılan çıktı ve bileşen kodları programda var mı?)
[ ] Süreç bileşeni kapsama kontrolü
[ ] Bağlam kartı (süre, cihaz ve internet durumu, sınıf düzeyi)
[ ] Gerekçelerdeki plan alıntılarının doğrulanması
[ ] Kullanım kaydı (hangi ipucu görüldü, plan sonra nasıl değişti)
[ ] ICC ve kappa hesaplarının bir istatistik paketiyle çapraz doğrulanması
[ ] Yerel açık model bağlayıcısının denenmesi
Sınırlılıklar
Çalışma yalnızca yazılı ders planına bakar. Dersin uygulanışını ölçmez.
Örneklem küçük olacaktır. Sonuçlar genellenmez.
Kural motoru anahtar sözcüklere ve başlıklara bakar. Anlamı anlamaz.
Planlar Başlık: içerik biçiminde veya başlıkları ayrı satırda yazılmalıdır. Karmaşık tablolu PDF'lerde başlıklar bulunamayabilir.
Büyük dil modelleri zamanla değişebilir. Kullanılan model adı, sürümü ve tarih kaydedilir.
MEB öğretim programı güncellenebilir. Programın sürümü ve tarihi kaydedilir.
Etik ve veri
Bu depodaki bütün planlar ve uzman puanları uydurmadır. Gerçek öğrenci planı veya kişisel veri yoktur.
Gerçek öğrenci planları bu depoya konmaz.
Gerçek planlarla çalışmadan önce etik kurul izni ve gönüllü onam alınacaktır.
Yapay zekâ kullanımı

 Bu projenin kodu ve belgeleri hazırlanırken yapay zekâ asistanlarından (Claude, Gemini) yararlanılmıştır. Kod çalıştırılıp denenmiş, metinler gözden geçirilmiştir. Kaynakçadaki her kaynak, makalenin kendi sayfasından kontrol edilmiştir.

Kaynaklar

[1] Aksoy, S. H. ve Barak, Y. (2025). Türkiye Yüzyılı Maarif Modeli Türkçe Dersi Öğretim Programının Yenilenmiş Bloom Taksonomisi ile SAMR Modeline Göre İncelenmesi ve Bir Etkinlik Örneği. Uluslararası Filoloji Bengü, 5(2), 373-400. https://doi.org/10.62605/ufb.1727588

[2] Almatrafi, O. ve Johri, A. (2025). Leveraging generative AI for course learning outcome categorization using Bloom's taxonomy. Computers and Education: Artificial Intelligence, 8, 100404. https://doi.org/10.1016/j.caeai.2025.100404

[3] Millî Eğitim Bakanlığı. (2026). Bilişim Teknolojileri ve Yazılım Dersi 5. Sınıf Öğretmen Kılavuz Kitabı. Türkiye Yüzyılı Maarif Modeli. [Sayfa adresi]. Son erişim tarihi: [gün ay yıl].

[4] Millî Eğitim Bakanlığı. (2026). Bilişim Teknolojileri ve Yazılım Dersi 6. Sınıf Öğretmen Kılavuz Kitabı. Türkiye Yüzyılı Maarif Modeli. [Sayfa adresi]. Son erişim tarihi: [gün ay yıl].

[5] Cücü, H. ve Çimşir, S. (2026). Türkiye Yüzyılı Maarif Modeli Hayat Bilgisi Dersi Öğretim Programı Öğrenme Çıktılarının Analizi. İstanbul Eğitim Dergisi, (4), 79-109. https://doi.org/10.71270/istanbulegitim.istj.1916168

[6] Gültekin, A., Diri, S. ve Özcan, M. (2026). An LLM-assisted decision-support system for semantic analysis of Bloom's Taxonomy-aligned learning outcomes. Information Processing & Management, 63(8). https://doi.org/10.1016/j.ipm.2026.104911

[7] Koo, T. K. ve Li, M. Y. (2016). A guideline of selecting and reporting intraclass correlation coefficients for reliability research. Journal of Chiropractic Medicine, 15(2), 155-163. https://doi.org/10.1016/j.jcm.2016.02.012

[8] McKenney, S. ve Reeves, T. C. (2018). Conducting educational design research (2. bs.). Routledge.

[9] Millî Eğitim Bakanlığı. (2025). Öğretim Programları Ortak Metni. Türkiye Yüzyılı Maarif Modeli. [Sayfa adresi]. Son erişim tarihi: [gün ay yıl].

[10] Özel, H., Candan-Helvacı, S. ve Aydın, A. (2025). Türkiye Yüzyılı Maarif Modeli Ortaokul Fen Bilimleri Dersi Öğretim Programı Öğrenme Çıktılarının Yenilenmiş Bloom Taksonomisine Göre İncelenmesi. Millî Eğitim, 54(1), 625-660. https://doi.org/10.37669/milliegitim.1704976

İlgili çalışma (başvuruda yer almayan): Yılmaz, H. İ. (2026). Öğretmenler için yapay zekaya dirençli değerlendirme becerisi geliştirme programı önerisi [Yüksek lisans tezi]. Trabzon Üniversitesi, Lisansüstü Eğitim Enstitüsü. Bu tez, BÖTE alanında bir ölçme-değerlendirme programının tasarlanıp uygulandığı ve etkililiğinin incelendiği bir yüksek lisans çalışmasıdır. Rubriği 10 akademisyenin ön değerlendirmesine sunmuş, puanlamayı iki uzmanla yapmış ve değerlendiriciler arası güvenirliği 0,90'ın üzerinde bildirmiştir.
