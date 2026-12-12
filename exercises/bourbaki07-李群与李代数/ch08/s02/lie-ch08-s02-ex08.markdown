## 题面

**第 8 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

**a)** 设 g 是李代数，n 为一个 $\geq 0$ 的整数。令 $\Sigma_{n}(\mathfrak{g})$ 为 $g^{n}$ 的子集，由作为 k-代数生成 g 的族 $(x_{1},\ldots,x_{n})$ 组成。证明 $\Sigma_{n}(\mathfrak{g})$ 在 Zariski 拓扑中是 $g^{n}$ 的开集（第 VII 章附录 I）。如果 $k'$ 是 k 的扩域，则 $\Sigma_{n}(\mathfrak{g}_{(k')})\cap\mathfrak{g}^{n}=\Sigma_{n}(\mathfrak{g})$。推出，如果 $\mathfrak{g}_{(k')}$ 可由 n 个元素生成，则 g 也可以。

**b)** 设 $(\mathfrak{g},\mathfrak{h})$ 是一个分裂半单李代数。令 $x$ 是 $\mathfrak{h}$ 中满足：$\alpha (x)\neq 0$ 对所有 $\alpha \in \mathrm{R}$ 成立，且 $\alpha (x)\neq \beta (x)$ 对任意两个不同的 $\alpha ,\beta \in \mathrm{R}$ 成立的元素。对所有 $\alpha \in \mathrm{R}$，令 $y_{\alpha}$ 为 $\mathfrak{g}^{\alpha}$ 的一个非零元素，并令 $y = \sum_{\alpha \in \mathrm{R}}y_{\alpha}$。证明，对所有 $\alpha \in \mathrm{R}$，存在一个无常数项的多项式 $\mathrm{P}_{\alpha}(\mathrm{T})\in k[\mathrm{T}]$，使得 $y_{\alpha} = \mathrm{P}_{\alpha}(\mathrm{ad}x).y$。推出 $\mathfrak{g}$ 由 $\{x,y\}$ 生成。

**c)** 利用 $a$ ) 和 $b$ )，证明每个半单李代数都可由两个元素生成。

## 解答

**a)** 考虑生成元和由它们递归作括号的所有词。每个词的坐标为原元坐标的多项式。生成整个 $\mathfrak g$ 当且仅当某组 $d=\dim\mathfrak g$ 个词的坐标行列式非零。因此生成集合为这些非零处之并，是开集。同一行列式检验在扩域不改变原域点的条件。若某扩域有生成点，至少某个此类行列式多项式非零；$k$ 特征零所以无限，非零多项式不能在 $k$ 的全部坐标点消失，故原域亦有生成点。

**b)** 在不同的点 $0$ 和 $\beta(x)$ 上插值：取 $P_\alpha(0)=0$ 且 $P_\alpha(\beta(x))=\delta_{\alpha\beta}$。因 $\operatorname{ad}x$ 在根空间上以 $\beta(x)$ 作用，直接抽出 $y_\alpha$。各根空间因此属于生成子代数，且 $[\mathfrak g^\alpha,\mathfrak g^{-\alpha}]=kH_\alpha$ 生成 Cartan，故得到全代数。这样的 $x$ 可避开有限个真超平面而选取。

**c)** 扩到代数闭域后半单代数分裂，由 b) 有二生成元，再用 a) 降回。

---
