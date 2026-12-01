# screencapture

> スクリーンショットと画面録画を撮影するユーティリティ。
> 詳細情報: <https://keith.github.io/xcode-man-pages/screencapture.1.html>。

- スクリーンショットを撮影してファイルに保存する:

`screencapture {{path/to/file.png}}`

- マウスカーソルを含めてスクリーンショットを撮影する:

`screencapture -C {{path/to/file.png}}`

- 保存せずに、スクリーンショットをプレビューで開く:

`screencapture -P`

- 選択した矩形領域のスクリーンショットを撮影する:

`screencapture -i {{path/to/file.png}}`

- 遅延後にスクリーンショットを撮影する:

`screencapture -T {{seconds}} {{path/to/file.png}}`

- 画面録画を作成してファイルに保存する:

`screencapture -v {{path/to/file.mp4}}`
