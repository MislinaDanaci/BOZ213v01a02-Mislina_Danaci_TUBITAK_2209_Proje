# Mislina_Danaci_TUBITAK_Proje
[![Proje Videosu](https://img.youtube.com/vi/RPFZHS27wiw/hqdefault.jpg)](https://www.youtube.com/watch?v=RPFZHS27wiw)

# Ders Planlarını Maarif Modele Göre İnceleyen Yardımcı Program

Ders planlarını Maarif Modeli'ne göre inceleyen ve otomatik puana ne kadar güvenilebileceğini ölçen bir Python prototipi.

> **Durum: prototip.** Örnek (sentetik) verilerle çalışır. Gerçek öğrenci planı kullanılmamıştır.

## Amaç

BÖTE öğrencileri dönem boyunca öğretim ilke ve yöntemleri dersinde ders planı yazıyor. Yaklaşık 20 öğrenci ve 14 haftalık plan, toplamda yaklaşık 280 plan demek. Öğretim elemanının bunları tek tek okuması çok zaman alıyor.

Bu program bir planı bölümlerine ayırır, ölçütlere göre puanlar ve sorun olabilecek bölümü öğretim elemanına gösterir. Plan yazmaz, düzeltme önermez. Karar öğretim elemanında kalır.

## Asıl soru

Programın verdiği puana ne kadar güvenebiliriz? Bunu, aynı planları öğretim elemanlarının puanlarıyla karşılaştırarak ölçeceğiz.

## Nasıl çalışır?

1. Plan eklenir (dosya, zip veya yapıştırma).
2. Program planı bölümlerine ayırır. Başlıkları regex ve anahtar sözcüklerle tanır; kural tabanlı motor her ölçütte ilgili bölümlere bakar.
3. Plan üç yolla puanlanır: kurallarla, Gemini ile ve kendi bilgisayarımızda çalışan açık kaynaklı bir modelle (bu model henüz denenmedi).
4. Sonucu değişebilen modeller aynı planı üç kez puanlar. Puanlar dalgalanıyorsa, ayrışıyorsa veya bir ölçütte uzmanla uyum düşükse plan öğretim elemanına yönlendirilir. (Prototipte uzman puanları simülasyondur.)

## Şu an neler var?

- Çalışan arayüz
- 24 örnek plan ve örnek uzman puanı (simülasyon)
- Uyum haritası (ICC ve kappa)
- Düzenlenebilir ölçüt dosyası (`rubrik.json`)
- HTML rapor

**Planlanan:** ölçütlerin Maarif programına göre yazılması, öğretim elemanı puanlamasıyla karşılaştırma ve kullanıcı denemesi.


## Araştırma yöntemi

Tasarım tabanlı araştırma. Program üç kısa turda geliştirilir. Her turda öğretim elemanlarıyla deneme yapılır ve program düzeltilir.

## Notlar

- Ölçütler şu an örnektir. Maarif programına göre yeniden yazılacak.
- Gemini kullanılırsa plan metni Google'a gönderilir. Gerçek öğrenci planı için etik kurul izni gerekir.
- Yapay zekâ kullanımı: Kod, rubrik ve örnek veri yazmada Claude ve Gemini'dan yararlanıldı, kod çalıştırılıp metinler gözden geçirildi.

## Modüller
- **Plan Okuma:** TXT, MD, PDF, DOCX ve zip dosyalarını okur. Klasördeki dosyaları bir generator (yield) ile sırayla verir.
- **Analiz:** Planı bölümlerine ayırır.
- **Motorlar:** Planı puanlar.
- **İstatistik:** Uyumu (ICC, kappa) hesaplar.
- **Rapor:** HTML ve CSV çıktısı üretir.
- **Hata Yönetimi:** ValueError'dan türeyen RubrikHatasi ile rubrik hatalarını bildirir.

## Polymorphism
Motor ana sınıfı ortak puanla metodunu tanımlar. Kural tabanlı, Gemini ve yerel model sınıfları bu metodu kendine göre yeniden yazar. Program hangi motorla çalıştığını bilmeden aynı metodu çağırır.
