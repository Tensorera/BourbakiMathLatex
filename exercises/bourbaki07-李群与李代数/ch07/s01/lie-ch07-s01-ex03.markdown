## 题面

**第 3 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

我们采用第 2 节中的假设。假设 $k$ 无限且拟交换条件 (AC) 成立。设 $k'$ 是 $k$ 的完全扩张。设 $\lambda : S \to k$ 满足 $V^{\lambda}(S) \neq 0$ 。置

$$
\mathrm{V} ^ {\prime} = \mathrm{V} \otimes_ {k} k ^ {\prime}, \quad \mathrm{S} ^ {\prime} = \mathrm{S} \otimes_ {k} k ^ {\prime}.
$$

设 $r' : S' \to \text{End}(V')$ 是由 $r$ 经纯量扩张得到的线性映射。存在唯一的映射 $\lambda' : S' \to k'$ 使得 $V^{\lambda}(S) \otimes_k k' = V'^{\lambda'}(S')$ 。（化归到 $V = V^{\lambda}(S)$ 的情形。设 $P$ 是 $S$ 上的多项式函数，$q$ 是 $k$ 的特征指数的一个幂且整除 $\dim V$ ，使得 $\lambda^q = P$ 。设 $P'$ 是 $S'$ 上扩张 $P$ 的多项式函数。对每个 $s' \in S'$ ，存在 $\lambda'(s') \in k'$ 使得 $\lambda'(s')^q = P'(s')$ 。证明 $r'(s')$ 的特征多项式为 $(X - \lambda'(s'))^{\dim V}$ 。）

## 解答

记 $W=V^\lambda(S)$。由（AC）和本节引理 1，各 $r(t)$ 保持每个 $r(s)$ 的广义本征空间，故 $W$ 稳定。先对 $W$ 考虑限制，令 $d=\dim W$。本节命题 5 给出 $q\mid d$ 与多项式函数 $P$，使 $\lambda(s)^q=P(s)$。在特征零取 $q=1$。特征多项式恒等式
$$
\det(X-r(s)|_W)=(X^q-P(s))^{d/q}
$$
在每个 $k$-点成立。两边各系数都是基坐标的多项式，且 $k$ 无限，故恒等式在 $k'$ 中继续成立。由 $k'$ 完美，存在唯一的 $\lambda'(s')$ 满足 $\lambda'(s')^q=P'(s')$，于是右端为 $(X-\lambda'(s'))^d$，给出 $W\otimes k'\subseteq (V')^{\lambda'}(S')$。

由于 $\lambda'$ 限制到 $S$ 就是 $\lambda$，反过来只须把 $s'$ 限制为 $s\in S$。在原域中，$W$ 是各 $\ker(r(s)-\lambda(s)I)^N$ 的交，可统一取 $N=\dim V$。有限维中无限交由有限子交决定，而扩域与这些交和核相容。因此在 $V'$ 内，仅取 $s\in S$ 的相应交就是 $W\otimes k'$，得到反向包含。若另一函数给出同一个非零子空间，则每个 $r'(s')$ 在其上的单一本征值相同，故该函数等于 $\lambda'$。

---
