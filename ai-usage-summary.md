# 🤖 AI Usage Summary

## Tools Used
- ChatGPT
- Cursor (for code suggestions and debugging)
- GitHub Copilot (optional assistance)

---

## 🧠 How AI Was Used

### 1. System Design
- Used AI to design overall architecture (Frontend + Backend + DB + LLM)
- Decided graph-based modeling for SAP O2C flow

---

### 2. Backend Development
- Generated Express routes for graph and chat APIs
- Designed Prisma queries for relational data
- Implemented stats aggregation

---

### 3. Graph Modeling
- Designed node-edge structure
- Fixed duplicate edges using Set
- Created relationship mappings:
  - Customer → Sales Order
  - Sales Order → Delivery
  - Delivery → Billing

---

### 4. LLM Integration
- Built Natural Language → SQL pipeline
- Used Groq API for fast inference
- Implemented:
  - SQL generation
  - SQL validation
  - SQL sanitization

---

### 5. Guardrails
- Restricted queries to SELECT only
- Blocked unsafe operations (DROP, DELETE)
- Added domain-level filtering (SAP O2C only)

---

### 6. Debugging Process
- Fixed CORS issues during deployment
- Solved frontend-backend connection issues
- Debugged null revenue aggregation
- Fixed environment variable handling

---

## 🔁 Iteration Workflow

1. Generate code using AI
2. Test locally
3. Debug using AI prompts
4. Refine logic manually
5. Deploy and re-test

---

## 🚀 Key Learnings

- AI accelerates development significantly
- Requires manual validation for correctness
- Helpful for debugging complex issues quickly