#Database Design 
## Schema
```sql
-- PDF Reader Database Schema
-- Database: PostgreSQL

-- TABLE: documents
-- Purpose: Stores metadata about each PDF file
CREATE TABLE documents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title           VARCHAR(500),
    author          VARCHAR(255),
    creator         VARCHAR(255),           -- Tool that created PDF (e.g., "Canva")
    page_count      INTEGER NOT NULL,
    file_path       VARCHAR(1000) NOT NULL, -- Path to original PDF
    file_hash       VARCHAR(64),            -- SHA-256 hash for deduplication
    file_size_bytes BIGINT,
    language        VARCHAR(10),            -- e.g., 'en', 'ja', 'en-AU'
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    extracted_at    TIMESTAMP WITH TIME ZONE, -- NULL if still processing
    
    CONSTRAINT unique_file_hash UNIQUE (file_hash)
);

-- Index for quick lookups
CREATE INDEX idx_documents_title ON documents(title);
CREATE INDEX idx_documents_author ON documents(author);
CREATE INDEX idx_documents_created_at ON documents(created_at);


-- TABLE: pages
-- Purpose: Stores each page of a document

CREATE TABLE pages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id     UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
    page_number     INTEGER NOT NULL,
    raw_text        TEXT,                   -- Full extracted text for search
    width_points    REAL,                   -- Page width in PDF points (1 point = 1/72 inch)
    height_points   REAL,                   -- Page height in PDF points
    
    CONSTRAINT unique_page_per_doc UNIQUE (document_id, page_number)
);

-- Index for common queries
CREATE INDEX idx_pages_document_id ON pages(document_id);
CREATE INDEX idx_pages_raw_text_search ON pages USING GIN(to_tsvector('english', raw_text));


-- TABLE: content_blocks
-- Purpose: Individual content elements on a page

CREATE TYPE content_type AS ENUM ('paragraph', 'heading', 'image', 'table', 'list', 'code', 'caption');

CREATE TABLE content_blocks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    page_id         UUID NOT NULL REFERENCES pages(id) ON DELETE CASCADE,
    block_type      content_type NOT NULL,
    content         TEXT,                   -- Text content OR image path
    
    -- Position on page (PDF coordinate system)
    position_x      REAL,                   -- X from left edge
    position_y      REAL,                   -- Y from top edge
    width           REAL,
    height          REAL,
    
    -- Reading order
    sequence        INTEGER NOT NULL,       -- Order within the page (1, 2, 3...)
    
    -- Additional metadata
    font_size       REAL,                   -- Detected font size (useful for headings)
    font_name       VARCHAR(255),
    confidence      REAL                    -- Extraction confidence (0.0 - 1.0)
);

-- Index for queries
CREATE INDEX idx_content_blocks_page_id ON content_blocks(page_id);
CREATE INDEX idx_content_blocks_type ON content_blocks(block_type);
CREATE INDEX idx_content_blocks_sequence ON content_blocks(page_id, sequence);


-- TABLE: document_outline
-- Purpose: Table of Contents / Chapter structure
-- Self-referencing for nested hierarchy

CREATE TABLE document_outline (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id     UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
    parent_id       UUID REFERENCES document_outline(id) ON DELETE CASCADE,
    
    title           VARCHAR(500) NOT NULL,  -- "Chapter 1: Introduction"
    level           INTEGER NOT NULL,       -- 1=chapter, 2=section, 3=subsection
    page_number     INTEGER NOT NULL,       -- Which page this section starts on
    
    -- link to specific content block where this section starts
    start_block_id  UUID REFERENCES content_blocks(id) ON DELETE SET NULL,
    
    sort_order      INTEGER NOT NULL        -- Order among siblings
);

-- Index for queries
CREATE INDEX idx_document_outline_document_id ON document_outline(document_id);
CREATE INDEX idx_document_outline_parent_id ON document_outline(parent_id);


-- TABLE: images
-- Purpose: Extracted images from PDFs

CREATE TABLE images (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    page_id         UUID NOT NULL REFERENCES pages(id) ON DELETE CASCADE,
    content_block_id UUID REFERENCES content_blocks(id) ON DELETE SET NULL,
    
    file_path       VARCHAR(1000) NOT NULL, -- Path to extracted image [right now we will be keeping it in local but we later cloud]
    format          VARCHAR(10),            -- 'png', 'jpg', 'webp' 
    width_px        INTEGER,
    height_px       INTEGER,
    file_size_bytes INTEGER,
    
    alt_text        TEXT,                   -- OCR 
    
    -- Position on page
    position_x      REAL,
    position_y      REAL
);

CREATE INDEX idx_images_page_id ON images(page_id);



-- TABLE: tables_extracted  
-- Purpose: Structured table data extracted from PDFs

CREATE TABLE tables_extracted (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    page_id         UUID NOT NULL REFERENCES pages(id) ON DELETE CASCADE,
    content_block_id UUID REFERENCES content_blocks(id) ON DELETE SET NULL,
    
    row_count       INTEGER,
    column_count    INTEGER,
    table_data      JSONB,                  -- Structured table as JSON
                                            -- e.g., [["Header1", "Header2"], ["Row1Col1", "Row1Col2"]]
    
    -- Position on page
    position_x      REAL,
    position_y      REAL,
    width           REAL,
    height          REAL
);

CREATE INDEX idx_tables_page_id ON tables_extracted(page_id);

```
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