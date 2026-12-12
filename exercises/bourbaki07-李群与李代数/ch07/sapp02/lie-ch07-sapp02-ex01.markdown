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

**(a)** 每个实根满足根界 $|t|\le 1+\max_i |f_i(x)|$，由比较首项与其余项的几何级数可得。故在任一点的充分小开邻域 $W\subseteq U$ 内，全部根一致位于一个紧区间 $I$。于是 $Z_W$ 是 $I\times W$ 的闭子集，其投影到 $W$ 为真映射，因为紧空间的投影在任意基变换后仍闭。真性在目标开局部可检验，得所求；$d=0$ 时零点集为空。

**(b)** 对固定 $x_0$，每个实根简单。取分离这些根的小闭区间，使 $F(t,x_0)$ 在端点异号，且导数在每段内不为零并同号。系数连续使这些性质对邻近的 $x$ 保持，所以各该区间恰有一个根。由（a）可将邻域所有根统一界住；在该紧界内除去这些小区间后，$F(t,x_0)$ 远离零，故近邻也没有别的根。通过把每个区间取得任意小，得到这些根随 $x$ 连续。于是实根个数局部恒定，在连通 $U$ 上恒为某个 $r\le d$。将根由小到大排列，得到全局连续函数 $t_1(x)<\cdots<t_r(x)$，图像之并就是 $Z_U$，给出次数 $r$ 的覆盖（$r=0$ 时为空）。补集分成 $r+1$ 个竖向条带，每个同胚于 $U$ 乘一个区间：有界条带按两端线性重标，无界条带按唯一有限端点平移。每条带连通，故至多 $d+1$ 个连通分支。

**(c)** $X'$ 开且稠密，各连通分支开，因为 $X$ 局部连通。对每个这样的分支应用（b），得到其上方补集的至多 $d+1$ 个连通条带。整个补集 $Y=(\mathbb R\times X)\setminus Z_X$ 开且局部连通，所以各连通分支开，必与稠密子空间 $\mathbb R\times X'$ 相交。因此每个 $Y$ 的分支至少含一个上述条带。条带到 $Y$ 的分支的映射满射，给出基数界。

**(d)** 仍沿用（c）中 $X'$ 稠密的假设。令 $M(x)=2+\sum_i|f_i(x)|$，则 $E=\{(t,x):t>M(x)\}$ 位于 $Y$ 中。它同胚于 $X\times(0,\infty)$，从而连通。$X'$ 每个分支上最上方的条带皆与 $E$ 相交，故都在 $Y$ 的同一个分支中。除此之外，每个 $X'$ 分支至多还有 $d$ 个条带；由（c）的满射得 $\operatorname{Card}\mathcal B\le1+d\operatorname{Card}\mathcal A$。若孤立地读（d）而不沿用稠密性，结论会失败，例如 $X$ 为一点、$F=T^2$，此时 $\mathcal A$ 为空而 $\mathcal B$ 有两项。

---
