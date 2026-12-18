# Paper trading — BIST 30 long meta-labeling overlay

Son işlem günü: **2026-12-18** · başlangıç 2026-09-25 · sanal sermaye 1,000,000 TL · komisyon 10 bps + kayma 5 bps / yön

| Portföy | Değer (TL) | Getiri | Sharpe (≥20 gün) | Max DD |
|---|---|---|---|---|
| Sistem | 911,972 | -8.80% | -2.97 | -9.6% |
| Buy&Hold (eşit ağırlık) | 852,494 | -14.75% | -2.40 | -17.0% |
| XU030 endeksi | 872,801 | -12.72% | -2.04 | -16.2% |

Sistemin yatırım oranı: 57% · nakit 396,646 TL · 60 gün

## Bugünkü kararlar

| Hisse | Kapanış | Maruziyet | Vol tavanı | Yeni olay | m | P(Y=1) | Aktif olay | Emir (lot) | Not |
|---|---|---|---|---|---|---|---|---|---|
| AEFES | 15.07 | 0.413 | 0.984 |  |  |  | 1 | 0 |  |
| AKBNK | 57.05 | 0.330 | 1.000 |  |  |  | 1 | 0 |  |
| ASELS | 354.25 | 0.787 | 0.893 | evet | 0.881 | 0.588 | 1 | -9 |  |
| ASTOR | 162.10 | 0.648 | 0.648 |  |  |  | 2 | -4 |  |
| BIMAS | 390.50 | 0.000 | 0.972 |  |  |  | 1 | 0 |  |
| EKGYO | 15.17 | 0.333 | 1.000 | evet | 0.333 | 0.528 | 1 | -1367 |  |
| ENKAI | 78.30 | 0.685 | 0.938 |  |  |  | 2 | 0 |  |
| EREGL | 30.18 | 0.763 | 0.763 |  |  |  | 0 | 0 |  |
| FROTO | 63.15 | 0.590 | 0.963 | evet | 0.644 | 0.548 | 2 | 0 |  |
| GARAN | 139.80 | 0.509 | 1.000 | evet | 0.509 | 0.534 | 1 | -111 |  |
| GUBRF | 269.00 | 0.415 | 0.835 | evet | 0.497 | 0.577 | 1 | -47 |  |
| ISCTR | 11.09 | 1.000 | 1.000 |  |  |  | 0 | 0 |  |
| KCHOL | 181.10 | 1.000 | 1.000 |  |  |  | 0 | 0 |  |
| KRDMD | 35.04 | 0.554 | 0.994 |  |  |  | 1 | 0 |  |
| MGROS | 415.00 | 0.507 | 1.000 |  |  |  | 1 | 2 |  |
| PETKM | 14.81 | 0.622 | 0.858 |  |  |  | 1 | 0 |  |
| PGSUS | 167.90 | 0.245 | 1.000 | evet | 0.490 | 0.556 | 2 | 44 |  |
| SAHOL | 74.30 | 0.476 | 1.000 |  |  |  | 1 | 0 |  |
| SASA | 1.28 | 0.925 | 0.925 | evet |  |  | 2 | 0 | eksik öznitelik: volume_z |
| SISE | 30.78 | 0.474 | 0.900 |  |  |  | 1 | 0 |  |
| TAVHL | 284.25 | 0.565 | 0.974 |  |  |  | 1 | 0 |  |
| TCELL | 82.55 | 0.266 | 0.880 | evet | 0.300 | 0.542 | 2 | 0 |  |
| THYAO | 337.75 | 0.454 | 1.000 | evet | 0.442 | 0.559 | 2 | -2 |  |
| TOASO | 288.00 | 0.314 | 0.766 | evet | 0.447 | 0.560 | 3 | 4 |  |
| TRALT | 33.12 | 0.848 | 0.848 |  |  |  | 0 | 33 |  |
| TRMET | 99.85 | 0.264 | 0.935 |  |  |  | 3 | 0 |  |
| TTKOM | 41.98 | 0.185 | 0.864 | evet | 0.227 | 0.526 | 2 | 15 |  |
| TUPRS | 347.50 | 0.546 | 0.780 | evet | 0.699 | 0.585 | 1 | -9 |  |
| VAKBN | 26.28 | 0.450 | 1.000 |  |  |  | 2 | 0 |  |
| YKBNK | 30.94 | 0.448 | 1.000 |  |  |  | 1 | 0 |  |

## Bugünkü dolumlar (12)

- sistem AKBNK: -369 lot @ 56.97 (maliyet 21 TL)
- sistem BIMAS: -78 lot @ 392.05 (maliyet 31 TL)
- sistem SAHOL: -220 lot @ 74.46 (maliyet 16 TL)
- sistem SISE: -41 lot @ 30.92 (maliyet 1 TL)
- sistem TAVHL: -17 lot @ 287.61 (maliyet 5 TL)
- sistem AEFES: +137 lot @ 15.26 (maliyet 2 TL)
- sistem EKGYO: +1391 lot @ 14.87 (maliyet 21 TL)
- sistem EREGL: +27 lot @ 29.99 (maliyet 1 TL)
- sistem KRDMD: +41 lot @ 34.88 (maliyet 1 TL)
- sistem PETKM: +237 lot @ 14.70 (maliyet 3 TL)
- sistem TRALT: +22 lot @ 34.18 (maliyet 1 TL)
- sistem VAKBN: +35 lot @ 26.81 (maliyet 1 TL)

_Sanal para; gerçek emir verilmez. Karar kuralları: `docs/preregistration/long_overlay.md`. Kilitli testte bu sistem 12 hissenin 9'unda B&H'nin gerisinde kaldı; bu çalışma ileriye dönük (görülmemiş veride) testtir._
