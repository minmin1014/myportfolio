<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

# Git management (do this every session, without being asked)

This is a solo portfolio. The owner wants work committed for them — do not wait
to be told each time.

- **Commit proactively at logical breakpoints.** After finishing a coherent unit
  of work (a feature, a fix, a refactor), stage the related files and commit.
  Group changes into small, logical commits with clear messages rather than one
  giant commit.
- **Commit directly to `main`.** That is this repo's established workflow; do not
  create feature branches unless explicitly asked.
- **Push to GitHub after committing.** The remote `origin` is
  `https://github.com/minmin1014/myportfolio.git`. Once a logical unit of work is
  committed on `main`, `git push` it so GitHub stays in sync — no need to ask each
  time. If a push fails on authentication, stop and tell the owner rather than
  reconfiguring credentials.
- End every commit message with:
  `Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>`

# 変更後の検証(結果を自分で確認してから完了とする)

- 型・構文: `npm run lint`、構造やルーティングに触れたら `npm run build`。テストランナーは未導入。
- 見た目を変えたときは、実際に表示して画像で確認する(`./deploy.sh` 後、本番 `localhost:3003` に対して):

```bash
chromium --headless=new --no-sandbox --disable-gpu --virtual-time-budget=8000 \
  --screenshot=/home/takumi/shot.png --window-size=1280,800 http://localhost:3003/ja
```

- 出力先は **ホーム直下の非隠しディレクトリ**(`/home/takumi/...`)にする。chromium は snap 版で `/tmp` や `~/.xxx` に書くと「書けた」と表示されるのに実ファイルが残らない。
- ヒーローはフェードインのアニメーションがあり、`--virtual-time-budget` が短いと途中の状態で撮れる(6000msで半透明だった)。確認後は画像を削除する。
- スマホ幅は `--window-size=390,844`。英語版は `/en`。
