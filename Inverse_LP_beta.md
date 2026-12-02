# 二項展開による逆連鎖分割の係数決定とベルヌーイ数漸化式の導出
(Determining the Coefficients of Inverse Linked Partitions by Binomial Expansion and a Derivation of the Bernoulli Recurrence)

- 著者：Masatoyo Matsuda
- 日付：2026/12/01

## 概要 (Abstract)
対称べき乗和 $S(a,b,n)=\sum_{k=1}^{n-1}k^a(n-k)^b$ について、偶数差の和 $S(a,a+c,n)$ を奇数差の和で表す逆連鎖分割の係数を、非対称核の対 $P(c)=k^c+(n-k)^c$ の二項展開と、奇数次の $P(j)$ の線形独立性だけから決定する。母関数、ベルヌーイ数、ベルヌーイ多項式の反転対称性は用いない。奇数次の二項展開から、 $P(1)$ の係数として定まる数列 $\beta$ と、その漸化式が得られる。逆連鎖分割のすべての係数は、二項係数と $\beta$ の積で表される（定理1）。偶数次の二項展開からは、 $\beta$ が満たす別の条件が得られる（命題1）。両者を合わせると、 $\beta$ はベルヌーイ数の古典的な漸化式を満たし、 $\beta_s=(-1)^sB_s$ と同定される（定理2）。得られる展開式は既知の逆連鎖分割 [Mat-IPR] と一致し、 $n=1$ ではベルヌーイ多項式の反転対称性と同値である。本稿は、これらの関係を二項展開だけから組み立てる導出を与える。

---

## 1. 序論 (Introduction)
対称べき乗和

$$S(a,b,n)=\sum_{k=1}^{n-1}k^a(n-k)^b \qquad (1)$$

は、和の順序の反転により $S(a,b,n)=S(b,a,n)$ を満たす。[Mat-PR] では、この対称性による折り返しを用いて、奇数差の和を偶数差の和で表すパリティ制限付き連鎖分割を構成した。[Mat-IPR] では、その逆方向として、偶数 $c$ について

$$\frac n2\,S(a,a+c,n)=\sum_{m=0}^{c/2}R^{(c)}_{2m+1}\,n^{c-2m}\,S(a,a+2m+1,n),\qquad R^{(c)}_{2m+1}=\frac1{c+1}\binom{c+1}{2m+1}B_{c-2m}$$

を逆連鎖分割と呼び、係数を母関数 $\frac t2\coth\frac t2$ により決定した。[Mat-IPR] の付録A では、ベルヌーイ多項式の反転対称性による別証も与えている。また [Mat-EC] では、 $P(c)$ の指数型母関数の分解と端点評価により、ベルヌーイ数の漸化式を、ベルヌーイ数の母関数を用いずに導いている。

本稿では、同じ逆連鎖分割を、母関数をまったく用いずに導く。用いるのは次の2つである。

1. $P(c)$ の二項展開（第3節の式 (7)）
2. 奇数次の $P(j)$ の線形独立性（補題1）

導出の流れは次のとおりである。

- 奇数次の二項展開から、偶数次の $P(c)$ を一段下の $P$ で表す関係式 (9) を得る。これを繰り返し代入すると、 $P(1)$ の係数として数列 $\beta$ が定まり、漸化式 (20) を満たす（第5節）。
- 逆連鎖分割のすべての係数は $\beta$ で表される（定理1、第6節）。
- 偶数次の二項展開から、 $\beta$ が満たす別の条件 (29) を得る（命題1、第7節）。
- 2つの条件を合わせると、ベルヌーイ数の漸化式と同じ形になり、 $\beta$ がベルヌーイ数と同定される（定理2、第8節）。

既存の結果との関係は第9節で述べる。第2節から第8節の導出は、第9節の内容に依存しない。

---

## 2. 定義と準備

### 2.1 記号
$k$ と $n$ を変数とする。第2節から第8節の恒等式は、断りのない限り $k$ と $n$ の多項式としての恒等式である。 $S(a,b,n)$ に移るときにだけ、 $k$ と $n$ に整数を代入する。

[Mat-EC] にならい、対称核と非対称核の対を

$$W=k(n-k),\qquad P(c)=k^c+(n-k)^c\quad(c\ge0) \qquad (2)$$

