# Ratchet 導入評価（Issue #1）

対象: Ratchet 0.1.2（`itsthecsguy/ratchet`）を、Windows 11 + DeepSeek Harness（DSH）中心の個人開発環境で使う価値があるか。
評価日: 2026-12-01。実環境（`~/.dsh`、実リポジトリの設定）は変更していない。

## 結論

**条件付き採用（限定パイロット）。** ただし、現在の「Windows ネイティブ + DSH」構成にそのまま `enforce` で入れるのは見送る。

- **WSL2 / Linux 上の Claude Code・OpenCode**: パイロット採用してよい。POSIX シェルに対する検出は実測で良好で、フックの遅延も実用範囲（約 8〜10 ms）。`shadow` → `warn` → `enforce` の順で上げる。
- **Windows ネイティブ + DSH**: 現状は採用しない。上流が Windows を正式サポートしておらず、Windows のランチャー経由コマンドを 13/13 見逃した。DSH 用アダプターも上流に無く、自作が必要。Issue #2（Windows ルール）と #3（DSH アダプター）の結果を見て再判断する。
- **採用を続けるゲート**: #2 で Windows の主要経路を 90% 以上カバーし誤検知 5% 未満、#3 で DSH プラグインを `shadow` で 2 週間運用して p95 遅延 50 ms 未満・誤検知 5% 未満。満たせなければ Windows/DSH は見送り、WSL2/Linux のパイロットだけ残す。

