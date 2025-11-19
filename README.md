# Word → PDF Converter

A mini full‑stack app for converting `.doc`/`.docx` files to downloadable PDFs. The React/Tailwind frontend lets users pick a Word document and sends it to the Node/Express backend, which performs the conversion with `docx-pdf` and returns the generated file.

## Features
- Upload a single Word document and convert it with one click
- Automatic PDF download with preserved original filename
- Success and error messaging for basic UX feedback
- Multer-based storage plus CORS-enabled API to support local dev

## Tech Stack
- Frontend: React 19 + Vite, Tailwind CSS 4, Axios, React Icons
- Backend: Node.js, Express 5, Multer, docx-pdf, Nodemon for local dev

## Repository Layout
```
PDF_C/
├── Backend/          # Express server and conversion logic
│   ├── uploads/      # Incoming Word files (gitignored)
│   └── files/        # Generated PDFs (gitignored)
└── Frontend/         # React client served by Vite
    └── src/          # UI components (Navbar, Home, Footer, etc.)
```

## Prerequisites
- Node.js 18+ and npm
- Windows/macOS/Linux capable of running native Node binaries
- (Optional) A PDF reader to open converted files

## Setup & Development
1. **Install backend deps**
   ```bash
   cd Backend
   npm install
   ```
2. **Start the conversion API**
   ```bash
   npm run start
   ```
   - Runs on `http://localhost:3000`
   - Ensure `uploads/` and `files/` folders exist (create them if missing)
3. **Install frontend deps**
   ```bash
   cd ../Frontend
   npm install
   ```
4. **Run the Vite dev server**
   ```bash
   npm run dev
   ```
   - Vite prints a local URL (usually `http://localhost:5173`)
   - The UI expects the backend at `http://localhost:3000`

## Usage
1. Visit the Vite dev URL.
2. Click `Choose File`, pick a `.doc` or `.docx`.
3. Press `Convert File`.
4. After a successful response, the PDF auto-downloads; the status text reads “File Converted Successfully.”

## API Reference
`POST /convertFile`
- Form field: `file` (single file, `.doc`/`.docx`)
- Response: `application/pdf` binary stream; downloaded by the frontend
- Errors:
  - `400` when no file is provided
  - `500` on conversion failures

## Production Notes
- Replace hard-coded URLs with environment variables (e.g., `VITE_API_BASE_URL`) before deployment.
- Consider validating file size/type and clearing old files from `uploads/`/`files/`.
- Use a more robust converter (LibreOffice, Cloud APIs) for complex layouts.

## Future Enhancements
- Drag-and-drop uploader with progress indicators
- Batch conversions and conversion history
- Docker compose for one-command setup
- Authentication or rate limiting for public deployments

Happy converting!
