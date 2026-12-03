## 题面

对每个整数 $n > 0$ ，设 $n = \sum_{k=0}^{\infty} \varepsilon_k 2^k$ 是 $n$ 的二进展开（ $\varepsilon_k$ 是整数，除有限个指标外均为零， $0 \leqslant \varepsilon_k \leqslant 1$ ）。令

$$
\alpha (n) = \sum_ {k = 0} ^ {\infty} \varepsilon_ {k}, \quad \mathrm{A} _ {1} (n) = \sum_ {j = 1} ^ {n} \alpha (j), \quad \mathrm{A} _ {2} (n) = \sum_ {j = 1} ^ {n} \alpha (\alpha (j)).
$$

a) 证明公式 $\mathrm{A}_1(n) = \sum_{k=0}^{\infty}(k+2)\varepsilon_k 2^{k-1}$ 。由此推出公式

$$
\mathrm{A} _ {1} (n) = \frac {n}{2} \frac {\log n}{\log 2} + o (n \log \log n)
$$

其中 $n$ 无限增大（把表示 $\mathrm{A}_1(n)$ 的和分解成两部分：第一个和中指标 $k$ 从 0 变到 $\mu(n)$ ，第二个和中从 $\mu(n)$ 变到 $n_1$ ，这里 $n_1$ 是数 $k$ （使 $\varepsilon_k \neq 0$ ）中最大者，而 $\mu(n)$ 取得适当；用 V, p.~239 的命题 6 估计第一个和的上界，然后估计第二个和与 $n_1n / 2$ 之差。

b) 建立关系式

$$
\sum_ {j = 0} ^ {2 ^ {m} - 1} f (\alpha (j)) = \sum_ {k = 0} ^ {m} \binom {m} {k} f (k)
$$

其中 $f$ 是定义在 $\mathbf{N}$ 上的任意函数（对给定的 $k$ ，考察 $j < 2^{m}$ 中使 $\alpha(j) = k$ 的个数）。

c) 对 $m = 2^r - 1$ ，证明 $\alpha(m - j) + \alpha(j) = r$ 。由此并借助 $b$ ) 推出

$$
\mathrm{A} _ {2} (2 ^ {m}) = r 2 ^ {m - 1} \sim \frac {2 ^ {m} \log \log 2 ^ {m}}{2 \log 2}.
$$

d) 对 $m = 2^{r}$ ，证明

$$
\mathrm{A} _ {2} (2 ^ {m}) = 2 \mathrm{A} _ {2} (2 ^ {m - 1}) + 2 ^ {m - 1} - \sum_ {j = 0} ^ {m - 1} \binom {m - 1} {j} \Delta (j + 1)
$$

其中我们令 $\alpha(n+1)-\alpha(n)=1-\Delta(n+1)$ （对所有 $n$ ；利用 $b$ ）以及关系式 $\alpha(2^{k}+r)=\alpha(r)+1$ （对 $r<2^{k}$ ））。证明 $\sum_{j=0}^{m-1}\binom{m-1}{j}\Delta(j+1)\leqslant r^{m-2}$ （注意 $\Delta(j+1)=0$ （若 $j$ 为偶数），且 $\Delta(j+1)\leqslant\log j/\log 2$ 对所有 $j$ 成立）。借助 $c$ ) 推出

$$
\mathrm{A} _ {2} (2 ^ {m}) \geqslant \frac {3}{2} r 2 ^ {m - 1} \geqslant \frac {3}{2} \frac {2 ^ {m} \log \log 2 ^ {m}}{2 \log 2}.
$$

由 $c$ ) 与这个关系式断定： $\mathrm{A}_2(n)$ 当 $n$ 趋于 $+\infty$ 时不等价于任何 (H) 函数。

## 解答

---
