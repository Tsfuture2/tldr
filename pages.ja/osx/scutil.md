# scutil

> システム設定パラメータを管理する。
> 詳細情報: <https://keith.github.io/xcode-man-pages/scutil.8.html>。

- DNS 設定を表示する:

`scutil --dns`

- プロキシ設定を表示する:

`scutil --proxy`

- コンピュータ名を取得する:

`scutil --get ComputerName`

- コンピュータ名を設定する:

`sudo scutil --set ComputerName {{computer_name}}`

- ホスト名を取得する:

`scutil --get HostName`

- ホスト名を設定する:

`scutil --set HostName {{hostname}}`
