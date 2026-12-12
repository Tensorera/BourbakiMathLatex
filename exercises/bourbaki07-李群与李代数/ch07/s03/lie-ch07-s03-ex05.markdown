## 题面

**第 5 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

**a)** 证明存在李代数 $\mathfrak{g}$ （ $k$ 上的），具有基 $(x,y,z,t)$ ，使得

$$
[ x, y ] = z, [ x, t ] = t, [ y, t ] = 0, [ \mathfrak {g}, z ] = 0.
$$

证明 g 可解，且 $k = kx + ky + kz$ 是 g 的子代数。

**b)** 证明 g 的初等自同构恰是形如 $1 + \lambda \operatorname{ad}_{\mathfrak{g}} y + \mu \operatorname{ad}_{\mathfrak{g}} t$ 的映射，其中 $\lambda, \mu \in k$ 。

**c)** 证明 $1 + ad_{k}x$ 是 k 的初等自同构，它不能开拓为 g 的初等自同构。

$d$ ) 设 $\mathfrak{s}$ 是李代数 $\mathfrak{a}$ 的半单子代数。证明 $\mathfrak{s}$ 的每个初等自同构都可开拓为 $\mathfrak{a}$ 的初等自同构。

## 解答

**(a)** 以 $\langle y,z,t\rangle$ 为三维交换理想，令 $x$ 作为导子按 $y\mapsto z,\ z\mapsto0,\ t\mapsto t$ 作用，这是满足乘法表的半直积。导出代数为交换空间 $\langle z,t\rangle$，故可解。子空间 $\mathfrak k=kx+ky+kz$ 明显对括号封闭。

**(b)** 对 $u=ax+by+cz+dt$，有 $[u,t]=at$，故 $\operatorname{ad}u$ 幂零必有 $a=0$。反之，此时伴随只可能把 $x$ 映入 $\langle z,t\rangle$，并消去 $y,z,t$，平方为零。所以其指数为 $I+b\operatorname{ad}y+d\operatorname{ad}t$。这两伴随算子的两两复合都是零，故这样的映射对乘积封闭，给出全部初等自同构。

**(c)** 在 $\mathfrak k$ 中，$\operatorname{ad}x$ 平方为零，故 $I+\operatorname{ad}_{\mathfrak k}x$ 是初等自同构。它把 $y$ 送到 $y+z$，而（b）的所有初等自同构均固定 $y$，所以无法开拓为所要求的自同构。

**(d)** 若 $u\in\mathfrak s$ 的 $\operatorname{ad}_{\mathfrak s}u$ 幂零，它在任一有限维 $\mathfrak s$-模上也幂零。具体地，扩到代数闭包并按 Weyl 定理取简单分量；在任一分量上记作用算子为 $T$。$\operatorname{ad}T$ 在表示像上幂零，故其半单分量 $\operatorname{ad}T_s$ 在此像上为零。于是 $T_s$ 在该简单分量是标量，且 $\operatorname{Tr}T_s=\operatorname{Tr}T=0$，因为 $\mathfrak s$ 等于导出代数。特征零故此标量为零。应用到 $\mathfrak a$ 的限制伴随模，得到 $\operatorname{ad}_{\mathfrak a}u$ 幂零，于是每个生成指数都可开拓，其乘积也可开拓。

---
