## 题面

**第 5 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

假设 g 可分裂。若 h 是 g 的分裂嘉当子代数，则以 $\mathrm{E}(\mathfrak{h})$ 表示 $\mathrm{Aut}_{e}(\mathfrak{g})$ 中由诸 $e^{\operatorname{ad} x}, x \in \mathfrak{g}^{\alpha}(\mathfrak{h}), \alpha \in \mathrm{R}(\mathfrak{g}, \mathfrak{h})$ 生成的子群，参见第VII章§3第2节。

**a)** 令 $\mathfrak{b}$ 为 $\mathfrak{g}$ 的包含 $\mathfrak{h}$ 的 Borel 子代数，令 $\mathfrak{h}_1$ 为 $\mathfrak{b}$ 的嘉当子代数。证明 $\mathfrak{h}_1$ 与 $\mathfrak{h}$ 经 $\mathrm{E}(\mathfrak{h})$ 的一个元素共轭。由此推出 $\mathrm{E}(\mathfrak{h}) = \mathrm{E}(\mathfrak{h}_1)$。

**b)** 令 $\mathfrak{h}'$ 为 $\mathfrak{g}$ 的分裂嘉当子代数。证明 $\mathrm{E}(\mathfrak{g}) = \mathrm{E}(\mathfrak{h}')$。（若 $\mathfrak{b}'$ 是包含 $\mathfrak{h}'$ 的 Borel 子代数，选取 $\mathfrak{h}_1$ 为 $\mathfrak{b} \cap \mathfrak{b}'$ 的一个嘉当子代数，并应用 $a$ ) 证明 $\mathrm{E}(\mathfrak{h}) = \mathrm{E}(\mathfrak{h}_1) = \mathrm{E}(\mathfrak{h}')$。）

**c)** 令 $x$ 为 $\mathfrak{g}$ 的幂零元素。证明 $e^{\mathrm{ad}x} \in \mathrm{E}(\mathfrak{h})$。（利用 b) 和定理1的推论2，化归到 $x \in [\mathfrak{b}, \mathfrak{b}]$ 的情形。）由此推出 $\mathrm{E}(\mathfrak{h}) = \mathrm{Aut}_e(\mathfrak{g})$。

## 解答

先注意对正根幂零代数 $\mathfrak n=\sum_{\alpha>0}\mathfrak g^\alpha$，$\exp(\operatorname{ad}\mathfrak n)\subseteq E(\mathfrak h)$。按根高过滤 $\mathfrak n$，括号使高度相加；由 BCH 公式，在每一高度的相邻商中指数乘积对应于相加。因此给定 $x\in\mathfrak n$，先用各高度一的根空间指数匹配该层，再逐层用更高根空间指数纠正误差，直到最高高度，得到 $\exp(\operatorname{ad}x)$ 为所要求的乘积。

**(a)** $\mathfrak h$ 也是 $\mathfrak b$ 的 Cartan 子代数，且 $[\mathfrak b,\mathfrak b]=\mathfrak n$。可解代数 Cartan 子代数的共轭定理给出某个 $\exp(\operatorname{ad}x)$（$x\in\mathcal C^\infty\mathfrak b\subseteq\mathfrak n$）将 $\mathfrak h$ 送到 $\mathfrak h_1$。由前述，它在 $E(\mathfrak h)$ 内。对任何自同构 $u$，根空间被一起搬运，故 $uE(\mathfrak h)u^{-1}=E(u\mathfrak h)$。取此 $u$，得到两群相等。

**(b)** 取分别包含 $\mathfrak h,\mathfrak h'$ 的 Borel 子代数 $\mathfrak b,\mathfrak b'$。由 §3 命题 10，其交含一个分裂 Cartan 子代数 $\mathfrak h_1$，它在两个 Borel 中也都是 Cartan 子代数。分别应用（a），得 $E(\mathfrak h)=E(\mathfrak h_1)=E(\mathfrak h')$。因此这个群与所选分裂 Cartan 无关，即题中 $E(\mathfrak g)$。

**(c)** 由本节定理 1 推论 2，幂零元素 $x$ 位于某 Borel 子代数中。取一个分裂 Cartan 子代数 $\mathfrak h_1$ 于其中；Borel 里的幂零元素恰是其导出代数 $\mathfrak n_1$（§3 命题 9）。因此 $\exp(\operatorname{ad}x)\in E(\mathfrak h_1)=E(\mathfrak h)$。由于这些指数生成 $\operatorname{Aut}_e(\mathfrak g)$，故相等。

---
