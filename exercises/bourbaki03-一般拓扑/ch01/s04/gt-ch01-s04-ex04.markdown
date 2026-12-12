## 题面

设 K 是由两个数 0, 1 组成的离散空间；设 A 是无限集，X 是积空间 $\mathbf{K}^{\mathbf{A}}$。设

$$
\mathbf {V} = \prod_ {\alpha \in \mathbf {A}} \mathbf {V} _ {\alpha}
$$

是 X 中的一个初等集；若 h 是这样的指标 $\alpha$（$V_{\alpha} \neq K$）的个数，令 $\mu(V) = 2^{-h}$。

a) 证明：若 $\mathbf{U}_1, \ldots, \mathbf{U}_n$ 是两两不相交的初等集，则

$$
\sum_ {k = 1} ^ {n} \mu (\mathrm{U} _ {k}) \leqslant \mathrm{I}.
$$

[把每个 $U_{k}$ 写成 $W_{k} \times K^{B}$ 的形式，其中 B（与 k 无关）是 A 的一个有限子集的余集，而 $W_{k}$ 是有限集；数一下 $W_{k}$ 中点的个数]。

b) 由 a) 推出 X 满足 §1 习题 7 的条件 $(\mathbf{D}_{\mathbf{IV}})$。[若存在两两不相交的初等集的一个不可数族 $(\mathbf{U}_{\lambda})$，则将存在一个整数 p > 0，使得 $\mu(\mathbf{U}_{\lambda}) \geqslant 1/p$ 对无穷多个指标 $\lambda$ 成立。]

c) 证明：若 A 不可数，则 X 不满足 §1 习题 7 的条件 $(\mathbf{D}_{\mathrm{III}})$（参见习题 3）。

## 解答

初等集取非空的基本柱集；若允许空集加入，规定 $\mu(\varnothing)=0$。

**(a)** 取各有限支集的并 $J$，将 $U_k$ 写为 $W_k\times K^{A\setminus J}$。因 $W_k$ 在其 $h_k$ 个受限坐标各只有一种取值，$|W_k|=2^{|J|-h_k}$。这些有限集不交，故其基数之和不超过 $2^{|J|}$，除过即得题式。

**(b)** 从任一两两不交非空开集中各取非空初等集。对每个正整数 $p$，其中 $\mu\ge1/p$ 的至多有 $p$ 个，否则由 (a) 矛盾。每个所取初等集都有正的 $\mu$，故全族是可数个有限集合之并。

**(c)** 取习题 3 中的 $a_i=0,b_i=1$，得基数为 $|A|$ 的离散子空间。

---
