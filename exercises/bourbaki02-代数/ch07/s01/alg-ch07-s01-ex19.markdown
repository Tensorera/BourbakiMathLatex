## 题面

对每个整数 $n > 0$ ，证明素数 $p$ 在 $n!$ 的素因子分解中的指数是 $\sum_{k=1}^{\infty} [np^{-k}]$ （其中只有有限多个非零项）。

## 解答

在 $n!$ 中，任一个因子 $j$ 对 $p$ 的指数贡献为 $v_p(j)=\sum_{k\ge1}\mathbf1_{\{p^k\mid j\}}$。求和并先固定 $k$，$1,\ldots,n$ 中恰有 $\lfloor n/p^k\rfloor$ 个 $p^k$ 的倍数，故
$$
v_p(n!)=\sum_{k\ge1}\left\lfloor n/p^k\right\rfloor.
$$
当 $p^k>n$ 时相应项为零，所以该和是有限的。

---
