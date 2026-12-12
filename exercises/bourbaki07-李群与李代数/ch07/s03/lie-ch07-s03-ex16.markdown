## 题面

**第 16 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

设 V 是有限维 k-向量空间，g 是 $\mathfrak{gl}(V)$ 的李子代数。我们将证明下列三个性质等价：(i) g 的嘉当子代数是交换的，且由半单元素组成。

**(ii)** $\mathfrak{g}$ 的每个正则元都是半单的。

**(iii)** g 的半单元素在 g 中按 Zariski 拓扑稠密。

**a)** 证明 (i) $\Longrightarrow$ (ii) $\Longrightarrow$ (iii)。

**b)** 设 A 是 $\mathfrak{g}$ 的半单元素之集。证明 A 在 $\mathrm{Aut}_e(\mathfrak{g})$ 下稳定。

**c)** 证明 (iii) $\Longrightarrow$ (i)。（（附录 I 习题 1）化归到 k 代数闭的情形。若 h 是 g 的嘉当子代数，利用习题 15 证明 $A \cap h$ 在 h 中稠密；由于 $[x, y] = 0$ 对 $x \in A \cap h, y \in h$ 成立，推出 h 交换，由此 (i) 立得。）

**d)** 假设 k 是 R、C 或特征零的非离散完备超度量域。给 g 赋予由 k 的拓扑所定义的拓扑。证明性质 (i)、(ii)、(iii) 等价于下列性质：

**(iv)** $\mathfrak{g}$ 的半单元素在 $\mathfrak{g}$ 中稠密。

（证明 (iv) $\Longrightarrow$ (iii) 与 (ii) $\Longrightarrow$ (iv)，参见附录 I 习题 4。）

## 解答

**(a)** 任一正则元包含于其广义零空间，该空间为 Cartan 子代数，所以 (i)⇒(ii)。正则集非空开且 Zariski 稠密，所以 (ii)⇒(iii)。

**(b)** 若 $x\in\mathfrak g$ 的 $\operatorname{ad}_{\mathfrak g}x$ 幂零，将矩阵 $x$ 写成 Jordan 分解 $x_s+x_n$。在 $\operatorname{End}(V)$ 的交换子作用中，$\operatorname{ad}x_s,\operatorname{ad}x_n$ 是半单与幂零部分，都是 $\operatorname{ad}x$ 的多项式，故保持 $\mathfrak g$。在 $\mathfrak g$ 上，半单部分为零，所以 $\exp(\operatorname{ad}_{\mathfrak g}x)$ 是以矩阵 $\exp x_n$ 共轭的限制。共轭保持矩阵半单性，所以由这类指数生成的初等自同构都保持 $A$。

**(c)** 可扩到代数闭包：半单性保持，而原域的 Zariski 稠密集合在扩域后仍稠密（在任一扩域系数多项式中把有限个系数按原域基分开）。Cartan 子代数也可扩域，故证于代数闭域后可下降。令 $\mathfrak h$ 为 Cartan 子代数，由（b）与第 15 题，半单元素在 $\mathfrak h$ 内稠密。任一半单 $x\in\mathfrak h$ 的伴随在 $\mathfrak h$ 上既半单又幂零，故消去 $\mathfrak h$。稠密性和线性性给出 $[\mathfrak h,\mathfrak h]=0$。

对于交换的矩阵子代数 $\mathfrak h$，在 $V$ 上可同时分成广义权空间。在每一空间上，任意 $x\in\mathfrak h$ 的半单分量是其对应线性权的标量，故 $x\mapsto x_s$ 在 $\mathfrak h$ 上线性。因此 $\mathfrak h$ 内的半单元素是 $x\mapsto x-x_s$ 的核，是线性闭子空间。既已稠密，就是全体。这给出（i）。

**(d)** 非离散域上的非零多项式零集在普通拓扑下无内点：若在某个开盒子中为零，逐变量用每个非空开集为无限集，即得每个系数为零。所以正则集在普通拓扑下稠密，由 (ii)⇒(iv)。另一方面，多项式函数在普通拓扑下连续，故一个普通稠密集不可能被任何非零多项式消去，得到 (iv)⇒(iii)。

---
