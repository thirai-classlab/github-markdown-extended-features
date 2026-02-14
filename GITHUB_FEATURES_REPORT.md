# GitHub 機能 完全ガイド 2025-2026

GitHub プラットフォームが提供する全機能・サービス・連携システムの包括的リファレンス。

---

## :compass: ユースケース別クイックナビゲーション

> **やりたいこと** から最適な機能・セクションへ直接ジャンプできます。

<table>
<tr>
<td width="50%" valign="top">

### :hammer_and_wrench: 開発・ビルド

| やりたいこと | 関連機能 |
|-------------|---------|
| コードを管理したい | [Repositories](#21-repositories) |
| コードレビューしたい | [Pull Requests](#23-pull-requests) |
| CI/CD パイプラインを構築したい | [GitHub Actions](#3-github-actions) |
| テストを自動化したい | [Actions ユースケース](#36-主なユースケース) |
| ビルドを高速化したい | [キャッシュ](#キャッシュ) / [マトリクスビルド](#マトリクスビルド) |
| クラウドにデプロイしたい | [デプロイ・クラウド Actions](#-デプロイクラウド) / [OIDC](#oidc-openid-connect) |
| コンテナを管理したい | [Container Registry](#62-container-registry-ghcrio) |
| パッケージを公開したい | [GitHub Packages](#6-github-packages--container-registry) |
| 静的サイトを公開したい | [GitHub Pages](#8-github-pages) |
| クラウド開発環境を使いたい | [Codespaces](#7-github-codespaces) |

</td>
<td width="50%" valign="top">

### :shield: セキュリティ・品質

| やりたいこと | 関連機能 |
|-------------|---------|
| コードの脆弱性を検出したい | [CodeQL / Code Security](#41-github-advanced-security-ghas) |
| シークレットの漏洩を防ぎたい | [Secret Protection](#41-github-advanced-security-ghas) |
| 依存関係の脆弱性を管理したい | [Dependabot](#42-dependabot) |
| サプライチェーンを保護したい | [Artifact Attestation](#artifact-attestation成果物証明) |
| セキュリティスキャンを CI に組み込みたい | [セキュリティ Actions](#-セキュリティコード品質) |
| SBOM を生成・管理したい | [SBOM / Advisory DB](#43-github-advisory-database) |

</td>
</tr>
<tr>
<td width="50%" valign="top">

### :robot: AI・自動化

| やりたいこと | 関連機能 |
|-------------|---------|
| AI でコーディングを加速したい | [GitHub Copilot](#5-github-copilot-と-ai-機能) |
| AI にタスクを自律実行させたい | [Coding Agent](#54-copilot-coding-agent) / [Agent Mode](#53-agent-mode) |
| 自然言語でアプリを作りたい | [GitHub Spark](#181-github-spark) |
| AI モデルを試したい | [GitHub Models](#182-github-models) |
| Issue/PR 管理を自動化したい | [ユーティリティ Actions](#-ユーティリティ) |
| ワークフローを標準化したい | [再利用可能ワークフロー](#再利用可能ワークフロー-reusable-workflows) |

</td>
<td width="50%" valign="top">

### :handshake: チーム・組織・連携

| やりたいこと | 関連機能 |
|-------------|---------|
| プロジェクトを管理したい | [Projects](#25-projects) |
| チームで議論したい | [Discussions](#24-discussions) |
| Slack/Teams に通知したい | [サードパーティ連携](#コミュニケーション) |
| Jira と連携したい | [プロジェクト管理連携](#プロジェクト管理) |
| Enterprise で統制したい | [GitHub Enterprise](#14-github-enterprise) |
| API で自動化したい | [REST / GraphQL API](#10-github-api) |
| CLI で操作したい | [GitHub CLI](#11-github-cli) |
| IDE から GitHub を使いたい | [IDE 連携](#12-ide-連携拡張機能) |
| OSS を支援したい | [Sponsors](#16-github-sponsors) |
| 教育で活用したい | [Education](#15-education--open-source-プログラム) |

</td>
</tr>
</table>

---

## :book: 目次

<details open>
<summary><strong>全セクション一覧</strong></summary>

| # | セクション | 概要 |
|--:|-----------|------|
| 1 | [プラットフォーム概要](#1-プラットフォーム概要) | GitHub の全体像と規模 |
| 2 | [コア機能](#2-コア機能) | Repos, Issues, PRs, Discussions, Projects, Wiki |
| 3 | [GitHub Actions](#3-github-actions) | CI/CD、ワークフロー自動化、Marketplace |
| 4 | [セキュリティ機能](#4-セキュリティ機能) | GHAS, Dependabot, Advisory DB, SBOM |
| 5 | [GitHub Copilot と AI 機能](#5-github-copilot-と-ai-機能) | Copilot, Agent Mode, Coding Agent, MCP |
| 6 | [GitHub Packages / Container Registry](#6-github-packages--container-registry) | npm, Maven, Docker, ghcr.io |
| 7 | [GitHub Codespaces](#7-github-codespaces) | クラウド開発環境 |
| 8 | [GitHub Pages](#8-github-pages) | 静的サイトホスティング |
| 9 | [GitHub Apps / OAuth Apps](#9-github-apps--oauth-apps) | アプリ開発、Marketplace |
| 10 | [GitHub API](#10-github-api) | REST API, GraphQL API |
| 11 | [GitHub CLI](#11-github-cli) | コマンドラインツール (gh) |
| 12 | [IDE 連携・拡張機能](#12-ide-連携拡張機能) | VS Code, JetBrains, Xcode 等 |
| 13 | [サードパーティ連携](#13-サードパーティ連携) | Slack, Jira, AWS, Azure, GCP 等 |
| 14 | [GitHub Enterprise](#14-github-enterprise) | Cloud, Server, EMU |
| 15 | [Education / Open Source プログラム](#15-education--open-source-プログラム) | Student Pack, Classroom, OSS Fund |
| 16 | [GitHub Sponsors](#16-github-sponsors) | OSS メンテナ支援 |
| 17 | [GitHub Mobile](#17-github-mobile) | iOS / Android アプリ |
| 18 | [新機能・先端機能](#18-新機能先端機能) | Spark, Models, Spaces, Agentic Workflows |
| — | [全体まとめ](#全体まとめ) | 機能一覧表と 2025-2026 トレンド |

</details>

---

## 1. プラットフォーム概要

```mermaid
graph TD
    GH[GitHub Platform] --> CORE[コア機能]
    GH --> ACTIONS[Actions CI/CD]
    GH --> SEC[セキュリティ]
    GH --> AI[Copilot / AI]
    GH --> PKG[Packages]
    GH --> CS[Codespaces]
    GH --> PAGES[Pages]
    GH --> API[API / CLI]
    GH --> ENT[Enterprise]
    GH --> ECO[エコシステム]

    CORE --> REPO[Repositories]
    CORE --> PR[Pull Requests]
    CORE --> ISS[Issues]
    CORE --> PROJ[Projects]
    CORE --> DISC[Discussions]
    CORE --> WIKI[Wiki]

    SEC --> GHAS[Advanced Security]
    SEC --> DEP[Dependabot]
    SEC --> SCAN[Code Scanning]

    AI --> COMP[Code Completions]
    AI --> CHAT[Copilot Chat]
    AI --> AGENT[Coding Agent]
    AI --> SPARK[GitHub Spark]

    ECO --> IDE[IDE 連携]
    ECO --> INT[サードパーティ連携]
    ECO --> MKT[Marketplace]
```

### プラットフォーム規模 (2025)

| 指標 | 数値 |
|------|-----:|
| 開発者数 | 1 億 8,000 万+ |
| リポジトリ数 | 6 億 3,000 万+ |
| Actions 年間実行時間 | 115 億分 |
| 日次ジョブ数 | 7,100 万 |
| Copilot ユーザー | 2,000 万+ |

---

## 2. コア機能

### 2.1 Repositories

GitHub の基本単位。全プロジェクトファイルと完全なリビジョン履歴を格納する。

| 機能 | 説明 |
|------|------|
| **ブランチ管理** | ブランチ作成・マージ・保護ルール |
| **タグ** | リリースポイントのマーク |
| **Protected Branches** | マージ要件の強制（レビュー・ステータスチェック等） |
| **CODEOWNERS** | ファイルパスごとのレビュアー自動アサイン |
| **テンプレートリポジトリ** | 新リポジトリの雛形 |
| **アーカイブ** | 読み取り専用化 |

### 2.2 Issues

```mermaid
stateDiagram-v2
    [*] --> Open: 作成
    Open --> InProgress: アサイン
    InProgress --> Review: PR リンク
    Review --> Closed: マージ / 解決
    Open --> Closed: クローズ
    Closed --> Open: 再オープン
    Closed --> [*]
```

**2025 年の強化機能:**

- **サブイシュー**: 親子関係でタスクを分解（パブリックプレビュー）
- **改良フィルターバー**: オートコンプリートとシンタックスハイライト
- **ラピッド作成**: 「さらに作成」オプション
- **Issue フォーム/テンプレート**: アルファベット順ソート

### 2.3 Pull Requests

| 機能 | 説明 |
|------|------|
| インラインコメント | コード行ごとのレビュー |
| サジェスションブロック | 修正コードの提案 |
| 必須レビュー | マージ前の承認要件 |
| Auto-merge | 条件充足時の自動マージ |
| Merge Queue | マージの順序管理 |
| Draft PR | WIP の明示 |
| ステータスチェック | CI/CD 結果の統合 |

### 2.4 Discussions

リポジトリスコープのフォーラム型コラボレーションツール。

- カテゴリ分類（Q&A、アナウンス、アイデア等）
- ポール（投票）機能
- ベストアンサー選出（Q&A カテゴリ）
- スレッド形式の会話

> [!NOTE]
> Discussions は GraphQL API のみで利用可能（REST API では未対応）。

### 2.5 Projects

```mermaid
graph LR
    P[Projects] --> TV[テーブルビュー]
    P --> BV[ボードビュー<br/>Kanban]
    P --> RV[ロードマップビュー<br/>Timeline]

    TV --> CF[カスタムフィールド]
    TV --> CHART[チャート]
    BV --> AUTO[自動化]
    RV --> MILE[マイルストーン]
```

| ビュー | 用途 |
|--------|------|
| **テーブル** | 高密度レイアウトでのデータ管理 |
| **ボード** | Kanban 方式のタスク管理 |
| **ロードマップ** | タイムラインベースの計画 |

### 2.6 Wiki

リポジトリ付属のドキュメントスペース。Markdown 対応、ブラウザ編集、コマンドライン編集（独立した Git リポジトリとしてバックアップ）。

---

## 3. GitHub Actions

### 3.1 アーキテクチャ概要

```mermaid
graph TD
    EVENT[イベント発火] --> WF[ワークフロー .yml]
    WF --> JOB1[Job 1]
    WF --> JOB2[Job 2]
    WF --> JOB3[Job 3]

    JOB1 --> STEP1A[Step 1: checkout]
    JOB1 --> STEP1B[Step 2: setup-node]
    JOB1 --> STEP1C[Step 3: npm test]

    JOB2 --> STEP2A[Step 1: checkout]
    JOB2 --> STEP2B[Step 2: docker build]
    JOB2 --> STEP2C[Step 3: docker push]

    JOB3 --> STEP3A[Step 1: deploy]

    JOB1 -.->|needs| JOB3
    JOB2 -.->|needs| JOB3

    subgraph Runner
        JOB1
        JOB2
        JOB3
    end
```

> [!IMPORTANT]
> Jobs はデフォルトで **並列実行** される。`needs` キーワードで依存関係を定義すると順次実行になる。

### 3.2 トリガーイベント

<details>
<summary>全トリガーイベント一覧（クリックで展開）</summary>

| カテゴリ | イベント |
|----------|---------|
| **コード** | `push`, `pull_request`, `pull_request_target`, `pull_request_review`, `pull_request_review_comment` |
| **Issue** | `issues`, `issue_comment`, `label` |
| **スケジュール** | `schedule` (cron 構文) |
| **手動** | `workflow_dispatch` (入力パラメータ対応), `repository_dispatch` (API/Webhook 経由) |
| **ワークフロー連鎖** | `workflow_run`, `workflow_call` |
| **レジストリ** | `registry_package`, `release` |
| **ブランチ/タグ** | `create`, `delete`, `branch_protection_rule` |
| **コラボレーション** | `fork`, `watch`, `star`, `discussion`, `discussion_comment` |
| **デプロイ** | `deployment`, `deployment_status` |
| **ページビルド** | `page_build` |
| **プロジェクト** | `project`, `project_card`, `project_column` |
| **その他** | `status`, `check_run`, `check_suite`, `merge_group` |

</details>

> [!CAUTION]
> `GITHUB_TOKEN` によってトリガーされたイベント（`workflow_dispatch` と `repository_dispatch` 除く）は新しいワークフロー実行を作成しない。これにより無限ループが防止される。

### 3.3 ランナー

#### GitHub ホステッドランナー

| OS | ラベル | 備考 |
|----|--------|------|
| Ubuntu | `ubuntu-latest` (24.04), `ubuntu-22.04`, `ubuntu-24.04` | 最も一般的 |
| Windows | `windows-latest` (2022), `windows-2022`, `windows-2025` | 2025 イメージ GA |
| macOS | `macos-latest`, `macos-13`, `macos-14`, `macos-15` | macOS 15 GA |

#### ラージランナー (Team/Enterprise)

| タイプ | スペック |
|--------|---------|
| **高性能** | 最大 64 vCPU / 256 GB RAM |
| **GPU** | GPU パワード（2024年4月〜GA） |
| **ARM64 Linux** | Arm Neoverse プロセッサ |
| **Windows ARM64** | 2025年〜GA |

#### セルフホステッドランナー

```yaml
# Actions Runner Controller (ARC) によるKubernetesオートスケーリング
# エフェメラルモード推奨: 1ジョブ1ランナー→自動削除
runs-on: my-arc-runner-set
```

| 特徴 | 説明 |
|------|------|
| カスタムラベル | ジョブルーティング用 |
| ランナーグループ | 組織的管理 |
| エフェメラルモード | クリーンな環境を保証 |
| ARC | Kubernetes ベースのオートスケーリング |

#### 2026年料金変更

> [!WARNING]
> - GitHub ホステッドランナー料金が最大 **39% 値下げ**（2026年1月1日〜）
> - セルフホステッドランナーに **$0.002/分** のクラウドプラットフォーム料金が追加（プライベートリポジトリ）

### 3.4 アクションの種類

| 種類 | 説明 | 実行環境 |
|------|------|----------|
| **JavaScript** | ランナー上で直接実行、起動が高速 | 全 OS |
| **Docker コンテナ** | 環境ごとパッケージ化 | Linux のみ |
| **Composite** | 複数ステップを1アクションに結合 | 全 OS |

### 3.5 Marketplace 人気アクション

#### :star: 公式アクション (actions/*)

| アクション | 用途 | 利用率 |
|-----------|------|--------|
| `actions/checkout` | リポジトリコードのチェックアウト | ~95% |
| `actions/setup-node` | Node.js 環境セットアップ (キャッシュ対応) | :white_check_mark: |
| `actions/setup-python` | Python 環境セットアップ | :white_check_mark: |
| `actions/setup-java` | Java/JDK セットアップ | :white_check_mark: |
| `actions/setup-go` | Go 環境セットアップ | :white_check_mark: |
| `actions/setup-dotnet` | .NET SDK セットアップ | :white_check_mark: |
| `actions/cache` | 依存関係のキャッシュ | :white_check_mark: |
| `actions/upload-artifact` | ビルド成果物の保存 | :white_check_mark: |
| `actions/download-artifact` | 成果物の取得 | :white_check_mark: |
| `actions/github-script` | Octokit 経由の GitHub API 操作 | :white_check_mark: |
| `actions/labeler` | PR の自動ラベリング | :white_check_mark: |
| `actions/stale` | 古い Issue/PR の管理 | :white_check_mark: |
| `actions/attest-build-provenance` | SLSA ビルド来歴証明 | :white_check_mark: |

#### :lock: セキュリティ・コード品質

| アクション | 用途 |
|-----------|------|
| `github/codeql-action` | セマンティックコード分析（脆弱性検出） |
| `github/super-linter` | 50+ 言語対応マルチリンター |
| `snyk/actions` | 依存関係・コンテナ・IaC 脆弱性スキャン |
| `aquasecurity/trivy-action` | コンテナイメージ脆弱性スキャナ |
| `ossf/scorecard-action` | OpenSSF サプライチェーンセキュリティ評価 |
| `SonarSource/sonarcloud-github-action` | SonarCloud コード品質分析 |

#### :rocket: デプロイ・クラウド

| アクション | 用途 |
|-----------|------|
| `aws-actions/configure-aws-credentials` | AWS OIDC 認証 |
| `azure/login` | Azure OIDC 認証 |
| `google-github-actions/auth` | GCP OIDC 認証 |
| `docker/build-push-action` | Docker イメージのビルド&プッシュ |
| `docker/login-action` | Docker レジストリ認証 |
| `hashicorp/setup-terraform` | Terraform CLI セットアップ |

#### :wrench: ユーティリティ

| アクション | 用途 |
|-----------|------|
| `peter-evans/create-pull-request` | PR のプログラム作成 |
| `peaceiris/actions-gh-pages` | GitHub Pages デプロイ |
| `softprops/action-gh-release` | リリース作成 |
| `dorny/paths-filter` | 変更ファイルベースの条件実行 |
| `slackapi/slack-github-action` | Slack 通知 |

### 3.6 主なユースケース

```mermaid
mindmap
  root((GitHub Actions))
    CI
      ビルド自動化
      テスト実行
      リント/コードスタイル
      コードカバレッジ
    CD
      クラウドデプロイ
      コンテナデプロイ
      Kubernetes
      サーバーレス
      静的サイト
    セキュリティ
      SAST CodeQL
      依存関係スキャン
      コンテナスキャン
      IaC スキャン
      シークレット検出
    リリース
      セマンティックバージョニング
      成果物署名
      パッケージ公開
      SLSA 準拠
    自動化
      Issue/PR ラベリング
      Stale 管理
      通知ワークフロー
      ドキュメント生成
      スケジュール実行
```

### 3.7 高度な機能

#### マトリクスビルド

複数の変数組み合わせを並列ジョブとして実行:

```yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest, macos-latest]
    node: [18, 20, 22]
    include:
      - os: ubuntu-latest
        node: 22
        experimental: true
    exclude:
      - os: windows-latest
        node: 18
  fail-fast: false        # 1つ失敗しても他を継続
  max-parallel: 4         # 並列数制限
```

#### 再利用可能ワークフロー (Reusable Workflows)

```yaml
# 呼び出し先: .github/workflows/reusable-deploy.yml
on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
    secrets:
      deploy_key:
        required: true
```

```yaml
# 呼び出し元
jobs:
  deploy:
    uses: org/repo/.github/workflows/reusable-deploy.yml@v1
    with:
      environment: production
    secrets:
      deploy_key: ${{ secrets.DEPLOY_KEY }}
```

> [!TIP]
> 再利用可能ワークフローは最大 **4 レベル** までネスト可能。組織横断的な CI/CD 標準化に最適。

#### Environments（デプロイ環境）

```mermaid
graph LR
    DEV[Development] -->|自動| STG[Staging]
    STG -->|承認必要| PROD[Production]

    STG --- RULES1[Wait Timer: 5分]
    PROD --- RULES2[Required Reviewers: 2名]
    PROD --- RULES3[Branch: main のみ]
```

| 保護ルール | 説明 |
|-----------|------|
| **必須レビュアー** | 最大 6 名/チームの承認が必要 |
| **待機タイマー** | 0〜43,200 分の遅延 |
| **ブランチ/タグ制限** | デプロイ可能なブランチを限定 |
| **カスタム保護ルール** | サードパーティ統合（監視ツール等） |

#### OIDC (OpenID Connect)

**長期保存のクレデンシャル不要** でクラウドにアクセス:

```yaml
permissions:
  id-token: write
  contents: read
steps:
  - uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::123456789:role/my-role
      aws-region: us-east-1
```

```mermaid
sequenceDiagram
    participant WF as ワークフロー
    participant GH as GitHub OIDC Provider
    participant AWS as クラウドプロバイダー

    WF->>GH: JWT トークン要求
    GH-->>WF: JWT トークン発行
    WF->>AWS: JWT トークン提示
    AWS-->>WF: 短期アクセストークン発行
    WF->>AWS: 短期トークンでアクセス
```

#### Secrets 管理

| スコープ | 説明 |
|---------|------|
| **Organization secrets** | 組織内リポジトリ横断（ポリシー制御可） |
| **Repository secrets** | リポジトリ内全ワークフローで使用可 |
| **Environment secrets** | 特定環境参照時のみ使用可（承認後） |

#### キャッシュ

```yaml
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-node-
```

| 仕様 | 値 |
|------|-----|
| リポジトリあたりの上限 | 10 GB |
| 未アクセスキャッシュの削除 | 7 日後 |
| キャッシュサービス | 2025 年 2 月新サービス展開 |

#### Concurrency Groups（並行制御）

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true  # 新しい実行で古い実行をキャンセル
```

#### Artifact Attestation（成果物証明）

**Sigstore** による成果物の署名・検証:

- SLSA フレームワーク準拠のビルド来歴証明
- 短期 Sigstore 証明書による署名生成
- `gh attestation verify` CLI で検証
- 公開リポジトリ → Sigstore 公開インスタンス
- プライベートリポジトリ → GitHub プライベート Sigstore インスタンス

#### Expressions・Contexts・Functions

<details>
<summary>コンテキスト一覧（クリックで展開）</summary>

| コンテキスト | 説明 |
|-------------|------|
| `github` | イベントペイロード、リポジトリ、アクター、ref、SHA |
| `env` | 環境変数 |
| `vars` | 設定変数 |
| `job` | 現在のジョブ情報 |
| `steps` | ステップの出力・ステータス |
| `runner` | ランナー OS、アーキテクチャ、一時ディレクトリ |
| `secrets` | シークレット値 |
| `inputs` | ワークフロー/アクション入力 |
| `matrix` | マトリクスプロパティ |
| `needs` | 依存ジョブからの出力 |
| `strategy` | マトリクス戦略情報 |

</details>

**組み込み関数:**

| 関数 | 用途 |
|------|------|
| `contains()`, `startsWith()`, `endsWith()` | 文字列検査 |
| `format()` | 文字列フォーマット |
| `toJSON()`, `fromJSON()` | JSON 変換 |
| `hashFiles()` | ファイルハッシュ計算 |
| `success()`, `failure()`, `always()`, `cancelled()` | ステータスチェック |

#### Service Containers

```yaml
services:
  postgres:
    image: postgres:16
    env:
      POSTGRES_PASSWORD: postgres
    ports:
      - 5432:5432
    options: >-
      --health-cmd pg_isready
      --health-interval 10s
  redis:
    image: redis:7
    ports:
      - 6379:6379
```

### 3.8 ベストプラクティス

<details>
<summary>:lock: セキュリティのベストプラクティス</summary>

1. **アクションをフル SHA でピン留め**（タグではなくコミット SHA）
   ```yaml
   uses: actions/checkout@a5ac7e51b41094c92402da3b24376905380afc29  # v4.1.6
   ```
2. **最小権限の `permissions` を設定** — 全ワークフローに明示的に記述
3. **OIDC を使用** — 長期クレデンシャルの secrets 保存を回避
4. **`pull_request_target` + PR head の checkout を避ける** — 信頼されないコードに書き込み権限が付与される
5. **スクリプトインジェクション防止** — ユーザー制御値を `run:` で直接展開しない
   ```yaml
   # NG: run: echo "${{ github.event.issue.title }}"
   # OK:
   env:
     TITLE: ${{ github.event.issue.title }}
   run: echo "$TITLE"
   ```
6. **Environment secrets** で本番クレデンシャルを管理（手動承認必須）
7. **Dependabot** でアクションバージョンの自動更新

</details>

<details>
<summary>:zap: パフォーマンスのベストプラクティス</summary>

1. **積極的なキャッシュ** — `actions/cache` または `setup-*` の組み込みキャッシュ
2. **Concurrency groups + `cancel-in-progress: true`** で冗長実行を排除
3. **独立ジョブの並列化**
4. **マトリクス戦略** で設定の組み合わせをファンアウト
5. **`paths` / `paths-ignore` フィルタ** で無関係ワークフローを回避
6. **`dorny/paths-filter`** で変更ファイルベースのジョブ条件実行
7. **ラージランナー** を重い処理（ビルド、ML 等）に活用
8. **ARM ランナー** でコスト削減

</details>

<details>
<summary>:bulb: 設計のベストプラクティス</summary>

1. **モジュラーなジョブ分割** — ビルド・テスト・デプロイを分離
2. **再利用可能ワークフロー** でリポジトリ横断の標準化
3. **Composite アクション** で繰り返しステップを集約
4. **Environments + 保護ルール** で本番デプロイを制御
5. **`$GITHUB_STEP_SUMMARY`** でジョブサマリーを Markdown レンダリング
6. **Configuration variables** (`vars`) で非機密設定を管理
7. **セマンティックバージョニング** で再利用可能ワークフローをバージョン管理

</details>

---

## 4. セキュリティ機能

### 4.1 GitHub Advanced Security (GHAS)

> [!IMPORTANT]
> 2025 年 4 月 1 日より、GHAS は 2 つのスタンドアロン製品に分割された。

```mermaid
graph TB
    GHAS[GitHub Advanced Security] --> SP[GitHub Secret Protection]
    GHAS --> CS[GitHub Code Security]

    SP --> PB[Push Protection<br/>コミット時にシークレットをブロック]
    SP --> SS[Secret Scanning<br/>リポジトリ内のシークレット検出]
    SP --> AI1[AI 検出パターン]

    CS --> CQL[CodeQL<br/>セマンティックコード分析]
    CS --> AF[Copilot Autofix<br/>AI 自動修正提案]
    CS --> SC[Security Campaigns<br/>組織横断の脆弱性修正]
    CS --> DR[Dependency Review Action]
```

| 製品 | 価格 | 主な機能 |
|------|------|---------|
| **Secret Protection** | 個別価格 | Push Protection、Secret Scanning、AI 検出 |
| **Code Security** | $30/月/アクティブコミッター | CodeQL、Copilot Autofix、Security Campaigns |

### 4.2 Dependabot

全パブリック・プライベートリポジトリで **無料** 利用可能。

| 機能 | 説明 |
|------|------|
| **Dependabot Alerts** | 脆弱な依存関係の通知 |
| **Security Updates** | セキュアバージョンへの自動 PR |
| **Version Updates** | 依存関係の最新化 |
| **カスタムトリアージルール** | アラート管理の自動化 |

### 4.3 GitHub Advisory Database

セキュリティ脆弱性のキュレーション済みデータベース。

- CVE と GitHub 独自アドバイザリを収録
- OSV (Open Source Vulnerability) フォーマット
- NVD、PyPA、RustSec 等と統合
- SBOM ツールキットとの連携

### 4.4 セキュリティ機能一覧

| 機能 | 利用可能プラン |
|------|---------------|
| Secret Scanning | 全パブリックリポジトリ (無料) |
| Push Protection | 全パブリックリポジトリ (無料) |
| Dependabot Alerts | 全リポジトリ (無料) |
| Dependabot Security Updates | 全リポジトリ (無料) |
| CodeQL Code Scanning | パブリック (無料) / プライベート (有料) |
| Copilot Autofix | Code Security |
| Security Overview | Organization 以上 |
| Dependency Graph | 全リポジトリ (無料) |
| Repository Security Advisories | 全リポジトリ (無料) |

---

## 5. GitHub Copilot と AI 機能

### 5.1 料金プラン

| プラン | 月額 | プレミアムリクエスト | 主な対象 |
|--------|-----:|--------------------:|---------|
| **Free** | $0 | 50 回 | 個人（入門） |
| **Pro** | $10 | 300 回 | 個人開発者 |
| **Pro+** | $39 | 1,500 回 | ヘビーユーザー |
| **Business** | $19/ユーザー | ユーザー別割当 | チーム |
| **Enterprise** | $39/ユーザー | 1,000 回 | 大規模組織 |

> [!NOTE]
> 2025 年 6 月より従量課金制導入。月間割当超過分は **$0.04/リクエスト**。学生・OSS メンテナは Pro を無料利用可能。

### 5.2 コア機能

```mermaid
graph TD
    CP[GitHub Copilot] --> CC[Code Completions<br/>インラインコード補完]
    CP --> CHAT[Copilot Chat<br/>自然言語Q&A]
    CP --> EDIT[Copilot Edits<br/>マルチファイル編集]
    CP --> NES[Next Edit Suggestions<br/>次の編集予測]
    CP --> CI[Custom Instructions<br/>カスタム指示]
    CP --> AM[Agent Mode<br/>エージェントモード]
    CP --> CA[Coding Agent<br/>自律コーディング]
```

### 5.3 Agent Mode

Copilot をコード補完ツールから**完全なエージェント型開発パートナー**に進化:

- アイデアを独立してコードに変換
- サブタスクの自動特定・マルチファイル横断実行
- **Model Context Protocol (MCP)** によるツール統合
- VS Code、JetBrains、その他サポート IDE で利用可能

### 5.4 Copilot Coding Agent

**自律型・非同期型の AI 開発者:**

- GitHub Issue を Copilot にアサイン → 自律的に実装
- GitHub Actions を使った独立環境で作業
- 変更をプッシュし PR を自動作成
- **全有料 Copilot サブスクリプション** で GA

```mermaid
sequenceDiagram
    participant D as 開発者
    participant I as GitHub Issue
    participant CA as Coding Agent
    participant PR as Pull Request

    D->>I: Issue を Copilot にアサイン
    I->>CA: タスク受領
    CA->>CA: コード分析・実装
    CA->>CA: テスト実行・修正
    CA->>PR: PR 作成
    PR->>D: レビュー依頼
    D->>PR: レビュー・マージ
```

### 5.5 マルチモデル対応

| モデル | プロバイダー |
|--------|-------------|
| GPT-4o | OpenAI |
| Claude 3.5 / 4 シリーズ | Anthropic |
| Gemini 1.5 Pro / 2.0 Flash | Google |
| o3-mini | OpenAI |
| Claude Opus 4 | Anthropic (Pro+) |

> [!TIP]
> Enterprise では **Bring Your Own Key (BYOK)** がパブリックプレビューで利用可能。

### 5.6 Model Context Protocol (MCP)

AI モデルとデータソース・ツールを接続するオープン標準:

| 対応環境 | サポート状況 |
|----------|-------------|
| VS Code | :white_check_mark: |
| JetBrains | :white_check_mark: |
| Xcode | :white_check_mark: |
| GitHub MCP Registry | キュレーション済みサーバー一覧 |
| GitHub MCP Server | Issues/PR/リポジトリデータアクセス |

### 5.7 GitHub Copilot Extensions

サードパーティがCopilot Chat を拡張するプラグイン。2025 年初頭に GA。

---

## 6. GitHub Packages / Container Registry

### 6.1 対応エコシステム

| パッケージマネージャ | レジストリ |
|---------------------|-----------|
| **npm** | `npm.pkg.github.com` |
| **RubyGems** | `rubygems.pkg.github.com` |
| **Apache Maven / Gradle** | `maven.pkg.github.com` |
| **NuGet** | `nuget.pkg.github.com` |
| **Docker / OCI** | `ghcr.io` |

### 6.2 Container Registry (ghcr.io)

| 特徴 | 説明 |
|------|------|
| **独立権限** | リポジトリ権限と独立した粒度の細かいアクセス制御 |
| **メタデータ** | 説明、ライセンス、ソースリポジトリのアノテーション |
| **Foreign Layers** | Windows イメージ等の外部レイヤー対応 |
| **無料** | パブリックパッケージは無料 |

---

## 7. GitHub Codespaces

クラウドホスト型の開発環境（VM ベース: 2 コア〜32 コア）。

```mermaid
graph LR
    REPO[リポジトリ] --> CS[Codespaces]
    CS --> VSCODE[VS Code<br/>ブラウザ/ローカル]
    CS --> JB[JetBrains IDE]
    CS --> CLI[GitHub CLI]

    CS --- DEV[Dev Container 設定<br/>.devcontainer/]
    CS --- PRE[Prebuilds<br/>高速起動]
    CS --- PORT[Port Forwarding]
    CS --- DOT[Dotfiles 対応]
    CS --- GPG[GPG 署名コミット]
```

| 機能 | 説明 |
|------|------|
| **即時起動** | 任意のリポジトリから事前設定済み環境を起動 |
| **Dev Container** | `.devcontainer/devcontainer.json` で環境定義 |
| **Prebuilds** | ビルド済みイメージで起動時間短縮 |
| **Live Share** | リアルタイム共同開発 |
| **Port Forwarding** | Web アプリ開発用ポート転送 |

---

## 8. GitHub Pages

リポジトリから直接ホストする無料の静的サイトサービス。

| 仕様 | 値 |
|------|-----|
| **対応コンテンツ** | HTML, CSS, JavaScript (静的のみ) |
| **ジェネレーター** | Jekyll (組み込み), Hugo, Gatsby, Next.js 等 (Actions 経由) |
| **カスタムドメイン** | :white_check_mark: 対応 |
| **SSL/HTTPS** | :white_check_mark: 無料自動提供 |
| **CDN** | :white_check_mark: グローバル配信 |
| **リポジトリサイズ推奨** | 1 GB |
| **公開サイトサイズ上限** | 1 GB |
| **帯域幅** | 100 GB/月 (ソフトリミット) |
| **ビルド頻度** | 10 回/時 (ソフトリミット) |

> [!CAUTION]
> GitHub Pages は**静的サイト専用**。PHP、Python (Django/Flask)、Ruby on Rails、Node.js バックエンド等のサーバーサイド処理は実行不可。

---

## 9. GitHub Apps / OAuth Apps

### 比較

| 特性 | GitHub Apps :white_check_mark: | OAuth Apps |
|------|-------------------------------|------------|
| **権限** | 細粒度（個別スコープ選択） | 広範なスコープ |
| **アクセス制御** | リポジトリレベル | ユーザーレベル |
| **トークン** | 短期インストールトークン | 長期トークン |
| **イベント** | Webhook 駆動 | OAuth 2.0 フロー |
| **Marketplace** | :white_check_mark: | :white_check_mark: |

> [!TIP]
> 新規開発では **GitHub Apps** が推奨。より安全で細粒度のアクセス制御が可能。

### GitHub Marketplace

- 無料・有料ツールの配布
- 14 日間の無料トライアル対応
- ユニット単価・定額制料金プラン
- Marketplace API 経由の課金統合

---

## 10. GitHub API

### REST API vs GraphQL API

| 特性 | REST API | GraphQL API |
|------|----------|-------------|
| **エンドポイント** | リソースごとに複数 | 単一 (`/graphql`) |
| **データ取得** | 固定レスポンス | 必要なフィールドのみ指定可 |
| **複数リソース** | 複数リクエスト必要 | 1 クエリで取得可能 |
| **レート制限** | 5,000 リクエスト/時 | ポイントベース |
| **特有機能** | — | Discussions (GraphQL のみ) |

### 主な API カテゴリ

<details>
<summary>REST API エンドポイント一覧（クリックで展開）</summary>

| カテゴリ | 主なエンドポイント |
|----------|-------------------|
| **リポジトリ** | repos, branches, commits, contents |
| **Issues** | issues, labels, milestones, assignees |
| **Pull Requests** | pulls, reviews, comments |
| **Actions** | workflows, runs, artifacts, caches |
| **Packages** | packages, versions |
| **Users/Orgs** | users, organizations, teams |
| **Git** | refs, tags, trees, blobs |
| **Search** | code, issues, repos, users |
| **Webhooks** | hooks, deliveries |

</details>

---

## 11. GitHub CLI

公式コマンドラインツール。最新バージョン: **v2.86.0** (2026 年 1 月)。

### 主要コマンド

```bash
# リポジトリ管理
gh repo create / clone / fork / view

# Pull Request
gh pr create / merge / review / checkout / list

# Issues
gh issue create / list / close / edit

# Actions
gh run list / watch / rerun
gh workflow run

# リリース
gh release create / view / verify

# Codespaces
gh cs create / list / ssh

# JSON 出力 (スクリプティング向け)
gh issue list --json title,number,state
```

| 機能 | 説明 |
|------|------|
| **25+ コマンド** | 200+ サブコマンド |
| **JSON 出力** | `--json` フラグでスクリプト/自動化対応 |
| **カスタムエイリアス** | 頻繁なコマンドの短縮形 |
| **拡張機能** | コミュニティ製 gh extensions |
| **Copilot 統合** | エージェント型 Copilot CLI |
| **リリース検証** | `gh release verify` で真正性確認 |

---

## 12. IDE 連携・拡張機能

### VS Code（プライマリ IDE）

| 拡張機能 | 機能 |
|---------|------|
| **GitHub Copilot** | コード補完、Chat、Edits、Agent Mode |
| **GitHub Pull Requests and Issues** | PR/Issue 管理 |
| **GitHub Codespaces** | クラウド開発環境 |
| **GitLens** | 高度な Git 可視化 |
| **GitHub Actions** | ワークフロー管理 |
| **Live Share** | リアルタイムコラボレーション |

### JetBrains IDE

| 拡張機能 | 機能 |
|---------|------|
| **GitHub Copilot** | コード補完、Chat、MCP 対応 |
| **組み込み GitHub 統合** | PR、Issues、Clone |
| **Toolbox Browser Extension** | ブラウザから IDE で開く |

### その他の IDE

| IDE | Copilot 対応 |
|-----|-------------|
| **Xcode** | :white_check_mark: MCP 対応 |
| **Visual Studio** | :white_check_mark: フル統合 |
| **Eclipse** | :white_check_mark: Chat 対応 |
| **Neovim** | :white_check_mark: プラグイン |

---

## 13. サードパーティ連携

### コミュニケーション

```mermaid
graph LR
    GH[GitHub] -->|通知| SLACK[Slack]
    GH -->|通知| TEAMS[Microsoft Teams]
    GH -->|通知| DISCORD[Discord]

    SLACK --- S1[PR レビュー通知]
    SLACK --- S2[CI/CD ステータス]
    SLACK --- S3[Issue 更新]
    SLACK --- S4[デプロイ通知]
```

### プロジェクト管理

| ツール | 連携内容 |
|--------|---------|
| **Jira** | 双方向リンク（ブランチ/コミットの Jira キー、Jira 側に PR/ビルドステータス表示） |
| **Azure DevOps** | パイプライン統合、ボード連携 |
| **Trello** | Marketplace 統合 |
| **Asana** | Marketplace 統合 |
| **Monday.com** | Marketplace 統合 |

### クラウドプロバイダー

| プロバイダー | 連携方法 |
|-------------|---------|
| **AWS** | OIDC 認証、CodePipeline、ECS/EKS デプロイ |
| **Azure** | OIDC 認証、Azure Pipelines、Azure AD SSO |
| **GCP** | Workload Identity Federation、Cloud Build、Cloud Run、GKE |

### CI/CD・DevOps

| ツール | 連携方法 |
|--------|---------|
| **Jenkins** | GitHub Webhook、SCM プラグイン |
| **Docker Hub** | 自動ビルド、Actions 連携 |
| **Terraform** | IaC ワークフロー、`setup-terraform` アクション |
| **ArgoCD** | GitOps デプロイメント |
| **Helm** | `chart-releaser-action` |

### コード品質・監視

| ツール | 連携内容 |
|--------|---------|
| **SonarQube / SonarCloud** | コード品質分析 |
| **Codecov / Coveralls** | コードカバレッジレポート |
| **Snyk** | セキュリティスキャン |
| **Datadog** | モニタリング・インシデント管理 |
| **New Relic** | APM 統合 |
| **PagerDuty** | アラート・インシデント対応 |

---

## 14. GitHub Enterprise

### Cloud vs Server 比較

| 特性 | Enterprise Cloud | Enterprise Server |
|------|-----------------|-------------------|
| **ホスティング** | GitHub サーバー | セルフホスト（オンプレ/プライベートクラウド） |
| **データレジデンシー** | EU, AU, US 選択可 | 完全制御 |
| **認証** | SAML SSO, SCIM | LDAP, SAML, CAS |
| **管理対象ユーザー (EMU)** | :white_check_mark: IdP プロビジョニング | — |
| **監査ログストリーミング** | :white_check_mark: | :white_check_mark: |
| **IP 許可リスト** | :white_check_mark: | ネットワークレベルで制御 |
| **GitHub Connect** | Cloud ↔ Server 連携 | Cloud ↔ Server 連携 |
| **HA / クラスタリング** | マネージド | :white_check_mark: 自己管理 |

### Enterprise Copilot 機能

- 組織横断のポリシー管理
- チーム/リポジトリ別の使用量制限
- **Bring Your Own Key (BYOK)** — パブリックプレビュー
- 内部リポジトリからのナレッジベース構築
- IP 補償保護

---

## 15. Education / Open Source プログラム

### GitHub Education

| プログラム | 内容 |
|-----------|------|
| **Student Developer Pack** | 数十の有料ツールを無料提供（Copilot Pro、Codespaces 含む） |
| **Campus Program** | 教育機関と業界ツールの接続 |
| **Classroom** | 課題配布・自動採点 |
| **Global Campus** | 学生・教師・キャンパスエキスパートのコミュニティハブ |

### Open Source プログラム

| プログラム | 内容 |
|-----------|------|
| **Secure Open Source Fund** | プロジェクトあたり $10,000、3 週間教育プログラム、Security Lab アクセス |
| **Archive Program** | オープンソースコードの長期保存（Arctic Code Vault） |
| **Accelerator** | OSS メンテナ向けコホート型プログラム |

---

## 16. GitHub Sponsors

オープンソースメンテナ・プロジェクトへの資金提供プラットフォーム。

| 特徴 | 説明 |
|------|------|
| **スポンサーシップ形式** | 一回限り / 月額定期 |
| **カスタム金額** | 自由設定可 |
| **スポンサー限定** | 専用リポジトリ・アップデート |
| **プラットフォーム手数料** | **$0**（決済手数料のみ） |
| **一括スポンサーシップ** | 組織向け |
| **funding.yml** | リポジトリに資金調達情報を統合 |

---

## 17. GitHub Mobile

iOS / Android 対応のモバイルアプリ。

- :robot_face: **Copilot Chat** — リポジトリ探索・質問応答
- :inbox_tray: **Issue → Copilot アサイン** — モバイルから即座に PR 取得
- :mag: **グローバルコード検索**
- :memo: **Markdown プレビュー**
- :bell: **プッシュ通知** (カスタムフィルタ対応)
- :busts_in_silhouette: **組織管理**
- :crescent_moon: **ダークモード** / :lock: **生体認証**

---

## 18. 新機能・先端機能

### 18.1 GitHub Spark

自然言語でフルスタック Web アプリを構築する AI ネイティブツール。

| 特徴 | 説明 |
|------|------|
| **AI エンジン** | Claude Sonnet 4 (Anthropic) |
| **利用対象** | Copilot Pro+ サブスクライバー (パブリックプレビュー) |
| **組み込み機能** | データストレージ、認証、ワンクリックリポジトリ作成、シームレスデプロイ |
| **最新アップデート** | Enterprise 課金・UI 改善 |

### 18.2 GitHub Models

GitHub 上の AI モデルマーケットプレイス。

- OpenAI、Meta、Microsoft、Mistral、Cohere 等のモデルにアクセス
- 無料で実験可能
- Playground でインタラクティブにテスト
- API 経由でアプリケーションに統合

### 18.3 Copilot Spaces

コンテキスト整理のための共同作業ナレッジスペース。

- パブリックスペースの共有
- github.com コードビューアーから直接ファイル追加
- Copilot インタラクションのためのコンテキストキュレーション

### 18.4 Agentic Workflows（テクニカルプレビュー 2026年2月）

```mermaid
graph TD
    DEV[開発者] --> ASSIGN[エージェント割り当て]
    ASSIGN --> TRACK[進捗追跡]
    TRACK --> REVIEW[レビュー]

    ASSIGN --> GH[GitHub.com]
    ASSIGN --> MOB[Mobile]
    ASSIGN --> CLI[CLI]
    ASSIGN --> VSCODE[VS Code]
```

- 統一ビューからエージェントの割り当て・指示・追跡・レビュー
- GitHub.com、Mobile、CLI、VS Code 横断で利用可能
- 複雑なマルチステップタスクの実行

---

## 全体まとめ

### 機能カテゴリ一覧

| # | カテゴリ | 主要機能 | 料金 |
|---|---------|---------|------|
| 1 | **Repositories** | ブランチ、保護ルール、CODEOWNERS、テンプレート | 無料〜 |
| 2 | **Issues** | サブイシュー、ラベル、マイルストーン、フォーム | 無料 |
| 3 | **Pull Requests** | レビュー、Auto-merge、Merge Queue、Draft | 無料 |
| 4 | **Discussions** | フォーラム、Q&A、ポール | 無料 |
| 5 | **Projects** | テーブル/ボード/ロードマップビュー | 無料〜 |
| 6 | **Wiki** | Markdown ドキュメント、Git バックアップ | 無料/有料 |
| 7 | **Actions** | CI/CD、マトリクス、Environments、OIDC | 無料枠あり |
| 8 | **Secret Protection** | Push Protection、Secret Scanning | パブリック無料 |
| 9 | **Code Security** | CodeQL、Copilot Autofix | $30/月 |
| 10 | **Dependabot** | アラート、Security Updates、Version Updates | 無料 |
| 11 | **Copilot** | Code Completions、Chat、Agent Mode、Coding Agent | $0〜$39/月 |
| 12 | **Packages** | npm、Maven、NuGet、Docker | 無料枠あり |
| 13 | **Container Registry** | ghcr.io、OCI イメージ | 無料枠あり |
| 14 | **Codespaces** | クラウド開発環境、Dev Container | 無料枠あり |
| 15 | **Pages** | 静的サイトホスティング、SSL、CDN | 無料 |
| 16 | **GitHub Apps** | 細粒度権限、Webhook、Marketplace | 無料 |
| 17 | **REST API** | 5,000 req/時、全機能カバー | 無料 |
| 18 | **GraphQL API** | 単一エンドポイント、精密クエリ | 無料 |
| 19 | **CLI (gh)** | 200+ サブコマンド、JSON 出力、拡張 | 無料 |
| 20 | **Enterprise Cloud** | EMU、データレジデンシー、SAML SSO | 有料 |
| 21 | **Enterprise Server** | セルフホスト、LDAP、HA | 有料 |
| 22 | **Education** | Student Pack、Classroom、Campus Program | 無料 |
| 23 | **Sponsors** | メンテナ支援、手数料 $0 | — |
| 24 | **Mobile** | iOS/Android、Copilot Chat、通知 | 無料 |
| 25 | **Spark** | 自然言語→フルスタックアプリ | Pro+ |
| 26 | **Models** | AI モデルマーケットプレイス | 無料枠あり |
| 27 | **MCP** | AI ツール統合プロトコル | 無料 |

### 2025-2026 年の主要トレンド

```mermaid
pie title GitHub プラットフォームの進化テーマ
    "AI ネイティブ開発" : 35
    "セキュリティ強化" : 25
    "エージェント型ワークフロー" : 20
    "Enterprise 拡充" : 10
    "開発者体験向上" : 10
```

1. **AI ネイティブ開発**: Copilot が 5 つの料金プラン、Agent Mode、自律 Coding Agent、マルチモデル対応、MCP 統合でプラットフォームの中心に
2. **セキュリティの分離・強化**: GHAS が Secret Protection と Code Security に分割、個別購入可能に
3. **エージェント型ワークフロー**: AI アシストから AI 自律開発への移行（Issue アサインで PR 自動作成）
4. **プラットフォーム規模**: 1.8 億+開発者、6.3 億+リポジトリ、年間 115 億 Actions 分
5. **Enterprise 対応強化**: データレジデンシー、BYOK、粒度の細かい使用量制御

---

**参考:**
- [GitHub Docs](https://docs.github.com)
- [GitHub Features](https://github.com/features)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [GitHub Copilot](https://github.com/features/copilot)
- [GitHub Security Features](https://docs.github.com/en/code-security/getting-started/github-security-features)
- [GitHub CLI](https://cli.github.com/)
- [GitHub Packages](https://docs.github.com/en/packages)
- [GitHub Codespaces](https://docs.github.com/en/codespaces)
- [GitHub Pages](https://pages.github.com/)
- [GitHub Enterprise](https://github.com/enterprise)
- [GitHub Education](https://education.github.com/)
- [GitHub Sponsors](https://github.com/sponsors)
- [GitHub Mobile](https://github.com/mobile)
- [GitHub Spark](https://github.com/features/spark)
- [GitHub Models](https://github.com/marketplace?type=models)
