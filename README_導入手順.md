# Tmac Labs 公開サイト v1.0 — 公開前ドラフト

## 配置方法
CraftProfit の Private リポジトリとは分離して、GitHub に `tmac-labs` という Public リポジトリを作成する。ZIPを展開した中身（index.html がある階層）をリポジトリのルートへ配置する。`.nojekyll` も含める。公開する前に下記チェックを実施する。

GitHub の Settings → Pages → Deploy from a branch → main / (root) → Save。設定後に表示されるURLを確認する。予定URL: https://tmac1234.github.io/tmac-labs/ （未公開・未検証）

## 公開前チェック（必須）
- 問い合わせ専用メールを作成し、受信確認を行う。privacy.html、privacy-en.html、support.html の未設定箇所を実際のメールアドレス（必要に応じ mailto リンク）へ置換。
- 正式な開発者名表記がPlay Consoleと一致するか確認。Tmac Labsはブランド名であり、法的な氏名・住所等の公開要件を代替しない。
- 制定日を設定し、日英両方のポリシーのドラフト表示を外す前に、実装・正式ビルド・SDK・通信・ログ・権限・OSバックアップ・購入情報・問い合わせ対応について実態を確認。収集・共有されるデータの種類、目的、提供先、保管・削除等を必要に応じ具体化し、Play Console データセーフティ申告と一致させる。問い合わせで受け取る情報についても方針を追記する。
- 実際の公開時点のGoogle Playポリシーを確認。公式参照: https://support.google.com/googleplay/android-developer/answer/10144311
- 正式公開後、アプリ紹介の公開準備中表示を更新し、確認済みのストアリンクを追加する。架空のストアリンクは掲載しない。
- 公開URLをログアウト状態・スマートフォンで開き、日英ページ・問い合わせ先・画像・リンクを確認。アプリ設定画面とPlay Consoleに確定したポリシーURLを設定する。
- 公開リポジトリにアプリのソース、秘密情報、署名鍵、端末DB、検証ログを混入させない。

## 補足
HTML/CSSのみ。JavaScript、外部フォント、解析タグ、広告、問い合わせフォームは導入していない。既存CraftProfitアイコンを使用。GitHub Pages自体の運営者による処理はアプリの処理と区別する。ブランドロゴはテキストによる暫定表現。掲載ページは日英併記の一部を除き日本語、ポリシーは日英別ページ。
