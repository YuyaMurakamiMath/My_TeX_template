## 村上友哉の LaTeX テンプレート置き場

ここは、村上が私的に作成した LaTeX のテンプレートの保管庫です。

* [記事テンプレート](https://github.com/YuyaMurakamiMath/My_TeX_template/blob/main/%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88/%E8%A8%98%E4%BA%8B%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88.pdf)
* [カラフルな記事テンプレート](https://github.com/YuyaMurakamiMath/My_TeX_template/blob/main/%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88/%E3%82%AB%E3%83%A9%E3%83%95%E3%83%AB%E3%81%AA%E8%A8%98%E4%BA%8B%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88.pdf)
* [英語論文テンプレート](https://github.com/YuyaMurakamiMath/My_TeX_template/blob/main/%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88/%E8%AB%96%E6%96%87%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88.pdf)

の3つのテンプレートを置いています。

便利なコマンドを豊富に準備し、よく必要になるパッケージをまとめて導入しています。
出来る限り整理してあるので、メンテナンスやカスタマイズもやりやすくなっています。
良ければ使ってみてください。

## このテンプレートで出来ること

* ℤ と書くのにいちいち `\mathbb{Z}` と書かずとも、単に `\Z` と書くだけで良くなる
* 他にも行列、色々な括弧、様々な記号、例えば $\mathrm{Ker}, \mathrm{Hom}, \mathrm{GL}_2(\mathbb{R})$ などを短く、そしてTeXの文法として正確に書ける
* よく使うパッケージが始めから一通り導入されているので、いちいちパッケージを検索してプリアンブルに書く手間が無い
* 定理をカラフルな枠で囲った楽しい文書を簡単に作れる
* LaTeXをやっていると無数に直面する躓きポイントがケアされているので学習コストを節約できる。例えば：
  * 定理の書き方
  * 定理番号の付け方
  * 引用文献の書き方
  * 関数や演算子の正しい書き方
  * 数式の改行のやり方
  * 括弧の前後の空白の調整
  * 可換図式の描き方
  * ハイパーリンクの付け方
  * 余白の調整
* LuaLaTeX に移行する際の学習コストを減らせる

## 注意点

### 設定ファイルの説明

私のテンプレートファイルを使わずに、私が準備した各種コマンドや設定だけを利用することもできます。
以下の設定ファイル（sty ファイル）を準備しています。

* [mycommand.sty](https://github.com/YuyaMurakamiMath/My_TeX_template/blob/main/%E3%82%B9%E3%82%BF%E3%82%A4%E3%83%AB%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB/mycommand.sty): 豊富なコマンドを楽に入力する
* [mytheorem.sty](https://github.com/YuyaMurakamiMath/My_TeX_template/blob/main/%E3%82%B9%E3%82%BF%E3%82%A4%E3%83%AB%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB/mytheorem.sty): 日本語での定理環境
* [mytheoremcolor.sty](https://github.com/YuyaMurakamiMath/My_TeX_template/blob/main/%E3%82%B9%E3%82%BF%E3%82%A4%E3%83%AB%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB/mytheoremcolor.sty): カラフルな定理環境
* [mytheoremeng.sty](https://github.com/YuyaMurakamiMath/My_TeX_template/blob/main/%E3%82%B9%E3%82%BF%E3%82%A4%E3%83%AB%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB/mytheoremeng.sty): 定理環境
* [myprogram.sty](https://github.com/YuyaMurakamiMath/My_TeX_template/blob/main/%E3%82%B9%E3%82%BF%E3%82%A4%E3%83%AB%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB/myprogram.sty): プログラミング言語を記述する環境


これらの sty ファイルを利用するには次のようにします。

1. これらの sty ファイルに対し次のいずれかを行ってください。
  * tex ファイルと同じフォルダに置く（簡単な方法だが、フォルダを新しくするごとに一々置かなければならないため手間）
  * （W32TeX の場合）「C:\w32tex\share\texmf-local\tex\(好きなファイル名)」に置く。\share 以下のフォルダが存在しない場合は新しく作成する（確実な方法だが、少し難しい。Overleafを使う場合にはできない）
  * テキストエディタで開き、内容をプリアンプルにコピペする（安直にできるが非推奨。メンテナンス性を損なうため）
2. 自分が書いている tex ファイルのプリアンブルに `\usepackage{mycommand}` などのように記述してください。

なお、自作 sty ファイルで読み込んでいる一部のパッケージ（bbm, bbold, listings, plistings）は、 TeX をインストールする際にデフォルトでインストールされていない可能性があるので、 その場合は別途インストールするか、これらパッケージを使わないようにコメントアウトしてください。
これらのパッケージの sty ファイルの置き場所も「C:\w32tex\share\texmf-local\tex\(好きなファイル名)」です。


### カラフルな定理環境の新しい書き方

`mytheoremcolor.sty` では通常の定理環境と同じ構文を使います。

~~~latex
\newtheorem{theoremcounter}{}[section]
\newtheorem{exercisecounter}{}
\usepackage{mytheoremcolor}
~~~

~~~latex
\begin{thm}[定理の見出し] \label{thm:example}
	定理の内容
\end{thm}
\zcref{thm:example}
~~~

通常版とカラー版の両方で、動機には `mot`、議論の対象を固定する設定には `fix`、記法には `notn` を使えます。番号を付けない場合はそれぞれ `mot*`、`fix*`、`notn*` を使います。

見出しとラベルは省略できます。旧形式の二つの必須引数を持つ定理環境および `\cref` は新形式に書き換えてください。旧形式で自動生成されていたラベルの接頭辞も明示的に記述します。カウンタの定義は `\newtcbtheorem` から `\newtheorem` に変更してください。

相互参照には zref-clever、番号共有には aliascnt、参照した数式の番号付けには mathtools を使用します。検証用の TeX ファイルは [tests/color-theorem.tex](tests/color-theorem.tex) にあります。


### カラフルな記事のデザイン

定理環境は淡い背景と左側のアクセントラインで種類を区別します。定理環境のみを使う場合は `\usepackage{mytheoremcolor}` と書きます。 番号付きの節見出しは細い枠で囲み、節番号の背景だけを淡い青にしています。

カラフルな記事では `\usepackage{mytheoremcolor}` を読み込み、`\maketitle` で濃紺の帯の中央にタイトルを白字で、下の淡い青の帯に著者名と日付を右揃えで表示し、その下に目次を出力します。`\tableofcontents` を別に書く必要はありません。既存の `articletitle` や `soft` の指定もそのまま使えます。

### LuaLaTeXを使ってください

ここの tex ファイルは全て **LuaLaTeX でのコンパイルを想定**しています。
日本で主流の upLaTeX + dvipdfmx によるコンパイルは想定していません。
upLaTeX + dvipdfmx でコンパイルできる tex ファイルの作成は、必要な修正が多いことと、 LuaLaTeX を使っている自分には必要ないことから断念しました。
すみません。

私の意見としては、ぜひ LuaLaTeX を使ってみてほしいと思っています。
コンパイルが遅いという欠点はあるものの、日本語の文書を LaTeX で作成するのには upLaTeX + dvipdfmx よりも便利だと思います。
具体的には、次のようなメリットがあります。
* ソースコードにそのまま日本語や特殊文字を書ける
  * 例えば upLaTeX + dvipdfmx で「髙（はしご高）」や「﨑」を出力するには特殊なパッケージとコマンドが必要ですが、 LuaLaTeX ならそのままベタ打ちするだけで出力されます
* フォントの設定が容易
* 日本語非対応の文書クラスにも日本語を使える
  * 例えば英語論文を amsart という文書クラスで書くとき、 dvipdfmx の場合は日本語があるとコンパイルが通りません
  * LuaLaTeX ならそれができます
  * 従って、英語論文を書くときに日本語でコメントを付けたり和文を英訳しながら書いたりできます
* upLaTeX + dvipdfmx はハイパーリンク、 graphicx パッケージ、 color パッケージなどでエラーが出ることがある
  * 対処のしようもありますが、無理に古いやり方を通すくらいなら LuaLaTeX という新しいやり方を使うのが良いと思います
  * 参考：[LaTeX: graphicx と color の危険な関係](https://qiita.com/zr_tex8r/items/442b75b452b11bee8049)
* dvipdfmx は arXiv 上でコンパイルが通らない！
  * しかもエラーメッセージが分かりにくく、まさか dvipdfmx が悪さをしてるとはなかなか気付きにくいことが多いです。arXiv に論文投稿する際にこのトラップに引っかかった人はとても多いのではないでしょうか
  * ちなみに pxjahyper パッケージのように「px~~」という名前のパッケージは arXiv 上でコンパイルが通らないようです（これも dvipdfmx が悪さをしているらしい）。LuaLaTeXを使えばこれらのパッケージを使う必要はありません
* pLaTeX / upLaTeX は将来的に動かなくなるかもしれない
  * 参考：[
pLaTeX が本格的にやばいかもという話](https://acetaminophen.hatenablog.com/entry/2021/06/18/022108)

LuaLaTeXのメリットについては以下の記事も参考になります。
* [LuaLaTeX のすゝめ](https://qiita.com/Daiji256/items/9afbfa9f822629d3b995)
* [p/upLaTeX から LuaLaTeX へ移行すべき理由と方法](https://www.metaphysica.info/2022/outdated-uplatex/)

なお、以下の sty ファイルは upLaTeX + dvipdfmx でも利用できます:
* [mycommand.sty](https://github.com/YuyaMurakamiMath/My_TeX_template/blob/main/mycommand.sty): コマンドを楽に入力する
* [mytheorem.sty](https://github.com/YuyaMurakamiMath/My_TeX_template/blob/main/mytheorem.sty): 日本語での定理環境

### physics パッケージとは非互換

physics パッケージや physics2 パッケージとは互換性がありません。
頑張ってはみたのですが無理でした。
なお、physics パッケージはエラーが多いようなので導入はやめた方が良いかもしれません。

### 免責事項

筆者は TeX をきちんと理解しておらず、誤りが含まれる可能性が多々ありますのでご注意ください
（誤りを見つけた際にはお手数ですがご指摘頂けると大変ありがたく思います）。

また筆者は数学畑（特に整数論）の人間です。 異なる分野の慣習に起因する作法の違いもあると思いますのでご注意ください。
