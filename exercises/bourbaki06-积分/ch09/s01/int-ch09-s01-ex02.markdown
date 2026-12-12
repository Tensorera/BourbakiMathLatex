## 题面

设 $\mathbf{T}$ 是一个集合，$p$ 是 $\mathbf{T}$ 上的负荷。如果 $f \in \mathcal{F}_{+}(\mathbf{T})$（分别地，如果 A 是 $\mathbf{T}$ 的子集），且 $p$（分别地，$p(f) = 0$），则称 f（分别称 A）为 $p(\mathbf{A}) = 0$-可忽略的。

**a)** 设 $f$ 和 $g$ 属于 $\mathcal{F}_{+}(\mathrm{T})$，且 t 是满足 $t$$f \leqslant t \cdot g$ 的正实数。若 g 是 $g$$p$$f$$p$-可忽略的，则 f 也是如此。$p$-可忽略函数序列的和与上包络也是 -可忽略的。

**b)** $p$-可忽略集的每个子集都是 $p$-可忽略的，$p$-可忽略集的有限或无限序列的并也是如此。

**c)** 设 $f \in \mathcal{F}_+(\mathrm{T})$。对于每个有限实数 $a > 0$，记 $\mathbf{T}_a$ 为满足  的 $t \in \mathrm{T}$ 的集合。证明 $f(t) \geqslant a$$p(\mathbf{T}_a) \leqslant a^{-1} \cdot p(f)$。由此推出，f 是 $f$$p$-可忽略的，当且仅当满足  的 $t \in \mathrm{T}$ 的集合是 $f(t) \neq 0$$p$-可忽略的。

**d)** 设 $f \in \mathcal{F}_{+}(\mathrm{T})$。如果 $p(f)$ 有限，则满足 f(t) 为无穷的 $t \in \mathrm{T}$ 的集合是 $f(t)$$p$-可忽略的。

**e)** 设 $f$ 和 $g$ 属于 $\mathcal{F}_{+}(\mathrm{T})$。如果满足 $t \in \mathrm{T}$ 的 $f(t) \neq g(t)$ 的集合是 $p$-可忽略的，则 $p(f) = p(g)$。

## 解答

称 $p(f)=0$ 的非负函数以及 $p(\mathbf1_A)=0$ 的集合为 $p$-可忽略。

**a)** 若 $f\le t g$ 且 $t>0$，则 $0\le p(f)\le t p(g)$。可忽略函数序列的和由习题 1(b) 所用的可数次可加论证仍为零，其上包络不超过和，故也可忽略。

**b)** 将 a) 用于特征函数，得到向下遗传性和可数并稳定性。

**c)** 设 $T_a=\{t:f(t)\ge a\}$。由 $a\mathbf1_{T_a}\le f$，得 $p(T_a)\le a^{-1}p(f)$。若 $p(f)=0$，则 $\{f\ne0\}=\bigcup_{n\ge1}T_{1/n}$ 可忽略。反之若此集合 $A$ 可忽略，$f\le\lim_n n\mathbf1_A$，右边负荷由齐次性及递增连续性为零，故 $p(f)=0$。

**d)** $A=\{f=+\infty\}$ 包含于每个 $T_n$，所以 $p(A)\le p(f)/n$ 对所有 $n\ge1$ 成立。若 $p(f)<\infty$，令 $n\to\infty$ 即得 $p(A)=0$。

**e)** 设 $A=\{f\ne g\}$ 可忽略，记 $h=\sup_n n\mathbf1_A$。由 c) 有 $p(h)=0$。逐点 $f\le g+h$ 以及 $g\le f+h$，故次可加性分别给出 $p(f)\le p(g)$、$p(g)\le p(f)$。

---
