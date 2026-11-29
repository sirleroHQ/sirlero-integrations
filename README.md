# Sirlero integrations

Search and read published pages from [Sirlero](https://sirlero.com/) with the [public API](https://sirlero.com/docs/), CLI, or MCP. No account or key is required.

## CLI

Run `node bin/sirlero.mjs FinOps` using Node.js 20 or later. Results include titles, descriptions, and source URLs.

## Agent skill

Read the [search-sirlero skill](skills/search-sirlero/SKILL.md). Install it with `npx skills add sirleroHQ/sirlero-integrations --skill search-sirlero`.

## MCP

Connect a Streamable HTTP client to `https://sirlero.com/mcp`. Use `search_sirlero` to locate pages and `read_sirlero_page` to retrieve their Markdown. Cite the canonical URL from each search result.

## JavaScript SDK

Install from the official repository with `npm install github:sirleroHQ/sirlero-integrations` using Node.js 20 or later. To search from the terminal, run `npx --no-install sirlero FinOps` after installation.

```js
import {searchCatalog} from "sirlero-catalog";

const page = await searchCatalog("FinOps");
console.log(page.results);
if (page.next_cursor) {
  const nextPage = await searchCatalog("FinOps", {cursor: page.next_cursor});
  console.log(nextPage.results);
}
```

Two additional skills cover [reading and citing a story](skills/read-sirlero-story/SKILL.md) and [connecting a catalog client](skills/connect-sirlero-catalog/SKILL.md). Select either directory name with the same `--skill` installation option.
