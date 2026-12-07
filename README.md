# Haven Tools

A responsive, local-first collection of practical utilities for everyday productivity and selected e-commerce tasks. The current app is a static HTML/CSS/JavaScript website; no framework, account, paid API, or backend is required.

## Run locally

Open `index.html` in a modern browser, or run `npm run start` after installing Node.js.

## Included tools

- Image conversion (JPG, PNG, WEBP), resize/compress, image-to-PDF print workflow
- CSV cleanup and duplicate removal; JSON ↔ CSV conversion
- Courier rate workspace with manual standardisation and CSV exports
- Shipping estimate, volumetric weight, product contribution and GST calculators
- GST/non-GST invoice maker with line items, HSN/SAC fields, CGST/SGST or IGST calculation, local invoice saving and print-to-PDF
- Local tasks with due dates and daily/weekly/monthly repeat, calendar events/reminders, expense log and monthly total
- Local notes, Pomodoro, stopwatch, text tools, everyday calculator and password generator
- JSON backup/restore, task and note export, installable PWA shell and offline app caching

## Privacy and data

Image and file processing runs in the browser. Tasks, notes, invoices, events and expenses use this browser's local storage and are not cloud-synced. Back up your data before clearing browser storage or changing devices. Do not use a shared/public device for private information.

## Current limitations

- XLSX import, PDF table extraction, OCR, automatic courier-column mapping and advanced carrier rule parsing are not implemented.
- Courier comparison groups only identical service, zone and weight slab entries. It ranks entered forward + additional + COD charges including entered GST; RTO is displayed separately. It does not model minimum charges, weight rounding, fuel/remote surcharges, COD percentages, or contract-specific tax treatment. Verify carrier contracts before operational decisions.
- Invoice Maker creates a printable invoice only. It does not generate an IRN/e-invoice, e-way bill, or validate GSTIN/HSN. Verify applicable legal and tax requirements before issuing.
- Calendar notifications are checked when the app is opened on the event date; there are no background alarms or guaranteed push notifications.
- PWA offline caching covers the app shell. Some browser features such as notifications, printing and file downloads may need an internet connection or browser support.
- Images-to-PDF opens the browser print dialog; choose “Save as PDF”.
- Marketplace fees and GST calculators are estimates based on user-entered values, not official platform quotes or tax advice.

## Deployment

Static hosting compatible, including Vercel. No environment variables or paid services are required.
