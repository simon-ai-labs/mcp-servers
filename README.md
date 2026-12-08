# SIMON AI LABS MCP servers

Public documentation for the SIMON AI LABS MCP servers listed under `io.github.simon-ai-labs/*` in the MCP Registry. Server implementations remain in their respective private repositories; this repository contains public descriptions and MCP Registry manifests.

| Server | Documentation | Service |
|---|---|---|
| German Tax Filing Service | [german-tax-filing-service](german-tax-filing-service/README.md) | Validate, preview and submit German tax filings through ELSTER. |
| European & German E-Invoicing Service | [european-german-e-invoicing-service](european-german-e-invoicing-service/README.md) | Validate, generate, convert and render XRechnung, ZUGFeRD/Factur-X and Peppol e-invoices. |
| Pillar Two & CbC Reporting Service | [pillar-two-cbc-reporting-service](pillar-two-cbc-reporting-service/README.md) | Read, generate and validate OECD GloBE Information Return (GIR) and Country-by-Country Reporting (CbCR) XML. |

Each server is accessed over Streamable HTTP at its service endpoint and requires an `X-API-Key` issued through the [SIMON AI LABS customer portal](https://www.simon-ai-enterprise.de/portal). See each server's documentation for details.
