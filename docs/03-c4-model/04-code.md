# C4 Level 4: Code, output data model

This diagram shows the classes and fields of the JSON output, as declared in `src/types.ts`. The
app keeps no database, so the output shape is the only data model with clear entities. It is for
developers.

```mermaid
classDiagram
    class ConversionResult {
        +converter name and version
        +source fileName kind mimeType sizeBytes lastModified
        +string convertedAt
        +ConversionStats stats
    }
    class Document {
        +int pageCount
        +metadata optional
        +string fullText
    }
    class PageResult {
        +int pageNumber
        +number width
        +number height
        +extractionMethod text-layer or ocr
    }
    class Block {
        <<abstract>>
        +string id
        +BlockType type
        +string text
        +BBox bbox
        +number confidence optional
    }
    class HeadingBlock {
        +int level
    }
    class ParagraphBlock
    class ListItemBlock {
        +string marker
    }
    class KeyValueBlock {
        +string key
        +string value
    }
    class TableBlock {
        +int columnCount
        +string rows
    }
    ConversionResult "1" *-- "1" Document : contains
    Document "1" *-- "many" PageResult : has pages
    PageResult "1" *-- "many" Block : has blocks
    Block <|-- HeadingBlock
    Block <|-- ParagraphBlock
    Block <|-- ListItemBlock
    Block <|-- KeyValueBlock
    Block <|-- TableBlock
```

The diagram leaves out `BBox` (`x`, `y`, `width`, `height`) and `ConversionStats` (counts of
blocks, words, characters, headings, paragraphs, list items, key-values and tables). `TableBlock.rows`
is a list of rows, each a list of strings. Field values in the actual output are not copied here.

**Evidence:** `src/types.ts`, `src/lib/resultBuilder.ts`, `README.md`