と定める。 $P(c)$ は $k$ と $n-k$ の入れ替えで不変であり、

$$P(0)=2,\qquad P(1)=n \qquad (3)$$

である。 $a\ge0$ を固定すると、 $k$ を $n-k$ に置き換えることにより

$$\sum_{k=1}^{n-1}W^aP(j)=2\,S(a,a+j,n) \qquad (4)$$

が成り立つ。したがって、 $P$ についての恒等式に $W^a$ を掛けて $k=1,\dots,n-1$ で和を取れば、 $S$ についての恒等式が得られる。以下では $P$ について示す。

### 2.2 線形独立性
$u=k/n$ とおき、 $p_j(u)=u^j+(1-u)^j$ と定める。

$$P(j)=n^j\,p_j(u) \qquad (5)$$

**補題1（線形独立性）**　 $j$ が奇数のとき、 $p_j(u)$ は $u$ について $j-1$ 次であり、最高次の係数は $j$ である。したがって、 $p_1,p_3,p_5,\dots$ は線形独立である。

*証明.*　 $j$ が奇数のとき、 $(1-u)^j$ の $u^j$ の項は $-u^j$ であり、 $u^j$ と打ち消し合う。 $u^{j-1}$ の係数は $\binom{j}{j-1}(-1)^{j-1}=j\ne0$ である。次数が互いに異なるので、線形独立である。∎

補題1は次の形で用いる。 $d$ を整数とし、 $j$ を奇数、 $x_j$ を定数とする。

$$\sum_{j}x_j\,n^{d-j}P(j)=n^d\sum_{j}x_j\,p_j(u)=0\ \Longrightarrow\ x_j=0\ (\text{すべての}\ j) \qquad (6)$$

すなわち、 $n^{d-j}P(j)$（ $j$ 奇数）の一次結合で表したとき、係数は一通りに定まる。

---

## 3. 二項展開による関係式

### 3.1 二項展開
二項定理より、

$$\begin{aligned}
(n-k)^c&=\sum_{r=0}^{c}(-1)^r\binom{c}{r}n^{c-r}k^r\\
k^c=\bigl(n-(n-k)\bigr)^c&=\sum_{r=0}^{c}(-1)^r\binom{c}{r}n^{c-r}(n-k)^r
\end{aligned}$$

である。2式を加えて、

$$P(c)=\sum_{r=0}^{c}(-1)^r\binom{c}{r}n^{c-r}P(r) \qquad (7)$$

を得る。式 (7) は次数 $c$ の偶奇によって異なる関係を与える。奇数次の場合を 3.2 節、偶数次の場合を 3.3 節で扱う。

### 3.2 奇数次の二項展開
$c$ を偶数とし、式 (7) の $c$ を $c+1$ に置き換える。 $r=c$ と $r=c+1$ の項を和から分けると、 $(-1)^c=1$ により

$$P(c+1)=\sum_{r=0}^{c-1}(-1)^r\binom{c+1}{r}n^{c+1-r}P(r)+(c+1)\,nP(c)-P(c+1)$$

となる。移項して、

$$(c+1)\,nP(c)=2P(c+1)-\sum_{r=0}^{c-1}(-1)^r\binom{c+1}{r}n^{c+1-r}P(r) \qquad (8)$$

両辺を $2(c+1)$ で割り、和の前に $\frac n2$ をくくり出す。

$$\frac n2P(c)=\frac{P(c+1)}{c+1}+\frac n2\cdot\frac1{c+1}\sum_{r=0}^{c-1}(-1)^{r+1}\binom{c+1}{r}n^{c-r}P(r)\qquad(c\ \text{偶数}) \qquad (9)$$

$c=0$ では和が空になり、

$$\frac n2P(0)=P(1) \qquad (10)$$

となる。これは式 (3) とも一致する。

式 (9) の和の各項は、 $r$ の偶奇により次のように扱う。

$$\begin{aligned}
r\ \text{偶数}:&\quad \frac n2\cdot n^{c-r}P(r)=n^{c-r}\cdot\frac n2P(r)\qquad\text{（式 (9) を}\ r\ \text{について用いて置き換える）}\\
r\ \text{奇数}:&\quad \frac n2\cdot n^{c-r}P(r)=\frac12\,n^{c-r+1}P(r)\qquad\text{（そのまま残す）}
\end{aligned} \qquad (11)$$

