## TeXのコンパイル試行錯誤

### includegraphicsを使った図の貼り付けの問題

bounding boxについて
* MacTeX2015では、extractbbが自動実行される際にルート権限の問題は起こらないそう。
* だが、jpegの貼り付けでは、bounding boxがないとエラーになることがある。
* latexコマンド側での自動実行に期待せず、Makefileの中で、texソースをコンパイルする前にextractbbを実行するように対応するべきか？

`pdflatex`の問題
* `pdflatex`では、余白を含めて図が貼り付けられるので、図が小さくなってしまう。
* platexでは余白は無視されるため、問題になっていなかった。
* おそらく、bounding boxとは別問題（extractbbを実行して、xbbファイルを用意しても改善しないため。）
* `pdfcrop`コマンドを使って、余白を取り除く。


