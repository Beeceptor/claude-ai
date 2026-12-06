---
name: mock-api-from-spec
description: Build a working mock API on Beeceptor from sample JSON, API docs, an OpenAPI spec, a PDF, a link, or a plain-language description. Use whenever the user wants to mock, stub, fake, or virtualize an API or third-party dependency, needs a test/sandbox version of a service, or says "create an endpoint" or "mock rules" — even if they don't mention Beeceptor by name.
---

# Mock an API on Beeceptor

Use the Beeceptor MCP tools to build the mock. Do not just print JSON for the user to paste.

## Workflow

1. **Confirm the account and target.** Before changing anything, check which Beeceptor account is connected and which endpoint to use. If the user names an existing endpoint, inspect its current rules first. If they don't, create a new endpoint and tell them its name.
2. **Gather the contract.** Take it from whatever the user supplied: sample JSON, docs, a spec, a link, or a description. Ask only if method, path, or response shape is genuinely unclear.
3. **Create rules.** For each route, set method, path, status code, headers (at least `Content-Type`), and body. Cover the happy path first, then the error cases the docs or user mention (400, 401, 404, 429, 500).
4. **Order matters.** Specific rules must come before broader or catch-all rules. Reorder if needed.
5. **Make data realistic.** Use field names and types from the contract; avoid placeholder values like "string" or 0. Use dynamic or stateful responses only when the user needs behavior that changes between calls.
6. **Verify.** Give the user the endpoint's mock URL and a ready-to-run `curl` for each rule created, with the expected status and body.

## Rules of thumb

- Only modify the endpoint the user named. Never delete rules or request history unless asked.
- If a tool call fails because of plan or permission limits, say so plainly and suggest what can still be done.
- End with a short summary: endpoint, rules created (method, path, status), and curl commands.
