# Health Vietnam MCP Tools Reference

Endpoint: `https://healthvietnam.com/mcp` (Streamable HTTP, zero authentication, CC BY 4.0).
Install upstream skill collection directly: `npx skills add healthvietnam/healthvietnam.com`

## Live Read-Only Tools (12)

- `search_medical_guides(query, lang, limit)` — hybrid FTS5 + semantic search over evidence-based medical articles
- `get_medical_knowledge_graph(slug, topic, hub, tool, lang)` — 2-level medical knowledge graph
- `search_medical_hubs(query, kind, lang, limit)` — ICD-10 conditions, WHO ATC drugs, and vaccine hubs
- `list_health_topics(lang)` — specialties, subcategories, counts, canonical URLs
- `recommend_clinical_tools(query, lab_keys, limit, lang)` — match natural-language queries or lab keys across 41 web tools / 37 stateless MCP calculators
- `calculate_health_metric(tool, inputs, lang)` — deterministic WHO Asia-Pacific clinical calculations
- `get_clinical_methodology(tool, lang)` — formulas, references, and Vietnam WHO-APAC thresholds
- `get_health_quiz_methodology(quiz, lang)` — deterministic scoring methodology across 38 quizzes
- `calculate_vn_salary_benefits(tool, inputs, lang)` — Vietnam 2026 Salary, PIT & BHXH calculator
- `search_medical_directory(query, province, facility_type, specialty, bhyt_only, international_only, lang, limit)` — 134,700+ Vietnam medical facilities
- `search_healthcare_jobs(query, track, category, sector, profession, city, province, companySize, license, includeKnowledge, scope, lang, limit)` — Vietnam healthcare jobs
- `get_career_knowledge_graph(kind, slug, lang)` — Healthcare career knowledge graph
