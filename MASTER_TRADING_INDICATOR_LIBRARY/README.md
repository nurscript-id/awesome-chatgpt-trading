# Master Trading Indicator Library

Katalog pusat untuk menelusuri aset trading yang tersimpan di repository GitHub milik `nurscript-id`. Katalog ini mengelompokkan indikator, Expert Advisor, strategi, dan keterampilan riset AI berdasarkan kelas aset dan fungsi.

> **Prinsip:** katalog ini hanya mengindeks dan menghubungkan repository sumber. Kode tidak digabung, diduplikasi, atau diubah oleh katalog ini. Ikuti README, lisensi, dan batasan tiap repository sumber sebelum menggunakan atau mendistribusikan kodenya.

## Navigasi

| Kategori | Isi | Katalog |
|---|---|---|
| Gold / XAUUSD | Indikator MQL5, SMC, order flow, dashboard dan EA | [Gold & XAUUSD](GOLD_XAUUSD.md) |
| Crypto | BTC, Altcoin, Pine Script dan referensi strategi crypto | [Crypto](CRYPTO_BTC_ALTCOINS.md) |
| ICT / SMC | Struktur pasar, likuiditas, FVG, Order Blocks dan sinyal | [ICT & SMC](ICT_SMC.md) |
| AI / Quant Research | Agentic skills, riset kuantitatif dan template AI | [AI & Quant](AI_QUANT_RESEARCH.md) |
| Data indeks | Daftar terstruktur seluruh entri katalog | [INDEX.csv](INDEX.csv) |

## Ruang lingkup dan status

- **Indicator:** kode yang secara eksplisit merupakan indikator chart/visual.
- **Expert Advisor (EA):** program otomasi trading; tidak diklasifikasikan sebagai indikator.
- **Strategy / Research:** dokumen strategi, riset, atau backtest; bukan sinyal live.
- **Agent Skill / Tooling:** perangkat bantu pengembangan atau analisis; bukan sistem trading siap pakai.

Status "tersedia" berarti file atau direktori terdeteksi saat audit repository. Status tersebut **bukan** pernyataan bahwa kode sudah dikompilasi, tervalidasi, bebas bug, atau layak digunakan pada akun live.

## Aturan pemeliharaan katalog

1. Pertahankan repository sumber masing-masing; jangan memindahkan atau menggandakan file hanya untuk memperindah katalog.
2. Catat path relatif dan platform (MQL5, Pine Script, Python, Markdown) agar file mudah ditemukan.
3. Tandai file kosong / placeholder sebagai scaffold, bukan indikator yang sudah tersedia.
4. Verifikasi ulang file dan lisensi sebelum memakai, mengubah, atau mendistribusikan.
5. Periksa dependensi dan include path sebelum melakukan reorganisasi folder di repository sumber.

## Repository host

Katalog ini berada di folder `MASTER_TRADING_INDICATOR_LIBRARY/` dalam [nurscript-id/awesome-chatgpt-trading](https://github.com/nurscript-id/awesome-chatgpt-trading). Repository sumber tetap berdiri sendiri.
