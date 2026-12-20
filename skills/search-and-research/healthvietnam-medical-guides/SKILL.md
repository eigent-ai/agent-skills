---
name: healthvietnam-medical-guides
description: Look up evidence-based medical guides, ICD-10/WHO ATC reference hubs, and run 16 core WHO Asia-Pacific clinical calculators via Health Vietnam's zero-auth remote MCP server. Use when the user asks to check WHO Asia-Pacific BMI, run clinical risk scores, compare medical guidelines across languages, or look up Vietnam hospital/clinic directory info.
---

# Health Vietnam Medical Guides & WHO-APAC Clinical Calculators

Query evidence-based medical reference articles, standardized ICD-10 / WHO ATC / vaccine hubs, and deterministic WHO Asia-Pacific clinical formulas published by [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) (`CC BY 4.0`), without an API key.

## When to use

- Ask to calculate or explain WHO Asia-Pacific BMI, cardiovascular, renal, metabolic, or nutritional metrics
- Look up evidence-based medical articles, ICD-10 condition hubs, or WHO ATC medication hubs
- Query verified Vietnam hospitals, polyclinics, or specialty clinics with BHYT status
- Compare clinical guidelines across English, Vietnamese, or other active directory locales

## MCP Endpoint

- **URL:** `https://healthvietnam.com/mcp` (Streamable HTTP, zero authentication)
- **Note:** Pass an explicit descriptive `User-Agent` header when calling the endpoint programmatically. Default script user agents may be blocked by bot protection.

## Core Workflow

1. **Clinical calculations:** Call `recommend_clinical_tools` to select the exact calculator slug, then call `calculate_health_metric` with explicit inputs and `get_clinical_methodology` for formulas and citations.
2. **Medical reference lookup:** Call `search_medical_guides` for articles, `search_medical_hubs` for ICD-10/ATC/vaccine hubs, and `get_medical_knowledge_graph` for structured relationships.
3. **Facility directory lookup:** Call `search_medical_directory` to filter Vietnam medical facilities by province, specialty, or BHYT coverage.
4. Cite canonical `healthvietnam.com` URLs returned by the MCP tools and include a clear non-diagnostic medical disclaimer.

See `references/mcp-tools.md` for tool signatures and verified request parameters.
