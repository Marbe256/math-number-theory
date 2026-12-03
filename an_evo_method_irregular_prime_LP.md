# 多項式差分の連鎖分割と双曲線関数の対応に基づく非正則素数の評価手法と計算量 $O(p \log p)$ アルゴリズムの提案
(An Evaluation Method for Irregular Primes Based on the Correspondence Between Linked Partitions of Polynomial Differences and Hyperbolic Functions, and Proposal of an $O(p \log p)$ Algorithm)

- 2026/5/6 
- Masatoyo Matsuda

## 概要 (Abstract)
本論文では、有理数演算を回避し、多項式差分の連鎖分割から導出される漸化式を用いた非正則素数の評価手法を提案する。有限べき乗和の係数を決定する漸化式が、双曲線関数のマクローリン展開における恒等式と対応することを示し、これを形式的べき級数の畳み込みとして定式化する。さらに、任意模数数論変換（NTT）とモジュロ空間の次元降下を適用することで、特異点における計算不能状態を回避しつつ、時間計算量 $O(p \log p)$ で非正則素数および高次 $p$-進展開係数を抽出するアルゴリズムを構築する。本手法の計算量は、既存の準線形アルゴリズム（べき級数法、ボロノイ型合同式に基づく方法）と同程度である。本手法の特徴は、その計算構造を連鎖分割の理論から導く点、および個々の素数について $B_k$ の高次 $p$-進展開係数を抽出する点にある。

## 第1章：序論 (Chapter 1: Introduction)

非正則素数（irregular primes）の分布や性質の解明は、代数的整数論において継続的な研究対象である。素数 $p$ が非正則であるか否かの判定は、ベルヌーイ数 $B_ k$ の分子が $p$ で割り切れるかどうかに依存する。ベルヌーイ数は有理数であり、その分母はフォン・シュタウト＝クラウゼンの定理（von Staudt-Clausen theorem）[3, 4] によって定まる。分母に $p$ が含まれるのは $p-1 \mid k$ の場合に限られるため、非正則性の判定に必要な $2 \le k \le p-3$ の範囲では、 $B_k$ は剰余環 $\mathbb{Z}/p^n\mathbb{Z}$ の元として扱うことができる。

大規模な非正則素数の探索には、ベルヌーイ数に関係する級数を法 $p$ で逆元にするべき級数法 [12] と、ボロノイ型の合同式を畳み込みとして計算する方法 [8, 13] がある。いずれも準線形の計算量を持ち（[13] では $O(p \log^{2+\varepsilon} p)$ とされる）、Hart, Harvey, Ong [9] により $p < 2^{31}$ までの計算が達成されている。[9] では、非正則指数の決定に加えて、Kummer–Vandiver 予想の検証と、岩澤不変量について $\lambda_p = \nu_p = i_p$ の確認も行われている。また [13] では、非正則ペアごとに法 $p^2$ の合同式を確かめ、 $B_k \not\equiv 0 \pmod{p^2}$ であることを示している。一方、Kellner [11] は、 $p < 1000$ の非正則ペアについて、 $B_m/m \equiv 0 \pmod{p^r}$ の解が定める $p$ 進数の展開を計算している。

本研究の目的は、多項式差分の連鎖分割から得られる漸化式の解析的構造を解明し、それに基づく時間計算量 $O(p \log p)$ の評価アルゴリズムを提案することである。本手法の特徴は、理論およびアルゴリズムの双方において次のとおりである。

理論面においては、離散的な多項式係数の漸化式が連続的な双曲線関数の恒等式に対応することを示し、漸化式の計算を形式的べき級数（FPS）の畳み込みへ帰着させる。この写像により、係数の計算を剰余環 $\mathbb{Z}/p^n\mathbb{Z}$ 上の整数演算として行うことができる。

アルゴリズム面においては、この理論的対応を基盤とし、任意模数数論変換（Arbitrary Modulo NTT）およびニュートン法による逆元計算を導入する。計算量は語演算の回数で $O(p \log p)$ 程度であり、既存の準線形アルゴリズムと同程度である。本手法はジェノッキ数 $G_k = 2(1-2^k)B_k$ を経由するため、 $2^k \equiv 1 \pmod p$ となる $k$ では $B_k$ によらず値が $0$ となる特異点が生じる。これは [9] において $c$ の位数で割り切れる添字を別に扱う必要があったことと同種のものであり、本手法ではモジュロ空間の次元降下（dimensional descent）によってこれを扱う。この機構により、個々の素数について、高次のモジュロ空間 $\mathbb{Z}/p^n\mathbb{Z}$ で $B_k$ の $p$-進展開係数を決定論的に抽出する。

## 第2章：連鎖分割漸化式の解析的構造 (Chapter 2: Analytic Structure of Linked Partition Recurrences)

本章では、多項式差分の連鎖分割から導出される有限べき乗和の基底係数に関する漸化式を定義し、その計算構造が形式的べき級数の畳み込み、および連続的な双曲線関数の恒等式と同型であることを示す。

### 2.1 連鎖分割漸化式と形式的べき級数への変換

本手法の基礎となる多項式差分の連鎖分割理論では、まず一般化された有限べき乗和を以下のように定義する。

$$
S(a, b, n) = \sum_ {j=1}^{n-1} j^a (n-j)^b \qquad (1)
$$

本理論では、この式における奇数次の非対称な項（差分 $c$ ）を、偶数次の非対称性を持つ基底項（差分 $2m$ ）の線形結合として次のように展開する。

$$
L_ c S(a, a+c, n) = \sum_ {m=0}^{\frac{c-1}{2}} R_ {2m} n^{c-2m} S(a, a+2m, n) \qquad (2)
$$

この多項式展開において、各基底項の重みを決定する基底係数 $R_ {2m}$ は、対象とする多項式の反対称性条件から、ベース次数 $a$ に依存しない以下の漸化式によって一意に決定される。

$$
R_ {2m} = \frac{1}{2} \left( L_ c \binom{c}{2m} - \sum_ {j=m+1}^{\frac{c-1}{2}} R_ {2j} \binom{2j}{2m} \right) \qquad (3)
$$

ここで $c$ は対象とする最大の次数（素数評価においては $c = p-2$ ）、 $L_ c$ は定数である。この漸化式は、高次の係数 $R_ {2j}$ から低次の係数 $R_ {2m}$ を逐次的に求める構造を持つ。

式(3)における二項係数を階乗形式に展開し、両辺に $(2m)!$ を乗じることで、階乗成分を相殺し以下の式を得る。

$$
R_ {2m}(2m)! = \frac{1}{2} \left( L_ c \frac{c!}{(c-2m)!} - \sum_ {j=m+1}^{\frac{c-1}{2}} R_ {2j} \frac{(2j)!}{(2j-2m)!} \right) \qquad (4)
$$

式(4)の右辺における独立項は $j=m$ の場合の総和項と一致する。これを総和記号の内部に吸収し、インデックスを降順から昇順へ反転させる。 $N = \frac{c-1}{2}$ とし、新たなインデックス $M = N - m$ および $K = N - j$ を導入する。さらに、以下の3つの数列 $\tilde{A}_ K$, $\tilde{B}_ k$, $\tilde{C}_ M$ を定義する。

$$
\tilde{A}_ K = R_ {c-2K-1} \cdot (c-2K-1)! \qquad (5)
$$

$$
\tilde{B}_ k = \frac{1}{(2k)!} \quad (\text{ただし } \tilde{B}_ 0 = 2) \qquad (6)
$$

$$
\tilde{C}_ M = L_ c \frac{c!}{(2M+1)!} \qquad (7)
$$

これらの置換を式(4)へ適用することで、元の漸化式は以下の離散畳み込み方程式へと変換される。

$$
\sum_ {K=0}^{M} \tilde{A}_ K \cdot \tilde{B}_ {M-K} = \tilde{C}_ M \qquad (8)
$$

