# CLAUDE.md - 未来創造専門学校 デモサイト

## プロジェクト概要

CampusSite Partner の営業用デモサイト。日本の専門学校向けに販売するため、**日本風のデザイン**を採用する。

実在しない架空の専門学校「未来創造専門学校（MIRAI College）」を題材に、IT・デザイン・医療事務の3学科を持つ専門学校サイトを構築している。

### 技術スタック

- **HTML5**（静的サイト・ビルドステップなし。各ページは独立した `.html` ファイル）
- **Tailwind CSS v3.4**（`src/input.css` → `dist/output.css` にコンパイル）
- **バニラ JavaScript**（各ページ末尾の `<script>` にインライン記述。共有 JS ファイルは無し）
- **Google Fonts**（Noto Sans JP）
- **Heroicons 系のインライン SVG**（外部アイコンライブラリは読み込まず、SVG を直接埋め込む）

---

## 開発ワークフロー

### セットアップ & ビルド

```bash
# 依存パッケージをインストール
npm install

# CSS を 1 回ビルド
npm run build:css

# CSS の変更を監視して自動ビルド（開発時）
npm run dev          # = npm run watch:css
```

`package.json` のスクリプト:

| スクリプト | 内容 |
|-----------|------|
| `build:css` | `src/input.css` を `dist/output.css` に1回コンパイル |
| `watch:css` / `dev` | `--watch` 付きで継続コンパイル |

### 重要：CSS の再ビルドを忘れない

- `dist/output.css` は **Git にコミットされている**（`.gitignore` 対象外）。本番表示はこのファイルを参照するため、**クラスを追加・変更したら必ず `npm run build:css` を実行してコミットする**。
- Tailwind の `content` 設定（`tailwind.config.js`）は `./*.html` と一部サブディレクトリのみを対象にしている。**新しいクラスが purge で消える場合は `tailwind.config.js` の `content` 配列に対象パスを追加**すること（例: `news/`, `admission/`, `contact/` は現状未登録なので、これらのページで新規クラスを使う際は要追加）。
- ローカルプレビューは任意の静的サーバーで可（例: `npx serve` や `python3 -m http.server`）。ビルドツールやバックエンドは無い。

### Git / ブランチ

- 作業ブランチで開発し、コミットメッセージは既存の慣習に合わせる（日本語・プレフィックス付き）:
  - `[feat] 〜`（機能追加）
  - `[fix] 〜`（修正）
- CSS クラスを変更した場合は、HTML と `dist/output.css` を同じコミットに含める。

---

## ファイル構成

```
mirai-college-demo/
├── index.html                  # トップページ
├── privacy.html                # プライバシーポリシー
├── sitemap.html                # サイトマップ（HTML一覧）
├── sitemap-diagram.html        # サイトマップ図（SVG・リンク/色分け付き）
│
├── courses/                    # 学科
│   ├── index.html              # 学科一覧
│   ├── it.html                 # ITエンジニア学科
│   ├── design.html             # クリエイティブデザイン学科
│   └── medical.html            # 医療ビジネス学科
│
├── admission/                  # 入試情報
│   ├── index.html              # 入試情報トップ
│   ├── ao.html                 # AO入試
│   ├── recommendation.html     # 推薦入試
│   ├── general.html            # 一般入試
│   └── adult.html              # 社会人入試
│
├── opencampus/                 # オープンキャンパス
│   ├── index.html              # 開催案内
│   └── reserve.html            # 予約フォーム
│
├── career/
│   └── index.html              # 就職・資格実績
│
├── about/                      # 学校案内
│   ├── index.html              # 学校概要・沿革
│   ├── access.html             # アクセス
│   └── facility.html           # 施設紹介
│
├── news/                       # お知らせ
│   ├── index.html              # 一覧（ページネーション付き）
│   └── 001.html 〜 035.html     # お知らせ詳細（35件）
│
├── contact/                    # お問い合わせ
│   ├── index.html              # 問い合わせ窓口
│   ├── request.html            # 資料請求フォーム
│   └── consultation.html       # 個別相談フォーム
│
├── assets/
│   ├── images/                 # 画像素材（ヒーロー画像・サイトマップ画像など）
│   └── logo.svg                # ロゴ
│
├── src/
│   └── input.css               # Tailwind 入力 CSS（@layer でコンポーネント定義）
├── dist/
│   └── output.css              # ビルド後 CSS（コミット対象）
│
├── tailwind.config.js          # カラー/フォント/サイズ拡張
├── package.json
├── README.md
└── CLAUDE.md
```

