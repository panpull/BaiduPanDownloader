# 百度網盤の共有リンクが開けない：表示されるメッセージの意味

`pan.baidu.com` のリンクを開いたら、ファイル一覧ではなく中国語の短いメッセージが出てきた。このページでは、そのメッセージの意味と、できることを説明します。

## まずアドレスを確認する

正常なリンクは `https://pan.baidu.com/s/1…` という形で、`1` のあとに英数字が長く続きます。開いたあと、ブラウザには `https://pan.baidu.com/share/init?surl=…` と表示されることもありますが、同じ共有です。

コピーしたときにリンクが途中で切れていると、開けません。元のメッセージから、末尾までもう一度コピーしてください。

## ページが伝えていること

| 表示されるもの | 意味 | 解決できる人 |
| --- | --- | --- |
| 4 文字の入力を求める欄 | 共有が保護されています。[共有パスワード](extraction-code.md)が必要です | あなた（所有者から聞いたパスワードで） |
| 来るのが遅すぎた、共有は取り消された、というメッセージ | 所有者が共有をやめたか、百度がファイルを削除しました | 所有者 |
| 権利侵害や禁止コンテンツに関するメッセージ | 百度が共有をブロックしました | 誰にもできません。共有はブロックされたままです |
| 一部のファイルが除外されたという注記の付いたファイル一覧 | 共有の一部が百度の規約に違反し、非表示になっています | 所有者 |
| 共有はもう無効だというメッセージ | 共有の有効期限が切れています | 所有者 |

ブラウザの翻訳機能を使うと、これらのメッセージを見分けやすくなります。

## 対処法

- **パスワードが通らない：** 元のメッセージと 1 文字ずつ見比べてください。[共有パスワード](extraction-code.md)をご覧ください。
- **共有が取り消された、または期限切れ：** 所有者にファイルをもう一度共有してもらい、新しいリンクとパスワードを送ってもらってください。
- **共有がブロックされている：** ダウンロードできるものはありません。ファイルがほかの場所にないか、所有者に聞いてみてください。

## お金を払う前に確認する

[PanPull のリンク確認フォーム](https://panpull.com/ja?utm_source=github&utm_medium=tutorial#link-checker)でリンクを試してください。確認は無料です。読み取れる共有なら、ファイル数、合計サイズ、料金が表示されます。読み取れない場合は代わりにエラーが表示され、料金は一切かかりません。

削除された共有、取り消された共有、ブロックされた共有を元に戻せるサービスはありません。PanPull では失敗するのに所有者の側では問題なく開ける場合は、少し時間をおいて再試行してください。原因が一時的なものかもしれません。

PanPull ブログの関連記事：[百度網盤の共有リンクが開けないときに確認すること](https://panpull.com/ja/blog/baidu-share-unavailable-checklist?utm_source=github&utm_medium=tutorial) · [pan.baidu.com/s/ と /share/init リンクの違い：百度がログインを求める理由](https://panpull.com/ja/blog/pan-baidu-com-s-link-login-required?utm_source=github&utm_medium=tutorial) · [pan.baidu.com が真っ白・開けない原因は？dwz.cn・空白入りURLの対処法Q&A](https://panpull.com/ja/blog/fix-broken-pan-baidu-com-links-dwz-cn-blank-page?utm_source=github&utm_medium=tutorial)

---

**百度網盤のリンクをお持ちなら、まず [PanPull で確認](https://panpull.com/ja?utm_source=github&utm_medium=tutorial#link-checker)**。サイズと料金を先に確かめられます。150 MB までは無料です。

[チュートリアル一覧](README.md) · [他の言語](../README.md#languages)
