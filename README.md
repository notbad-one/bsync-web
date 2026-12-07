# BSync web

BSync landing page and invite PWA for the
[Chrome and Firefox extension](https://github.com/notbad-one/bsync-extension).
The [WebSocket relay](https://github.com/notbad-one/bsync-server) runs separately.

```sh
bun install --frozen-lockfile
bun run dev
```

The development site uses port 5173. Copy `.env.example` to the repository root
as `.env` to configure store links or enable local relay invites in a preview build.

```sh
bun run compile
bun test
bun run build
bun run validate:pwa
```

Deploy `apps/web/dist` at the root of the configured public web origin. The
build serves the landing, invite, and privacy pages and includes a service worker.

The local `packages/invite` and `packages/ui` workspaces share their source
with the extension. Apply invite codec or UI token changes in both repositories.
