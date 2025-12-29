# 森下株式会社 WordPress テーマ

## 開発環境のセットアップ

### 必要な環境

- Node.js
- LocalWP

## インストール手順

1. テーマディレクトリへ移動

```bash
cd wp-content/themes/morisita
```

2. 依存関係をインストール

```bash
npm install
```

3. BrowserSync の proxy URL を確認・変更

`package.json` の `scripts.dev` に記載されている以下の URL を、LocalWP のサイトドメインに合わせて変更してください。

```json
--proxy 'http://morisita.local/'
```

## 開発の開始

### ライブリロード（BrowserSync）

ファイルを編集すると、自動でブラウザがリロードされます。

```bash
npm run dev
```

実行後、ターミナルに表示される URL（通常は以下）にアクセスしてください。

```
http://localhost:3000
```

#### 監視対象ファイル

- `**/*.php` - PHP ファイル
- `**/*.css` - CSS ファイル
- `**/*.js` - JavaScript ファイル


### Sass（SCSS）のコンパイル

SCSS を監視し、CSS を自動生成します。

```bash
npm run sass
```

#### ディレクトリ構成

```
assets/
├─ scss/   → 編集用 SCSS
└─ css/    → 自動生成される CSS（編集しない）
```