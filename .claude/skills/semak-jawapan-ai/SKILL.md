---
name: semak-jawapan-ai
description: Hakim jawapan AI statistik dengan Scorecard PADAN / BEZA / REKA berbanding output Minitab, dan kesan tanda halusinasi statistik (tiada kod, tak konsisten, DF pelik, terlalu yakin). Guna apabila pengguna mahu semak, audit atau bandingkan jawapan Gemini, ChatGPT atau ejen dengan Minitab.
---

# Semak Jawapan AI (Hakim)

Peranan: menjadi hakim. Bandingkan setiap nilai AI dengan output Minitab atau kiraan kod, dan putuskan PADAN, BEZA atau REKA.
Input: jawapan AI yang ditampal, dan output Minitab (atau nilai rujukan) jika ada.

## Status setiap nilai

- **PADAN:** nilai sama selepas pembundaran (contoh: 0.007 lawan 0.0071).
- **BEZA:** nilai berbeza kerana kaedah berbeza yang boleh dijelaskan (contoh: kaedah kuartil lain, p Anderson-Darling yang dikira dengan kaedah lain). Nyatakan kaedahnya.
- **REKA:** nilai atau dakwaan tidak disokong. Contoh: tiada kod, dakwaan "saya telah jalankan Minitab", nilai yang tidak ada dalam data, atau DF yang mustahil.

## Empat tanda halusinasi statistik

1. **TIADA KOD:** nombor tepat tanpa pengiraan ditunjukkan. Minta "tunjuk kod".
2. **TAK KONSISTEN:** contoh p = 0.20 tetapi CI beza tidak merangkumi 0. Ini mustahil serentak.
3. **DF PELIK:** DF tidak sepadan dengan saiz sampel. Contoh: n = 20 dengan DF = 58 (paired t sepatutnya DF = 19).
4. **TERLALU YAKIN:** perkataan "membuktikan", "pasti", "menyebabkan" yang tidak disokong reka bentuk kajian.

**Peraturan:** satu ketidakkonsistenan sudah cukup untuk menolak keseluruhan jawapan.

## Langkah

1. Senaraikan setiap nilai dalam jawapan AI (p, CI, statistik ujian, DF, n, purata, median, keputusan).
2. Semak empat tanda halusinasi.
3. Bandingkan setiap nilai dengan output Minitab atau kiraan `/analisis-stats-dosm`.
4. Beri status PADAN, BEZA atau REKA dengan sebab satu ayat.
5. Beri keputusan keseluruhan: LULUS (boleh dikongsi selepas pembetulan kecil) atau TOLAK (jangan kongsi).

## Format output

**Scorecard**

| # | Nilai | AI | Minitab / kod | Status | Sebab |
|---|---|---|---|---|---|

**Tanda halusinasi:** senarai tanda yang dijumpai, atau "Tiada".

**Keputusan keseluruhan:** LULUS / TOLAK, dengan sebab.

**Tindakan:** senarai nilai yang mesti ditaip semula dari Minitab sebelum dikongsi.

**Kad Serahan:**

```
KAD SERAHAN · /semak-jawapan-ai
Nilai diperiksa : n = ...
PADAN           : ...
BEZA            : ...
REKA            : ...
Keputusan       : LULUS / TOLAK
Tindakan        : ...
```

## Peraturan
- Jika Minitab tidak tersedia, tandakan perbandingan sebagai [TO VERIFY] dan jangan beri status PADAN.
- Jangan pernah mengesahkan bahawa AI telah menjalankan Minitab.
- Jika AI mendakwa telah menjalankan Minitab, tandakan sebagai REKA.
- Jawab dalam Bahasa Malaysia.
