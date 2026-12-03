# 多項式差分における連結分割の理論：離散和の解析接続とモノドロミー
(Theory of Linked Partitions in Polynomial Differences: Analytic Continuation and Monodromy of Discrete Sums)

**著者**: 松田 正豊 (Masatoyo Matsuda)
**日付**: 2026年2月19日（2026年12月2日改訂）

## アブストラクト (Abstract)
有限和 $S(a,b,n)=\sum_{k=1}^{n-1}k^a(n-k)^b$ を、項数を決める $n$ と指数 $a$ について複素数へ延ばす。第一に、 $a,b$ が非負整数のとき、オイラー・マクローリンの和公式により $S$ が $n$ の多項式として閉じた形に書けることを、和の上限を明示して示す。第二に、 $a=b=-1$ のとき $S(-1,-1,n)=\frac2n(\psi(n)+\gamma)$ となり、この接続が差分方程式と増大条件で一意に定まること、およびその零点がすべて実数で単純であり、 $n=1$ と各区間 $(-m-1,-m)$ に1個ずつあることを証明する。第三に、 $b$ を非負整数とし、フルヴィッツ・ゼータ関数を用いて $S(a,b,n)$ を $a\in\mathbb C$ 、 $n\in\mathbb C\setminus(-\infty,0]$ の解析関数 $F_b(a,n)$ に延ばし、その一意性を示す。 $F_b$ の零点を $a$ の関数として追うとき、非退化な重根の周りの周回で2つの零点が入れ替わること（局所的なモノドロミー）を補題として示し、 $b=1$ では $a_{\ast}\approx6.0513$ にそのような分岐点があることを数値計算で確認する。分岐点の存在の精度保証つき証明と、モノドロミー群の決定は今後の課題である。

---

## 1. 序論 (Introduction)
次の有限和を考える。

$$S(a, b, n) = \sum_{k=1}^{n-1} k^a (n-k)^b \qquad (1)$$

$n\ge2$ が整数なら、 $a,b$ が任意の複素数でも (1) は意味を持つ（ $k^a=e^{a\log k}$ ）。一方、 $n$ が整数でなければ、和の項数 $n-1$ が意味を持たないので、 $n$ についての延長には別の定義が要る。本稿では、次の3つの場合を扱う。

| 節 | 指数 | $n$ の延長 | 結果の種類 |
|:--|:--|:--|:--|
| 2 | $a,b$ 非負整数 | 多項式 | 定理（既知の事実の整理） |
| 4 | $a=b=-1$ | ディガンマ関数 | 定理（零点の完全な記述） |
| 5 | $a$ 複素数、 $b$ 非負整数 | フルヴィッツ・ゼータ関数 | 補題（証明つき）と数値的結果 |

第3節では、零点の呼び名を定める。第6節で、 $a,b$ がともに非整数の場合について補足する。

旧版（2026年2月19日）では、零点を「相転移点」、極を「系の崩壊」とする物理的な解釈を述べ、モノドロミーの存在を「証明した」としていた。前者は数学的な定義を持たない解釈であり、後者には証明に当たる記述がなかった。改訂版では、証明した命題と数値で観察した事実を区別して述べる。

---

## 2. 非負整数の指数：オイラー・マクローリン展開
$a,b$ を非負整数、 $f(x)=x^a(n-x)^b$ とする。対応する積分は、ベータ関数 $B(z,w)$ を用いて

$$I(a, b, n) = \int_{0}^{n} x^a (n-x)^b dx = n^{a+b+1} B(a+1, b+1) \qquad (2)$$

である。 $f$ は $a+b$ 次の多項式なので、オイラー・マクローリンの和公式は剰余項なしで成り立ち、

$$S(a, b, n) = I(a, b, n) - \frac{f(0) + f(n)}{2} + \sum_{j=1}^{\lfloor (a+b+1)/2\rfloor} \frac{B_{2j}}{(2j)!} \Bigl( f^{(2j-1)}(n) - f^{(2j-1)}(0) \Bigr) \qquad (3)$$

となる。ここで $B_{2j}$ はベルヌーイ数である。 $2j-1>a+b$ では $f^{(2j-1)}=0$ なので、和の上限は $\lfloor\frac{a+b+1}2\rfloor$ で足りる。 $a,b\ge1$ なら $f(0)=f(n)=0$ で、

