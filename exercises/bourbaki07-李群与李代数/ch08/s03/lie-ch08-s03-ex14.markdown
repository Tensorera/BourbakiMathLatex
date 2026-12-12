## 题面

**第 14 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

保留命题 9 的记号。

**a)** 令 $\alpha \in \mathrm{B}$。证明 $\mathfrak{n} \cap \operatorname{Kerad} X_{\alpha}$ 是各 $\mathfrak{g}^{\beta}$ 的直和，其中 $\beta$ 属于 $\mathrm{R}_{+}$ 中满足 $\alpha + \beta \notin \mathrm{R}_{+}$ 的元素集合。

**b)** 推出，如果 g 是单的，则 n 的中心等于 $g^{\tilde{\alpha}}$，其中 $\tilde{\alpha}$ 是 $R_{+}$ 的最高根。在一般情形下，n 的中心维数等于 g 的单分量数。

## 解答

**a)** 对 $\mathfrak g^\beta$，$\operatorname{ad}X_\alpha$ 若 $\alpha+\beta$ 为根就给至 $\mathfrak g^{\alpha+\beta}$ 的非零映射，否则为零。不同 $\beta$ 的非零像在不同权空间，故不能抵消，得到题给直和。

**b)** $\mathfrak n$ 由简单正根向量生成，因此中心是 a) 的核对所有 $\alpha\in B$ 的交。在不可约根系中，不能再加简单正根的正根只有最高根（也可从伴随模简单性看：被所有简单上升算子消灭的权向量只能是最高权向量）。故只保留 $\mathfrak g^{\widetilde\alpha}$，维数为一。一般情形 $\mathfrak n$ 是各简单分量的相应正根代数的直和，中心也作直和，维数即分量数。

---
