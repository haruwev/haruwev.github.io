# haruwev.github.io

論文再現実験のポートフォリオサイト（RAG / LLM-as-a-judge / カスタマーサポートAI）

## サイト構成

```
/
├── index.html      # メインページ
├── style.css       # スタイル（ライト/ダークモード対応）
├── projects.js     # プロジェクトデータ
└── README.md       # このファイル
```

## プロジェクトの追加方法

`projects.js` に新しいエントリを追加するだけでプロジェクトが表示されます。

### エントリの形式

```javascript
{
  title: "論文タイトル / プロジェクト名",
  paperUrl: "https://arxiv.org/abs/xxxx.xxxxx",  // 論文リンク（任意）
  summary: "プロジェクトの概要説明",
  tags: ["RAG", "LLM", "推薦システム"],           // タグ（配列）
  status: "準備中",                               // "準備中" または "公開"
  slidesUrl: "https://haruwev.github.io/xxx/",   // スライドURL
  repoUrl: "https://github.com/haruwev/xxx",     // GitHubリポジトリURL
  articleUrl: "https://zenn.dev/xxx",            // 解説記事URL（任意）
  date: "2024-12"                                // 日付（YYYY-MM形式）
}
```

### status について

- `"準備中"`: スライド・GitHub・解説記事のリンクは非表示（「準備中」と表示）
- `"公開"`: すべてのリンクがクリック可能になる

### 追加手順

1. `projects.js` を開く
2. `projects` 配列に新しいオブジェクトを追加
3. コミット & プッシュ

```javascript
const projects = [
  // 既存のエントリ...
  
  // 新規追加
  {
    title: "新しい論文再現実験",
    paperUrl: "https://arxiv.org/abs/xxxx.xxxxx",
    summary: "この論文では〜を提案している。再現実験では〜を検証した。",
    tags: ["RAG", "評価"],
    status: "公開",
    slidesUrl: "https://haruwev.github.io/new-project/",
    repoUrl: "https://github.com/haruwev/new-project",
    articleUrl: "https://zenn.dev/haruwev/articles/xxx",
    date: "2025-01"
  }
];
```

## 開発

ビルドステップは不要です。ローカルで確認する場合は任意のHTTPサーバーで `index.html` を配信してください。

```bash
# Python 3
python -m http.server 8000

# Node.js (npx)
npx serve .
```

## ライセンス

MIT
