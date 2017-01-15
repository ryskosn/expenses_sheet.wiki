# クレジットカード

## クレジットカード支払データの集計
1. expenses シートからクレジットカードで支払ったデータを集計し、creditcard シートに記入する
2. creditcard シートにあるデータを transactions シートに転記する

上記の 2 段階の処理があり、これまではスプレッドシートを開いたときに自動的に実行していたが、仕様上の問題からメニューとして追加し、必要に応じて手動で実行する形へと変更した。

[![https://gyazo.com/3e0be5948dd7f48d18a2b08fdd68fe17](https://i.gyazo.com/3e0be5948dd7f48d18a2b08fdd68fe17.png)](https://gyazo.com/3e0be5948dd7f48d18a2b08fdd68fe17)

### 利用方法
#### expenses シートからカード払いのデータを集計して creditcard シートに入力する
[![https://gyazo.com/dfc0c2b83a26599fb1804bf8044f374a](https://i.gyazo.com/dfc0c2b83a26599fb1804bf8044f374a.png)](https://gyazo.com/dfc0c2b83a26599fb1804bf8044f374a)
- メニューのこちらをクリックする。
- 既に creditcard シートに入力されているデータがある場合は重複して書き込むことはない。
- データをすべて書き込んだあと、creditcard シートのデータ全体を締め日でソートする（降順）。


#### creditcard シートの集計結果データを transactions シートに転記する
[![https://gyazo.com/750be95fe12e9c1ab8c7a2f4c84c9b4e](https://i.gyazo.com/750be95fe12e9c1ab8c7a2f4c84c9b4e.png)](https://gyazo.com/750be95fe12e9c1ab8c7a2f4c84c9b4e)

- メニューのこちらをクリックする。
- 既に transactions シートに入力されているデータがある場合は重複して書き込むことはない。
- データをすべて書き込んだあと、データのソートはしない。

[![https://gyazo.com/8e444b913020d71b857bbf8f6baa92e9](https://i.gyazo.com/8e444b913020d71b857bbf8f6baa92e9.png)](https://gyazo.com/8e444b913020d71b857bbf8f6baa92e9)

- この処理によって書き込まれたデータは「どこへ」の列（3 列目）は `要入力` という値になるので、手動で変更する。
- 金額部分は数式が入っている（フォントが黒色）ので、そのカードの締め日までの支出はリアルタイムで集計される。

### 開発者向け参考情報
onOpen 関数では 30 秒以上かかる処理を実行できない。

> They cannot run for longer than 30 seconds.

[https://developers.google.com/apps-script/guides/triggers/#onopen](https://developers.google.com/apps-script/guides/triggers/#onopen)
