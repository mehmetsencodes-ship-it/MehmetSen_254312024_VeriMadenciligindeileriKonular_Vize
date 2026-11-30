# Kredi kartı temerrüdü ve olağandışı ödeme davranışı (· Proje 1)
Video Linki: https://drive.google.com/file/d/1wnUPTszyV60AWXYiaad8zDkxWbLLpzCx/view?usp=drive_link

> · Veri Madenciliğinde İleri Konular · 2026–2027 Güz · Üsküdar Üniversitesi
> Bu dosya grubun GitHub deposunun ana sayfasıdır.

## Grup

| Üye | Öğrenci no |
|---|---|
| Mehmet Şen | 254312024 |

- **Grup adı:** MehmetSen (tek kişilik grup)
- **GitHub deposu:** https://github.com/mehmetsencodes-ship-it/MehmetSen_254312024_VeriMadenciligindeileriKonular_Vize
- **İletişim sorumlusu:** Mehmet Şen
- **Grup tipi:** 1–3 kişi (tek kişi) → Bölüm 1, 2 ve 3 (ek paketler kapsam dışı)

## Teslim ve sunum

- **Teslim:** Yalnızca bu GitHub deposuna yapılır (STIX'e ayrıca yükleme yok). Teslim defteri `proje1/254312024_Proje1_MehmetSen.ipynb`; teslim zamanı olarak son commit zamanı esas alınır.
- **Sunum videosu (Google Drive):** *(video bağlantısı buraya eklenecek)* — paylaşım ayarı "Bağlantıya sahip olan herkes görüntüleyebilir" yapılacak. Tek kişilik grup olduğum için videoda bütün bölümleri (1.1–3.4) ben anlatıyorum.

## Soru

UCI "Default of Credit Card Clients" verisinde bir kart sahibinin son altı aylık fatura ve ödeme geçmişinden bir sonraki ay temerrüde düşüp düşmeyeceği, banka tahsilat ekibinin hangi müşterileri erken arayacağına karar verebileceği kadar dürüst biçimde öngörülebilir mi?

## Veri

| | |
|---|---|
| **Veri kümesi** | Default of Credit Card Clients |
| **Kaynak** | https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients (DOI: 10.24432/C55S3H) |
| **Lisans** | CC BY 4.0 |
| **Boyut** | 30.000 satır × 24 öznitelik (+ ID) |
| **Hedef değişken** | `temerrut` — bir sonraki ay (Ekim 2005) ödeme temerrüdü (1 = var, 0 = yok); %22,1 pozitif |

**Verinin indirilmesi:** Veri bu depoda yoktur. Defterdeki "Veriyi yükleme" hücresi `veri/` klasöründe `default of credit card clients.xls` dosyasını arar; bulamazsa UCI'nin zip dosyasını otomatik indirip açar. Colab'da ek bir işlem gerekmez; yerelde dosyayı `veri/` klasörüne koymak da yeterlidir.

## Depo yapısı

```
.
├── README.md
├── proje1/
│   └── 254312024_Proje1_MehmetSen.ipynb   # teslim defteri (kod + çıktı + yorumlar)
├── veri/                                   # veri buraya iner (depoya konmaz)
│   └── default of credit card clients.xls
└── weka/                                    # defterin ürettiği ARFF dosyaları
    ├── kredi_temiz.arff                      # ZeroR / J48 için
    └── kredi_birliktelik.arff               # Apriori için
```

## Çalıştırma

1. Defteri açın: `proje1/254312024_Proje1_MehmetSen.ipynb` (Colab'da **Dosya → Not defterini yükle**, ya da yerelde Jupyter).
2. Veri yukarıdaki adımla otomatik iner.
3. **Çalışma Zamanı → Tümünü çalıştır** (Jupyter'de *Kernel → Restart & Run All*). Kütüphane sürümleri ilk hücrede yazdırılır; tohum (SEED = 42) sabittir. Baştan sona ≈4 dakikada hatasız çalışır.
4. Weka kontrolü: Weka kuruluysa (`weka.jar` bulunursa) ZeroR, J48 ve Apriori defterden canlı çalışır; kurulu değilse (ör. Colab) bu defterin son çalıştırmasından kaydedilmiş Weka çıktıları gösterilir. ARFF dosyaları `weka/` klasörüne yazılır, Weka arayüzünden de açılabilir.

**Ortam:** Python 3.13 (Anaconda), numpy, pandas, scikit-learn 1.9, scipy, statsmodels, matplotlib, mlxtend, xlrd. Weka 3.8.7.

## Sonuç özeti

### Proje 1 (vize)
- **Baseline (DummyClassifier):** AP = 0,221 · AUC = 0,500 (doğruluk 0,779).
- **En iyi model:** Gradyan artırma (HistGradientBoosting) · AP = 0,560 ± 0,011 · AUC = 0,783 ± 0,007 (5×5 tekrarlı katmanlı ÇD).
- **Sızıntı deneyi:** Gerçek veride ön işlemeyi yanlış yerde yapmanın etkisi ölçülemeyecek kadar küçük (AUC farkı ≤ 0,001); kontrollü deneyde (300 satır, 2000 gürültü sütunu) yanlış kurulum AUC'yi 0,55 → 0,88'e çıkarıyor. ID sütununun bütün veride hedef kodlanması AUC'yi 0,50 → 1,00 yapıyor.
- **İstatistiksel test:** En iyi iki model (gradyan artırma vs rastgele orman) McNemar p = 0,17 ve 5×2cv t-testi p = 0,54; fark anlamlı değil.
- **Önemli bulgular:** (1) Temerrüdü neredeyse tek başına ödeme gecikme geçmişi (`PAY_*`) belirliyor — karar ağacı kökü, permütasyon önemi (PAY_1 baskın) ve birliktelik kuralları aynı şeyi söylüyor. (2) Eğitimin etkisi büyük ölçüde limit üzerinden dolaylı (karıştırıcı). (3) Weka ZeroR / J48 / Apriori sonuçları Python ile tutarlı (Apriori kuralları birebir aynı).

### Proje 2 (final)
- Henüz başlanmadı. Proje 1'in çıktıları (`proje1/` içinde üretilen `p1_temiz_veri.csv`, `p1_hat.joblib`, `p1_protokol.json`) Proje 2'ye girdi olacaktır. Konunun Proje 2'de öne çıkan bölümü: aykırı gözlem tespiti.

## Katkı beyanı

| Üye | Çalıştığı alt başlıklar ve işler | Sunumda anlattığı alt başlık |
|---|---|---|
| Mehmet Şen | Bölüm 1–3'ün tamamı (1.1–3.4): kod, analiz, yorum, varsayım defteri, Weka kontrolleri ve sunum hazırlığı. | Tamamı |

## Yapay zekâ beyanı

Yapay zekâ asistanı kod iskeleti, hata ayıklama, Weka komutları ve yorum metinlerinin taslağı için kullanıldı; kod yerel olarak çalıştırılıp çıktılar ve yorumlar gözden geçirildi. Ayrıntı defterin "Yapay zekâ beyanı" bölümündedir.

## Kaynaklar

- Yeh, I-C. ve Lien, C-H. (2009). *Expert Systems with Applications*, 36(2), 2473–2480. · UCI veri kümesi (CC BY 4.0).
- Kaufman vd. (2012), *ACM TKDD* 6(4); Dietterich (1998), *Neural Computation* 10(7); Wu, Chen ve Han (2010), *DMKD* 21(3).