置き換えのたびに偶数の添字は小さくなり、有限回で式 (10) に至る。

式 (9) の右辺の各項を $n^pP(j)$ の形とみると、先頭の項は $p=0,\ j=c+1$、和の項は $p=c-r+1,\ j=r$ であり、いずれも

$$p+j=c+1 \qquad (12)$$

を満たす。式 (11) の置き換えでも式 (12) は保たれる。

### 3.3 偶数次の二項展開
$c\ge2$ を偶数とする。式 (7) で $r=c$ の項は $(-1)^c\binom ccP(c)=P(c)$ であり、左辺と打ち消し合う。したがって、

$$\sum_{r=0}^{c-1}(-1)^r\binom{c}{r}n^{c-r}P(r)=0\qquad(c\ge2,\ c\ \text{偶数}) \qquad (13)$$

である。式 (13) は 3.2 節では用いていない関係であり、第7節で用いる。

---

## 4. 計算例

### 4.1 $c=2$

$$\begin{aligned}
\frac n2P(2)&=\frac{P(3)}3+\frac13\Bigl[-\binom30n^2\cdot\frac n2P(0)+\binom31n\cdot\frac n2P(1)\Bigr]\\
&=\frac{P(3)}3+\frac13\Bigl[-\binom30+\frac12\binom31\Bigr]n^2P(1)\qquad\text{（式 (10)）}
\end{aligned}$$

$$\frac n2P(2)=\frac{P(3)}3+\frac16\,n^2P(1) \qquad (14)$$

### 4.2 $c=4$

$$\begin{aligned}
\frac n2P(4)&=\frac{P(5)}5+\frac15\Bigl[-\binom50n^4\cdot\tfrac n2P(0)+\binom51n^3\cdot\tfrac n2P(1)-\binom52n^2\cdot\tfrac n2P(2)+\binom53n\cdot\tfrac n2P(3)\Bigr]\\
&=\frac{P(5)}5+\frac15\Bigl[\frac12\binom53-\frac13\binom52\Bigr]n^2P(3)+\frac15\Bigl[-\binom50+\frac12\binom51-\frac16\binom52\Bigr]n^4P(1)\qquad\text{（式 (10)(14)）}
\end{aligned}$$

$$\frac n2P(4)=\frac{P(5)}5+\frac13\,n^2P(3)-\frac1{30}\,n^4P(1) \qquad (15)$$

### 4.3 $c=6$
式 (9) の偶数の項を式 (10)(14)(15) で置き換え、 $P(j)$ ごとにまとめる。

$$\begin{aligned}
n^2P(5):&\quad \frac17\Bigl[\frac12\binom75-\frac15\binom74\Bigr]=\frac12\\
n^4P(3):&\quad \frac17\Bigl[\frac12\binom73-\frac13\binom72-\frac13\binom74\Bigr]=-\frac16\\
n^6P(1):&\quad \frac17\Bigl[-\binom70+\frac12\binom71-\frac16\binom72+\frac1{30}\binom74\Bigr]=\frac1{42}
\end{aligned}$$

$$\frac n2P(6)=\frac{P(7)}7+\frac12\,n^2P(5)-\frac16\,n^4P(3)+\frac1{42}\,n^6P(1) \qquad (16)$$

### 4.4 係数の構造
式 (14)(15)(16) を $\frac1{c+1}$ と二項係数でくくり直すと、

$$\begin{aligned}
\frac n2P(2)&=\frac13\Bigl[\binom30P(3)+\binom32\cdot\frac16\,n^2P(1)\Bigr]\\
\frac n2P(4)&=\frac15\Bigl[\binom50P(5)+\binom52\cdot\frac16\,n^2P(3)+\binom54\cdot\Bigl(-\frac1{30}\Bigr)n^4P(1)\Bigr]\\
\frac n2P(6)&=\frac17\Bigl[\binom70P(7)+\binom72\cdot\frac16\,n^2P(5)+\binom74\cdot\Bigl(-\frac1{30}\Bigr)n^4P(3)+\binom76\cdot\frac1{42}\,n^6P(1)\Bigr]
\end{aligned}$$

となる。二項係数の後の数は $c$ によらず、 $n$ の指数だけで定まっている。これらの数は、各式の $P(1)$ の係数として現れる。第5節では $P(1)$ の係数を数列として定め、第6節でこの構造を一般の $c$ について示す。

