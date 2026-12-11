# passwordmanagement

一个纯前端的随机密码 / API Token / UUID 生成器，部署在 Cloudflare Workers 静态资源（Workers Assets）上。所有随机数都在浏览器本地通过 `crypto.getRandomValues()` 与 `crypto.randomUUID()` 生成，不会上传任何数据。

## 功能

- 密码生成
  - 长度 3–64，滑块 + 数字框双向同步，越界输入会标红并在失焦时归位
  - 小写 / 大写 / 数字 / 符号四类，至少选 1 类；长度够时每类强制至少出现一次，长度不足时随机保留 `长度` 类
  - 可选「排除易混淆字符」（`0 O o 1 l I |`），字符集计数实时更新
  - 实时信息熵强度条（弱 / 一般 / 强 / 非常强，附 bit 与字符集大小）
  - 结果默认打码，一键显示 / 隐藏；点击结果区可直接全选
- API Token：16 / 32 / 64 字节随机 hex，切换尺寸会立刻按新尺寸重新生成
- UUID：v4，优先调用 `crypto.randomUUID()`，否则手动设置 version / variant 位
- 一键复制（优先 `navigator.clipboard`，被拒绝或非安全上下文时回落 `execCommand`），复制成功按钮打勾 + 底部提示
- 明暗主题：默认跟随系统，可手动切换浅色 / 深色并记忆在 `localStorage`
- 移动端优先布局；短屏设备不会被裁掉顶部；支持 `Enter` 重新生成（`Ctrl/⌘+Enter` 任意位置生效）
- 单文件 HTML，零依赖、零追踪、零外部请求（字体使用系统字体栈，不再加载 Google Fonts）

## 本地开发

```bash
npm install
npx wrangler dev
```

## 部署

```bash
npx wrangler deploy
```

`wrangler.toml` 里已经配置好自定义域作为 Worker 的 route。Cloudflare 会自动在 zone 上创建 DNS 记录并签 SSL 证书。要换成自己的域名，把 `wrangler.toml` 里的 `routes` 改掉即可（zone 必须在同一个 Cloudflare 账号下）。

`public/_headers` 会附加安全响应头（CSP、`Referrer-Policy: no-referrer`、`X-Frame-Options: DENY`、`Permissions-Policy` 等）；`public/404.html` 配合 `not_found_handling = "404-page"` 让未知路径真正返回 404，而不是用首页壳子回 200。

## 目录结构

```
.
├── public/
│   ├── index.html        # 单文件应用
│   ├── 404.html          # 未知路径
│   └── _headers          # 安全响应头
├── wrangler.toml         # Workers 配置
├── package.json
├── LICENSE               # MIT
└── README.md
```

---

# passwordmanagement (English)

A zero-dependency, fully client-side generator for random passwords, API tokens, and UUIDs, deployed on Cloudflare Workers Assets. Every random value is produced locally in the browser via `crypto.getRandomValues()` and `crypto.randomUUID()` — nothing is ever sent to a server.

## Features

- Password generator
  - Length 3–64, range slider and number input kept in sync; out-of-range typing is flagged and normalized on blur
  - Four character classes (lowercase / uppercase / digits / symbols); at least one must be selected. One character of each class is guaranteed when the length allows it, otherwise a random subset of classes is used
  - Optional "exclude ambiguous characters" filter (`0 O o 1 l I |`) with live pool counts
  - Real-time Shannon-entropy meter (weak / fair / strong / very strong, plus bit count and pool size)
  - Result is masked by default with a reveal toggle; click the result to select it all
- API token: 16 / 32 / 64 random bytes as hex; switching the size regenerates immediately
- UUID: v4 via `crypto.randomUUID()`, with a manual fallback that sets the version and variant bits explicitly
- One-click copy (prefers `navigator.clipboard`, falls back to `execCommand` when denied or on insecure origins); the button flashes a check and a toast confirms
- Light / dark theme, following the OS by default, with a manual override persisted in `localStorage`
- Mobile-first layout that never clips on short screens; <kbd>Enter</kbd> regenerates (<kbd>Ctrl</kbd>/<kbd>⌘</kbd>+<kbd>Enter</kbd> works anywhere)
- Single HTML file, no dependencies, no tracking, no third-party requests (system font stack — no Google Fonts)

## Local development

```bash
npm install
npx wrangler dev
```

## Deploy

```bash
npx wrangler deploy
```

The `wrangler.toml` file wires up a custom domain as the Worker's route. Cloudflare creates the DNS record and provisions the SSL certificate automatically. To use your own domain, edit the `routes` entry (the zone must live in the same Cloudflare account).

`public/_headers` adds security response headers (CSP, `Referrer-Policy: no-referrer`, `X-Frame-Options: DENY`, `Permissions-Policy`), and `public/404.html` together with `not_found_handling = "404-page"` makes unknown paths return a real 404 instead of the app shell with a 200.

## Project layout

```
.
├── public/
│   ├── index.html        # Single-file app
│   ├── 404.html          # Not found
│   └── _headers          # Security headers
├── wrangler.toml         # Workers configuration
├── package.json
├── LICENSE
└── README.md
```

## License

MIT
