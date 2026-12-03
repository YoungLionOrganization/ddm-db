# Repo hedefleri ve kabul ölçütleri

Kalıcı sayfalar, katalog, işlem, recovery, indeks, sorgu dili ve yürütme motorunun sahibidir.

## 1. Sayfa ve katalog

Ekleme, güncelleme ve silmeden sonra dosya yeniden açılır. Birincil indeks taraması ile tam tarama aynı kayıtları verir.

Durum: planlandı.

## 2. Transaction ve recovery

WAL yazımı, flush ve checkpoint sınırlarında kesinti uygulanır. Dayanıklılık sözleşmesine göre onaylanan işlemler geri gelir. İkincil indeks ile tablo tutarlıdır.

Durum: planlandı.

## 3. Sorgu ve motorlar

Aynı veri üzerinde indeksli ve taramalı planlar karşılaştırılır. MVCC snapshot görünürlüğü ve şema değişimleri eşzamanlı oturumlarla doğrulanır.

Durum: planlandı.

## Teslim kaydı

Her aşamanın sonuna kullanılan spec sürümünü, test vaka kimliklerini, sonuç bağlantısını ve açık kalan uyumsuzlukları ekle. Bir sonraki aşama önceki sözleşmeye bağımlıysa bu bağımlılığı PR içinde göster.