---

## 5. 数列 $\beta$ と漸化式

### 5.1 定義
**偶数の $c\ge2$**　式 (9) の偶数の項を式 (11) により置き換え尽くすと、式 (12) により

$$\frac n2P(c)=\sum_{\substack{j\ \text{奇数}\\1\le j\le c+1}}x_j\,n^{c+1-j}P(j) \qquad (17)$$

の形になる。式 (6) により、係数 $x_j$ は一通りに定まる。 $P(c+1)$ は式 (9) の先頭の項からのみ生じるので、 $x_{c+1}=\frac1{c+1}$ である。 $P(1)$ の係数を $\beta_c$ とおく。

$$\frac n2P(c)=\frac{P(c+1)}{c+1}+\bigl(P(3),\dots,P(c-1)\ \text{の項}\bigr)+\beta_c\,n^cP(1)\qquad(c\ge2) \qquad (18)$$

**$c=0$ と奇数の $c$**　 $c=0$ では、式 (10) により $\beta_0=1$ とする。奇数の $r$ では、 $\frac n2P(r)=\frac12\,nP(r)$ がすでに式 (17) の形であり、式 (6) によりこれが唯一の表示である。そこで、 $P(1)$ の係数として $\beta_r$ を定める。以上により、

$$\beta_0=1,\qquad \beta_1=\frac12,\qquad \beta_3=\beta_5=\cdots=0 \qquad (19)$$

である。式 (14)(15)(16) から、 $\beta_2=\frac16$、 $\beta_4=-\frac1{30}$、 $\beta_6=\frac1{42}$ である。

### 5.2 漸化式
$c\ge2$ を偶数とし、式 (9) の右辺の各項から $n^cP(1)$ の係数を取り出す。式 (11) と式 (18)(19) により、

$$\begin{aligned}
r=1:&\quad \frac1{c+1}\binom{c+1}{1}n^{c-1}\cdot\frac n2P(1)\ \to\ \frac1{c+1}\binom{c+1}{1}\beta_1\\
r\ \text{偶数}:&\quad -\frac1{c+1}\binom{c+1}{r}n^{c-r}\cdot\frac n2P(r)\ \to\ -\frac1{c+1}\binom{c+1}{r}\beta_r\\
r\ \text{奇数}\ (r\ge3):&\quad \frac1{c+1}\binom{c+1}{r}n^{c-r}\cdot\frac n2P(r)\ \to\ 0=\frac1{c+1}\binom{c+1}{r}\beta_r
\end{aligned}$$

となる。いずれの $r$ からも $\frac1{c+1}(-1)^{r+1}\binom{c+1}{r}\beta_r$ が生じるので、

$$\beta_c=\frac1{c+1}\sum_{r=0}^{c-1}(-1)^{r+1}\binom{c+1}{r}\beta_r\qquad(c\ \text{偶数},\ c\ge2) \qquad (20)$$

を得る。右辺は $c$ より小さい添字の $\beta$ だけを含むので、式 (19) から順に $\beta$ が定まる。

$$\beta_2=\frac16,\quad \beta_4=-\frac1{30},\quad \beta_6=\frac1{42},\quad \beta_8=-\frac1{30},\quad \beta_{10}=\frac5{66},\quad \beta_{12}=-\frac{691}{2730} \qquad (21)$$

### 5.3 同値な形
式 (20) の両辺に $c+1=\binom{c+1}{c}$ を掛けて移項し、 $(-1)^c=1$ を用いると、

$$\sum_{r=0}^{c}(-1)^r\binom{c+1}{r}\beta_r=0\qquad(c\ \text{偶数},\ c\ge2) \qquad (22)$$

となる。式 (19) により、奇数の項は $r=1$ だけが残る。

$$\sum_{\substack{r\ \text{偶数}\\0\le r\le c}}\binom{c+1}{r}\beta_r=\binom{c+1}{1}\beta_1\qquad(c\ \text{偶数},\ c\ge2) \qquad (23)$$

### 5.4 経路の和としての表示
式 (20) の右辺の $\beta_r$ を、式 (20) によりさらに展開する。 $\beta_4$ の場合、

