# Sirlero Catalog demo

Watch a terminal client connect to the live Sirlero MCP server, find the FinOps service and read the published page. The recording also shows a second page of results and a query with no matches.

![Recorded MCP session showing a FinOps search, the source page, pagination and an empty result](./catalog-mcp-walkthrough.gif)

[Download the 35-second MP4](./catalog-mcp-walkthrough.mp4?raw=true)

## Try the same requests

Connect a Streamable HTTP client to `https://sirlero.com/mcp`. The catalog is free to read and requires no credentials.

| Request | What to check |
| --- | --- |
| Find Sirlero’s FinOps service and summarize how it attributes spending. | Search for `FinOps`, read the service page returned by search and cite its canonical URL. |
| Show the second page of Sirlero catalog matches for AI. | Search for `AI`, then use the same query and the returned cursor to fetch the next ten matches. |
| Search the catalog for zzqqvvunlikelycatalogword. | The recorded response has an empty result list, a total of zero and a null next cursor. |

Counts and page order can change as Sirlero publishes new material. [MCP server documentation](https://sirlero.com/docs/mcp-server/)
