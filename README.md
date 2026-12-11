# claude-rpc-assets

Public image host for the Discord **Rich Presence card** art used by my private
fork of [claude-rpc](https://github.com/rar-file/claude-rpc).

## Why this repo is public

Discord renders presence cards on its own servers and fetches the card image
server-side, so the large-image URL must be publicly reachable — it can't be a
`localhost` URL or a private repo. These GIFs are served from here via
`raw.githubusercontent.com` so Discord can fetch them, while the rest of the
fork makes no outbound network calls.

## Attribution

The `clawd-*.gif` artwork originates from the upstream **claude-rpc** project
(previously hosted at `cdn.qualit.ly`). It is re-hosted here only so the card
can display it without depending on that external CDN. All credit for the art
belongs to the upstream authors.
