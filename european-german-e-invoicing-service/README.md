# European & German E-Invoicing Service

The European & German E-Invoicing Service provides MCP access to operations for validating, reading, generating, converting and rendering electronic invoices, including XRechnung, ZUGFeRD/Factur-X and Peppol documents.

- **MCP Registry name:** `io.github.simon-ai-labs/invoice-service-api`
- **Transport:** Streamable HTTP
- **Endpoint:** <https://invoice-service-api.simon-ai-enterprise.de/mcp>
- **Authentication:** Required `X-API-Key` header. Obtain a key through the [SIMON AI LABS customer portal](https://www.simon-ai-enterprise.de/portal).


Connect an MCP client using Streamable HTTP and configure the endpoint and API key as a secret. The service validates invoice documents against supported standards; check the response and applicable application rules before using generated or converted output.
