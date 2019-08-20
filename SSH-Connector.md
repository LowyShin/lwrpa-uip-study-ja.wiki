## 概要

UiPathでのSSH接続は検索してみるとSSH.NetというActivityをインストールしろって出てくる。
しかしSSH.NetをインストールしてみてもActivityリストには出てこない。

## 解決

Activityを2つインストールする必要がある。

  *  "SSH.NET": "[2016.1.0]",
  *  "UiPathTeam.SSHConnector.Activities": "[1.0.2]"

SSHConnectorが実際にUiPath Studioで表示するActivityで、それがSSH.Netを利用して接続するのだ！
