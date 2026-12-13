# Hak sahipleri araması: statik veri

Bu klasör. `../index.html` sayfasının **hak sahibi** ve **paket** aramaları için kullandığı JSON parçalarıdır (sunucu gerekmez).
Dosya yolu ve "hepsi" aramaları Hugging Face'teki SQLite veritabanını okur.

- Kaynak: Özgür Yapay Zeka hak sahipleri listesi (v3 ve v4 kaynakları: Debian + düzeltme eki. AFP. mathlib4. Metamath. Gutenberg.
  Standard Ebooks. OPUS. mevzuat. RG. Common Voice. laravel-docs. crates. PyPI. PHP. TS git). Liste kaynakların beyanını yansıtır;
  hak sahipliğinin doğrulandığı anlamına gelmez. E-posta adresleri çıkarılmıştır.
- Hak sahibi: 135.852 farklı metin; paket: 117.603 paket. Her biri için ilk 50 satır.
- Biçim ve normalleştirme kuralları: `meta.json`. Üretici: açık depoda `araclar/hak_sahipleri_statik.py` (özgün yeri
  `yayin_hak_sahipleri/statik_uret.py`); aynı veritabanından bayt bayt aynı dosyalar üretir. Özetler: `SHA256SUMS`.
- Tüm liste (Vikimedia dahil): Hugging Face veri kümesi `ooguz/ozgur-yz-veri`. `hak_sahipleri/hak_sahipleri.tsv.zst`.
