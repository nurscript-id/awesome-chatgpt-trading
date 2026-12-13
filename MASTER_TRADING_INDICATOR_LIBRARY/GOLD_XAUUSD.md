# Gold / XAUUSD Library

Daftar repository yang relevan untuk riset Gold/XAUUSD. Indikator, EA, dan kerangka asisten dipisahkan agar jenis asetnya tidak tertukar.

## 1. MQL5 indicator suite — EA_SCALPER_XAUUSD

Repository: [nurscript-id/EA_SCALPER_XAUUSD](https://github.com/nurscript-id/EA_SCALPER_XAUUSD)

### Indikator yang terdeteksi

| Kelompok | File | Fungsi berdasarkan nama / lokasi |
|---|---|---|
| Market Structure / SMC | [SMC_Visual.mq5](https://github.com/nurscript-id/EA_SCALPER_XAUUSD/blob/main/MQL5/Indicators/Market-Structure/SMC_Visual.mq5) | Visualisasi struktur pasar dan konsep SMC |
| Order Flow | [Footprint_CVD.mq5](https://github.com/nurscript-id/EA_SCALPER_XAUUSD/blob/main/MQL5/Indicators/Order-Flow/Footprint_CVD.mq5) | Cumulative Volume Delta |
| Order Flow | [Footprint_Delta.mq5](https://github.com/nurscript-id/EA_SCALPER_XAUUSD/blob/main/MQL5/Indicators/Order-Flow/Footprint_Delta.mq5) | Delta volume |
| Order Flow | [Footprint_POC.mq5](https://github.com/nurscript-id/EA_SCALPER_XAUUSD/blob/main/MQL5/Indicators/Order-Flow/Footprint_POC.mq5) | Point of Control / Value Area |
| Order Flow | [UCluster.mq5](https://github.com/nurscript-id/EA_SCALPER_XAUUSD/blob/main/MQL5/Indicators/Order-Flow/UCluster.mq5) | Visualisasi cluster / footprint |
| Dashboard | [EA_Dashboard.mq5](https://github.com/nurscript-id/EA_SCALPER_XAUUSD/blob/main/MQL5/Indicators/Dashboards/EA_Dashboard.mq5) | Dashboard visual EA |
| Dashboard | [TradingDashboard.mq5](https://github.com/nurscript-id/EA_SCALPER_XAUUSD/blob/main/MQL5/Indicators/Dashboards/TradingDashboard.mq5) | Dashboard trading |

### Expert Advisors — bukan indikator

Folder: [MQL5/Experts](https://github.com/nurscript-id/EA_SCALPER_XAUUSD/tree/main/MQL5/Experts)

- `EA_SCALPER_XAUUSD.mq5`
- `EA_AGGRESSIVE_SCALPER.mq5`
- `EA_ULTRA_AGGRESSIVE.mq5`
- `SmartPropAI_Template.mq5`

### Dokumentasi pendukung

- [XAUUSD TDS M15 config summary](https://github.com/nurscript-id/EA_SCALPER_XAUUSD/tree/main/DOCS/06_REFERENCE)
- [MQL5 indicator folder guide](https://github.com/nurscript-id/EA_SCALPER_XAUUSD/tree/main/MQL5/Indicators)

**Peringatan sumber:** README repository menyebut proyek ini sebagai riset / backtest, bukan produk siap produksi atau sinyal trading. Verifikasi isi dan batasannya langsung pada repository sebelum menjalankan kode.

## 2. ICT Assistant — ICT_indicator

Repository: [nurscript-id/ICT_indicator](https://github.com/nurscript-id/ICT_indicator)

Paket final yang terdeteksi:

- [ICT_Assistant_Canonical_v0_1.mq5](https://github.com/nurscript-id/ICT_indicator/blob/main/08_FINAL_PACKAGE/ICT_Assistant_Canonical_v0_1/ICT_Assistant_Canonical_v0_1.mq5)
- [Modul MQL5 paket final](https://github.com/nurscript-id/ICT_indicator/tree/main/08_FINAL_PACKAGE/ICT_Assistant_Canonical_v0_1/modules)
- [Dokumentasi repository](https://github.com/nurscript-id/ICT_indicator/tree/main/07_DOCUMENTATION)
- [Fixture pengujian dan validasi](https://github.com/nurscript-id/ICT_indicator/tree/main/05_TESTS_AND_VALIDATION)

Kelompok modul mencakup struktur swing, likuiditas, sweep, displacement, Fair Value Gap, Order Blocks, struktur multi-timeframe, sesi, setup engine, drawing/dashboard, signal grade, dan pending scenario.

Repository ini memiliki kandidat kanonis, paket final, dokumentasi, serta fixture validasi. Jangan menganggap seluruh snapshot `frozen` sebagai versi terbaru; periksa dokumentasi source-of-truth di repository.

## 3. Engulfing Zone EA — Price Action XAUUSD

Repository: [nurscript-id/engulfing-zone-ea](https://github.com/nurscript-id/engulfing-zone-ea)

- [PriceAction_EngulfingZone_EA.mq5](https://github.com/nurscript-id/engulfing-zone-ea/blob/main/MQL5/Experts/PriceAction_EngulfingZone_EA.mq5)
- Lokasi: `MQL5/Experts/`
- Jenis: Expert Advisor, bukan indikator chart.
- README sumber menyebut strategi Engulfing Zone Retest pada XAUUSD M5.

## 4. Kerangka asisten MT5 — AI-Assistant-XAUUSD-MT5

Repository: [nurscript-id/AI-Assistant-XAUUSD-MT5](https://github.com/nurscript-id/AI-Assistant-XAUUSD-MT5)

Repository ini berisi struktur awal proyek dan direktori `mql5/Indicators/` dengan placeholder `.gitkeep`. Saat audit, belum ditemukan file indikator MQL5 aktual di direktori tersebut. Klasifikasikan sebagai **scaffold**, bukan koleksi indikator yang sudah terisi.

## Panduan pilihan

- Analisis visual struktur pasar: mulai dari `SMC_Visual.mq5` dan paket `ICT_indicator`.
- Order flow / footprint: tinjau empat file pada kelompok Order Flow.
- Otomasi price action: evaluasi `PriceAction_EngulfingZone_EA.mq5` sebagai EA terpisah.
- Dashboard: tinjau dua file dashboard.

Semua file perlu diperiksa dependensi, kompatibilitas MetaTrader, dan hasil kompilasinya sendiri. Katalog ini tidak menyatakan adanya keunggulan atau profitabilitas.
