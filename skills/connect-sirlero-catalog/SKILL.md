---
name: connect-sirlero-catalog
description: Connect an MCP client to the public Sirlero catalog and verify that it can search and retrieve a complete page.
---

# Connect to the catalog

Configure a Streamable HTTP connection to `https://sirlero.com/mcp`. The public catalog requires no account or token. Initialize the connection and list the tools. Use `search_sirlero` with a topic such as FinOps and pass a returned canonical URL to `read_sirlero_page`.

A successful setup returns a page body as well as search results. If the client lists only `get_integration_guide`, it is connected to the documentation server at `/docs/mcp`. Use that server for setup help and the root `/mcp` endpoint for catalog retrieval. See the [Sirlero MCP setup guide](https://sirlero.com/docs/mcp-server/).
