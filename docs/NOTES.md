# INGESTION
- Supported files: pdf, docx, xlsx, pptx, html, csv, png, jpeg
- Adaptive chunking for choosing the chunk size/method - [Adaptive chunking](https://github.com/ekimetrics/adaptive-chunking)
(why?)
- Tenacity library for callback when updating ingestion status

Open Questions:
- What do we do with files needed for the course but are not supported for ingestion? (store them just for view)
- Which is the best model for sparse

Future Improvements:
- Drive course uploads
- HMAC for updatinng the ingestion status

# RETRIEVAL
- Models: Qwen3-Embedding-4B (dense, same as ingestion), BM25 (sparse), Qwen3-Reranker-0.6B
- Threshold: 

Open questions:
- Which is the best threshold? 
- How many chunks the platform will retrieve?

# GENERATE RESPONSE
Response types (now):
- Text or Mermaid diagram, generated as a free answer; the student picks the type, Laravel sends its instruction text from the DB
- Clarification threads use POST /generate/general; answers are labeled "Not from your course materials"


Future Improvements: 


# FUTURE IMPROVEMENTS
- Token based limit for users. 
- Clarification threads for understaning courses requirements. 
- Stream the generated response
- Structured response types (quiz, info card) in every mode (diagram: structured-response page):
  - A reply is a list of typed parts: `{type, version, data}`. Free text is `[{type: "text"}]`
  - The student picks the type; Laravel checks it's an allowed type and sends its instruction text from the DB. All types work in every mode (course, clarification thread, usual chat)
  - Text: plain Markdown generation. Structured types: JSON constrained by the format's schema (Pydantic in Python), then content checks (one correct option, unique ids, valid [n] in course mode); retry once on failure. Outside a course a quiz is built from the model's own knowledge: no citations, no concept_id
  - Python splits the output: `parts` (student view) + `private` (answer key) + `citations` + `summary` (short text used in history instead of the JSON)
  - DB: `messages`, `message_parts` (type, schema_version, data JSON), `message_citations`, `quiz_items` (correct option, explanation, concept_id; never sent to the frontend), `quiz_attempts` (input for BKT)
  - Frontend: renderer per type (Markdown, QuizCard, MermaidView, InfoCard), Zod check; unknown type or broken Mermaid → fallback to text/source
  - Quiz answer: `POST /quiz-items/{id}/attempts` → Laravel grades against the key, stores the attempt, updates BKT
  - Schemas: one JSON Schema per format → generate Pydantic + Zod so they don't drift
- Clarification thread quick check: on "all clear", 1 multiple-choice question from the anchor's cited chunks, graded against the server-side answer key, logged for BKT (skippable; skipped when the anchor has no citations)

# EXTRA
- pozele in limba romana pentru prezentare licenta