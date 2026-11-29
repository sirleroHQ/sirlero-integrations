---
name: read-sirlero-story
description: Retrieve a Sirlero article from its public URL and prepare an attributed summary or citation.
---

# Read a Sirlero story

For a known Sirlero story URL, request it with the HTTP header `Accept: text/markdown`. Check the response status and content type before summarizing. Preserve the author’s byline and publication date from the article. Link the original story URL, even when the text came from its Markdown alternate.

If only a title is available, search the [editorial index](https://sirlero.com/blog/llms.txt) for the matching story. For a comparison article, distinguish the publication’s editorial judgment from statements attributed to the vendors it covers.
