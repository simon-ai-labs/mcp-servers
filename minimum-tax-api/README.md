# Pillar Two & CbC Reporting Service

The Pillar Two & CbC Reporting Service provides MCP tools to read, generate and validate OECD GloBE Information Return (GIR) and Country-by-Country Reporting (CbCR) XML documents. It does not calculate Pillar Two tax or submit returns to a tax authority.

- **MCP Registry name:** `io.github.simon-ai-labs/minimum-tax-api`
- **Transport:** Streamable HTTP
- **Endpoint:** <https://minimum-tax-service-api.simon-ai-enterprise.de/mcp>
- **Authentication:** Required `X-API-Key` header. Obtain a key through the [SIMON AI LABS customer portal](https://www.simon-ai-enterprise.de/portal).
- **Implementation:** Maintained in the private [`minimum-tax-api`](https://github.com/simon-ai-labs/minimum-tax-api) repository.

The server offers document reading, generation and validation, GIR rule and field lookups, capabilities discovery and status-message operations. A successful payload validation is not a tax calculation, filing, or confirmation of acceptance by an authority. Review validation scope and warnings, including any jurisdiction-specific limitations.
