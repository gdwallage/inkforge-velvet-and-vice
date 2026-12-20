---
id: 04-across-town-ensemble-compare
title: 'Multi-Model Compare & Merge: Across Town'
target_type: chapter
target_id: velvet-and-vice/book-01-rain-on-the-skylight/chapters/04-across-town.md
writers:
- chat-large
- prose-12b
- author-deep
judge: chat-large
status: resolved
---

# Multi-Model Compare & Merge: Across Town

## Scene 1 — Variants: prose-12b (910w, 100/100), author-deep (1113w, 94/100)
Judge (chat-large) failed (Client error '400 Bad Request' for url 'http://litellm:4000/v1/chat/completions'
For more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400); selected best draft (prose-12b).

## Scene 2 — Variants: prose-12b (1083w, 88/100), author-deep (1036w, 94/100)
Judge (chat-large) failed (Client error '400 Bad Request' for url 'http://litellm:4000/v1/chat/completions'
For more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400); selected best draft (author-deep).

## Scene 3 — Variants: prose-12b (820w, 94/100), author-deep (643w, 88/100)
Judge (chat-large) failed (Client error '400 Bad Request' for url 'http://litellm:4000/v1/chat/completions'
For more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400); selected best draft (prose-12b).

## Scene 4 — Variants: prose-12b (2738w, 94/100)
Single surviving draft (prose-12b); others errored: chat-large: Client error '400 Bad Request' for url 'http://litellm:4000/v1/chat/completions'
For more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400; author-deep: 
