## 题面

**第 19 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

所考察的所有 g-模（习题14和15中的模除外）均假定为有限维的。

回忆命题10的记号。令 $\bar{k}$ 为 $k$ 的代数闭包。若 $x \in \mathfrak{g}$，以 $\mathcal{X}_{\mathrm{E}}(x)$（分别地，$\mathcal{X}_{\mathrm{F}}(x)$、分别地，$\mathcal{X}_{\mathrm{G}}(x)$）表示 $x_{\mathrm{E}}$（分别地，$x_{\mathrm{F}}$、分别地，$x_{\mathrm{G}}$）在 $\bar{k}$ 中的特征值集合。证明 $\mathcal{X}_{\mathrm{G}}(x) = \mathcal{X}_{\mathrm{E}}(x) + \mathcal{X}_{\mathrm{F}}(x)$ 对所有 $x \in \mathfrak{g}$ 成立，并且在给定 E 和 F 时，此性质在同构意义下刻画单 $\mathfrak{g}$-模 G。

## 解答

对任一 $H$ 在实 Cartan 上视作支撑泛函，$\operatorname{conv}W\lambda$ 和 $\operatorname{conv}W\mu$ 的最大值可在同一 Weyl 室同时取得。因此
$$
\operatorname{conv}W\lambda+\operatorname{conv}W\mu
=\operatorname{conv}W(\lambda+\mu).
$$
任一权和还与 $\lambda+\mu$ 模 $Q$ 同余，习题 1 遂给它是 $G$ 的权；反向包含来自 $G\subset E\otimes F$。任意 $x$ 在代数闭包上作加法 Jordan 分解，半单部分内共轭入 $\mathfrak h$，幂零部分在每个表示下仍幂零且与半单部分交换，所以仅半单部分决定谱，从而得所求等式。若另一单模给同一谱，对在有限多个待比较权上取值互异的 $H$ 便得到相同权集。权集的唯一最高权决定模。

---