式(8)は、未知の係数配列 $\tilde{A}$ と既知の配列 $\tilde{B}$ の畳み込みが既知の配列 $\tilde{C}$ に等しいことを示している。これは形式的べき級数 $\tilde{A}(x)$, $\tilde{B}(x)$, $\tilde{C}(x)$ を用いて、多項式の乗算 $\tilde{A}(x) \tilde{B}(x) = \tilde{C}(x)$ として記述される。

### 2.2 双曲線関数の恒等式への写像

前節で定義された形式的べき級数 $\tilde{B}(x)$ および $\tilde{C}(x)$ の解析的性質を評価するため、 $x = t^2$ なる変数変換を行い、マクローリン展開の母関数として定式化する。

配列 $\tilde{B}_ k$ を係数とする級数 $\tilde{B}(t^2)$ は、定数項 $\tilde{B}_ 0 = 2$ を除き、偶数次の階乗の逆数で構成される。これは双曲線余弦関数 $\cosh(t)$ のテイラー級数展開と以下の関係を持つ。

$$
\tilde{B}(t^2) = 1 + \sum_ {k=0}^\infty \frac{t^{2k}}{(2k)!} = 1 + \cosh(t) \qquad (9)
$$

同様に、配列 $\tilde{C}_ M$ を係数とする級数 $\tilde{C}(t^2)$ は、奇数次の階乗の逆数で構成され、双曲線正弦関数 $\sinh(t)$ を用いて以下のように表される。

$$
\tilde{C}(t^2) = L_ c c! \sum_ {M=0}^\infty \frac{t^{2M}}{(2M+1)!} = \frac{L_ c c!}{t} \sinh(t) \qquad (10)
$$

求める係数配列の母関数 $\tilde{A}(t^2)$ は、代数関係 $\tilde{A}(x) = \tilde{C}(x) \tilde{B}^{-1}(x)$ より、式(9)および式(10)を用いて次のように導出される。

$$
\tilde{A}(t^2) = \frac{L_ c c!}{t} \left( \frac{\sinh(t)}{1 + \cosh(t)} \right) \qquad (11)
$$

ここで、双曲線関数の半角の公式を適用する。 $\sinh(t) = 2 \sinh(t/2) \cosh(t/2)$ および $1 + \cosh(t) = 2 \cosh^2(t/2)$ であるから、式(11)の括弧内の項は以下のように簡約化される。

$$
\frac{\sinh(t)}{1 + \cosh(t)} = \frac{2 \sinh(t/2) \cosh(t/2)}{2 \cosh^2(t/2)} = \tanh(t/2) \qquad (12)
$$

以上より、未知の係数配列 $\tilde{A}_ K$ の母関数は以下の解析的表現に帰着する。

$$
\tilde{A}(t^2) = \frac{L_ c c!}{t} \tanh(t/2) \qquad (13)
$$

この結果は、多項式の連鎖分割から生成される離散的な漸化式が、連続的な解析関数である双曲線正接関数の恒等式と同値であることを示している。

## 第3章：ジェノッキ数を媒介とする代数的同値性と偽陽性の分離 (Chapter 3: Algebraic Equivalence via Genocchi Numbers and Isolation of False Positives)

本章では、第2章で得られた母関数 $\tilde{A}(t^2)$ を組合せ論的な流路理論の観点から再解釈し、ベルヌーイ数およびジェノッキ数との代数的な接続を定式化する。また、剰余環における非正則性の判定条件と、特定の条件下で発生する偽陽性の論理構造を明らかにする。

### 3.1 流路理論による係数 $R_ {2m}$ の組合せ論的定式化

第2章で定義した有限べき乗和（式 1 ）の連鎖分割（式 2 ）は、高次から低次への係数遷移（カスケード）として記述される。この遷移は、有向非巡回グラフ（DAG）上において、出発点となる次数 $c$ から各偶数次基底 $2m$ へ至る経路（パス）の重み付き和としてモデル化される。これを「流路理論」と呼ぶ。

中継ノードが奇数次に制限されるという「パリティ制限」の下で、各ステップの落差 $d_ j$ の階乗に初期状態の階乗 $c!$ を分配する多項係数を適用すると、基底係数 $R_ {2m}$ は以下の多項係数和として表される。

$$
R_ {2m} = - L_ c \binom{c}{2m} (c-2m)! \sum_ {r=1} \left( -\frac{1}{2} \right)^r \sum_ {\substack{d_ 1 + \dots + d_ r = c - 2m \newline d_ 1, \dots, d_ {r-1} \in \{2, 4, \dots\} \newline d_ r \in \{1, 3, \dots\}}} \frac{1}{d_ 1! d_ 2! \dots d_ r!} \qquad (14)
$$

式(12)の右辺におけるシグマ項は、第2章で示した母関数の展開係数と一致する。解析的には、この経路の総和は双曲線正接関数 $\tanh(t/2)$ のマクローリン展開へ収束し、その係数はジェノッキ数 $G_ k$ を用いて記述される。

### 3.2 ベルヌーイ数およびジェノッキ数との接続

$\tanh(z)$ の展開式と式(12)を比較することで、基底係数 $R_ {2m}$ は、インデックス $k = c - 2m + 1$ に対応するジェノッキ数 $G_ k$ を用いて以下の公式として導出される。

$$
R_ {2m} = - \frac{L_ c \binom{c}{2m} G_ k}{k} \qquad (15)
$$

ジェノッキ数とベルヌーイ数 $B_ k$ の間には $G_ k = 2(1 - 2^k) B_ k$ の関係がある。これを代入すると、本手法における判定対象である $R_ {2m}$ とベルヌーイ数の関係式が得られる。

$$
R_ {2m} = - \frac{L_ c \binom{c}{2m} 2(1 - 2^k) B_ k}{k} \qquad (16)
$$

式(16)は、離散的な多項式演算の結果である $R_ {2m}$ が、数論的定数であるベルヌーイ数の分子の情報を保持していることを示している。

### 3.3 非正則性の判定と同値性

剰余環 $\mathbb{Z}/p\mathbb{Z}$ 上において、式(16)に基づく判定条件は以下のように分類される。

1.  **通常条件 ( $2^k \not\equiv 1 \pmod p$ ):**
    $1 - 2^k$ が $p$ で割り切れないため、以下の同値関係が成立する。
    $$
B_ k \equiv 0 \iff R_ {2m} \equiv 0 \pmod p \qquad (17)
$$
    これにより、 $R_ {2m}$ の零判定によって非正則素数を評価可能となる。

2.  **例外条件 ( $2^k \equiv 1 \pmod p$ ):**
    この条件下では、 $B_ k$ の値にかかわらず $R_ {2m} \equiv 0 \pmod p$ となり、数論的な偽陽性（False Positive）が発生する。

### 3.4 偽陽性の分離と次元降下

例外条件における非正則性（ $B_ k \equiv 0 \pmod p$ ）を評価するためには、剰余環の精度を拡張する必要がある。

例外条件における $p$-進付値を $v = v_ p(1 - 2^k)$ とする。式(16)より、法 $p^n$ における $R_ {2m}$ の計算結果は、精度を $v$ 次分喪失する。したがって、高次 $p$-進展開係数を抽出するためには、評価空間を $\mathbb{Z}/p^{n-v}\mathbb{Z}$ へと次元降下させる必要がある。本手法は、計算過程で $v > 0$ を検知した際、この次元降下を実行することで、特異点においても非正則性の判定を維持する。

## 第4章：剰余環上の数論変換アルゴリズムと次元降下 (Chapter 4: Number Theoretic Transform Algorithm over Residue Rings and Dimensional Descent)

本章では、前章までに定式化された形式的べき級数（FPS）の代数構造を計算機上に実装し、剰余環 $\mathbb{Z}/p^n\mathbb{Z}$ 上において時間計算量 $O(p \log p)$ で非正則素数を評価するアルゴリズムを構築する。

