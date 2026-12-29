# キャラパレ🌟ステッカーシート

キャラ画像をコンビニのシール紙サイズ(L判・2L判・スクエア)に並べて、印刷用の画像を作るブラウザツール。HTML1枚、ビルド不要。画像は使う人の端末の中だけで処理する。

- 公開URL: https://chi-ai-art.github.io/charapale-sticker-sheet/
- ホスティング: GitHub Pages。main への push で自動デプロイ
- ローカル確認: `.claude/launch.json` の `sticker-sheet`(ポート8775)

「はめこみ」は枠に並べるモード(枠の外の余白にも、かざりのイラストや文字を置ける)、「自由に置く」は好きな場所に置くモード。書き出しは長辺3000pxのJPEG。

「🐑プロンプト」は画像生成AI用のプロンプトをコピーする画面。本文は `index.html` の `<pre id="ptext">` にある。
