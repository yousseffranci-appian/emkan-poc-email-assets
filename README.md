# Emkan merchant POC — email brand assets

Two PNG images, hosted here for one reason: **an email client cannot fetch an
image from behind authentication.**

They are referenced by the HTML activation email in an Appian demonstration
build of Emkan's partner onboarding process. Gmail does not fetch email images
from the reader's browser — it fetches them server-side and anonymously through
`googleusercontent.com`, so an image served from the Appian environment returns
`401` to the only request that matters. A publicly reachable URL is the only
thing that works, and this repository exists solely to provide one.

| File | Size | Used for |
|---|---|---|
| `emkan-logo.png` | 162 × 48 | Wordmark in the email masthead, white for dark backgrounds |
| `emkan-email-banner.png` | 1200 × 165 | Indigo gradient masthead with motif |

## What this repository is not

It contains **no application code, no customer data and no project source** —
only the two images above. It is not an Emkan property and is not operated by
Emkan Finance.

The Emkan name and logo are trademarks of **Emkan Finance**, reproduced here
only to render a prototype's email correctly. They are not licensed for reuse
and no endorsement is implied. Anyone reaching this repository looking for
Emkan's brand assets should go to Emkan Finance directly.
