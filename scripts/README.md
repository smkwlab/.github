# scripts

smkwlab organization 運用補助スクリプト。

## distribute-workflow.sh

共有 caller ワークフローを、指定したリポジトリ群へ配布する**汎用**スクリプト。
特定のワークフロー（レビュー等）やシークレット（`ANTHROPIC_API_KEY` 等）に依存せず、
`scripts/callers/<caller>.yml` のテンプレートを各対象リポジトリの
`.github/workflows/<caller>.yml` として設置し、`smkwlab/.github` 内の同名 reusable を
`@<ref>` で呼び出させます。

**新しい共有ワークフローを配布したくなったら、`scripts/callers/` にテンプレートを
1つ追加するだけ**です（スクリプト本体の変更は不要）。ワークフロー固有の事情（必要な
シークレット・PR 注記・可変値）は caller 側に置きます。

### 用意済みの caller テンプレート

| caller | 配布先ファイル | 役割 | 必要な前提 |
|--------|----------------|------|-----------|
| `ai-code-review` | `.github/workflows/ai-code-review.yml` | PR 自動コードレビュー（ワンショット・inline。Gemini/Claude） | org secret `ANTHROPIC_API_KEY` / `GEMINI_API_KEY` |
| `ai-paper-review` | `.github/workflows/ai-paper-review.yml` | PR 自動論文レビュー（ワンショット・要約。Gemini/Claude） | org secret `ANTHROPIC_API_KEY` / `GEMINI_API_KEY` |
| `claude-qa` | `.github/workflows/claude-qa.yml` | `@claude` 質問応答（回答のみ・修正なし） | org secret `ANTHROPIC_API_KEY` |
| `latex-build` | `.github/workflows/latex-build.yml` | PR で対象文書一式をビルド、タグでリリース作成 | `--var FILES="..."` の明示指定（既定なし） |
| `latex-build-modified` | `.github/workflows/latex-build-modified.yml` | push で変更された .tex だけビルド（週報向け） | なし |
| `create-next-draft` | `.github/workflows/create-next-draft.yml` | draft PR 作成時に次稿ブランチを自動作成し、base の誤りを通知 | draft ブランチ運用（無ければ休眠） |
| `prevent-draft-merge` | `.github/workflows/prevent-draft-merge.yml` | draft PR の誤マージ防止 | draft ブランチ運用（無ければ休眠） |
| `sync-next-draft` | `.github/workflows/sync-next-draft.yml` | 適用済み Suggestion を次稿ブランチへ伝播 | draft ブランチ運用（無ければ休眠） |
| `notify-ml-on-pr` | `.github/workflows/notify-ml-on-pr.yml` | PR 作成を研究室 ML へメール通知 | org secret `SMTP_*` / `LAB_ML_ADDRESS`（6 種） |
| `security` | `.github/workflows/security.yml` | secret scan（trufflehog）+ Elixir 依存脆弱性監査 | `--var RUN_DEPENDENCY_AUDIT=true\|false` の明示指定（既定なし） |

`scripts/distribute-workflow.sh --list-callers` で一覧できます。各 caller の前提は
`scripts/callers/<caller>.pr-note.md`（PR 本文に付く注記）にも書かれています。

### 設計（安全側の既定）

- **明示したリポジトリにのみ作用**します（org 全体への一括適用はしません）
- **既定は dry-run**。実際に変更するには `--apply` が必要
- **冪等**: 既に caller があるリポジトリはスキップ。`--update` を付けると、内容がテンプレートの描画結果と**異なる場合のみ**上書きします（一致していればスキップのままなので、繰り返し実行しても収束します）
- **既定は Pull Request 配布**（`--direct` でデフォルトブランチへ直接コミット）

### 前提

- `gh`（GitHub CLI）が対象リポジトリへの write 権限を持つアカウントで認証済みであること

これがスクリプト自体の唯一の前提です。**ワークフローが動くために必要なシークレット等は
caller ごとに異なり、本スクリプトは関与しません**（上表「必要な前提」を参照）。

