## 题面

**第 2 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 $m = \frac{1}{2}(\dim(\mathfrak{g}) + \operatorname{rk}(\mathfrak{g}))$。g 的每个可解子代数的维数都 $\leq m$；若其维数为 m，则它是 Borel 子代数。（化归到代数闭的情形，并使用定理2。）

## 解答

按本节约定，$\mathfrak g$ 为半单李代数。扩到代数闭包，秩及维数不变，且可解性保持。代数闭域上，每个可解子代数包含于一个极大可解子代数，而这些正是 Borel 子代数。其根分解为 Cartan 子代数与各正根空间之和，故维数等于
$$
\operatorname{rk}\mathfrak g+\tfrac12(\dim\mathfrak g-\operatorname{rk}\mathfrak g)=m.
$$
因此所给子代数维数至多 $m$。若等于 $m$，它扩域后是所含 Borel 本身，根据 Borel 子代数的定义，原子代数也是 Borel。半单假设在此必需，例如二维非交换可解代数本身的维数为 $2$，而秩为 $1$。

---
