## 题面

设 $n$ 为整数 $> 0$，并令 $\Gamma(\mathbf{Z}/n\mathbf{Z})$ 为 $\mathbf{Z}$ -模 $\mathbf{Z}/n\mathbf{Z}$ 的伽马代数（练习 2）。证明对每个 $p > 0$ ， $\Gamma_p(\mathbf{Z}/n\mathbf{Z})$ 同构于 $\mathbf{Z}$ 关于由整数 $n^k((k, p - k))$ （其中 $1 \leqslant k \leqslant p$）所生成的子群所成的商群。证明若 $p$ 与 $n$ 是不同的素数，则 $\Gamma_p(\mathbf{Z}/n\mathbf{Z})$ 是 $n$ 阶循环群。证明若 $n$ 是偶数，则 $\Gamma_2(\mathbf{Z}/n\mathbf{Z})$ 是 $2n$ 阶循环群。

## 解答

对满射 $\mathbf Z\to\mathbf Z/n\mathbf Z$ 应用第 2 题 (f)。所得代数商的核由 $\gamma_k(na)=(na)^kT^{(k)}$ 生成，其中 $a\in\mathbf Z$、$k>0$。等价地，核由 $n^kT^{(k)}$ 生成，因为可取 $a=1$，而其他元素只是它们的整数倍。

在次数 $p>0$ 中，此理想由 $n^kT^{(k)}$ 与 $T^{(p-k)}$ 的积张成，$1\leqslant k\leqslant p$。由第 5 题的乘积公式，这些积为

$$
n^k\binom pk\,T^{(p)}.
$$

又次数 $p$ 只有这个基元素。因此所求分次部分正是 $\mathbf Z$ 关于题中这些整数生成的子群的商。

若 $p,n$ 为不同素数，这些整数全被 $n$ 整除。$k=1,p$ 时分别得到 $np,n^p$，其最大公约数为 $n$。所以所有整数的最大公约数为 $n$，得到 $n$ 阶循环群。若 $n$ 为偶数，对 $p=2$ 得到两个整数 $2n,n^2$，最大公约数为 $2n$，故这时为 $2n$ 阶循环群。

---
