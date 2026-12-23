# تکنالوژی‌ها
Hierarchical Retrieval, Metadata Filtering, Adaptive Retrieval, Roaring Bitmap (conditional), Inverted Index, Block-Max WAND (conditional), HNSW Filtering, Cross-Domain Routing, Cost-Based Routing.
Rust: tantivy, qdrant-client, roaring, petgraph, moka, serde, sqlx, tracing, criterion, proptest. HashMap/HashSet/BinaryHeap/VecDeque/Arc/BitSet. Bitmap only if benchmark; existing backend filters first; no custom engine. Dedup global IDs.
منابع معرفی‌شده بدون بازبینی آنلاین تازه:
https://qdrant.tech/documentation/concepts/filtering/
https://qdrant.tech/documentation/concepts/indexing/
https://github.com/quickwit-oss/tantivy
https://roaringbitmap.org/
https://nlp.stanford.edu/IR-book/
https://docs.rs/petgraph/