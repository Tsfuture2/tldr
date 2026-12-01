# osascript

> AppleScript または JavaScript for Automation（JXA）を実行する。
> 詳細情報: <https://keith.github.io/xcode-man-pages/osascript.1.html>。

- AppleScript コマンドを実行する:

`osascript -e '{{say "Hello world"}}'`

- 複数の AppleScript コマンドを実行する:

`osascript -e '{{say "Hello"}}' -e '{{say "world"}}'`

- コンパイル済み（`*.scpt`）、バンドル（`*.scptd`）、プレーンテキスト（`*.applescript`）の AppleScript ファイルを実行する:

`osascript {{path/to/apple.scpt}}`

- アプリケーションのバンドル識別子を取得する（`open -b` に便利）:

`osascript -e 'id of app "{{Application}}"'`

- JavaScript コマンドを実行する:

`osascript -l JavaScript -e "{{console.log('Hello world');}}"`

- JavaScript ファイルを実行する:

`osascript -l JavaScript {{path/to/script.js}}`
