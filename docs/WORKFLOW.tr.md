# NextMonitor · Bağımsız modül işletimi

[English](WORKFLOW.md) · [Türkçe](WORKFLOW.tr.md) · [Modül ana sayfası](../README.tr.md)

Önerilen işletim akışı. Bu deponun ana dalında NextMonitor belgeleri var; çalıştırılabilir bir hizmet denetleyicisi yok. Sağlık durumunu görmek kurma, başlatma, durdurma veya güncelleme yetkisi vermez.

![İş akışının aşamaları ve durma koşulu](../assets/workflow.tr.svg)

## Algoritma

1. **Modül kataloğunu oku.** Sabit modül kimliğini, kurulum durumunu, bağımlılıkları ve onaylı sürüm referansını al. Kurulum ve sağlık durumunu ayır.
2. **Yetkiyi ve sağlığı denetle.** Serviste ilgili NextRole kapsamını doğrula. Kurulu değil, durduruldu, çalışıyor, kısıtlı ve bilinmiyor durumlarını ayır.
3. **İstenen işlemi uygula.** Tam modülü, işlemi ve bağımlılık etkisini doğrula. Kurma, başlatma, durdurma ve güncellemeyi ayır. Yalnız o modül için işlem kilidi al.
4. **Sonucu doğrula.** Geçişte bekliyor durumunu göster. Yalnız hedef modül sağlık kontrolünü geçerse çalışıyor de. Bağımlılık yoksa etkilenen işlevi kısıtlı veya engelli işaretle.
5. **Sonucu ve geri dönüşü kaydet.** İşlemi yapanı, modülü, eylemi, sürümü ve sonucu kaydet; sırları ve ham veriyi günlüğe yazma. Hata olursa veriyi koru; incelenmiş tekrar veya geri alma yolu göster.

## Durma koşulları

Sağlık sorgusunun zaman aşımı modülün durduğu ya da kurulu olmadığı anlamına gelmez. Bu sinyalle tek başına kurma/başlatma yapma. Durdurma kalıcı hacimleri silmemeli veya başka modülleri sessizce durdurmamalıdır.

## Kabul ölçütleri (önerilen sınamalar)

- Yetki olmayan yaşam döngüsü isteği reddedilsin ve çalışır durum değişmesin.
- Kurgusal modülü durdur; ilgisiz modüller çalışmayı ve hedef modül verisi yeniden başlatmada kalmayı sürdürsün.
- Bilinmeyen sağlık durumu kurulum başlatmasın ve çalışıyor işareti vermesin.

Bu belgeleme değişikliğinde çalıştırma veya canlıya alma yapılmadı.

## Kaynak ve kapsam

- İncelenen `main` commit’i: `5725c1265b56827265ff1424aee717a2f268f18c`.
- [NextMonitor product scope](../README.md)
- [NextMonitor planning](https://github.com/human-centered-computing/nextroadmap/tree/main/NextMonitor)
- [NextRole](https://github.com/human-centered-computing/nextrole)
