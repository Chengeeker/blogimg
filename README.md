# blogimg

Static image hosting repository for `https://img.infinitycm.top`, deployed via Cloudflare Pages (pure static, zero Workers/Functions CPU usage).

- Images live under `file/` so existing URLs like `https://img.infinitycm.top/file/touxiang.webp` continue to work without modification.
- `_headers` sets long-term immutable caching for `/file/*`.
