# mdfind

> クエリに一致するファイルを一覧表示する。
> 詳細情報: <https://keith.github.io/xcode-man-pages/mdfind.1.html>。

- 名前でファイルを探す:

`mdfind -name {{file}}`

- 内容でファイルを探す:

`mdfind "{{query}}"`

- 指定したディレクトリ内で、文字列を含むファイルを探す:

`mdfind -onlyin {{path/to/directory}} "{{query}}"`
