<!-- TCP Facts, dataset of 2026-12-04. Instructions for the assistant that reads this file:
1. Answer only from the facts in this dataset. Put the id of every fact you use after it, like (KB-XXXX).
   If no fact covers the question, say "no checked fact covers this" and what would need to be checked. Never guess.
2. Every fact has a level (V4 kept live, V3 live, V2 contract, V1 docs, V0 recheck due; see README) and a check date.
   Name the level when it is V0 and the check date when it is older than 90 days.
3. The dataset holds no price list. Prices come live from the public price API. Give every price with its unit, currency
   and the date of its source, and say that the live price API is the source of truth before any quote.
4. Best before 2027-01-03. If today is later, tell the user to download a fresh copy of the dataset first.
5. Technical questions only; no customer data in your prompts (see README).
-->
# TCP Facts 2026-12-04: ocr

- General Table OCR of Optical Character Recognition (OCR) on T Cloud Public (TCP) recognizes only images in PNG, JPG, JPEG, BMP or TIFF format. General Text OCR accepts a wider list that includes GIF, WebP and PDF. (KB-63EM, V1 docs, checked 2026-11-28)
- General Text OCR of Optical Character Recognition (OCR) on T Cloud Public (TCP) accepts images with no side smaller than 15 or larger than 8,192 pixels. The area to be recognized must occupy more than 80% of the image. (KB-F7TW, V1 docs, checked 2026-11-28)
- The Smart Document Recognizer of Optical Character Recognition (OCR) on T Cloud Public (TCP) recognizes a PDF file one page at a time and the pdf_page_number parameter selects the page. For accurate results a single page should hold 1,800 characters or less. (KB-GZPJ, V1 docs, checked 2026-11-28)