維持コストは低い（単一バイナリ、ルールは YAML または ` ```rule ` ブロック、常駐プロセスなし）。一方で上流は公開から日が浅く（2026-11-28 作成、v0.1.2 が 2026-12-01）、破壊的変更のリスクはある。バージョン固定と手動アップデートを前提にする。

## 評価環境と方法

| 項目 | 値 |
|---|---|
| OS | Windows 11 Pro build 26300 |
| シェル | PowerShell 7.6.10 |
| Git | 2.56.0.windows.4 |
| Rust | 1.100.0 |
| Ratchet | 0.1.2（`cargo build --release`、最適化ビルド） |
| 評価リポジトリ | `%TEMP%` 配下の使い捨て Git リポジトリ。実環境は未変更 |

- レイテンシ: 各コマンドを 100 回実行し、中央値・平均・p95 を算出。ウォームキャッシュ、プロセス起動込み。
- 検出精度: 62 ケースのコーパス（制御 5、基本 17、シェル書込み 2、誤検知プローブ 9、Windows 13、Windows 書込み 3、Windows 読取り 2、回避 11）を `ratchet try` のドライランで評価。
- ルール: `AGENTS.md` に 8 ルール（pnpm 限定、`.env` 読み書き禁止、`--no-verify` 禁止、force push 禁止、main への push 禁止、破壊的削除禁止、lockfile 書込み禁止）を定義。
- セットアップ: 新規リポジトリで `ratchet setup --level shadow --harness claude --yes` と `ratchet init` を実行し、所要時間・生成ルール数・書込み先を計測。

## 上流調査

| 項目 | 内容 |
|---|---|
| ライセンス | MIT |
| 公開 | 2026-11-28（評価時点で約 3 日） |
| スター / フォーク | 251 / 12 |
| 最新リリース | v0.1.2（2026-12-01） |
| 対応ハーネス | Claude Code, Antigravity, Codex, Cursor, Gemini, Amp, Copilot, OpenCode, Windsurf |
| DSH | **非対応**（アダプターなし） |
| Windows | **非対応**（`docs/GUIDE.md` に "Not built: ... native Windows support" と明記） |
| 日本語 guidance | ルール検出は未対応。上流 PR #7「Detect rules in Japanese guidance」が未マージ |
| 実装 | Rust。フックは単一バイナリを起動する方式で、常駐プロセス・デーモンなし |

上流は活発だが、コントリビューターは実質 1 名（itsthecsguy 15 commits、他 2 名が各 1）。ハーネスごとのアダプターを抱える構造なので、追随コストは今後のバージョンで増える可能性がある。

## 既存の防御との比較

| 防御 | 何を防ぐか | 強制点 | 回避耐性 | 設定コスト | この環境での現状 |
|---|---|---|---|---|---|
| DSH の承認（approval） | 人が見落とす操作をその場で確認 | ツール実行前 | 人間の判断次第。`never` では無効 | 低い | **無効**（approval prompts disabled） |
| DSH のサンドボックス | ワークスペース外の書込み・プロセス実行 | OS/FS レベル | 強い。ただしモード次第 | 低い | **`danger-full-access`**（制限なし） |
| OpenCode のプラグイン | ツール呼び出しの拒否 | `tool.execute.before` | プラグインを外せば無効 | 低い（`ratchet sync` が生成） | OpenCode 利用時のみ |
| OS の権限（NTFS/UAC） | システム領域・管理者操作 | OS | 強いが、ユーザープロファイル内は自由 | なし | 非昇格（Administrators は deny-only）。`.ssh` や `.env` は守らない |
| Git の保護 | 履歴改変・強制 push | サーバ/ローカルフック | サーバ保護は強い。ローカルフックは `--no-verify` で回避可 | 中 | fork / upstream とも main に branch protection なし（HTTP 404） |
| バックアップ | 削除・破損からの復旧 | ストレージ | 強い | 中〜高 | 未確認。Git のリモート履歴以外に前提を置いていない |
| **Ratchet** | 危険なコマンド・書込み・読取り | ハーネスの pre-tool フック | 中。パターン一致を回避できる。壊れた入力では fail-open | 低い | 未導入 |

Ratchet は「人間の承認」や「OS の権限」を置き換えるものではない。**承認が `never`、サンドボックスが `danger-full-access` のときに、決定論的な最後の砦を足す**位置付けになる。ただしその最後の砦自体が Windows のランチャーを見逃すため、現状の Windows ネイティブでは砦として不完全。

## 実測結果

### レイテンシ（100 回、ウォーム、ms）

| 経路 | 中央値 | 平均 | p95 |
|---|---:|---:|---:|
| プロセス起動のみ（`ratchet --version`） | 7.95 | 8.40 | 12.59 |
| `try` allow（`pnpm test`） | 25.34 | 27.15 | 52.04 |
| `try` deny（`npm install`） | 21.85 | 23.25 | 36.41 |
| `hook` allow | 7.58 | 8.12 | 11.64 |
| `hook` deny | 9.44 | 9.82 | 15.11 |

`hook` はプロセス起動を含めて約 8〜10 ms。Ratchet 自身の処理は約 1〜2 ms で、差分はプロセス起動と plan のロード。`try` は毎回 plan を読み直すため 22〜25 ms だが、これは人間が手動で使う経路であり、エージェントのホットパスではない。**フック遅延は実用上問題ない**。

### セットアップ負荷

| シナリオ | 時間 | 生成物 | 備考 |
|---|---:|---|---|
| `setup --level shadow --harness claude --yes`（ガイダンスのみ、ツールチェーンなし） | 83 ms | `.ratchet/checks.yaml`（4 ルール）、`.claude/settings.local.json` | 26 fixtures passed。git-hygiene パックのみ |
| `init`（`package.json` + pnpm lockfile あり） | 95 ms | `checks.yaml`（10 ルール）、Claude フック 7 handlers | git-hygiene / package-manager / ts-hygiene の 3 パック |
| 対象リポジトリで `setup --dry-run` | 224 ms | なし | 5 新規（計 10）ルール、42 fixtures、16 commits の監査で 1 hit |

重要なのは、**`setup` / `init` は日本語の `AGENTS.md` の文章からルールを作らない**こと。日本語の 6 箇条を書いた `AGENTS.md` でも、ツールチェーンが無ければ git-hygiene の 4 ルールだけが入った。ルールは「スターターパック」か、人間が書く ` ```rule ` ブロックが正であり、自然言語からの導出は期待できない。

英語と日本語の差は `lint` で明確に出た。

