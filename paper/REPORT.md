# Paper trading — BIST 30 long meta-labeling overlay

Son işlem günü: **2026-12-28** · başlangıç 2026-09-25 · sanal sermaye 1,000,000 TL · komisyon 10 bps + kayma 5 bps / yön

| Portföy | Değer (TL) | Getiri | Sharpe (≥20 gün) | Max DD |
|---|---|---|---|---|
| Sistem | 905,613 | -9.44% | -2.99 | -9.6% |
| Buy&Hold (eşit ağırlık) | 844,507 | -15.55% | -2.39 | -17.0% |
| XU030 endeksi | 876,861 | -12.31% | -1.85 | -16.2% |

Sistemin yatırım oranı: 51% · nakit 446,273 TL · 65 gün

## Bugünkü kararlar

| Hisse | Kapanış | Maruziyet | Vol tavanı | Yeni olay | m | P(Y=1) | Aktif olay | Emir (lot) | Not |
|---|---|---|---|---|---|---|---|---|---|
| AEFES | 13.92 | 0.476 | 0.987 | evet | 0.482 | 0.555 | 1 | -1018 |  |
| AKBNK | 58.00 | 0.298 | 1.000 |  |  |  | 3 | 0 |  |
| ASELS | 365.00 | 0.914 | 0.995 |  |  |  | 2 | 3 |  |
| ASTOR | 140.30 | 0.565 | 0.565 | evet |  | 0.360 | 1 | -18 | conformal ısınma |
| BIMAS | 389.00 | 0.421 | 1.000 |  |  |  | 2 | 0 |  |
| EKGYO | 14.73 | 0.327 | 1.000 | evet | 0.327 | 0.526 | 1 | -1417 |  |
| ENKAI | 77.95 | 0.384 | 0.982 |  |  |  | 2 | 10 |  |
| EREGL | 30.90 | 0.311 | 0.828 |  |  |  | 2 | 0 |  |
| FROTO | 59.75 | 1.000 | 1.000 |  |  |  | 0 | 200 |  |
| GARAN | 138.30 | 0.532 | 1.000 | evet | 0.554 | 0.534 | 2 | 5 |  |
| GUBRF | 258.25 | 0.449 | 0.904 |  |  |  | 1 | 0 |  |
| ISCTR | 13.53 | 0.000 | 0.768 |  |  |  | 1 | 0 |  |
| KCHOL | 177.50 | 0.707 | 1.000 | evet | 0.707 | 0.551 | 1 | -47 |  |
| KRDMD | 31.48 | 1.000 | 1.000 |  |  |  | 0 | 433 |  |
| MGROS | 399.00 | 1.000 | 1.000 |  |  |  | 0 | 38 |  |
| PETKM | 14.72 | 0.689 | 0.950 |  |  |  | 1 | 49 |  |
| PGSUS | 162.50 | 0.490 | 1.000 |  |  |  | 1 | 0 |  |
| SAHOL | 72.65 | 0.545 | 1.000 | evet | 0.615 | 0.553 | 2 | 23 |  |
| SASA | 1.23 | 0.971 | 0.971 | evet |  |  | 2 | 1015 | eksik öznitelik: volume_z |
| SISE | 30.80 | 0.485 | 0.932 |  |  |  | 2 | 0 |  |
| TAVHL | 273.75 | 0.640 | 1.000 | evet | 0.701 | 0.580 | 2 | 9 |  |
| TCELL | 80.85 | 0.286 | 0.954 |  |  |  | 1 | 0 |  |
| THYAO | 333.50 | 0.442 | 1.000 |  |  |  | 1 | 0 |  |
| TOASO | 287.00 | 0.348 | 0.852 |  |  |  | 2 | 3 |  |
| TRALT | 32.44 | 0.302 | 0.932 |  |  |  | 1 | 22 |  |
| TRMET | 100.30 | 0.297 | 1.000 | evet | 0.313 | 0.519 | 3 | 0 |  |
| TTKOM | 40.58 | 0.174 | 0.900 |  |  |  | 2 | 0 |  |
| TUPRS | 351.00 | 0.605 | 0.866 |  |  |  | 1 | 0 |  |
| VAKBN | 26.58 | 0.459 | 1.000 |  |  |  | 3 | 0 |  |
| YKBNK | 33.22 | 0.451 | 1.000 |  |  |  | 1 | 0 |  |

## Bugünkü dolumlar (9)

- sistem AKBNK: -21 lot @ 58.77 (maliyet 1 TL)
- sistem ISCTR: -753 lot @ 13.55 (maliyet 10 TL)
- sistem YKBNK: -22 lot @ 32.90 (maliyet 1 TL)
- sistem ASELS: +3 lot @ 365.93 (maliyet 1 TL)
- sistem EREGL: +44 lot @ 31.14 (maliyet 1 TL)
- sistem FROTO: +14 lot @ 60.33 (maliyet 1 TL)
- sistem KRDMD: +53 lot @ 32.20 (maliyet 2 TL)
- sistem PETKM: +45 lot @ 14.75 (maliyet 1 TL)
- sistem TUPRS: +2 lot @ 345.42 (maliyet 1 TL)

_Sanal para; gerçek emir verilmez. Karar kuralları: `docs/preregistration/long_overlay.md`. Kilitli testte bu sistem 12 hissenin 9'unda B&H'nin gerisinde kaldı; bu çalışma ileriye dönük (görülmemiş veride) testtir._
