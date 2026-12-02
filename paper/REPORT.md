# Paper trading — BIST 30 long meta-labeling overlay

Son işlem günü: **2026-12-02** · başlangıç 2026-09-25 · sanal sermaye 1,000,000 TL · komisyon 10 bps + kayma 5 bps / yön

| Portföy | Değer (TL) | Getiri | Sharpe (≥20 gün) | Max DD |
|---|---|---|---|---|
| Sistem | 929,389 | -7.06% | -2.79 | -9.1% |
| Buy&Hold (eşit ağırlık) | 875,486 | -12.45% | -2.32 | -17.0% |
| XU030 endeksi | 877,030 | -12.30% | -2.34 | -16.2% |

Sistemin yatırım oranı: 45% · nakit 514,262 TL · 48 gün

## Bugünkü kararlar

| Hisse | Kapanış | Maruziyet | Vol tavanı | Yeni olay | m | P(Y=1) | Aktif olay | Emir (lot) | Not |
|---|---|---|---|---|---|---|---|---|---|
| AEFES | 15.13 | 0.347 | 0.896 | evet | 0.334 | 0.540 | 2 | -147 |  |
| AKBNK | 60.50 | 0.304 | 1.000 |  |  |  | 1 | 12 |  |
| ASELS | 335.25 | 0.816 | 0.816 |  |  |  | 0 | 12 |  |
| ASTOR | 161.80 | 0.558 | 0.558 |  |  |  | 0 | -11 |  |
| BIMAS | 372.50 | 0.878 | 0.960 |  |  |  | 1 | 2 |  |
| EKGYO | 15.91 | 0.255 | 0.876 |  |  |  | 1 | 0 |  |
| ENKAI | 81.30 | 1.000 | 1.000 |  |  |  | 0 | 43 |  |
| EREGL | 30.44 | 0.641 | 0.641 |  |  |  | 0 | 319 |  |
| FROTO | 68.90 | 0.889 | 0.889 |  |  |  | 0 | 147 |  |
| GARAN | 142.80 | 0.421 | 1.000 | evet | 0.429 | 0.534 | 2 | 0 |  |
| GUBRF | 288.75 | 0.722 | 0.722 |  |  |  | 0 | 60 |  |
| ISCTR | 12.02 | 0.487 | 0.964 |  |  |  | 2 | 110 |  |
| KCHOL | 192.50 | 0.981 | 0.981 |  |  |  | 0 | 73 |  |
| KRDMD | 36.78 | 0.434 | 0.873 |  |  |  | 1 | 0 |  |
| MGROS | 422.00 | 0.479 | 0.974 |  |  |  | 1 | 0 |  |
| PETKM | 15.45 | 0.486 | 0.753 |  |  |  | 1 | 501 |  |
| PGSUS | 150.80 | 1.000 | 1.000 |  |  |  | 0 | 205 |  |
| SAHOL | 77.70 | 0.968 | 1.000 |  |  |  | 1 | 22 |  |
| SASA | 1.41 | 0.862 | 0.862 | evet |  |  | 3 | 1422 | eksik öznitelik: volume_z |
| SISE | 32.00 | 0.416 | 0.838 |  |  |  | 2 | 0 |  |
| TAVHL | 302.75 | 0.926 | 0.926 |  |  |  | 0 | 47 |  |
| TCELL | 89.15 | 0.364 | 0.993 |  |  |  | 1 | 0 |  |
| THYAO | 317.75 | 0.355 | 1.000 |  |  |  | 2 | 0 |  |
| TOASO | 244.90 | 0.316 | 0.718 | evet | 0.451 | 0.568 | 2 | 3 |  |
| TRALT | 35.60 | 0.212 | 0.732 |  |  |  | 1 | 0 |  |
| TRMET | 107.70 | 0.222 | 0.817 |  |  |  | 1 | 0 |  |
| TTKOM | 46.34 | 0.190 | 0.857 |  |  |  | 1 | 0 |  |
| TUPRS | 352.25 | 0.909 | 0.909 |  |  |  | 0 | -9 |  |
| VAKBN | 30.56 | 0.325 | 0.896 | evet | 0.375 | 0.532 | 2 | 0 |  |
| YKBNK | 32.98 | 0.382 | 1.000 |  |  |  | 1 | 22 |  |

## Bugünkü dolumlar (0)


_Sanal para; gerçek emir verilmez. Karar kuralları: `docs/preregistration/long_overlay.md`. Kilitli testte bu sistem 12 hissenin 9'unda B&H'nin gerisinde kaldı; bu çalışma ileriye dönük (görülmemiş veride) testtir._
