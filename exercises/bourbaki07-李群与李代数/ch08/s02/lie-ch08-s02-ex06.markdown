## 题面

**第 6 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

设 $(X_{\alpha})_{\alpha\in\mathbb{R}}$ 是分裂半单李代数 $(\mathfrak{g},\mathfrak{h})$ 中的一个谢瓦莱系。令 $\alpha,\beta\in R$，并令 p（分别为 q）是满足 $\beta+j\alpha\in R$（分别为 $\beta-j\alpha\in R$）的最大整数 j，参见~引理 4。证明

$$
\operatorname{ad} (X _ {\alpha}) ^ {k} (X _ {\beta - q \alpha}) = \pm k! X _ {\beta + (k - q) \alpha} \text { for } 0 \leq k \leq p + q.
$$

推出命题 8 中的代数 $\mathfrak{g}_{\mathbf{Z}}$ 在 $\mathrm{ad}(X_{\alpha})^k / k!$ 和 $e^{\mathrm{ad}(X_{\alpha})}$ 下稳定（参见~§12）。

## 解答

题定根串公式要求 $\beta\ne\pm\alpha$；若取 $\beta=-\alpha$，中间为 $0$ 权而非根向量，题式字面无意义。对非平行的根，从串首 $\beta-q\alpha$ 出发，第 $j$ 个向上括号的反向长度为 $j-1$。Chevalley 系数公式给该括号系数 $\pm j$。逐步相乘，即第 $k$ 次为 $\pm k! X_{\beta+(k-q)\alpha}$。越过串末则为零。对串中任意起点，连续系数的乘积除以 $k!$ 是某个二项式系数带符号，故保持整数根格。

另有 $\operatorname{ad}X_\alpha(X_{-\alpha})=-H_\alpha$，再作用得到 $2X_\alpha$，更高次为零，所以除幂也保持格；对 $X_\alpha$ 自身立即。对 Cartan 格元 $h$，一次括号为 $-\alpha(h)X_\alpha$，系数整数，更高次为零。至此 $\operatorname{ad}(X_\alpha)^k/k!$ 对全部格生成元保持，有限和即 $\exp(\operatorname{ad}X_\alpha)$ 也保持（负号的指数同理，所以实际给格自同构）。

---
