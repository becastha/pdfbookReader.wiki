#Database Design 
## Schema


## ER diagram

``` mermaid
erDiagram
    documents ||--o{ pages : "has"
    documents ||--o{ document_outline : "has"
    pages ||--o{ content_blocks : "contains"
    pages ||--o{ images : "contains"
    pages ||--o{ tables_extracted : "contains"
    document_outline ||--o{ document_outline : "parent-child"
    content_blocks ||--o| images : "linked to"
    content_blocks ||--o| tables_extracted : "linked to"

    documents {
        uuid id PK
        varchar title
        varchar author
        varchar creator
        int page_count
        varchar file_path
        varchar file_hash UK
        bigint file_size_bytes
        varchar language
        timestamp created_at
        timestamp extracted_at
    }

    pages {
        uuid id PK
        uuid document_id FK
        int page_number
        text raw_text
        real width_points
        real height_points
    }

    content_blocks {
        uuid id PK
        uuid page_id FK
        enum block_type
        text content
        real position_x
        real position_y
        real width
        real height
        int sequence
        real font_size
        varchar font_name
        real confidence
    }

    document_outline {
        uuid id PK
        uuid document_id FK
        uuid parent_id FK
        varchar title
        int level
        int page_number
        uuid start_block_id FK
        int sort_order
    }

    images {
        uuid id PK
        uuid page_id FK
        uuid content_block_id FK
        varchar file_path
        varchar format
        int width_px
        int height_px
        int file_size_bytes
        text alt_text
        real position_x
        real position_y
    }

    tables_extracted {
        uuid id PK
        uuid page_id FK
        uuid content_block_id FK
        int row_count
        int column_count
        jsonb table_data
        real position_x
        real position_y
        real width
        real height
    }
```