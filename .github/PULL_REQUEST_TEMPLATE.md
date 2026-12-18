## 概要

<!-- 変更の目的と内容を簡潔に記載してください -->

## 変更内容

-

## セキュリティ・品質チェックリスト

- [ ] `npm run check`（typecheck / build / validate:config / lint / knip / test:coverage / format:check）が通過した
- [ ] `npm run audit:high` で High / Critical 脆弱性が 0 件である
- [ ] シークレット・トークン・Webhook URL をコードやログに直書きしていない（ログ出力は `src/logger.ts` を使用）
- [ ] `.npmrc` のインストール制限や `--ignore-scripts` を緩和していない
- [ ] ワークフロー変更時は外部 Action をフル SHA 固定し、`permissions: {}` と最小権限を守っている
