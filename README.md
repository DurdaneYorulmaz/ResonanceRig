# Multi-Mode Resonance & FRF Visualizer

Çok modlu dinamik sistemlerin frekans yanıt fonksiyonunu (**FRF — Frequency Response Function**) hesaplayan ve sönümleme oranına göre rezonans davranışını 3 boyutlu yüzey ile 2 boyutlu süpürme (sweep) grafiğinde görselleştiren Python aracı.

## Özellikler

- **Çok Modlu FRF Hesaplama (`compute_frf`):** Birden fazla doğal frekans ($f_n$), sönümleme oranı ($\zeta$) ve modal kazanç için dinamik büyütme yanıtını hesaplar.
- **Frekans–Sönümleme Yüzeyi (`compute_damping_surface`):** Uyarım frekansı ve sönümleme oranı gridi üzerinden genlik yüzeyini üretir.
- **Baskın Mod Tespiti (`find_dominant_modes`):** `scipy.signal.find_peaks` kullanarak belirlenen çıkıntı (prominence) eşiğine göre rezonans tepe noktalarını bulur.
- **Çift Panelli Görselleştirme (`plot_resonance_dashboard`):** Koyu temalı figürde sol panelde **3D Mod & Sönümleme Yüzeyi**, sağ panelde ise işaretlenmiş mod etiketleriyle **Süpürme Yanıt Eğrisi** sunar.

## Gereksinimler

- Python 3.9+
- `numpy`
- `matplotlib`
- `scipy`

Kurulum için:

```bash
pip install numpy matplotlib scipy
```

## Kullanım

Kodun `compute_frf` fonksiyonunun ilk satırındaki metni temizledikten sonra betiği doğrudan çalıştırabilirsin:

```bash
python main.py
```

### Örnek Parametreler (`main`)

Varsayılan çalıştırmada:
- **Frekans aralığı:** `5.0 Hz` – `120.0 Hz` (`2301` nokta)
- **Doğal frekanslar (`natural_freqs_hz`):** `[24.5, 68.0, 104.0]` Hz
- **Sönümleme oranları (`damping_ratios`):** `[0.025, 0.018, 0.015]`
- **Modal kazançlar (`modal_gains`):** `[1.0, 0.55, 0.30]`
- **Ölçüm gürültüsü:** `rng = np.random.default_rng(42)` ile `sigma = 0.012` normal dağılımlı gürültü eklenir.

## Modül ve Fonksiyon Özeti

| Fonksiyon | Açıklama |
| :--- | :--- |
| `compute_frf(frequencies_hz, natural_freqs_hz, damping_ratios, modal_gains)` | Her mod için $r = f / f_n$ oranına göre genlik büyütmesini hesaplayıp toplar. |
| `compute_damping_surface(frequencies_hz, damping_grid, natural_freqs_hz, modal_gains)` | Frekans ve sönümleme matrisleri üzerinde 2B genlik yüzeyi oluşturur. |
| `find_dominant_modes(frequencies_hz, response, min_prominence_frac=0.05)` | Maksimum yanıtın belirli bir kesrine göre baskın tepe indekslerini döndürür. |
| `plot_resonance_dashboard(frequencies_hz, response, peaks, natural_freqs_hz, modal_gains)` | 3B yüzey grafiği ve 2B FRF tepe etiketli paneli çizer. |

## Lisans

Bu proje [MIT Lisansı](LICENSE) altında sunulmaktadır.
