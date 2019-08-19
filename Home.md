# Introduce UiPath

* https://www.youtube.com/watch?v=lgiChrgzzoU

UiPathはMicrosoft社のWorkflow foundationから提供した機能を利用して作ったRPAツールです。

* https://docs.microsoft.com/ja-jp/dotnet/framework/windows-workflow-foundation/state-machine-workflows
* https://docs.uipath.com/studio/lang-ja/v2018.3/docs/state-machines

図面までそっくりでしょう？
なので問題が起きたら.NetFrameworkの問題の可能性も高いためUiPathだけのサポートでは足りない可能性がございます。この場合にはMSDNのWorkflow Foundationの文書をご参考ください。

UiPathはMSに依存性が高いため(MS社がサポートしてくれない限り)MacとかLinuxではご利用できません。
しかしWindowsだけでも十分業務用としては使えるため特に問題はないかと思います。
そしてUiPathのエンジンがMS社のものなので多分UiPathさん自体ではMacとかLinuxのサポートバージョンは作れないと思います。
なので、ほかのOSバージョンはあまり期待しないでください。

### 言語

言語の選択はプロジェクトを作成するとき決めることができます。自分の好きな言語を選択してください。しかし最初から開発経験がない人々を想定して作ったのでVBのケースが多いです。

* VB
  * Visual Basicを利用してコードが作られます。
* C#
  * C#になれてる方はこれを選択してください。以外にドキュメントがないためMSDNに依存するしかありません。

# Download

* https://www.uipath.com/platform-trial
  * Choose free trial, and register, then you can download on left menu

