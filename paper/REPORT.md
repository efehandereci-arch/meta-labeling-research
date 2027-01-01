# Paper trading — BIST 30 long meta-labeling overlay

Son işlem günü: **2026-12-31** · başlangıç 2026-09-25 · sanal sermaye 1,000,000 TL · komisyon 10 bps + kayma 5 bps / yön

| Portföy | Değer (TL) | Getiri | Sharpe (≥20 gün) | Max DD |
|---|---|---|---|---|
| Sistem | 935,085 | -6.49% | -1.82 | -9.6% |
| Buy&Hold (eşit ağırlık) | 894,061 | -10.59% | -1.42 | -17.0% |
| XU030 endeksi | 935,298 | -6.47% | -0.79 | -16.2% |

Sistemin yatırım oranı: 51% · nakit 462,058 TL · 68 gün

## Bugünkü kararlar

| Hisse | Kapanış | Maruziyet | Vol tavanı | Yeni olay | m | P(Y=1) | Aktif olay | Emir (lot) | Not |
|---|---|---|---|---|---|---|---|---|---|
| AEFES | 14.94 | 0.427 | 0.958 | evet | 0.433 | 0.553 | 2 | -67 |  |
| AKBNK | 61.05 | 0.331 | 1.000 | evet | 0.419 | 0.529 | 4 | 15 |  |
| ASELS | 406.75 | 0.772 | 0.845 | evet | 1.000 | 0.750 | 2 | 5 |  |
| ASTOR | 151.00 | 0.583 | 0.583 | evet |  | 0.455 | 2 | -6 | conformal ısınma |
| BIMAS | 417.00 | 0.627 | 0.959 | evet | 0.528 | 0.526 | 2 | -10 |  |
| EKGYO | 15.55 | 0.253 | 0.905 |  |  |  | 1 | 0 |  |
| ENKAI | 82.45 | 0.313 | 0.843 |  |  |  | 2 | 0 |  |
| EREGL | 32.50 | 0.400 | 0.852 |  |  |  | 2 | 45 |  |
| FROTO | 63.25 | 0.482 | 1.000 |  |  |  | 1 | 0 |  |
| GARAN | 142.00 | 0.519 | 1.000 |  |  |  | 2 | 0 |  |
| GUBRF | 279.25 | 0.354 | 0.877 |  |  |  | 2 | 0 |  |
| ISCTR | 14.25 | 0.260 | 0.783 | evet | 0.331 | 0.544 | 1 | -1144 |  |
| KCHOL | 186.70 | 0.633 | 1.000 |  |  |  | 1 | 0 |  |
| KRDMD | 33.26 | 0.592 | 1.000 |  |  |  | 1 | 0 |  |
| MGROS | 426.00 | 0.532 | 1.000 | evet | 0.515 | 0.547 | 2 | -2 |  |
| PETKM | 15.65 | 0.719 | 0.942 | evet | 0.785 | 0.582 | 2 | 0 |  |
| PGSUS | 170.40 | 0.542 | 1.000 |  |  |  | 2 | 0 |  |
| SAHOL | 78.45 | 0.580 | 1.000 | evet | 0.485 | 0.543 | 2 | -40 |  |
| SASA | 1.35 | 0.925 | 0.925 | evet |  |  | 2 | -1746 | eksik öznitelik: volume_z |
| SISE | 32.90 | 0.469 | 0.926 | evet | 0.512 | 0.542 | 2 | 0 |  |
| TAVHL | 288.50 | 0.658 | 1.000 | evet | 0.657 | 0.573 | 2 | 0 |  |
| TCELL | 83.95 | 0.313 | 0.966 |  |  |  | 2 | 0 |  |
| THYAO | 344.00 | 0.472 | 1.000 |  |  |  | 2 | 0 |  |
| TOASO | 306.75 | 0.459 | 0.877 | evet | 0.540 | 0.566 | 2 | 5 |  |
| TRALT | 34.98 | 0.308 | 0.917 | evet | 0.339 | 0.523 | 3 | 0 |  |
| TRMET | 107.10 | 0.305 | 1.000 |  |  |  | 1 | 0 |  |
| TTKOM | 42.70 | 0.157 | 0.895 |  |  |  | 2 | 0 |  |
| TUPRS | 374.50 | 0.636 | 0.837 | evet | 0.750 | 0.585 | 2 | -3 |  |
| VAKBN | 27.68 | 0.477 | 1.000 |  |  |  | 2 | 25 |  |
| YKBNK | 34.64 | 0.467 | 1.000 |  |  |  | 1 | 0 |  |

## Bugünkü dolumlar (8)

- sistem ASELS: +2 lot @ 395.20 (maliyet 1 TL)
- sistem ASTOR: +5 lot @ 143.87 (maliyet 1 TL)
- sistem BIMAS: +2 lot @ 407.20 (maliyet 1 TL)
- sistem EREGL: +50 lot @ 32.04 (maliyet 2 TL)
- sistem SAHOL: +44 lot @ 76.64 (maliyet 3 TL)
- sistem THYAO: +2 lot @ 339.67 (maliyet 1 TL)
- sistem TOASO: +5 lot @ 301.40 (maliyet 2 TL)
- sistem TUPRS: +2 lot @ 364.68 (maliyet 1 TL)

_Sanal para; gerçek emir verilmez. Karar kuralları: `docs/preregistration/long_overlay.md`. Kilitli testte bu sistem 12 hissenin 9'unda B&H'nin gerisinde kaldı; bu çalışma ileriye dönük (görülmemiş veride) testtir._