$$\begin{aligned}
\beta_4&=\frac15\Bigl[-\binom50\beta_0+\binom51\beta_1-\binom52\beta_2\Bigr]\\
&=-\frac15\binom50+\frac12\cdot\frac15\binom51+\frac15\cdot\frac13\binom52\binom30-\frac12\cdot\frac15\cdot\frac13\binom52\binom31\\
&=-\frac15+\frac12+\frac23-1=-\frac1{30}
\end{aligned}$$

である。各項は、添字 $c$ から偶数の添字を順に下りる経路に対応する。経路は途中の偶数を飛ばしてもよく（第1項は $4$ から $0$ へ直接下りる）、 $\beta_1$ または $\beta_0$ で終わる。

---

## 6. 逆連鎖分割の係数

**定理1**　 $c\ge0$ を偶数とする。

$$\frac n2P(c)=\frac1{c+1}\sum_{m=0}^{c/2}\binom{c+1}{2m}\beta_{2m}\,n^{2m}\,P(c+1-2m) \qquad (24)$$

*証明.*　 $c$ についての帰納法による。 $c=0$ では、右辺は $\binom10\beta_0P(1)=P(1)$ であり、式 (10) と一致する。

$c\ge2$ とし、 $c$ より小さい偶数について式 (24) を仮定する。式 (9) の偶数の項に仮定を代入すると、奇数次の $P(j)$ だけが残る。奇数 $r$ の項は $P(r)$ のまま残るので、 $P(j)$ に寄与する奇数の項は $r=j$ だけである。

先頭の項 $\frac{P(c+1)}{c+1}$ は、式 (24) の $m=0$ の項 $\frac1{c+1}\binom{c+1}{0}\beta_0P(c+1)$ に等しい。

$j$ を $1\le j\le c-1$ の奇数とし、 $2m=c+1-j$ とおく。 $n^{2m}P(j)$ の係数は、次の2種類の項から生じる。

$r=j$ の項：

$$\frac n2\cdot\frac1{c+1}\binom{c+1}{j}n^{c-j}P(j)=\frac1{c+1}\binom{c+1}{j}\beta_1\,n^{2m}P(j) \qquad (25)$$

$r=j-1+2q$（ $q=0,1,\dots,m-1$ ）の項：仮定 (24) を $r$ について用いると、 $r+1-2q=j$、 $c-r+2q=2m$ により

$$-\frac1{c+1}\binom{c+1}{r}n^{c-r}\cdot\frac n2P(r)\ \to\ -\frac1{c+1}\binom{c+1}{r}\frac1{r+1}\binom{r+1}{2q}\beta_{2q}\,n^{2m}P(j) \qquad (26)$$

となる。 $c+1-r=2m+1-2q$ を用いて二項係数の積を整理すると、

$$\begin{aligned}
\binom{c+1}{r}\frac1{r+1}\binom{r+1}{2q}&=\frac{(c+1)!}{r!\,(c+1-r)!}\cdot\frac{r!}{(2q)!\,j!}
=\frac{(c+1)!}{j!\,(2m)!}\cdot\frac{(2m)!}{(2q)!\,(2m+1-2q)!}\\
&=\binom{c+1}{j}\cdot\frac1{2m+1}\binom{2m+1}{2q}
\end{aligned} \qquad (27)$$

である。また、式 (20) で $c=2m$ とし、式 (19) を用いると、

$$\beta_{2m}=\frac1{2m+1}\Bigl[\binom{2m+1}{1}\beta_1-\sum_{q=0}^{m-1}\binom{2m+1}{2q}\beta_{2q}\Bigr] \qquad (28)$$

である。式 (25)(26) を加え、式 (27)(28) を用いると、 $n^{2m}P(j)$ の係数は

$$\frac1{c+1}\binom{c+1}{j}\cdot\frac1{2m+1}\Bigl[\binom{2m+1}{1}\beta_1-\sum_{q=0}^{m-1}\binom{2m+1}{2q}\beta_{2q}\Bigr]=\frac1{c+1}\binom{c+1}{j}\beta_{2m}=\frac1{c+1}\binom{c+1}{2m}\beta_{2m}$$

となり、式 (24) の $n^{2m}P(j)$ の係数と一致する。∎

**注**　一般の $P(j)$ の係数は、式 (28) を通して $P(1)$ の係数と同じ漸化式 (20) に帰着する。4.4 節で二項係数の後の数が $c$ によらなかったのは、このためである。

