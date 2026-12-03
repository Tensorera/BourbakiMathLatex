## 题面

¶ 设 $n \in \mathbf{N}$。用 $\mathcal{D}_{n}$ 表示 $\mathbf{N}^{n}$ 中由元素 $(p_{1},\ldots,p_{n})$（满足 $p_{1} \geqslant \cdots \geqslant p_{n}$ 的元素）组成的子集；赋予它字典序。对 $\mathbf{p} \in \mathcal{D}_{n}$，用 $\mathbf{p}'$ 表示 $\mathcal{D}_{n}$ 中由 $p_{i}' = p_{i} + n - i$ 定义的元素。设 $\mathbf{X} = (\mathrm{X}_{1},\ldots,\mathrm{X}_{n})$ 是一个变量序列；令 $\Delta(\mathbf{X}) = \prod_{i<j}(\mathrm{X}_{i} - \mathrm{X}_{j})$。

a) 设 $\mathrm{P} \in \mathbf{Z}[\mathbf{X}]$ 是一个反对称多项式，即满足关系 $\mathrm{P}(\mathrm{X}_{\sigma(1)}, \ldots, \mathrm{X}_{\sigma(n)}) = \varepsilon(\sigma)\mathrm{P}(\mathrm{X}_1, \ldots, \mathrm{X}_n)$（对每个元素 $\sigma \in \mathfrak{S}_n$）的多项式。证明存在对称多项式 $\mathrm{Q} \in \mathbf{Z}[\mathbf{X}]$，使得 $\mathrm{P} = \Delta\mathrm{Q}$。

b) 对每个 $\mathbf{p} \in \mathcal{D}_n$，令 $S_{\mathbf{p}}(\mathbf{X}) = \Delta(\mathbf{X})^{-1} \det(X_j^{p_i'})_{1 \leqslant i,j \leqslant n}$。证明 $S_{\mathbf{p}}$ 是一个次数为 $\sum p_i$、具有整系数的齐次对称多项式。

c) 若 $\mathbf{q} = (q_i)_{1\leqslant i\leqslant n}$ 是 $\mathcal{D}_n$ 的一个元素，而 $P$ 是 $\mathbf{Q}[\mathbf{X}]$ 的一个元素，则用 $[P]_{\mathbf{q}}$ 表示单项式 $\mathbf{x}^{\mathbf{q}}$ 在 $P$ 中的系数。令 $K_{\mathbf{pq}} = [S_{\mathbf{p}}]_{\mathbf{q}}$。证明我们有 $K_{\mathbf{pp}} = 1$ 与 $K_{\mathbf{pq}} = 0$（对 $\mathbf{q} > \mathbf{p}$）（按字典序展开等式 $\det(X_j^{p_i'}) = S_{\mathbf{p}}(\mathbf{X})\Delta(\mathbf{X})$）。由此推出，诸多项式 $S_{p}$（$p \in \mathcal{D}_{n}$）构成 Z[X] 中由对称多项式组成的 Z-子模的一组基。

d) 设 $\mathbf{Y} = (\mathrm{Y}_1, \ldots, \mathrm{Y}_n)$ 是一个变量序列。证明形式幂级数的等式

$$
\prod_ {1 \leqslant i, j \leqslant n} (1 - \mathrm{X} _ {i} \mathrm{Y} _ {j}) ^ {- 1} = \sum_ {\mathbf {p} \in \mathcal {D} _ {n}} \mathrm{S} _ {\mathbf {p}} (\mathbf {X})   \mathrm{S} _ {\mathbf {p}} (\mathbf {Y})
$$

（利用等式 $\det\big((1 - X_iY_j)^{-1}\big)_{1\leqslant i,j\leqslant n} = \Delta(\mathbf{X})\Delta(\mathbf{Y})\prod_{1\leqslant i,j\leqslant n}(1 - X_iY_j)^{-1}$（参见 III, §8, 第 639 页，习题 5），把 $(1 - T)^{-1}$ 作为形式幂级数展开以计算左边）。

e) 设 $\mathrm{P} \in \mathbf{Q}[\mathbf{X}]$ 是一个对称多项式。对每个 $\mathbf{p} \in \mathcal{D}_n$，令 $\omega_{\mathbf{p}}(\mathrm{P}) = [\mathrm{P}\Delta]_{\mathbf{p}'}$。证明等式 $\omega_{\mathbf{p}}(\mathrm{S}_{\mathbf{q}}) = \delta_{\mathbf{pq}}$。由此推出，对每个 $\mathbf{q} \in \mathcal{D}_n$，我们有 $[\mathrm{P}]_{\mathbf{q}} = \sum_{\mathbf{p} \in \mathcal{D}_n} \mathrm{K}_{\mathbf{pq}} \omega_{\mathbf{p}}(\mathrm{P})$。

$f)$ 对 $\boldsymbol{\alpha}\in\mathbf{N}^{n}$，令 $f^{\boldsymbol{\alpha}}(\mathbf{X})=\prod_{j=1}^{n}(\sum_{i}\mathrm{X}_{i}^{j})^{\alpha_{j}}$ 与 $c_{\boldsymbol{\alpha}}=\prod_{j=1}^{n}\frac{1}{j^{\alpha_{j}}\alpha_{j}!}$。证明我们有 $\sum_{\boldsymbol{\alpha}\in\mathbf{N}^{n}}c_{\boldsymbol{\alpha}}\omega_{\mathbf{p}}(f^{\boldsymbol{\alpha}})\omega_{\mathbf{q}}(f^{\boldsymbol{\alpha}})=\delta_{\mathbf{pq}}$（对 $\mathbf{p},\mathbf{q}$（$\mathcal{D}_{n}$ 中的元素））（注意我们有

$$
\prod_ {1 \leqslant i, j \leqslant n} (1 - \mathrm{X} _ {i} \mathrm{Y} _ {j}) ^ {- 1} = \prod_ {k = 0} ^ {\infty} \exp \bigl (\frac {1}{k} (\sum_ {i} \mathrm{X} _ {i} ^ {k}) (\sum_ {j} \mathrm{Y} _ {j} ^ {k}) \bigr) = \sum_ {\boldsymbol {\alpha} \in \mathbf {N} ^ {n}} c _ {\boldsymbol {\alpha}} f ^ {\boldsymbol {\alpha}} (\mathbf {X}) f ^ {\boldsymbol {\alpha}} (\mathbf {Y}) \bigr).
$$