### 4.1 ニュートン法による形式的べき級数の逆元計算

式(8)における係数配列 $\tilde{A}$ は、形式的べき級数の乗算 $\tilde{A}(x) \equiv \tilde{C}(x) \tilde{B}^{-1}(x) \pmod{x^{N+1}}$ によって算出される。ここで $N = (p-3)/2$ である。
配列 $\tilde{B}$ の逆元 $\tilde{B}^{-1}(x)$ を求めるため、ニュートン法を適用する。関数 $f(Y) = Y^{-1} - \tilde{B}(x)$ に対する反復式は以下のように与えられる。

$$
Y_ {j+1} \equiv Y_ j (2 - \tilde{B}(x) Y_ j) \pmod{x^{2^j}} \qquad (18)
$$

初期値 $Y_ 0 \equiv \tilde{B}_ 0^{-1} \pmod{p^n}$ から開始し、配列の次数を倍加させながら反復計算を行うことで、目的の次数 $N+1$ までの逆元配列を得る。

### 4.2 任意模数数論変換 (Arbitrary Modulo NTT) の適用

ニュートン法および最終的な配列の乗算 $\tilde{C}(x) \tilde{B}^{-1}(x)$ において、多項式の乗算を高速化するために数論変換（NTT）を利用する。素朴な多項式乗算は $O(N^2)$ の時間計算量を要するが、NTTを用いることで $O(N \log N)$ に削減される。

しかし、評価対象となる剰余環 $\mathbb{Z}/p^n\mathbb{Z}$ は、一般にNTTが要請する素数の条件を満たさない。そこで、複数の異なるNTTフレンドリー素数 $q_ 1, q_ 2, \dots, q_ m$ を用いる任意模数NTT（Garnerのアルゴリズム）を導入する。

各素数 $q_ j$ の空間で独立にNTTによる畳み込みを実行し、得られた結果に対して中国剰余定理（CRT）を適用することで、有理数演算を経由せずに真の整数値を復元する。復元された値に対し、最後に法 $p^n$ の剰余をとることで、剰余環上での多項式乗算が成立する。

### 4.3 次元降下ロジックと $p$-進展開係数の抽出

得られた配列 $\tilde{A}$ の各要素 $\tilde{A}_ K$ から基底係数 $R_ {c-2K-1}$ を算出し、式(16)に基づく判定を行う。インデックス $k = c-2K+1$ において例外条件 $2^k \equiv 1 \pmod p$ が検出された場合、以下の次元降下手順を実行する。

1.  $1 - 2^k$ の $p$-進付値 $v = v_ p(1 - 2^k)$ を計算する。
2.  評価空間の法を $p^n$ から $p^{n-v}$ へと降下させる。
3.  降下された法 $p^{n-v}$ の下で、関係式から $B_ k \pmod{p^{n-v}}$ の値を再評価する。

この次元降下により偽陽性が排除される。非正則と判定された場合（ $B_ k \equiv 0 \pmod p$ ）、計算された値から高次 $p$-進展開係数 $A_ 0, A_ 1, \dots, A_ {n-v-1}$ を以下の形式で抽出する。

$$
B_ k \equiv A_ 0 + A_ 1 p + A_ 2 p^2 + \dots + A_ {n-v-1} p^{n-v-1} \pmod{p^{n-v}} \qquad (19)
$$

これにより、有理数演算に起因する計算不能状態を回避し、決定論的に $p$-進展開係数を取得するアルゴリズムが完結する。全体の計算量は、多項式の次数 $N \approx p/2$ に対するNTTの演算に支配されるため、 $O(p \log p)$ となる。

## 第5章：計算機的実証と数値解析 (Chapter 5: Computational Verification and Numerical Analysis)

本章では、構築したアルゴリズムの計算機への実装結果を示し、次元降下ロジックの動作および $O(p \log p)$ エンジンの実行性能を評価する。

### 5.1 特異点における次元降下の動作検証

例外条件による次元降下機構の妥当性を検証するため、ウィーフェリッヒ素数（Wieferich prime）である $p = 1093$ を対象に、法 $p^3$ 空間における評価を実行した。

$p = 1093$ は正則素数（regular prime）であるが、特定のインデックス（ $k=364$ ）において $1 - 2^{1092} \equiv 0 \pmod{p^2}$ を満たすため、 $p$-進付値 $v = 2$ の特異点を持つ。単純な剰余演算ではこの箇所で偽陽性が発生する。

本アルゴリズムによる実行結果は、基底総数 $N = 545$ に対し、総計算時間 0.503 秒で非正則ペアの検出数 0 個となった。これにより、計算過程で次元降下（法 $p^3 \to p^1$ ）が機能し、偽陽性を排除して正則素数として判定されることが確認された。

### 5.2 実行性能と $p$-進展開係数の抽出

本手法の計算スケーラビリティと高次空間での係数抽出能力を評価するため、素数 $p = 100069$ を対象に法 $p^3$ 空間でのスキャンを実行した。この評価における基底総数は $N = 50033$ である。

実験の結果、任意模数NTTおよびニュートン法による全配列の畳み込み計算と判定プロセスが、総計算時間 77.939 秒で完了した。高次モジュロ空間の大規模な評価において、時間計算量 $O(p \log p)$ による処理速度が実証された。

また、本評価により3つの非正則ペアが特定され、法 $p^3$ 空間における $p$-進展開係数 $(A_ 1, A_ 2)$ が抽出された（ただし $A_ 0 = 0$ ）。

* $k = 16178 \implies B_ {16178} \equiv 88100 p + 36965 p^2 \pmod{p^3}$
* $k = 24466 \implies B_ {24466} \equiv 60037 p + 3710 p^2 \pmod{p^3}$
* $k = 75486 \implies B_ {75486} \equiv 60468 p + 68674 p^2 \pmod{p^3}$

本結果は、有理数の計算機的制約を回避し、決定論的に高次 $p$-進展開係数が取得可能であることを示している。

## 第6章：結論 (Chapter 6: Conclusion)

本論文では、多項式差分の連鎖分割から得られる漸化式の解析的構造を解明し、それに準拠する非正則素数の評価手法と、時間計算量 $O(p \log p)$ 程度（既存の準線形アルゴリズムと同程度）のアルゴリズムを提案した。

理論面においては、有限べき乗和の係数遷移が双曲線関数の恒等式に対応することを示し、漸化式の計算を形式的べき級数の畳み込みへ帰着させた。この構造により、係数の計算を剰余環 $\mathbb{Z}/p^n\mathbb{Z}$ 上の整数演算として行う代数基盤が得られた。

アルゴリズム面においては、任意模数数論変換（NTT）を剰余環 $\mathbb{Z}/p^n\mathbb{Z}$ へ適用し、多項式乗算を対数線形時間で処理する機構を実装した。また、特異点において発生する偽陽性を分離するため、 $p$-進付値に基づく次元降下ロジックを導入した。

計算機的実証により、本手法が特異点における判定を維持し、 $p=100069$ の法 $p^3$ のモジュロ空間において、高次 $p$-進展開係数を決定論的に抽出できることを確認した。なお、この特異点はジェノッキ数 $G_k=2(1-2^k)B_k$ を経由することによって生じるものであり、ベルヌーイ数を直接与える方向の展開（ $t\coth\frac t2$ の展開、べき級数法 [12]）では生じない。本研究は、非正則素数の分布および高次剰余空間における数論的性質の解明に寄与する手法として位置づけられる。

---

## 付録 (Appendix)

### 付録A：任意模数NTTと次元降下アルゴリズムの実装（Python）

