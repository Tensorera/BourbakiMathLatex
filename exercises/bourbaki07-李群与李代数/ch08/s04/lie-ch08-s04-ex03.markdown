## 题面

**第 3 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

本段中所考察的李代数不一定是有限维的。

令 $(\mathfrak{g},\mathfrak{h})$ 为分裂半单李代数，R 为相应的根系，B 为 R 的一个基。对任意 $\alpha \in \mathrm{B}$（分别地，对任意一对 $(\alpha ,\beta)\in \mathrm{B}^2$），令 $\mathrm{R}(\alpha)$（分别地，令 $\mathrm{R}(\alpha ,\beta)$）为 R 中由 $\pm \alpha$ 构成的闭子集（分别地，为包含 $\pm \alpha$ 和 $\pm \beta$ 的最小闭子集）。令 $\mathfrak{g}(\alpha)$（分别地，令 $\mathfrak{g}(\alpha ,\beta)$）为代数 $\mathfrak{h} + \mathfrak{g}^{\mathrm{R}(\alpha)}$（分别地，代数 $\mathfrak{h} + \mathfrak{g}^{\mathrm{R}(\alpha ,\beta)}$）的导代数，参见§3。

**a)** 证明 $\mathfrak{g}(\alpha) = kH_{\alpha}\oplus \mathfrak{g}^{\alpha}\oplus \mathfrak{g}^{-\alpha}$；它同构于 $\mathfrak{sl}(2,k)$。

**b)** 证明 $\mathfrak{g}(\alpha,\beta)$ 是半单的，且由 $\mathfrak{g}(\alpha)$ 和 $\mathfrak{g}(\beta)$ 生成。其根系可以与 $\mathrm{R}(\alpha,\beta)$ 相识别。

**c)** 令 $\mathfrak{s}$ 为李代数（不一定有限维）。对所有 $\alpha \in \mathrm{B}$，令 $f_{\alpha}$ 为从 $\mathfrak{g}(\alpha)$ 到 $\mathfrak{s}$ 的同态。假设对任意一对 $(\alpha, \beta)$，存在同态 $f_{\alpha \beta}: \mathfrak{g}(\alpha, \beta) \to \mathfrak{s}$，同时延拓 $f_{\alpha}$ 和 $f_{\beta}$。证明在这种情况下，存在唯一同态 $f: \mathfrak{g} \to \mathfrak{s}$，延拓各个 $f_{\alpha}$。（使用命题4 (i)。）

## 解答

**a)** $[X_\alpha,X_{-\alpha}]=-H_\alpha$，根括号与 $\mathfrak h$ 的作用给导理想恰为所列三条线，且对应标准的两个根向量与 Cartan 元，得到 $\mathfrak{sl}_2$。

**b)** $R(\alpha,\beta)$ 取负稳定且成根的加法封闭，所以其根向量连同相应余根张成半单代数；其根系即该子系。它的各根线可从 $\pm\alpha,\pm\beta$ 开始，每遇到成根的和通过非零根括号生成。有限步闭包正好是 $R(\alpha,\beta)$，余根由正负根括号生成，故由两秩一代数生成。

**c)** 在每个秩一像中定义三个生成元的像。秩一关系由 $f_\alpha$ 保持，任意涉及两个不同简单根的关系（包括交叉括号、Cartan 权作用和 Serre 关系）都在相应 $\mathfrak g(\alpha,\beta)$ 内，由共同延拓 $f_{\alpha\beta}$ 保持。故命题 4 的 Serre 表示给全代数同态 $f$。这些元生成 $\mathfrak g$，故唯一。

---
