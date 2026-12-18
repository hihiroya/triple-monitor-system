---
name: workflow-hardening
description: GitHub Actions ワークフローの新規作成・編集時に、最新のセキュリティ基準（SHA固定・最小権限・zizmor/actionlint・pull_request_target 制約）を満たすためのチェックリストと検証手順。
---

# GitHub Actions Workflow Hardening Guide

`.github/workflows/` または `.github/actions/` を変更する際は、必ず以下を満たすこと。

## 1. 必須のセキュリティ要件

1. **最小権限**:
   - ファイル先頭に `permissions: {}` を宣言し、各ジョブに必要最小限の `permissions:` のみを付与する。
2. **フルコミット SHA 固定**:
   - すべての外部 `uses:` は 40 桁のコミット SHA で固定し、末尾にバージョンコメントを付ける（例: `uses: actions/checkout@<sha> # v7.0.1`）。
   - SHA は `gh api repos/<owner>/<repo>/git/ref/tags/<tag>` で取得する（annotated tag の場合は `git/tags/<sha>` を辿って commit SHA を取得する）。
   - このリポジトリは `allowed_actions: "selected"`（GitHub 公式 Action 以外のサードパーティ Action は完全 SHA ホワイトリスト制）を採用しているため、新しいサードパーティ Action を追加・更新した場合はリポジトリ設定（`actions/permissions/selected-actions`）にもフル SHA を登録すること。
3. **Credential 保護**:
   - `git push` を行わないジョブでは `actions/checkout` に `persist-credentials: false` を指定する。
   - `monitor-state` ブランチへ push する監視ジョブのみ、デフォルトの credential 保持を維持する。
4. **`pull_request_target` 制限**:
   - Public リポジトリでは GitHub のデフォルトポリシーにより `pull_request_target` はブロックされる。
   - 新規ワークフローには原則 `pull_request` を使用する。やむを得ず `pull_request_target` を使う場合は、PR コードを一切 checkout/実行しない設計にし、Actions event policy で対象ファイルを 1 ファイル限定で明示許可する。
5. **スクリプトインジェクション防止**:
   - `${{ github.event.* }}` や `${{ inputs.* }}` を `run:` シェルに直展開せず、必ず `env:` 経由で渡してダブルクォートで参照する。
6. **Node.js 24 ランタイム互換**:
   - 新規導入する JS Action は `action.yml` の `runs.using` が `node24` であることを事前に確認する。

## 2. 変更後の検証

- PR 作成後、`Quality Check` 内の以下がすべて成功することを確認する：
  - `Lint GitHub Actions workflows` (`rhysd/actionlint`)
  - `Audit GitHub Actions security with zizmor` (`zizmorcore/zizmor-action`)
  - CodeQL (`actions` 言語解析)
- `dependabot-auto-merge.yml` を変更した場合は、ローカルで `npm run test`（`tests/dependabot-auto-merge.test.ts`）が通ることを確認する。
