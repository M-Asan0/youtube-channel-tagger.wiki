- [x] 1. TypeScript + manifest のビルド環境
- [x] 2. types.ts / storage.ts
- [x] 3. /feed/channels 同期
- [x] 4. manage.html で一覧表示
- [x] 5. manage.html上でのタグ作成・紐づけ
  - [x] 5-1. manage.htmlでタグを作成できる
  - [x] 5-2. manage.htmlで作ったタグがタグ一覧に表示される
  - [x] 5-3. manage.htmlで各チャンネルでのタグ紐付け機能
- [x] 6. 左サイドバーでのタグの表示機能
- [x] 7. チャンネルページでの個別タグ付け
- [ ] 8. インポートとエクスポート機能 

```
youtube-channel-tagger/
  src/
    content.ts
    popup.ts
    manage.ts
    storage.ts
    types.ts

  public/
    popup.html
    manage.html
    content.css

  dist/
    content.js
    popup.js
    manage.js
    storage.js
    types.js
```

```
  # 初回（イメージビルド＋依存インストール）
  docker compose run --build build

  # 以降の watch モード起動（イメージ再ビルドなし）
  docker compose run build

  # 一回だけビルドしたいとき
  docker compose run build npm run build

  docker compose run build は docker-compose.yml の command: npm run watch をそのまま実行するので、watch モードがデフォルト。

  ファイルを変更するたびに dist/ へ自動ビルドさる。終了は Ctrl+C。

```

```
タグの紐づけ、タグ表示部分と選択部分は分離するかどうか　レ
タグの画面と紐づけの画面は何か分けるか　レ
タグの作成部分、削除と変更はどうするか　レ
```

### import 実装
  1. ```<input type="file" accept="application/json">```でファイル選択
  2. file.text() → JSON.parse
  3. 形のチェック（前に話したバリデーション）
  4. window.confirm("既存データを上書きします。よろしいですか？")的な確認
  5. OKならsaveAppData(parsed) + setAppData(parsed)
