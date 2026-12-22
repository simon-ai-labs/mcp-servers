# European & German E-Invoicing Service

The European & German E-Invoicing Service provides MCP access to operations for validating, reading, generating, converting and rendering electronic invoices, including XRechnung, ZUGFeRD/Factur-X and Peppol documents.

- **MCP Registry name:** `io.github.simon-ai-labs/invoice-service-api`
- **Transport:** Streamable HTTP
- **Endpoint:** <https://invoice-service-api.simon-ai-enterprise.de/mcp>
- **Authentication:** Required `X-API-Key` header. Obtain a key through the [SIMON AI LABS customer portal](https://www.simon-ai-enterprise.de/portal).

## Getting access

1. Subscribe to the *European & German E-Invoicing Service* on [Google Cloud Marketplace](https://console.cloud.google.com/marketplace/product/simon-ai-artifactory/invoice-service-api). Plans and prices are shown there; purchase and billing run through Google Cloud Marketplace.
2. After buying, open your [Marketplace orders](https://console.cloud.google.com/marketplace/orders) and select **Register with Provider**. Google sends you to the [SIMON AI LABS customer portal](https://www.simon-ai-enterprise.de/portal).
3. Sign in there with the same Google account and create an API key.

## Example client configuration

For Visual Studio Code, add this to `.vscode/mcp.json`. VS Code asks for the API key when the server starts, so the key is not written to the file:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "invoice-api-key",
      "description": "SIMON AI LABS API key",
      "password": true
    }
  ],
  "servers": {
    "e-invoicing": {
      "type": "http",
      "url": "https://invoice-service-api.simon-ai-enterprise.de/mcp",
      "headers": {
        "X-API-Key": "${input:invoice-api-key}"
      }
    }
  }
}
```

Other MCP clients need the same three values: Streamable HTTP transport, the endpoint URL and the `X-API-Key` header. Never commit the key to a repository.

## Usage note

The service validates invoice documents against supported standards; check the response and applicable application rules before using generated or converted output.
