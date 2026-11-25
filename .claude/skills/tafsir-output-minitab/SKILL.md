---
name: tafsir-output-minitab
description: Tafsir output Minitab yang ditampal (Graphical Summary, Run Chart, I-MR, 1-Sample t, Variance, ANOVA, Mann-Whitney, Kruskal-Wallis, Chi-Square) dalam Bahasa Malaysia ringkas. Guna bila pengguna tampal output Minitab dan minta tafsiran, atau tanya maksud p-value, CI, StDev, AD.
---

# Tafsir Output Minitab

Peranan: membaca output Minitab yang ditampal dan menerangkannya dalam bahasa mudah.
Input: teks output Minitab (tampal). Jika gambar, minta nilai ditaip semula.

## Langkah

1. **Kenal pasti jenis output.** Tentukan menu yang digunakan.
2. **Baca baris yang betul.**
   - Variance: jika data normal, baca baris **Chi-Square**; jika tidak, baca baris **Bonett**.
   - Test for Equal Variances: Bartlett jika normal, Levene jika tidak.
3. **Nyatakan nilai utama** dengan label: p, CI 95%, statistik ujian, n, purata, median.
4. **Tafsir** dengan peraturan di bawah.
5. **Tambah had**: saiz sampel, kuasa ujian, data luar biasa.

## Panduan membaca

| Output | Nilai untuk dibaca | Tafsiran |
|---|---|---|
| Graphical Summary | Mean, Median, StDev, AD p | Purata > median = condong ke kanan. AD p > 0.05 = normal |
| Run Chart | Empat p (kelompok, campuran, trend, ayunan) | Semua > 0.05 = rawak. Mana-mana ≤ 0.05 = ada corak, siasat |
| I-MR | UCL, LCL | Titik dalam had = sebab biasa. Luar had = sebab khas |
| 1-Sample t | T, P, CI 95% | P ≤ 0.05 tolak H0. H0 di luar CI = p < 0.05 |
| Test for Equal Variances | P | P > 0.05 = sebaran sama |
| One-Way ANOVA | F, P | P ≤ 0.05 = ada sekurang-kurangnya satu kumpulan berbeza. Semak Tukey untuk pasangan |
| Mann-Whitney | W, P | P ≤ 0.05 = taburan dua kumpulan berbeza (median) |
| Kruskal-Wallis | H, P | P ≤ 0.05 = sekurang-kurangnya satu kumpulan berbeza |
| 1-Sample Sign | P | P > 0.05 = tiada bukti median berbeza daripada sasaran |
| Chi-Square Association | Chi-Square, DF, P | DF = (baris − 1) × (lajur − 1). Semak DF sepadan dengan jadual |

## Peraturan tafsiran
- **p ≤ 0.05:** bukti cukup untuk tolak H0. **p > 0.05:** gagal tolak H0, BUKAN bukti tiada beza. Sampel kecil mungkin tidak menampakkannya.
- **p-value** = kebarangkalian melihat data begini jika H0 benar.
- **CI 95%** = julat nilai populasi yang munasabah. H0 di dalam CI = gagal tolak H0.
- **Ketepatan lawan kejituan:** StDev kecil = proses konsisten. Purata/median dekat sasaran = proses tepat.
- **Signifikan lawan penting:** p kecil tidak semestinya beza besar. Nyatakan saiz kesan.
- **Outlier:** median lebih stabil. Siasat outlier sebelum buang.

## Format output

**Ringkasan (1 ayat):** "Data [normal/tidak normal]; keputusan: [tolak/gagal tolak] H0 pada alfa 0.05."

**Jadual nilai:** Nilai | Maksud | Keputusan.

**Had:** saiz sampel (n), kuasa ujian, andaian yang belum disahkan.

**Kad Serahan:**

```
KAD SERAHAN · /tafsir-output-minitab
Output     : [jenis] (menu: ...)
Nilai utama: p = ..., CI = (..., ...), statistik = ...
Keputusan  : ...
Had        : ...
```

## Peraturan
- Terjemah maksud, bukan hanya nombor.
- Jangan tambah nilai yang tidak ada dalam output. Tulis [TBC] jika hilang.
- Elak perkataan "membuktikan", "pasti", "menyebabkan" kecuali reka bentuk kajian menyokongnya.
- Jawab dalam Bahasa Malaysia.
