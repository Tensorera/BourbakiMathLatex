## 题面

¶ a) 设 A 是一个环，a 是 A 的一个双边诣零理想，$(\overline{e}_{n})_{n\geqslant1}$ 是 A/a 中的一个正交幂等元序列。证明存在 A 中的一个正交幂等元序列 $(e_{n})_{n\geqslant1}$，使得对每个 n，$\overline{e}_{n}$ 是 $e_{n}$ 在 A/a 中的类。（设 $\overline{e}$ 与 $\overline{e}'$ 是 A/a 中两个正交幂等元，$e'$ 是 A 中提升 $\overline{e}'$ 的幂等元，a 是 e 在 A 中的一个代表。注意我们可以修改 a 使 $ae' = e'a$，然后如同 VIII, 第 159 页的命题 7 那样使 $a^{2} = a$。）

b) 设 K 是一个交换域，L 是一个不可数集，A 是上一习题中定义的 K-代数。证明 A 中不存在正交幂等元族 $(e_{\lambda})_{\lambda\in\mathrm{L}}$，使得 $e_{\lambda}\equiv c_{\lambda} \pmod{\Re(\mathrm{A})}$ 对每个 $\lambda\in L$ 成立。（考虑由元素 $(\lambda,\mu)$（属于 $L\times L$）中满足 $c_{\lambda}(e_{\mu}-c_{\mu})=0$ 者组成的集 H。注意诸集 $H\cap(\{\lambda\}\times L)$ 对每个 $\lambda\in L$ 都是有限的，而诸集 $\mathbb{C}H\cap(L\times\{\mu\})$ 对每个 $\mu\in L$ 都是有限的。）

## 解答

**a)** 先说明单个幂等元可以提升。若 $a^2-a$ 在诣零理想中，取 $N$ 使 $(a^2-a)^N=0$。在 $\mathbf Z[X]$ 中，$(X^N)$ 和 $((1-X)^N)$ 互素（展开 $(X+(1-X))^{2N-1}$ 即可）。取多项式 $F$，使 $F\equiv0\pmod{X^N}$ 且 $F\equiv1\pmod{(1-X)^N}$。那么 $F^2-F$ 被 $X^N(1-X)^N$ 整除，故 $F(a)$ 幂等。并且 $F-X$ 在 $0,1$ 处均为零，因而 $F(a)\equiv a\pmod{\mathfrak a}$。

归纳已选出两两正交的前 $n$ 个提升，令 $q=1-\sum_{j\le n} e_j$，则下一幂等元在商中的 $\bar q$ 角内。角环 $qAq$ 对 $q\mathfrak a q$ 的商恰是该角，而 $q\mathfrak a q$ 仍诣零，故可在其中提升。这样所得 $e_{n+1}$ 与前面全部正交。无限序列通过这一步一步得到，任何一步只需有限和。

**b)** 假设存在，写 $e_\lambda=c_\lambda+w_\lambda$，其中每个 $w_\lambda$ 是有限个 $r_{\mu\nu}$ 的线性组合。对 $\lambda\ne\mu$，$e_\lambda e_\mu=0$ 给出
$$
0=r_{\lambda\mu}+c_\lambda w_\mu+w_\lambda c_\mu.
$$
固定 $\lambda$，除了有限多个 $\mu$ 外，$w_\lambda$ 的 $r_{\lambda\mu}$ 系数为零，因此 $w_\mu$ 的该系数必须为 $-1$。取可数无穷多个不同的 $\lambda_j$，再从不可数集 $L$ 中选一个 $\mu$，避开这些指标及所有对应的有限例外。于是 $w_\mu$ 在无穷多个 $r_{\lambda_j\mu}$ 上系数非零，与有限支撑矛盾。

---