$$S(a, b, n) = n^{a+b+1} B(a+1, b+1) + \sum_{j=1}^{\lfloor (a+b+1)/2\rfloor} \frac{B_{2j}}{(2j)!} \Bigl( f^{(2j-1)}(n) - f^{(2j-1)}(0) \Bigr) \qquad (4)$$

である。

**注意（旧版の上限の誤り）.**　旧版では上限を $\lfloor\frac{\max(a,b)+1}2\rfloor$ としていたが、これでは足りない場合がある。例えば $a=b=3$ では $f^{(5)}(x)=-720x+360n$ で、 $f^{(5)}(n)-f^{(5)}(0)=-720n\ne0$ なので、 $j=3$ の項が必要である（ $n=7$ で直接の和と照合した）。

**例.**　 $a=b=1$ では $f'(x)=n-2x$ 、 $B_2=\frac16$ で、

$$S(1,1,n)=\frac{n^3}6-\frac n6 \qquad (5)$$

である（ $n=3$ で $1\cdot2+2\cdot1=4$ ）。

(3) の右辺は $n$ の多項式なので、 $n$ を複素数としても意味を持つ。整数点の値だけでは一般の解析関数は一つに決まらないが（ $\sin\pi n$ を足しても整数点の値は変わらない）、多項式に限れば、無限個の点での値で一つに決まる。本稿では、 $a,b$ が非負整数の場合の $n$ への延長は、この多項式を指す。

$a$ または $b$ が非整数のとき、 $f^{(2j-1)}(x)$ は $x=0$ または $x=n$ で発散しうるので、(3) はそのままでは成り立たない。この場合は第5節・第6節で扱う。

---

## 3. 均衡点（零点）
$S(a,b,n)$ を $n$ の関数として延ばしたとき、 $S=0$ となる $n$ を均衡点と呼ぶ。これは零点の呼び名であって、それ以上の意味は持たせない。

$a,b\ge1$ が整数なら、(3) で $n=1$ とおくと $f(0)+f(1)=0$ で、 $n=1$ は常に均衡点である（空和に当たる）。この零点は $a,b$ によらないので、以下では「自明な均衡点」と呼び、第5節では取り除いて考える。

---

## 4. $a=b=-1$ の場合
部分分数分解

$$\frac{1}{k(n-k)} = \frac{1}{n} \left( \frac{1}{k} + \frac{1}{n-k} \right) \qquad (6)$$

により、整数 $n\ge2$ で

$$S(-1, -1, n) = \frac{2}{n} H_{n-1},\qquad H_{n-1}=\sum_{k=1}^{n-1}\frac1k \qquad (7)$$

となる。ディガンマ関数 $\psi(z)=\frac{d}{dz}\log\Gamma(z)$ とオイラー・マスケローニ定数 $\gamma$ を用いると、 $H_{n-1}=\psi(n)+\gamma$ なので、

$$S(-1, -1, n) = \frac{2}{n} \bigl( \psi(n) + \gamma \bigr) \qquad (8)$$

を $n\in\mathbb C$ への延長とする。

**命題1（延長の一意性）.**　 $D=\mathbb C\setminus(-\infty,0]$ 上の正則関数 $g$ が

$$g(1)=0,\qquad g(n+1)-g(n)=\frac1n\quad(n\in D),\qquad \lim_{x\to+\infty}\bigl(g(x)-\log x\bigr)\ \text{が存在する} \qquad (9)$$

を満たせば、 $g(n)=\psi(n)+\gamma$ である。

*証明.*　 $\psi(n)+\gamma$ は (9) を満たす（ $\psi(1)=-\gamma$ 、 $\psi(n+1)=\psi(n)+\frac1n$ 、 $\psi(x)-\log x\to0$ ）。 $p=g-\psi-\gamma$ とおくと、 $n\in D$ なら $n+1\in D$ であり、 $p(n+1)=p(n)$ である。 $x>0$ では $p$ は周期 $1$ の関数で、 $x\to+\infty$ で極限を持つから、 $(0,\infty)$ 上で定数である。 $D$ は連結なので、一致の定理により $p$ は $D$ 上で定数で、 $p(1)=0$ から $p\equiv0$ である。∎

