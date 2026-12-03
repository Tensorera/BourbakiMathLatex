## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

对每个非零实数 t，我们记 $s(t) = t/|t|$，并置 $s(0) = 0$（符号函数）。

若 E 是一个拓扑向量空间，$(x_{h})_{h\in\mathbf{Z}}$ 是 E 的元素的一个族，我们称通项为 $x_{h}$ 的级数在 E 中对称收敛到 $x\in E$，如果序列 $(s_{n})_{n\geqslant1}$（由

$$
s _ {n} = \sum_ {- n \leqslant h \leqslant n} x _ {h}
$$

所定义）在 E 中收敛到 $x$。

局部紧拓扑空间 X 上的概率测度是总质量为 1 的正测度。我们用 $\mathcal{P}(\mathrm{X})$ 表示 X 上概率测度所成的集合。

除另有说明外，G 表示一个局部紧交换拓扑群。

**a)** 空间 $\mathrm{L}^{1}(\mathrm{G})$ 是 $\mathcal{M}^{1}(\mathrm{G})$ 的一个闭理想，因而 $\widehat{G}$ 可等同于 $\mathsf{X}(\mathcal{M}^{1}(\mathrm{G}))$ 的一个开子集（参看 I，第 169 页习题 17）。

**b)** 设 $\mathcal{M}_{d}(\mathrm{G})$（相应地，$\mathcal{M}_{a}(\mathrm{G})$）为 $\mu\in\mathcal{M}^{1}(\mathrm{G})$ 中弥散（相应地，原子）者所成的集。则 $\mathcal{M}_{d}(\mathrm{G})$ 是 $\mathcal{M}^{1}(\mathrm{G})$ 的一个闭理想，而 $\mathcal{M}_{a}(\mathrm{G})$ 是 $\mathcal{M}^{1}(\mathrm{G})$ 的一个闭子代数。

## 解答

**a)** 按总变差范数，绝对连续测度 $f\,dx$ 构成闭子空间，且 $\mu*(f\,dx)$ 的密度是 $\int_G f(\cdot-y)\,d\mu(y)$，用 Fubini 或 $L^1$ Bochner 积分得到，故 $L^1(G)$ 是闭理想。其谱是 $\widehat G$。闭理想的谱通过唯一延拓等同于大代数谱中限制非零的部分，而后者是 $\bigcup_{f\in L^1}\{\chi:\chi(f)\ne0\}$，为开集。

**b)** 弥散测度满足每个单点质量为零，由范数收敛保留。若 $\nu$ 弥散，则 $(\mu*\nu)(\{x\})=\int\nu(\{x-y\})d\mu(y)=0$。原子测度则是绝对可和的点质量和，有限点质量和在其内稠密，乘法由 $\delta_x*\delta_y=\delta_{x+y}$ 保持。原子部分投影 $\mu\mapsto\sum_x\mu(\{x\})\delta_x$ 是压缩映射，故其像闭。

---
