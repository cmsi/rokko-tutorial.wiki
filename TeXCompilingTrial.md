## TeXのコンパイル試行錯誤

`pdflatex`でコンパイルをする

extractbbの実行
* jpegでは、必要なことがある。
* MacTeX2015でも、extractbbが自動実行されていない。
* Makefileの中で、自動実行するようにするべきか？

pdfcropコマンドを使って、余白を取り除く。
そうしないと、`pdflatex`では、余白を含めて図が貼り付けられるので、図が小さくなってしまう。

