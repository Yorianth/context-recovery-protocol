# Topic: Building a REST API for a todo app
# Date: 2026-05-18
# Status: active

## Background
Building a simple REST API with Node.js + Express for a todo application. This is a learning project to practice API design.

## Current Progress
- Express server set up, running on port 3000
- GET /todos endpoint working, returns mock data
- Started POST /todos but validation is incomplete

## Next Steps
- Finish POST /todos validation (title required, max 100 chars)
- Add PUT /todos/:id endpoint
- Add DELETE /todos/:id endpoint
- Connect to SQLite database (currently using in-memory array)

## Key Decisions
- Chose Express over Fastify for simpler learning curve
- Using in-memory array first, will migrate to SQLite later
- No authentication for now, will add in a future conversation
