# ゴンドラスタジオ 公式ホームページ（GitHub Pages対応）

ゴンドラスタジオが個人開発する iOS 向けゲームアプリ（各種クレーンゲーム・シミュレーションゲーム）の紹介、動画配信ガイドライン、ならびに App Store 審査要件（サポート窓口・プライバシーポリシー）をまとめた1ページ完結の軽量静的ランディングページ（Pure HTML / CSS / Vanilla JS）です。

## ファイル構成

```text
homepage/
├── index.html                           # メインページ（HTML + 最小限のインラインVanilla JS）
├── style.css                            # スタイルシート（CSS変数・スマホファースト完全レスポンシブ）
├── .nojekyll                            # GitHub Pages での Jekyll 無効化
├── README.md                            # 本ドキュメント
├── apps/                                # アプリ別紹介ページ
│   └── kuji_crane_2d/
│       └── index.html                   # 「RETRO CRANE 2D - 三角くじクレーン」紹介ページ
├── assets/                              # アイコン・スクリーンショット画像配置用フォルダ
│   ├── gondola-icon.svg                 # ゴンドラモチーフのスタジオアイコン（ファビコン兼デフォルトアイコン）
│   ├── apps/
│   │   └── kuji_crane_2d/               # 三角くじクレーン用アイコン・画面キャプチャ群
│   └── .gitkeep
└── gas/                                 # Google Apps Script 用セットアップコード（APIキー等は含みません）
    ├── 1_create_form_and_sheet.gs       # Googleフォーム＆連携スプレッドシート一括自動作成スクリプト
    └── 2_auto_classify_inquiries.gs     # スプレッドシート連携・Gemini API 自動分類スクリプト
```

> **注意**: `gas/` フォルダは Google Apps Script（`script.google.com` およびスプレッドシートの Apps Script エディタ）へ貼り付けて使うセットアップ用スクリプトです。GitHub Pages の公開対象（`docs/` やルート）へアップロードする必要はありません（API キーも一切含まれていません）。

## 公開前チェックリスト

公開前に `./index.html` 末尾の `SITE_CONFIG` を必要に応じて編集してください（開発者名 `"ゴンドラスタジオ"` は設定済みです）。

1. **Googleフォーム URL の設定**
   - 作成したGoogleフォームの共有URLを `googleFormUrl` に設定してください。設定すると「現在フォーム準備中」バッジが消え、CTAボタンからフォームが開くようになります。
2. **App Store URL の設定（アプリ公開時）**
   - App Store のアプリページまたはデベロッパーページが公開されたら `storeUrls.appStore` にURLを設定してください。
3. **アイコン画像の差し替え（任意）**
   - スタジオアイコンは初期状態でゴンドラSVGアイコン（`gondola-icon.svg` 相当）を表示します。PNG画像へ差し替える場合は `./assets/icon.png` を配置してください。
   - 各アプリの個別アイコンを差し替える場合は `./assets/apps/<app_id>/icon.png` を配置してください（未配置時は自動でカスタムSVGアイコンを表示します）。
     - `<app_id>`: `retro_crane_2d`, `kuji_crane_2d`, `takoyaki_crane_2d`, `hook_crane_2d`, `stick_crane_2d`, `shizuku_window`（タイトル：「結露」）
4. **動画配信・SNS投稿ガイドラインの確認**
   - 収益化許可の範囲や免責事項が意図通りかご確認ください。

## GitHub Pages での公開手順

### パターンA：ホームページ専用リポジトリのルートで公開する場合
1. GitHub で新しいリポジトリ（例：`gondola-studio-site`）を作成します。
2. `homepage/` フォルダの中身（`index.html`, `style.css`, `.nojekyll`, `assets/` 等）をリポジトリのルートに配置してプッシュします。
3. GitHub リポジトリの **Settings → Pages** を開き、**Source** を `Deploy from a branch`、**Branch** を `main` / `/(root)` に設定して **Save** します。

### パターンB：既存リポジトリの `docs/` フォルダで公開する場合
1. リポジトリ直下に `docs/` フォルダを作成し、`homepage/` フォルダの中身をそのまま `docs/` 内にコピーします。
2. コミット＆プッシュ後、GitHub リポジトリの **Settings → Pages** で **Branch** を `main` / `/docs` に設定して **Save** します。

## App Store Connect へのURL登録ガイド

リポジトリ `gondola-studio.github.io` で GitHub Pages を公開すると、公開後の URL は `https://gondola-studio.github.io/` になります（※リポジトリが Private / Pages 未有効化の間はまだつながりません）。公開後に App Store Connect へ以下を設定します。

- **サポート URL（Support URL）**:
  - `https://gondola-studio.github.io/#support`（または `https://gondola-studio.github.io/`）
- **プライバシーポリシー URL（Privacy Policy URL）**:
  - `https://gondola-studio.github.io/#privacy`
  - `#privacy` で開いた場合も本文が自動で展開された状態になるため、審査担当者およびユーザーが直接閲覧できます。
