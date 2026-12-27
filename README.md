# magpie-gemini-web-backend

Release binaries for the pinned `gemini-web2api-go` build used by the
`magpie-gemini-web` Magpie plugin fork (`4.37.0-hlfix.1`).

The binaries are cross-compiled from upstream
[`zexadev/gemini-web2api-go`](https://github.com/zexadev/gemini-web2api-go)
v4.37.0 (commit `56db53eac3fb45d290db4ece3e99b3c0c4c86b1a`) with the
optimized patch set and one additional fix:

- `GET /app` now follows same-host `gemini.google.com` redirects (up to 4
  hops) like a browser. For a signed-in account whose Google language is not
  the default (for example English (UK)), Google answers `/app` with
  `302 Location: /app?hl=en-GB`; previously the probe reported the valid
  cookie as redirected to the sign-in page. Cross-host redirects
  (`accounts.google.com`, `www.google.com/sorry`) are still treated as errors.

Each release tag carries the six platform binaries, `SHA256SUMS.txt`,
`build.json`, the patched source archive and `LICENSE-UPSTREAM`.
Upstream `gemini-web2api-go` is MIT licensed; see `LICENSE-UPSTREAM`.
