# go-wasmcontainers-usercontent.github.io

The second origin of the [go-wasmcontainers playground](https://go-wasmcontainers.github.io/playground/):
it will show the web pages of containers whose ports are published with
`wctr run -p 8080:80 …`, on a site of its own (github.io is on the Public
Suffix List), so that a container's page can never read the playground's
storage or script it.

## What is served

Exactly what [`site usercontent`](https://github.com/go-wasmcontainers/playground/tree/main/internal/usercontent)
writes, from a pinned playground release, with the playground's origin
written in:

```
go run github.com/go-wasmcontainers/playground/cmd/site@v0.13.0 \
  usercontent --allow https://go-wasmcontainers.github.io --out _site
```

| file | what it is |
|---|---|
| `index.html` | a short page saying there is nothing to see here directly |
| `shell.html`, `shell.js` | the shell: it takes orders from the playground only (it says nothing until the framing page of the playground's origin has sent `hello`), shows one published port and relays its requests |
| `sw.js` | the service worker that serves `/s/<session>/<port>/…` through the shell, caching nothing |

The design, the security model and its limits are in the playground's
[README](https://github.com/go-wasmcontainers/playground#readme) and
go-wasmcontainers/playground#19. Nothing of this repository besides that
output is published; the workflow (`.github/workflows/pages.yml`) holds no
secret and asks only for `contents: read` (the build job, to read
`tools/site`) and `pages: write` and `id-token: write` (the deploy job).

## Status

The shell of playground **v0.13.0** is served. It waits for the view tab's
`hello` before saying anything, which the view tab sends since playground
v0.13.0: a view tab that still runs an older `view.js` shows no port and,
after 10 s, says to choose "Reload to update" in the playground tab. Two
view tabs can run an older `view.js`:

- one opened before the playground's deploy, for as long as it stays open. It
  keeps a port it already shows, and loses it only if its shell loads again;
- one opened while the old `view.js` is still fresh in the browser's HTTP
  cache (`max-age=600`, at most 10 minutes after the deploy). "Reload to
  update" does not help during that window: wait for it to end.

In both cases, then open the port again from the playground. Reloading the
view tab itself does not work: the link to a port is good for one load.

The playground's service worker does not prolong the window online: it
stores `view.js?v=<build>`, while `view.html` asks for plain `view.js`.
Offline it falls back to its stored copy, ignoring the query, but the shell
cannot be reached then either. `-p` in
the browser works since playground v0.5.0. Since v0.6.0 the service worker
also relays WebDAV's
methods (`PROPFIND`, `PROPPATCH`, `MKCOL`, `COPY`, `MOVE`, `LOCK`, `UNLOCK`;
RFC 4918), so a WebDAV client in a container's page works. One such server
is the playground's `fileshare` image.

## Updating

Bump the playground release in `tools/site/go.mod` (for example
`cd tools/site && go get github.com/go-wasmcontainers/playground@vX.Y.Z &&
go mod tidy`), through a pull request; merging deploys it. The build job
uses Go 1.27.5, the `go` line of that module.

When a new shell is not compatible with the previous view tab, wait 10
minutes from the end of the playground's Pages deployment before merging
here, so that a view tab loaded from then on does not get the previous
`view.js` from the browser's cache. A view tab that is already open keeps
its script: its port has to be opened again from the playground.
