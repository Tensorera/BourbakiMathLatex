## 题面

\* 设 $\pi(x)$ 为小于实数 $x > 0$ 的素数的个数。对于每个整数 $n > 0$ ，证明

$$
n ^ {\pi (2 n) - \pi (n)} \leqslant \binom {2 n} {n} \leqslant (2 n) ^ {\pi (2 n)}
$$

（注意 $\binom{2n}{n}$ 是所有素数 $q$ （满足 $n < q \leqslant 2n$ ）的乘积的倍数）；另一方面，利用习题19证明 $\binom{2n}{n}$ 整除乘积 $\prod p^{r(p)}$ ，其中 $p$ 遍历素数集合 $\leqslant 2n$ ，而 $r(p)$ 是满足 $p^{r(p)} \leqslant 2n$ 的最大整数。由此结果推出存在两个实数 $a$ 和 $b$ 使得 $0 < a < b$ 且

$$
a n (\log n) ^ {- 1} \leqslant \pi (n) \leqslant b n (\log n) ^ {- 1}
$$

（注意 $2^{2n}(2n + 1)^{-1} \leqslant (2n)! (n!)^{-2} \leqslant 2^{2n}$ ). \*

$^{1}$ 已证明 $\pi(x) \sim \frac{x}{\log x}$ 当 x 趋于 $+\infty$ 时（参见例如 A. E. INGHAM，《素数的分布》（剑桥丛刊，第 30 号），剑桥大学出版社，1932 年）。

## 解答

题面采用 $\pi(x)=\#\{p:p<x\}$。按此约定，第一组不等式的上界从 $n\ge2$ 起成立，$n=1$ 时右边为 $1$ 而 $\binom21=2$。渐近界可表述为所有 $n\ge3$，因为 $\pi(2)=0$。若改用 $p\le x$ 的计数约定，第一组界在 $n=1$ 也成立。

记 $C_n=\binom{2n}{n}$。每个 $n<p\le2n$ 的素数都整除 $C_n$。若 $n\ge2$ 不是素数，则 $2n$ 也不是素数，故这些素数恰有 $\pi(2n)-\pi(n)$ 个。若 $n\ge3$ 是素数，则这个差额另外计入了 $n$。此时利用
$$
\frac{C_n}{n+1}=C_n-\binom{2n}{n+1}\in\mathbb Z.
$$
因为 $n+1$ 是偶合数，其素因子均小于或等于 $n$，故 $n+1$ 与上述大素数的积互素；它给出额外的至少 $n$ 的乘因子。这样仍有 $n^{\pi(2n)-\pi(n)}\le C_n$。$n=1,2$ 的下界直接核算。

另一方面，第 19 题给出
$$
v_p(C_n)=\sum_{k\ge1}\left(\left\lfloor\frac{2n}{p^k}\right\rfloor-2\left\lfloor\frac{n}{p^k}\right\rfloor\right).
$$
每个括号为 $0$ 或 $1$，且仅在 $p^k\le2n$ 时可能非零，故 $v_p(C_n)\le r(p)$。于是 $C_n$ 整除题给的乘积，其每个因子至多 $2n$。对 $n\ge2$，$2n$ 不为素数，得到 $C_n\le(2n)^{\pi(2n)}$。

因为 $C_n$ 是 $\sum_{j=0}^{2n}\binom{2n}j=2^{2n}$ 的最大项，
$$
\frac{2^{2n}}{2n+1}\le C_n\le2^{2n}.
$$
与 $C_n$ 的素数上界合并可知
$$
\pi(2n)\ge\frac{2n\log 2-\log(2n+1)}{\log(2n)}.
$$
用 $n=\lfloor N/2\rfloor$ 并由单调性，可取某个 $a>0$ 使 $\pi(N)\ge aN/\log N$ 对充分大的 $N$ 成立。

反方向，两种 $C_n$ 的界给出
$$
\pi(2n)-\pi(n)\le 2n\,\frac{\log2}{\log n}\quad(n\ge2).
$$
取 $n=2^j$ 后对 $1\le j<k$ 求和，得 $\pi(2^k)\le \sum_{j=1}^{k-1}2^{j+1}/j$。$j\le k/2$ 的部分至多常数乘 $2^{k/2}$，其余部分至多常数乘 $2^k/k$。故 $\pi(2^k)=O(2^k/k)$。将任意 $N$ 上界于相邻的较大二次幂，便得 $\pi(N)\le bN/\log N$。最后调整 $a,b$ 以包含有限个 $N\ge3$ 的小值，并保证 $0<a<b$。

---
