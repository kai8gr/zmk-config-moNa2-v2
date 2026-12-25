---
description: "moNa2_keymap プロジェクトの GitHub / ZMK 運用ルール（fork元への影響禁止・ブランチ分離方針）"
---

# Project Rules: `moNa2_keymap` (`kai8gr/zmk-config-moNa2-v2`)

## 1. fork元（upstream）リポジトリへの影響行為の厳禁（最重要）

- fork元である **`shakushakupanda/zmk-config-moNa2-v2`** およびその親 **`sayu-hub/zmk-config-moNa2-v2`** に対して、以下の書き込み・通知を伴う操作を **一切禁止** する：
  - Pull Request の作成・コメント・レビュー
  - Issue / Discussion の作成・コメント
  - ブランチ・タグへの push やワークフロー実行
- fork元リポジトリに対して許可されるのは **読み取り（閲覧・比較・`main` への Sync fork / fetch）のみ** とする。
- 注意：`gh pr create` 等の `gh` CLI コマンドは、fork リポジトリ内で `-R` / `--repo` を省略するとデフォルトで fork元（`shakushakupanda/zmk-config-moNa2-v2`）を対象にすることがある。PR 作成等を行う場合は、必ず `-R kai8gr/zmk-config-moNa2-v2` を明示し、操作先が自分自身のリポジトリであることを事前確認すること。

## 2. ブランチ運用ルール

- **`main` ブランチ**：`shakushakupanda/zmk-config-moNa2-v2` (`main`) の完全ミラーとして保持し、直接編集・直接 push しない（upstream 同期専用）。
- **`my-keymap` ブランチ（デフォルトブランチ）**：個人のキーマップ・設定変更およびファームウェアビルドはすべてこのブランチ上で行う。

## 3. 変更ファイルの最小化ルール

- upstream 更新時のコンフリクトを防ぐため、個人設定の変更は原則以下のファイルに限定する：
  - `config/mona2.keymap`
  - `boards/shields/mona2/mona2_r.overlay`
  - `boards/shields/mona2/mona2.dtsi`
  - `config/mona2_r.conf`（必要な場合のみ）
  - `AGENTS.md`（本ルールファイル）
- `config/west.yml`、`build.yaml`、`.github/workflows/` は原則 upstream の定義をそのまま維持する。
