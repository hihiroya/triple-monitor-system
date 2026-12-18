# Security Policy

## セキュリティ自動化体制

このリポジトリでは、以下の無料セキュリティ機構を組み合わせて継続的に保護しています。

- **依存関係管理**: Dependabot（version updates / security updates + cooldown 設定）と、保護ルール連動の `dependabot-auto-merge.yml`
- **PR 差分セキュリティ検査**: `actions/dependency-review-action`、`npm run audit:high`、`gitleaks`、`actionlint`、`zizmor`
- **静的コード・ワークフロー解析**: GitHub Code Scanning (CodeQL: `javascript-typescript` / `actions`)
- **シークレット保護**: GitHub Secret Scanning + Push Protection
- **定期監査**: `security-audit.yml` による週次 `npm audit` と Issue 自動同期
- **サプライチェーン防御**: `.npmrc` による `ignore-scripts=true` および非公式インストール元の禁止、外部 Action のフルコミット SHA 固定

## 脆弱性の報告

セキュリティ上の問題を発見した場合は、公開 Issue には記載せず、GitHub の **Security Advisories（Private vulnerability reporting）** またはリポジトリメンテナへの直接連絡にてご報告ください。
