ReadCSVFile ActivityのPropertyから

Encoding = "shift_jis"

に変更すれば解決。
Read JSONなどはEncodingがないため
ReadTextなどで読み込んでからParseなどを利用するのをお勧め。

* http://rpa-navi.com/archives/528

* Encoding list
  * https://docs.uipath.com/activities/lang-ja/docs/supported-character-encoding
  * utf-8 - 65001