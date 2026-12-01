# say

> テキストを音声に変換する。
> 詳細情報: <https://keith.github.io/xcode-man-pages/say.1.html>。

- フレーズを読み上げる:

`say "{{I like to ride my bike.}}"`

- ファイルを読み上げる:

`say --input-file {{filename.txt}}`

- カスタムの声と発話速度でフレーズを読み上げる:

`say --voice {{voice}} --rate {{words_per_minute}} "{{I'm sorry Dave, I can't let you do that.}}"`

- 利用可能な声を一覧表示する（声によって話す言語が異なる）:

`say --voice "?"`

- ポーランド語で何かを読み上げる:

`say --voice {{Zosia}} "{{Litwo, ojczyzno moja!}}"`

- 読み上げたテキストの音声ファイルを作成する:

`say --output-file {{filename.aiff}} "{{Here's to the Crazy Ones.}}"`