本アルゴリズムの中核となる、5つの素数を用いた任意模数NTT（Garnerのアルゴリズム）と、剰余環 $p^n$ 上における次元降下ロジックの実装を示す。
```python
import time

def get_v2(n):
    if n == 0: return 0
    return (n & -n).bit_length() - 1

# =====================================================================
# 5-Prime 任意模数 NTT (Garner's Algorithm)
# =====================================================================
P1, G1 = 167772161, 3
P2, G2 = 469762049, 3
P3, G3 = 998244353, 3
P4, G4 = 1004535809, 3
P5, G5 = 2013265921, 31

M1 = P1
M2 = M1 * P2
M3 = M2 * P3
M4 = M3 * P4

inv_M1_P2 = pow(M1, P2 - 2, P2)
inv_M2_P3 = pow(M2 % P3, P3 - 2, P3)
inv_M3_P4 = pow(M3 % P4, P4 - 2, P4)
inv_M4_P5 = pow(M4 % P5, P5 - 2, P5)

def ntt(a, P, G, invert=False):
    n = len(a)
    res = a[:]
    j = 0
    for i in range(1, n):
        bit = n >> 1
        while j & bit:
            j ^= bit
            bit >>= 1
        j ^= bit
        if i < j:
            res[i], res[j] = res[j], res[i]

    length = 2
    while length <= n:
        half = length // 2
        wlen = pow(G, (P - 1) // length, P)
        if invert:
            wlen = pow(wlen, P - 2, P)
        for i in range(0, n, length):
            w = 1
            for j in range(half):
                u = res[i + j]
                v = (res[i + j + half] * w) % P
                res[i + j] = (u + v) % P
                res[i + j + half] = (u - v) % P
                w = (w * wlen) % P
        length *= 2

    if invert:
        inv_n = pow(n, P - 2, P)
        for i in range(n):
            res[i] = (res[i] * inv_n) % P
    return res

def poly_mul_5prime(A, B, mod_space):
    if not A or not B: return []
    n = 1
    while n < len(A) + len(B) - 1:
        n *= 2

    A_pad = A + [0] * (n - len(A))
    B_pad = B + [0] * (n - len(B))

    A1, B1 = ntt(A_pad, P1, G1), ntt(B_pad, P1, G1)
    C1 = ntt([(a * b) % P1 for a, b in zip(A1, B1)], P1, G1, True)

    A2, B2 = ntt(A_pad, P2, G2), ntt(B_pad, P2, G2)
    C2 = ntt([(a * b) % P2 for a, b in zip(A2, B2)], P2, G2, True)

    A3, B3 = ntt(A_pad, P3, G3), ntt(B_pad, P3, G3)
    C3 = ntt([(a * b) % P3 for a, b in zip(A3, B3)], P3, G3, True)

    A4, B4 = ntt(A_pad, P4, G4), ntt(B_pad, P4, G4)
    C4 = ntt([(a * b) % P4 for a, b in zip(A4, B4)], P4, G4, True)

    A5, B5 = ntt(A_pad, P5, G5), ntt(B_pad, P5, G5)
    C5 = ntt([(a * b) % P5 for a, b in zip(A5, B5)], P5, G5, True)

    res = [0] * (len(A) + len(B) - 1)
    for i in range(len(res)):
        v1 = C1[i]
        t2 = (C2[i] - v1) * inv_M1_P2 % P2
        val2 = v1 + t2 * M1

        t3 = (C3[i] - val2 % P3) * inv_M2_P3 % P3
        val3 = val2 + t3 * M2

        t4 = (C4[i] - val3 % P4) * inv_M3_P4 % P4
        val4 = val3 + t4 * M3

        t5 = (C5[i] - val4 % P5) * inv_M4_P5 % P5
        val5 = val4 + t5 * M4

        res[i] = val5 % mod_space
    return res

def poly_inv(poly, mod_space, length):
    I = [pow(poly[0], -1, mod_space)]
    L = 1
    while L < length:
        L *= 2
        B_sub = poly[:min(len(poly), L)]
        mult1 = poly_mul_5prime(B_sub, I, mod_space)
        temp = [(-x) % mod_space for x in mult1[:L]]
        temp[0] = (temp[0] + 2) % mod_space
        I = poly_mul_5prime(I, temp, mod_space)[:L]
    return I[:length]

# =====================================================================
# メインエンジン: p^3 空間での A0, A1, A2 抽出と次元降下
# =====================================================================
def analyze_irregular_primes(p, power=3):
    start_time = time.time()
    mod_space = p ** power
    c = p - 2
    N = (c - 1) // 2

    fact = [1] * (c + 2)
    for i in range(2, c + 2):
        fact[i] = (fact[i-1] * i) % mod_space
    inv_fact = [0] * (c + 2)
    inv_fact[c+1] = pow(fact[c+1], -1, mod_space)
    for i in range(c, -1, -1):
        inv_fact[i] = (inv_fact[i+1] * (i + 1)) % mod_space
    L_c = 2 ** get_v2(c + 1)
    inv_Lc = pow(L_c, -1, mod_space)

    B_tilde = [0] * (N + 1)
    B_tilde[0] = 2
    for i in range(1, N + 1):
        B_tilde[i] = inv_fact[2 * i]

    C_tilde = [0] * (N + 1)
    for M in range(0, N + 1):
        C_tilde[M] = (L_c * fact[c] * inv_fact[2 * M + 1]) % mod_space

    I_tilde = poly_inv(B_tilde, mod_space, N + 1)
    A_tilde = poly_mul_5prime(C_tilde, I_tilde, mod_space)[:N + 1]

    irregular_count = 0
    undecided = []  # 法 p^power では精度不足で判定できなかった k
    for M in range(0, N + 1):
        m = N - M
        two_m = 2 * m
        k = c - two_m + 1
        if k > p - 3: continue

        R_2m = (A_tilde[M] * inv_fact[two_m]) % mod_space
        comb_c_2m = (fact[c] * inv_fact[two_m] * inv_fact[c - two_m]) % mod_space

        G_k_mod = (-k * R_2m * inv_Lc * pow(comb_c_2m, -1, mod_space)) % mod_space
        denom = (2 * (1 - pow(2, k, mod_space))) % mod_space

        # p-進付値の計算と次元降下の判定
        vp = 0
        temp = denom
        if denom == 0:
            vp = power  # 法の中で完全に 0（付値は法の指数以上）
        else:
            while temp % p == 0:
                vp += 1
                temp //= p

        if vp == 0:
            B_k_mod = (G_k_mod * pow(denom, -1, mod_space)) % mod_space
            A0 = B_k_mod % p

            if A0 == 0:
                A1 = (B_k_mod // p) % p
                A2 = (B_k_mod // p**2) % p
                irregular_count += 1
        else:
            reduced_power = power - vp
            if reduced_power > 0:
                reduced_mod = p ** reduced_power
                denom_prime = (denom // (p ** vp)) % reduced_mod
                G_k_prime = (G_k_mod // (p ** vp)) % reduced_mod
                B_k_reduced = (G_k_prime * pow(denom_prime, -1, reduced_mod)) % reduced_mod

                A0 = B_k_reduced % p
                if A0 == 0:
                    A1 = (B_k_reduced // p) % p if reduced_power >= 2 else 0
                    A2 = (B_k_reduced // p**2) % p if reduced_power >= 3 else 0
                    irregular_count += 1
            else:
                undecided.append(k)

    elapsed = time.time() - start_time
    if undecided:
        print(f"判定不能（法 p^{power} では精度不足）: k = {undecided}")
    return irregular_count, elapsed

if __name__ == "__main__":
    analyze_irregular_primes(100069, power=3)
```

### 付録B：任意模数NTTと次元降下アルゴリズムの実装（Python）の改良版

多項式逆元計算（ニュートン法）の各反復において、長さ $2L-1$ の乗算結果のうち後半の $L-1$ 個の不要な項に対する中国剰余定理（CRT）による復元処理を打ち切る（Truncate）ことで、動的メモリ生成量と計算時間をそれぞれ約 50%（ $L-1$ 個分）削減し、計算速度が25%改善しました。

