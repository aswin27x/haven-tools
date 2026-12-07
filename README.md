# Haven Tools

A responsive, local-first collection of productivity and e-commerce utilities. The site is static HTML/CSS/JavaScript and does not require a build step or paid API.

## Run locally

Open `index.html` in a modern browser, or run a static server such as `npx serve .`.

## Included tools

- Image conversion (JPG, PNG, WEBP), resize/compress, dimensions inspection, image print-to-PDF
- CSV cleanup and duplicate-row removal; JSON ↔ CSV
- Courier rate workspace with manual standardisation, CSV preview and exports
- Forward/COD/RTO estimate, volumetric weight, product contribution, GST and marketplace fee calculators
- Local tasks and notes, Pomodoro, stopwatch, countdown, text tools, everyday calculator, password generator

## Important limitations

- Files are processed locally in the browser. Tasks and notes are stored in this browser's local storage and are not cloud-synced.
- Spreadsheet `.xlsx` import, PDF text/table extraction, scanned-PDF/image OCR, automatic courier column mapping, and advanced rate-rule parsing are not included. Export Excel sheets to CSV before importing.
- Courier comparison only compares entered rates; it does not infer like-for-like service equivalence, minimum charges, weight rounding, fuel/remote surcharges, COD percentages, taxes on each fee, or contract-specific terms. Verify against the carrier contract before operational use.
- Images to PDF uses the browser print dialog; choose “Save as PDF”.
- Marketplace fees and GST are estimates based on values you enter, not official platform quotes or tax advice.

## Deployment

Static hosting compatible (including Vercel). No environment variables or paid services required.