---

## 7. 偶数次の二項展開から得られる条件

**命題1**　 $N\ge2$ を偶数とする。

$$\sum_{\substack{s\ \text{偶数}\\0\le s<N}}\binom{N}{s}\beta_s=\binom{N}{1}\beta_1 \qquad (29)$$

*証明.*　偶数 $c\ge2$ について、式 (13) の偶数の項に式 (24) を代入すると、奇数次の $P(j)$ だけが残る。 $j$ を奇数とし、 $c-j=2m+1$ とおく。 $n^{2m+1}P(j)$ の係数は、次の2種類の項から生じる。

$r=j$ の項：

$$(-1)^j\binom{c}{j}n^{c-j}P(j)=-\binom{c}{j}n^{2m+1}P(j) \qquad (30)$$

$r=j-1+2q$（ $q=0,1,\dots,m$ ）の項：式 (24) を $r$ について用いると、

$$\binom{c}{r}n^{c-r}P(r)=2\binom{c}{r}n^{c-r-1}\cdot\frac n2P(r)\ \to\ 2\binom{c}{r}\frac1{r+1}\binom{r+1}{2q}\beta_{2q}\,n^{2m+1}P(j) \qquad (31)$$

となる。式 (27) と同様に、 $c-r=2m+2-2q$ により

$$\binom{c}{r}\frac1{r+1}\binom{r+1}{2q}=\frac{c!}{j!\,(2q)!\,(2m+2-2q)!}=\binom{c}{j}\cdot\frac1{2m+2}\binom{2m+2}{2q} \qquad (32)$$

である。式 (13) の左辺は $n^{c-j}P(j)$（ $j$ 奇数）の一次結合であり、 $0$ に等しいので、式 (6) により各係数は $0$ である。式 (30)(31)(32) より、

$$-\binom{c}{j}+\frac2{2m+2}\binom{c}{j}\sum_{q=0}^{m}\binom{2m+2}{2q}\beta_{2q}=0$$

すなわち

$$\sum_{q=0}^{m}\binom{2m+2}{2q}\beta_{2q}=\frac{2m+2}2=\binom{2m+2}{1}\beta_1$$

を得る。 $N=2m+2$ とおくと式 (29) である。 $c=N$、 $j=1$ と選べば、すべての偶数 $N\ge2$ が得られる。∎

---

## 8. ベルヌーイ数との同定

### 8.1 2つの条件の統合
式 (23) で $N=c+1$ とおくと、奇数 $N\ge3$ について式 (29) と同じ形になる。したがって、

$$\sum_{\substack{s\ \text{偶数}\\0\le s<N}}\binom{N}{s}\beta_s=\binom{N}{1}\beta_1\qquad(N\ge2) \qquad (33)$$

が成り立つ。 $N$ が奇数の場合は奇数次の二項展開（式 (9) から式 (23)）、 $N$ が偶数の場合は偶数次の二項展開（式 (13) から式 (29)）による。

式 (19) により、 $3$ 以上の奇数番の $\beta$ は $0$ である。これを用いて奇数の項を和に戻すと、式 (33) は

$$\sum_{s=0}^{N-1}(-1)^s\binom{N}{s}\beta_s=0\qquad(N\ge2) \qquad (34)$$

と同値である。

### 8.2 同定
ベルヌーイ数 $B_s$ を、次の漸化式で定める。この定義は、母関数 $\frac{t}{e^t-1}$ による定義と同値である [DLMF, §24.5]。

$$B_0=1,\qquad \sum_{s=0}^{N-1}\binom{N}{s}B_s=0\qquad(N\ge2) \qquad (35)$$

式 (35) で $s=N-1$ の項の係数は $\binom{N}{N-1}=N\ne0$ であるから、式 (35) はすべての $B_s$ を一通りに定める。

**定理2**　すべての $s\ge0$ について、

$$B_s=(-1)^s\beta_s \qquad (36)$$

である。特に、 $\beta_{2m}=B_{2m}$、 $\beta_1=-B_1=\frac12$、 $B_3=B_5=\cdots=0$ である。

*証明.*　式 (34) と式 (35) は、 $(-1)^s\beta_s$ と $B_s$ について同じ漸化式であり、初期値も $\beta_0=B_0=1$ で一致する。式 (35) は解を一通りに定めるので、式 (36) が成り立つ。∎

