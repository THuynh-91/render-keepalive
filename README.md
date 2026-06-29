# render-keepalive

A scheduled GitHub Action that pings a Render free web service's `/health` endpoint
every ~5 minutes so it doesn't spin down (avoids cold-start delays).

Contains **no secrets and no private data** — only an unauthenticated health check
against a public URL. Public repo so GitHub Actions minutes are free/unlimited.

Safe to delete anytime; deleting it just means the service may cold-start (~40s) after
~15 min of inactivity.
