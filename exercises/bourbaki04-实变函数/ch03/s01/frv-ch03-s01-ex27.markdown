## 题面

\* 设 $\mathrm{F} \subset \mathrm{M}(\Delta)$ 是一个包含 $\mathbf{C}$ 的微分域，$t$ 是 $\mathrm{F}$ 中某个函数的原函数或原函数的指数式，并设 $t$ 在 $\mathrm{F}$ 上超越。又设 $c_1, \ldots, c_n$ 是 $\mathrm{F}$ 中在有理数域 $\mathbf{Q}$ 上线性无关的元素；那么，若 $u_1, \ldots, u_n$ 与 $v$ 是域 $\mathrm{F}(t)$ 的元素，且

$$
\sum_ {j = 1} ^ {n} c _ {j} \frac {u _ {j} ^ {\prime}}{u _ {j}} + v ^ {\prime}
$$

属于环 F[t] ，则必有 $v \in F[t]$ 。此外，若 $t \in F$ ，则必有 $u_{j} \in F$ （对 $1 \leqslant j \leqslant n$ ）；若 $t' / t \in F$ ，则对每个 j 存在整数 $v_{j} \geqslant 0$ 使得 $u_{j} / t^{v_{j}} \in F$ 。（在 F 的一个适当的伽罗瓦扩张中，把 $u_{j}' / u_{j}$ 与 v 分解为简单元素，并利用习题 26）。*

## 解答

在原函数情形应读作 $t'\in F$。在指数情形结论的幂次可以为任意整数，例如 $u=t^{-1}$ 的对数导数已在 $F$，不能要求幂次非负。

取有限伽罗瓦扩张 $K/F$，使 $v$ 的分母以及各 $u_j$ 的分子、分母均在 $K$ 上分裂。$t$ 在 $K$ 上仍超越。写 $D$ 表示微分。在原函数情形，
$$
D(t-\alpha)\bmod(t-\alpha)=t'-\alpha'\ne0\quad(\alpha\in K),
$$
否则 $t-\alpha$ 为复常数，与超越性矛盾。在指数情形 $t'=bt$，余式为 $b\alpha-\alpha'$，由上题的对数导数结论，它对 $\alpha\ne0$ 非零。此时只有因子 $t$ 例外。

对任一余式非零的因子 $t-\alpha$，若 $v$ 有阶为 $r>0$ 的极点，$v'$ 便有 $r+1$ 阶的极点，最高阶项来自微分 $(t-\alpha)^{-r}$。而若 $u_j$ 在此的零或极点重数为 $m_{j,\alpha}\in\mathbb Z$，则 $u_j'/u_j$ 至多有一阶极点，其留数为 $m_{j,\alpha}D(t-\alpha)\bmod(t-\alpha)$。故所给和为多项式，首先迫使 $v$ 在该处无极点。其次迫使 $\sum_j c_jm_{j,\alpha}=0$，而线性无关性使每个 $m_{j,\alpha}=0$。

在指数情形，$D(t^m)=mbt^m$，故在剩下的因子 $t=0$ 处所有对数导数本来就正则。$v$ 的每项负幂 $a_m t^m$ 求导后仍为同一幂次，若 $a_m\ne0$，其导数由 26 b) 非零。这样也不存在 $t=0$ 处的极点。综上 $v\in K[t]\cap F(t)=F[t]$。各 $u_j$ 在原函数情形只能是常数有理式，在指数情形只能是 $a_j t^{m_j}$。因 $u_j\in F(t)$，这些 $a_j$ 都属于 $F$。这里交集等式可由 $F[t]$ 中带余除法得到，也可比较 $K/F$ 的自同构对系数的作用。

---