**注1（2つの条件の役割）**　 $\beta$ の奇数番は式 (19) により定義の段階で定まっている。式 (35) を偶数 $N$ について用いると、奇数番の $B_{N-1}$ が定まる。したがって、 $B_3=B_5=\cdots=0$ を式 (35) から得るには、偶数 $N$ の条件 (29)、すなわち偶数次の二項展開が必要である。奇数 $N$ について式 (35) を用いて偶数番の $B_{N-1}$ を定める式にも $B_3,B_5,\dots$ が含まれるので、偶数番の同定にもこの条件が用いられる。

**注2（ $B_1$ の符号）**　 $\beta_1=\frac12$ は、式 (9) で $\frac n2$ をくくり出したときの係数である。 $\beta_s$ は、 $B_1=+\frac12$ とする流儀のベルヌーイ数 $B^+_s=B_s(1)$ に一致する。実際、式 (33) の両辺に $\binom N1\beta_1$ を加え、式 (19) を用いると、

$$\sum_{s=0}^{N-1}\binom{N}{s}\beta_s=N\qquad(N\ge2)$$

となり、これは $B^+_s$ の漸化式である。

### 8.3 逆連鎖分割
定理2を定理1に代入すると、偶数 $c\ge0$ について

$$\frac n2P(c)=\frac1{c+1}\sum_{m=0}^{c/2}\binom{c+1}{2m}B_{2m}\,n^{2m}\,P(c+1-2m) \qquad (37)$$

を得る。 $m$ を $\frac c2-m$ に置き換え、 $\binom{c+1}{c-2m}=\binom{c+1}{2m+1}$ を用いると、

$$\frac n2P(c)=\sum_{m=0}^{c/2}\frac1{c+1}\binom{c+1}{2m+1}B_{c-2m}\,n^{c-2m}P(2m+1) \qquad (38)$$

となる。式 (4) により、対称べき乗和について

$$\frac n2\,S(a,a+c,n)=\sum_{m=0}^{c/2}\frac1{c+1}\binom{c+1}{2m+1}B_{c-2m}\,n^{c-2m}\,S(a,a+2m+1,n) \qquad (39)$$

が成り立つ。これは [Mat-IPR] の逆連鎖分割（ $L_c=\frac12$ ）と一致する。

---

## 9. 既存の結果との関係

本節の内容は、第2節から第8節の導出には用いない。

### 9.1 ベルヌーイ多項式の反転対称性
ベルヌーイ多項式を $B_N(x)=\sum_{s=0}^{N}\binom NsB_s\,x^{N-s}$ と定める。式 (37) は $k$ と $n$ について $c+1$ 次の同次式であるから、式 (5) により $n=1$ の場合と同値である。 $N=c+1$ とおき、 $n=1$ の式 (37) に $N$ を掛けると、

$$\frac N2\,p_c(u)=\sum_{\substack{s\ \text{偶数}\\0\le s\le c}}\binom{N}{s}B_s\,p_{N-s}(u) \qquad (40)$$

となる。一方、 $B_N(u)+B_N(1-u)=\sum_{s=0}^{N}\binom NsB_s\,p_{N-s}(u)$ において、 $s=1$ の項は $-\frac N2\,p_c(u)$ であり、 $3$ 以上の奇数 $s$ の項は $B_s=0$ により消える。したがって、式 (40) は

$$B_N(1-u)=-B_N(u)\qquad(N\ \text{奇数}) \qquad (41)$$

と同値である。式 (41) はベルヌーイ多項式の反転対称性 $B_N(1-x)=(-1)^NB_N(x)$ [DLMF, §24.4] の $N$ 奇数の場合であり、通常は母関数 $\frac{te^{xt}}{e^t-1}$ を用いて示される。[Mat-IPR] の付録A は、この関係を用いた証明を与えている。本稿の定理1・命題1・定理2は、式 (41) とベルヌーイ数の母関数を仮定せずに、同じ内容を二項展開 (7) と補題1から導くものである。

### 9.2 ベルヌーイ数の漸化式の導出
ベルヌーイ数の漸化式 (35) には、べき乗和の望遠鏡和による導出をはじめ、複数の導出が知られている [Gel19]。[Mat-EC] の第5節は、 $P(c)$ の指数型母関数の分解から $\coth$ 型の展開を得て、その端点評価から漸化式を導いている。本稿の導出は、 $P(c)$ の指数型母関数も用いず、奇数次と偶数次の二項展開 (9)(13) から、それぞれ式 (23) と式 (29) を得て、両者を合わせて式 (34) とする点で異なる。

