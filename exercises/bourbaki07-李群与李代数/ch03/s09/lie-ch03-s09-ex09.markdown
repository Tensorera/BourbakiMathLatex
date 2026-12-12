## 题面

**第 9 题**

令 $G$ 为 $\mathbf{SL}(2, \mathbf{R})$ 的万有覆盖. 将典范态射 $G \to \mathbf{SL}(2, \mathbf{R})$ 的核与 $\mathbf{Z}$ 识别 (§ 6, 练习 2). 令 a 为 $a$$\mathbf{T}^n$ 中幂在 $\mathbf{T}^n$ 中处处稠密的元素 (《一般拓扑》第 VII 章 §1 命题 7 的推论 2). 令 D 为 $D$$G \times \mathbf{T}^n$ 中由 (1, a) 生成的离散子群. 令 $H = (G \times \mathbf{T}^n)/D$. 则

$$
\mathrm{L} (\mathrm{H}) = \mathfrak {s l} (2, \mathbf {R}) \times \mathbf {R} ^ {n}
$$

且李代数为  的 H 的积分子群 $\mathbf{H}'$ 同构于 $\mathbf{H}$$\mathfrak{sl}(2,\mathbf{R})$$\mathbf{G}$, 并在 $\mathbf{H}$ 中稠密. $\mathrm{D}^n\mathrm{H}' = \mathrm{H}'$ 对所有 $n\geqslant 0$ 成立.

## 解答

$D$ 的第一坐标是覆叠核 $\mathbb Z$，故它在 $G\times\mathbf T^n$ 中闭、离散且中央，取商不改变 Lie 代数，得到 $\mathfrak{sl}_2(\mathbb R)\oplus\mathbb R^n$。$G\times\{1\}$ 与 $D$ 相交平凡，因为 $a$ 有无限阶；故其在 $H$ 中的像是同构于 $G$ 的积分子群，Lie 代数为 $\mathfrak{sl}_2(\mathbb R)$，即 $H'$。而 $(j,1)$ 的像也可由 $(1,a^{-j})$ 表示，所以其闭包含整个 $\mathbf T^n$ 因子的像。两因子的像生成 $H$，故 $H'$ 稠密。连通半单群 $G$ 为完美群，故 $H'$ 的每一导出迭代均等于 $H'$。

---
