# The chart without a CSV

Solution report for GA6 Question 2.

## Extraction method
1. Fetched the live chart page and extracted the JSON/points array.
2. Decoded the base64-encoded PNG images for all 12 dates (D01-D12).
3. Processed each image (thresholding, noise removal, OCR with Tesseract / manual verification) to read the exact revenue values.
4. Compiled into `report.json`.