> **注**: 現状 **HTML は 58 ファイル**。新ページを追加したら `sitemap.html` / `sitemap-diagram.html` も更新すること。`components/` は `tailwind.config.js` の `content` に記載があるが実体は無い（共通パーツはコピー運用）。

---

## デザインガイドライン

### デザインテイスト

**日本の専門学校ウェブサイト**らしいデザイン：
- 信頼感・安心感を重視
- 情報がしっかり伝わる構成
- 清潔感のある配色
- 過度な装飾は避け、読みやすさを優先

### カラーパレット

`tailwind.config.js` で `primary` / `secondary` / `accent` を 50〜900 のスケールで定義済み。Tailwind ユーティリティ（`text-primary-600`, `bg-secondary-500` など）で使う。

| 用途 | Tailwind | カラーコード | 使用場面 |
|-----|----------|-------------|---------|
| プライマリ（信頼の青） | `primary-600` | #2563EB | ヘッダー、見出し、リンク |
| セカンダリ（アクティブオレンジ） | `secondary-500` | #F97316 | CTAボタン（強調）、アクセント |
| アクセント（成長の緑） | `accent-500` | #10B981 | 成功メッセージ、実績表示 |
| 背景（明） | `gray-100` | #F3F4F6 | セクション背景 |
| 背景（白） | `white` | #FFFFFF | メイン背景 |
| テキスト（濃） | `gray-900` | #1F2937 | 本文 |
| テキスト（薄） | `gray-500/600` | #6B7280 | 補足テキスト |

**学科ごとのアクセント色**（カード・ドロップダウンで使用）:
- 学科一覧: sky / ITエンジニア: blue / クリエイティブデザイン: pink / 医療ビジネス: teal

### タイポグラフィ

`tailwind.config.js` で `fontFamily.sans` と日本語向けの `fontSize`（行間広め）を定義済み。

```css
font-family: "Noto Sans JP", "Hiragino Kaku Gothic ProN", "Hiragino Sans", Meiryo, sans-serif;
```

| 要素 | PC | スマホ |
|-----|-----|-------|
| h1（ページタイトル） | 2.5rem (40px) | 1.875rem (30px) |
| h2（セクション見出し） | 2rem (32px) | 1.5rem (24px) |
| h3（小見出し） | 1.5rem (24px) | 1.25rem (20px) |
| 本文 | 1rem (16px) | 0.9375rem (15px) |
| 補足 | 0.875rem (14px) | 0.8125rem (13px) |

行間: 見出し 1.4〜1.5 / 本文 1.8〜2.0（日本語は行間広めが読みやすい）

### レイアウト

- **コンテナ幅**: 最大 1200px（`.container-custom` = `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8`）
- **セクション間隔**: PC 80〜100px / スマホ 48〜64px（`.section` = `py-16 md:py-24`）
- **グリッド**: 基本 12 カラム。カードは 3 カラム（PC）→ 1 カラム（スマホ）

### ボタン・カード（`src/input.css` のコンポーネントクラスを使う）

| クラス | 用途 |
|--------|------|
| `.btn` + `.btn-primary` | CTA（オレンジ）。`.btn-sm` / `.btn-lg` でサイズ調整 |
| `.btn` + `.btn-secondary` | 白地・青枠 |
| `.btn` + `.btn-outline` | ヒーロー上の白枠ボタン |
| `.card` / `.card-image` / `.card-body` / `.card-title` / `.card-text` | カード一式 |
| `.badge-primary` / `-secondary` / `-accent` | バッジ |
| `.stat` / `.stat-value` / `.stat-label` | 統計数値 |
| `.section-title` / `.section-title-en` / `.section-title-ja` | セクション見出し一式 |

### アニメーション

- 控えめで上品に。ホバーは `scale`/`-translate-y` 程度、`transition` は 0.2〜0.4s
- `src/input.css` に `fadeInUp` / `fadeIn` / `float` のキーフレームと `.animate-*` クラスを定義済み

---

## コンポーネント規約

### ヘッダー（全ページ共通）

