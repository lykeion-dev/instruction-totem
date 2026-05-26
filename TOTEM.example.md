# TOTEM — Active Instructions

**Backup first before edit**
**YOU MUST NOT DELETE OR OVERWRITE INSTRUCTIONS OF OTHER SESSIONS**

## agent:main:discord:channel:1234567890123456789 — 2026-05-26 10:00

**Expires:** 2026-05-27 10:00

**Original Instruction (verbatim):**
Build a REST API for a blog platform with the following requirements:
- Endpoints: /posts, /posts/:id, /comments
- Use Express.js with SQLite
- Include CRUD operations for posts and comments
- Add input validation and error handling
- Write unit tests for all endpoints

**Scope:**
- Backend API only (no frontend)
- SQLite for data storage
- No authentication required for this phase

**Constraints:**
- Must run on port 3000
- No external database dependencies
- Follow RESTful conventions

**Reference Files:**
- `projects/blog-api/design.md` — architecture decisions
- `projects/blog-api/schema.sql` — database schema

**Amendments:**
- [2026-05-26 11:30] Also add a /health endpoint that returns { status: "ok" }
- [2026-05-26 14:00] Add rate limiting: max 100 requests per minute per IP

**Status:** active

---

## agent:main:webchat — 2026-05-25 09:00

**Expires:** 2026-05-26 09:00

**Original Instruction (verbatim):**
Update the documentation for the authentication module. Include:
- Setup instructions
- Configuration options
- API reference for the login/logout endpoints
- Troubleshooting section

**Scope:**
- docs/authentication.md only
- Do not modify source code

**Reference Files:**
- `src/auth/` — source code to document
- `docs/style-guide.md` — documentation style

**Status:** ✅ Complete — archived
