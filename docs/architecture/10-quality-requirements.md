# 10. Quality requirements

## Quality tree

```mermaid
flowchart LR
  Quality["Quality"] --> Privacy["Privacy"]
  Quality --> Correct["Structure correctness"]
  Quality --> Robust["Robustness"]
  Quality --> Resp["Responsiveness"]
  Quality --> Maint["Maintainability"]
  Quality --> Access["Accessibility"]
  Privacy --> QS1["QS-01 files stay local"]
  Correct --> QS2["QS-02 heading and table rules"]
  Robust --> QS3["QS-03 scanned page OCR"]
  Resp --> QS4["QS-04 at most two conversions"]
  Resp --> QS5["QS-05 large preview capped"]
  Robust --> QS6["QS-06 CLEAR ignores late results"]
  Maint --> QS7["QS-07 strict type check"]
  Access --> QS8["QS-08 tree and status roles"]
```

## Quality scenarios

The measures come from constants and rules in the code. None is a service-level target that the repo states.

| ID | Quality | Stimulus | Expected response | Measure in code | Verified by |
|----|---------|----------|-------------------|-----------------|-------------|
| QS-01 | Privacy | A user drops a PDF | The file is read in the browser. No upload code exists. | No `fetch` or upload of user files in `src/` | Reading only. No test. |
| QS-02 | Structure correctness | Lines with a font size at least 1.15 times the body size | Classified as a heading. Level comes from the size rank. | `isHeadingSize` in `src/lib/structurer.ts` | `src/lib/structurer.test.ts` |
| QS-03 | Robustness | A PDF page with fewer than 12 text characters | The page is rendered and OCR is used. | `SCANNED_PAGE_CHAR_THRESHOLD` in `src/lib/pdfConverter.ts` | Reading only. No test. |
| QS-04 | Responsiveness | A folder with many convertible files | At most two files convert at the same time | `CONCURRENCY` in `src/lib/convertController.ts` | Reading only. No test. |
| QS-05 | Responsiveness | A very large result | The preview shows at most 400000 characters. The full JSON is still downloadable. | `DISPLAY_CAP` in `src/components/Inspector.tsx` | Reading only. No test. |
| QS-06 | Robustness | CLEAR is pressed while conversions run | Late results do not change the cleared workspace | `runRef` in `src/App.tsx` | Reading only. No test. |
| QS-07 | Maintainability | A change that breaks types | `npm run build` fails at `tsc --noEmit` | `tsconfig.json` strict options | Build step in `.github/workflows/deploy.yml` |
| QS-08 | Accessibility | A screen reader reads the tree and counters | Tree items and status regions have roles and labels | `role` and `aria-label` in `src/components/FileTree.tsx`, `src/App.tsx` | Reading only. No audit. |
