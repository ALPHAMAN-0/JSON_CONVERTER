# 1. Introduction and goals

## Purpose

JSON Converter turns PDF files and images into structured JSON. It runs entirely in the browser. A user can drop one file or a whole folder. Each convertible file becomes its own JSON document. A folder upload is shown as a collapsible tree, and a combined workspace.json file mirrors that tree. (Source: `README.md`)

## Key features

- PDF to JSON using the PDF text layer, keeping reading order and positions (`README.md`).
- Image to JSON using OCR for PNG, JPG, WEBP, BMP, GIF and AVIF (`README.md`, `src/lib/imageConverter.ts`).
- OCR fallback for PDF pages with almost no text layer (`src/lib/pdfConverter.ts`).
- Structure detection: headings with levels, paragraphs, list items, key-value pairs and tables (`src/lib/structurer.ts`).
- Folder upload with a file tree and a per-file status (`src/components/FileTree.tsx`, `src/lib/treeBuilder.ts`).
- Per-file copy and download, and a combined workspace download (`src/components/Inspector.tsx`, `src/lib/exporter.ts`).

## Top quality goals

The order is inferred from the README and the code. The repo does not rank them.

1. **Privacy.** Files never leave the browser (`README.md`, footer text in `src/App.tsx`).
2. **Useful structure.** Output contains typed blocks with positions, not only plain text (`src/types.ts`).
3. **Works on scanned input.** Scanned PDF pages and images go through OCR (`src/lib/pdfConverter.ts`, `src/lib/ocr.ts`).
4. **Responsive batch work.** Several files convert at once, with live progress and a cap on parallel work (`src/lib/convertController.ts`).
5. **Maintainable code.** Strict TypeScript and colocated unit tests for the structuring and tree logic (`tsconfig.json`, `src/lib/structurer.test.ts`, `src/lib/treeBuilder.test.ts`).

## Stakeholders

| Role | Concern |
|------|---------|
| Repository maintainers (inferred from the GitHub links in `README.md`) | Build, test, deploy and evolve the app |
| People who convert documents with the live site | Private processing, correct JSON, folder support |
| Contributors | Follow the conventions in `ARCHITECTURE.md` and this arc42 set |
