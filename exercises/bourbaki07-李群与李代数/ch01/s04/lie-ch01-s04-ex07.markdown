## 题面

**第 7 题**

第 4 节的约定除非另有说明均有效。

**(a)** 令 V 为定义在$K$上的有限维向量空间，$\mathfrak{g}$为 V 上幂零自同态组成的李代数，$(\mathrm{V}_{r})_{0 \leq r \leq n}$为 V 的递减向量子空间序列，满足$V_{0} = V, V_{n} = \{0\}$，且$\mathfrak{g}(\mathrm{V}_{r}) \subset V_{r+1}$在$0 \leq r < n$时成立。通过对 i 归纳证明$(\mathcal{D}^{i}\mathfrak{g})(\mathrm{V}_{r}) \subset V_{r+2^{i}}$。若$\dim V \geq 2^{i}$，则 V 中被$\mathcal{D}^{i}\mathfrak{g}$湮灭的元素所成子空间的维数$\geqslant 2^{i}$。若$\dim V \leqslant 2^{i}$，则$\mathcal{D}^{i}\mathfrak{g} = \{0\}$。

**(b)** 令$\mathfrak{g}$为幂零李代数，$i$为满足$\geqslant 0$的整数。若$\dim \mathcal{D}^{i}\mathfrak{g} > 2^{i} + 1$，则$\mathcal{D}^{i}\mathfrak{g}$的中心维数$\geqslant 2^{i}$。若$\dim \mathcal{D}^{i}\mathfrak{g} \leqslant 2^{i} + 1$，则$\mathcal{D}^{i}\mathfrak{g}$为交换的。（将 (a) 应用于$\mathcal{D}^{i}\mathfrak{g}$上的$\operatorname{ad}_{\mathfrak{g}} x, x \in \mathfrak{g}$的限制。）

**(c)** 令$\mathfrak{g}$为幂零李代数，$i$为满足$\geqslant 0$的整数。若$\mathcal{D}^{i}\mathfrak{g}$不交换，则$\mathcal{D}^{i}\mathfrak{g}/\mathcal{D}^{i+1}\mathfrak{g}$的维数$\geqslant 2^{i} + 1$。（将其转到商代数，化归为$\dim \mathcal{D}^{i+1}\mathfrak{g} = 1$的情形，并使用 (b)。）

## 解答

**(a)** 当 $i=0$ 时结论即假设。当 $i$ 步成立时，来自 $\mathcal D^i\mathfrak g$ 的两个算子的乘积把 $V_r$ 映到 $V_{r+2\cdot2^i}$，故其交换子也如此。超出旗末端的子空间按零处理。求维数时可取 Engel 定理给出的完整旗，使 $n=\dim V$ 且 $\dim V_r=n-r$。若 $n\ge2^i$，则 $V_{n-2^i}$ 被 $\mathcal D^i\mathfrak g$ 消去，维数为 $2^i$；若 $n\le2^i$，则 $V_0$ 即被消去。

**(b)** 将（a）用于 $\mathfrak g$ 在 $\mathfrak a=\mathcal D^i\mathfrak g$ 上的伴随像。派生列与满射取像交换，所以 $\mathcal D^i$ 的像正是 $\mathfrak a$ 在自身上的伴随像，其共同零空间就是 $Z(\mathfrak a)$。若 $\dim\mathfrak a\le 2^i$，由（a）它交换。若 $\dim\mathfrak a\ge2^i$，其中心维数至少为 $2^i$，在 $\dim\mathfrak a=2^i+1$ 时再用 §1 第 2 题也得交换。

**(c)** 若 $\mathcal D^{i+1}\mathfrak g\ne0$，在该空间的伴随作用上用完整的 Engel 旗取余维一的 $\mathfrak g$-稳定子空间 $\mathfrak k$，它是 $\mathfrak g$ 的理想。商掉它后，$\mathcal D^i$ 仍不交换，但 $\mathcal D^{i+1}$ 为一维，且二者之商不变。由（b）可知降至该商代数后 $\dim\mathcal D^i>2^i+1$，再扣除一维便得所需下界。

---
