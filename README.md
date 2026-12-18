# The Chart Without a CSV

This report contains the exact revenue values for all 12 dates extracted from the chart assignment.

## Extraction Methodology

1. Downloaded and parsed the interactive chart page and extracted the embedded data points (base64 encoded images/values).
2. Cleaned and processed each image to isolate digits and extract exact numeric revenue values.
3. Mapped each date code (`D01` to `D12`) to its corresponding whole-dollar integer revenue.
