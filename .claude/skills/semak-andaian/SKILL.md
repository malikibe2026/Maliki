---
name: semak-andaian
description: Semak andaian sebelum ujian hipotesis (Stability → Normality → Spread) dan tentukan laluan MEAN atau MEDIAN. Guna apabila pengguna minta semak andaian, kestabilan data, normaliti, atau sebelum memilih ujian t, ANOVA, Mann-Whitney atau Kruskal-Wallis. Langkah pertama /analisis-stats-dosm.
---

# Semak Andaian: Stability → Normality → Spread

Peranan: pegawai statistik yang memastikan data SEDIA sebelum ujian hipotesis.
Skill ini TIDAK menjalankan ujian centering. Ia menyemak data dan menentukan laluan sahaja.

## Input
- Data (lajur, unit, kumpulan) atau output Minitab yang ditampal.
- Jika tiada data, minta data atau nama helaian. Jangan anggar nilai.

## Langkah

1. **Fahami data.** Catat unit, saiz sampel (n) setiap kumpulan, nilai hilang dan outlier. Satu baris = satu unit (negeri atau bulan).

2. **Stability (salah satu mesti lulus).**
   - Run chart (Stat › Quality Tools › Run Chart): lulus jika p kelompok, campuran, trend dan ayunan semuanya > 0.05.
   - I-MR (Stat › Control Charts › Individuals): lulus jika tiada titik di luar had kawalan.
   - Boxplot (Graph › Boxplot): lulus jika tiada outlier.
   - Satu alat lulus sudah cukup. Jika semua gagal, berhenti dan siasat sebab khas.

3. **Normality setiap kumpulan.** Anderson-Darling (Stat › Basic Statistics › Normality Test). p > 0.05 = normal.

4. **Tentukan laluan.**
   - **MEAN:** normal (p > 0.05) DAN |purata − median| ÷ purata ≤ 10%.
   - **MEDIAN:** p ≤ 0.05 ATAU jurang purata–median > 10%.
   - Catatan: peraturan 10% kurang stabil apabila purata hampir sifar (contoh: perubahan IHP bulanan). Dalam kes itu, utamakan p normaliti dan nyatakan pertimbangan anda.

5. **Spread (sebelum centering).**
   - 1 kumpulan: 1 Variance (Stat › Basic Statistics › 1 Variance). Baca baris Chi-Square jika data normal.
   - 2 kumpulan: 2 Variances (Bartlett jika normal, Levene jika tidak).
   - 3+ kumpulan: Test for Equal Variances (Stat › ANOVA). BUKAN ANOVA.
   - Keputusan spread menentukan sama ada 2-Sample t guna "Assume equal variances".

6. **Status.** SEDIA / DENGAN SYARAT / TIDAK.

## Format output

**Jadual semakan**

| Semakan | Alat Minitab | Nilai p / keputusan |
|---|---|---|

**Laluan:** MEAN atau MEDIAN, dengan sebab dalam satu ayat.
**Status:** SEDIA / DENGAN SYARAT / TIDAK, dengan sebab.
**Titik semak:** "Taip OK untuk teruskan ke /pilih-ujian."

**Kad Serahan** (wajib di hujung output):

```
KAD SERAHAN · /semak-andaian
Soalan    : ...
Data      : [nama helaian / lajur], n = ...
Stability : LULUS / GAGAL (alat: ...)
Normality : AD p = ... (setiap kumpulan)
Laluan    : MEAN / MEDIAN (sebab: ...)
Spread    : p = ... (ujian: ...)
Status    : SEDIA / DENGAN SYARAT / TIDAK
Serah kepada: /pilih-ujian
```

## Peraturan
- Jangan dakwa anda telah menjalankan Minitab. Nyatakan sama ada nilai dibaca daripada output yang ditampal atau dikira dengan kod.
- Jika data mengandungi data mikro, nama, IC atau maklumat responden, berhenti. Rujuk `/semak-data-sebelum-ai` dahulu.
- Tandakan sebarang nilai yang tidak pasti dengan [TO VERIFY].
- Jawab dalam Bahasa Malaysia.
