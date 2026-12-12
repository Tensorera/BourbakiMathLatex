## 题面

证明级数 $\sum_{n=1}^{\infty} \frac{e_n(x)}{e_n(n)}$ 在 $\mathbf{R}$ 的每个紧子集上一致收敛，且其和 $f(x)$ 满足： $f(x) \gg e_n(x)$ 对每个整数 $n$ 成立。

## 解答

固定紧集上的上界 $M\ge0$。当 $n>M$ 时，$e_{n-1}'(x)\ge1$ 对 $x\in[M,n]$ 成立，故
$$
0\le e_n(x)/e_n(n)\le e_n(M)/e_n(n)
=\exp(e_{n-1}(M)-e_{n-1}(n))\le e^{M-n}.
$$
Weierstrass 判别给出紧上一致收敛。对固定 $j$，和至少为 $e_{j+1}(x)/e_{j+1}(j+1)$，其与 $e_j(x)$ 之比趋于无穷。

---
