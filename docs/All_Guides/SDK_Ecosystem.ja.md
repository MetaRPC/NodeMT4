---
title: "TypeScript で MT4 のトレードコピー先の数量をチェックする"
description: "NodeMT4 と NodeCopier でコピー元とコピー先の口座を設定する手順です。API キーを使わずに 1.5 倍の数量を計算し、デモ口座で新規約定と決済を確認します。"
---

# TypeScript で MT4 のコピー先のロット数を確認する

コピー元で 0.03 ロットの注文を出し、倍率を 1.5 倍にすると、コピー先の注文数量は 0.045 ロットになります。ブローカーが 0.01 ロット刻みの注文しか受け付けない場合、この数量は指定できません。0.05 に切り上げると、想定より取引量が増えます。

[TypeScript Playground で試す](https://www.typescriptlang.org/play#code/PTAEFkBUBZTA5A9gEwKYGFEAcCWqBOAUCKIBrKgsvKD2DKAAwB0NNAjKILcMgwwyATDIIAMgsAqDhztQDMwAEyAgBkIAzAK4A7AMYAXHIjmgFAC1QKA1gAoAtgEMAzkoLgcAG2s4AXKDkzDAIwIAaUOdRYrthycXd3wASlAAb0JQUBwpUH0AQgBtEx98fzsvHz8bOwBdOlQANwIAT311AF4APmiY0HhggjocUwBlYylUAEk5CwBzAkrwgDJRp1Aa2lBxyYAeKtAmRlWaetDw-FQlGXx1ACIe+AAFAFVIA4BueoU1c28FY2tUZFAltIsMvJxQACpQEIbjFtrt9o9nq9QABSBKif7eCy5ALhKpomYAflAB3akAAoicAPoAeQA0gdQI4DugABJ49Ckwm4gnXQgAX0IdzkpkQLzo1kQA30Wh0BiENC8K02Ny5PL5AqFIr0+mgEuWNGlnPuvNQ-MFwu0yvFXg1oSuQA) · [ブローカーの数量制限を比較する](https://mrpc.pro/tools/copier-sizing?lang=ja&utm_source=github&utm_medium=referral&utm_campaign=copier_step_check&utm_content=nodemt4_ja_sizing)

サンプルの数値だけを使います。共有エディターに API キー、口座番号、パスワードを入力しないでください。**Run** を押して結果を確認し、最初の引数を `30` から `40` に変えてみましょう。

```ts
// MT4 / NodeCopier
// 単位は 0.001 ロット、倍率は 3/2。
function check(masterMilli: number, stepMilli: number) {
  if (![masterMilli, stepMilli].every(n =>
    Number.isSafeInteger(n) && n > 0 && n <= 1000000
  )) return "INPUT";
  const scaled = masterMilli * 3;
  return scaled % (2 * stepMilli) === 0 ? "STEP_OK" : "CHECK_STEP";
}
console.log(check(30, 10));
console.log(check(40, 10));
console.log(check(30, 0));
```

| コピー元のロット数 | コピー先の刻み幅 | 1.5 倍にした結果 |
| --- | --- | --- |
| 0.03 | 0.01 | `CHECK_STEP` · 0.045 は刻み幅に合いません |
| 0.04 | 0.01 | `STEP_OK` · 0.06 は刻み幅に合います |
| 0.03 | 0 | `INPUT` · 銘柄の取引条件を確認します |

この例では 0.001 ロットを 1 とし、100 万以下の正の整数を入力します。刻み幅の起点は 0 です。倍率を分数の 3/2 で表し、丸める前に割り切れるかを調べます。口座への接続や発注は行いません。コピー先の銘柄、契約サイズ、最小・最大ロット数、余剰証拠金も別途確認してください。

## 口座の照会とコピーの設定

`NodeMT4` は `mt4.mrpc.pro:443` で 1 つの MT4 口座を照会します。[`NodeCopier`](https://github.com/MetaRPC/NodeCopier) は `copy.mrpc.pro:443` で口座間のコピーを設定します。どちらも TLS で保護された gRPC を使います。コピーには所有者のキーをメタデータの `ApiKey` とリクエストの `user_key` に設定します。`TRIAL` ではコピーを開始できません。

`ConnectEx` の後、`master.account().id` でセッション ID を確認します。セッションを再利用する場合は、同じ口座の GUID を `id` に指定します。ブローカーの口座番号やコピー設定の ID と区別してください。

## デモ口座でコピーを確かめる手順

1. 別々のデモ口座を 2 つ用意します。[MT4 エクスプローラー](https://mrpc.pro/explorer/mt4-client?lang=ja&utm_source=github&utm_medium=referral&utm_campaign=copier_step_check&utm_content=nodemt4_ja_explorer)で銘柄の対応と数量の刻み幅を調べます。
2. 例と同じ計算には `LotMultiplier` で 1.5 倍を指定します。`FixedLot` では数量が固定されます。開始処理が成功した段階で確認できるのは設定の受付までです。
3. コピー先で新規約定と決済を確認し、コピーのログを調べます。約定が見つからない場合は再注文の前にブローカーの応答を確認します。[原因の調べ方を見る](https://mrpc.pro/tutorials/console/copier-troubleshooting?lang=ja&utm_source=github&utm_medium=referral&utm_campaign=copier_step_check&utm_content=nodemt4_ja_video)。
4. 未決済のポジションが残っていないことを確認し、コピーを停止してテスト用端末を切断します。端末とコピーの利用料は別々に計算されます。[料金を確認する](https://mrpc.pro/?lang=ja&utm_source=github&utm_medium=referral&utm_campaign=copier_step_check&utm_content=nodemt4_ja_price#pricing)。

[接続コードの例を見る（英語）](https://github.com/MetaRPC/NodeMT4/blob/main/docs/All_Guides/SDK_Ecosystem.md#end-to-end-run-a-strategy-on-the-master-replicate-to-a-follower)
