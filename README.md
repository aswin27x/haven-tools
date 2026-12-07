# Haven Tools

A responsive, local-first collection of practical utilities for everyday productivity and e-commerce operations. The current app is a static HTML/CSS/JavaScript website; no framework, account, paid API, or backend is required.

## Run locally

Open `index.html` in a modern browser, or run `npm run start` after installing Node.js.

## Included tools

- Image conversion (JPG, PNG, WEBP), resize/compress, image-to-PDF print workflow
- CSV cleanup and duplicate removal; JSON ↔ CSV conversion
- Courier rate workspace with manual standardisation and CSV exports
- Shipping estimate, volumetric weight, product contribution and GST calculators
- Local tasks and notes, Pomodoro, stopwatch, text tools, everyday calculator and password generator

## Privacy and data

Image and file processing runs in the browser. Tasks and notes use this browser's local storage and are not cloud-synced. Do not use a shared/public device for private notes.

## Current limitations

- XLSX import, PDF table extraction, OCR, automatic courier-column mapping and advanced carrier rule parsing are not implemented.
- Courier comparison groups only identical service, zone and weight slab entries. It ranks entered forward + additional + COD charges including the entered GST rate; RTO is displayed separately. It does not model minimum charges, weight rounding, fuel/remote surcharges, COD percentages, or contract-specific tax treatment. Verify carrier contracts before operational decisions.
- Images-to-PDF opens the browser print dialog; choose “Save as PDF”.
- Marketplace fees and GST are estimates based on user-entered values, not official platform quotes or tax advice.

## Deployment

Static hosting compatible, including Vercel. No environment variables or paid services are required.