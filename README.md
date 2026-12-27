# Poodle — LINE回数券・貸付返済管理

スマートフォン対応の管理画面とSupabase/LINE連携の開発土台です。

## 現在の段階
このZIPは**安全な初期構成**です。既存Supabase DBや `poodle` Edge Functionを上書きしません。
管理画面は現時点ではデモ表示で、実DBへの接続はまだ行いません。

## 構成
- `admin/`: スマートフォン対応の管理画面プロトタイプ
- `docs/`: システム設計と接続前チェック
- `supabase/functions/admin-api/`: 管理APIの安全な雛形（未デプロイ）
- `.github/workflows/`: CI用ワークフロー

## 重要な安全事項
- `.env` やAPIキー、LINEトークン、Supabase Service Role KeyをGitに登録しない。
- Service Role Keyをブラウザに渡さない。
- 本番DBの列・制約・RLS・RPC引数を実測するまでSQL変更や本番デプロイをしない。
- 既存 `poodle` Function は置き換えない。

## 次の工程
1. GitHubへアップロード
2. Supabaseから現行スキーマ/RPC定義を読み取り専用で確認
3. `poodle` の現行コードをバックアップ・レビュー
4. 管理者認証とAPIを接続
5. テスト後に個別デプロイ
