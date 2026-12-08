# German Tax Filing Service

The German Tax Filing Service provides an MCP interface for German tax compliance workflows using ELSTER. It supports validation, PDF preview and filing operations for supported tax data types. Filing actions may transmit data to ELSTER; review the operation and its simulation/production behavior before use.

- **MCP Registry name:** `io.github.simon-ai-labs/filing-service-api`
- **Transport:** Streamable HTTP
- **Endpoint:** <https://filing-service-api.simon-ai-enterprise.de/mcp>
- **Authentication:** Required `X-API-Key` header. Obtain a key through the [SIMON AI LABS customer portal](https://www.simon-ai-enterprise.de/portal).
- **Implementation:** Maintained in the private [`filing-service-api`](https://github.com/simon-ai-labs/filing-service-api) repository.

The MCP server exposes tools for discovering filing routes, retrieving contracts and templates, validating filings, generating previews, decoding documents, simulating or submitting filings, fetching available filing answers, and explaining documented fields and rules. Availability depends on the selected route and the caller's access grants.

**Important:** Do not submit real taxpayer data unless authorized. A production filing can transmit information to ELSTER. The service is not legal or tax advice; verify the data and the destination before any transmission.
