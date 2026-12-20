# 3Dゲーム集

ブラウザでそのまま遊べる3Dゲーム4本セットです。インストール不要、Three.js製・単一HTMLファイル構成。

## ゲーム一覧

| ゲーム | ファイル | 内容 |
| --- | --- | --- |
| ✈️ 無限飛行ランナー | `flight-runner.html` | 紙飛行機でリングをくぐり続けるスコアアタック。マウス／WASD操縦 |
| 🀄 3D上海 | `shanghai-3d.html` | 144枚の麻雀牌ソリティア。亀・ピラミッド・双塔の3レイアウト、必ず解ける盤面 |
| 🏝️ 3D島探索ゲーム | `island-explorer.html` | 島を歩いて結晶10個を集める探索ゲーム。見えない落とし穴16か所、3回落ちたらゲームオーバー |
| 🔴 3Dボール転がし | `ball-roller.html` | 海上の無限コースを転がるスコアアタック。カーブ・穴・回転バー・コイン・加速パッド・磁石 |

トップページは `index.html` です。

## GitHub Pagesで公開する手順

1. GitHubで新しいリポジトリを作成する（Public、初期化オプションはすべてオフ）
2. このフォルダの中身（`index.html`、各ゲームのHTML、`README.md`、`.nojekyll`）をリポジトリのルートにアップロードする
   - ブラウザの場合：リポジトリ画面の「uploading an existing file」からドラッグ＆ドロップ
   - gitの場合：`git init && git add . && git commit -m "add games" && git branch -M main && git remote add origin <リポジトリURL> && git push -u origin main`
3. リポジトリの **Settings → Pages** で、Source を「Deploy from a branch」、Branch を `main` / `(root)` にして Save
4. 数分後、`https://<ユーザー名>.github.io/<リポジトリ名>/` で公開されます

## ローカルで遊ぶ

`index.html` をブラウザで開くだけで遊べます（各ゲームも単体で開けます）。

## 注意

- GitHub Pagesのサイトは公開されます。URLを知れば誰でも遊べます
- ゲームはすべてブラウザ内で動作し、データは送信されません
- 最高スコア等はセッション内保持で、リロードするとリセットされます