- 固定ヘッダー（`.header`、スクロールで影が濃くなる）。高さ 64px（スマホ `h-16`）/ 80px（PC `h-20`）
- 構成: ロゴ + デスクトップナビ（`lg:` 以上）+ 資料請求ボタン + モバイルメニューボタン
- **「学科紹介」はドロップダウン**。アクセシビリティ対応で `role="menubar"` / `aria-haspopup` / `aria-expanded` / `aria-controls` を付与し、`data-dropdown*` 属性で JS が制御
- **モバイルは `#mobile-menu` 内のアコーディオン**（`data-accordion*` 属性で制御）

### フッター

- 背景: ダークグレー（`bg-gray-900`、`.footer`）
- 構成: ナビリンク + 学校情報 + SNS + コピーライト
- コピーライト表記（全ページ統一）: `© 2024 未来創造専門学校 All Rights Reserved.`

### セクション見出し

```html
<div class="section-title">
  <p class="section-title-en">SECTION TITLE</p>
  <h2 class="section-title-ja">日本語の見出し</h2>
</div>
```

---

## JavaScript 規約

- **共有 JS ファイルは無い**。各ページ末尾の単一の `<script>` ブロックにバニラ JS をインライン記述する。
- DOM の取得は **`data-*` 属性 / 既知の id** を使う（クラスセレクタでの挙動制御は避ける）:
  - ドロップダウン: `data-dropdown` / `data-dropdown-trigger` / `data-dropdown-menu` / `data-dropdown-icon`
  - モバイルアコーディオン: `data-accordion` / `data-accordion-trigger` / `data-accordion-content` / `data-accordion-icon`
  - モバイルメニュー開閉: `#mobile-menu-btn` / `#mobile-menu`
  - ヘッダースクロール: `#header`
- ナビ系の挙動（ドロップダウン開閉・ホバー遅延・キーボード操作・ヘッダースクロール）は**全ページで同じコードをコピー**して揃える。1ページだけ修正しないこと。
- アクセシビリティ: トグル時に `aria-expanded` を必ず更新し、キーボード（Esc/矢印）操作も維持する。

---

## 画像素材

### 使用方針

- ヒーロー等の主要画像は `assets/images/` にローカル配置（日本人/東アジア系の人物を優先）。
- 追加でフリー素材を直接 URL 参照する場合は以下の2サイトのみ:
  1. **Unsplash** — `https://images.unsplash.com/photo-{ID}?w={width}&q={quality}`
  2. **Pexels** — `https://images.pexels.com/photos/{ID}/pexels-photo-{ID}.jpeg?auto=compress&w={width}`
- いずれも商用利用可・クレジット不要。

### 画像選定の基準

- **人物**: 日本人または東アジア系を優先（検索例: `japanese students`, `asian college`, `japanese classroom`, `asian office`）
- **雰囲気**: 明るく清潔感・自然な笑顔・プロフェッショナル感
- **技術**: 最低 1920px 幅、高画質、背景がシンプル

### 画像最適化

- 形式: WebP 推奨（フォールバック JPG）／品質 80%
- 遅延読み込み: `loading="lazy"`
- 直接 URL は `w=1920&q=80` 等でサイズ・品質指定

---

## コンテンツ規約

### トーン＆マナー

- 丁寧語で統一／親しみやすく信頼感のある表現／専門用語は避け分かりやすく

### 数値の表記

- 就職率: ○○.○%（小数点以下1桁）
- 金額: ¥1,200,000（カンマ区切り）
- 年: 2024年（西暦）

---

## 作業時のチェックリスト

新規ページ追加・既存ページ変更時に確認すること:

1. ヘッダー / フッター / ナビ構造を既存ページからコピーして統一したか
2. CSS クラスを追加した場合、`npm run build:css` を実行して `dist/output.css` を更新・コミットしたか
3. 新ディレクトリのページで新規クラスを使う場合、`tailwind.config.js` の `content` にパスを追加したか
4. ページを追加した場合、`sitemap.html` と `sitemap-diagram.html` を更新したか
5. ナビ系 JS（ドロップダウン/アコーディオン/ヘッダー）を全ページで同一に保ったか
6. アクセシビリティ属性（`aria-*` / `role`）を維持したか
7. コピーライト表記（`© 2024 未来創造専門学校 All Rights Reserved.`）を揃えたか