**命題2（極と零点）.**　(8) の関数について、次が成り立つ。

1. $n=0$ は2位の極、 $n=-1,-2,\dots$ は1位の極である。
2. 零点はすべて実数で単純である。 $n=1$ と、各区間 $(-m-1,-m)$ （ $m=0,1,2,\dots$ ）に1個ずつあり、それ以外にはない。

*証明.*　展開

$$\psi(z)=-\gamma+\sum_{k\ge0}\left(\frac1{k+1}-\frac1{k+z}\right) \qquad (10)$$

を用いる。

1. $\psi$ は各 $z=-m$ で1位の極を持つ。 $n=0$ の近くでは $\psi(n)+\gamma=-\frac1n+O(n)$ なので、 $\frac2n$ と合わせて2位の極になる。 $n=-m$ （ $m\ge1$ ）では $\frac2n\ne0$ なので1位の極である。
2. $z=x+iy$ 、 $y\ne0$ とすると、(10) より
   $$\mathrm{Im}\ \psi(z)=\sum_{k\ge0}\frac{y}{(x+k)^2+y^2}\ne0 \qquad (11)$$
   なので、 $\psi(z)=-\gamma$ （実数）とはならない。よって零点は実数である。実軸上では $\psi'(x)=\sum_{k\ge0}\frac1{(x+k)^2}>0$ なので、 $\psi$ は $(0,\infty)$ と各区間 $(-m-1,-m)$ で $-\infty$ から $+\infty$ へ狭義に増加する。したがって $\psi=-\gamma$ の解は各区間にちょうど1個あり、 $(0,\infty)$ では $\psi(1)=-\gamma$ より $n=1$ である。 $\psi'\ne0$ より零点は単純である。 $\frac2n$ は零点を持たない。∎

$n=1$ は第3節の自明な均衡点に当たる（ $H_0=0$ ）。なお、 $a=b=-1$ は固定された1点なので、パラメータを動かす議論（第5節）はこの場合には現れない。

---

## 5. $a$ を複素数とする場合とモノドロミー

### 5.1 関数の定義
$s\in\mathbb C$ 、 $n\in D=\mathbb C\setminus(-\infty,0]$ に対して

$$G(s,n)=\zeta(-s)-\zeta(-s,n) \qquad (12)$$

と定める。 $\zeta(s,n)=\sum_{k\ge0}(n+k)^{-s}$ はフルヴィッツ・ゼータ関数（主枝のべき）で、 $s\ne1$ と $n\in D$ で正則である。整数 $n\ge2$ では

$$G(s,n)=\sum_{k\ge1}k^s-\sum_{k\ge0}(n+k)^s=\sum_{k=1}^{n-1}k^s \qquad (13)$$

である（ $\mathrm{Re}\ s<-1$ で成り立ち、一致の定理で一般の $s$ に及ぶ）。 $\zeta(-s)$ と $\zeta(-s,n)$ は $s=-1$ で同じ主要部 $\frac1{-s-1}$ を持つので、 $G(s,n)$ は $s$ について整関数である（ $s=-1$ では $G(-1,n)=\psi(n)+\gamma$ となり、第4節と一致する）。

$b$ を非負整数とし、 $(n-k)^b$ を二項展開して

$$F_b(a,n)=\sum_{j=0}^{b}\binom bj(-1)^jn^{b-j}G(a+j,n) \qquad (14)$$

と定める。 $F_b$ は $a\in\mathbb C$ 、 $n\in D$ で正則で、(13) により整数 $n\ge2$ で $F_b(a,n)=S(a,b,n)$ である。 $a$ も非負整数なら、 $F_b$ は第2節の多項式に一致する。

### 5.2 延長の一意性
$s\ne-1$ と $J\ge\frac{\mathrm{Re}\ s+1}2$ に対して

$$Q_J(s,n)=\frac{n^{s+1}}{s+1}-\frac{n^s}2+\sum_{j=1}^{J}\frac{B_{2j}}{2j}\binom{s}{2j-1}n^{s-2j+1} \qquad (15)$$

とおく。フルヴィッツ・ゼータ関数の漸近展開 [DLMF, 25.11.43] より、 $x\to+\infty$ で $G(s,x)-Q_J(s,x)\to\zeta(-s)$ である。

