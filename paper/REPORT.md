# Paper trading — BIST 30 long meta-labeling overlay

Son işlem günü: **2026-12-24** · başlangıç 2026-09-25 · sanal sermaye 1,000,000 TL · komisyon 10 bps + kayma 5 bps / yön

| Portföy | Değer (TL) | Getiri | Sharpe (≥20 gün) | Max DD |
|---|---|---|---|---|
| Sistem | 910,352 | -8.96% | -2.86 | -9.6% |
| Buy&Hold (eşit ağırlık) | 852,886 | -14.71% | -2.27 | -17.0% |
| XU030 endeksi | 882,367 | -11.76% | -1.77 | -16.2% |

Sistemin yatırım oranı: 52% · nakit 440,501 TL · 64 gün

## Bugünkü kararlar

| Hisse | Kapanış | Maruziyet | Vol tavanı | Yeni olay | m | P(Y=1) | Aktif olay | Emir (lot) | Not |
|---|---|---|---|---|---|---|---|---|---|
| AEFES | 14.27 | 0.966 | 0.966 |  |  |  | 0 | 0 |  |
| AKBNK | 58.90 | 0.298 | 1.000 | evet | 0.256 | 0.511 | 3 | -21 |  |
| ASELS | 365.25 | 0.879 | 0.956 | evet | 0.958 | 0.590 | 2 | 3 |  |
| ASTOR | 129.70 | 0.587 | 0.587 |  |  |  | 0 | 0 |  |
| BIMAS | 394.75 | 0.421 | 1.000 |  |  |  | 2 | 0 |  |
| EKGYO | 14.62 | 0.995 | 0.995 |  |  |  | 0 | 0 |  |
| ENKAI | 79.00 | 0.371 | 0.949 |  |  |  | 2 | 0 |  |
| EREGL | 31.62 | 0.300 | 0.801 | evet | 0.437 | 0.559 | 2 | 44 |  |
| FROTO | 61.00 | 0.613 | 0.999 |  |  |  | 2 | 14 |  |
| GARAN | 140.70 | 0.509 | 1.000 |  |  |  | 1 | 0 |  |
| GUBRF | 261.00 | 0.432 | 0.871 |  |  |  | 1 | 0 |  |
| ISCTR | 12.98 | 0.000 | 0.775 | evet | 0.000 | 0.412 | 1 | -753 |  |
| KCHOL | 180.80 | 1.000 | 1.000 |  |  |  | 0 | 0 |  |
| KRDMD | 33.46 | 0.579 | 1.000 | evet | 0.602 | 0.568 | 2 | 53 |  |
| MGROS | 407.00 | 0.507 | 1.000 |  |  |  | 1 | 0 |  |
| PETKM | 14.76 | 0.663 | 0.914 |  |  |  | 1 | 45 |  |
| PGSUS | 165.20 | 0.490 | 1.000 |  |  |  | 1 | 0 |  |
| SAHOL | 74.80 | 0.506 | 1.000 |  |  |  | 2 | 0 |  |
| SASA | 1.28 | 0.942 | 0.942 |  |  |  | 1 | 0 |  |
| SISE | 30.90 | 0.475 | 0.913 |  |  |  | 2 | 0 |  |
| TAVHL | 283.00 | 0.580 | 1.000 |  |  |  | 1 | 0 |  |
| TCELL | 81.40 | 0.277 | 0.924 |  |  |  | 1 | 0 |  |
| THYAO | 340.25 | 0.454 | 1.000 |  |  |  | 2 | 0 |  |
| TOASO | 290.75 | 0.337 | 0.825 |  |  |  | 2 | 0 |  |
| TRALT | 32.96 | 0.291 | 0.896 |  |  |  | 1 | 0 |  |
| TRMET | 99.75 | 0.278 | 0.987 |  |  |  | 3 | 0 |  |
| TTKOM | 41.02 | 0.167 | 0.865 | evet | 0.185 | 0.520 | 2 | 0 |  |
| TUPRS | 348.25 | 0.588 | 0.841 |  |  |  | 1 | 2 |  |
| VAKBN | 26.78 | 0.459 | 1.000 | evet | 0.478 | 0.538 | 3 | 0 |  |
| YKBNK | 32.86 | 0.451 | 1.000 | evet | 0.451 | 0.541 | 1 | -22 |  |

## Bugünkü dolumlar (10)

- sistem ISCTR: -516 lot @ 12.49 (maliyet 6 TL)
- sistem AEFES: +1194 lot @ 14.22 (maliyet 17 TL)
- sistem ASELS: +2 lot @ 361.18 (maliyet 1 TL)
- sistem ASTOR: +13 lot @ 125.96 (maliyet 2 TL)
- sistem BIMAS: +32 lot @ 392.70 (maliyet 13 TL)
- sistem EKGYO: +1419 lot @ 14.47 (maliyet 21 TL)
- sistem GUBRF: +4 lot @ 261.13 (maliyet 1 TL)
- sistem SASA: +571 lot @ 1.26 (maliyet 1 TL)
- sistem TRMET: +10 lot @ 98.85 (maliyet 1 TL)
- sistem TUPRS: +2 lot @ 348.92 (maliyet 1 TL)

_Sanal para; gerçek emir verilmez. Karar kuralları: `docs/preregistration/long_overlay.md`. Kilitli testte bu sistem 12 hissenin 9'unda B&H'nin gerisinde kaldı; bu çalışma ileriye dönük (görülmemiş veride) testtir._