```python
import time

def get_v2(n):
    if n == 0: return 0
    return (n & -n).bit_length() - 1

# =====================================================================
# 5-Prime 任意模数 NTT (Garner's Algorithm)
# =====================================================================
P1, G1 = 167772161, 3
P2, G2 = 469762049, 3
P3, G3 = 998244353, 3
P4, G4 = 1004535809, 3
P5, G5 = 2013265921, 31

M1 = P1
M2 = M1 * P2
M3 = M2 * P3
M4 = M3 * P4

inv_M1_P2 = pow(M1, P2 - 2, P2)
inv_M2_P3 = pow(M2 % P3, P3 - 2, P3)
inv_M3_P4 = pow(M3 % P4, P4 - 2, P4)
inv_M4_P5 = pow(M4 % P5, P5 - 2, P5)

# --- Pruned DIF-NTT / DIT-INTT ペア ---

def ntt_forward_pruned(a, P, G):
    """順変換: 後半ゼロを前提とした第1ステージ枝刈り（ビット反転順出力）"""
    n = len(a)
    res = a[:]
    length = n
    half = length // 2

    wlen = pow(G, (P - 1) // length, P)
    w = 1
    for i in range(half):
        res[i + half] = (res[i] * w) % P
        w = (w * wlen) % P
    length //= 2

    while length >= 2:
        half = length // 2
        wlen = pow(G, (P - 1) // length, P)
        for i in range(0, n, length):
            w = 1
            for j in range(half):
                u = res[i + j]
                v = res[i + j + half]
                res[i + j] = (u + v) % P
                res[i + j + half] = ((u - v) * w) % P
                w = (w * wlen) % P
        length //= 2
    return res

def ntt_inverse(a, P, G):
    """逆変換: ビット反転順入力からの通常順出力"""
    n = len(a)
    res = a[:]

    length = 2
    while length <= n:
        half = length // 2
        wlen = pow(G, (P - 1) // length, P)
        wlen = pow(wlen, P - 2, P)
        for i in range(0, n, length):
            w = 1
            for j in range(half):
                u = res[i + j]
                v = (res[i + j + half] * w) % P
                res[i + j] = (u + v) % P
                res[i + j + half] = (u - v) % P
                w = (w * wlen) % P
        length *= 2

    inv_n = pow(n, P - 2, P)
    for i in range(n):
        res[i] = (res[i] * inv_n) % P
    return res

# --- Truncated 5-Prime 多項式乗算 ---
def poly_mul_5prime_truncated(A, B, mod_space, limit_len=None):
    """
    limit_len: このインデックス以降のCRT復元を物理的にスキップし計算量を削減する。
    """
    if not A or not B: return []

    actual_target = len(A) + len(B) - 1
    # 復元すべき要素数を最小限に絞り込む（次元降下）
    compute_len = min(actual_target, limit_len) if limit_len else actual_target

    n = 1
    while n < actual_target:
        n *= 2

    while n < 2 * len(A) or n < 2 * len(B):
        n *= 2

    A_pad = A + [0] * (n - len(A))
    B_pad = B + [0] * (n - len(B))

    A1, B1 = ntt_forward_pruned(A_pad, P1, G1), ntt_forward_pruned(B_pad, P1, G1)
    A2, B2 = ntt_forward_pruned(A_pad, P2, G2), ntt_forward_pruned(B_pad, P2, G2)
    A3, B3 = ntt_forward_pruned(A_pad, P3, G3), ntt_forward_pruned(B_pad, P3, G3)
    A4, B4 = ntt_forward_pruned(A_pad, P4, G4), ntt_forward_pruned(B_pad, P4, G4)
    A5, B5 = ntt_forward_pruned(A_pad, P5, G5), ntt_forward_pruned(B_pad, P5, G5)

    C1 = ntt_inverse([(a * b) % P1 for a, b in zip(A1, B1)], P1, G1)
    C2 = ntt_inverse([(a * b) % P2 for a, b in zip(A2, B2)], P2, G2)
    C3 = ntt_inverse([(a * b) % P3 for a, b in zip(A3, B3)], P3, G3)
    C4 = ntt_inverse([(a * b) % P4 for a, b in zip(A4, B4)], P4, G4)
    C5 = ntt_inverse([(a * b) % P5 for a, b in zip(A5, B5)], P5, G5)

    # [枝刈り] CRT(Garner)の計算グラフを compute_len で打ち切る
    res = [0] * compute_len
    for i in range(compute_len):
        v1 = C1[i]
        t2 = (C2[i] - v1) * inv_M1_P2 % P2
        val2 = v1 + t2 * M1
        t3 = (C3[i] - val2 % P3) * inv_M2_P3 % P3
        val3 = val2 + t3 * M2
        t4 = (C4[i] - val3 % P4) * inv_M3_P4 % P4
        val4 = val3 + t4 * M3
        t5 = (C5[i] - val4 % P5) * inv_M4_P5 % P5
        val5 = val4 + t5 * M4 # Fix: Added the missing definition of val5
        res[i] = val5 % mod_space

    return res

def poly_inv(poly, mod_space, length):
    I = [pow(poly[0], -1, mod_space)]
    L = 1
    while L < length:
        L *= 2
        print(f"  [逆元計算中...] 次元 {L}")
        B_sub = poly[:min(len(poly), L)]
        # 未来の不要な次数をCRT段階で打ち切る (limit_len=L)
        mult1 = poly_mul_5prime_truncated(B_sub, I, mod_space, limit_len=L)
        temp = [(-x) % mod_space for x in mult1]
        temp[0] = (temp[0] + 2) % mod_space
        I = poly_mul_5prime_truncated(I, temp, mod_space, limit_len=L)
    return I[:length]

# =====================================================================
# メインエンジン: p^3 空間での A0, A1, A2 抽出 (t=x^2 縮約空間)
# =====================================================================
def analyze_irregular_primes(p, power=3):
    start_time = time.time()
    mod_space = p ** power
    c = p - 2
    N = (c - 1) // 2

    print(f"========== 非正則素数 深層スキャン (t=x^2 縮約モデル) ==========")
    print(f"対象素数: p = {p}")
    print(f"評価空間: 法 p^{power} (mod {mod_space})")
    print(f"半階基底 (N): {N} (実質計算量が通常の半分)")
    print("-" * 50)

    print("1. 階乗・逆元テーブル生成中...")
    fact = [1] * (c + 2)
    for i in range(2, c + 2):
        fact[i] = (fact[i-1] * i) % mod_space
    inv_fact = [0] * (c + 2)
    inv_fact[c+1] = pow(fact[c+1], -1, mod_space)
    for i in range(c, -1, -1):
        inv_fact[i] = (inv_fact[i+1] * (i + 1)) % mod_space
    L_c = 2 ** get_v2(c + 1)
    inv_Lc = pow(L_c, -1, mod_space)

    print("2. p進双曲線関数 (t空間) の配列構築中...")
    B_tilde = [0] * (N + 1)
    B_tilde[0] = 2
    for i in range(1, N + 1):
        B_tilde[i] = inv_fact[2 * i]

    C_tilde = [0] * (N + 1)
    for M in range(0, N + 1):
        C_tilde[M] = (L_c * fact[c] * inv_fact[2 * M + 1]) % mod_space

    print("3. Truncated NTT による O(N log N) 畳み込み実行中...")
    I_tilde = poly_inv(B_tilde, mod_space, N + 1)
    print("  [畳み込み中...] A(t) = C(t) * I(t)")
    # 最終的な畳み込みも必要な N+1 項で打ち切り
    A_tilde = poly_mul_5prime_truncated(C_tilde, I_tilde, mod_space, limit_len=N+1)

    print("4. クンマー合同式に基づく係数評価中...")
    print("-" * 50)

    irregular_count = 0
    undecided = []  # 法 p^power では精度不足で判定できなかった k
    for M in range(0, N + 1):
        m = N - M
        two_m = 2 * m
        k = c - two_m + 1
        if k > p - 3: continue

        R_2m = (A_tilde[M] * inv_fact[two_m]) % mod_space
        comb_c_2m = (fact[c] * inv_fact[two_m] * inv_fact[c - two_m]) % mod_space
        G_k_mod = (-k * R_2m * inv_Lc * pow(comb_c_2m, -1, mod_space)) % mod_space
        denom = (2 * (1 - pow(2, k, mod_space))) % mod_space

        vp = 0
        temp = denom
        if denom == 0:
            vp = power  # 法の中で完全に 0（付値は法の指数以上）
        else:
            while temp % p == 0:
                vp += 1
                temp //= p

        if vp == 0:
            B_k_mod = (G_k_mod * pow(denom, -1, mod_space)) % mod_space
            A0 = B_k_mod % p
            if A0 == 0:
                A1 = (B_k_mod // p) % p
                A2 = (B_k_mod // p**2) % p
                print(f"[発見] 非正則ペア: k = {k}")
                print(f"      B_{k} \u2261 {A0} + {A1}*p + {A2}*p^2  (mod p^3)")
                irregular_count += 1
        else:
            reduced_power = power - vp
            if reduced_power > 0:
                reduced_mod = p ** reduced_power
                denom_prime = (denom // (p ** vp)) % reduced_mod
                G_k_prime = (G_k_mod // (p ** vp)) % reduced_mod
                B_k_reduced = (G_k_prime * pow(denom_prime, -1, reduced_mod)) % reduced_mod

                A0 = B_k_reduced % p
                if A0 == 0:
                    A1 = (B_k_reduced // p) % p if reduced_power >= 2 else "欠損"
                    A2 = (B_k_reduced // p**2) % p if reduced_power >= 3 else "欠損"
                    print(f"[発見/降下] 非正則ペア: k = {k} (精度: p^{reduced_power})")
                    print(f"            B_{k} \u2261 {A0} + {A1}*p + {A2}*p^2")
                    irregular_count += 1
            else:
                undecided.append(k)

    elapsed = time.time() - start_time
    print("-" * 50)
    print(f"スキャン完了！ 発見された非正則ペア数: {irregular_count} 個")
    if undecided:
        print(f"判定不能（法 p^{power} では精度不足、法を上げて再計算が必要）: k = {undecided}")
    print(f"総計算時間: {elapsed:.3f} 秒")

if __name__ == "__main__":
    analyze_irregular_primes(1093, power=3)

```
### 付録C：任意模数NTTと次元降下アルゴリズムの実装（Python）の改良版 10^7クラス対応
```python
import cupy as cp
import numpy as np
import sympy
import time

# =========================================================
# 1. GPU カーネル (64-bit NTT) - 変更なし
# =========================================================
cuda_source = r'''
__device__ inline unsigned long long mul_mod(unsigned long long a, unsigned long long b, unsigned long long p) {
    return (a * b) % p;
}

__device__ inline unsigned long long pow_mod(unsigned long long base, unsigned long long exp, unsigned long long p) {
    unsigned long long res = 1;
    base = base % p;
    while (exp > 0) {
        if (exp % 2 == 1) res = mul_mod(res, base, p);
        base = mul_mod(base, base, p);
        exp /= 2;
    }
    return res;
}

extern "C" __global__
void bit_reverse_kernel(unsigned long long* A, int n, int bit_length) {
    int i = blockDim.x * blockIdx.x + threadIdx.x;
    if (i >= n) return;
    int j = 0;
    int temp = i;
    for (int b = 0; b < bit_length; b++) {
        j = (j << 1) | (temp & 1);
        temp >>= 1;
    }
    if (i < j) {
        unsigned long long val_i = A[i];
        unsigned long long val_j = A[j];
        A[i] = val_j;
        A[j] = val_i;
    }
}

extern "C" __global__
void ntt_butterfly_kernel(unsigned long long* A, unsigned long long P, unsigned long long wlen, int length, int half, int total_threads) {
    int tid = blockDim.x * blockIdx.x + threadIdx.x;
    if (tid >= total_threads) return;
    int group_id = tid / half;
    int j = tid % half;
    int i = group_id * length;
    unsigned long long W = pow_mod(wlen, j, P);
    int idx_u = i + j;
    int idx_v = i + j + half;
    unsigned long long u = A[idx_u];
    unsigned long long v = mul_mod(A[idx_v], W, P);
    A[idx_u] = (u + v) % P;
    A[idx_v] = (u + P - v) % P;
}
'''
module = cp.RawModule(code=cuda_source)
bit_reverse_kernel = module.get_function('bit_reverse_kernel')
ntt_butterfly_kernel = module.get_function('ntt_butterfly_kernel')

def ntt_gpu(A_gpu, P, G, invert=False):
    n = len(A_gpu)
    bit_length = (n - 1).bit_length()
    threads_per_block = 256
    blocks_per_grid = (n + threads_per_block - 1) // threads_per_block
    
    bit_reverse_kernel((blocks_per_grid,), (threads_per_block,), (A_gpu, n, bit_length))
    
    length = 2
    while length <= n:
        half = length // 2
        total_threads = n // 2
        blocks = (total_threads + threads_per_block - 1) // threads_per_block
        exp = (P - 1) // length
        wlen = pow(pow(G, P - 2, P) if invert else G, exp, P)
        
        ntt_butterfly_kernel((blocks,), (threads_per_block,), 
                             (A_gpu, cp.uint64(P), cp.uint64(wlen), length, half, total_threads))
        length *= 2
        
    if invert:
        inv_n = pow(n, P - 2, P)
        A_gpu[:] = (A_gpu * cp.uint64(inv_n)) % cp.uint64(P)
    return A_gpu

# =========================================================
# 2. 動的 NTT 素数ジェネレータと一般化 Garner CRT
# =========================================================
def generate_ntt_primes(count, min_power_of_2):
    """必要な変換長に対応するNTT素数と原始根を動的に採掘する"""
    print(f"[初期化] 変換長 2^{min_power_of_2} に対応する NTT 素数を {count} 個採掘します...")
    primes, G_list = [], []
    base = 1 << min_power_of_2
    k = 1
    while len(primes) < count:
        p = k * base + 1
        # P^2 が 2^64 を超えないように制限
        if p < 3 * 10**9 and sympy.isprime(p):
            factors = sympy.primefactors(p - 1)
            for g in range(2, 50):
                if all(pow(g, (p - 1) // f, p) != 1 for f in factors):
                    primes.append(p)
                    G_list.append(g)
                    print(f"  採掘: P = {p:<12} | G = {g}")
                    break
        k += 1
    return primes, G_list

def setup_garner(primes):
    """一般化Garnerアルゴリズムのパラメータ事前計算"""
    M_list = [primes[0]]
    inv_M_list = []
    for i in range(1, len(primes)):
        M_prev = M_list[-1]
        P_i = primes[i]
        M_list.append(M_prev * P_i)
        inv_M_list.append(pow(M_prev % P_i, P_i - 2, P_i))
    return M_list, inv_M_list

def poly_mul_gpu_crt_generalized(A_host, B_host, target_len, mod_space, primes, G_list, M_list, inv_M_list):
    """CPU側で事前剰余を行い、任意の数の素数で安全に畳み込む"""
    n = 1
    while n < len(A_host) + len(B_host) - 1:
        n *= 2
        
    num_primes = len(primes)
    A_res = []
    
    for i in range(num_primes):
        P, G = primes[i], G_list[i]
        
        # [核心の修正]: GPUへ送る前に、CPUの多倍長演算でモジュロを適用し 64-bit 空間へ収める
        A_mod_P = [x % P for x in A_host]
        B_mod_P = [x % P for x in B_host]
        
        A_pad = cp.zeros(n, dtype=cp.uint64)
        B_pad = cp.zeros(n, dtype=cp.uint64)
        A_pad[:len(A_host)] = cp.asarray(A_mod_P, dtype=cp.uint64)
        B_pad[:len(B_host)] = cp.asarray(B_mod_P, dtype=cp.uint64)
        
        A_ntt = ntt_gpu(A_pad, P, G)
        B_ntt = ntt_gpu(B_pad, P, G)
        C_ntt = (A_ntt * B_ntt) % cp.uint64(P)
        C_inv = ntt_gpu(C_ntt, P, G, invert=True)
        A_res.append(C_inv[:target_len].get())
        
    result = [0] * target_len
    
    # 一般化 Garner のアルゴリズムによる復元
    for i in range(target_len):
        val = int(A_res[0][i])
        for j in range(1, num_primes):
            P = primes[j]
            t = ((int(A_res[j][i]) - val % P) * inv_M_list[j-1]) % P
            val = val + t * M_list[j-1]
            
        result[i] = val % mod_space
        
    return result

# =========================================================
# 3. メインコントローラ
# =========================================================
def get_v2(n):
    if n == 0: return 0
    return (n & -n).bit_length() - 1

def analyze_hybrid_10m(p, power=3):
    start_time = time.time()
    print(f"=== 1000万クラス対応 ハイブリッド GPU NTT エンジン ===")
    print(f"対象素数: p = {p}, 評価空間: p^{power}")
    
    mod_space = p ** power
    c = p - 2
    N = (c - 1) // 2

    # NTT変換長 n の決定
    target_max_len = N + 1
    req_n = 1
    while req_n < target_max_len * 2:
        req_n *= 2
    power_of_2 = (req_n - 1).bit_length()
    
    # 動的初期化 (10^7クラスでは 6 Prime を使用)
    num_primes = 6
    P_LIST, G_LIST = generate_ntt_primes(count=num_primes, min_power_of_2=power_of_2)
    M_LIST, INV_M_LIST = setup_garner(P_LIST)

    print("[処理] 基礎配列の生成")
    fact = [1] * (c + 2)
    for i in range(2, c + 2): fact[i] = (fact[i-1] * i) % mod_space
    inv_fact = [0] * (c + 2)
    inv_fact[c+1] = pow(fact[c+1], -1, mod_space)
    for i in range(c, -1, -1): inv_fact[i] = (inv_fact[i+1] * (i + 1)) % mod_space
    
    L_c = 2 ** get_v2(c + 1)
    inv_Lc = pow(L_c, -1, mod_space)

    B_tilde = [0] * (N + 1)
    B_tilde[0] = 2
    for i in range(1, N + 1): B_tilde[i] = inv_fact[2 * i]

    C_tilde = [0] * (N + 1)
    for M in range(0, N + 1): C_tilde[M] = (L_c * fact[c] * inv_fact[2 * M + 1]) % mod_space
    
    print("[処理] ニュートン法逆元計算 (GPU-CPU協調モード)")
    Y = [pow(B_tilde[0], -1, mod_space)]
    L = 1
    
    while L < N + 1:
        L *= 2
        v_len = min(len(B_tilde), L)
        B_sub = B_tilde[:v_len]
        
        mult1 = poly_mul_gpu_crt_generalized(B_sub, Y, L, mod_space, P_LIST, G_LIST, M_LIST, INV_M_LIST)
        
        temp = [(mod_space - x) % mod_space for x in mult1]
        temp[0] = (temp[0] + 2) % mod_space
        
        Y_next = poly_mul_gpu_crt_generalized(Y, temp[:L], L, mod_space, P_LIST, G_LIST, M_LIST, INV_M_LIST)
        Y = Y_next
        print(f"  ... 次数 L={L} 完了")
        
    I_tilde = Y[:N + 1]
    
    print("[処理] 最終畳み込み A = C * I")
    A_final = poly_mul_gpu_crt_generalized(C_tilde, I_tilde, N + 1, mod_space, P_LIST, G_LIST, M_LIST, INV_M_LIST)
    
    print("[処理] クンマー合同式 評価スキャン")
    irregular_count = 0
    undecided = []  # 法 p^power では精度不足で判定できなかった k
    for M_idx in range(N + 1):
        A_val = A_final[M_idx]
        m = N - M_idx
        two_m = 2 * m
        k = c - two_m + 1
        if k > p - 3: continue

        R_2m = (A_val * inv_fact[two_m]) % mod_space
        comb_c_2m = (fact[c] * inv_fact[two_m] * inv_fact[c - two_m]) % mod_space
        G_k_mod = (-k * R_2m * inv_Lc * pow(comb_c_2m, -1, mod_space)) % mod_space
        denom = (2 * (1 - pow(2, k, mod_space))) % mod_space

        vp = 0
        temp_d = denom
        if denom == 0:
            vp = power  # 法の中で完全に 0（付値は法の指数以上）
        else:
            while temp_d % p == 0:
                vp += 1
                temp_d //= p

        if vp == 0:
            B_k_mod = (G_k_mod * pow(denom, -1, mod_space)) % mod_space
            A0 = B_k_mod % p
            if A0 == 0:
                A1_val = (B_k_mod // p) % p
                A2_val = (B_k_mod // p**2) % p
                irregular_count += 1
                print(f"  [発見] 非正則ペア: k={k} | B_{k} ≡ 0 + {A1_val}*p + {A2_val}*p^2 (mod p^3)")
        else:
            reduced_power = power - vp
            if reduced_power > 0:
                reduced_mod = p ** reduced_power
                denom_prime = (denom // (p ** vp)) % reduced_mod
                G_k_prime = (G_k_mod // (p ** vp)) % reduced_mod
                B_k_reduced = (G_k_prime * pow(denom_prime, -1, reduced_mod)) % reduced_mod
                A0 = B_k_reduced % p
                if A0 == 0:
                    A1_val = (B_k_reduced // p) % p if reduced_power >= 2 else 0
                    A2_val = (B_k_reduced // p**2) % p if reduced_power >= 3 else 0
                    irregular_count += 1
                    print(f"  [発見] 非正則ペア(特異点): k={k} | B_{k} ≡ 0 + {A1_val}*p + {A2_val}*p^2 (mod p^{reduced_power})")
            else:
                undecided.append(k)

    elapsed = time.time() - start_time
    print(f"=== スキャン完了 ===")
    print(f"総計算時間: {elapsed:.4f} 秒")
    print(f"発見数: {irregular_count} 個")
    if undecided:
        print(f"判定不能（法 p^{power} では精度不足、法を上げて再計算が必要）: k = {undecided}")

if __name__ == "__main__":
    analyze_hybrid_10m(10000019, power=3)

=== 1000万クラス対応 ハイブリッド GPU NTT エンジン ===
対象素数: p = 10000019, 評価空間: p^3
[初期化] 変換長 2^24 に対応する NTT 素数を 6 個採掘します...
  採掘: P = 167772161    | G = 3
  採掘: P = 469762049    | G = 3
  採掘: P = 754974721    | G = 11
  採掘: P = 1107296257   | G = 10
  採掘: P = 1224736769   | G = 3
  採掘: P = 1711276033   | G = 29
[処理] 基礎配列の生成
[処理] ニュートン法逆元計算 (GPU-CPU協調モード)
  ... 次数 L=2 完了
  ... 次数 L=4 完了
  ... 次数 L=8 完了
  ... 次数 L=16 完了
  ... 次数 L=32 完了
  ... 次数 L=64 完了
  ... 次数 L=128 完了
  ... 次数 L=256 完了
  ... 次数 L=512 完了
  ... 次数 L=1024 完了
  ... 次数 L=2048 完了
  ... 次数 L=4096 完了
  ... 次数 L=8192 完了
  ... 次数 L=16384 完了
  ... 次数 L=32768 完了
  ... 次数 L=65536 完了
  ... 次数 L=131072 完了
  ... 次数 L=262144 完了
  ... 次数 L=524288 完了
  ... 次数 L=1048576 完了
  ... 次数 L=2097152 完了
  ... 次数 L=4194304 完了
  ... 次数 L=8388608 完了
[処理] 最終畳み込み A = C * I
[処理] クンマー合同式 評価スキャン
=== スキャン完了 ===
総計算時間: 295.1690 秒
発見数: 0 個


==================================================
>>> 新たなターゲット素数: 10000079 のスキャンを開始 <<<
==================================================
=== 1000万クラス対応 ハイブリッド GPU NTT エンジン ===
対象素数: p = 10000079, 評価空間: p^3
[初期化] 変換長 2^24 に対応する NTT 素数を 6 個採掘します...
  採掘: P = 167772161    | G = 3
  採掘: P = 469762049    | G = 3
  採掘: P = 754974721    | G = 11
  採掘: P = 1107296257   | G = 10
  採掘: P = 1224736769   | G = 3
  採掘: P = 1711276033   | G = 29
[処理] 基礎配列の生成
[処理] ニュートン法逆元計算 (GPU-CPU協調モード)
  ... 次数 L=2 完了
  ... 次数 L=4 完了
  ... 次数 L=8 完了
  ... 次数 L=16 完了
  ... 次数 L=32 完了
  ... 次数 L=64 完了
  ... 次数 L=128 完了
  ... 次数 L=256 完了
  ... 次数 L=512 完了
  ... 次数 L=1024 完了
  ... 次数 L=2048 完了
  ... 次数 L=4096 完了
  ... 次数 L=8192 完了
  ... 次数 L=16384 完了
  ... 次数 L=32768 完了
  ... 次数 L=65536 完了
  ... 次数 L=131072 完了
  ... 次数 L=262144 完了
  ... 次数 L=524288 完了
  ... 次数 L=1048576 完了
  ... 次数 L=2097152 完了
  ... 次数 L=4194304 完了
  ... 次数 L=8388608 完了
[処理] 最終畳み込み A = C * I
[処理] クンマー合同式 評価スキャン
  [発見] 非正則ペア: k=9815300 | B_9815300 ≡ 0 + 5425529*p + 5186638*p^2 (mod p^3)
=== スキャン完了 ===
総計算時間: 304.2846 秒
発見数: 1 個

==================================================
>>> 新たなターゲット素数: 10000103 のスキャンを開始 <<<
==================================================
=== 1000万クラス対応 ハイブリッド GPU NTT エンジン ===
対象素数: p = 10000103, 評価空間: p^3
[初期化] 変換長 2^24 に対応する NTT 素数を 6 個採掘します...
  採掘: P = 167772161    | G = 3
  採掘: P = 469762049    | G = 3
  採掘: P = 754974721    | G = 11
  採掘: P = 1107296257   | G = 10
  採掘: P = 1224736769   | G = 3
  採掘: P = 1711276033   | G = 29
[処理] 基礎配列の生成
[処理] ニュートン法逆元計算 (GPU-CPU協調モード)
  ... 次数 L=2 完了
  ... 次数 L=4 完了
  ... 次数 L=8 完了
  ... 次数 L=16 完了
  ... 次数 L=32 完了
  ... 次数 L=64 完了
  ... 次数 L=128 完了
  ... 次数 L=256 完了
  ... 次数 L=512 完了
  ... 次数 L=1024 完了
  ... 次数 L=2048 完了
  ... 次数 L=4096 完了
  ... 次数 L=8192 完了
  ... 次数 L=16384 完了
  ... 次数 L=32768 完了
  ... 次数 L=65536 完了
  ... 次数 L=131072 完了
  ... 次数 L=262144 完了
  ... 次数 L=524288 完了
  ... 次数 L=1048576 完了
  ... 次数 L=2097152 完了
  ... 次数 L=4194304 完了
  ... 次数 L=8388608 完了
[処理] 最終畳み込み A = C * I
[処理] クンマー合同式 評価スキャン
=== スキャン完了 ===
総計算時間: 298.3798 秒
発見数: 0 個

==================================================
>>> 新たなターゲット素数: 10000121 のスキャンを開始 <<<
==================================================
=== 1000万クラス対応 ハイブリッド GPU NTT エンジン ===
対象素数: p = 10000121, 評価空間: p^3
[初期化] 変換長 2^24 に対応する NTT 素数を 6 個採掘します...
  採掘: P = 167772161    | G = 3
  採掘: P = 469762049    | G = 3
  採掘: P = 754974721    | G = 11
  採掘: P = 1107296257   | G = 10
  採掘: P = 1224736769   | G = 3
  採掘: P = 1711276033   | G = 29
[処理] 基礎配列の生成
[処理] ニュートン法逆元計算 (GPU-CPU協調モード)
  ... 次数 L=2 完了
  ... 次数 L=4 完了
  ... 次数 L=8 完了
  ... 次数 L=16 完了
  ... 次数 L=32 完了
  ... 次数 L=64 完了
  ... 次数 L=128 完了
  ... 次数 L=256 完了
  ... 次数 L=512 完了
  ... 次数 L=1024 完了
  ... 次数 L=2048 完了
  ... 次数 L=4096 完了
  ... 次数 L=8192 完了
  ... 次数 L=16384 完了
  ... 次数 L=32768 完了
  ... 次数 L=65536 完了
  ... 次数 L=131072 完了
  ... 次数 L=262144 完了
  ... 次数 L=524288 完了
  ... 次数 L=1048576 完了
  ... 次数 L=2097152 完了
  ... 次数 L=4194304 完了
  ... 次数 L=8388608 完了
[処理] 最終畳み込み A = C * I
[処理] クンマー合同式 評価スキャン
  [発見] 非正則ペア: k=8900288 | B_8900288 ≡ 0 + 8839490*p + 3648907*p^2 (mod p^3)
=== スキャン完了 ===
総計算時間: 296.1584 秒
発見数: 1 個
```
---

