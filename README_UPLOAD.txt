MELONY AI AGENT - ZIP PARTS (GitHub web upload ke liye)
=======================================================

GitHub ka browser upload ek file me sirf 25 MB leta hai, isliye zips ko
24 MB ke tukdon me toda gaya hai.

SOURCE CODE (71.5 MB) -> 3 parts
  Melony_source.zip.part0, part1, part2

RAW APK CONTENTS (42.8 MB) -> 2 parts
  Melony_raw.zip.part0, part1

JOIN KAISE KARE
---------------
Linux / macOS / Termux:
  cat Melony_source.zip.part* > Melony_AI_Agent_source.zip
  cat Melony_raw.zip.part*    > Melony_AI_Agent_raw.zip

Windows (Command Prompt):
  copy /b Melony_source.zip.part0+Melony_source.zip.part1+Melony_source.zip.part2 Melony_AI_Agent_source.zip
  copy /b Melony_raw.zip.part0+Melony_raw.zip.part1 Melony_AI_Agent_raw.zip

Ya 7-Zip: part0 par right click -> Extract (baaki parts khud utha lega).

Yaad rakhein: GitHub par parts upload karne se repo me poore zip nahi,
tukde rahenge - kisi ko download karke join karna padega.
Behtar hai: repo Settings me App ko "Contents: Read and write" de dein,
phir agent seedha poora zip push kar dega.
