# Overview

`meevax` はコードスニペットランチャとして設計されている（予定）。<br>
これは現実に書かれるコードの大部分が、コードスニペットの集合であることに着目したものである。<br>

言語としての `meevax` はすべての文字を予約語として扱う（予定）。

（中略）

可読性が著しく低い言語となることが予想されるため、
`meevax` は内部に組み込みエディタを持ち（厳密には言語インタプリタであるため、どちらかといえば存在自体が Lisp インタプリタである Emacs の思想に近い）、コーディングおよびコードリーティングを直接サポートする（予定）。

<!--
（中略）

このような経緯で形成された最も有名であろう単語の例として `grep` が挙げられる。<br>
多くの Unix プログラマ間で一般動詞として意味が通じるこの語は、
元々ラインエディタ `ed` のコマンド `g/re/p` であり、その意味は `Globally search a Regular Expression and Print` である。
-->

# Operation

印字可能な ASCII 1 文字と対応する演算。<br>
設計中の現在、そもそも 26 文字（その他の記号は演算子）で演算が足りるのか自分自身疑問。

# Range

`operation` が効力を発揮する範囲を規定する。<br>
多くの場合、C++ 標準コンテナか、標準イテレータ対として表現される。

組み込みエディタは与えられた `range` をどのように画面に表示すべきか知っていなければならない。<br>
例えば、`range` として `std::list<std::string>` が与えられたとき、一般的なエディタ様に表示を行う。<br>
例えば、`range` として `std::filesystem::parh` が与えられたとき、一般的なシェルで `ls` コマンドを実行したように表示を行う。

``` C++
template <typename Cursor>
```

## Context Range

`range` はユーザによって明示的に管理されるもの以外に、`meevax` によって暗黙に管理されるものがある。<br>


# Cursor

``` C++
template <typename BidirectionalIterator>
class cursor
  : public BidirectionalIterator
{};
```

# Operation Implementation Draft

## 