### 使い方

```bash
# caller テンプレート / 配布候補を一覧
scripts/distribute-workflow.sh --list-callers
scripts/distribute-workflow.sh --list-candidates

# 1) まず1リポジトリで dry-run（何も変更しない）
scripts/distribute-workflow.sh ai-code-review sotsuron-template

# 2) 問題なければ --apply で実行（重要リポジトリは opus）。まずここで検証する
scripts/distribute-workflow.sh --apply --model claude-opus-4-8 ai-code-review sotsuron-template

# 3) 動作を確認してから横展開
scripts/distribute-workflow.sh --apply ai-code-review \
  wr-template ise-report-template latex-template poster-template
```

### オプション

| オプション | 既定 | 説明 |
|-----------|------|------|
| `--apply` | （dry-run） | 実際に変更する |
| `--ref <ref>` | `v1` | 呼び出す reusable の参照（`__REF__` を置換）。タグ/ブランチ/SHA |
| `--var KEY=VALUE` | — | テンプレ/注記中の `__KEY__` を VALUE に置換（複数指定可）。caller 任意のつまみ。`--var` は `--ref`/`--model`/`--language` より優先（例: `--var REF=x` は `--ref` を上書き） |
| `--model <m>` | — | `--var MODEL=<m>` の別名（Claude caller 用の利便）。値は `claude-sonnet-4-6` のような**完全なモデルコード**を渡す（`model_code` としてそのまま API に渡るため、`opus` のような短縮名は実行時まで誤りが分からない） |
| `--language <lang>` | — | `--var LANGUAGE=<lang>` の別名 |
| `--direct` | （PR） | デフォルトブランチへ直接コミット（branch protection の無いリポジトリ向け） |
| `--branch <name>` | `distribute-<caller>` | PR 用ブランチ名 |
| `--list-callers` | — | caller テンプレートを一覧して終了 |
| `--list-candidates` | — | 非アーカイブの smkwlab リポジトリを表示して終了 |
| `-h`, `--help` | — | ヘルプ |

### 新しい共有ワークフローを配布対象に追加するには

1. `smkwlab/.github` に reusable 本体（`.github/workflows/<name>.yml`、`workflow_call`）を用意する
2. `scripts/callers/<name>.yml` に caller テンプレートを置く
   - 設置先・呼び出し先は `<name>` で決まる（`uses: smkwlab/.github/.github/workflows/<name>.yml@__REF__`）
   - 可変値は `__REF__` や任意の `__KEY__` トークンで埋め込み、配布時に `--ref` / `--var` で与える
     （GitHub の `${{ ... }}` 式はそのまま残る）
3. （任意）`scripts/callers/<name>.pr-note.md` に PR 本文へ付ける注記（必要なシークレット等）を書く
4. 上の「用意済みの caller テンプレート」表に行を足す。**CI が必須として検査します**
   （`lint.yml` の *Check that the callers named in the docs exist*）。表と
   `scripts/callers/` が片方だけ変わった状態、および `*.defaults` /
   `*.pr-note.md` が `.yml` 無しで残った状態で落ちます
5. `scripts/distribute-workflow.sh <name> <repos...>` で配布

### 配布後の確認

caller を追加したら対象リポジトリで動作を確認してください（確認方法は caller による：
レビューなら PR 作成、`@claude` なら mention コメント等）。必要な前提が満たされて
いないリポジトリでは reusable 側が安全にスキップする設計を推奨します。

### 注意

- **まず1リポジトリで検証**してから横展開すること
- 学生リポジトリはテンプレートから生成されるため、テンプレートに caller を入れると
  以降の新規リポジトリへ伝播します。既存の学生リポジトリへ反映するには
  `thesis-student-registry` の `propagate-workflow`（registry-manager）を併用します
