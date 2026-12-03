## 题面

a) 设 $\mathbf{f}$ 是有界开区间 $]a$ , $b[$ 上的规则函数；假设存在实函数 $g$，在 $]a$ , $b[$ 上递减，使得 $\| \mathbf{f}(x) \| \leqslant g(x)$（在 $]a$ , $b[$ 上），且积分 $\int_{a}^{b} g(t) dt$ 收敛。证明：若 $(\varepsilon_n)$ 是一个数列，$>0$、趋于 0，且满足 $\inf_{n > 1} n \varepsilon_n > 0$，则

$$
\lim _ {n \rightarrow + \infty} \frac {1}{n} \sum_ {k = 1} ^ {n - 1} \mathbf {f} \left(a + \varepsilon_ {n} + k \frac {b - a}{n}\right) = \int_ {a} ^ {b} \mathbf {f} (t) d t.\tag{*}
$$

b) 给出一个实规则函数 f（> 0，在 $[0,1]$ 上）的例子，使积分 $\int_{0}^{1} f(t) dt$ 收敛，而关系式 (*) 对 $\varepsilon_{n} = 1/n$ 不成立（取 f 使它在 $x = 2^{-p}$ 处的值为 $2^{2p}$）。

c) 在与 a) 相同的假设下，证明

$$
\lim _ {n \rightarrow + \infty} \frac {1}{n} \sum_ {k = 1} ^ {n} (- 1) ^ {k} \mathbf {f} \left(a + k \frac {b - a}{n}\right) = 0.
$$

## 解答

---
