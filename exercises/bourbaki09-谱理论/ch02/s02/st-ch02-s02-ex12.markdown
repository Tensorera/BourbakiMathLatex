## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

我们沿用练习 11 中的记号 L(G)。

**a)** 设 H 为 G 的闭子群。L(H) 的每个元素都可延拓为 L(G) 的元素。（先化归到 $G = R^{n} \times D$（D 离散）的情形，再化归到 L(H) 的给定元素在 $R^{n}$ 上为平凡的情形，然后化归到 G 为离散的情形。最后利用 R 是可除的这一事实。）

**b)** 从 H 到 $R^{n} \times T^{I}$（其中 I 是任意集合）的每个连续态射都可延拓为从 G 到 $R^{n} \times T^{I}$ 的连续态射。（利用 a) 以及 II，第 226 页，定理 4。）

**c)** 反之，设 A 为一个局部紧交换群。假设对每个局部紧交换群 G、对 G 的每个闭子群 H 以及从 H 到 A 的每个连续态射 $\varphi$，$\varphi$ 都可延拓为从 G 到 A 的连续态射。则存在整数 n 与集合 I，使得 A 同构于 $R^{n} \times T^{I}$。（取 G = R，H = Z，可以看出 A 是连通的，从而形如 $R^{n} \times \widehat{D}$（D 离散）。证明 D 是一个投射 Z-模，从而是自由的。）

## 解答

**a)** 设 $\lambda:H\to\mathbf R$ 连续，且 $G_0=\mathbf R^d\times K$ 是 $G$ 的一个开子群，$K$ 紧。$\lambda$ 在 $H\cap K$ 上为零，因为 $\mathbf R$ 无非零紧子群。将 $H_0=H\cap G_0$ 投影到 $\mathbf R^d$，所得为闭子群 $P$，因为沿紧因子的投影是闭映射。$\lambda|_{H_0}$ 下沉为 $P$ 上的连续同态。连续性来自闭满映射 $H_0\to P$ 的商映射性质。由实向量空间的闭子群结构定理，$P$ 在合适的线性坐标下形如 $\mathbf R^r\times\mathbf Z^s\times\{0\}$。其上的连续实同态可延拓为 $\mathbf R^d$ 的实线性泛函。得到 $G_0$ 上的连续延拓 $u_0$ 后，在 $H+G_0$ 上用 $u(h+g)=\lambda(h)+u_0(g)$ 定义，交上的一致性保证良定义。以 $\mathbf R$ 的可除性将 $u$ 代数延拓到 $G$。由于其在开子群 $G_0$ 上连续，整个延拓连续。

**b)** 按坐标分别延拓实值同态及圆值同态。前者用 a)，后者用闭子群上的酉特征标延拓定理。坐标延拓组合所得的映射在乘积拓扑下连续。

**c)** 取 $G=\mathbf R,H=\mathbf Z$。每个 $a\in A$ 都由一个实单参数同态在 $1$ 处取得，故 $A$ 连通。由结构定理，$A\simeq\mathbf R^n\times\widehat D$，其中 $D$ 离散。延拓性质传给直因子 $\widehat D$，只需先将同态嵌入直积，再投影回来。

取任意离散群满同态 $p:E\to F$ 以及同态 $v:D\to F$。对偶把 $\widehat F$ 识别为 $\widehat E$ 的闭子群，并把 $v$ 对应为 $\widehat F\to\widehat D$。延拓到 $\widehat E$ 后再取对偶，得到 $\widetilde v:D\to E$，满足 $p\widetilde v=v$。所以 $D$ 是投射 $\mathbf Z$ 模。取自由群到 $D$ 的满同态，其裂开表明 $D$ 嵌入一个自由 $\mathbf Z$ 模，而自由 $\mathbf Z$ 模的子模为自由。于是 $\widehat D\simeq T^I$。

---
