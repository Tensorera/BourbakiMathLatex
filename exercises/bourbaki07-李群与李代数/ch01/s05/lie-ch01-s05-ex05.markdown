## 题面

**第 5 题**

第 5 节的约定除非另有说明均有效。

设 $\mathfrak{g}$ 为李代数，$(\mathcal{D}^0\mathfrak{g},\mathcal{D}^1\mathfrak{g},\ldots ,\mathcal{D}^n\mathfrak{g})$ 为 $\mathfrak{g}$ 的导代数序列（ $n\geqslant 0,\mathcal{D}^{n - 1}\mathfrak{g}\neq \mathcal{D}^n\mathfrak{g}$ ）。则 $\dim \mathcal{D}^i\mathfrak{g} / \mathcal{D}^{i + 1}\mathfrak{g}\geqslant 2^{i - 1} + 1$ 对 $1\leqslant i\leqslant n - 2$ 成立。（对 $\mathcal{D}^n\mathfrak{g}$ 取商，归结为 $\mathfrak{g}$ 可解的情形。然后利用 $\mathcal{D}_{\mathfrak{g}}$ 幂零这一事实以及第 4 节练习 7 (c)。）

## 解答

商掉 $\mathcal D^n\mathfrak g$ 后，所考察的相邻商不变。此时 $\mathfrak g$ 可解，且其导出长度恰为 $n$：第 $n-1$ 项非零，若早先相邻两项相等则一直相等。特征零下 $\mathfrak h=\mathcal D\mathfrak g$ 幂零（§5 定理 1 的推论）。对 $1\le i\le n-2$，有 $\mathcal D^{i-1}\mathfrak h=\mathcal D^i\mathfrak g$ 不交换，因为 $\mathcal D^{i+1}\mathfrak g\ne0$。应用 §4 第 7 题（c），得到相邻商维数至少 $2^{i-1}+1$。

---
