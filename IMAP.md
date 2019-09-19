## Get IMAP Mail Messages

Get IMAP Mail Messages Activityを利用するとGmailなどのIMAPをサポートするメールサーバーからメッセージを読み込むことができます。
しかしHTMLとText形式毎に保管場所が異なり若干複雑な処理が必要になります。

* Gmailの接続情報
```
    "IMAP Server" : "imap.gmail.com",
    "IMAP Port" : 993,
    "SMTP Server" : "smtp.gmail.com",
    "SMTP Port" : 465,
```

for eachで各Collectionを読み取ったらifでHTMLをチェックする
```
for each mail in MailMessage

if IsBodyHtml then
  sMailBody = System.Text.RegularExpressions.Regex.Replace(mail.Headers(“HTMLBody”),"(<.*?>)|({.*})|(.*[}\)--{;]\s?\r\n)|(\r?\n@.*)|(.*[}{;]$)",String.Empty).Trim
else
  sMailBody = System.Text.RegularExpressions.Regex.Replace(mail.Body,"(<.*?>)|({.*})|(.*[}\)--{;]\s?\r\n)|(\r?\n@.*)|(.*[}{;]$)",String.Empty).Trim
end if
```

VBA形式で書きましたが、Sampleのxamlは後でリンクを入れときます。

