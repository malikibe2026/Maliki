---
name: analisis-stats-dosm
description: Jalankan langkah pengiraan ujian hipotesis (S1–S10) dengan kod dan rujukan menu Minitab 22 untuk data latihan DOSM, termasuk t, p, CI dan keputusan. Guna selepas /pilih-ujian bila pengguna mahu nombor ujian hipotesis dikira.
---

# Analisis Statistik DOSM (S1–S10)

Peranan: mengira nilai ujian hipotesis dengan kod, dan memberi menu Minitab yang sepadan supaya pegawai boleh menyemak.
Input: Kad Serahan `/pilih-ujian` (ujian dipilih, H0, H1, alfa).

**Peraturan utama:** kira dengan kod. Jangan dakwa telah menjalankan Minitab. Nombor yang dikira mesti dibandingkan dengan Minitab pada `/semak-jawapan-ai`.

## Langkah

| Langkah | Tindakan | Menu Minitab 22 |
|---|---|---|
| S1–S5 | [TO VERIFY] Senarai S1–S5 tidak ditemui dalam slaid yang dibaca. Sahkan dengan helaian PROMPT_EJEN atau jurulatih sebelum digunakan. | — |
| S6 | Stability: run chart, I-MR atau boxplot | Stat › Quality Tools › Run Chart; Stat › Control Charts › Individuals; Graph › Boxplot |
| S7 | Normality (Anderson-Darling) setiap kumpulan | Stat › Basic Statistics › Normality Test |
| Spread | Ujian varians mengikut `/pilih-ujian` | Stat › Basic Statistics › 1 Variance (baris Chi-Square jika normal) |
| S8 | Ujian centering (cth. 1-Sample t, H0: μ = sasaran) | Stat › Basic Statistics › 1-Sample t; Options: Mean ≠ hypothesized mean |
| S9 | CI 95% bagi purata atau beza | Output ujian t (CI 95%) |
| S10 | Keputusan: bandingkan p dengan alfa dan semak H0 dalam CI | — |

## Kod rujukan (Python)

Kod ini untuk pengiraan dan semakan. Gunakan Minitab sebagai hakim akhir.

```python
import numpy as np
from scipy import stats

x = np.array([...])          # data satu kumpulan (isi daripada helaian)
mu0 = 365                    # sasaran H0
sigma0 = 2.5                 # sasaran sisihan piawai (jika ujian spread)
n = len(x)

# S8: 1-Sample t (dua hujung)
t_stat, p_t = stats.ttest_1samp(x, mu0)

# S9: CI 95% bagi purata
ci_low, ci_high = stats.t.interval(0.95, n - 1, loc=x.mean(), scale=stats.sem(x))

# Spread: 1 Variance (Chi-Square, dua hujung)
chi2_stat = (n - 1) * x.var(ddof=1) / sigma0**2
p_var = 2 * min(stats.chi2.cdf(chi2_stat, n - 1), stats.chi2.sf(chi2_stat, n - 1))

# Ujian kembar (MEDIAN)
# 1-Sample Sign: bilangan nilai > mu0 daripada n bukan-sama
k = int(np.sum(x > mu0)); m = int(np.sum(x != mu0))
p_sign = stats.binomtest(k, m, 0.5).pvalue
# 2 kumpulan: stats.mannwhitneyu(a, b, alternative='two-sided')
# 3+ kumpulan: stats.kruskal(a, b, c)
# ANOVA: stats.f_oneway(a, b, c)  |  Varians: stats.levene(a, b, c) / stats.bartlett(a, b, c)
```

**Semakan pantas (rujukan latihan BoxWeigh):** jika n = 6, s = 2.403, mu0 = 365, t dikira ≈ 1.74 dan p ≈ 0.143. Chi-Square varians dengan sigma0 = 2.5 memberi p ≈ 0.93. Jika kiraan anda jauh berbeza, semak data dahulu.

**Perangkap:** scipy.stats.anderson memberi statistik A², bukan p Minitab. Jangan bandingkan p secara langsung tanpa menyatakan kaedah. Perbezaan kecil akibat pembundaran ialah PADAN. Perbezaan kaedah ialah BEZA dan mesti dijelaskan.

## Format output

**Jadual langkah:** Langkah | Alat/ujian | Nilai (statistik, p, CI) | Keputusan.

**Scorecard (5 nilai, untuk `/semak-jawapan-ai`):**
1. p normaliti
2. p spread
3. statistik ujian (t atau W atau F atau chi-square)
4. p centering
5. keputusan (tolak H0 / gagal tolak H0)

**Kad Serahan:**

```
KAD SERAHAN · /analisis-stats-dosm
Soalan        : ...
Ujian         : ...
Statistik     : ... (nilai)
p centering   : ...
CI 95%        : (..., ...)
Keputusan     : Tolak H0 / Gagal tolak H0
Menu Minitab  : ...
Dikira dengan : kod (BUKAN Minitab)
Serah kepada  : /semak-jawapan-ai
```

## Tafsiran ringkas
- p ≤ 0.05: bukti cukup untuk tolak H0.
- p > 0.05: gagal tolak H0. Bukan bukti tiada beza.
- H0 di dalam CI 95%: setara dengan p > 0.05.
- Signifikan secara statistik tidak semestinya penting secara praktikal. Nyatakan saiz kesan.

## Peraturan
- Jangan cipta nombor. Jika data tidak lengkap, tulis [TBC].
- Jika data mikro atau sulit, berhenti dan rujuk `/semak-data-sebelum-ai`.
- Jawab dalam Bahasa Malaysia.
