## 题面

设 A 是一个环，M 是一个 A-模， $x = (x_1, \ldots, x_n)$ 是 A 的元素的一个序列。

$$
(X, p p. 1 7 5 - 1 7 7,
$$

$$
\mathrm{E} _ {p q} ^ {2} = \operatorname{Tor} _ {p} ^ {\mathrm{A}} \left(\mathrm{H} _ {q} (\boldsymbol {x}, \mathrm{A}) \right.
$$

b) 设 $p$ 为一个整数 $\leqslant n$ ；令 $x' = (x_1, \ldots, x_p)$ 和 $x'' = (x_{p+1}, \ldots, x_n)$ 。证明存在一个谱序列 E，使得 'E $_{pa}^{2}$ = H $_{p}$ x'`, H $_{a}$ (x', M))，收敛到 H。(x, M)。

## 解答

据法文原书第 207 页，截断的 (a) 要证 $E^2_{pq}=\operatorname{Tor}^A_p(H_q(x,A),M)$ 的谱序列收敛到 $H_{p+q}(x,M)$；(b) 的两组指标分别来自两段 Koszul 复形。

**(a)** 取 $M$ 的自由分解 $P_\bullet\to M$，考虑第一象限双复形 $P_p\otimes_A K_q(x,A)$。先沿 $p$ 取同调，因为 $K_q(x,A)$ 自由，所得只在 $p=0$，并给出 $K(x,M)$，故总同调为 $H_\bullet(x,M)$。另一滤过先沿 $q$ 取同调，因 $P_p$ 自由，所得 $P_p\otimes_A H_q(x,A)$；再沿 $p$ 取同调即题给 $\operatorname{Tor}$。第一象限保证每个总次数的滤过有限，因而收敛。

**(b)** 令 $C_{ij}=K_i(x'',A)\otimes_A K_j(x',M)$，两个微分按总复形符号约定反交换。总复形为 $K(x,M)$。先沿 $j$ 取同调，由 $K_i(x'',A)$ 自由，得到 $K_i(x'',H_j(x',M))$；再沿 $i$ 取同调得
$$
{}'E^2_{ij}=H_i(x'',H_j(x',M))\ \Longrightarrow\ H_{i+j}(x,M).
$$

---
