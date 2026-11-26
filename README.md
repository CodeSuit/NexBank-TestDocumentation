# NexBank Documentation – Source-Derived

- **Version:** 1.0
- **Last updated:** 2026-11-26
- **Status:** Draft – source review; runtime verification pending
- **Evidence:** Uploaded `NexBank(4).zip`

## Purpose
Enterprise technical, functional, architecture, database, API, security and QA documentation for the uploaded NexBank source.

## Discovery summary
- 282 relevant source/configuration/documentation files inventoried after excluding `.vs`, `bin`, `obj` and package-cache content.
- 57 ASP.NET Web Forms pages.
- 9 `.ashx` HTTP handler implementations.
- 36 SQL tables; 14 stored procedure declarations; 5 view declarations.
- Separate `NexBank.Api` project contains controller routes but its README states it is a class library without a configured HTTP host.
- Runtime build, deployment, database execution, security penetration testing and functional test execution were not performed.

## GitHub publication warning
The source archive contains plaintext database credentials in configuration. **Rotate the exposed password immediately.** Do not publish the original config unchanged or copy secrets into documentation. Remove secrets from Git history and use protected deployment configuration. This documentation intentionally omits credential values.

## Structure
`01`–`20` detailed docs; `diagrams/` Mermaid diagrams; `inventories/` Excel workbooks (including full archive file inventory); `templates/` reusable QA/change templates.

## Status
All test execution statuses are `Not Executed`. Features are described as source-backed, partial or TBD; source presence does not equal runtime verification.
