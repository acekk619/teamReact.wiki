# プロジェクト資料

チーム内で共有したい資料をここに置きます。

## 開発環境

[Cloud9でのFirebase利用](http://qiita.com/daiki7nohe/items/12ac680a54e362d9c8a3)


## 機能要件
### 必須
+ 費目は固定で５〜6種類用意

    →費目マスター用意するか？

+ 金額入力して、固定費目から選択するUI

    →ラジオボタンみたいので良いかも

+ 月単位での費目毎の集計がほしい

    →集計画面が個別に必要かも

### 可能なら
+ 集計は円グラフ表示できるとナイス！

    →React用のこんなライブラリがある。

    + [Recharts](http://recharts.org/#/en-US/examples/PieChartWithCustomizedLabel)

    + [React D3](http://www.reactd3.org/docs/basic/#pie)

+ 円グラフが難しいなら費目の割合が大きいものから順にリスト表示するのでも良い（割合を%で表示）

    →費目単位の単純な一覧表示で、費目名の隣に%表記で割合が書いている程度

