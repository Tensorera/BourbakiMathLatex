## 题面

**第 4 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

假设 $k = \mathbf{R}$ 或 $\mathbf{C}$。置 $G = \operatorname{Int}(\mathfrak{g})$，并将 $G$ 的李代数与 $\mathfrak{g}$ 认同。设 $\mathfrak{b}$ 是 $(\mathfrak{g},\mathfrak{h})$ 的一个 Borel 子代数，且 $\mathfrak{n}$ 是其幂零元素的集合。记 $H,B,N$ 为 $G$ 中李代数分别为 $\mathfrak{h},\mathfrak{b},\mathfrak{n}$ 的积分子群。证明 $H,B,N$ 是 $G$ 的李子群，$N$ 是单连通的，且 $B$ 是 $H$ 与 $N$ 的半直积。

## 解答

在伴随表示中取 $\mathfrak h$ 与各根线构成的一组基，并按根高度排好（$\mathfrak h$ 放在零高度）。$\operatorname{ad}\mathfrak h$ 为对角矩阵，$\operatorname{ad}\mathfrak n$ 严格增高度，因而严格三角。其指数与对数是有限多项式，给 $\mathfrak n$ 与 $N=\exp(\operatorname{ad}\mathfrak n)$ 的解析双射，BCH 给子群性，且 $\log$ 的像落在固定线性子空间刻画出一个闭子群。故 $N$ 单连通。

$H$ 是 $\exp(\operatorname{ad}\mathfrak h)$，在简单根线上的对角参数可任取 $k^\times$（复域）或任取正实数（实域），因为简单根为 $\mathfrak h^*$ 的基。其他根线的参数是这些参数的整数幂积，$\mathfrak h$ 上恒等。故 $H$ 是对角可逆矩阵群中的闭李子群（实情形的正分支也闭于可逆群中）。$H$ 正规化 $N$，两群交平凡。三角矩阵可通过其对角部分与单位三角部分连续、解析地分解，故 $HN$ 是闭李子群，乘法给 $H\ltimes N$ 的同构。它连通且李代数为 $\mathfrak b$，由积分子群唯一性即为 $B$。

---