## 解答

a) 令 $X_i=X_j$，交换这两变量使 $P$ 变号但数值不变，所以代入结果为零（系数在 $\mathbf Z$）。故每个 $X_i-X_j$ 都整除 $P$；它们为两两不相伴的素元，乘积 $\Delta$ 整除 $P$。除后的式子在置换下不变。

b) 分子是反对称式，由 a) 整除 $\Delta$，所得是整数系数对称式。分子总次数 $\sum_i p_i+n(n-1)/2$，除后得次数 $\sum_i p_i$。

c) 按 $X_1>\cdots>X_n$ 的字典序，$\Delta$ 的首项为 $\prod_i X_i^{n-i}$，系数 $1$。行列式的首项系数 $1$、指数 $\mathbf p'$，因为严格递降的指数依序分到 $X_1,X_2,\ldots$。所以 $S_{\mathbf p}$ 的首项为 $\mathbf X^{\mathbf p}$，系数 $1$，得到三角性。每个对称式按单项式对称和分组，每个齐次次数中只有有限指标；三角性使这些 $S_{\mathbf p}$ 相对该基的变换为整系数幺三角矩阵，故为基。

d) 在题给 Cauchy 行列式的左边将各项展开为 $\sum_{r\ge0}X_i^rY_j^r$。用 Cauchy–Binet（先截断，逐次数再取极限），行列式变成各严格递降的 $n$ 个非负指数集合所成的两行列式乘积之和。每个指数列唯一是 $\mathbf p'$，所以换成 $S_{\mathbf p}$ 并约去 $\Delta(\mathbf X)\Delta(\mathbf Y)$ 即得。

e) $\Delta S_{\mathbf q}$ 是由指数列 $\mathbf q'$ 的全部排列组成的行列式。在一种严格递降的指数列 $\mathbf p'$ 上找系数，只能是 $\mathbf p=\mathbf q$ 的恒等项，系数 $1$。故 $\omega_{\mathbf p}$ 取出 $S_{\mathbf p}$ 基中的系数，再取原单项式系数即得所述等式。

f) 题面指数乘积应从 $k=1$ 开始，$\boldsymbol\alpha$ 应遍历对所有 $j\ge1$ 有限支撑的序列，或者将结论限定在 $|\mathbf p|,|\mathbf q|\le n$。确实，形式对数给
$$
\prod_{i,j}(1-X_iY_j)^{-1}
=\exp\left(\sum_{k\ge1}\frac{p_k(\mathbf X)p_k(\mathbf Y)}{k}\right),
\qquad p_k(\mathbf X)=\sum_i X_i^k.
$$
展开指数，在固定双次数只有有限项，得 $\sum_\alpha c_\alpha f^\alpha(\mathbf X)f^\alpha(\mathbf Y)$。将 $\omega_{\mathbf p}$ 和 $\omega_{\mathbf q}$ 分别施于两组变量，d)、e) 使另一边恰为 $\delta_{\mathbf p\mathbf q}$。若按题面只用 $j\le n$ 而不限制次数，取 $n=1,\mathbf p=\mathbf q=(2)$，左边为 $1/2$，即可见其失败。

---
