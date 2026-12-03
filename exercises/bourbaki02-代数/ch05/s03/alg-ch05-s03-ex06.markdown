## 题面

\* 设 C 是一个不可数的代数闭域，且 $\mathbf{P} = \mathbf{C}[(\mathbf{X}_i)_{i \in I}]$ 是 C 上的一个多项式代数。给定 P 的元素的两个族 $(f_\alpha)_{\alpha \in A}, (g_\beta)_{\beta \in B}$ ，假设：a) B 与 I 都是可数的。

b) 对于每个有限子集 $\mathbf{A}'$ （ $\mathbf{A}$ 的）与每个有限子集 $\mathbf{B}'$ （ $\mathbf{B}$ 的），存在 $(x_i)_{i\in I} \in C^I$ 使得

$$
f _ {\alpha} (x _ {i}) = 0 \quad \text { and } \quad g _ {\beta} (x _ {i}) \neq 0 \quad \text { for   all } \quad \alpha \in \mathbf {A} ^ {\prime}, \beta \in \mathbf {B} ^ {\prime}.
$$

证明此时存在 $(x_{i})_{i\in I}\in \mathbf{C}^{I}$ 使得

$$
f _ {\alpha} (x _ {i}) = 0 \quad \text { and } \quad g _ {\beta} (x _ {i}) \neq 0 \quad \text { for   all } \quad \alpha \in A, \beta \in B.
$$

（设 $(\mathbf{Y}_{\beta})_{\beta \in \mathbb{B}}$ 是以 $\mathbf{B}$ 为指标集的未定元族，并设 $\mathbf{Q}$ 为多项式代数 $\mathbf{C}[(\mathbf{X}_i)_{i\in I}, (\mathbf{Y}_{\beta})_{\beta \in \mathbb{B}}]$ 。设 $\Lambda$ 为 $\mathbf{Q}$ 关于由诸 $f_{\alpha}$ 与诸 $1 - g_{\alpha}\mathbf{Y}_{\alpha}$ 生成的理想所成的商。证明 $\Lambda \neq 0$ （借助 $a)$ 与 $b)$ ），并对 $\Lambda$ 的一个极大理想应用习题 5。）\*

## 解答

另添可数族 $(Y_\beta)$，在 $Q=C[(X_i),(Y_\beta)]$ 中令 $J$ 由所有 $f_\alpha$ 与 $1-g_\beta Y_\beta$ 生成。若 $1\in J$，则用到的生成关系只有有限多条。由题设可选 $(x_i)$ 使所涉及的 $f_\alpha$ 为零、各相应 $g_\beta$ 非零。再令 $Y_\beta=g_\beta(x)^{-1}$，其余 $Y_\beta$ 任取。这样评价会使表示 $1$ 的有限和变成零，矛盾。因此 $\Lambda=Q/J\ne0$。

取 $\Lambda$ 的极大理想。该代数由可数族生成，而 $C$ 不可数，故由习题 5，极大理想的剩余域是 $C$。设各 $X_i$ 在该商中的像为 $x_i$。所有 $f_\alpha$ 的像为零，而关系 $g_\beta Y_\beta=1$ 说明所有 $g_\beta(x)$ 非零。于是这个 $(x_i)$ 同时满足全部条件。

---
