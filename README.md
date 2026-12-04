# LoL Patch Notes Watch

[![Watch patch notes](https://github.com/a-a81/lol-patch-notes-watch/actions/workflows/watch.yml/badge.svg)](https://github.com/a-a81/lol-patch-notes-watch/actions/workflows/watch.yml)
[![Test](https://github.com/a-a81/lol-patch-notes-watch/actions/workflows/test.yml/badge.svg)](https://github.com/a-a81/lol-patch-notes-watch/actions/workflows/test.yml)

League of Legends の日本語パッチノートを定期的に見て、新着・更新があれば Discord に URL を貼る小さなツールです。読むのは公式サイトのパッチノート一覧（埋め込み JSON）に限り、動かし方と仕組みはこの README にまとめています。

例: 新しいパッチノートが出たときや、ホットフィックスで記事が更新されたときに、Discord のチャンネルへリンクが届く。

詳しい仕様は [SPEC.md](SPEC.md) にあります。

## 作ったもの（このリポジトリ）

- **見張り処理** — [日本語パッチノート一覧](https://www.leagueoflegends.com/ja-jp/news/tags/patch-notes/)の最新記事を前回と比べ、変化があれば Discord Webhook へ URL を送る
- **状態の保存** — 前回確認した記事 ID と版（`rev`）を `state` ブランチの JSON に記録（commit 履歴が更新ログになる）

あわせて、HTML ではなく `__NEXT_DATA__` を読む方式、版（`rev`）による更新判定、最新 1 件だけ監視、Discord 送信成功時のみ状態保存、初回は通知しない、ネットなしで動く pytest などがあります。

## 使っている技術

- Python 3（標準ライブラリのみ）
- GitHub Actions（毎時実行。サーバーや自宅 PC は不要）
- Discord Webhook
- `state` ブランチ上の `state.json`
- pytest

## 使い方

1. このリポジトリを fork するか、自分のリポジトリに置く
2. Discord で Webhook を作り、URL をコピーする
3. リポジトリの Secrets に `DISCORD_WEBHOOK_URL` を登録する
4. Actions → Watch patch notes → Run workflow で、`send_latest` にチェックを入れて実行する（届ければ設定完了）
5. もう一度、チェックを外して実行する（初回は通知せずに記録だけする）。以降は毎時自動で動く

失敗した回は Actions が失敗になり、GitHub からメールが届きます。

## 仕組み

```mermaid
flowchart LR
    cron["GitHub Actions<br>毎時 7 分"] --> fetch["一覧ページを取得<br>__NEXT_DATA__ の JSON を読む"]
    state[("state ブランチ<br>state.json")] --> compare
    fetch --> compare{"最新の記事を前回と比べる<br>記事 ID と版（rev）"}
    compare -- 変化なし --> done["何もしない"]
    compare -- 新着・更新 --> post["Discord に URL を貼る"]
    post -- 送れたときだけ --> save["state.json を commit"]
    save --> state
```

1. 一覧ページから最新記事の ID・版（`rev`）・URL を取る
2. 前回の `state.json` と比べて、新着・更新・変化なしを決める
3. 新着・更新なら Discord に URL を貼り、送れたときだけ状態を保存する

| 記事 ID | 版 | 処理 |
|---|---|---|
| 前回と違う | - | 新着として URL を貼る |
| 前回と同じ | 前回と違う | 更新として URL を貼る |
| 前回と同じ | 前回と同じ | 何もしない |

## 手元で動かす

```bash
python -m patchwatch --dry-run                 # 送らずに貼る URL を出す（状態も変えない）

export DISCORD_WEBHOOK_URL="https://discord.com/api/webhooks/..."
python -m patchwatch --send-latest             # 最新の URL を送る（状態は変えない）
python -m patchwatch --state state/state.json  # Actions と同じ処理
```

よく使う指定: `--dry-run` / `--send-latest` / `--state`。  
全部のオプションは [SPEC.md](SPEC.md) を見てください。

```bash
pip install pytest
python -m pytest
```

## 構成

```
patchwatch/
  __main__.py   コマンドの入口
  riot.py       一覧ページの取得と解析
  watcher.py    最新記事を前回と比べて貼るかを決める
  discord.py    Discord の Webhook に送る
  state.py      state.json の読み書き
tests/          pytest（ネットなしで動く）
.github/workflows/
  watch.yml     毎時の見張り
  test.yml      push と Pull Request でテスト
SPEC.md         仕様書
```

## 注意

LoL Patch Notes Watch isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.

一覧ページへのアクセスは 1 時間に 1 回だけで、User-Agent でこのリポジトリを名乗っています。