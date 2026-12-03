## 题面

对每个整数 $n \geqslant 1$，记 $s_{n}$ 为由下式定义的函数 $Z \rightarrow R$

$$
s _ {n} (k) = \left\{ \begin{array}{l l} (1 - k) ^ {n (1 - k)} & \text{若 } k \leqslant - 1 \\ 1 & \text{若 } k = 0 \\ (k + 1) ^ {- (k + 1) / n} & \text{若 } k \geqslant 1. \end{array} \right.
$$

记 S 为函数 $s_n$ 所成的集合。

**a)** 对每个整数 $n \geqslant 1$ 及每个 $(k_{1}, k_{2}) \in \mathbf{Z}^{2}$，有 $s_{4n}(k_{1})s_{4n}(k_{2}) \geqslant s_{n}(k_{1} + k_{2})$。

**b)** 对于 $f \in \mathbf{C}(\mathrm{T})$，记 $(a_k(f))_{k \in \mathbf{Z}}$ 为 $f$ 在 0 处的 Laurent 展开的系数。对于每个 $s \in \mathrm{S}$ 和每个 $f \in \mathbf{C}(\mathrm{T})$，级数

$$
\sum_ {k \in \mathbf {Z}} | a _ {k} (f) | s (k)
$$

收敛，并且集合

$$
\mathcal {V} (s, \varepsilon) = \{f \in \mathbf {C} (\mathrm{T}) | \sum_ {k \in \mathbf {Z}} | a _ {k} (f) | s (k) <   \varepsilon \}
$$

对 $s \in S$ 和 $\varepsilon > 0$ 定义的这些集合，构成 $\mathbf{C}(T)$ 上某个局部凸拓扑的 0 的开邻域基本系。乘法 $\mathbf{C}(T) \times \mathbf{C}(T) \to \mathbf{C}(T)$ 关于此拓扑是连续的。

**c)** 上一问题中定义的拓扑可度量化但不完备。

$d)$ 对于 $f \in \mathbf{C}(\mathrm{T})^*$，记 $\varrho(f)$ 为映射 $g \mapsto fg$，从 $\mathbf{C}(\mathrm{T})$ 到 $\mathbf{C}(\mathrm{T})$。映射 $\varrho$ 是 $\mathbf{C}(\mathrm{T})^*$ 在局部凸空间 $\mathbf{C}(\mathrm{T})$ 中的连续表示。

**e)** 表示 $\varrho$ 是不可约的。

## 解答

这里 $\mathbb C(T)$ 是一个变量 $T$ 的有理函数域；其元素在 $T=0$ 附近都有 Laurent 展开。

**(a)** 令 $F(m)=(m+1)\log(m+1)$（$m\ge0$），$F(0)=0$。它递增，且 $F(a+b)\le4(F(a)+F(b))$，因为若 $m=\max(a,b)\ge1$，有 $2m+1\le 2(m+1)$、$2m+1\le(m+1)^2$，所以 $F(2m)\le4F(m)$。对非负指标 $k$，$\log s_n(k)=-F(k)/n$；对非正指标则为 $nF(-k)$。两指标都非负时，$F(k_1)+F(k_2)\le2F(k_1+k_2)$，足以给所求。两指标都非正时，用上面的四倍估计。异号时写作 $-a,b$，$a,b\ge0$。若 $b\le a$，左侧对数为 $4nF(a)-F(b)/(4n)\ge nF(a-b)$。若 $b\ge a$，需验证 $F(b)\le16n^2F(a)+4F(b-a)$，亦由四倍估计得到。

**(b)** 有理函数 Laurent 展开的负次部分有限，非负系数满足某个指数上界 $|a_k(f)|\le C R^k$（在小正半径圆周用 Cauchy 估计）。$s_n(k)$ 正向衰减快于任意指数，故 $p_n(f)=\sum_k|a_k(f)|s_n(k)$ 有限，且为范数。$p_n$ 随 $n$ 递增，故题列单个范数球已组成由这族范数定义的零邻域基。Laurent 乘积按系数为卷积，(a) 及绝对求和给出
$$
p_n(fg)\le p_{4n}(f)p_{4n}(g).
$$
由此乘法在零附近连续，展开 $(f+h)(g+k)$ 即得处处联合连续。

**(c)** 递增可数族 $p_n$ 分离点，所以可用度量 $\sum_{n\ge1}2^{-n}\min(1,p_n(f-g))$。但 $\sum_{k=0}^N T^k/k!$ 对每个 $p_n$ 都是 Cauchy。由于每个固定的系数泛函连续，若列在有理函数域收敛，则极限无负次项，Taylor 系数全为 $1/k!$，在零附近等于 $e^T$。一个有理函数若等于 $e^T$ 就由解析延拓无极点而为多项式，矛盾。

**(d)** 对每个 $f\ne0$，乘法算子有连续逆，即乘以 $f^{-1}$。上面的联合连续性给出所求连续作用，且 $\varrho(fg)=\varrho(f)\varrho(g)$。若要求 $\mathbb C(T)^\times$ 本身为拓扑群，可赋予它由 $f\mapsto(f,f^{-1})$ 诱导的群拓扑；乘法与取逆均连续，且同一作用仍连续。单纯的代数子空间拓扑不使取逆连续：例如 $1+j^{-1}T^{-1}\to1$，但各倒数的 Laurent 常数项为零。

**(e)** 若一个不变线性子空间含 $g\ne0$，对任意 $h\ne0$，乘以 $h/g$ 即可将 $g$ 送到 $h$。故任何非零不变子空间都是全空间，尤其没有非平凡闭不变子空间。

---
