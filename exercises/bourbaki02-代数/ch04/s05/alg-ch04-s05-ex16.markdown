## 题面

设 E 和 F 是交换环 $k$ 上的两个模，并令 $p$ 为一个整数 $\geqslant 0$ 。

a) 证明如果 $p \leqslant 2$，映射 $\lambda_p$——即 $\operatorname{Hom}(\Gamma_p(E), F)$ 到 $F^E$ 中的、把 $\sigma$ 对应到映射 $\sigma \circ \gamma_p$ 的映射——是单射。

b) 证明 $\lambda_1$ 以 $\operatorname{Hom}_k(E, F)$ 为像。证明 $\lambda_2$ 的像是所有满足下列条件的映射 $g$ （从 $E$ 到 $F$ 中）的集合：

(i) $g(ax) = a^2 g(x)$ 对任意 $a \in k$ 与 $x \in E$ 成立；

(ii) 映射 $(x, y) \mapsto g(x + y) - g(x) - g(y)$ 是 $E \times E$ 到 $F$ 中的一个双线性映射。c) 证明如果 $E$ 是一个自由 $k$ -模，则 $\lambda_p$ 的像是模 $\operatorname{Pol}_k^p(E, F)$ ，即 $p$ 次齐次多项式映射（从 $E$ 到 $F$ 中）所成的模。

## 解答

**(a)** $\Gamma_0(E)=k$，由 $\gamma_0(x)=1$ 生成。$\Gamma_1(E)$ 由 $\gamma_1(E)$ 生成。$\Gamma_2(E)$ 的生成单项式或者是 $\gamma_2(x)$，或者是 $\gamma_1(x)\gamma_1(y)$，而后者等于 $\gamma_2(x+y)-\gamma_2(x)-\gamma_2(y)$。因此在这三个次数中，$\gamma_p(E)$ 都张成 $\Gamma_p(E)$，从而 $\lambda_p$ 单射。

**(b)** 由第 2 题，$\gamma_1:E\to\Gamma_1(E)$ 是线性同构，故 $\lambda_1$ 的像恰为线性映射。若 $g=\sigma\gamma_2$，标量关系给出 (i)，而

$$
g(x+y)-g(x)-g(y)=\sigma\bigl(\gamma_1(x)\gamma_1(y)\bigr)
$$

是双线性的，给出 (ii)。

反过来，设 $g$ 满足两条件，记其极化为 $b(x,y)=g(x+y)-g(x)-g(y)$。它是对称双线性映射，且 $b(x,x)=g(2x)-2g(x)=2g(x)$。在 $B=k\oplus E\oplus F$ 上定义乘法

$$
(a,x,u)(c,y,v)=(ac,\,ay+cx,\,av+cu+b(x,y)).
$$

它是结合交换含幺代数。为见结合性，只需在标量项和正次项上分别检查：标量作用与双线性相容，三个正次因子的两种乘积均为零，因为两个正次因子的乘积已在 $F$ 中。称三个直和项的次数分别为 $0,1,2$。

将 $x$ 送到指数型序列，其正次坐标依次为 $x$、$g(x)$、$0,0,\ldots$，前两项分别嵌入 $E,F$，零次坐标为 $1$。指数型乘积中唯一可能非零的正次乘积是 $x^2=b(x,x)=2g(x)$，正合所需关系。分幂标量公式由 (i) 给出，而分幂加法的二次公式由 $b$ 的定义给出，其他次数直接成立。故这是到 $\mathcal E(B)$ 的线性映射。由第 2 题的泛性质得 $\Gamma(E)\to B$，其中 $\gamma_2(x)$ 被送到 $g(x)$。限制到次数 $2$，得到 $\sigma:\Gamma_2(E)\to F$，故 $g$ 在 $\lambda_2$ 的像中。

**(c)** 若 $E$ 自由，第 8 题给出 $\Gamma_p(E)\simeq \operatorname{TS}^p(E)$，将 $\gamma_p(x)$ 送到 $x^{\otimes p}$。因此 $\lambda_p$ 的像恰是形如 $x\mapsto h(x^{\otimes p})$ 的映射，其中 $h:\operatorname{TS}^p(E)\to F$ 线性。正文第 9 号命题 13 的刻画正说明这类映射是 $p$ 次齐次多项式映射。也可在基 $e_i$ 上直接看出：这些映射在 $\sum_i a_i e_i$ 处的值为 $\sum_{|\alpha|=p}a^\alpha h(\prod_i \gamma_{\alpha(i)}(e_i))$，其中各系数可任意指定。这就是同一个多项式映射模。

---
