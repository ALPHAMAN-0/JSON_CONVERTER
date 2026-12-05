# 10. Quality requirements

This section lists the quality characteristics the app is built for, and the scenarios that test
them. The ISO 25010 names are used.

## Quality tree

```mermaid
flowchart LR
    Quality["Quality"] --> Security["Security (privacy)"]
    Quality --> Perf["Performance efficiency"]
    Quality --> Rel["Reliability"]
    Quality --> Maint["Maintainability"]
    Quality --> Usab["Usability"]
    Security --> QS1["QS-01 files stay local"]
    Perf --> QS4["QS-04 at most two conversions"]
    Perf --> QS3["QS-03 scanned page OCR"]
    Perf --> QS5["QS-05 large preview capped"]
    Rel --> QS2["QS-02 heading and table rules"]
    Rel --> QS6["QS-06 CLEAR ignores late results"]
    Maint --> QS7["QS-07 strict type check"]
    Usab --> QS8["QS-08 tree and status roles"]
```

## Quality scenarios

Each scenario reads: source, stimulus, response. A measure is given only when the code or the
README states one. Otherwise it says `Target not defined`.

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Security (privacy) | A visitor drops a PDF. The file is read in the browser and no upload occurs. | Target not defined. No `fetch` or upload of user files in `src/`. | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-02 | Reliability (correct structure) | A line has a font size of at least 1.15 times the body size. The line is classified as a heading, and its level comes from the size rank. | Ratio 1.15 (`isHeadingSize` in `src/lib/structurer.ts`). Covered by `src/lib/structurer.test.ts`. | FR-04 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-03 | Reliability (scanned pages) | A PDF page has fewer than 12 text characters. The page is rendered and OCR is used. | 12 characters (`SCANNED_PAGE_CHAR_THRESHOLD` in `src/lib/pdfConverter.ts`). Target not defined beyond that. | FR-03 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-04 | Performance efficiency | A folder has many convertible files. Conversions run in parallel. | Two at a time (`CONCURRENCY` in `src/lib/convertController.ts`). | FR-14 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-05 | Performance efficiency | A very large result is shown. The preview shows a capped part, and the full JSON is downloadable. | 400000 characters (`DISPLAY_CAP` in `src/components/Inspector.tsx`). | FR-17, NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-06 | Reliability (cancel) | CLEAR is pressed while conversions run. Late results must not change the cleared workspace. | Target not defined. The run counter `runRef` in `src/App.tsx` guards this. | FR-15 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-07 | Maintainability | A change breaks the types. The build must fail. | Strict options in `tsconfig.json`. The build step fails at `tsc --noEmit` (`.github/workflows/deploy.yml`). | NFR-02, NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-08 | Usability (accessibility) | A screen reader reads the tree and the counters. Tree items and status regions have roles and labels. | Target not defined. No accessibility audit. | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

**Evidence:** `src/lib/structurer.ts`, `src/lib/pdfConverter.ts`, `src/lib/convertController.ts`, `src/components/Inspector.tsx`, `src/App.tsx`, `tsconfig.json`, `.github/workflows/deploy.yml`
