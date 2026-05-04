# youtube-channel-tagger MVP仕様メモ

## 1. チャンネルの識別子

`@handle` やURLは変更される可能性があるため、  
一意かつ不変のキーとして **YouTube channelId (`UCxxxx`)** を保存キーに使用する。

チャンネルページでは以下から取得可能。

```js
document.querySelector('meta[itemprop="identifier"]')?.content
// => UCxxxx

document.querySelector('meta[property="og:title"]')?.content
// => channel a

document.querySelector('meta[property="og:url"]')?.content
// => https://www.youtube.com/channel/xxxx
```

また、登録チャンネル一覧ページ `/feed/channels` では `window.ytInitialData` から登録チャンネル全件を一括取得できる。

取得項目:
- id (`channelRenderer.channelId`)
- title (`channelRenderer.title.simpleText`)
- url (`https://www.youtube.com/channel/${channelId}`)

保存するチャンネル情報:

```ts
{
  id: "UCxxxxxxxxxx",
  title: "channel a",
  url: "https://www.youtube.com/channel/xxxx",
  lastSeenAt: Date.now()
}
```

---

## 2. データ構造

タグIDは拡張側で `crypto.randomUUID()` により生成する。

```js
const tagId = crypto.randomUUID();
```

保存データ全体構造:

```ts
{
  version: 1,

  tags: {
    "551e8400-e29b-41d4-a716-446655440000": {
      id: "551e8400-e29b-41d4-a716-446655440000",
      name: "開発",
      color: "#3b82f6",
      order: 1
    }
  },

  channels: {
    "UCxxxx": {
      id: "UCxxxx",
      title: "channel a",
      url: "https://www.youtube.com/channel/UCxxxx",
      lastSeenAt: 1710000000000
    }
  },

  channelTags: {
    "UCxxxx": [
      "551e8400-e29b-41d4-a716-446655440000"
    ]
  },

  options: {
    theme: "system"
  }
}
```

---

## 3. タグ仕様

- タグ名重複: 不可
- タグ色: あり
- 並び順: `order` を持つ
- 1チャンネルに複数タグ: OK
- タグ削除時: `channelTags` からも対象tagIdを削除

---

## 4. UIを出す場所

### ① 左サイドバー（閲覧UI）

YouTube左サイドバーにタグ別チャンネル一覧を表示する。

- 各タググループは折りたたみ可能
- 未分類グループあり

表示イメージ:

```txt
▼ 開発
   Aチャンネル
   Bチャンネル

▼ 音楽
   Cチャンネル

▼ 未分類
   Dチャンネル
```

---

### ② チャンネルページ（タグ付けUI）

今見ているチャンネルにタグ追加・編集UIを差し込む。

表示イメージ:

```txt
[タグ追加]
現在: 開発, 英語
```

---

### ③ 登録チャンネル管理画面（一括タグ管理UI）

保存済み登録チャンネルを一覧表示し、まとめてタグを追加・削除する画面。

- チャンネル名検索
- 未分類のみ表示
- タグ絞り込み
- チャンネルへのタグ追加/削除
- 登録チャンネル再同期

---

### ④ Chrome拡張popup（管理UI）

拡張機能アイコン押下時の管理画面。

- タグ作成
- タグ編集
- タグ削除
- JSONバックアップ
- JSON復元
- 保存済みチャンネル検索

---

## 5. インポート時の挙動

### export

- `chrome.storage.local` の全データを書き出す

### import

- 読み込むJSONで全データを上書きする
- 上書き前に現在データを自動バックアップとして保存できるようにする

### merge import

- 初期MVPでは未対応
- 将来追加予定

---

## 6. データバージョン

保存データには `version` を保持する。

```ts
{
  version: 1,
  tags: {...},
  channels: {...},
  channelTags: {...},
  options: {...}
}
```

将来構造変更時の migration 用。

---

## 7. 権限（manifest）

```json
{
  "manifest_version": 3,
  "permissions": [
    "storage"
  ],
  "host_permissions": [
    "https://www.youtube.com/*"
  ]
}
```

また、YouTubeページに `content.js` / `content.css` を注入する。

---

## 8. 登録一覧ページでのデータ取得
```js
const items = window.ytInitialData
  ?.contents
  ?.twoColumnBrowseResultsRenderer
  ?.tabs?.[0]
  ?.tabRenderer
  ?.content
  ?.sectionListRenderer
  ?.contents

const channels = items?.flatMap(section =>
  section?.itemSectionRenderer?.contents?.flatMap(shelf =>
    shelf?.shelfRenderer?.content?.expandedShelfContentsRenderer?.items?.map(item => {
      const ch = item?.channelRenderer
      if (!ch) return null
      return {
        id: ch.channelId,
        title: ch.title?.simpleText,
        url: `https://www.youtube.com/channel/${ch.channelId}`
      }
    }) ?? []
  ) ?? []
).filter(Boolean)

console.log(channels.length, channels)
```

---

## 9. typescript

typescriptで作成する
manifest.json は直接 .ts を指定できないため、ビルド後のJSを指定する

```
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

manifest.json
tsconfig.json
package.json
```

---

## 10. MVPの範囲

### 実装するもの

1. YouTube左サイドバーに `Tagged subscriptions` 枠を追加
2. `/feed/channels` から登録チャンネル全件を同期
3. 登録チャンネル管理画面で一括タグ管理
4. チャンネルページで個別タグ付け
5. タグなしは `未分類` に表示
6. popupはタグ管理・設定・バックアップ用

### 後回しにするもの

- YouTube登録チャンネル一覧ページへの埋め込み
- クラウド同期
- YouTube API利用
- タグの高度な検索
- メモ機能
