# codingskill02 · Java card IDs

[日本語](#日本語) · [Java source](cordingskill_02_porker.java)

An unfinished Java exercise in arrays, integer division and display labels. **The current source does not compile.** The example below traces a single card by hand.

![Illustrative queen of hearts. Integer division of 212 by 100 gives suit 2 and the remainder is rank 12, for the intended label HQ.](docs/card.svg)

## Decode one number

In `organize()`, the intended scheme reserves 0 for the joker. Positive IDs combine a suit offset with a rank from 1 to 13. The display code uses S, H, D and C for suit numbers 1 through 4.

| Expression | Value | How to read it |
| --- | --- | --- |
| `212 / 100` | 2 | Integer division selects H for hearts |
| `212 % 100` | 12 | `getStringNumber` maps 12 to Q |
| H followed by Q | HQ | Expected label for this example |

The diagram shows the intended mapping. The draft also sketches shuffling and selecting five cards. It calls `getPockerHand` without defining it, so the hand classification is incomplete.

## Reproduce the compile failure

From the repository root with a JDK and a POSIX shell:

```sh
out=$(mktemp -d)
javac -proc:none -encoding UTF-8 -d "$out" cordingskill_02_porker.java
```

With javac 11.0.32 the first syntax error is in the loop at line 17. The inconsistent names `card5` and `cards5` are another issue visible in the source. No runtime output has been verified. The similarly named [extensionless file](codingskill_02porker) is also source text.

## 日本語

整数でカードを表す方法を学ぶための未完成のJavaコードです。**現在のソースはコンパイルできません。** 図はコードの意図を手で追った例です。

ジョーカーを0とし、ほかのカードはマークごとの基準値に1〜13を足す設計です。例の212を100で整数除算すると商は2でハートのH、余りは12でクイーンのQになります。表示の意図は `HQ` です。

上のコマンドで一時ディレクトリを出力先にしてコンパイルを試せます。最初の構文エラーは17行目のループです。配列名の不一致もあり、5枚の分類に使う `getPockerHand` の定義は見当たりません。実行結果や分類の正しさは未確認です。
