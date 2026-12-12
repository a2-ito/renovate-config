# renovate-config

a2-ito の全リポジトリで共有する Renovate の設定。

## HashiCorp の更新を止めている（2026-12-09〜）

`default.json` の `packageRules` で、`hashicorp/**` と `**/hashicorp/**`（`github.com/hashicorp/...` の Go モジュールや、レジストリ付きの Docker イメージ）に当たる依存の更新を止めている（`enabled: false`）。
Terraform 本体（`.terraform-version`、`terraform_version`）、HashiCorp 製の provider（`hashicorp/aws` など）、`hashicorp/setup-terraform`、Docker イメージ、Go モジュールが対象。
cloudflare など他社の provider と、ほかの依存の更新はそのまま続く。

2026-12-05（UTC）に HashiCorp の GitHub の bot アカウントが乗っ取られ、リリース署名鍵などが漏れた可能性がある（HCSEC-2026-64）。
署名検証を通る偽のリリースが出るおそれがあるため、HashiCorp が鍵のローテーション完了を公表するまで、新しい版を取り込まない。
`default.json` には公開から日の浅い版を待つ `minimumReleaseAge` がないうえ、stock-forecast-web と uma-forecast-web は CI が通った PR を `manualmerge` ラベルなしで自動マージするため、止めないと Terraform の更新も自動で入ってしまう。

再開するときはこのルールを消し、同時に `hashicorp/*` の取り込みに待機期間を入れるかを決める。
停止前に作られた PR は Renovate が自分で片付ける。HashiCorp の更新だけの PR は次の実行で「- autoclosed」として閉じられ、他の更新と混ざった PR は次の schedule（月曜 0〜8 時）で HashiCorp を抜いて作り直される。作り直されるまでの間に自動マージされないよう、混ざった PR には `manualmerge` を付けるか、Dependency Dashboard から rebase させる。

## ファイル

| ファイル                    | 役割                                                                                       |
| --------------------------- | ------------------------------------------------------------------------------------------ |
| `default.json`              | 基本ルール。各リポジトリの `renovate.json` から `github>a2-ito/renovate-config` で読み込む |
| `org-inherited-config.json` | 現在は効いていない（後述）                                                                 |

## 使い方

各リポジトリの `renovate.json` で読み込む。

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>a2-ito/renovate-config"]
}
```

`renovate.json` の無いリポジトリには基本ルールが効かない。

## 基本ルール

- 毎週月曜 9 時 (JST) より前に PR を作る
- 開いている PR の更新（rebase や新しい版への追従）も同じ時間帯だけにする（`updateNotScheduled: false`）。
  既定ではスケジュール外でも更新し、そのたびに全 PR の CI が一斉に走る。self-hosted runner（Cloud Run）は
  一度にたくさん起動すると一部が起動直後に落ち、runner の付かないジョブが残るため、いつ来るか分からない一斉起動を避ける
- 同時に開いておく PR は 5 つまで（`prConcurrentLimit`）。一度に更新される PR の数の上限にもなる
- minor / patch はすべて 1 つの PR にまとめ、major は個別の PR にする
- Terraform（`*.tf` の provider・module・`required_version`、`.terraform-version`、Terragrunt、TFLint プラグイン）の minor / patch は、plan を確認しやすいように別の 1 つの PR にまとめる
- PR には `dependencies` ラベルを付ける。脆弱性の修正 PR は時間を問わず即座に作り、`security-dependency-update` も付ける
- 上流が未対応のため、`eslint` は 10 未満に留める
- Flutter SDK 同梱の `dev.flutter.flutter-plugin-loader` は Maven に公開されておらず lookup が失敗するため、Renovate の対象から外す
- minor / patch は自動マージする。major は手で見る
- major の PR には `no-automerge` と `manualmerge` を付ける。CI 成功後に自動マージするリポジトリは、このラベルで major を自動マージから外す
- Terraform の更新だけは自動マージしない。plan を目で確かめたいため
- 毎週、ほかの更新と同じ時間帯に lockfile を作り直す PR を作り、自動マージする（`lockFileMaintenance`）。
  Renovate の更新 PR は `package.json` などに書いてある依存（npm の `overrides` を含む）が対象で、
  間接依存は lockfile に古い版が残り続けるため。脆弱性の修正 PR も間接依存には来ないことがある
  （2026-12、stock-forecast-web の cross-spawn は Dependabot のアラートが出ても PR が来なかった）。
  `package.json` などの範囲は変えず、その範囲の中で最新にする
- lockfile を作り直すスケジュールは `lockFileMaintenance.schedule` に別に書いている（Renovate の既定が独自の
  スケジュールを持つため）。リポジトリ側で `schedule` を上書きするときは、こちらも合わせて上書きする
- Terraform の lockfile（`.terraform.lock.hcl`）は作り直さない。provider が制約の範囲内で上がり、
  plan を目で確かめる方針と、HashiCorp の配布物の更新を止めているルールの両方をすり抜けるため
- Dependency Dashboard（更新の一覧を載せた Issue）を各リポジトリに作る

## 自動マージ

`platformAutomerge` を `false` にしている。既定の `true` は GitHub 標準の
auto-merge を使う設定で、「必須ステータスチェックがすべて通ったらマージ」という
動きをする。ところが必須チェックを持つリポジトリは `cloudflare-apps` だけなので、
そのままだと残りは **CI の完了を待たずに即マージされる**。

`false` にすると Renovate 自身がブランチのステータスを確認してからマージする。
CI があれば結果を待ち、無ければそのままマージする。リポジトリごとに必須チェックを
設定して回らずに済む。

## リポジトリごとの上書き

共通ルールには、全リポジトリに当てはまるものだけを置く。特定のリポジトリの事情による制限
（例: cloud-scope の `typescript` を 7 未満に留める）は、そのリポジトリの `renovate.json` に書く。

そのリポジトリだけのルールは、`extends` と同じ `renovate.json` に書く。基本ルールの上に重ねて適用される。

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>a2-ito/renovate-config"],
  "packageRules": [
    {
      "matchUpdateTypes": ["major"],
      "enabled": false
    }
  ]
}
```

## org-inherited-config.json は効いていない

Renovate には、同じオーナーの `renovate-config` にある `org-inherited-config.json` を
全リポジトリに継承させる仕組み（inherited config）がある。これを使えば各リポジトリに
`renovate.json` を置かずに済むはずだった。

実際には読まれていない。Mend のジョブログ（2026-09-23）を見ると、Mend が渡す
グローバル設定に `inheritConfig` が無く、このリポジトリを読みにいった形跡も無い。
Organization ではなく個人アカウントにインストールしているためと考えている。

ファイルは害が無いので残している。Mend 側で有効になったら、`renovate.json` を
置いていないリポジトリにも基本ルールが効くようになる。

## 検証

```bash
npx --package renovate -- renovate-config-validator --strict --no-global default.json
```

`org-inherited-config.json` を同じように検証すると、`onboarding` と `requireConfig` が「global 専用のオプション」としてエラーになる。validator がこのファイルを通常のリポジトリ設定として扱うためで、継承設定の中では両方とも使える。
