# Kedi ve Köpek Sınıflandırma (PyTorch)

Aynı veri üzerinde dört yaklaşımı karşılaştıran ikili görüntü sınıflandırma çalışması: lojistik regresyon, sıfırdan eğitilen bir CNN ve ImageNet ön eğitimli ResNet18 ile MobileNetV2.

## Sonuçlar

| Model | Doğruluk | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| Lojistik regresyon | 0,545 | 0,543 | 0,578 | 0,560 |
| Özel CNN | 0,829 | 0,900 | 0,741 | 0,813 |
| ResNet18 | 0,981 | 0,992 | 0,969 | 0,981 |
| **MobileNetV2** | **0,990** | **0,993** | **0,986** | **0,990** |

*Test kümesi: 2.023 görsel (1.011 kedi, 1.012 köpek). Pozitif sınıf: köpek.*

Ham piksellerle çalışan lojistik regresyon şansa yakın kaldı. Ön eğitimli modeller ise 10 epoch'ta sıfırdan eğitilen CNN'in 15–16 puan üstüne çıktı.

![Karışıklık matrisleri](figures/confusion_matrix.png)

<details>
<summary>ROC ve eğitim eğrileri</summary>

![ROC eğrileri](figures/roc.png)
![Eğitim eğrileri](figures/egitim_egrileri.png)

</details>

## Yöntem

- **Veri:** 6.404 eğitim, 1.601 doğrulama, 2.023 test görseli; 224×224 boyut, ImageNet normalizasyonu
- **Veri artırma:** yatay çevirme, ±15° döndürme, renk değişimi
- **Hiperparametre araması:** öğrenme hızı {1e-3, 1e-4} × batch {32, 64}; seçilen: 1e-4 ve 32
- **Eğitim:** Adam, Cross Entropy, 10 epoch, sabit seed (42)

## Çalıştırma

```bash
pip install -r requirements.txt
jupyter notebook cat_dog_model.ipynb
```

1. Veri setini [Kaggle'dan](https://www.kaggle.com/datasets/tongpython/cat-and-dog) indirin (depoda yer almaz).
2. Defterdeki `VERI_DIZINI` değişkenini kendi klasörünüze göre değiştirin.
3. Hücreleri sırayla çalıştırın. GPU varsa otomatik kullanılır.

## Sınırlar

- Hiperparametreler yalnızca özel CNN üzerinde arandı, diğer modellere aynen uygulandı.
- Doğrulama görsellerine de eğitimdeki veri artırma uygulanıyor; bu yüzden doğrulama skoru biraz kötümser olabilir. Test kümesinde artırma yok.

## Yapay zekâ araçları

Geliştirme sürecinde yapay zekâ araçlarından fikir ve yapı desteği aldım. Modelleme, deneyler ve nihai düzenlemeler bana ait.
