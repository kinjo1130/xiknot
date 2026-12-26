# Astro Starter Kit: Minimal

```sh
npm create astro@latest -- --template minimal
```

> 🧑‍🚀 **Seasoned astronaut?** Delete this file. Have fun!

## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
/
├── public/
├── src/
│   └── pages/
│       └── index.astro
└── package.json
```

Astro looks for `.astro` or `.md` files in the `src/pages/` directory. Each page is exposed as a route based on its file name.

There's nothing special about `src/components/`, but that's where we like to put any Astro/React/Vue/Svelte/Preact components.

Any static assets, like images, can be placed in the `public/` directory.

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).

# XiKnot

## お問い合わせフォームと Cloudflare Workers

静的サイト (`dist/`) を Workers の静的アセット配信で返し、`/api/contact` だけ Worker (`worker/index.ts`) が処理する。
Turnstile で確認したあと、Resend から `info@xiknot.com` へメールを送る。宛先と差出人は `wrangler.jsonc` の `vars`。

### 必要な secret

| 名前 | 値 |
| --- | --- |
| `TURNSTILE_SECRET_KEY` | Turnstile「xiknot.com お問い合わせフォーム」の secret key |
| `RESEND_API_KEY` | Resend の API key（Sending access、対象は `xiknot.com` のみ） |

```bash
npx wrangler secret put TURNSTILE_SECRET_KEY
npx wrangler secret put RESEND_API_KEY
```

### 手元で試す

本番のサイトキーは localhost では動かないので、公式のテスト用キーでビルドする。

```bash
cp .dev.vars.example .dev.vars   # コミットしない。RESEND_API_KEY が仮の値ならメールは送られない
PUBLIC_TURNSTILE_SITE_KEY=1x00000000000000000000AA npm run build
npx wrangler dev --port 8790
npm test && npm run typecheck
```

### デプロイ

```bash
npx wrangler login   # 初回だけ。xiknot.com を管理している Cloudflare アカウントで入る
npm run deploy       # 本番のサイトキーでビルドし直してから公開する
```

- 公開先は Cloudflare Workers の `xiknot-site`。`xiknot.com` で配信し、`www.xiknot.com` は `xiknot.com` へ転送する。ドメインは `wrangler.jsonc` の `routes`。
- main にマージしただけでは `xiknot.com` に反映されない。main を pull してから `npm run deploy` を実行する。
- 不具合が出たら `npx wrangler rollback` で前のバージョンに戻せる。
