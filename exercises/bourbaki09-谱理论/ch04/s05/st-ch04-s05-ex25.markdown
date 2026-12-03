## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

我们沿用前面诸习题的记号；特别地，我们考虑实数序列 $\boldsymbol{\mu} = (\mu_{n})_{n \in \mathbf{N}}$ ，它满足条件 (24) 且使半双线性形式 $b_{\mu}$ 分离。

假设 $\mu_{0}=1$ ，且卡尔曼条件成立，即通项为 $\mu_{2n}^{-1/(2n)}$ （$n\geqslant1$ ）的级数发散。 a) 我们有

$$
\mu_ {2 n} ^ {- 1 / (2 n)} \leqslant (a _ {0} \dots a _ {n - 1}) ^ {- 1 / n} \leqslant \frac {e}{n ^ {2}} \sum_ {j = 1} ^ {n} \frac {j}{a _ {j - 1}}
$$

对每个整数 $n \geqslant 1$ 成立。（为建立第二个不等式，可以证明并利用不等式 $(n/e)^{n} \leqslant n!$ （$n \geqslant 1$ ）。）

**b)** 通项为 $a_{n}^{-1}$ （$n \geqslant 1$ ）的级数发散。

**c)** 存在唯一的测度 $\nu \in \mathcal{M}_{\mathrm{m}}(\mathbf{R})$ ，满足 $\nu(x^n) = \mu_n$ （对所有 $n \in \mathbf{N}$ ）。

## 解答

**(a)** $\mu_0=1$。由第 23 题的递推，$X^n$ 在正交基展开中的 $p_n$ 系数为 $a_0\cdots a_{n-1}$，故 $\sqrt{\mu_{2n}}=\|X^n\|\ge a_0\cdots a_{n-1}$，得到第一个不等式。对正数 $j/a_{j-1}$ 用算术平均数大于等于几何平均数，得
$$
(a_0\cdots a_{n-1})^{-1/n}
\le \frac{\sum_{j=1}^n j/a_{j-1}}{n(n!)^{1/n}}.
$$
递增函数 $\log t$ 的积分给出 $\log(n!)\ge \int_1^n\log t\,dt=n\log n-n+1$，故 $(n!)^{1/n}\ge n/e$，即第二个不等式。

**(b)** 若 $\sum_{j\ge1} a_{j-1}^{-1}<\infty$，交换非负级数的求和次序，且 $\sum_{n\ge j}n^{-2}\le 2/j$，则
$$
\sum_{n\ge1}\frac1{n^2}\sum_{j=1}^n\frac{j}{a_{j-1}}
=\sum_{j\ge1}\frac{j}{a_{j-1}}\sum_{n\ge j}n^{-2}
\le2\sum_{j\ge1}a_{j-1}^{-1}<\infty.
$$
由 (a) 与 Carleman 条件矛盾。删掉有限项不改变发散性。

**(c)** 存在性由第 21 题的 Hamburger 矩构造给出，唯一性由 (b) 及第 24 题 (f) 给出。

---
