# 既知のSupabaseオブジェクト

会話上確認済みのテーブル名（列定義は本番から再確認する）:
admin_logs, admin_notifications, line_sessions, loan_adjustments,
loan_contracts, loan_ledger, loan_repayments, loan_requests,
message_settings, purchase_requests, ticket_types, tickets,
usage_history, usage_requests, users

既知のRPC名:
approve_ticket_purchase_v1
reject_ticket_purchase_v1
approve_ticket_usage_v1
reject_ticket_usage_v1
approve_loan_request
reject_loan_request
approve_loan_repayment_v1
reject_loan_repayment
adjust_loan_balance

RPCの引数名・型・権限は実装前に本番定義を取得して照合する。
