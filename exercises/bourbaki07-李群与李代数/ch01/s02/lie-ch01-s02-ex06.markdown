## 题面

**第 6 题**

设 g 是环 K 上的李 p-代数，满足 $pK = \{0\}$（p 为素数），U 为其包络代数，$\sigma$ 是将 g 映入 U 的典范映射。令 J 为 U 的双边理想，由下列元素生成：$(\sigma(x))^{p} - \sigma(x^{[p]})$，其中 x 遍历 g。结合代数 $\tilde{U} = U/J$ 称为 g 的限制包络代数。映射 $\sigma$ 在取商后定义映射 $\tilde{\sigma}$（称为典范映射）将 g 映入 $\tilde{U}$ ，它是 p-同态（当 $\tilde{U}$ 被视为李 p-代数时）。

**(a)** 代数 $\tilde{\mathbf{U}}$ 与映射 $\tilde{\sigma}$ 是以下泛映射问题的解：对每个 $p$ -同态 $f$，将 $\mathfrak{g}$ 映入结合代数 $\mathbf{B}$ 上的 $\mathbf{K}$（视为李 $p$-代数），存在唯一一个 K-同态 $f'$，将 $\tilde{\mathbf{U}}$ 映入 $\mathbf{B}$（连同它们的结合代数结构）满足 $f = f' \circ \tilde{\sigma}$。

**(b)** 证明，若 $(b_{\lambda})_{\lambda \in \Lambda}$ 是 $\mathfrak{g}$（其中 $\Lambda$ 完全有序），$\tilde{\sigma}$ 是单射，且若 $x$ 与 $\tilde{\sigma}(x)$ 在 $x\in \mathfrak{g}$ 中视为同一对象，则元素 $\Pi_{\lambda}b_{\lambda}^{\nu_{\lambda}}$（其中 $\lambda$ 按递增顺序排列，$\nu_{\lambda}$ 除有限多个外均为零，且 $0\leqslant \nu_{\lambda} < p$ 对所有 $\lambda$）构成 $\tilde{\mathbf{U}}$ 的一组基。（规范地将 $\mathfrak{g}$ 与 $\mathrm{U}$ 识别为子模，记 $\phi (x) = x^{p} - x^{[p]}$ 对所有 $x\in g$。（对每个复合指标 $\alpha = (\alpha_{\lambda})\in \mathbf{N}^{(\Lambda)}$，令 $\alpha_{\lambda} = \beta_{\lambda} + p\gamma_{\lambda}$ 满足 $0\leqslant \beta_{\lambda} < p$，并令

$$
\mathrm{T} _ {\alpha} = (\Pi_ {\lambda} b _ {\lambda} ^ {\beta_ {\lambda}}) (\Pi_ {\lambda} (\phi (b _ {\lambda})) ^ {\gamma_ {\lambda}}).
$$

证明 $T_{\alpha}$ 构成 U 的一组基；而满足 $T_{\alpha}$ 的 $\gamma = (\gamma_{\lambda}) \neq 0$ 构成 J 的一组基；注意 $\phi(b_{\lambda})$ 属于 U 的中心。）

## 解答

**(a)** 包络代数的泛性质先给出 $U\to B$ 的唯一同态。因 $f$ 保持 $p$-映射，此同态消去 $J$ 的所有生成元，因此唯一地经 $U/J$ 分解。反过来，同态与 $\widetilde\sigma$ 复合必保持李括号和 $p$-幂。

**(b)** 由第 5 题，$\phi(x)=x^p-x^{[p]}$ 是取值于中心的半线性映射，所以 $J$ 由各 $\phi(b_\lambda)$ 生成。在 PBW 滤过的关联分次代数中，$T_\alpha$ 的首符号正是 $\prod_\lambda b_\lambda^{\alpha_\lambda}$。每层次数中这些符号构成基，故向下消去最大次数证明 $T_\alpha$ 张成；在任一有限线性关系中取最大次数，又证明线性无关。中央性给出
$$
T_\alpha\phi(b_\lambda)=T_{\alpha+p\varepsilon_\lambda}.
$$
因此 $J$ 恰由 $\gamma\ne0$ 的 $T_\alpha$ 张成。商中余下的基是各指数均小于 $p$ 的有序单项式，包含所有 $b_\lambda$，故典范映射单射。

---
