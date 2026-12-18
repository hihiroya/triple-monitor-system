# Repository Guidelines for AI Agents (Antigravity / Gemini)

このリポジトリ（`triple-monitor-system`）は、GitHub Actions 上で RSS / X (Twitter) / Notion / 公開 HTML を定期監視する TypeScript (ESM, Node.js >= 24) プロジェクトです。
AI エージェントが自立して安全かつ高品質に開発・保守を行うため、以下のルールを必ず遵守してください。

## 1. 方針と前提

- **完全無料運用**: 有料サービス・有料ライセンス・有料ランナーは導入しない。Public リポジトリの無料枠（GitHub Actions、Dependabot、CodeQL、Secret Scanning、Dependency Review、OSS ツール）のみで完結させる。
- **セキュリティ最優先**: CI やセキュリティチェックを緩めてグリーンにすること（`continue-on-error: true`、`|| true`、チェック削除、`.npmrc` 緩和、`--force` による破壊的ダウングレード等）は厳禁。

## 2. セキュリティ不変条件（絶対に壊さないこと）

1. **サプライチェーン保護**:
   - `.npmrc` の `ignore-scripts=true`、`allow-git=none`、`allow-remote=none`、`allow-file=none`、`allow-directory=none` を維持する。
   - 依存インストール・修正は必ず `--ignore-scripts` 付きで実行する（例: `npm ci --ignore-scripts`, `npm audit fix --ignore-scripts`）。
2. **シークレット保護とログ出力**:
   - ログ出力はシークレットマスクを通すため `src/logger.ts` に集約する。他のファイルで `console.*` を直接使わない（ESLint `no-console` で強制）。
   - シークレット値・トークン・Webhook URL をコード・設定・テスト・ログに直書きしない。
3. **状態ブランチの分離**:
   - 実行時の監視状態（`state/*.json`）は `monitor-state` ブランチでのみ更新する。`main` ブランチへ実行時状態を自動コミットしない。
4. **GitHub Actions の安全性**:
   - すべての外部 Action はタグ指定ではなく **40 桁のフルコミット SHA** で固定し、バージョンをコメントで併記する（例: `# v7.0.1`）。
   - 全ワークフローでトップレベルに `permissions: {}` を指定し、必要な最小権限だけをジョブ単位で付与する。
   - `git push` が不要なワークフローでは `actions/checkout` に `persist-credentials: false` を指定する。
   - `pull_request_target` を使うワークフローでは、絶対に PR コードを checkout・実行しない（`dependabot-auto-merge.yml` のみ Actions event policy で明示許可されている）。
   - `dependabot-auto-merge.yml` の判定ロジックを変更する場合は、`tests/dependabot-auto-merge.test.ts` で必ず回帰テストを行う。

## 3. 開発・検証の必須コマンド

変更をコミット・PR 作成する前に、ローカルで以下をすべて通過させること：

```bash
npm run check       # typecheck + build + validate:config + lint + knip + test:coverage + format:check
npm run audit:high  # High / Critical 脆弱性が 0 件であること
```

- フォーマット崩れがある場合は `npm run format` を実行する。
- TypeScript は厳格設定（`no-floating-promises`, `no-misused-promises`, `no-explicit-any`, `consistent-type-imports`）を維持する。

## 4. 利用可能なリポジトリスキル

以下の作業を行う際は、対応するスキル（`.agents/skills/*/SKILL.md`）を参照して手順通りに実行してください：

- **セキュリティ脆弱性・Dependabot PR 対応**: `.agents/skills/security-triage/SKILL.md`
- **GitHub Actions ワークフローの新規作成・変更**: `.agents/skills/workflow-hardening/SKILL.md`
