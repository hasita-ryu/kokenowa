# KOKENOWA — 苔の制作記録

静的サイト（GitHub Pages）と Supabase Auth / Database / Storage の構成。
一般閲覧は認証不要。編集は確認済みの管理者アカウントのみデータベース側のポリシーで許可される。

## 公開
GitHub のリポジトリに index.html, config.js, vendor/, package.json, package-lock.json を配置し、Settings → Pages で main / root を指定する。
config.js は公開可能な Supabase publishable key のみを含む。secret/service_role キーは絶対に含めない。

## 管理者
Supabase Authentication → Users で、既に管理者として許可されたメールアドレスのユーザーを作成する。パスワードは本人が設定し、メール確認済みである必要がある。
ページ右上の設定から管理者ログインを行う。一般ユーザー向けの登録画面はない。
公開前に管理者での記録作成・編集・削除と画像の追加・削除を検証する。

旧ローカル版の記録は、旧版の設定から JSON バックアップを書き出し、管理者設定で読み込む。
内容は公開されるため、読み込む前に確認する。

## 依存関係
Supabase JS SDK 2.121.0 を固定。vendor/supabase.js は公式 npm パッケージの UMD 版。
