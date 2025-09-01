# EMS Operations OCR - Improved
- React + Vite project (RTL)
- Tesseract.js for OCR (Arabic + English)
- Paste (Ctrl+V), Drag & Drop, Upload image
- Clean and parse names & codes, editable list, status selector
- Generate final report text and copy to clipboard
- Logos: public/logo-left.png and public/logo-right.png (PNG transparent)

## Run locally
```bash
npm install
npm run dev
```

## Deploy to Vercel
- Import repo into Vercel (Framework: Vite, Build: `npm run build`, Output: `dist`)