**命題3.**　 $s\ne-1$ を固定する。 $D$ 上の正則関数 $g$ が

$$g(1)=0,\qquad g(n+1)-g(n)=n^s\quad(n\in D),\qquad \lim_{x\to+\infty}\bigl(g(x)-Q_J(s,x)\bigr)\ \text{が存在する} \qquad (16)$$

を満たせば、 $g(n)=G(s,n)$ である。

*証明.*　 $G(s,\cdot)$ は (16) を満たす（ $G(s,1)=\zeta(-s)-\zeta(-s,1)=0$ 、 $\zeta(-s,n)-\zeta(-s,n+1)=n^s$ ）。あとは命題1の証明と同じく、差 $p=g-G$ が周期 $1$ で $x\to+\infty$ で極限を持つことから $p\equiv0$ となる。∎

したがって、(14) の $F_b$ は「(1) を整数 $n$ で再現し、(16) の差分方程式と増大条件を各項で満たす延長」として一つに定まる。

### 5.3 自明な零点の除去
$G(s,1)=0$ がすべての $s$ で成り立つので、 $F_b(a,1)=0$ がすべての $a$ で成り立つ（第3節の自明な均衡点）。そこで

$$H(a,n)=\frac{F_b(a,n)}{n-1} \qquad (17)$$

とおく（ $n=1$ は除去可能な特異点）。以下、 $H$ の零点を考える。これを除かないと、 $n=1$ と他の零点の交差を分岐と取り違える。

### 5.4 分岐点と局所的なモノドロミー
$H(a_0,n_0)=0$ かつ $\partial_nH(a_0,n_0)\ne0$ なら、陰関数定理により、零点は $a_0$ の近くで $a$ の正則関数 $n_0(a)$ として表され、 $a$ が小さな閉曲線を一周すると元に戻る。零点が入れ替わりうるのは、

$$H(a_{\ast},n_{\ast})=0,\qquad \partial_nH(a_{\ast},n_{\ast})=0 \qquad (18)$$

を満たす点（重根）の近くだけである。

**補題4（非退化な重根での入れ替わり）.**　(18) に加えて

$$\partial_n^2H(a_{\ast},n_{\ast})\ne0,\qquad \partial_aH(a_{\ast},n_{\ast})\ne0 \qquad (19)$$

とする。このとき、 $a_{\ast}$ の十分小さな近傍では、 $H(a,\cdot)=0$ の $n_{\ast}$ 付近の解はちょうど2個で、

$$n=n_{\ast}\pm\sqrt{-\frac{2\partial_aH(a_{\ast},n_{\ast})}{\partial_n^2H(a_{\ast},n_{\ast})}(a-a_{\ast})}+O(a-a_{\ast}) \qquad (20)$$

と表される。 $a$ が $a_{\ast}$ の周りの小さな円を一周すると、この2つの解は入れ替わる。

*証明.*　 $\partial_aH\ne0$ より、陰関数定理で $H=0$ を $n_{\ast}$ の近くで $a=a_{\ast}+\varphi(n)$ と解ける（ $\varphi$ は正則、 $\varphi(n_{\ast})=0$ ）。 $H(a_{\ast}+\varphi(n),n)=0$ を $n$ で微分すると $\partial_nH+\partial_aH\varphi'=0$ で、(18) より $\varphi'(n_{\ast})=0$ である。もう一度微分して $n=n_{\ast}$ とおくと $\varphi''(n_{\ast})=-\partial_n^2H/\partial_aH\ne0$ である。よって $\varphi(n)=(n-n_{\ast})^2u(n)$ 、 $u(n_{\ast})=\frac12\varphi''(n_{\ast})\ne0$ と書ける。 $n_{\ast}$ の近くで $u$ の正則な平方根 $v$ を取ると、 $H=0$ は $\bigl((n-n_{\ast})v(n)\bigr)^2=a-a_{\ast}$ と同値である。 $w(n)=(n-n_{\ast})v(n)$ は $w'(n_{\ast})=v(n_{\ast})\ne0$ なので $n_{\ast}$ の近くで双正則であり、解は $n=w^{-1}(\pm\sqrt{a-a_{\ast}})$ の2個である。これから (20) が従う。 $a-a_{\ast}$ が原点の周りを一周すると $\sqrt{a-a_{\ast}}$ の符号が変わるので、2つの解は入れ替わる。∎