## 参考文献 (References)

[1] Washington, L. C. (1997). *Introduction to Cyclotomic Fields* (2nd ed.). Springer.
[2] Kummer, E. E. (1850). "Allgemeiner Beweis des Fermat'schen Satzes...". *Journal für die reine und angewandte Mathematik*, 40, 130-138.
[3] von Staudt, K. G. C. (1840). "Beweis eines Lehrsatzes, die Bernoullischen Zahlen betreffend." *Journal für die reine und angewandte Mathematik*, 21, 372-374.
[4] Clausen, T. (1840). "Lehrsatz aus einer Abhandlung über die Bernoullischen Zahlen." *Astronomische Nachrichten*, 17(22), 351-352.
[5] Knuth, D. E. (1993). "Johann Faulhaber and sums of powers." *Mathematics of Computation*, 61(203), 277-294.
[6] Comtet, L. (1974). *Advanced Combinatorics: The Art of Finite and Infinite Expansions*. Springer.
[7] Cohen, H. (1993). *A Course in Computational Algebraic Number Theory*. Springer.
[8] Buhler, J. P., Crandall, R. E., Ernvall, R., & Metsänkylä, T. (1993). "Irregular primes and cyclotomic invariants to four million." *Mathematics of Computation*, 61(203), 151-153.
[9] Hart, W., Harvey, D., & Ong, W. (2017). "Irregular primes to two billion." *Mathematics of Computation*, 86(308), 3031-3049.
[10] Harvey, D. (2010). "A multimodular algorithm for computing Bernoulli numbers." *Mathematics of Computation*, 79(272), 2361-2370.
[11] Kellner, B. C. (2007). "On irregular prime power divisors of the Bernoulli numbers." *Mathematics of Computation*, 76(257), 405-441.
[12] Buhler, J. P., Crandall, R. E., & Sompolski, R. W. (1992). "Irregular primes to one million." *Mathematics of Computation*, 59(200), 717-722.
[13] Buhler, J. P., & Harvey, D. (2011). "Irregular primes to 163 million." arXiv:0912.2121.