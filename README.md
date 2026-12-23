# Claude Code Statusline

Claude Code の画面下部にリッチなステータス情報を常時表示するカスタムステータスラインです。

## 表示内容

```
📁 ~/git/github.com/org/my-repo                  ← カレントディレクトリ
🐙 org/my-repo │ 🌿 feat/login +3 ~2             ← リポジトリ（owner/name）│ ブランチ │ 差分
🧠 ████████░░░░░░░░░░░░ 40% │ 💪 Opus 5.5 · xhigh ← コンテキスト使用率 │ モデル · effort
💰 5h 12% (🔄 16:00) │ 7d 36% (🔄 4/12 01:00)      ← レートリミット（Pro / Max）
PR #324 ✓                                          ← 関連 PR 番号（クリックで開ける・レビュー状態バッジ付き）
```

Ultra プランには 5 時間制限がないため、4 行目は `💰 7d 8% (🔄 11/15 03:00)` のように 7 日枠だけになります（[プランごとのレートリミット表示](#プランごとのレートリミット表示)）。

### 各行の詳細

| 行 | 内容 | 備考 |
|---|---|---|
| 1 | カレントディレクトリ | `$HOME` は `~` に短縮 |
| 2 | リポジトリ / ブランチ名 / 差分 | リポジトリは Claude Code が渡す `workspace.repo` から `owner/name` で表示（`origin` リモートがない場合や `CCSL_REPO_OWNER=0` のときはディレクトリ名）。`+N` = staged, `~N` = unstaged + untracked。git リポジトリ外では非表示。`CCSL_SHOW_LINES=1` でセッションの追加/削除行数（`📊 +N -N`）も表示 |
| 3 | コンテキスト使用率 + モデル名 + effort | プログレスバー付き。使用率がしきい値（デフォルト 70%）に達すると `⚠ 70%+` を赤字表示（`CCSL_CTX_WARN_PCT` で変更・無効化可）。使用率は既定では Claude Code が渡す値をそのまま表示します。Claude Code v2.1.336 以降は自動 compaction が起きるまでの量（auto-compact window）に対する割合なので、100% に近いほど自動 compaction が近いという意味です。`CCSL_CTX_BASIS=full` でモデルのコンテキストウィンドウ全体（200k / 1M）に対する割合に切り替えられます（[コンテキスト使用率の基準](#コンテキスト使用率の基準)）。使用率がまだ分からないときは `0%` ではなく、compaction 直後なら `↺ compacted`、セッション開始直後などは `--%` と表示します（詳しくは[コンテキスト使用率が分からないとき](#コンテキスト使用率が分からないとき)）。モデル名の後ろに推論の effort（`low` / `medium` / `high` / `xhigh` / `max`）を、fast mode 中は `⚡` を表示（effort に対応しないモデルでは effort は出ません。`CCSL_SHOW_EFFORT=0` で非表示） |
| 4 | レートリミット | Pro / Max / Ultra のサブスクリプション、または Claude apps gateway の利用上限（spend limit）があるときに表示。リセット時刻付き。各枠は個別に表示し、どれかが JSON に無くても残りは表示します（[プランごとのレートリミット表示](#プランごとのレートリミット表示)） |
| 5 | PR / MR 番号 | Claude Code が渡す `pr.number` を優先利用（**通信なし**）。GitLab のマージリクエスト（`pr.kind` が `mr`）は `MR !N` と表示。`pr.url` があれば番号をリンクにし、対応ターミナル（iTerm2 / Kitty / WezTerm など）では Cmd+クリック（macOS）/ Ctrl+クリックで開けます（`CCSL_LINKS=0` で無効化）。`pr.number` が無い場合のみ `gh` CLI で取得し 5 分間キャッシュ（キャッシュは `${TMPDIR:-/tmp}/claude-statusline-<uid>` に本人専用〔mode 700〕で置き、他人が作ったディレクトリやシンボリックリンクは使わない。数字以外の値は表示しない）。レビュー状態を `✓`（approved）/ `✗`（changes_requested）/ `…`（pending）/ `draft` のバッジで表示。PR がなければ非表示 |

> **git の参照ディレクトリ**: 2 行目・5 行目の git / PR 情報は、JSON で渡される `workspace.current_dir`（無ければ `cwd`。どちらも Claude Code が表示しているディレクトリ）を基準に取得します（`git -C "$dir"`）。スクリプト自身のカレントディレクトリには依存しません。

### コンテキスト使用率の基準

3 行目の使用率（バー・数字・`⚠ 70%+` の警告）が何に対する割合かは、`CCSL_CTX_BASIS` で選べます。

| `CCSL_CTX_BASIS` | 何に対する割合か | 例：1M のモデル、auto-compact window 400K、入力 300k |
|---|---|---|
| `native`（既定） | Claude Code が渡す `context_window.used_percentage`。v2.1.336 以降は auto-compact window に対する割合（自動 compaction が無効ならウィンドウ全体） | `75% ⚠ 70%+` |
| `full` | モデルのコンテキストウィンドウ全体。`total_input_tokens × 100 ÷ context_window_size` を四捨五入 | `30%` |

- Claude Code v2.1.336 で `used_percentage` の意味が変わりました（[CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md#21336)、[公式ドキュメント](https://code.claude.com/docs/en/statusline#context-window-fields)）。v2.1.335 以前はウィンドウ全体に対する割合で、`full` はその頃と同じ数字になります
- 1M のモデルは、既定（`auto`）では 400K 付近で自動 compaction されます（[公式ドキュメント](https://code.claude.com/docs/en/model-config#compaction-near-400k-on-a-1m-model)）。このとき `full` のバーは 40% 弱までしか伸びず、70% の警告は compaction より先には出ません。compaction が近いことを知りたい場合は `native` のままにしてください
- auto-compact window は `/autocompact` や `autoCompactWindow` 設定で変えられます。`native` の 70% は、その window の 70% です
- `/autocompact` の値はモデルごとに保存され、新しいモデルには引き継がれません（例：Opus 5.5 → 5.6。[CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md#21354)）。個別の値がないモデルにも同じ window を使うには、`~/.claude/settings.json` の最上位に `autoCompactWindow` を書きます（[公式ドキュメント](https://code.claude.com/docs/en/model-config#set-the-auto-compact-window)）
- 不正な値は `native` として扱います

### プランごとのレートリミット表示

4 行目は、Claude Code が JSON で渡した枠だけを表示します。プランを判定して出し分けるのではなく、JSON にある枠がそのまま出ます。

| 状況 | 表示例 | 理由 |
|---|---|---|
| Pro / Max | `💰 5h 12% (🔄 16:00) │ 7d 36% (🔄 4/12 01:00)` | 5 時間枠と 7 日枠の両方が渡される |
| Ultra | `💰 7d 8% (🔄 11/15 03:00)` | Ultra には 5 時間制限がなく、`five_hour` が渡されない（認証前の新しい Ultra アカウントには一時的に 5 時間制限があり、その間は 5h も表示されます） |
| Pro / Max で放置後 | `💰 7d 36% (🔄 4/12 01:00)` | 5 時間枠が `resets_at` を過ぎると、Claude Code はその枠を JSON から外す。次の応答で再び表示されます |
| Claude apps gateway | `💰 spend 63% $314.12/$500 (🔄 12/1 09:00)` | `rate_limits.spend_limit`。金額は gateway から届いた後に表示し、それまでは `spend 63%` だけ。上限を超えると 100% を超えて表示されます |
| API キー | （非表示） | `rate_limits` が渡されない |

- **Fable の週制限**: Max / Ultra には全モデル共通の週制限とは別に Fable 用の週制限がありますが、Claude Code（v2.1.322 時点）はこれをステータスラインの JSON に含めていません。残量は `/usage` で確認してください。将来 Claude Code が `rate_limits` に枠を追加した場合は、このスクリプトはそれも自動で表示します（Fable 枠なら `Fable 51% (🔄 11/15 03:00)` のように表示）
- `rate_limits` はセッションで最初の API 応答を受け取るまでは渡されないため、起動直後は 4 行目が出ません

### 色分けルール

コンテキスト使用率（[`CCSL_CTX_BASIS`](#コンテキスト使用率の基準) で選んだ基準の値）・レートリミットの値に応じて自動で色が変わります。

- **緑**: 50% 未満
- **黄**: 50% 以上 80% 未満
- **赤**: 80% 以上

## 前提条件

> **対応 OS: macOS / Linux**
> macOS（BSD 系コマンド）と Linux（GNU coreutils）の両方に対応しています。`uname` で OS を判定し、`date` / `stat` / `md5`（Linux では `md5sum`）を自動で切り替えます。

以下のツールは [Homebrew](https://brew.sh/) でインストールできます。

| ツール | 用途 | インストール |
|---|---|---|
| **jq** | JSON のパース（**必須**。無い場合は案内メッセージのみ表示） | `brew install jq` |
| **git** | 2 行目（リポジトリ / ブランチ / 差分）の表示に必要。無くても他の行は動作 | macOS 標準。なければ `brew install git` |
| **gh** | PR 番号取得のフォールバックに使用（任意）。Claude Code が `pr.number` を渡す場合は **gh なしでも PR 行は表示** | `brew install gh` → `gh auth login` |

## セットアップ

新規ユーザーが clone から表示確認までを行う手順です。上から順に実行してください。

### 1. 前提ツールをインストール

すでに入っていればスキップして構いません。

```bash
brew install jq                   # 必須
brew install gh && gh auth login  # 任意（PR 番号を表示したい場合のみ）
```

### 2. リポジトリを clone

```bash
git clone https://github.com/local-min/cc-statusline.git
cd cc-statusline
```

### 3. スクリプトを配置

clone したディレクトリ内で、`statusline.sh` を `~/.claude/` にコピーして実行権限を付与します。

```bash
mkdir -p ~/.claude
cp statusline.sh ~/.claude/statusline.sh
chmod +x ~/.claude/statusline.sh
```

### 4. settings.json に追加

`~/.claude/settings.json` に `statusLine` を設定します。

**ファイルがまだ無い場合**は、以下の内容で新規作成します。

```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/statusline.sh",
    "padding": 1
  }
}
```

**既存の設定がある場合**は、一番外側の `{ ... }` の中に `statusLine` キーだけを追記します（他のキーはそのまま残してください）。

`padding` はステータスラインの上下余白（行数）です。お好みで `0`〜`2` を指定してください。

### 5. 動作確認（任意）

Claude Code を再起動する前に、モック JSON でスクリプト単体の動作を確認できます。

```bash
echo '{"workspace":{"current_dir":"/Users/you/project"},"model":{"display_name":"Opus 5.5"},"effort":{"level":"xhigh"},"context_window":{"total_input_tokens":168000,"context_window_size":1000000,"used_percentage":42},"rate_limits":{"five_hour":{"used_percentage":15,"resets_at":1743850800},"seven_day":{"used_percentage":30,"resets_at":1744412400}}}' | ~/.claude/statusline.sh
```

3 行目に `42% │ 💪 Opus 5.5 · xhigh`、4 行目に `💰 5h 15% (🔄 20:00) │ 7d 30% (🔄 4/12 08:00)` のような表示が出れば成功です（時刻はローカルタイムゾーンに依存）。`~/.claude/statusline.sh` の前に `CCSL_CTX_BASIS=full` を付けて実行すると、3 行目はウィンドウ全体に対する `17%` になります。

### 6. Claude Code を再起動

次回の Claude Code 起動時から自動的にステータスラインが表示されます。

> **Note**: 初回起動時にワークスペース信頼ダイアログが表示される場合があります。承認するとステータスラインが有効になります。

## カスタマイズ

各種の挙動は**環境変数**で変更できます（スクリプト本体を編集する必要はありません）。`settings.json` の `command` にインラインで指定するのが手軽です。

```json
{
  "statusLine": {
    "type": "command",
    "command": "CCSL_BAR_WIDTH=30 CCSL_SHOW_PR=0 ~/.claude/statusline.sh",
    "padding": 1
  }
}
```

| 環境変数 | 用途 | デフォルト |
|---|---|---|
| `CCSL_BAR_WIDTH` | コンテキストバーの幅（文字数）。`1`〜`200` にクランプ。非数値はデフォルトに戻ります | `20` |
| `CCSL_PR_TTL` | PR 番号キャッシュの有効期間（秒）。`gh` フォールバック時のみ有効（`pr.number` 利用時は通信が発生しません） | `300` |
| `CCSL_TIME_FMT_5H` | 5時間枠（と日次の spend limit）のリセット時刻の `strftime` 書式 | `%H:%M` |
| `CCSL_TIME_FMT_7D` | 7日枠など週単位・月単位の枠のリセット時刻の `strftime` 書式 | `%-m/%-d %H:%M` |
| `CCSL_SHOW_DIR` / `_GIT` / `_CONTEXT` / `_RATE` / `_PR` | 各行の表示切替（`1`=表示 / `0`=非表示） | `1` |
| `CCSL_SHOW_LINES` | 2 行目にセッションの追加/削除行数（`📊 +N -N`）を表示 | `0` |
| `CCSL_SHOW_EFFORT` | 3 行目のモデル名の後ろに effort と fast mode（`⚡`）を表示 | `1` |
| `CCSL_REPO_OWNER` | 2 行目のリポジトリを `owner/name` で表示（`0` でディレクトリ名） | `1` |
| `CCSL_LINKS` | 5 行目の PR / MR 番号をクリックできるリンクにする（OSC 8） | `1` |
| `CCSL_CTX_BASIS` | 3 行目のコンテキスト使用率の基準。`native` は Claude Code が渡す `used_percentage`（v2.1.336 以降は auto-compact window 基準）、`full` はコンテキストウィンドウ全体に対する割合。不正な値は `native` として扱います（[コンテキスト使用率の基準](#コンテキスト使用率の基準)） | `native` |
| `CCSL_CTX_WARN_PCT` | コンテキスト警告のしきい値（%）。3 行目の使用率（`CCSL_CTX_BASIS` の基準）がこの値以上になると `⚠ N%+` を赤字表示。`0` で無効化。非数値はデフォルトに戻ります | `70` |
| `CCSL_CTX_WARN_K` | 絶対値によるコンテキスト警告のしきい値（千トークン単位）。`total_input_tokens` が超過すると `⚠ Nk+` を赤字表示。`0` で無効化。`CCSL_CTX_WARN_PCT` と両方が該当するときは使用率の警告を表示します | `0`（無効） |
| `CCSL_NO_COLOR` | ANSI カラーを無効化（標準の `NO_COLOR` も尊重します） | （未設定） |

例: PR 行を消してバーを 30 文字に広げる → `CCSL_SHOW_PR=0 CCSL_BAR_WIDTH=30`

以前の既定（入力トークン 300k 超で警告）に戻す → `CCSL_CTX_WARN_PCT=0 CCSL_CTX_WARN_K=300`

## 仕組み

- Claude Code は `statusline.sh` を実行し、セッション情報を JSON で stdin に渡します。実行されるのはセッション開始時（再開時を含む）と、主に次のタイミングです（[公式ドキュメント](https://code.claude.com/docs/en/statusline)）
  - アシスタントの応答が届いたとき
  - `/compact` や自動 compaction（アイドル時の idle compaction を含む）が終わったとき
  - パーミッションモードや vim モードを切り替えたとき、`statusLine` の `command` を変えたとき
  - レートリミット枠が `resets_at` に達したとき、プロンプトキャッシュが `expires_at` に達したとき
  - `refreshInterval` を設定している場合はその間隔ごと
- スクリプトの stdout がステータスラインとして画面下部に表示されます
- ANSI エスケープコードによるカラー表示に対応しています
- スクリプトはローカルで実行されるため、API トークンは消費しません

### 実装上の工夫

- **jq 呼び出しは 1 回**：全フィールドをまとめて抽出してから組み立てます（毎メッセージ実行されるため）
- **PR 番号は通信レス優先**：JSON の `pr.number` があれば `gh` を呼ばず、ネットワーク待ちが発生しません
- **ANSI インジェクション対策**：`cwd` / モデル名などの値は制御文字を除去してから表示し、色は固定の ESC シーケンスのみを使います。PR リンクにする `pr.url` は、記号の限られた素の `http(s)://` URL のときだけ使います
- **不正な JSON は明示**：パースに失敗した場合は黙って空表示にせず、`(statusline) invalid JSON on stdin` と短く表示します。JSON としては正しくても一部の値の型がおかしい場合（`"rate_limits":"x"` など）は、その項目だけを空として扱い、他の行は表示します
- **クロスプラットフォーム**：`date` / `stat` / `md5` の差異を `uname` で吸収（macOS / Linux 両対応）。`resets_at` は epoch 秒前提ですが、念のため ISO8601 もベストエフォートで解釈します

### コンテキスト使用率が分からないとき

Claude Code は、最初の API 呼び出しの前に `context_window.current_usage` を `null` で渡します。compaction の直後（次の API 呼び出しまで）は、`null` か、すべての項目が `0` の `current_usage` を渡します。このとき実際の使用量はまだ分からないため、`0%` とは表示しません（実際の API 応答では入力トークンが必ず 0 より多いため、本当の `0%` とは区別できます）。

| 表示 | 状態 | 判定 |
|---|---|---|
| `↺ compacted` | compaction 直後。次の応答で実際の使用率に戻ります | `current_usage` が `null` か入力トークンがすべて `0` で、`prompt_cache` がある（＝このセッションで API 応答を受け取り済み） |
| `--%` | セッション開始直後など、使用率が分からない | 上記以外で使用率が得られない |

- しきい値（デフォルト 200K トークン）を超えた会話を約 1 時間放置すると、Claude Code は [idle compaction](https://code.claude.com/docs/en/settings-reference#idlecompaction) で会話を要約します。席を外して戻ったときに `↺ compacted` が出ているのはこのためです。しきい値や ON/OFF は [idle compaction の設定](#idle-compaction-の設定claude-code-側) で変えられます
- 使用率が分からない間は、`CCSL_CTX_WARN_PCT` / `CCSL_CTX_WARN_K` の警告も出しません（compaction 前のトークン数が残っていても誤って警告しないため）
- **既知の制約**：compaction の後にセッションを終了して `claude --resume` で再開すると、最初の応答が届くまで、compaction 前の使用率（と警告）が表示されることがあります。Claude Code 側の不具合です（[anthropics/claude-code#114224](https://github.com/anthropics/claude-code/issues/114224)）。このとき渡される JSON は、本当に使用率が高いときと区別できません。そのため、スクリプトでは推測で隠さずにそのまま表示します。次の応答で正しい値に戻ります
- `native` で `used_percentage` が無い場合（`used_percentage` を渡さない古い Claude Code）は、ウィンドウ全体に対する割合を計算して表示します。その頃の `used_percentage` もウィンドウ全体に対する割合だったためです
- 入力トークン数は `total_input_tokens` を使い、無ければ公式と同じ計算式（`input_tokens + cache_creation_input_tokens + cache_read_input_tokens`。出力トークンは含めない）で `current_usage` から求めます
- `full` で `context_window_size` が無い・`0` 以下・数値でないときは `--%` と表示します（`used_percentage` で代用すると基準が黙って変わってしまうため）

### idle compaction の設定（Claude Code 側）

idle compaction は Claude Code 本体の機能で、このスクリプトの設定ではありません。どの設定でもステータスラインはそのまま動きます。設定は `~/.claude/settings.json` に書きます（[公式ドキュメント](https://code.claude.com/docs/en/settings-reference#idlecompaction)）。

| やりたいこと | 設定 | 備考 |
|---|---|---|
| 発動するコンテキストの大きさを変える | `env` の `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS` | トークン数で指定（デフォルト `200000`）。`100000` 未満は `100000` になります |
| idle compaction だけ止める | `"idleCompaction": false`（または `/config` の **Idle compaction**） | 上限に近づいたときの自動 compaction は残ります |
| 自動 compaction ごと止める | `"autoCompactEnabled": false`（または `/config` の **Auto-compact**） | idle compaction も止まります。手動の `/compact` は使えます |

しきい値は % では指定できないので、使っているモデルのコンテキストウィンドウから計算します。例えば 1M ウィンドウ（Opus 4.7 以降、Sonnet 5 以降、Fable など）で「50% 以上のときだけ」にするなら `500000` です。

```json
{
  "env": {
    "CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS": "500000"
  }
}
```

- 既存の `settings.json` に追記するときは、一番外側の `{ ... }` に `env` キーを足します（すでに `env` があればその中に追加）
- 新しく起動したセッションから確実に反映されます。設定を消した場合も、反映は次の起動からです
- しきい値を上げたり idle compaction を止めたりすると、その分だけ要約されずに残る会話が増えます。1 時間以上放置した後の最初のメッセージでは、プロンプトキャッシュが切れているため、コンテキスト全体をキャッシュなしで処理し直します（応答が遅くなり、レートリミットの消費も増えます）
- 発動するのは、対話セッションで、自動 compaction が有効で、1 時間のプロンプトキャッシュを使っているときです。`idleCompaction` キーは Claude Code v2.1.290 以降、`/config` の行は v2.1.302 以降で使えます

## トラブルシューティング

| 症状 | 対処 |
|---|---|
| `jq: command not found` / 表示が崩れる | `brew install jq` で jq をインストール |
| ステータスラインが表示されない | `chmod +x ~/.claude/statusline.sh` を確認。`settings.json` の `statusLine` 設定を確認 |
| 「statusline skipped」と表示される | ワークスペース信頼ダイアログを承認する |
| レートリミットが表示されない | API キーユーザーには表示されません（Pro / Max / Ultra のサブスクリプションか、spend limit のある Claude apps gateway のみ）。セッションで最初の応答が届くまでも表示されません |
| 5h が出ず 7d だけになる | Ultra プランなら仕様どおりです（5 時間制限がありません）。Pro / Max で放置後にこうなった場合は、5時間枠がリセットされ、Claude Code が JSON からその枠を外したためです。次の応答で再び表示されます |
| Fable の週制限が表示されない | Claude Code（v2.1.322 時点）がステータスラインの JSON に含めていないためです。`/usage` で確認してください |
| Claude Code を v2.1.336 以降に上げたら、コンテキスト使用率が急に上がった / `⚠ 70%+` が早く出る | `used_percentage` が auto-compact window に対する割合に変わったためです（1M のモデルの既定は 400K）。ウィンドウ全体に対する割合で見たい場合は `CCSL_CTX_BASIS=full` を指定してください（[コンテキスト使用率の基準](#コンテキスト使用率の基準)） |
| 新しいモデルに切り替えたら、コンテキスト使用率が急に上がった / `⚠ 70%+` が早く出る | `/autocompact` で保存した window は新しいモデルに引き継がれず、既定（1M のモデルは 400K）に戻るためです。表示だけでなく、自動 compaction も早く起きます。引数なしの `/autocompact` で今の値を確認し、必要なら `/autocompact 900k` のように設定し直してください（[コンテキスト使用率の基準](#コンテキスト使用率の基準)） |
| compaction の後に `--resume` で再開すると、使用率が compaction 前の高い値に戻る / `⚠ 70%+` が出る | Claude Code 側の不具合です（[anthropics/claude-code#114224](https://github.com/anthropics/claude-code/issues/114224)）。最初の応答が届くと正しい値に戻ります（[コンテキスト使用率が分からないとき](#コンテキスト使用率が分からないとき)） |
| しばらく放置すると `↺ compacted` になる | idle compaction で会話が要約された直後の表示です。次の応答で実際の使用率に戻ります（[コンテキスト使用率が分からないとき](#コンテキスト使用率が分からないとき)） |
| PR 番号がリンクにならない / 変な文字が出る | ターミナルが OSC 8 ハイパーリンクに対応していない可能性があります。`CCSL_LINKS=0` で普通の文字表示にできます |
| PR 番号が表示されない | `gh auth login` でログイン済みか確認。対象ブランチに PR がない場合も非表示 |
| リセット時刻がずれて見える | ローカルタイムゾーンで表示されます。`date` の出力（`date '+%H:%M'`）と合っているか確認 |

## ライセンス

[MIT License](LICENSE) の下で公開しています。