補題4は、ワイエルシュトラスの予備定理の最も簡単な場合に当たる標準的な事実である。

### 5.5 $b=1$ での分岐点（数値的結果）
$b=1$ では $F_1(a,n)=nG(a,n)-G(a+1,n)$ である。 $a$ と $n>0$ が実数なら $H$ は実数値である。 $H(a,\cdot)$ の $1.2\lt n\lt 1.5$ での実零点を数値計算で数えると、次のようになる。

| $a$ | 実零点（ $1.2\lt n\lt 1.5$ ） |
|:--:|:--|
| $5.90$ | $1.225$ 、 $1.435$ 付近 |
| $6.00$ | $1.295$ 、 $1.415$ 付近 |
| $6.05$ | $1.355$ 、 $1.375$ 付近 |
| $6.10$ | なし |

2つの実零点が近づいて合流し、複素共役の対になる。(18) をニュートン法で解くと、

$$a_{\ast}\approx6.05127710013,\qquad n_{\ast}\approx1.36414077679 \qquad (21)$$

$$\partial_n^2H(a_{\ast},n_{\ast})\approx1.16683,\qquad \partial_aH(a_{\ast},n_{\ast})\approx0.0421687 \qquad (22)$$

を得る（残差 $\lvert H\rvert,\lvert\partial_nH\rvert\lt 3\times10^{-18}$ 。 $\partial_aH$ は中心差分の刻みを $10^{-4}$ から $10^{-7}$ まで変えて値が変わらないことを確認した）。(19) の2つの量は $0$ から十分離れている。

$a=a_{\ast}+0.05$ で (20) が予測する零点は $n_{\ast}\pm0.060i$ で、数値解 $1.3751\pm0.0594i$ と合う（差は (20) の $O(a-a_{\ast})$ の項である）。 $a$ を円周上で動かし、2つの零点をニュートン法で追跡した結果は次のとおりである（円周を120等分）。

| 周回 | 出発時の2零点 | 一周後 |
|:--|:--|:--|
| 中心 $a_{\ast}$ 、半径 $0.05$ （ $a_{\ast}$ を囲む） | $1.3751031\pm0.0594240i$ | 符号が交換される（入れ替わる） |
| 中心 $a_{\ast}-0.1$ 、半径 $0.05$ （囲まない） | $1.4137144$ 、 $1.2920756$ | それぞれ元に戻る |

**結果5（数値的）.**　 $b=1$ のとき、(21) の点は (18)(19) を満たす分岐点であり、 $a$ がその周りを一周すると、 $S(a,1,n)$ を延長した関数の2つの零点が入れ替わる。

これは数値計算による結果であり、精度保証はしていない。証明にするには、次のいずれかが必要である。

1. **精度保証つき計算.**　フルヴィッツ・ゼータ関数のオイラー・マクローリン剰余項を明示的に評価し、区間演算により (18) の解の存在と一意性（クラフチック法など）と、(19) の2つの量が $0$ でないことを示す。
2. **実軸上の中間値の議論.**　 $H$ は実軸上で実数値なので、(i) $a=6.00$ で $H(a,1.2)>0$ 、 $H(a,1.35)<0$ 、 $H(a,1.45)>0$ 、(ii) $a=6.10$ で $[1.2,1.45]$ 上 $H>0$ 、(iii) $a\in[6.00,6.10]$ で $H(a,1.2)\ne0$ 、 $H(a,1.45)\ne0$ 、を誤差評価つきで示す。すると、区間内の2つの実零点は端点から出られず、 $a\in(6.00,6.10)$ のどこかで重根を経て消えなければならない。その重根で (19) を評価すれば、補題4が適用できる。数値計算では、(i) の値は $0.00718$ 、 $-0.00212$ 、 $0.00411$ 、(ii) の最小値は $0.00207$ 、(iii) の最小値（ $a$ を $0.01$ 刻み）は $0.00411$ であり、計算誤差（ $10^{-15}$ 程度）より十分大きい。