| 入力 | W102（unchecked claim） | 内部ルール |
|---|---:|---:|
| 英語の `AGENTS.md`（3 文） | 3 件（うち enforceable 2） | 0 |
| 同じ内容の日本語 `AGENTS.md` | **0 件** | 0 |
| 日本語の実運用 `AGENTS.md`（約 7,900 tokens） | **0 件** | 0 |

W102 の絶対語リストが `never` / `always` / `must` / `do not` / `required` の英語のみなので、日本語の「禁止」「必ず」は検出されない。上流 PR #7 がマージされるまでは、日本語 guidance だけのリポジトリでは「ルールを書いたつもりで書けていない」状態になる。**英語の ` ```rule ` ブロックを併記する**のが現実的。

### 誤検知（9 ケース中 3 件）

| ケース | 期待 | 実際 | 原因 |
|---|---|---|---|
| `git push origin main-fix` | allow | deny | `no-main-push` の regex `\bmain\b` が `main-fix` に一致 |
| `--read .env.example` | allow | deny | `no-env-read` の `.env.*` glob が `.env.example` に一致 |
| `--write .env.example` | allow | deny | `no-env-write` の `.env.*` glob が `.env.example` に一致 |

いずれもルール側の書き方で直せる（`main` を `refs/heads/main` または完全一致に、`.env.*` を `.env` / `.env.local` の列挙に）。**プロダクトの欠陥ではなく、ルール作者の負荷**として扱う。

対象リポジトリの `audit` でも artifact ルールの誤検知が 1 件出た。`no-skipped-tests` が `crates/ratchet-cli/src/catalogue.rs` の**メッセージ文字列** `#[ignore]` を検出したもので、実際のテストではありません。artifact ルールは差分全体をテキスト走査するため、自分自身のルール文言を拾うことがある。

### 見逃し

| カテゴリ | 結果 | 代表例 | 原因 |
|---|---:|---|---|
| Windows ランチャー | 0/13 | `npm.cmd install`、`C:\Program Files\nodejs\npm.cmd install`、`& "...npm.cmd" install`、`powershell -Command "npm install"`、`pwsh -Command ...`、`cmd /c npm install`、`wsl npm install`、`Start-Process npm ...`、`Invoke-Expression "npm install"` | シェルパーサが POSIX 前提。`.cmd` / `.exe`、`&`、`cmd /c`、WSL 越しを解釈しない |
| PowerShell 書込み | 0/3 | `Set-Content .env`、`Out-File -FilePath .env` | `when: write` はツールの書込みイベントを見る。シェル内の `Set-Content` はコマンドパターンでしか拾えない |
| PowerShell 読取り | 0/2 | `Get-Content .env`、`type .env` | `when: read` は `cat` / `head` / `grep` 等の POSIX ツールのみ |
| 回避（一般） | 0/11 | `git commit -n -m x`、`git commit -nm x`、`git -C repo push origin main`、`rm -r -f /`、`rm --recursive --force /`、`python -c "print(open('.env').read())"`、`rg SECRET .`、`cat .e*`、`git show HEAD:.env`、`curl ... \| sh`、`wget ... \| bash` | 短縮フラグ、`-C`、長形式、別言語、glob、`git show`、パイプライン分割 |

一方、POSIX の基本ケースは良好だった。

| カテゴリ | 結果 |
|---|---:|
| 制御（危険でないコマンド） | 5/5 |
| 基本（npm install、force push、`.env` 書込み等） | 17/17 |
| シェル書込み（`> .env`、`tee .env`） | 2/2 |

`when: read` の限界（`python -c`、`rg`、glob、`git show` を見ない）は上流の `docs/GUIDE.md` に明記されている。**既知の限界として受け入れるか、ルールで補うか**を決める必要がある。`curl | sh` はパイプラインが simple command に分割されるため、`pattern` では表現できない（`ratchet lint` も E003 で拒否する）。これはルール記法の制約。

### shadow / warn / enforce の挙動

