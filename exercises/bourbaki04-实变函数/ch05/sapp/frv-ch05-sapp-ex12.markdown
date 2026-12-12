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

以 $\alpha(0)=0$ 记数位和。

**a)** 原书精确式有误，例如 $n=2$ 时 $A_1(2)=2$ 而右侧为 $3$。正确式如下。设 $n$ 的非零位为 $k_1>\cdots>k_s$。把 $0\le j<n$ 按首次小于 $n$ 的二进位归类。在 $k_i$ 首次变小的块上，高位有 $i-1$ 个一，低 $k_i$ 位全取，故
$$
A_1(n)=s+\sum_{i=1}^s\left((i-1)2^{k_i}+k_i2^{k_i-1}\right).
$$
若 $m=\lfloor\log_2 n\rfloor$，则 $i-1\le m-k_i$，且 $\sum_{k=0}^m(m-k)2^k=O(2^m)$。因此 $A_1(n)=mn/2+O(n)=\frac12n\log_2n+O(n)$，蕴涵题给的渐近式。

**b)** $0\le j<2^m$ 与长度 $m$ 的二进串对应，恰有 $\binom mk$ 个串具 $k$ 个一。按 $k$ 分组求和即可。

**c)** 若 $m=2^r-1$，$m-j$ 是 $j$ 在 $r$ 位中的逐位补码，故 $\alpha(m-j)+\alpha(j)=r$。配对二项式权重得
$$
A_2(2^m)=1+\sum_{j=0}^m\binom mj\alpha(j)=1+r2^{m-1}.
$$
题面少了端点 $j=2^m$ 的贡献 $1$。由于 $\log_2\log(2^m)=\log_2 m+O(1)\sim r$，题给等价式成立。

**d)** 令 $m=2^r$。由 Pascal 恒等式和 $\alpha(j+1)-\alpha(j)=1-\Delta(j+1)$，
$$
A_2(2^m)=2A_2(2^{m-1})-1+2^{m-1}
-\sum_{j=0}^{m-1}\binom{m-1}{j}\Delta(j+1).
$$
其中 $\Delta(j+1)$ 是 $j$ 尾部连续的二进制一的个数。它在偶数 $j$ 处为零，其余处至多为 $r$。故二项式和至多 $r2^{m-2}$，这是所需的上界（原式另漏常数 $-1$）。由 c)，
$$
A_2(2^m)\ge\tfrac32r2^{m-1}+2^{m-1}+1.
$$
设 $R(n)=n\log\log n/(2\log2)$。比值 $A_2(n)/R(n)$ 沿 c) 的点趋于 $1$，沿 d) 的点下极限至少为 $3/2$。若有与 $A_2(n)$ 等价的 (H) 函数，则它与 $R(x)$ 的商也为 (H) 函数，因而在无穷远有扩充实数极限。这与两条子列矛盾。

---