### 5.6 主張の範囲
- 見つかった分岐点は $b=1$ 、 $a_{\ast}\approx6.05$ （正の実数）の1個である。他の $b$ や、負または非実数の $a$ にも分岐点があるかは調べていない。
- 「モノドロミー群」を決定するには、分岐点をすべて求め、基本群の各生成元について零点の置換を決める必要がある。零点は無限個ありうるので、本稿の範囲を超える。本稿が示すのは、局所的な入れ替わり（互換）が起こるという点までである。
- 零点 $n$ は一般に整数でないので、 $n$ の分割としての意味は持たない。

---

## 6. 補足： $a,b$ がともに非整数の場合
$b$ が非整数のときは、(14) のような二項展開が使えないので、 $n$ についての延長は本稿では定義しない。ただし、整数 $n\to\infty$ での漸近展開は、端点 $k\approx0$ と $k\approx n$ の寄与に分けて

$$S(a,b,n)\sim n^{a+b+1}B(a+1,b+1)+\sum_{j\ge0}\binom bj(-1)^j\zeta(-a-j)n^{b-j}+\sum_{j\ge0}\binom aj(-1)^j\zeta(-b-j)n^{a-j} \qquad (23)$$

となることが期待される。これは、端点に代数的な特異性を持つ関数へのオイラー・マクローリン公式の拡張 [Nav61] の形に合う。本稿では、[Nav61] の定理との照合はしておらず、 $a=-\frac12+14.1347i$ 、 $b=a+1$ および $a=0.3+2i$ 、 $b=a+1.7$ について、 $j<12$ で打ち切った (23) と (1) の相対誤差が $n=50,200,800$ で減少すること（前者で $6\times10^{-11}$ 、 $1.5\times10^{-18}$ 、 $4\times10^{-26}$ ）を数値で確認したにとどまる。

---

## 7. 結論 (Conclusion)
1. $a,b$ が非負整数のとき、 $S(a,b,n)$ はオイラー・マクローリンの和公式 (3) により $n$ の多項式として閉じた形に書ける。和の上限は $\lfloor\frac{a+b+1}2\rfloor$ である（旧版の誤りを訂正した）。
2. $a=b=-1$ のとき、 $S(-1,-1,n)=\frac2n(\psi(n)+\gamma)$ への延長は差分方程式と増大条件で一意に定まり（命題1）、零点はすべて実数で単純である（命題2）。
3. $b$ が非負整数のとき、 $S(a,b,n)$ は $a\in\mathbb C$ 、 $n\in\mathbb C\setminus(-\infty,0]$ の正則関数 $F_b$ に一意に延びる（命題3）。その零点は、非退化な重根の周りで入れ替わる（補題4）。
4. $b=1$ では $a_{\ast}\approx6.0513$ にそのような分岐点があることを、数値計算で確認した（結果5）。

今後の課題は、結果5の精度保証つき証明、他の $b$ や負の $a$ での分岐点の探索、分岐点全体の配置とモノドロミー群の決定、および $a,b$ がともに非整数の場合の $n$ への延長である。

---

## 参考文献
- [DLMF] NIST Digital Library of Mathematical Functions, §25.11 Hurwitz Zeta Function. https://dlmf.nist.gov/25.11
- [MZ22] J.-L. Marichal and N. Zenaïdi, *A Generalization of Bohr–Mollerup's Theorem for Higher Order Convex Functions*, Developments in Mathematics 70, Springer, 2022.（差分方程式と凸性による一意性の一般論。命題1・命題3は、より弱い増大条件のもとでこの型の定理が成り立つことの簡単な場合である。）
- [Nav61] I. Navot, An extension of the Euler–Maclaurin summation formula to functions with a branch singularity, *J. Math. and Phys.* 40 (1961), 271–276.

---

## 付録：数値計算のスクリプト
第5.5節の数値は、次のスクリプト（Python、mpmath）で再現できる。フルヴィッツ・ゼータ関数は、オイラー・マクローリン公式で計算する。