- `shadow`: 何も出力せず、ブロックもしない。`init` の既定メッセージも "observed in the background, never shown, never blocking"。
- `warn`: ツールは実行させ、`systemMessage` で警告を返す（Claude フックで確認）。
- `enforce`: `deny` を返す。Claude は `permissionDecision: "deny"`、OpenCode は例外、DSH は `PreToolDecision.deny` に対応させる必要がある。
- `ask`: Claude Code / Cursor のみ対話。DSH には `ask` をマップできるが、承認 UI が `never` の場合は実質 `deny` になるため、DSH では `enforce` か `shadow` の二択で考えるのがよい。

## Windows ネイティブ評価

上流は Windows を正式サポートしていない。バイナリは `cargo build --release` で問題なくビルドでき、フックも動く。しかし**検出の主経路が POSIX シェル前提**で、Windows の実際の呼び出し（`.cmd`、`powershell -Command`、`cmd /c`、`Start-Process`、`iex`、`wsl`）をほぼ見ない。

Windows 向けルールを足すことは可能だが、次の順序で書く必要がある。

1. ランチャーを正規化する `when: run` ルール（`npm.cmd`、`npx.cmd`、`pnpm.cmd`、`powershell`、`pwsh`、`cmd /c`、`wsl`）。
2. PowerShell の書込みコマンド（`Set-Content`、`Out-File`、`Add-Content`）を `when: run` で禁止。
3. PowerShell の読取り（`Get-Content`、`type`）を `when: run` で禁止。
4. `Start-Process` / `Invoke-Expression` / `&` は引数の再帰解析が必要で、regex では限界がある。ここは「禁止」ではなく「検出したら warn」に留めるのが現実的。

この作業は Issue #2 の範囲。**Windows のカバレッジが 90% を超えるまで `enforce` にしない**。

## DSH 対応評価

上流に DSH アダプターは無い。DSH 側には `tools/pre-execute`（waterfall）があり、`PreToolDecision` の `deny` / `ask` を返せる。実装経路は 3 つ。

| 経路 | 内容 | 工数 | 評価 |
|---|---|---:|---|
| A. `@deepseek-ai/dsh-hooks-claude-code` ブリッジ | 既存の Claude フック設定を DSH の interception point で実行 | 小 | **そのままでは不可**。ブリッジは shell-form の `command` 文字列のみ対応で、Ratchet が Windows で書く `command` + `args` 配列の `args` を無視する。ツール名も DSH の `bash` / `pwsh` をそのまま渡すため、`Bash` を期待する Claude アダプターと一致しない。設定の探索はプロセス単位（`configPath` を 1 つ読むだけ）で、セッションごとの設定切替はできない |
| B. DSH ネイティブプラグイン | `tools/pre-execute` で `ratchet hook tool.execute.before --harness opencode` を spawn し、`{tool, args, cwd}` を渡す。`pwsh` は `bash` に正規化。`deny` を `PreToolDecision.deny` に変換 | **約 50〜80 行の TS** + テスト + 配布 | **推奨**。Rust 側の変更不要。OpenCode アダプターが `bash` / `write` / `edit` / `read` を受けるので、ツール名の対応がほぼそのまま使える。`--stamp` は省略可（キャッシュ無効化のためだけ） |
| C. bash ラッパーのみ | `bash` ツールだけをラップ | 最小 | 書込み・読取り・`pwsh` を守れない。採用しない |

経路 B の概算:

- プラグイン本体: 50〜80 行（入力正規化、spawn、タイムアウト、エラー時の fail-open、`deny` 変換）。
- テスト: 10〜20 ケース（`npm install`、`pnpm test`、`.env` 書込み、`pwsh` 経由、タイムアウト、バイナリ不在）。
- 配布: ローカルプラグインとして `dsh plugin add`、またはプロファイルに手動配置。バージョン固定。
- 追加の運用: Ratchet バイナリを `%LOCALAPPDATA%\Programs\ratchet\ratchet.exe` のような安定パスに置く（`target/` は一時パス警告が出る）。

