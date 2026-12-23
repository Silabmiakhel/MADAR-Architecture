# قرارداد
EvidenceGranularity: AtomicClaim, Sentence, SemanticPassage, Section, Chapter, Composite.
EvidenceSpan: source_id:SourceId, edition_id:EditionId, start_byte:u64, end_byte:u64, snapshot_id:SnapshotId. Half-open UTF-8 byte ranges in original text; normalized search offsets not interchangeable.
GranularityDecision: UseCurrent, ExpandParent, IncludeRelatedSpan, RetrieveAdditionalEvidence, InsufficientEvidence.
DNA: evidence_id,source_id,edition_id,parent_id,granularity,start_byte,end_byte,page_refs,required_span_refs,condition_refs,exception_refs,concept_refs,token_count,tokenizer_version,snapshot_id,validation_status. Extend existing Evidence DNA.