## 题面

设 $(r_n)$ 是有限实数 $>0$ 的递增序列，满足 $\lim r_n = +\infty$ 。对每个有限实数 $r > 0$ ，用 $\mathbf{N}(r)$ 表示最大指标 $n$ ，它满足 $r_n \leqslant r$ 。试证

$$
\limsup _ {r \to \infty} \frac {\mathrm{N} (r)}{r} = \limsup _ {n \to \infty} \frac {n}{r _ {n}}, \quad \liminf _ {r \to \infty} \frac {\mathrm{N} (r)}{r} = \liminf _ {n \to \infty} \frac {n}{r _ {n}}.
$$

## 解答

充分大的 $r$ 存在 $N=N(r)$，且 $N\to\infty$。此时 $r_N\le r<r_{N+1}$，故
\[
\frac{N+1}{r_{N+1}}-\frac1{r_{N+1}}\le\frac{N}{r}\le\frac{N}{r_N}.
\]
这给出上极限的 $\le$ 方向、下极限的 $\ge$ 方向。对上极限的反向，令 $r=r_n$，有 $N(r)\ge n$。对下极限的反向，令 $r=r_n(1-1/n)$（$n>1$），则 $r\to\infty$、$N(r)\le n-1$，故 $N(r)/r\le n/r_n$。这也处理了 $r_n$ 有重复的情形。

---
