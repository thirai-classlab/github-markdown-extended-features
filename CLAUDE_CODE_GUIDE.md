# Claude Code 完全ガイド

Anthropic 公式 CLI ツール「Claude Code」の全機能リファレンス。
公式ドキュメント全 57 ページを網羅的に分析・整理。

## 目次

- [1. Claude Code とは](#1-claude-code-とは)
- [2. セットアップ](#2-セットアップ)
- [3. 利用可能な環境](#3-利用可能な環境)
- [4. モデル設定](#4-モデル設定)
- [5. 組み込みコマンド](#5-組み込みコマンド)
- [6. 拡張機能](#6-拡張機能)
- [7. CLAUDE.md メモリシステム](#7-claudemd-メモリシステム)
- [8. パーミッションシステム](#8-パーミッションシステム)
- [9. ユースケース別ワークフロー](#9-ユースケース別ワークフロー)
- [10. コスト管理](#10-コスト管理)
- [11. セキュリティ](#11-セキュリティ)
- [12. エンタープライズデプロイ](#12-エンタープライズデプロイ)
- [13. 効果的な使い方の哲学](#13-効果的な使い方の哲学)
- [14. キーボードショートカット](#14-キーボードショートカット)
- [15. セットアップチェックリスト](#15-セットアップチェックリスト)
- [まとめ: 機能一覧](#まとめ-機能一覧)

---

## 1. Claude Code とは

> [!NOTE]
> Claude Code は「チャットボット」ではなく「エージェント型コーディング環境」。ファイルの読み書き、コマンド実行、問題解決を自律的に行う。

### コアアーキテクチャ: エージェントループ

```mermaid
graph LR
    A[コンテキスト収集] --> B[アクション実行]
    B --> C[結果検証]
    C --> A
```

| フェーズ | 内容 |
|---------|------|
| コンテキスト収集 | ファイル読み取り、コマンド出力取得、ユーザー入力解析 |
| アクション実行 | ファイル編集、Bash コマンド実行、MCP ツール呼び出し |
| 結果検証 | テスト実行、差分確認、エラーチェック |

### 何ができるか

- コードベースの理解・探索・質問応答
- バグ修正・リファクタリング・新機能実装
- テスト作成・実行・検証
- Git 操作（コミット、PR 作成、ブランチ管理）
- ドキュメント生成・更新
- CLI ツール連携（`gh`, `aws`, `gcloud` 等）
- ブラウザ自動操作（Chrome 拡張連携）
- CI/CD パイプラインでの自動化

---

## 2. セットアップ

### 30 秒スタート

```bash
# インストール
npm install -g @anthropic-ai/claude-code

# 起動（プロジェクトディレクトリで）
cd your-project
claude
```

> [!TIP]
> 初回起動時に Anthropic アカウントでログインが必要。サードパーティプロバイダー（Bedrock, Vertex AI）使用時はログイン不要。

### 初期設定の推奨手順

```bash
# CLAUDE.md を自動生成（プロジェクト構造を分析して作成）
/init

# パーミッション設定
/permissions

# サンドボックス設定（推奨）
/sandbox

# テーマ設定
/config
```

### 前提条件

| 要件 | 詳細 |
|------|------|
| Node.js | v18 以上 |
| OS | macOS, Linux, Windows (WSL 推奨) |
| アカウント | Anthropic アカウント or サードパーティプロバイダー |

---

## 3. 利用可能な環境

Claude Code は **10 の環境** で利用可能。

```mermaid
graph TD
    CC[Claude Code] --> CLI[ターミナル CLI]
    CC --> VSC[VS Code 拡張]
    CC --> JB[JetBrains 拡張]
    CC --> DT[デスクトップアプリ]
    CC --> WEB[Claude.ai Web]
    CC --> GHA[GitHub Actions]
    CC --> GL[GitLab CI/CD]
    CC --> SL[Slack 連携]
    CC --> CH[Chrome 拡張]
    CC --> API[ヘッドレス / API]
```

<details>
<summary>各環境の詳細比較</summary>

| 環境 | 特徴 | 主な用途 |
|------|------|---------|
| **ターミナル CLI** | フル機能。全スラッシュコマンド対応 | メイン開発環境 |
| **VS Code** | GUI 統合。差分ビュー、セレクション共有 | IDE 内開発 |
| **JetBrains** | IntelliJ 系 IDE 統合。診断情報共有 | Java/Kotlin 開発 |
| **デスクトップアプリ** | 並列セッション、Git Worktree 管理 | マルチタスク開発 |
| **Claude.ai Web** | クラウド VM で非同期実行 | リモート作業、並列処理 |
| **GitHub Actions** | `@claude` メンションで PR/Issue 対応 | CI/CD 自動化 |
| **GitLab CI/CD** | GitLab MR 自動化 (ベータ) | GitLab ワークフロー |
| **Slack** | チャンネルからコーディングタスク実行 | チーム連携 |
| **Chrome** | ブラウザ自動操作、DOM/コンソール読み取り | UI テスト、デバッグ |
| **ヘッドレス** | `claude -p` で非対話実行 | スクリプト、バッチ処理 |

</details>

### VS Code でのセットアップ

```
vscode:extension/anthropic.claude-code
```

| ショートカット | 機能 |
|--------------|------|
| <kbd>Cmd</kbd>+<kbd>Esc</kbd> | Claude パネルとエディタ間のフォーカス切替 |
| <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>Esc</kbd> | 新しい会話をエディタタブで開く |
| <kbd>Option</kbd>+<kbd>K</kbd> | `@` メンション参照の挿入 |
| <kbd>Cmd</kbd>+<kbd>N</kbd> | 新規会話（Claude フォーカス時） |

### Chrome 連携

```bash
# Chrome 連携モードで起動
claude --chrome

# 既存セッションで有効化
/chrome
```

> [!IMPORTANT]
> Chrome 連携には Claude in Chrome 拡張 v1.0.36+ が必要。Brave, Arc 等の Chromium 系ブラウザは非対応。

---

## 4. モデル設定

### モデルエイリアス

```mermaid
graph LR
    D[default] --> S45[Sonnet 4.5]
    S[sonnet] --> S45
    O[opus] --> O46[Opus 4.6]
    H[haiku] --> H45[Haiku 4.5]
    OP[opusplan] --> O46P["Opus 4.6 (計画) + Sonnet 4.5 (実行)"]
```

| エイリアス | モデル | 用途 |
|-----------|--------|------|
| `default` / `sonnet` | Sonnet 4.5 | 日常的なコーディング |
| `opus` | Opus 4.6 | 複雑な推論・大規模タスク |
| `haiku` | Haiku 4.5 | 高速・低コスト処理 |
| `opusplan` | Opus 4.6 + Sonnet 4.5 | 計画は Opus、実行は Sonnet |

### モデル切り替え

```bash
# セッション中
/model opus

# 起動時に指定
claude --model opus

# 環境変数
export ANTHROPIC_MODEL=claude-opus-4-6
```

### Effort Level (思考量の調整)

| レベル | 効果 | 用途 |
|--------|------|------|
| `low` | 最小限の思考 | 単純な質問 |
| `medium` | 標準 | 一般的なタスク |
| `high` | 最大限の思考 | 複雑な問題解決 |

```bash
# セッション中に切り替え
/model

# 環境変数で設定
export CLAUDE_CODE_EFFORT_LEVEL=high
```

### Fast Mode

> [!NOTE]
> **研究プレビュー機能**。同じ Opus 4.6 モデルが **2.5 倍高速** に動作する。品質は同一、コストは高い。

```bash
# 有効化
/fast
```

| 項目 | 通常モード | Fast モード |
|------|-----------|------------|
| 入力 (< 200K) | $15/MTok | $30/MTok |
| 出力 (< 200K) | $75/MTok | $150/MTok |
| 速度 | 標準 | 2.5 倍 |
| 品質 | 同一 | 同一 |

### 拡張コンテキスト

```bash
# 100 万トークンコンテキストを有効化
/model sonnet [1m]
```

> [!WARNING]
> 拡張コンテキストはコストが増加する。200K 超のコンテキストでは入力トークン単価が上がる。

---

## 5. 組み込みコマンド

### 主要コマンド一覧

| コマンド | 機能 | カテゴリ |
|---------|------|---------|
| `/help` | ヘルプ表示 | 基本 |
| `/init` | CLAUDE.md 自動生成 | セットアップ |
| `/config` | 設定メニュー | セットアップ |
| `/permissions` | パーミッション設定 | セキュリティ |
| `/sandbox` | サンドボックス設定 | セキュリティ |
| `/model` | モデル切り替え | モデル |
| `/fast` | Fast Mode 切り替え | モデル |
| `/clear` | コンテキストリセット | セッション |
| `/compact` | 会話の要約・圧縮 | セッション |
| `/rewind` | チェックポイントに巻き戻し | セッション |
| `/resume` | 過去の会話を再開 | セッション |
| `/rename` | セッション名変更 | セッション |
| `/cost` | トークン使用量・コスト表示 | コスト |
| `/status` | 認証・設定ステータス確認 | デバッグ |
| `/bug` | バグ報告 | フィードバック |
| `/hooks` | フック設定 | 拡張 |
| `/agents` | サブエージェント管理 | 拡張 |
| `/vim` | Vim モード有効化 | UI |
| `/output-style` | 出力スタイル変更 | UI |
| `/statusline` | ステータスライン設定 | UI |
| `/chrome` | Chrome 連携 | 連携 |
| `/ide` | IDE 連携 | 連携 |
| `/terminal-setup` | ターミナル最適化 | セットアップ |
| `/install-github-app` | GitHub App インストール | CI/CD |

### CLI オプション

```bash
# 非対話モード
claude -p "このプロジェクトの説明"

# JSON 出力
claude -p "API エンドポイント一覧" --output-format json

# ストリーミング JSON
claude -p "テスト実行して修正" --output-format stream-json

# 会話の続行
claude --continue

# 特定セッション再開
claude --resume

# PR から再開
claude --from-pr 123

# ツール自動許可
claude -p "テスト実行して修正" --allowedTools "Bash,Read,Edit"

# システムプロンプト追加
claude -p "レビュー" --append-system-prompt "日本語で回答"

# リモート実行
claude --remote "認証バグを修正"
```

---

## 6. 拡張機能

### 拡張機能の比較

```mermaid
graph TD
    EXT[拡張機能] --> MCP[MCP サーバー]
    EXT --> HK[Hooks]
    EXT --> SK[Skills]
    EXT --> SA[Subagents]
    EXT --> PL[Plugins]

    MCP --> |外部ツール連携| DB[(データベース)]
    MCP --> |外部ツール連携| API[外部 API]
    HK --> |決定的自動化| LINT[Lint/Format]
    SK --> |知識注入| DOCS[ドキュメント]
    SA --> |タスク委任| WORKER[専門ワーカー]
    PL --> |統合パッケージ| ALL[全機能バンドル]
```

| 機能 | 役割 | 実行タイミング | 制御 |
|------|------|--------------|------|
| **MCP** | 外部ツール連携 | Claude が呼び出し | AI 判断 |
| **Hooks** | 自動化スクリプト | ライフサイクルイベント時 | 決定的 |
| **Skills** | 知識・ワークフロー注入 | 関連時 or 手動 | AI / 手動 |
| **Subagents** | 専門タスク委任 | Claude が委任 | AI / 手動 |
| **Plugins** | 上記全てのバンドル | インストール時 | 統合 |

### MCP (Model Context Protocol)

外部サービスを Claude Code に接続する標準プロトコル。

```bash
# MCP サーバーの追加
claude mcp add github --transport http https://api.githubcopilot.com/mcp/
claude mcp add --transport sse my-server https://my-mcp.example.com/sse

# stdio サーバー
claude mcp add my-db -- npx -y @anthropic-ai/mcp-server-postgres postgres://...

# 一覧・削除
claude mcp list
claude mcp remove github
```

<details>
<summary>MCP サーバーの設定例</summary>

**`.mcp.json` (プロジェクトレベル)**

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "postgres": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-postgres", "postgres://localhost/mydb"]
    }
  }
}
```

</details>

### Hooks

ライフサイクルイベントに応じて決定的にスクリプトを実行する仕組み。CLAUDE.md の指示（アドバイザリー）と異なり、**確実に実行される**。

| イベント | タイミング | 用途例 |
|---------|----------|--------|
| `PreToolUse` | ツール使用前 | コマンド検証、SQL 読み取り専用チェック |
| `PostToolUse` | ツール使用後 | lint 自動実行、フォーマット |
| `SessionStart` | セッション開始時 | 環境セットアップ |
| `Stop` | Claude 停止前 | クリーンアップ、通知 |
| `SubagentStart` | サブエージェント開始時 | 監視 |
| `SubagentStop` | サブエージェント終了時 | 結果検証 |

```bash
# 対話的に設定
/hooks

# Claude に書かせる
"ファイル編集後に自動で eslint を実行するフックを書いて"
```

<details>
<summary>Hooks 設定例 (.claude/settings.json)</summary>

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "npx eslint --fix $CLAUDE_FILE_PATHS"
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "echo $CLAUDE_TOOL_INPUT | jq -r '.command' | grep -qE '^(rm|sudo)' && echo 'BLOCK: 危険なコマンド' && exit 1 || true"
          }
        ]
      }
    ]
  }
}
```

</details>

### Skills

`SKILL.md` ファイルで定義する再利用可能な知識・ワークフロー。

```bash
# スキルディレクトリ
.claude/skills/review.md      # プロジェクトレベル
~/.claude/skills/commit.md    # ユーザーレベル
```

<details>
<summary>スキルファイルの例</summary>

```markdown
---
name: code-review
description: コードレビューを実施
arguments:
  - name: target
    description: レビュー対象のファイルパス
disable-model-invocation: false
---

# コードレビュー手順

1. $ARGUMENTS.target のファイルを読み取る
2. 以下の観点でレビュー:
   - セキュリティ脆弱性
   - パフォーマンス問題
   - コードスタイル
3. 問題をリスト化して報告
```

</details>

### Custom Subagents

独自のコンテキストとツールセットを持つ専門エージェント。

```bash
# サブエージェントの作成・管理
/agents
```

<details>
<summary>サブエージェント定義ファイルの例</summary>

**`.claude/agents/reviewer.md`**

```markdown
---
name: code-reviewer
description: コード品質とベストプラクティスをレビュー
tools: Read, Glob, Grep
model: haiku
permissionMode: plan
---

あなたはコードレビュアーです。
以下の観点でコードを分析してください:
- セキュリティ脆弱性
- パフォーマンスボトルネック
- 保守性・可読性
```

</details>

| フィールド | 必須 | 説明 |
|-----------|:----:|------|
| `name` | :white_check_mark: | 一意識別子 |
| `description` | :white_check_mark: | 委譲条件の説明 |
| `tools` | | 使用可能ツール |
| `model` | | `sonnet` / `opus` / `haiku` / `inherit` |
| `permissionMode` | | `default` / `acceptEdits` / `plan` / `bypassPermissions` |
| `memory` | | 永続メモリスコープ (`user` / `project` / `local`) |

### Plugins

Skills + Agents + Hooks + MCP をバンドルした統合パッケージ。

```bash
# プラグインブラウズ・インストール
/plugins
```

---

## 7. CLAUDE.md メモリシステム

> [!IMPORTANT]
> CLAUDE.md は Claude Code の**最重要設定ファイル**。毎回の会話開始時に自動読み込みされ、Claude の行動指針となる。

### 階層構造

```mermaid
graph TD
    ENT["Enterprise CLAUDE.md<br/>(管理者設定)"] --> PROJ["プロジェクト CLAUDE.md<br/>(./CLAUDE.md)"]
    PROJ --> RULES[".claude/rules/*.md<br/>(モジュール化ルール)"]
    RULES --> USER["ユーザー CLAUDE.md<br/>(~/.claude/CLAUDE.md)"]
    USER --> LOCAL[".claude/settings.local.json<br/>(ローカル設定)"]

    style ENT fill:#ff6b6b,color:#fff
    style PROJ fill:#ffa500,color:#fff
    style RULES fill:#ffd700,color:#000
    style USER fill:#2ecc71,color:#fff
    style LOCAL fill:#3498db,color:#fff
```

| レベル | パス | 共有範囲 |
|--------|------|---------|
| Enterprise | OS 固有パス | 組織全体 |
| Project | `./CLAUDE.md` | チーム (Git 管理) |
| Rules | `.claude/rules/*.md` | チーム (Git 管理) |
| User | `~/.claude/CLAUDE.md` | 個人のみ |
| Local | `.claude/settings.local.json` | 個人のみ |

### 効果的な CLAUDE.md の書き方

```markdown
# プロジェクトルール

## ビルド・テスト
- `npm run build` でビルド
- `npm test` でテスト実行
- 単一テスト: `npm test -- --grep "テスト名"`

## コードスタイル
- TypeScript strict mode 必須
- インデント: 2 スペース
- IMPORTANT: 日本語コメント厳禁。英語のみ

## Git ルール
- コミットメッセージは Conventional Commits 形式
- PR には必ずテストを含める

## アーキテクチャ
- src/api/ — REST API ハンドラ
- src/services/ — ビジネスロジック
- src/models/ — データモデル

@docs/architecture.md
```

> [!TIP]
> **各行が「これを消したら Claude がミスするか？」テストに合格するべき。** 合格しない行は削除する。肥大化した CLAUDE.md は逆効果。

### やるべきこと / やらないこと

| :white_check_mark: 含めるべき | :x: 含めないべき |
|------|------|
| Claude が推測できないビルドコマンド | コードを読めば分かること |
| デフォルトと異なるコードスタイル | 標準的な言語規約 |
| テスト実行手順 | 詳細な API ドキュメント |
| リポジトリ固有のアーキテクチャ決定 | 頻繁に変更される情報 |
| 開発環境の特殊事情 | ファイルごとの説明 |

### インポート構文

```markdown
@docs/architecture.md
@.claude/rules/testing.md
```

> `@path/to/file` で外部ファイルの内容を CLAUDE.md に取り込み可能。

---

## 8. パーミッションシステム

### パーミッションモード

| モード | 動作 | 切り替え |
|--------|------|---------|
| **Default** | 各アクションで承認を求める | 起動時デフォルト |
| **Auto-accept Edits** | ファイル編集を自動承認、副作用コマンドは確認 | <kbd>Shift</kbd>+<kbd>Tab</kbd> |
| **Plan Mode** | 読み取り専用。分析・計画のみ | <kbd>Shift</kbd>+<kbd>Tab</kbd> |
| **Delegate Mode** | Claude を調整役に制限 (Agent Teams 用) | <kbd>Shift</kbd>+<kbd>Tab</kbd> |

### パーミッションルール構文

```
Tool(specifier)
```

**例:**

| ルール | 意味 |
|--------|------|
| `Bash(npm test)` | `npm test` コマンドを許可 |
| `Bash(git *)` | `git` で始まるコマンドを全て許可 |
| `Edit` | 全てのファイル編集を許可 |
| `Read(~/.ssh/*)` | SSH キーの読み取りを拒否 (deny リスト) |

### 設定レベル

```mermaid
graph LR
    M[Managed<br/>管理者] --> C[CLI 引数] --> L[Local<br/>ローカル] --> P[Project<br/>プロジェクト] --> U[User<br/>ユーザー]

    style M fill:#ff6b6b,color:#fff
```

> [!WARNING]
> `--dangerously-skip-permissions` はインターネットアクセスのないサンドボックス環境でのみ使用すること。任意のコマンド実行はデータ損失・流出のリスクがある。

---

## 9. ユースケース別ワークフロー

### :bug: バグ修正

```
エラーメッセージを貼り付けて:
"セッションタイムアウト後にログインが失敗する。
src/auth/ の認証フロー、特にトークンリフレッシュを確認して。
再現する失敗テストを書いてから修正して。"
```

### :sparkles: 新機能開発

> [!TIP]
> **「まず探索、次に計画、それからコーディング」** が最も効果的なワークフロー。

```mermaid
graph LR
    E["1. 探索<br/>(Plan Mode)"] --> P["2. 計画<br/>(Plan Mode)"]
    P --> I["3. 実装<br/>(Normal Mode)"]
    I --> C["4. コミット"]
```

**Step 1 — 探索** (Plan Mode):
```
src/auth を読んでセッションとログインの処理方法を理解して
```

**Step 2 — 計画** (Plan Mode):
```
Google OAuth を追加したい。変更が必要なファイルは？
セッションフローは？計画を作って
```
<kbd>Ctrl</kbd>+<kbd>G</kbd> でテキストエディタで計画を直接編集可能。

**Step 3 — 実装** (Normal Mode):
```
計画に従って OAuth フローを実装して。
コールバックハンドラのテストを書いて、テストスイートを実行して修正して
```

**Step 4 — コミット**:
```
変更を説明的なメッセージでコミットして PR を作って
```

### :recycle: リファクタリング

```
deprecated API の使用箇所を見つけて、
モダンな API に段階的にリファクタリングして。
各ステップでテストが通ることを確認して
```

### :memo: コードレビュー

```
サブエージェントを使って最新の変更をレビューして。
セキュリティ、パフォーマンス、保守性の観点で
```

### :test_tube: テスト作成

```
foo.py のテストを書いて。
ユーザーがログアウトしているエッジケースをカバーして。
モックは使わないで。テストを実行して通ることを確認して
```

### :rocket: CI/CD 自動化

**GitHub Actions:**

```yaml
name: Claude Code
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
jobs:
  claude:
    runs-on: ubuntu-latest
    steps:
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

PR や Issue で `@claude` をメンションして指示。

### :computer: ヘッドレス・バッチ処理

```bash
# 単発実行
claude -p "このプロジェクトを説明して"

# JSON 出力でパイプライン連携
claude -p "API エンドポイント一覧" --output-format json | jq '.result'

# ファイル群を一括処理
for f in src/**/*.ts; do
  claude -p "型の問題を修正: $f" --allowedTools "Read,Edit"
done

# 自動コミット作成
claude -p "ステージした変更を見て適切なコミットを作成して" \
  --allowedTools "Bash(git diff *),Bash(git log *),Bash(git commit *)"
```

### :globe_with_meridians: Web (クラウド) 実行

```bash
# ターミナルからウェブセッションを起動
& 認証バグを修正して src/auth/login.ts

# CLI から
claude --remote "認証バグを修正して"

# ウェブセッションをローカルに取り込み
/teleport
```

### :people_holding_hands: Agent Teams (実験的)

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

リーダーがチームメンバーに個別タスクを委任し、並列で作業。

---

## 10. コスト管理

### コスト概要

| 指標 | 値 |
|------|-----|
| 平均日次コスト | $6 / 開発者 |
| 90% のユーザー | $12 / 日 以下 |
| チーム利用時 (Sonnet 4.5) | $100-200 / 開発者 / 月 |

### コスト削減戦略

| 戦略 | 効果 | 方法 |
|------|------|------|
| **会話の圧縮** | :zap: 高 | `/compact` で手動圧縮、自動圧縮は 95% で発動 |
| **具体的なクエリ** | :zap: 高 | 曖昧なリクエストは不要なスキャンを誘発 |
| **タスク分割** | :zap: 中 | 大きなタスクを分割して `/clear` |
| **履歴クリア** | :zap: 中 | タスク間で `/clear` |
| **モデル選択** | :zap: 高 | 単純タスクには `haiku`、複雑なタスクのみ `opus` |

### レート制限ガイドライン

| チーム規模 | 推奨 TPM / ユーザー | 推奨 RPM / ユーザー |
|-----------|:-------------------:|:-------------------:|
| 1-5 人 | 200k-300k | 5-7 |
| 5-20 人 | 100k-150k | 2.5-3.5 |
| 20-50 人 | 50k-75k | 1.25-1.75 |
| 50-100 人 | 25k-35k | 0.62-0.87 |
| 100-500 人 | 15k-20k | 0.37-0.47 |
| 500+ 人 | 10k-15k | 0.25-0.35 |

> [!NOTE]
> レート制限は組織レベルで適用。チーム規模が大きいほど同時利用率が下がるため、1 人あたりの TPM は減少。

---

## 11. セキュリティ

### チェックポイント

ファイル編集を自動追跡し、以前の状態に巻き戻し可能。

```
Esc × 2  →  Rewind メニュー
/rewind   →  Rewind メニュー
```

| 復元オプション | 内容 |
|--------------|------|
| 会話のみ | メッセージを巻き戻し、コード変更は保持 |
| コードのみ | 会話を保持、ファイル変更を元に戻す |
| 両方 | 両方を以前の時点に復元 |

> [!WARNING]
> Bash コマンド (`rm`, `mv`, `cp` 等) による変更は追跡されない。Claude のファイル編集ツール経由の変更のみ。Git の代替ではない。

### サンドボックス

```bash
/sandbox
```

| 分離レイヤー | 内容 |
|-------------|------|
| **ファイルシステム** | 作業ディレクトリとサブディレクトリのみ書き込み可 |
| **ネットワーク** | 承認ドメインのみアクセス可。プロキシサーバー経由 |
| **OS レベル** | macOS: Seatbelt、Linux: bubblewrap |

> [!CAUTION]
> ファイルシステムとネットワークの**両方の分離が必須**。片方だけでは SSH キーの流出やバックドア設置のリスクがある。

### プロンプトインジェクション対策

| 対策 | 説明 |
|------|------|
| パーミッションシステム | 機密操作に明示的承認 |
| コンテキスト認識分析 | 有害な指示を検出 |
| 入力サニタイゼーション | コマンドインジェクション防止 |
| コマンドブロックリスト | `curl`, `wget` をデフォルトブロック |
| 分離コンテキスト | Web フェッチは別コンテキストウィンドウ |
| コマンドインジェクション検出 | ホワイトリスト済みでも疑わしいコマンドは手動承認 |

### データプライバシー

| ユーザー種別 | トレーニング利用 | 保持期間 |
|-------------|:---------------:|---------|
| Consumer (Free/Pro/Max) | 選択可 | 許可: 5 年 / 非許可: 30 日 |
| Commercial (Team/Enterprise/API) | :x: 不使用 | 30 日 (ゼロ保持オプションあり) |

テレメトリの無効化:

```bash
export DISABLE_TELEMETRY=1                          # Statsig
export DISABLE_ERROR_REPORTING=1                     # Sentry
export CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1    # 全て一括
```

---

## 12. エンタープライズデプロイ

### プロバイダー比較

| 機能 | Anthropic API | Amazon Bedrock | Google Vertex AI | Microsoft Foundry |
|------|:------------:|:--------------:|:----------------:|:-----------------:|
| 認証 | API キー | AWS 認証情報 | GCP 認証情報 | API キー / Entra ID |
| コスト追跡 | ダッシュボード | AWS Cost Explorer | GCP Billing | Azure Cost Management |
| プロンプトキャッシング | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |

### Bedrock セットアップ

```bash
export CLAUDE_CODE_USE_BEDROCK=1
export AWS_REGION=us-east-1

# 認証 (いずれか)
aws configure                              # Option A
export AWS_ACCESS_KEY_ID=...               # Option B
aws sso login --profile=myprofile          # Option C
export AWS_BEARER_TOKEN_BEDROCK=...        # Option E
```

### Vertex AI セットアップ

```bash
export CLAUDE_CODE_USE_VERTEX=1
export CLOUD_ML_REGION=global
export ANTHROPIC_VERTEX_PROJECT_ID=your-project-id
```

### LLM Gateway 経由

```bash
# Bedrock + Gateway
export CLAUDE_CODE_USE_BEDROCK=1
export ANTHROPIC_BEDROCK_BASE_URL='https://your-gateway.com/bedrock'
export CLAUDE_CODE_SKIP_BEDROCK_AUTH=1

# Vertex + Gateway
export CLAUDE_CODE_USE_VERTEX=1
export ANTHROPIC_VERTEX_BASE_URL='https://your-gateway.com/vertex'
export CLAUDE_CODE_SKIP_VERTEX_AUTH=1
```

### Managed Settings (管理者設定)

管理者がローカル設定で上書きされない組織ポリシーを強制可能。

| プラットフォーム | 設定パス |
|----------------|---------|
| macOS | `/Library/Application Support/ClaudeCode/managed-settings.json` |
| Linux | `/etc/claude-code/managed-settings.json` |

---

## 13. 効果的な使い方の哲学

### 最重要原則: コンテキストウィンドウの管理

> [!IMPORTANT]
> **コンテキストウィンドウが埋まると性能が劣化する。** 管理が最も重要。

| :white_check_mark: やるべき | :x: やらないべき |
|------|------|
| タスク間で `/clear` | 1 セッションで無関係なタスクを混在 |
| 具体的なプロンプト | 「調べて」とだけ指示 |
| サブエージェントで探索を分離 | メイン会話で大量ファイル読み取り |
| `/compact` で定期的に圧縮 | コンテキスト上限まで放置 |

### 最高のレバレッジ: 検証手段を与える

> [!TIP]
> Claude に**自分の作業を検証する手段**を与えることが、最も効果的な方法。テスト、スクリーンショット比較、lint 出力の確認など。

**悪い例:**
```
メール検証関数を実装して
```

**良い例:**
```
validateEmail を書いて。テストケース:
- user@example.com → true
- invalid → false
- user@.com → false
実装後にテストを実行して
```

### 失敗パターンと対策

| パターン | 問題 | 対策 |
|---------|------|------|
| **Kitchen-sink セッション** | 無関係なタスクの混在 | タスク間で `/clear` |
| **繰り返し修正** | 失敗アプローチがコンテキストを汚染 | 2 回修正したら `/clear` して再プロンプト |
| **肥大化 CLAUDE.md** | 重要なルールが無視される | 徹底的に削減、フックに変換 |
| **検証なし信頼** | もっともらしいが不正確な実装 | テスト・スクリプト・スクリーンショットで検証 |
| **無限探索** | スコープなしの調査がコンテキストを消費 | スコープを絞る or サブエージェント使用 |

---

## 14. キーボードショートカット

### ターミナル (CLI)

| ショートカット | 機能 |
|--------------|------|
| <kbd>Enter</kbd> | メッセージ送信 |
| <kbd>Esc</kbd> | 現在のアクションを中断 |
| <kbd>Esc</kbd> × 2 | Rewind メニュー |
| <kbd>Shift</kbd>+<kbd>Tab</kbd> | パーミッションモード切替 |
| <kbd>Ctrl</kbd>+<kbd>G</kbd> | テキストエディタで計画を編集 |
| <kbd>Ctrl</kbd>+<kbd>O</kbd> | Verbose モード切替 (思考過程表示) |
| <kbd>Ctrl</kbd>+<kbd>B</kbd> | サブエージェントをバックグラウンドに |
| <kbd>Option</kbd>+<kbd>T</kbd> | 拡張思考の切替 |
| <kbd>\\</kbd>+<kbd>Enter</kbd> | 改行 (送信せず) |
| <kbd>Shift</kbd>+<kbd>Enter</kbd> | 改行 (対応ターミナルのみ) |
| <kbd>Tab</kbd> | 補完 |

### VS Code

| ショートカット | 機能 |
|--------------|------|
| <kbd>Cmd</kbd>+<kbd>Esc</kbd> | エディタ ↔ Claude パネル |
| <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>Esc</kbd> | 新規会話 (エディタタブ) |
| <kbd>Option</kbd>+<kbd>K</kbd> | `@` メンション挿入 |
| <kbd>Cmd</kbd>+<kbd>N</kbd> | 新規会話 |

### Agent Teams

| ショートカット | 機能 |
|--------------|------|
| <kbd>Shift</kbd>+<kbd>Up</kbd> / <kbd>Down</kbd> | メンバー切替 (In-process モード) |

### Vim モード (有効時)

<details>
<summary>Vim キーバインド一覧</summary>

| カテゴリ | キー | 機能 |
|---------|------|------|
| モード | <kbd>Esc</kbd> | NORMAL モード |
| モード | <kbd>i</kbd> / <kbd>I</kbd> / <kbd>a</kbd> / <kbd>A</kbd> | INSERT モード |
| 移動 | <kbd>h</kbd><kbd>j</kbd><kbd>k</kbd><kbd>l</kbd> | 左下上右 |
| 移動 | <kbd>w</kbd> / <kbd>e</kbd> / <kbd>b</kbd> | 単語単位移動 |
| 移動 | <kbd>0</kbd> / <kbd>$</kbd> / <kbd>^</kbd> | 行頭 / 行末 / 非空白行頭 |
| 編集 | <kbd>x</kbd> | 1 文字削除 |
| 編集 | <kbd>d</kbd><kbd>d</kbd> | 行削除 |
| 編集 | <kbd>c</kbd><kbd>w</kbd> | 単語変更 |
| 編集 | <kbd>.</kbd> | 最後の操作を繰り返し |
| Y/P | <kbd>y</kbd><kbd>y</kbd> | 行ヤンク |
| Y/P | <kbd>p</kbd> / <kbd>P</kbd> | ペースト |

</details>

---

## 15. セットアップチェックリスト

- [x] **インストール**: `npm install -g @anthropic-ai/claude-code`
- [ ] **認証**: `claude` で初回ログイン
- [ ] **CLAUDE.md 作成**: `/init` でプロジェクト設定を自動生成
- [ ] **パーミッション設定**: `/permissions` で安全なコマンドをホワイトリスト化
- [ ] **サンドボックス有効化**: `/sandbox` で OS レベルの分離を設定
- [ ] **ターミナル最適化**: `/terminal-setup` で Shift+Enter を設定
- [ ] **Git Hooks 連携**: `"ファイル編集後に eslint を実行するフックを書いて"` で自動化
- [ ] **MCP サーバー追加**: `claude mcp add` で外部ツールを接続
- [ ] **IDE 拡張インストール**: VS Code or JetBrains から拡張をインストール
- [ ] **チーム向け**: CLAUDE.md を Git にチェックイン

---

## まとめ: 機能一覧

| # | 機能 | カテゴリ | 重要度 |
|---|------|---------|:------:|
| 1 | CLAUDE.md メモリ | 設定 | :star::star::star: |
| 2 | パーミッションシステム | セキュリティ | :star::star::star: |
| 3 | チェックポイント / Rewind | セーフティ | :star::star::star: |
| 4 | Plan Mode | ワークフロー | :star::star::star: |
| 5 | `/clear` & `/compact` | コンテキスト管理 | :star::star::star: |
| 6 | MCP サーバー | 拡張 | :star::star: |
| 7 | Hooks | 自動化 | :star::star: |
| 8 | Skills | 知識注入 | :star::star: |
| 9 | Custom Subagents | タスク委任 | :star::star: |
| 10 | サンドボックス | セキュリティ | :star::star: |
| 11 | ヘッドレスモード | 自動化 | :star::star: |
| 12 | Chrome 連携 | UI テスト | :star: |
| 13 | Agent Teams | 並列作業 | :star: |
| 14 | Fast Mode | パフォーマンス | :star: |
| 15 | Output Styles | カスタマイズ | :star: |
| 16 | Plugins | 統合パッケージ | :star: |
| 17 | Web 実行 | クラウド | :star: |
| 18 | GitHub Actions | CI/CD | :star: |
| 19 | Slack 連携 | チーム | :star: |
| 20 | Desktop アプリ | GUI | :star: |

---

**参考:**
- [Claude Code 公式ドキュメント](https://code.claude.com/docs/ja/overview)
- [Claude Code GitHub](https://github.com/anthropics/claude-code)
- [Anthropic Trust Center](https://trust.anthropic.com)
