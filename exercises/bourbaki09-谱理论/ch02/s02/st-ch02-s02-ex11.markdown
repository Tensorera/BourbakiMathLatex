## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

我们用 L(G) 表示从 G 到 R 中的连续表示所成的集合。G 的单参数子群是指从 R 到 G 中的连续同态的像。

**a)** 下列条件等价：

**(i)** G 是诸单参数子群的并；

**(ii)** 从 Z 到 G 的每个同态都可延拓为从 R 到 G 的连续同态；

**(iii)** 从 $\widehat{\mathbf{G}}$ 到 $\mathbf{R} / \mathbf{Z}$ 的每个连续同态都由 $\mathrm{L}(\widehat{\mathrm{G}})$ 中的一个元素过渡到商而得到；

**(iv)** $\widehat{\mathbf{G}}$ 的每个酉特征标都形如 $e^{i\lambda}$（其中 $\lambda \in \mathrm{L}(\widehat{\mathbf{G}})$）。

**b)** 若 G 有可数基，则 a) 中的条件等价于：G 同构于 $R^{n} \times T^{I}$（其中 I 是一个可数集）。

**c)** G 的诸单参数子群的并是 G 的中性分支的一个稠密子群。（利用练习 4。）

$d)$ 设 $t \mapsto \chi_t$ 是从 $[0,1]$ 到 $\widehat{\mathbf{G}}$ 中的连续映射，使得 $\chi_0$ 是平凡特征标。存在一个映射 $t \mapsto \lambda_t$（从 $[0,1]$ 到 $\mathrm{L}(\mathrm{G})$，满足 $\lambda_0 = 0$），使得对所有 $t$ 有 $\chi_t = \exp(2i\pi\lambda_t)$，并且对每个 $x \in \mathrm{G}$，映射 $t \mapsto \lambda_t(x)$ 是连续的。

**e)** G 的诸单参数子群的并也是 G 的包含 e 的弧的并，G 的弧是指从 $[0,1]$ 到 G 中的连续映射的像。（利用 d)。

## 解答

**a)** 从 $\mathbf Z$ 到 $G$ 的同态由 $1$ 的像决定。对经过 $x$ 的任一单参数子群，可以重参数化，使 $1$ 映到 $x$。因此 (i) 和 (ii) 等价。对偶化，把给定同态对应为 $\widehat G\to T$，把延拓对应为其经过 $\mathbf R\to T$ 的提升，因为 $\mathbf Z\hookrightarrow\mathbf R$ 的对偶正是此商映射。这证明 (ii) 与 (iii) 等价。(iii) 通过 $u+\mathbf Z\mapsto e^{2\pi i u}$ 变为 (iv)，其中因子的 $2\pi$ 可吸收到实值同态中。

**b)** 若 (i) 成立，则 $G$ 连通。结构定理给出 $G\simeq\mathbf R^n\times K$，其中 $K$ 紧连通有可数基。性质 (i) 传给商，故 $K$ 满足 (iii)。令 $D=\widehat K$，它可数无挠。对 $D$ 的任一有限秩子群 $F$，$\widehat F$ 是 $K$ 的商，也满足 (iii)。给出 $F$ 的有理向量空间的一组 $r$ 元基，便将 $\operatorname{Hom}(F,\mathbf R)$ 参数化为 $\mathbf R^r$。指数映射 $\mathbf R^r\to\widehat F$ 连续且由 (iii) 满射。

这满射是开映射。事实上，对于任意小的闭球 $B$，可用可数个平移覆盖 $\mathbf R^r$，从而用 $p(B)$ 的可数个平移覆盖 $\widehat F$。紧集 $p(B)$ 由 Baire 定理有内部，故 $p(B)-p(B)$ 包含单位元邻域。选 $B$ 使 $B-B$ 含在任给的邻域中即可。于是 $\widehat F$ 同构于 $\mathbf R^r$ 除以闭子群的商。商为紧群，故按实向量空间的闭子群结构定理，它是一个有限维环面。因此 $F$ 自由且有限生成。

现将 $D$ 枚举，令 $D_j$ 为前 $j$ 个元素所生成子群在 $D$ 中的纯化。各 $D_j$ 有限秩，因而是有限生成自由群。每个 $D_{j+1}/D_j$ 有限生成且无挠，故也是自由群，短正合列可裂。逐次选补群即把 $D$ 写成可数个有限秩自由群的直和。所以 $K$ 是可数个圆群的乘积。反向，$\mathbf R^n\times T^I$ 中任一点都有实坐标提升 $(v,(a_i)_i)$，由 $t\mapsto(tv,(ta_i+\mathbf Z)_i)$ 给出经过它的单参数子群。

**c)** 所有单参数子群的并是子群，因为相乘与求逆可逐点作在同态上。它包含在 $G^0=\mathbf R^n\times K$ 内，其中 $K$ 为紧连通群。$\widehat K$ 无挠。对任一非零 $\gamma\in\widehat K$，可按练习 4 构造一个实数到 $K$ 的同态，使在 $\gamma$ 下的复合非平凡。故这个并在 $K$ 的投影没有非平凡零化子，且所有这样的同态可取值于 $K$ 本身。这表明它在 $K$ 中稠密，又实向量因子完全包含在其中，所求结论成立。

**d)** 固定 $x\in G$，对圆群中的路径 $t\mapsto\chi_t(x)$，取从 $0$ 起始的唯一连续实提升 $t\mapsto\lambda_t(x)$。对 $x,y$，差 $\lambda_t(xy)-\lambda_t(x)-\lambda_t(y)$ 是连续的整数值函数，且在 $t=0$ 为零，故 $\lambda_t$ 对群运算可加。

为证每个 $\lambda_t$ 连续，取 $e$ 的紧邻域 $K$。在 $\widehat G$ 的紧开拓扑下，求值在 $[0,1]\times K$ 上联合连续。由紧性，存在 $e$ 的邻域 $U\subset K$，使所有 $\chi_t(x)$（$t\in[0,1],x\in U$）都在同一个含 $1$ 的小弧中。提升的唯一性保证对 $x\in U$ 一直使用该弧上的连续实坐标，因而 $\lambda_t$ 在 $e$ 连续。它作为同态处处连续。

**e)** 若弧含 $e$，截取从某个映到 $e$ 的参数走到任一给定点的子路径，必要时反向，再在 $\widehat{\widehat G}$ 中对其使用 d)。终点特征标提升为从 $\widehat G$ 到 $\mathbf R$ 的连续同态，故由 a) 的单点对应位于单参数子群中。反向，每个单参数子群中的点为某个有界参数区间中与 $0$ 同在的点，区间的像就是所需弧。

---
