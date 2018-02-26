# Design

その場で意味に沿うようにコードを組み上げる。

# Parse

コードはスペース区切りの文字列で、ワード単位で解析される。
略記のため各ワードについて `std::string word {@1, @2, ...};` とする。

1. ワードの最初の文字を `semiosis<@1, lexical_category::operation>` とする。
2. ワードから最初の文字を除いた残りの文字数が `semiosis<@1, lexical_category::operation>::argc` より少なかった場合、エラーとする。エラーの返し方は多分例外処理で。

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



