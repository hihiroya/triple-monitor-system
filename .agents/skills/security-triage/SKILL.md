---
name: security-triage
description: 脆弱性アラート・Dependabot PR・npm audit レポートを安全かつ一括でトリアージして修正する手順。セキュリティ対応や依存関係更新を依頼されたときに使用する。
---

# Security Triage & Remediation Runbook

## 1. 現状の把握

以下のコマンドで、未解決の脆弱性・Dependabot PR・セキュリティ Issue を一括確認する：

```bash
npm audit --json | jq '{metadata: .metadata.vulnerabilities, packages: (.vulnerabilities | keys)}'
gh pr list --author "app/dependabot" --state open
gh issue list --search "[Security] npm audit" --state open
```

## 2. 安全な一括修正手順

1. 新しい作業ブランチを作成する（例: `chore/security-deps-YYYYMMDD`）。
2. 必ず `--ignore-scripts` を付けて非破壊的修正を実行する：
   ```bash
   npm ci --ignore-scripts
   npm audit fix --ignore-scripts
   ```
   - **禁止**: `npm audit fix --force` は破壊的変更（例: `cheerio@0.22.0` へのダウングレード）を引き起こすため使用しない。
3. 残存する脆弱性を確認する：
   - `npm run audit:high` が 0 件（exit code 0）であることを確認する。
   - Moderate / Low で上流修正待ちの項目が残る場合は、影響範囲（本番依存か開発依存か、実際の呼び出し経路があるか）を PR 本文に明記する。

## 3. 検証と PR 作成

1. 全チェックを通過させる：
   ```bash
   npm run check
   npm run audit:high
   ```
2. PR を作成し、`Quality Check`（`dependency-review-action`, `gitleaks`, `audit:high`, `actionlint`, `zizmor`, テスト）および CodeQL がすべてグリーンになることを確認する。
3. マージ後、不要になった重複 Dependabot PR は Dependabot が自動クローズするか、手動で整理する。
