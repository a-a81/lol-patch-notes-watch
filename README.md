# LoL Patch Notes Watch

[![Watch patch notes](https://github.com/a-a81/lol-patch-notes-watch/actions/workflows/watch.yml/badge.svg)](https://github.com/a-a81/lol-patch-notes-watch/actions/workflows/watch.yml)
[![Test](https://github.com/a-a81/lol-patch-notes-watch/actions/workflows/test.yml/badge.svg)](https://github.com/a-a81/lol-patch-notes-watch/actions/workflows/test.yml)

League of Legends の[日本語パッチノート](https://www.leagueoflegends.com/ja-jp/news/tags/patch-notes/)を定期的に見て、最新記事の新着・更新があれば Discord に URL を貼るツールです。パッチを見逃したくない人向けで、変わっていなければ何もしません。

例: 新しいパッチノートが出たときや、ホットフィックスで記事が更新されたときに、Discord のチャンネルへリンクが届く。

- GitHub Actions だけで動く（サーバーや自宅 PC は不要）
- 前回の状態は [`state` ブランチ](../../tree/state)の JSON に保存する（commit 履歴が更新の記録になる）
- 実行時は Python の標準ライブラリだけを使う

詳しい仕様は [SPEC.md](SPEC.md) にあります。

---

## 使い方

1. このリポジトリを fork するか、自分のリポジトリに置く
2. Discord で Webhook を作り、URL をコピーする
3. リポジトリの Secrets に `DISCORD_WEBHOOK_URL` を登録する
4. Actions → Watch patch notes → Run workflow で、`send_latest` にチェックを入れて実行する（届ければ設定完了）
5. もう一度、チェックを外して実行する（初回は通知せずに記録だけする）。以降は毎時自動で動く

失敗した回は Actions が失敗になり、GitHub からメールが届きます。

---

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

---

## 工夫したところ

- **HTML ではなく埋め込みの JSON を読む**: Next.js の `__NEXT_DATA__` を使うので、見た目の HTML 解析よりデザイン変更に強い。gzip 受信で 1 回約 62KB
- **更新は版（`rev`）で判定する**: 文字数比較だと「30 → 35」のような同じ長さの書き換えを見逃す。版は編集で変わり、一覧だけ見れば分かる
- **見るのは最新の 1 件だけ**: ホットフィックスは今のパッチに入る。古い記事まで見ると誤字修正でも通知が増える。理由と取りこぼしは [SPEC.md の 10 章](SPEC.md#10-設計で決めたこと) にまとめてある
- **取りこぼさず、二重にも送らない**: Discord が受け付けた（`?wait=true`）ときだけ状態を記録する。失敗したら次回送り直す。初回は記録だけで通知しない
- **消えた記事に惑わされない**: 最新が一覧から外れても、1 つ前を新着として貼らない
- **毎回 commit しない**: 「最後に確認した時刻」のような毎回変わる値は持たない。変化があった回だけ commit する
- **秘密情報を出さない**: Webhook URL は Secrets に置き、ログにも出さない。誤メンション防止のため `allowed_mentions` を空にする
- **ネットなしでテストできる**: 送信と保存を引数で渡せるので、テストではダミーを使える

---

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

---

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

---

## 注意

LoL Patch Notes Watch isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.

一覧ページへのアクセスは 1 時間に 1 回だけで、User-Agent でこのリポジトリを名乗っています。
