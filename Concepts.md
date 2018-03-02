# Design

- すべての文字（空白含む）を文脈依存キーワードとして扱う
  - 語（文字の連なり）により一連の処理や型を表現する（ex: grep -> global search regular expression and print）
  - 名前と定義を等価にする

- メタ・テンプレートメタプログラミングの実現

- 例外によるエラー処理の暗黙生成

# Parse

コードはスペース区切りの文字列で、ワード単位で解析される。
略記のため各ワードについて `std::string word {@1, @2, ...};` とする。

``` C++
template <typename InputIterator>
auto parse(InputIterator first, InputIterator last, lexical_category category = lexical_category::operation)
{
```

1. ワードの最初の文字から `semiosis<@1, lexical_category::operation>` を生成（コンパイルして動的リンク）。
2. ワードから最初の文字を除いた残りの文字数が `semiosis<@1, lexical_category::operation>::argc`
   より少なかった場合、例外送出。
3. `std::extent<semiosis<@1, lexical_category::operation>::argv, 0>::value`

``` C++
  return []()
  {
    return parse(
      first + 1, last,
      std::extent<semiosis<@1, lexical_category::operation>::argv, 0>::value
    )();
  }
}
```

# Semiosis

## r

動詞の場合は読み取り（read）、目的語の場合は正規表現（regex）として働く。

### Operation

引数が単純な文字列である場合は、何も行わない。
``` C++
decltype(auto) r(const std::string& s)
{
  return s;
}
```

引数が文字列である場合のうち、スラッシュ、ドットスラッシュ、チルダスラッシュから始まるものはファイルパスと見做し、ファイルを読み取る。
C++17 からの `std::filesystem` も検討すること。
``` C++
auto r(const std::string& path)
{
  std::vector<std::string> lines {};

  std::ifstream file {path};
  for (std::string buffer {""}; !std::getline(file, buffer).eof(); lines.push_back(buffer));

  return std::move(lines);
}
```

### Objection

標準正規表現オブジェクトでいいのではなかろうか。
``` C++
template <>
class semiosis<'r', lexical_category::objection>
  : public std::regex
{};
```



