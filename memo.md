- [x] 1. TypeScript + manifest のビルド環境
- [x] 2. types.ts / storage.ts
- [x] 3. /feed/channels 同期
- [x] 4. manage.html で一覧表示
- [ ] 5. タグ作成・紐づけ
- [ ] 6. 左サイドバー表示
- [ ] 7. チャンネルページ個別タグ付け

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

  # 以降のビルド
  docker compose run build

  # watchモード
  docker compose run build npm run watch
```