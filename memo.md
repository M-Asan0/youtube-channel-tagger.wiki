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
- [x] 8. インポートとエクスポート機能 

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
  docker compose run --build --rm dev
  
  # 以降の watch モード起動（イメージ再ビルドなし）
  docker compose run --rm dev
  .ts/.tsx を変更するたびに dist/ へ自動ビルドされる。
  public/ 配下の静的ファイルや manifest.json は起動時に1回だけコピーされるため、
  変更した場合はコンテナを起動し直す必要がある。
  終了は Ctrl+C。
```

### import 実装
  1. ```<input type="file" accept="application/json">```でファイル選択
  2. file.text() → JSON.parse
  3. 形のチェック（前に話したバリデーション）
  4. window.confirm("既存データを上書きします。よろしいですか？")的な確認
  5. OKならsaveAppData(parsed) + setAppData(parsed)
