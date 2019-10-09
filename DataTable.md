## Introduce

DataTableはUiPath上のメモリにDatabaseのTableみたいに格納してデータを管理することができる保管場所です。
データテーブルに入れることで検索またはRowとかColumnの修正・追加などが自由にできます。
そして操作が終わったらそれをXls(Excelファイル)またはCSVなどに吐き出すことができるので使い道によってかなり強力な機能として使えます。

## 読み取り(読み込み)

## 行数
http://zawanii.com/uipath-datatable-rows-count/

## Excel出力

## CSV出力

## 検索(Find)

検索をするときPrimary Keyを設定するとより早く検索ができます。

* PrimaryKey追加方法
  * Assign Activity追加
  * `DataTable名.PrimaryKey = New DataColumn() {DataTable名.Columns.Item("主キーに設定する列名")}`

取得したいデータを一発で抽出: `DataTable名.Rows.Find("取得する主キーの値").Item("取得する列名").ToString`

参考：http://zawanii.com/uipath-datatable-primarykey/
