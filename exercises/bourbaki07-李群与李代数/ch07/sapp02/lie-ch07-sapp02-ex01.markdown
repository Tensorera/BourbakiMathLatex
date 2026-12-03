## 题面

**第 1 题** ¶

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

设 X 是局部连通拓扑空间，$\mathcal{C}(\mathrm{X})$ 是 X 上实值连续函数组成的空间，$d$ 是整数 $\geq 0$ 。设 $\mathrm{F} \in \mathcal{C}(\mathrm{X})[\mathrm{T}]$ 是次数为 $d$ 、系数属于 $\mathcal{C}(\mathrm{X})$ 的首一多项式：

$$
\mathrm{F} = \mathrm{T} ^ {d} + \mathrm{T} ^ {d - 1} f _ {1} + \dots + f _ {d}, \quad f _ {i} \in \mathcal {C} (\mathrm{X}).
$$

通过下式把 F 等同于 $R \times X$ 上的一个函数：

$$
\mathrm{F} (t, x) = t ^ {d} + t ^ {d - 1} f _ {1} (x) + \dots + f _ {d} (x) \text {if} t \in \mathbf {R}, x \in \mathrm{X}.
$$

设 $\Delta \in \mathcal{C}(\mathrm{X})$ 是多项式 F 的判别式（《代数学》第四章 §1 第 10 节）。

若 U 是 X 的开子集，用 $Z_{U}$ 表示由 $(t,x)$ （其中 $t \in R$ 且 $x \in U$ ）组成且满足 $F(t,x) = 0$ 的集合；这是 $R \times U$ 的闭子集。

**a)** 证明投影 $\mathrm{pr}_2: \mathrm{Z}_{\mathrm{U}} \to \mathrm{U}$ 是真的（《一般拓扑学》第一章 §10）。

**b)** 假设 U 连通，且 $\Delta(x) \neq 0$ 对一切 $x \in U$ 成立。证明 $Z_{U} \to U$ 是 U 的次数 $\leq d$ 的覆盖（《一般拓扑学》第十一章），且 $R \times U - Z_{U}$ 的连通分支个数 $\leq d + 1$ 。

**c)** 设 $X'$ 是 X 中使 $\Delta$ $\neq 0$ 的点组成的集合。假设 $X'$ 在 X 中稠密。用 $\mathcal{A}(\text{resp. } \mathcal{B})$ 表示 $X'$ （相应地 $R \times X - Z_{X}$ ）的连通分支之集。证明

$$
\operatorname{Card} (\mathscr {B}) \leq (d + 1) \operatorname{Card} (\mathscr {A}) \quad (\text { use   } b)).
$$

**d)** 假设 X 连通，且 $d \geq 1$ 。证明

$$
\operatorname{Card} (\mathcal {B}) \leq 1 + d \operatorname{Card} (\mathcal {A}).
$$

## 解答

---
