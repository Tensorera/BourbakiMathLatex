## 题面

**第 2 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

设 g 是 n 维实李代数，U（相应地 H）是 g 的正则元集合（相应地嘉当子代数集合），$\text{Int}(\mathfrak{g})$ 是 g 的内自同构群（第三章 §6 第 2 节 定义 2）。

**a)** 证明：若 $x$ 与 $y$ 属于 $\mathrm{U}$ 的同一连通分支，则 $\mathfrak{g}^0(x)$ 与 $\mathfrak{g}^0(y)$ 在 $\operatorname{Int}(\mathfrak{g})$ 下共轭。

**b)** 证明 U 的连通分支个数有限，且该个数被一个只依赖于 n 的常数 $c(n)$ 所界（应用附录 II 习题 2）。

**c)** 推出 $\operatorname{Int}(\mathfrak{g})$ 在 $\mathrm{H}$ 上的轨道数 $\leq c(n)$ 。

## 解答

**(a)** 给正则元 $x$，令 $\mathfrak h=\mathfrak g^0(x)$，取 $\operatorname{ad}x$ 的 Fitting 补 $W$。映射
$$
(v,y)\longmapsto \exp(\operatorname{ad}v)y,\quad v\in W,\ y\in\mathfrak h,
$$
在 $(0,x)$ 的微分为 $(v',y')\mapsto[v',x]+y'$。因为 $\operatorname{ad}x$ 在 $W$ 上可逆，此微分是同构。实解析逆函数定理表明每个充分邻近的正则元是某个 $\mathfrak h$ 中正则元在内自同构下的像。而 $\mathfrak h$ 中任一正则元的广义零空间是 $\mathfrak h$，因为 $\mathfrak h$ 幂零且维数为秩。故 $x\mapsto\mathfrak g^0(x)$ 的内共轭类在正则集局部恒定，因而在每个连通分支恒定。

**(b)** 正则集是 $a_r\ne0$ 的点集，其中 $a_r$ 是伴随特征多项式的第一个非零系数，次数 $n-r\le n$（§2 第 2 号）。应用附录 II 第 2 题关于实多项式补集的连通分支上界，维数和次数都用 $n$ 界住，得到只依赖 $n$ 的 $c(n)$。

**(c)** 每个 Cartan 子代数是某正则元的广义零空间（本节定理 2）。结合（a），每个正则集连通分支至多贡献一个内共轭类，故总数至多 $c(n)$。

---
