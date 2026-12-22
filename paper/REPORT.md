# Paper trading — BIST 30 long meta-labeling overlay

Son işlem günü: **2026-12-21** · başlangıç 2026-09-25 · sanal sermaye 1,000,000 TL · komisyon 10 bps + kayma 5 bps / yön

| Portföy | Değer (TL) | Getiri | Sharpe (≥20 gün) | Max DD |
|---|---|---|---|---|
| Sistem | 914,602 | -8.54% | -2.84 | -9.6% |
| Buy&Hold (eşit ağırlık) | 858,702 | -14.13% | -2.26 | -17.0% |
| XU030 endeksi | 881,344 | -11.87% | -1.86 | -16.2% |

Sistemin yatırım oranı: 52% · nakit 442,300 TL · 61 gün

## Bugünkü kararlar

| Hisse | Kapanış | Maruziyet | Vol tavanı | Yeni olay | m | P(Y=1) | Aktif olay | Emir (lot) | Not |
|---|---|---|---|---|---|---|---|---|---|
| AEFES | 14.95 | 0.420 | 1.000 |  |  |  | 1 | 50 |  |
| AKBNK | 58.85 | 0.319 | 1.000 | evet | 0.308 | 0.518 | 2 | 0 |  |
| ASELS | 358.50 | 0.800 | 0.908 |  |  |  | 1 | 0 |  |
| ASTOR | 145.90 | 0.605 | 0.605 | evet |  | 0.360 | 3 | 5 | conformal ısınma |
| BIMAS | 397.75 | 0.000 | 0.977 |  |  |  | 1 | 0 |  |
| EKGYO | 15.24 | 0.333 | 1.000 |  |  |  | 1 | 0 |  |
| ENKAI | 80.20 | 0.364 | 0.932 | evet | 0.045 | 0.472 | 2 | -126 |  |
| EREGL | 30.44 | 0.243 | 0.776 | evet | 0.313 | 0.542 | 1 | -514 |  |
| FROTO | 63.20 | 0.602 | 0.982 |  |  |  | 2 | 14 |  |
| GARAN | 140.80 | 0.509 | 1.000 |  |  |  | 1 | 0 |  |
| GUBRF | 271.00 | 0.422 | 0.849 |  |  |  | 1 | 0 |  |
| ISCTR | 11.42 | 0.476 | 1.000 | evet | 0.476 | 0.547 | 1 | -1446 |  |
| KCHOL | 181.30 | 1.000 | 1.000 |  |  |  | 0 | 0 |  |
| KRDMD | 35.32 | 0.557 | 1.000 |  |  |  | 1 | 0 |  |
| MGROS | 416.25 | 0.507 | 1.000 |  |  |  | 1 | 0 |  |
| PETKM | 14.65 | 0.633 | 0.874 |  |  |  | 1 | 56 |  |
| PGSUS | 171.30 | 0.490 | 1.000 |  |  |  | 1 | 43 |  |
| SAHOL | 75.70 | 0.506 | 1.000 | evet | 0.537 | 0.545 | 2 | 9 |  |
| SASA | 1.30 | 0.933 | 0.933 |  |  |  | 1 | 0 |  |
| SISE | 31.38 | 0.470 | 0.902 | evet | 0.514 | 0.544 | 2 | -22 |  |
| TAVHL | 286.50 | 0.575 | 0.991 |  |  |  | 1 | 3 |  |
| TCELL | 83.20 | 0.268 | 0.895 |  |  |  | 1 | 0 |  |
| THYAO | 339.50 | 0.454 | 1.000 |  |  |  | 2 | 0 |  |
| TOASO | 292.00 | 0.319 | 0.780 |  |  |  | 2 | 0 |  |
| TRALT | 32.88 | 0.281 | 0.865 | evet | 0.324 | 0.523 | 1 | -518 |  |
| TRMET | 99.90 | 0.269 | 0.954 |  |  |  | 3 | 0 |  |
| TTKOM | 41.68 | 0.189 | 0.881 |  |  |  | 2 | 0 |  |
| TUPRS | 351.00 | 0.555 | 0.794 |  |  |  | 1 | 0 |  |
| VAKBN | 26.74 | 0.450 | 1.000 |  |  |  | 2 | 0 |  |
| YKBNK | 31.60 | 0.446 | 1.000 | evet | 0.444 | 0.539 | 2 | 0 |  |

## Bugünkü dolumlar (12)

- sistem ASELS: -9 lot @ 357.32 (maliyet 3 TL)
- sistem ASTOR: -4 lot @ 145.83 (maliyet 1 TL)
- sistem EKGYO: -1367 lot @ 15.29 (maliyet 21 TL)
- sistem GARAN: -111 lot @ 140.53 (maliyet 16 TL)
- sistem GUBRF: -47 lot @ 271.11 (maliyet 13 TL)
- sistem THYAO: -2 lot @ 339.83 (maliyet 1 TL)
- sistem TUPRS: -9 lot @ 349.58 (maliyet 3 TL)
- sistem MGROS: +2 lot @ 417.71 (maliyet 1 TL)
- sistem PGSUS: +44 lot @ 168.78 (maliyet 7 TL)
- sistem TOASO: +4 lot @ 288.14 (maliyet 1 TL)
- sistem TRALT: +33 lot @ 33.42 (maliyet 1 TL)
- sistem TTKOM: +15 lot @ 42.08 (maliyet 1 TL)

_Sanal para; gerçek emir verilmez. Karar kuralları: `docs/preregistration/long_overlay.md`. Kilitli testte bu sistem 12 hissenin 9'unda B&H'nin gerisinde kaldı; bu çalışma ileriye dönük (görülmemiş veride) testtir._
