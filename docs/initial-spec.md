# Clux — 技術要件

> 北欧神話の門番ヘイムダル。九つの世界を見渡す目を持ち、ビフロストを守る。
> 複数リポのClaude Codeセッションを見渡し、ワンキーで橋を渡す。

- **プロジェクト名**: Clux
- **コマンド名**: `clux`（シェルエイリアス `clx` の設定例をREADMEに記載）
- **リポジトリ**: `github.com/tanaka0325/clux`

## 背景・課題

複数リポジトリ（2〜3個）で同時にClaude Codeを動かしており、各セッションの状態把握と切り替えが煩雑になっている。既存ツール（Claude Squad, claude-tmux, ittybitty等）を調査した結果、「複数リポ横断 + 軽量な一覧管理」の要件にぴったりフィットするものがなく、自作する。

## 解決したいこと

tmux上で動作するClaude Codeセッション専用のビューア・スイッチャー。

- 異なるディレクトリで動いているClaude Codeセッションを一覧で把握したい
- 各セッションのステータス（Working / Idle / 入力待ち）を一目で確認したい
- セッション間を素早く切り替えたい

## 技術スタック

| レイヤー | 技術 | 理由 |
|---------|------|------|
| ターミナルエミュレータ | Ghostty | 使用中。DEC 2026 synchronized output対応で描画最速 |
| マルチプレクサ | tmux | セッション管理の基盤。CLIが安定しておりプログラマティックに制御しやすい。エコシステムが厚い |
| TUIフレームワーク | Bubble Tea (Go) | Elmアーキテクチャで状態管理がクリーン。Go普段使いとの親和性 |
| UIコンポーネント | Bubbles | リスト、テキスト入力、フィルタリング等の既製コンポーネント |
| スタイリング | Lip Gloss | ステータスの色分け、ボーダー、パディング等 |

## 外部依存

- tmux（唯一の外部バイナリ依存）
- Go（ビルド時のみ）

## UIコンセプト: コマンドパレット中心設計

VSCodeの `Cmd+Shift+P` / Neovimの Telescope と同じ思想。
全アクションにキーボードショートカットを割り当てつつ、コマンドパレットからも全操作にアクセスできる。覚えてたらショートカット一発、覚えてなくてもパレットを開けば迷わない。

### UIモード

| モード | 説明 | 切り替え |
|--------|------|---------|
| セッションリスト | デフォルト。セッション一覧を表示 | 起動時 / Esc |
| コマンドパレット | 全アクションをフィルタ付きリストで表示 | `Ctrl+P` or `:` |
| フィルタ（P1） | セッション一覧をファジー絞り込み | `/` |

### 操作体系

すべてのアクションはショートカットキーとコマンドパレットの両方からアクセス可能。
画面下部にショートカットのヒントを常時表示（Zellijスタイル）。

**P0（MVP）:**

| アクション | ショートカット | コマンドパレット入力例 |
|-----------|--------------|---------------------|
| セッションにアタッチ | `Enter` | — (リストから直接選択) |
| カーソル移動 | `j` / `k` or `↑` / `↓` | — |
| コマンドパレット表示 | `Ctrl+P` or `:` | — |
| リフレッシュ | `R` | `refresh` |
| ヘルプ表示 | `?` | `help` |
| 閉じる | `q` or `Esc` | `quit` |

**P1（次フェーズ）:**

| アクション | ショートカット | コマンドパレット入力例 |
|-----------|--------------|---------------------|
| 新規セッション作成 | `n` | `new`, `create` |
| セッションkill | `K` | `kill`, `delete` |
| セッション名変更 | `r` | `rename` |
| フィルタ | `/` | `filter`, `search` |
| ライブプレビュー切替 | `p` | `preview` |

### コマンドパレットの挙動

1. `Ctrl+P` or `:` でパレットが開く
2. テキスト入力でファジーフィルタリング（例: `ki` → "kill session" がマッチ）
3. 各コマンドの横にショートカットキーも表示（学習を促進）
4. Enter で実行、Esc でキャンセルしてセッションリストに戻る

※ 以下はP1実装後のイメージ。P0では Refresh / Help / Quit のみ表示。

```
┌─────────────────────────────────────┐
│ > ki                                │
│                                     │
│   Kill session              K       │
│   ─────────────────────────────     │
│   New session               n       │
│   Rename session            r       │
│   Preview toggle            p       │
│   ...                               │
└─────────────────────────────────────┘
```

### 画面レイアウト