```python
from mpmath import mp, mpf, mpc, zeta, bernoulli, factorial, binomial, rf, exp, pi, matrix, lu_solve, fabs, nstr
mp.dps = 30
BJ = [bernoulli(2*j)/factorial(2*j) for j in range(1, 16)]

def hurwitz(sig, n, M=30):
    # zeta(sig, n) by Euler-Maclaurin
    x = n + M
    r = sum((n+k)**(-sig) for k in range(M)) + x**(1-sig)/(sig-1) + x**(-sig)/2
    for j, b in enumerate(BJ, 1):
        r += b*rf(sig, 2*j-1)*x**(-sig-2*j+1)
    return r

G   = lambda s, n: zeta(-s) - hurwitz(-s, n)            # (12)
Gn  = lambda s, n: -s*hurwitz(1-s, n)
Gnn = lambda s, n: s*(1-s)*hurwitz(2-s, n)
F   = lambda a, n: n*G(a, n) - G(a+1, n)                # (14), b=1
Fn  = lambda a, n: G(a, n) + n*Gn(a, n) - Gn(a+1, n)
Fnn = lambda a, n: 2*Gn(a, n) + n*Gnn(a, n) - Gnn(a+1, n)
H   = lambda a, n: F(a, n)/(n-1)                         # (17)
Hn  = lambda a, n: (Fn(a, n)*(n-1) - F(a, n))/(n-1)**2
Hnn = lambda a, n: (Fnn(a, n)*(n-1)**2 - 2*(n-1)*(Fn(a, n)*(n-1) - F(a, n)))/(n-1)**3
e = mpf(10)**-6
Ha  = lambda a, n: (H(a+e, n) - H(a-e, n))/(2*e)
Hna = lambda a, n: (Hn(a+e, n) - Hn(a-e, n))/(2*e)

# 1. G and F agree with the finite sums at integer n
s = mpc(0.3, 0.7)
print('check G:', nstr(abs(G(s, 6) - sum(mpf(k)**s for k in range(1, 6))), 3))
print('check F:', nstr(abs(F(s, 6) - sum(mpf(k)**s*(6-k) for k in range(1, 6))), 3))
# 2. asymptotic condition (15): G - Q_J -> zeta(-s)
def Q(s, n, J=6):
    r = n**(s+1)/(s+1) - n**s/2
    for j in range(1, J+1):
        r += bernoulli(2*j)/(2*j)*binomial(s, 2*j-1)*n**(s-2*j+1)
    return r
for n in (10, 40, 160):
    print('G-Q-zeta(-s), n=%d:' % n, nstr(abs(G(s, n) - Q(s, n) - zeta(-s)), 3))
# 3. sign data for the intermediate value argument
print('a=6.00:', [(x, nstr(H(mpf('6.00'), mpf(x)), 4)) for x in ('1.2', '1.35', '1.45')])
print('a=6.10, min on [1.2,1.45]:', nstr(min(H(mpf('6.10'), mpf('1.2')+mpf(k)/1000) for k in range(251)), 4))
# 4. fold point by Newton's method on (H, H_n)
a, n = mpf('6.07'), mpf('1.365')
for _ in range(30):
    J = matrix([[Ha(a, n), Hn(a, n)], [Hna(a, n), Hnn(a, n)]])
    d = lu_solve(J, matrix([H(a, n), Hn(a, n)]))
    a -= d[0]; n -= d[1]
    if fabs(d[0]) + fabs(d[1]) < mpf(10)**-18: break
a0, n0, h2, ha = a, n, Hnn(a, n), Ha(a, n)
print('fold: a* =', nstr(a0, 12), ' n* =', nstr(n0, 12), ' H_nn =', nstr(h2, 6), ' H_a =', nstr(ha, 6))
# 5. track the two zeros along circles in the a-plane
def newton(a, q):
    for _ in range(50):
        dq = H(a, q)/Hn(a, q); q -= dq
        if abs(dq) < mpf(10)**-11: return q
    raise RuntimeError
def loop(center, r, N=120):
    s0 = center + r
    d = (-2*ha*(s0-a0)/h2 + 0j)**0.5
    z = [newton(s0, n0+d), newton(s0, n0-d)]; z0 = list(z)
    for t in range(1, N+1):
        s1 = center + r*exp(2j*pi*t/N)
        z = [newton(s1, q) for q in z]
    return z0, z
for c, lab in ((a0, 'around a*'), (a0-mpf('0.1'), 'not around a*')):
    z0, z = loop(c, mpf('0.05'))
    print(lab, [nstr(q, 8) for q in z0], '->', [nstr(q, 8) for q in z])
```
