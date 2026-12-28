# Nextcloud Notes Web Clipper

A browser extension for saving readable web articles and selected text directly to Nextcloud Notes as Markdown.

**Status:** early project setup; no released extension yet.

## Planned MVP

- Chrome and Chromium: capture the current article or selection, then preview and edit it.
- Save Markdown, title, source URL and category through the Nextcloud Notes API.
- Authenticate with a revocable app password using Nextcloud Login Flow v2.
- Keep processing local, use minimal browser permissions and avoid third-party cloud services.
- Evaluate image attachments, Firefox and Safari after the core flow is tested.

## Upstream research

- [Obsidian Web Clipper](https://github.com/obsidianmd/obsidian-clipper) (MIT): candidate reusable extraction and Markdown processing code. No upstream code has been imported yet; retain required attribution if reused and use independent branding.
- [Defuddle](https://github.com/kepano/defuddle): candidate article extraction library.
- [Nextcloud Notes API](https://github.com/nextcloud/notes/blob/main/docs/api/v1.md).
- [Nextcloud Notes community feature request #403](https://github.com/nextcloud/notes/issues/403).

Contributions should use branches and pull requests. The maintainer reviews and merges changes.