```
┌─────────────────────────────────────┐
│ Clux — Sessions (3)                 │  ← Claude Codeセッション数
├─────────────────────────────────────┤
│ ● payment-api    ~/work/payment     │  ← ● Working（選択中）
│ ◐ listing-svc    ~/work/listing     │  ← ◐ Waiting
│ ○ infra          ~/work/infra       │  ← ○ Idle
│                                     │
│                                     │
├─────────────────────────────────────┤
│ (プレビュー領域 - P1で実装)           │
│                                     │
├─────────────────────────────────────┤
│ Enter:attach  R:refresh  ?:help     │
│                    Ctrl+P:commands  │
└─────────────────────────────────────┘
```

## tmux構成モデル

cluxは専用のtmuxセッション（以下「cluxセッション」）を1つ持ち、各Claude Codeインスタンスをそのセッション内の**window**として管理する。

```
tmux server
└── session "clux"               ← clux専用セッション
    ├── window 0 "payment-api":  Claude Code   ← 各CCは1 window
    ├── window 1 "listing-svc":  Claude Code
    ├── window 2 "infra":        Claude Code
    └── (popup: clux TUI)        ← cluxはpopupとして起動
```

- **1 Claude Code = 1 window**: セッション内のwindow単位でCCを管理する
- **killの安全性**: `kill-window` はwindowだけ消す。cluxセッション自体は生き残るため、clux TUIが巻き添えで死なない
- **切り替え**: `select-window` でwindow間を移動
- **cluxセッション名**: デフォルトは `clux`（将来的に設定可能にしてもよい）
- **起動時の自動作成**: cluxセッションが存在しない場合、clux起動時に自動作成する

## コア機能

### P0（MVP）

1. **セッション一覧表示**
   - cluxセッション内の全windowをスキャンし、Claude Codeが動いているwindowを検出・一覧表示（各windowの最初のpaneが対象）
   - window名（tmux window名をそのまま使用）、作業ディレクトリ、ステータスアイコンを表示
   - 作業ディレクトリはホームディレクトリを `~` で省略して表示。長いパスはターミナル幅に応じて末尾を切り詰め
   - ディレクトリの制約なし（各windowが異なるリポでOK）

2. **ステータス検出**
   - ● Working: Claude Codeが処理中
   - ○ Idle: 入力待機中
   - ◐ Waiting: 許可プロンプト（y/n）待ち
   - ? Unknown: 判定不能

3. **セッション切り替え**
   - 一覧から選択してEnterでアタッチ（`select-window` 実行後、cluxプロセスを終了）
   - j/k or 矢印キーでナビゲーション

4. **コマンドパレット**
   - `Ctrl+P` or `:` で起動
   - 登録済みの全アクションにファジーフィルタでアクセス（P0では Refresh / Help / Quit の3コマンド）
   - 各コマンド横にショートカットキーを表示（学習促進）

5. **ショートカットヒント表示**
   - 画面下部に主要ショートカットを常時表示
   - Zellijのステータスバーと同じ思想

6. **起動方法**
   - tmux内からの起動が必須（起動直後に `$TMUX` 環境変数をチェックし、未設定なら案内を出して終了）
   - tmuxポップアップでの起動を推奨
   - tmuxポップアップでの使用例: `bind-key C-c display-popup -E -w80% -h80% "clux"`

7. **自動リフレッシュ**
   - ポーリングによる自動リフレッシュ（3秒間隔）
   - 手動リフレッシュ `R` も併用可能

8. **セッション0個の場合の対応**
   - Claude Codeが動いているwindowが0個の場合、空の一覧にヘルプメッセージを表示
   - 例:「Claude Codeセッションが見つかりません。`n` で新規作成してください」
   - 自動リフレッシュにより、windowが追加されたら自動で一覧に反映される

### P1（次フェーズ）

9. **セッション作成**
   - コマンドパレット or `n` で新規セッション作成
   - ディレクトリ入力 → cluxセッション内に新規windowを作成し、Claude Codeを自動起動
   - windowが作成された後は自動的にそのwindowに切り替える（`select-window` → clux終了）

10. **セッション管理**
    - `K` or パレットからkill（確認ダイアログ付き）— `kill-window` で対象windowのみ削除
    - `r` or パレットからrename — `rename-window` でwindow名を変更

11. **ライブプレビュー**
    - `p` or パレットでトグル
    - 選択中セッションの直近の出力をプレビュー表示
    - `tmux capture-pane` 経由でANSIカラー付きで取得

12. **フィルタリング**
    - `/` でセッション名やパスでファジーフィルタ

### P2（将来）

13. **git情報表示**
    - 各セッションの現在のブランチ名を表示

14. **セッション永続化**
    - ツールの設定やセッションメタデータの保存

15. **カスタムコマンド登録**
    - ユーザー定義コマンドをパレットに追加可能

16. **外部セッション登録**
    - `clux add <session>[:<window>]` コマンドで、cluxセッション外で動いているClaude Codeを手動登録
    - 登録情報は設定ファイルに保存
    - 一覧に表示し、切り替え・ステータス確認が可能

