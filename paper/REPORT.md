# Paper trading — BIST 30 long meta-labeling overlay

Son işlem günü: **2026-12-17** · başlangıç 2026-09-25 · sanal sermaye 1,000,000 TL · komisyon 10 bps + kayma 5 bps / yön

| Portföy | Değer (TL) | Getiri | Sharpe (≥20 gün) | Max DD |
|---|---|---|---|---|
| Sistem | 906,869 | -9.31% | -3.20 | -9.6% |
| Buy&Hold (eşit ağırlık) | 845,682 | -15.43% | -2.56 | -17.0% |
| XU030 endeksi | 859,822 | -14.02% | -2.32 | -16.2% |

Sistemin yatırım oranı: 61% · nakit 352,793 TL · 59 gün

## Bugünkü kararlar

| Hisse | Kapanış | Maruziyet | Vol tavanı | Yeni olay | m | P(Y=1) | Aktif olay | Emir (lot) | Not |
|---|---|---|---|---|---|---|---|---|---|
| AEFES | 15.20 | 0.405 | 0.966 |  |  |  | 1 | 137 |  |
| AKBNK | 57.00 | 0.330 | 1.000 | evet | 0.330 | 0.520 | 1 | -369 |  |
| ASELS | 346.50 | 0.887 | 0.887 |  |  |  | 0 | 0 |  |
| ASTOR | 157.40 | 0.641 | 0.641 | evet |  | 0.360 | 2 | 0 | conformal ısınma |
| BIMAS | 392.25 | 0.000 | 0.955 | evet | 0.000 | 0.200 | 1 | -78 |  |
| EKGYO | 14.84 | 1.000 | 1.000 |  |  |  | 0 | 1391 |  |
| ENKAI | 77.90 | 0.672 | 0.921 | evet | 0.737 | 0.560 | 2 | 0 |  |
| EREGL | 29.90 | 0.751 | 0.751 |  |  |  | 0 | 27 |  |
| FROTO | 61.65 | 0.564 | 0.969 |  |  |  | 1 | 0 |  |
| GARAN | 138.70 | 1.000 | 1.000 |  |  |  | 0 | 0 |  |
| GUBRF | 264.75 | 0.825 | 0.825 |  |  |  | 0 | 0 |  |
| ISCTR | 11.07 | 1.000 | 1.000 |  |  |  | 0 | 0 |  |
| KCHOL | 179.60 | 1.000 | 1.000 |  |  |  | 0 | 0 |  |
| KRDMD | 34.80 | 0.544 | 0.977 |  |  |  | 1 | 41 |  |
| MGROS | 414.00 | 0.498 | 0.982 |  |  |  | 1 | 0 |  |
| PETKM | 14.67 | 0.613 | 0.845 | evet | 0.725 | 0.586 | 1 | 237 |  |
| PGSUS | 165.60 | 0.000 | 1.000 |  |  |  | 2 | 0 |  |
| SAHOL | 73.85 | 0.476 | 1.000 | evet | 0.476 | 0.538 | 1 | -220 |  |
| SASA | 1.25 | 0.928 | 0.928 |  |  |  | 1 | 0 |  |
| SISE | 30.40 | 0.481 | 0.890 | evet | 0.527 | 0.546 | 2 | -41 |  |
| TAVHL | 286.00 | 0.554 | 0.956 | evet | 0.580 | 0.572 | 1 | -17 |  |
| TCELL | 80.90 | 0.269 | 0.880 |  |  |  | 1 | 0 |  |
| THYAO | 331.00 | 0.467 | 1.000 |  |  |  | 1 | 0 |  |
| TOASO | 287.25 | 0.294 | 0.750 |  |  |  | 2 | 0 |  |
| TRALT | 34.04 | 0.840 | 0.840 |  |  |  | 0 | 22 |  |
| TRMET | 102.20 | 0.260 | 0.923 | evet | 0.291 | 0.521 | 3 | 0 |  |
| TTKOM | 41.58 | 0.172 | 0.854 |  |  |  | 1 | 0 |  |
| TUPRS | 328.25 | 0.626 | 0.841 | evet | 0.761 | 0.583 | 2 | 0 |  |
| VAKBN | 26.60 | 0.450 | 1.000 | evet | 0.452 | 0.535 | 2 | 35 |  |
| YKBNK | 31.02 | 0.448 | 1.000 |  |  |  | 1 | 0 |  |

## Bugünkü dolumlar (8)

- sistem TCELL: -53 lot @ 79.81 (maliyet 4 TL)
- sistem TOASO: -3 lot @ 279.36 (maliyet 1 TL)
- sistem TTKOM: -487 lot @ 41.34 (maliyet 20 TL)
- sistem YKBNK: -538 lot @ 30.80 (maliyet 17 TL)
- sistem BIMAS: +2 lot @ 384.19 (maliyet 1 TL)
- sistem ENKAI: +9 lot @ 76.39 (maliyet 1 TL)
- sistem FROTO: +16 lot @ 60.68 (maliyet 1 TL)
- sistem TRMET: +10 lot @ 99.65 (maliyet 1 TL)

_Sanal para; gerçek emir verilmez. Karar kuralları: `docs/preregistration/long_overlay.md`. Kilitli testte bu sistem 12 hissenin 9'unda B&H'nin gerisinde kaldı; bu çalışma ileriye dönük (görülmemiş veride) testtir._