- 安定運用のため `--ref` はタグ（`v1`）または SHA を推奨（`main` 直参照は避ける）
- 使用例に書く caller は実在するものにすること。CI が例の caller 位置の引数を
  取り出して実在を確認します（オプションの一覧は本スクリプトの `case` 文から
  導出するので、オプションを足したときに検査側を直す必要はありません）

## audit-repo-protection.sh / apply-repo-protection.sh

開発インフラリポジトリのブランチ保護とマージ設定を、
[`config/dev-infra-protection.json`](../config/dev-infra-protection.json) の desired state
として持ち、実設定と突き合わせる・適用する 2 本組です。方針の背景は
[依存管理基盤（Renovate 一本化）](https://github.com/smkwlab/latex-ecosystem/blob/main/docs/DEPENDENCY-MANAGEMENT.md)
にあります。

対象は 11 リポジトリです。latex 系が `texlive-ja-textlint` / `latex-environment` /
`latex-release-action` / `ai-academic-paper-reviewer` / `student-repo-management` /
`.github` の 6 つ、elixir 系が `tenbin_dns` / `tdig` / `tenbin_ex` / `tenbin_cache` /
`elixir_dnstap` の 5 つ。学生リポジトリは対象外で、`student-repo-management` の
`setup-branch-protection.sh` が別に管理します。

値は系統ごとに違うところがあります（elixir 系は `strict: true`）。理由は desired
state の `invariants` に書いてあります。

```bash
# 乖離があれば非ゼロ終了（読み取りのみ）
scripts/audit-repo-protection.sh
scripts/audit-repo-protection.sh --quiet   # 一致した項目を出さない

# 何を変えるか出すだけ（既定）
scripts/apply-repo-protection.sh
# 実際に適用する
scripts/apply-repo-protection.sh --apply
```

各値をなぜその値にしているかは desired state の `invariants` に書いてあります。設定を
変えるときは JSON を直してから apply し、audit で一致を確認してください。

### 週次監査

`.github/workflows/audit-repo-protection.yml` が毎週月曜 09:00 JST に audit を回し、
乖離があれば本リポジトリに Issue を起票します（既存の報告があればコメントを追記）。
是正は書き込みなので自動化せず、Issue の指示に従って管理者が apply を実行します。

有効化には `APP_ID` / `APP_PRIVATE_KEY` をこのリポジトリの secret に置くか、org
secret にしてこのリポジトリから参照できるようにする必要があります。ワークフロー側の
記述はどちらでも `${{ secrets.APP_ID }}` で変わりません。GitHub App には対象 6
リポジトリへの `administration: read` が要ります（ブランチ保護の参照に必要な権限）。

secret が未設定のときは skip せず失敗します。何も見ていない監査が success を返すと
「確認済み」と誤読されるためです。

### 注意

- **apply は GitHub App のトークンで実行しない**こと。App token だとブランチ保護の
  一部フィールドが黙って落ちる事例が出ています（smkwlab/student-repo-management#577）。
  管理者の PAT で手動実行してください。audit は読み取りのみなので App token でも動きます
- ブランチ保護の PUT は**全項目置換**です。desired state が宣言していない項目は消えます。
  宣言を増やすときは apply スクリプトの送信ペイロードも合わせて広げること。
  実際に踏んだ例として、`required_pull_request_reviews` を宣言せず `null` で送っていた
  時期があり、`--apply` すると「Require a pull request before merging」が外れて
  main へ直接 push できる状態になっていました（現在は `require_pull_request` として
  宣言しています）
- `contexts` には**その PR で必ず check run が生成されるジョブだけ**を並べます。
  workflow レベルの `paths:` / `branches:` フィルタで発火しない workflow を required に
  すると、非該当 PR が永久 pending になります（job レベルの `if:` による skip は
  `conclusion=skipped` の check run が出るので指定して構いません）

## audit-org-settings.sh

Renovate と secret scanning の稼働は、**リポジトリ側のファイルと GitHub 上の設定が
揃って初めて成立します**。前者はバージョン管理下にありますが、後者はそうではありません。
そして欠けても何も言いません。設定ファイルは正しく、preset も解決でき、ただ job が
来ないだけなので、リポジトリ側からは何の異常も見えません。

二度見落としています。Renovate App の対象から 11 リポジトリが漏れて **4 か月**、
それが解消されたことに **26 日**（smkwlab/.github#198）。欠落だけでなく解消も
見落としている点が、この監査が必要な理由です。

```bash
# 乖離があれば非ゼロ終了（読み取りのみ）
scripts/audit-org-settings.sh
scripts/audit-org-settings.sh --quiet   # 一致した項目を出さない
```

### 起点は org の全リポジトリ

エコシステム単位で数えると、**どちらにも属さないものが構造的に見えません**。実際に
secret scanning の棚卸しを latex 側と DNS 側が別々に行い、両方とも自分の枠内しか
数えていませんでした。org 全体では public 31 本のうち有効が 3 本で、差分には
どちらの棚卸しにも出てこなかったリポジトリが並んでいました。

`search/code` は使いません。レート制限や索引の遅れで 0 件を返し、**それが「該当なし」と
区別できない**ためです。`orgs/{org}/repos` を paginate して実体を列挙します。

この監査を動かすトークンは org の全リポジトリを見られる必要があります。既存の 2 監査と
同じ App（`repository_selection=all`）を使うのはそのためで、ここが `selected` だと
**監査自身が探しているものと同じ盲点を持ちます**。

### 対象かどうかの判定

Renovate の対象かどうかは**方針の判定**で、所有者の属性ではありません。以前はリポジトリ名が
`^k[0-9]{2}` に一致するかだけで決めていました（`is_student()`）。しかし方針上の位置づけは
名前に符号化されておらず、相関しているだけです。実測で**学籍番号で始まらない文書リポジトリが
8 件**取り残されていました（smkwlab/.github#245）。理由は二つで、先頭に `k` が付かない世代の
表記があること、人名や学会名で付けた文書リポジトリがあることです。

そこで事実は GitHub に聞きます。`templateRepository`（生成元）は生成時に記録される事実で、
**宣言リストではなく、誰も保守しません**。命名規約と無関係に世代をまたいで一致します。
REST の `orgs/{org}/repos` にはこのフィールドが入らないため、GraphQL（`gh repo list`）を
1 クエリ足しています。**API 呼び出しの増加は 1 回**です。

宣言するのは**テンプレート名だけ**です。リポジトリの許可リストは作りません。org には Renovate が
正しく入るべき非 LaTeX プロジェクトが多数あり、列挙を維持できないためです。宣言リストを別に持つと
そのリストが今度は誰も見ていない設定になる（#198）ので、宣言したテンプレートが実在し、かつ
GitHub 上でテンプレート設定になっていることを**起動時に検証して落ちます**。改名や削除のあと
「どの生成物も対象外にならない」状態に静かに移行するのを防ぎます。

判定は 3 値です。

| 値 | 条件 |
|---|---|
| `no`（対象外） | 名前が学籍番号で始まる / 生成元が文書テンプレート / 生成元が学生リポジトリ |
| `yes`（対象） | 自身がテンプレート（保守対象の基盤） / 生成元が無い / 生成元が文書以外のテンプレート |
| `unknown` | 宣言されていないテンプレート由来 |

**`unknown` を黙って `yes` に寄せないのが要点**です。この監査が掲げている原則（見えないものを
「対象外」と混同しない）は、分類器自身にも適用します。執筆時点で 2 件あり、どちらも
`latex-environment`（devcontainer テンプレート）由来で、文書ともプロジェクトとも決まりません。
人が一度決めて宣言に足せば消えます。

自身がテンプレートかどうかを先に見るのは、`ipsj-template` が `latex-template` から生成された
**テンプレート**だからです。生成元だけで判定すると、保守対象の基盤を対象外にしてしまいます。

生成元の対応表に載っていないリポジトリは分類しません。`unknown`（確認できなかった側）として
数えます。推測して対象側に寄せると、この監査が塞いだはずの穴を分類器が作ることになります。

### 分類

| 分類 | 意味 | 対処 |
|---|---|---|
| `drift` | renovate 設定があるのに Dependency Dashboard が無い / public なのに secret scanning が無効 | App への追加、または設定の有効化 |
| `leak` | Renovate 対象外のリポジトリが renovate 設定を持っている | テンプレート側を直す。生成物にコピーされるため放置すると増え続ける |
| `unknown` | 権限やレスポンスの都合で確認できなかった | **「異常なし」ではない**。0 件として数えない |
| `info` | renovate 設定を持たない稼働中リポジトリ / 対象か判断が付かないリポジトリ | 判断待ち。対象にすべきものが混ざっていないか見る。後者は宣言に足せば消える |

`unknown` を分けているのは、`drift: 0` と「確認できなかった」を同じに扱わないためです。
この監査を作る過程で、出力ゼロを「該当なし」と読み違える失敗を 4 回踏んでいます。

`info` は異常ではありませんが毎回出します。**一覧が目に入り続けること自体が、新しい
リポジトリが増えたときに気付く唯一の手段**だからです。休眠リポジトリまで並べると
170 行になって読まれなくなるので、一覧は直近 90 日に push があるものだけに絞っています
（`ACTIVE_SINCE` で変更可）。

**休眠側は件数だけ出します**（執筆時点で 115 件。一覧は `AUDIT_LIST_DORMANT=true` —— `"true"`
との完全一致で判定するので、`1` や `yes` では出ません）。
稼働中・休眠のどちらも **0 件でも行を出します** —— 出さないと「0 件」と「数えていない」が
同じ見え方になり、この監査が塞いだはずの穴を報告側で作ることになります。
絞ることと見えなくすることは別で、以前は後者になっていました。`atcoder-container` は
最終 push が 4 か月前で、patch のある advisory を 2 件抱えたまま `info` にも出て
いませんでした。**advisory は push ではなく CVE の公開で増えるので、休眠は advisory を
止めません。**

ただし **advisory そのものはこの監査では点検していません**。監査を動かす App に
`vulnerability_alerts` 権限が無く、`/repos/{repo}/dependabot/alerts` が読めないためです。
`repository_selection=all` の App はこの権限を持っておらず、持っているのは Renovate App
（`selection=selected`）だけです。権限を足せば点検を加えられます。

### 報告の担当

この監査だけは org 全体を起点にするので、**報告に latex にも DNS にも属さない
リポジトリが混ざります**。担当を決めずに置くと、どちらも自分の枠外だと判断して
誰も見ない状態になります。secret scanning の棚卸しを両者が別々に行い、両方とも
自分の枠内しか数えていなかったのと同じ失敗の形です。

| 分類 | 担当 |
|---|---|
| `drift` / `leak` / `unknown` | latex 側 |
| `info` | 担当を置かない（報告のみ） |

`drift` と `unknown` は監査基盤そのものの問題で、この監査とスクリプトは latex 側が
持っています。`leak` はテンプレート由来で、テンプレートも latex 側です。どちらも
対象リポジトリがどのエコシステムにあるかで変わりません。

`info` に担当を置かないのは、**判断材料が分類の中に無い**からです。`atcoder-env` に
Renovate を入れるべきかは、どちらのエコシステムの知識でも決まりません。担当を置かない
と決めるのと、決めないまま放置するのは別です。前者なら、必要だと判断した人がその時に
拾えます。

「対象か判断が付かない」側も同じで、そのリポジトリが何なのかを知っているのは作った人です。
ただし**決まったあとに宣言へ足す操作は latex 側**が行います（宣言はこのスクリプトの中にあり、
スクリプトは latex 側が持っています）。

これは latex 側が引き取ると宣言したもので、DNS 側と合意した内容ではありません。
`info` の扱いを含め、異議があれば Issue を立ててください。

### 週次監査

`.github/workflows/audit-org-settings.yml` が毎週月曜 11:00 JST に audit を回し、
乖離があれば本リポジトリに Issue を起票します（既存の報告があればコメントを追記）。
他の 2 監査と同じ月曜なので、報告 Issue が同時に立たないよう時刻をずらしています。
揃えば Issue は自動で閉じます。

---

## audit-texlive-tags.sh

`ghcr.io/smkwlab/texlive-ja-textlint` のタグが各リポジトリで揃っているかを
[`config/texlive-tag-refs.json`](../config/texlive-tag-refs.json) の宣言と突き合わせます。

タグは複数のリポジトリの複数のファイルに散らばっているうえ、**ずれても何も壊れません**。
古いイメージは残り続けるので参照は解決し、ビルドも通ります。そのため上げ忘れに誰も
気付きません。実例として `latex-release-action` の `test.yml` は、配布物と 3 世代違う
環境で CI を回していました。

```bash
# 乖離があれば非ゼロ終了（読み取りのみ）
scripts/audit-texlive-tags.sh
scripts/audit-texlive-tags.sh --quiet   # 一致したリポジトリを出さない
```

期待値は `latex-environment` の `.devcontainer/devcontainer.json` から取ります。各所の
記述が既に「devcontainer と揃えている」と名乗っているため、そこを正とすると宣言が
既存の意図と一致します。

比較するのはカレンダーバージョン形式のタグだけです。西暦 4 桁に小文字を続けた形
（`2026d`、無印の `2026` も可）を版とみなし、ハイフン以降は派生（`2026d-alpine`）として
落としてから比較します。`latest` のように版を固定していないタグはこの形に当たらないので、
比較対象外として数だけ報告します。タグの付け方をこの形から変えるときは、
`scripts/audit-texlive-tags.sh` の `version_of` も直してください。

### 宣言の直しかた

| 状況 | 直す場所 |
|---|---|
| 参照を持つリポジトリが増えた | `repositories` に名前を足す |
| 意図的に古い版を書いている（手順の説明など） | そのリポジトリの `ignore` にパスを足す（repo root からの**完全一致**。`docs/` のようなディレクトリ指定は効かないので、ファイルごとに並べる） |
| イメージ名とタグが離れて書かれていて拾えない | そのリポジトリの `extra_patterns` に PCRE を足す |

`extra_patterns` は `\K` でタグの直前まで読み飛ばし、**タグだけにマッチする**形で書きます
（`ECOSYSTEM.md` のバージョン互換性の表がこの形です）。既定の検出はイメージの完全な参照
（`ghcr.io/smkwlab/texlive-ja-textlint:<tag>`）だけを見るため、表組みのようにイメージ名と
タグが別の列に分かれている箇所は拾えません。

`texlive-ja-textlint` 自身は対象に入れていません。新しいイメージを発行してから
`latex-environment` が追随するまでの間、producer の文書は正しく「先行」した状態になり、
毎回 drift として報告されてしまうためです。producer 側の README 追随は同リポジトリの
`update-readme-issue.yml` が別に見ています。

### 週次監査

`.github/workflows/audit-texlive-tags.yml` が毎週月曜 09:30 JST に audit を回し、
乖離があれば本リポジトリに Issue を起票します（既存の報告があればコメントを追記）。
ブランチ保護の監査と同じ月曜に走るので、報告 Issue が同時に立たないよう 30 分ずらして
います。

必要な権限は対象リポジトリへの `contents: read` です。secret の扱いと、未設定時に
skip せず失敗する理由は
[ブランチ保護の週次監査](#週次監査)と同じです。

**是正は自動化しません。** イメージ更新は textlint のルールが変わって学生の lint 結果に
直接効くため（`latex-template` の見本が新ルールで 11 件の指摘を受ける問題を配布前に
潰した例があります）、上げてよいかは人が判断して PR を出します。
