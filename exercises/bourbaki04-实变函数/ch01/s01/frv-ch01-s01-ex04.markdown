## 题面

设 E 是 R 上的拓扑向量空间，f 是定义在开区间 $I \subset R$ 上的连续向量函数，并且在 I 的每一点都有右导数与左导数。

a) 设 U 是 E 中的非空开集，A 是 I 中由满足 $\mathbf{f}_{d}^{\prime}(x) \in \mathrm{U}$ 的点 x 组成的子集。给定数 $\alpha > 0$，设 B 是 I 中由这样的点 x 组成的子集：至少存在一个 $y \in I$，满足条件 $x - \alpha \leqslant y < x$ 与 $(\mathbf{f}(x) - \mathbf{f}(y)) / (x - y) \in \mathrm{U}$；证明集 B 是开集，并且 $A \cap CB$ 是可数的（注意后一集由与 CB 邻接的区间的左端点组成）。由此推出，由点 $x \in A$（满足 $\mathbf{f}_{g}^{\prime}(x) \notin \overline{\mathbf{U}}$）所成的集是可数的。

b) 假设 E 是赋范空间；这时像 $\mathbf{f}(\mathrm{I})$ 是具有可数基的度量空间，对由 $\mathbf{f}(\mathrm{I})$ 生成的 E 的闭向量子空间 F 亦然，该子空间包含 $\mathbf{f}_{d}^{\prime}(\mathrm{I})$ 与 $\mathbf{f}_{g}^{\prime}(\mathrm{I})$。由 a) 推出，由点 $x \in I$（满足 $\mathbf{f}_{d}^{\prime}(x) \neq \mathbf{f}_{g}^{\prime}(x)$）所成的集是可数的。（若 $(\mathrm{U}_{m})$ 是 F 的拓扑的一个可数基，则注意对 F 的两个不同的点 a, b，存在两个不相交的集 $U_{p}, U_{q}$，使得 $a \in U_{p}$ 与 $b \in U_{q}$。）

c) 取 E 为乘积 $R^{I}$（即从 I 到 R 的映射所成的空间，赋予简单收敛拓扑），并对每个 $x \in I$，用 $\mathbf{g}(x)$ 表示从 I 到 R 的映射 $t \mapsto |x - t|$。证明 g 连续，并且对每个 $x \in I$ 有 $\mathbf{g}_{r}'(x) \neq \mathbf{g}_{l}'(x)$。

## 解答

**a)** 若 $x\in B$，见证 $y$ 的不等式可取 $x-\alpha<y<x$。若原来 $y=x-\alpha$，将 $y$ 向 $x$ 略移，由连续性及 $U$ 开仍有同样的割线条件。固定这个见证，$x$ 小幅变动仍可用它，故 $B$ 开。若 $x\in A\setminus B$，右导数属于 $U$ 保证对充分小的 $h>0$，$x+h\in B$，见证为 $x$。所以 $x$ 是开集 $B$ 的一个分支区间的左端点。这些区间由其中的有理点可数地标记。若 $f'_g(x)\notin\overline U$，则所有充分短的左割线斜率都不在 $U$，因此对某个 $\alpha=1/n$ 有 $x\notin B_\alpha$。所求集合落在可数个 $A\setminus B_{1/n}$ 的并内。

**b)** 区间可分，故 $f(I)$ 可分，其有限有理线性组合的闭包就是 $F$，所以 $F$ 可分且第二可数。两侧导数是从 $F$ 中取的差商极限，仍在 $F$。若两值不同，在 $F$ 的可数开基中取一项 $U$ 含右导数而其闭包不含左导数（可用两个相距正距离的小球）。对每项用 a) 再取可数并。

**c)** 每个坐标 $x\mapsto|x-t|$ 连续，故映射到积空间连续。其左右导数逐坐标存在。对 $t\ne x$ 两值均为 $\operatorname{sgn}(x-t)$，在 $t=x$ 处分别为 $1$、$-1$，故两向量不同。

---
