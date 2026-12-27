# アーキテクチャ

- LINE Messaging API: 利用者向け操作とWebhook
- Supabase: PostgreSQL、RLS、RPC、Edge Functions
- Admin Web: 管理者向け画面
- GitHub: ソース管理・CI

## 保護ルール
1. Service Role KeyはEdge Function等のサーバー側だけで使用。
2. 管理者権限はサーバー側で再検証。
3. 金額はJPY整数で扱う。
4. 購入・利用・借入・返済は申請と管理者承認を分離。
5. 監査ログと契約履歴を保持。
6. 現行DB/RPCの定義を確認せずに変更しない。
