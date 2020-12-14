# Matrix Market交換形式: 原案

Ronald F. Boisvert, Roldan Pozo and Karin A. Remington

Applied and Computational Mathematics Division

アメリカ国立標準技術研究所

Gaithersburg, MD 20899 USA.

## 概要

基本的なASCII文字による、行列のデータ交換形式を提案する。実数・複素数・整数による密行列および疎行列のデータ形式の明確な定義をおこなう。また、対称行列・歪対称行列・エルミート行列といったケースでは特殊な記述形式を定義する。疎行列の表現には座標による格納形式を用いる。ファイル全体の構成は将来的にその他の特殊な行列形式や行列以外の対象も表現できるように設計する。

## 目次

1. 導入
    1. 疎行列向けの座標形式
    1. 密行列向けの配列形式
1. 基本となるMMファイル形式の仕様
1. 行列向けMMファイル形式の仕様
    1. 疎行列向けの座標形式
    1. 密行列向けの配列形式
1. MMファイル形式の拡張
    1. 構造化コメント
    1. 形式の特殊化
    1. MMタイプコードの拡張

## 1. 導入

1. 座標形式
2. 配列形式

### 1.1 疎行列向けの座標形式

### 1.2 密行列向けの配列形式

## 2. 基本となるMMファイル形式の仕様

すべてのMatrix Market交換形式ファイルには3つのセクションがあり、各セクションには順序があります。

---

### 1. ヘッダ

最初の行は必ず次に示すテンプレートに従います。

```
%%MatrixMarket object format [qualifier...]
```

最初の15文字は必ず`%%MatrixMarket`で、その後ろには少なくとも1文字の空白が必要です。
続けて、1つのオブジェクトタイプ、1つフォーマットタイプ、任意の数の修飾子を指定します。
これらは1単語から成ります(注: ここでいう1単語とは、空白文字でなく印字可能なひと続きのASCII文字列のことです)。
オブジェクトタイプは、ファイルに格納された数理的なオブジェクト(例. ベクトル、行列、有向グラフ)を表します。
フォーマットタイプはオブジェクトの格納に使用する形式(例. 座標、配列)を表します。
修飾子はフォーマットの特殊な属性(例. 型や対称)を表すのに使用します。
修飾子の数や意味はオブジェクトタイプによります。

### 2. コメント

任意の行数のコメントです(各行の先頭文字は`%`)。

### 3. データ

ファイルの残りの部分はオブジェクトを表すデータです。
詳細な形式はオブジェクトの型によります。
単純化のため、1つのデータごとに1行を専有します。
(もちろん、1つのデータは1つ以上の値から構成されます。)

---

次の追加規則を適用します。

- すべての行は最長1024文字(バッファリングのため)です。
- 2行目からはどこでも空行を含むことができます。
- 行内の数値データは1文字以上の空白で区切られます。ただし行頭と行末は空白であってはなりません。
- 実数データ要素は10進浮動小数点形式でなければなりません。ただしCとFortranでも一般的な指数形式は利用してかまいません。
- 全て1インデックスです。すべての行と列は1から数えます。
- 文字データは大文字でも小文字でも構いません(読み込みむ際は大文字と小文字を区別してはいけません)。

## 3. 行列向けMMファイル形式の仕様

ここでは行列向けの、基本となる2つのMatrix Market形式(座標形式と配列形式)について述べます。
すべての行列には2つの修飾子(型と対称)を付与します。
それぞれの値とその意味は表1と表2に示します。
次に、MM行列のための意味あるヘッダの組み合わせを示します。

```
%%MatrixMarket matrix coordinate real    general
%%MatrixMarket matrix coordinate real    symmetric
%%MatrixMarket matrix coordinate real    skew-symmetric

%%MatrixMarket matrix coordinate integer general
%%MatrixMarket matrix coordinate integer symmetric
%%MatrixMarket matrix coordinate integer skew-symmetric

%%MatrixMarket matrix coordinate complex general
%%MatrixMarket matrix coordinate complex symmetric
%%MatrixMarket matrix coordinate complex skew-symmetric


%%MatrixMarket matrix array      real    general
%%MatrixMarket matrix array      real    symmetric
%%MatrixMarket matrix array      real    skew-symmetric

%%MatrixMarket matrix array      integer general
%%MatrixMarket matrix array      integer symmetric
%%MatrixMarket matrix array      integer skew-symmetric

%%MatrixMarket matrix array      complex general
%%MatrixMarket matrix array      complex symmetric
%%MatrixMarket matrix array      complex skew-symmetric
```

```
%%MatrixMarket matrix coordinate complex Hermitian
%%MatrixMarket matrix array      complex Hermitian
```

```
%%MatrixMarket matrix coordinate pattern general
%%MatrixMarket matrix coordinate pattern symmetric
```

表1. **第1行列修飾子(型)** ... 型と、行列の各要素に使う値の数を定める

| 符号 | 説明 |
| --- | --- |
| Real | 実数行列です。行列要素は単精度浮動小数点数で表されます。 |
| Complex | 複素行列です。行列要素は2つの浮動小数で表され、1つ目は実数部、2つ目は虚数部です。 |
| Integer | 整数のみの行列です。行列要素は単精度整数で表されます。 |
| Pattern |  |

### 3.1 疎行列向けの座標形式

次のテンプレートでは、座標形式行列向けのMMファイルのデータセクションについて説明します。

```
M N L
I J A(I, J)
I J A(I, J)
  .
  .
  .
I J A(I, J)
```

最初の行は、行列の行数(M)、行列の列数(N)、要素数(L)の、きっかり3つの整数を含みます。
2つの整数と要素の値からなるきっかりL個の行が続きます。
最初の整数は要素の行インデックス(I)、次の整数は列インデックス(J)です。
インデックスは1インデックスです。つまり、行列の左上隅の要素インデックスは`A(1, 1)`となります。
その後ろが要素`A(I, J)`の値です。
要素の値の形式は最初の修飾子(型)によります。表1を参照してください。

ファイルの中で明示されない要素はゼロだと考えて下さい。ただし、対称である場合はその限りではありません。表2を参照してください。

表2. **第2行列修飾子(対称)** ... 行列の解釈の仕方(具体的な折り返し方)を定める

| 符号 | 説明 |
| --- | --- |
| General | 行列には対称特性がない、または対称ですが要素数の省略には使っていません。(すべての非正方行列は一般行列です。) |
| Symmetric | `A(I,J)=A(J,I)`となる正方行列です。ファイルは下三角部分のみを与えます。対称行列においては主対角より上の要素は自明です。 |
| Skew-symmetric | `A(I,J)=-A(J,I)`となる正方行列です。ファイルは主対角より下の要素のみを与えます。主対角の要素はゼロで、歪対称行列の主対角より上の要素は自明です。 |
| Hermitian |  |

### 3.2 密行列向けの配列形式
