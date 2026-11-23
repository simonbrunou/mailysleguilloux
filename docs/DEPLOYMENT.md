# Deployment: mailysleguilloux.bzh

```
merge to main on git.sbrn.eu (Forgejo)
    |  push webhook
    v
homelab Coolify on CT 104 (application id 11, railpack build pack)
    |  builds, then runs `bun server.js` on port 3000
    v
container on CT 116
    |  Cloudflare Tunnel
    v
Cloudflare edge (cache, Fonts, Email Address Obfuscation) -> mailysleguilloux.bzh
```

The `github` remote is a push mirror of Forgejo and plays no part in a deploy. There is no
Dockerfile. The container runs the `start` script in `package.json` (`bun run start`), which
railpack picks up on its own. `railpack.json` holds one setting, `deploy.aptPackages`: it installs
Debian's current `apt`, `libapt-pkg7.0` and `zlib1g`, which railpack's runtime image lags behind.
That list replaces the `curl wget` that Coolify asks for, so it names those two as well. Railpack
caches this step until Coolify's daily cleanup empties the builder, so a later Debian fix lands on
the next build after that cleanup, or on a forced deploy. `engines.bun` in
`package.json` makes railpack pick Bun as the package manager, so the image holds Bun alone.
Without it, railpack falls back to npm and ships Node and its bundled npm too, whose packages
the nightly image scan flags. With `>=1.3`, railpack 0.40.1 picks the same Bun as without the
field (1.4.4 on 2026-11-20). Node comes back with no warning when, for example, `package.json`
gains a dependency or devDependency, a `packageManager` field or a script that contains `node`,
or the repo gains a `pnpm-lock.yaml` or `yarn.lock`.
Production env (`RESEND_API_KEY`, `TURNSTILE_SECRET_KEY`) lives in the Coolify app's environment
variables.

## How a deploy happens

Merging to `main` starts a deploy within seconds. It usually finishes in under a minute (up to
about 2 min). There is no manual deploy step and no staging environment: every merge to `main`
ships.

## Check the latest deploy

The HTTP headers carry no deploy marker. On a cache miss, `last-modified` is the time of the
request, not of the deploy. Check Coolify instead (both commands are read-only):

```sh
# Deploy rows: status should be `finished` and the commit the merge SHA.
echo "select id,status,left(commit,8),created_at,updated_at from application_deployment_queues where application_id='11' order by id desc limit 3;" \
  | ssh root@192.168.1.195 'pct exec 104 -- docker exec -i coolify-db psql -U coolify -d coolify -At -F "|"'

# Running container: its image tag is the full merge SHA.
ssh root@192.168.1.195 'pct exec 116 -- docker ps'
```

## Smoke checks

These never send the owner an e-mail:

| Request | Expected |
|---|---|
| `GET /` | 200 |
| `GET /contact` | 405 |
| `POST /contact` with body `{nope` | 400 `{"ok":false,"message":"Corps de requête invalide."}` |

A valid contact submission sends Maïlys a real e-mail through Resend. Leave real submissions to
the owner.

## Cloudflare edge

- **Edge cache**: Cloudflare caches the homepage, so right after a deploy `GET /` may still return
  the previous page (`cf-cache-status: HIT`). Add a throwaway query string (`/?cb=123`) to get
  the origin's copy.
- **Rewritten files**: the served `index.html` and `robots.txt` never match the repo copies byte
  for byte. Cloudflare Fonts replaces the Google Fonts `<link>`s with inline `@font-face` rules
  loading from `/cf-fonts/`, Email Address Obfuscation turns `mailto:` links into
  `/cdn-cgi/l/email-protection`, and Cloudflare prepends its managed Content-Signal block to
  `robots.txt`. To check content, grep the fetched page for your change, or run the facts guard on
  the live files: in a scratch worktree (`git worktree add --detach <dir> origin/main`), overwrite
  `site/index.html`, `site/sitemap.xml` and `site/robots.txt` with the fetched copies, then run
  `bun test business-facts.test.js`. The e-mail check only sees the JSON-LD copies on the live
  page, since the edge obfuscates the others. Remove the scratch tree afterwards with
  `git worktree remove --force <dir>`.
