## TeXのコンパイル試行錯誤

### includegraphicsを使った図の貼り付けの問題

bounding boxについて

* latexコマンド側での自動実行に期待せず、Makefileの中で、texソースをコンパイルする前にextractbbを実行するように対応するべきか？

`pdflatex`の問題
* `pdflatex`では、余白を含めて図が貼り付けられるので、図が小さくなってしまう。
* platexでは余白は無視されるため、問題になっていなかった。
* おそらく、bounding boxとは別問題（extractbbを実行して、xbbファイルを用意しても改善しないため。）
* `pdfcrop`コマンドを使って、余白を取り除けば、上記の問題は解決。

### `pdflatex`で、underscoreをhrefすると文字化けする問題
以下の条件を満たすと、文字化けする。
* `pdflatex`を使用
* underscore.styを使って、アンダースコアのエスケープを省略できるようにする
* \hrefの中でアンダースコアを使う

解決法：
\hrefに渡す文字列を\urlをかませておけばよい。
```
\newcommand{\RokkoFilename}[1]{%
\href{https://github.com/t-sakashita/rokko/tree/master/#1}{\url{#1}}}
```
`platex`でも、問題なかった。

#### Beamerクラスのオプション
* platex
```
\documentclass[dvipdfmx]{beamer}
```
オプションdvipdfmxがないと、jpeg等の貼り付けで、includegraphics使用時にbounding boxを認識できない。(xbbファイルが与えられていても）
* ちなみに、TeX実行時にextractbbは自動で実行される。さらに、MacTeX2015では、extractbbが自動実行される際にルート権限の問題は起こらないそう。

* pdflatex
```
\documentclass{beamer}
```
二種類のメインtexファイルを作って、Makefileで処理を分けるしかなさそう。



