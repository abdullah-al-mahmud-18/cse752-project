# Printed Bangla OCR dataset links

Updated 2026-12-10 (printed text only). Full comparison: [Printed Bangla OCR datasets.md](reports/Printed%20Bangla%20OCR%20datasets.md).
Outside lines may only be added as `source=group`, train only, each checked by a second member (brief §5).

## Line-level ground truth (best fits)
- BL REID2019 v2, historical printed books, 81 pages, PAGE XML lines, public domain (BEST FIT): https://bl.iro.bl.uk/concern/datasets/bb125e50-4a09-46e8-904b-6e46cf308d91?locale=en
- BL Transkribus GT, same corpus, 74 pages, ALTO XML, public domain: https://bl.iro.bl.uk/concern/datasets/6694175f-e489-4f9e-bcdd-3058f5e0aa23
- Mozhi-Bangla (IIIT-H), 9,474 modern printed line images, no doc IDs, license not stated: https://cvit.iiit.ac.in/usodi/tdocrmil.php

## Page or block text (needs line alignment)
- Rizvee et al. 2023, 1,166 printed pages + .docx, CC BY 4.0: https://data.mendeley.com/datasets/n57phs3k4t/1
- Sarvam Indic OCR Bench, 271 Bengali text blocks, Apache-2.0: https://huggingface.co/datasets/sarvamai/indic-ocr-bench

## Signs / scene text (word-level)
- Bharat Scene Text Dataset (BSTD), 6,304 Bengali words, Apache-2.0 / CC BY-SA 4.0: https://github.com/Bhashini-IITJ/BharatSceneTextDataset
- ICDAR MLT-2019 (terms unverified): https://arxiv.org/pdf/1907.00945
- IndicSTR12-Bengali, 3,139 words, CC BY 4.0: https://ilocr.iiit.ac.in/dataset/26/

## Synthetic
- OCR-Bench1000-Bengali, 1,000 lines, MIT: https://huggingface.co/datasets/meharuhanzz/OCR-Bench1000-Bengali
- Render-your-own pipeline example (Wikipedia lines + Tesseract): https://github.com/umairanis03/Noise-Correction-OCR-Bangla

## Ruled out
- BaDLAD (layout only, no text): https://bengaliai.github.io/badlad
- BanglaWild (not released): https://arxiv.org/abs/2608.03884
- WIRIndic (All Rights Reserved): https://ilocr.iiit.ac.in/icpr_2024_wirindic/dataset.html
- BanglaFinDoc (no transcriptions): https://data.mendeley.com/datasets/8vdh8pktj4
- BengaliPrintDB (contents unknown): https://data.mendeley.com/datasets/5d9dtxkpmw/1
- Handwritten sets (BN-HTRd, BanglaWriting, Bongabdo, IIIT-INDIC-HW-WORDS) excluded.
