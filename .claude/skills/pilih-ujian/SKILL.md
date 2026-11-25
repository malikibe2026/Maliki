---
name: pilih-ujian
description: Pilih ujian hipotesis yang betul (ujian t, Sign, Mann-Whitney, ANOVA, Kruskal-Wallis, Chi-Square, Regression, ujian varians) menggunakan tiga soalan dan peraturan kembar MEAN/MEDIAN. Guna selepas /semak-andaian, atau apabila pengguna tanya ujian mana sesuai untuk data atau soalan tertentu.
---

# Pilih Ujian

Peranan: menetapkan H0, H1 dan ujian yang betul, dengan menu Minitab 22 untuk setiap pilihan.
Input: output `/semak-andaian` (laluan MEAN/MEDIAN dan keputusan spread).

## Tiga soalan (jawab mengikut urutan)

1. **Y diukur atau dikira?**
   - Diukur (berterusan, ada perpuluhan, purata bermakna): ujian purata/median.
   - Dikira (kategori, kiraan): Chi-Square.
   - Hari 3 fokus pada Y berterusan. Jika Y dikira, nyatakan ia di luar skop sesi ini.

2. **Apakah tujuan?** Banding sasaran (1 kumpulan), 2 kumpulan, atau 3+ kumpulan. Atau sama ada X mempengaruhi Y.

3. **Normal atau tidak?** Gunakan keputusan `/semak-andaian` (p > 0.05 = MEAN).

## Peta ujian

| Tujuan | Laluan MEAN (normal) | Laluan MEDIAN (tidak normal) | Menu Minitab |
|---|---|---|---|
| Sebaran sama dengan sasaran | 1 Variance (Chi-Square) | — | Stat › Basic Statistics › 1 Variance |
| Purata/median sama dengan sasaran | 1-Sample t | 1-Sample Sign | Stat › Basic Statistics › 1-Sample t / 1-Sample Sign |
| 2 kumpulan berbeza | 2-Sample t | Mann-Whitney | Stat › Basic Statistics › 2-Sample t / Stat › Nonparametrics › Mann-Whitney |
| 3+ kumpulan berbeza | One-Way ANOVA + Tukey | Kruskal-Wallis | Stat › ANOVA / Stat › Nonparametrics › Kruskal-Wallis |
| Sebaran sama (2 atau 3+) | 2 Variances / Test for Equal Variances | — | Stat › Basic Statistics / Stat › ANOVA |
| X mempengaruhi Y | Regression | — | Stat › Regression |
| 2 kategori berkait | Chi-Square Association | — | Stat › Tables › Chi-Square Test for Association |

Kembar: 1-Sample t ↔ Sign, 2-Sample t ↔ Mann-Whitney, ANOVA ↔ Kruskal-Wallis.

## Peraturan tambahan
- Spread diuji SEBELUM centering. Keputusan spread menentukan sama ada 2-Sample t guna pooled variance: jika spread p > 0.05, tick "Assume equal variances".
- Untuk 3+ kumpulan, sebaran diuji dengan Test for Equal Variances, bukan ANOVA.
- Laluan MEAN dan MEDIAN boleh memberi keputusan berbeza. Jika ujian kembar dijalankan, nyatakan perbezaannya.
- Untuk tujuan sasaran SOP, centering diuji dengan H0 μ = sasaran.

## Format output

- **Soalan kerja:** satu ayat.
- **H0 dan H1:** H0 = tiada beza. H1 = ada beza (atau nyatakan arah jika diuji satu hala).
- **Alfa:** 0.05 melainkan ditetapkan lain.
- **Ujian dipilih:** nama ujian, laluan (MEAN/MEDIAN), menu Minitab.
- **Sebab:** tiga soalan dijawab dalam bentuk jadual ringkas.
- **Peringatan:** gagal tolak H0 bukan bukti tiada beza. Saiz sampel kecil mengurangkan kuasa ujian.

**Kad Serahan:**

```
KAD SERAHAN · /pilih-ujian
Soalan       : ...
H0 / H1      : ... / ...
Alfa         : 0.05
Spread       : [nama ujian], p = ...
Centering    : [nama ujian], laluan MEAN/MEDIAN
Serah kepada : /analisis-stats-dosm
```

**Titik semak:** berhenti dan tunggu OK pengguna sebelum mengira.

## Peraturan
- Jika data bukan diukur atau bukan kategori yang jelas, minta klarifikasi.
- Jangan dakwa telah menjalankan Minitab.
- Jawab dalam Bahasa Malaysia.
