# BIL545-Proje
https://drive.google.com/file/d/1r_3Tv9kogOEDNgyd-oGR_U_kuhAEmvK5/view?usp=drivesdk
https://github.com/Gulbhr/BIL545-Proje
https://drive.google.com/file/d/1WKKM9puz5fCWXHrPgJyddu_pd76j9isI/view?usp=drivesdk
BIL545 Proje 1: Orman örtüsü türü sınıflandırması
Grup 12 · Veri Madenciliğinde İleri Konular · 2026–2027 Güz

Ad Soyad	Öğrenci no
Gulbahar Baylyyeva	254329901
Neşe Çetin	254312020
*Grup Adı NESELIBAHAR

Proje
Covertype veri kümesindeki coğrafi ve çevresel özelliklerden (yükselti, eğim, yaban alanı, toprak türü vb.) orman örtüsü türünü (7 sınıf) tahmin edebilir miyiz? Çalışma; veri künyesi, sızıntısız ön işleme, model karşılaştırması, veri küpü ve birliktelik kurallarını içerir.

Klasör yapısı
proje1/BIL545_Proje1.ipynb: Colab defteri (tüm yazılı cevaplar bunun içinde)
proje1/covertype_sample.arff: Weka için 10.000 kayıtlık örneklem
proje1/p1_ornek_veri.csv: aynı örneklem, CSV
proje1/BIL545_Proje1_sunum.pptx: sunum
proje1/BIL545_Proje1_sunum.mp4 ve .srt: sesli sunum videosu ve altyazısı
Nasıl çalıştırılır
Defteri Google Colab'da açın.
Çalışma Zamanı → Tümünü çalıştır deyin.
Veri ayrıca indirilmez; defter içinde sklearn.datasets.fetch_covtype ile indirilir.
Tohum (SEED) 42 olarak sabit; aynı örneklem ve bölmeler yeniden üretilir.

Veri
Kaynak: UCI Machine Learning Repository, Covertype (CC BY 4.0)
581.012 kayıt, 54 girdi özniteliği, 7 örtü türü; Colorado, Roosevelt National Forest
Modelleme için sınıf oranları korunarak 10.000 kayıtlık örneklem kullanıldı.
Ana bulgular
En iyi model Rastgele orman: dengeli doğruluk 0,582 ± 0,028 (macro-F1 0,631)
Yükselti, örtü türünü ayıran en güçlü sinyal
Sızıntı Pipeline ile önlendi; iç içe çapraz doğrulama ve McNemar testi uygulandı
Weka J48: %75,78 doğruluk (ZeroR %48,76)
Sınırlılıklar
10.000 kayıtlık örneklem, tek coğrafi bölge, bizim seçtiğimiz ayrıklaştırma eşikleri, tek bölmeye dayanan McNemar testi. Kurallar nedensellik değil birliktelik gösterir.

Katkılar
Gulbahar Baylyyeva
Neşe Çetin
Yapay zekâ kullanımı
[yapay zeka kodlama, yorum aşamasında kullanıldı.]

Kaynaklar
Kaufman vd. (2012), Leakage in data mining, ACM TKDD
Dietterich (1998), Approximate statistical tests…, Neural Computation
Wu, Chen ve Han (2010), Re-examination of interestingness measures…, DMKD
