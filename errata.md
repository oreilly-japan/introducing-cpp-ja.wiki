# 『入門 モダンC++』の正誤表

下記の誤りがありました。お詫びして訂正いたします。

本ページに掲載されていない誤植など間違いを見つけた方は、[japan@oreilly.co.jp](<mailto:japan@oreilly.co.jp>)までお知らせください。

### 第1刷

|頁                 |誤    |正    |
|:--                |:--   |:--   |
|2章 P.42 L.24-     |試しに数値以外（たとえば`q`）を入力し、その後で正しい数値を入力してみよう。次のように、`get_number`関数は`false`を返し続ける。<br><br>　`Please enter a number.`<br>　`>q  // ❶`<br>　`Something went wrong`<br>　`Please enter a number.`<br>　`>1  // ❷`<br>　`Something went wrong again  // ❸`<br><br>　1. ❶無効な値を入力する<br>　2. ❷有効な値を入力する<br>　3. ❸数値に対してもエラーが表示される<br><br>2回目の入力で数値を入力したとしても、このコードは依然として問題を報告する。<br><br>これを修正するには、`clear`関数を使って、ストリームの状態をリセットする。 |試しに数値以外（たとえば`q`）を入力してみよう。次のように、`get_number`関数は2回目の入力を受け付けず、`false`を返し続ける。<br><br>　`Please enter a number.`<br>　`>q  // ❶`<br>　`Something went wrong`<br>　`Please enter a number.`<br>　`>Something went wrong again  // ❷`<br><br>　1. ❶無効な値を入力する<br>　2. ❷2回目の入力を受け付けないまま2回目のエラーが表示される<br><br>これを修正するには、`clear`関数を使って、ストリームの状態をリセットする。 |

<!--
### 第2刷まで
### 第3刷まで

|頁                 |誤  |正  |
|:--                |:-- |:-- |
|ステップ★ P.★ L.★ |★ |★ |
|9章 P.277 L.10   |`EPOCH=(date +%s)$` |`EPOCH=$(date +%s)` |
 -->
