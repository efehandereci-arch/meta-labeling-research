# Paper trading — BIST 30 long meta-labeling overlay

Son işlem günü: **2026-12-16** · başlangıç 2026-09-25 · sanal sermaye 1,000,000 TL · komisyon 10 bps + kayma 5 bps / yön

| Portföy | Değer (TL) | Getiri | Sharpe (≥20 gün) | Max DD |
|---|---|---|---|---|
| Sistem | 908,023 | -9.20% | -3.19 | -9.6% |
| Buy&Hold (eşit ağırlık) | 847,270 | -15.27% | -2.55 | -17.0% |
| XU030 endeksi | 859,703 | -14.03% | -2.34 | -16.2% |

Sistemin yatırım oranı: 65% · nakit 314,488 TL · 58 gün

## Bugünkü kararlar

| Hisse | Kapanış | Maruziyet | Vol tavanı | Yeni olay | m | P(Y=1) | Aktif olay | Emir (lot) | Not |
|---|---|---|---|---|---|---|---|---|---|
| AEFES | 15.35 | 0.342 | 0.952 |  |  |  | 3 | 0 |  |
| AKBNK | 56.00 | 1.000 | 1.000 |  |  |  | 0 | 0 |  |
| ASELS | 352.00 | 0.882 | 0.882 |  |  |  | 0 | 0 |  |
| ASTOR | 154.80 | 0.646 | 0.646 | evet |  | 0.360 | 1 | 0 | conformal ısınma |
| BIMAS | 386.75 | 1.000 | 1.000 |  |  |  | 0 | 2 |  |
| EKGYO | 15.20 | 0.325 | 1.000 |  |  |  | 1 | 0 |  |
| ENKAI | 76.75 | 0.671 | 0.929 | evet | 0.722 | 0.558 | 1 | 9 |  |
| EREGL | 30.18 | 0.730 | 0.730 |  |  |  | 0 | 0 |  |
| FROTO | 61.10 | 0.560 | 0.961 |  |  |  | 1 | 16 |  |
| GARAN | 137.90 | 1.000 | 1.000 |  |  |  | 0 | 0 |  |
| GUBRF | 265.75 | 0.827 | 0.827 |  |  |  | 0 | 0 |  |
| ISCTR | 11.20 | 1.000 | 1.000 |  |  |  | 0 | 0 |  |
| KCHOL | 179.80 | 1.000 | 1.000 |  |  |  | 0 | 0 |  |
| KRDMD | 36.22 | 0.511 | 0.963 | evet | 0.557 | 0.567 | 2 | 0 |  |
| MGROS | 414.25 | 0.492 | 0.990 |  |  |  | 2 | 0 |  |
| PETKM | 14.53 | 0.498 | 0.816 |  |  |  | 1 | 0 |  |
| PGSUS | 165.30 | 0.000 | 1.000 | evet | 0.000 | 0.465 | 2 | 0 |  |
| SAHOL | 73.55 | 1.000 | 1.000 |  |  |  | 0 | 0 |  |
| SASA | 1.28 | 0.942 | 0.942 | evet |  |  | 1 | 0 | eksik öznitelik: volume_z |
| SISE | 30.18 | 0.510 | 0.921 |  |  |  | 1 | 0 |  |
| TAVHL | 285.00 | 0.725 | 0.982 |  |  |  | 1 | 0 |  |
| TCELL | 81.85 | 0.273 | 0.893 | evet | 0.305 | 0.542 | 1 | -53 |  |
| THYAO | 336.75 | 0.467 | 1.000 |  |  |  | 1 | 0 |  |
| TOASO | 283.75 | 0.279 | 0.712 | evet | 0.370 | 0.552 | 2 | -3 |  |
| TRALT | 34.04 | 0.830 | 0.830 |  |  |  | 0 | 0 |  |
| TRMET | 100.90 | 0.255 | 0.917 | evet | 0.287 | 0.520 | 2 | 10 |  |
| TTKOM | 42.14 | 0.165 | 0.817 | evet | 0.202 | 0.523 | 1 | -487 |  |
| TUPRS | 322.75 | 0.595 | 0.816 |  |  |  | 2 | 0 |  |
| VAKBN | 27.40 | 0.450 | 1.000 | evet | 0.448 | 0.536 | 2 | 0 |  |
| YKBNK | 30.92 | 0.448 | 1.000 | evet | 0.448 | 0.541 | 1 | -538 |  |

## Bugünkü dolumlar (16)

- buyhold BIMAS: +0 lot @ 2.50 (maliyet 0 TL) — temettü
- sistem BIMAS: +0 lot @ 2.50 (maliyet 0 TL) — temettü
- sistem AEFES: -41 lot @ 15.42 (maliyet 1 TL)
- sistem BIMAS: -4 lot @ 393.05 (maliyet 2 TL)
- sistem ENKAI: -61 lot @ 76.81 (maliyet 5 TL)
- sistem MGROS: -2 lot @ 419.54 (maliyet 1 TL)
- sistem THYAO: -2 lot @ 337.33 (maliyet 1 TL)
- sistem ASELS: +4 lot @ 350.68 (maliyet 1 TL)
- sistem ASTOR: +7 lot @ 155.98 (maliyet 1 TL)
- sistem EREGL: +48 lot @ 30.10 (maliyet 1 TL)
- sistem GUBRF: +8 lot @ 267.13 (maliyet 2 TL)
- sistem KCHOL: +81 lot @ 181.19 (maliyet 15 TL)
- sistem KRDMD: +28 lot @ 35.96 (maliyet 1 TL)
- sistem SASA: +1129 lot @ 1.27 (maliyet 1 TL)
- sistem TRALT: +53 lot @ 34.12 (maliyet 2 TL)
- sistem TUPRS: +3 lot @ 323.16 (maliyet 1 TL)

_Sanal para; gerçek emir verilmez. Karar kuralları: `docs/preregistration/long_overlay.md`. Kilitli testte bu sistem 12 hissenin 9'unda B&H'nin gerisinde kaldı; bu çalışma ileriye dönük (görülmemiş veride) testtir._