---

## 10. 結論

1. 逆連鎖分割の係数を、非対称核の対 $P(c)$ の二項展開 (7) と、奇数次の $P(j)$ の線形独立性（補題1）から決定した。母関数、ベルヌーイ数、ベルヌーイ多項式の反転対称性は用いていない。
2. $P(1)$ の係数として定まる数列 $\beta$ は漸化式 (20) を満たし、逆連鎖分割のすべての係数は $\frac1{c+1}\binom{c+1}{2m}\beta_{2m}$ で表される（定理1）。
3. 奇数次の二項展開から式 (23)、偶数次の二項展開から式 (29) が得られ、合わせると漸化式 (34) となる。これにより $\beta_s=(-1)^sB_s$ と同定される（定理2）。
4. 3 以上の奇数番のベルヌーイ数が $0$ であることの同定には、偶数次の二項展開から得られる条件 (29) が用いられる。
5. 得られた展開式 (39) は [Mat-IPR] の逆連鎖分割と一致し、 $n=1$ では反転対称性 (41) と同値である。

---

## 参考文献
- [Mat-PR] M. Matsuda, 多項式差分のパリティ制限付き連鎖分割：対称べき乗和からジェノッキ数へ, 2026/2/26（parity_restricted_linked_partitions.md）.
- [Mat-EC] M. Matsuda, 対称べき乗和の項別恒等式と端点・中心評価：連鎖分割の境界条件の統一とベルヌーイ数漸化式の導出, 2026/10/30（下書き, endpoint_center_evaluation_symmetric_power_sums.md）.
- [Mat-IPR] M. Matsuda, 偶数差から奇数差への逆連鎖分割：パリティ制限付き分割によるベルヌーイ数の組合せ表示, 2026/11/01（下書き, inverse_parity_restricted_linked_partitions.md）.
- [DLMF] NIST Digital Library of Mathematical Functions, Chapter 24: Bernoulli and Euler Polynomials, https://dlmf.nist.gov/24.
- [Gel19] J. Gélinas, Definitions, notations and proofs for Bernoulli numbers, arXiv:1901.04096, 2019.

---

## 付録A 数値検証

有理数演算により、式 (24)（ $c\le30$、 $2\le n\le8$、 $0\le k\le n$ ）、式 (33)（ $N\le60$ ）、式 (34)（ $N\le60$ ）を確認した。また、 $\beta_s$ と sympy のベルヌーイ数を $s\le60$ で照合し、式 (36) を確認した。

```python
from fractions import Fraction as F
from math import comb
from functools import lru_cache
import sympy as sp

@lru_cache(None)
def beta(c):
    """式 (19) と式 (20) で β を定める"""
    if c == 0: return F(1)
    if c == 1: return F(1, 2)
    if c % 2: return F(0)
    return F(1, c + 1) * sum((-1) ** (r + 1) * comb(c + 1, r) * beta(r) for r in range(c))

def P(c, k, n): return F(k) ** c + F(n - k) ** c

# 式 (24)
ok1 = all(F(n, 2) * P(c, k, n) ==
          F(1, c + 1) * sum(comb(c + 1, 2 * m) * beta(2 * m) * F(n) ** (2 * m) * P(c + 1 - 2 * m, k, n)
                            for m in range(c // 2 + 1))
          for c in range(0, 31, 2) for n in range(2, 9) for k in range(0, n + 1))
# 式 (33)
ok2 = all(sum(comb(N, s) * beta(s) for s in range(0, N, 2)) == comb(N, 1) * beta(1) for N in range(2, 61))
# 式 (34)
ok3 = all(sum(comb(N, s) * (-1) ** s * beta(s) for s in range(N)) == 0 for N in range(2, 61))
# 式 (36)：sympy の B_1 の流儀によらないよう、s = 1 は別に確認する
ok4 = all(F(str(sp.bernoulli(s))) == (-1) ** s * beta(s) for s in range(0, 61) if s != 1) and beta(1) == F(1, 2)
print(ok1, ok2, ok3, ok4)   # True True True True
```