## アーキテクチャ

```
┌──────────────────────────────────────────┐
│  Ghostty                                  │
│  ┌──────────────────────────────────────┐│
│  │  tmux session "clux"                 ││
│  │                                      ││
│  │  ┌────────┐ ┌────────┐ ┌────────┐   ││
│  │  │window 0│ │window 1│ │window 2│   ││  ← 各windowにClaude Code
│  │  │repo-a  │ │repo-b  │ │repo-c  │   ││
│  │  │claude  │ │claude  │ │claude  │   ││
│  │  └────────┘ └────────┘ └────────┘   ││
│  │                                      ││
│  │  ┌────────────────────────────────┐  ││
│  │  │  Clux (TUI) — popup           │  ││
│  │  │  Session List + Status         │  ││
│  │  │  Command Palette (Ctrl+P)      │  ││
│  │  │  Shortcut Hints                │  ││
│  │  └────────────────────────────────┘  ││
│  └──────────────────────────────────────┘│
└──────────────────────────────────────────┘
```

## tmuxインターフェース

cluxセッション名は `clux` をデフォルトとする。

ツールが使用するtmuxコマンド:

| 用途 | コマンド |
|------|---------|
| cluxセッション存在確認 | `tmux has-session -t clux` |
| cluxセッション作成 | `tmux new-session -d -s clux` |
| window一覧取得 | `tmux list-windows -t clux -F "#{window_index} #{window_name}"` |
| 作業ディレクトリ取得 | `tmux display-message -t clux:<window>.0 -p "#{pane_current_path}"` |
| Claude Code検出・ステータス判定 | `tmux capture-pane -t clux:<window>.0 -p` |
| window作成（CC起動） | `tmux new-window -t clux -n <name> -c <dir>` + `tmux send-keys` |
| window kill | `tmux kill-window -t clux:<window>` |
| window切り替え | `tmux select-window -t clux:<window>` |
| window名変更 | `tmux rename-window -t clux:<window> <new-name>` |

補足:

- **作業ディレクトリ**: `pane_current_path` を使用する（`session_path` は `cd` 後に更新されないため）
- **検出対象pane**: 各windowの最初のpane（`.0`）を対象とする。paneが分割されている環境では検出できない場合があるが、ベストエフォートとして許容する
- **Claude Code検出とステータス判定は二段階**: まず `capture-pane` の内容からClaude Code特有のUIパターンで「Claude Codeが動いているか」を判定し、動いていないwindowは一覧に表示しない。次にClaude Codeが検出されたwindowに対してステータス（Waiting / Working / Idle）を判定する。ステータスが判定できない場合は Unknown として一覧に表示する（除外はしない）
- **`pane_current_command` 不使用**: Claude Codeが `node` として表示され他のnodeプロセスと区別できないため使用しない
- **切り替え**: `select-window` 実行後、cluxプロセスを終了する

## ステータス検出ロジック

`tmux capture-pane` の出力を解析してClaude Codeの状態を判定:

- **Waiting**: `[y/n]` や許可プロンプトのパターンを検出
- **Working**: 直近の出力に進行中を示すパターン（Edit, Bash, thinking等）
- **Idle**: プロンプト（`>` or `❯`）が最終行に表示
- **Unknown**: 上記いずれのパターンにもマッチしない場合

判定は上から順に評価し、最初にマッチしたステータスを採用する（Waiting > Working > Idle > Unknown）。

判定パターンはコード内にハードコードする（設定ファイルへの外出しはしない）。
判定はベストエフォートであり、Unknown になっても一覧表示・セッション切り替え等の基本操作に支障はない。

## 開発フェーズ

### Phase 1: Bubble Tea MVP（1〜2日）
- cluxセッション内のwindow一覧 + ステータス + 切り替え
- コマンドパレット + ショートカットヒント
- `go install github.com/tanaka0325/clux@latest` でインストール可能に
- シェルエイリアス `alias clx=clux` の設定例をREADMEに記載

### Phase 2: 機能拡充（随時）
- ライブプレビュー、フィルタリング、セッション作成/管理
- git情報表示
- 外部セッション手動登録

## 設計方針

- **コマンドパレット中心**: 全操作をパレットから実行可能。ショートカットは覚えた人へのボーナス
- **スコープを絞る**: worktree管理、タスク管理、自律実行は対象外
- **tmux依存を受け入れる**: CLIの安定性とエコシステムの厚さを活かす
- **段階的に育てる**: TUI → 必要に応じて機能追加
- **発見しやすさ**: ショートカットヒントの常時表示 + パレットでの一覧で、ドキュメントを読まなくても使える