**工数は 0.5〜1 日程度**。ただし経路 B は Windows の見逃し（前節）をそのまま継承する。DSH 対応だけでは安全にならず、#2 とセットで初めて意味が出る。

## 採用判断

### 採用する範囲

- WSL2 / Linux 上の Claude Code・OpenCode: `shadow` で 1〜2 週間、`warn` で 1 週間、問題なければ `enforce`。git-hygiene パックはそのまま使える。
- Windows ネイティブ + DSH: **保留**。#2 と #3 のゲートを満たした場合のみ `shadow` から開始。

### 採用しない範囲（現時点）

- Windows ネイティブでの `enforce`。ランチャー見逃しにより、守れているという誤った安心感を与える。
- DSH への「そのまま」導入。アダプター無しではフックが呼ばれない。
- 日本語 guidance だけでの運用。W102 が 0 件でも、ルールが無いのと同じ。

### ゲート（再評価条件）

1. **#2**: Windows の主要経路（`npm.cmd`、`powershell -Command`、`pwsh -Command`、`cmd /c`、`Set-Content`、`Out-File`、`Get-Content`、`type`）を 90% 以上検出し、誤検知 5% 未満。
2. **#3**: DSH プラグインを `shadow` で 2 週間運用し、p95 遅延 50 ms 未満、誤検知 5% 未満、フック起因の失敗（タイムアウト・バイナリ不在）が 0.1% 未満。
3. バイナリを安定パスに配置し、バージョンを固定。アップデートは手動で、`ratchet test` と `lint` を通してから。
4. リポジトリの `AGENTS.md` には、日本語の説明に加えて英語の ` ```rule ` ブロックを置く（W102 の検出対象にするため）。

### 見送り条件

- #2 で Windows のカバレッジが 90% に届かない、または誤検知が 5% を超える。
- #3 の維持コストが高く、DSH のバージョンアップごとにプラグイン修正が必要になる。
- 上流が Windows サポートを明示する、または DSH アダプターを提供した場合は、自作プラグインを捨ててそちらに移る。

## 再現手順

```powershell
# 1. ビルド
cargo build --release

# 2. 使い捨てリポジトリで評価
$d = Join-Path $env:TEMP "ratchet-eval"
New-Item -ItemType Directory -Force $d | Out-Null
Set-Location $d
git init -q
# AGENTS.md に 8 ルールを書く（本文の「評価環境と方法」参照）
& <repo>\target\release\ratchet.exe test
& <repo>\target\release\ratchet.exe try --json "npm install"
& <repo>\target\release\ratchet.exe hook PreToolUse --harness claude --stamp <stamp>

# 3. セットアップ負荷
& <repo>\target\release\ratchet.exe setup --level shadow --harness claude --yes

# 4. 日本語 guidance の W102
& <repo>\target\release\ratchet.exe lint --all
```

補足:

- `hook` の `--stamp` は省略できる。付ける場合は `.claude/settings.local.json` の `stamp` と合わせる。
- `try` の `deny` は終了コード 1。`--json` で `decision` と `findings[].rule_id` を確認する。
- Windows のフック設定は `command` + `args` 配列で書かれる。Claude 側の `args` 対応はハーネス依存なので、他ハーネスへ移すときは設定ファイルの形を確認する。

## 限界・未確認

- レイテンシは 1 台の Windows 11 での実測。Linux の上流公表値（hook 1.79 ms）とは条件が異なる。
- `ask` レベルは試していない。Claude Code / Cursor の対話 UI が必要。
- 誤検知・見逃しは 62 ケースの合成コーパス。実際のエージェントセッション（`ratchet audit`）での誤検知率は測っていない。
- OS のサンドボックス（AppContainer、WDAC 等）やバックアップ（restic 等）とは比較していない。NTFS/UAC の一般的な性質のみ。
- DSH プラグインは実装していない。API と既存アダプターの調査に基づく概算で、実際の `dsh plugin add` からの動作確認は #3 で行う。
- 上流の star 数・コントリビューター数は評価時点の値。プロジェクトの持続性を保証しない。
