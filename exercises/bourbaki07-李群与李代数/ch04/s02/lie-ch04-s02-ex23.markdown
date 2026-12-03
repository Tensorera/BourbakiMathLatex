## 题面

**第 23 题**

设 $(\mathrm{W},\mathrm{S})$ 是一个 Coxeter 系统，$k$ 是交换环。假设对于所有 $s\in S$ ，给定 $\lambda_{s}$ 中的两个元素 $\mu_s$ 和 $k$，使得当 $\lambda_{s} = \lambda_{s'}$ 与 $\mu_{s} = \mu_{s'}$ 在 W 中共轭时，$s$ 且 $s'$。置 $\mathbf{E} = k^{(\mathbf{W})}$，并令 $\{e_w\}$ 为 E 的标准基。

**a)** 证明 $E$ 有唯一的代数结构，使得对于 $s \in S$ 和 $w \in W$，

$$
e _ {s}. e _ {w} = \left\{ \begin{array}{l l} e _ {s w} & \text {if} l (s w) > l (w) \\ \lambda_ {s} e _ {w} + \mu_ {s} e _ {s w} & \text {if} l (s w) <   l (w) \end{array} \right.
$$

(引入 E 的端同态 $P_{s}$，其由上述公式定义，其中以 $e_{s}.e_{w}$ 替换 $\mathrm{P}_{s}(w)$；再引入端同态 $Q_{s}=jP_{s}j^{-1}$，其中 j 表示由 $j(e_{w})=e_{w^{-1}}$ 定义的 E 的自同态；注意到条件 $P_{s}Q_{t}=Q_{t}P_{s}$ 和 $s,t\in S$ 蕴含 sw=wt，从而证明对于 $l(swt)=l(w)$ 有 $l(sw)=l(wt)$；然后仿照习题 3 c) 论证。赋予此代数结构的模 E 记为 $\mathrm{E}_{k}((\lambda_{s}),(\mu_{s}))$。证明 $\mathrm{E}((0),(1))$ 是 W 的群代数 k[W]（《代数》，第 III 章，§2，第 6 号）。

b) 证明生成元族 $(e_s)_{s\in S}$ 以及关系

$$
e _ {s} ^ {2} = \lambda_ {s} e _ {s} + \mu_ {s} \mathrm{for} s \in S
$$

$(e_s e_t)^r = (e_t e_s)^r$ 其中 $s, t \in S$ 且 $st$ 的有限偶阶为 $2r$ $(e_s e_t)^r e_s = (e_t e_s)^r e_t$ 其中 $s, t \in S$ 且 $st$ 的有限奇阶为 $2r + 1$

给出代数 $\mathbf{E}$ 的一个表示（仿照§1 第 6 号定理 1 的证明）。

## 解答

---
