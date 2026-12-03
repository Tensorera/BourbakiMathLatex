## 题面

**第 16 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 g 为 $A_{l}$ 型（$l \geq 2$）的绝对单李代数，$\bar{k}$ 为 k 的代数闭包，$\pi : \operatorname{Gal}(\bar{k}/k) \to \operatorname{Aut}(\bar{\mathbf{R}},\bar{\mathbf{B}})$ 为 §5 习题8 中定义的同态。

**a)** 假设 $\pi$ 平凡。证明存在恰好两个双边理想 $\mathfrak{m}$ 与 $\mathfrak{m}'$（$\mathrm{U}(\mathfrak{g})$ 的），使得 $\mathrm{D} = \mathrm{U}(\mathfrak{g}) / \mathfrak{m}$ 与 $\mathrm{D}' = \mathrm{U}(\mathfrak{g}) / \mathfrak{m}'$ 都是维数为 $(l + 1)^2$ 的中心单代数（利用 §7 习题8）。$\mathrm{U}(\mathfrak{g})$ 的主反自同构互换 $\mathfrak{m}$ 与 $\mathfrak{m}'$；特别地，$\mathrm{D}'$ 同构于 D 的反代数。复合映射 $\mathfrak{g} \to \mathrm{U}(\mathfrak{g}) \to \mathrm{D}$ 把 $\mathfrak{g}$ 与 D 中由迹为零的元素组成的李子代数 $\mathfrak{sl}_{\mathrm{D}}$ 等同起来。此外，$\mathfrak{g}$ 可分裂（从而同构于 $\mathfrak{sl}(l + 1,k)$）当且仅当 D 同构于 $\mathbf{M}_{l + 1}(k)$。

反之，若 $\Delta$ 是维数为 $(l + 1)^2$ 的中心单代数，则李代数 $\mathfrak{sl}_{\Delta}$ 是 $A_l$ 型的绝对单李代数，且相应的同态 $\pi$ 平凡。两个这样的代数 $\mathfrak{sl}_{\Delta}$ 与 $\mathfrak{sl}_{\Delta'}$ 同构当且仅当 $\Delta$ 与 $\Delta'$ 同构或反同构。

**b)** 假设 $\pi$ 非平凡。由于 $\operatorname{Aut}(\bar{\mathbf{R}},\bar{\mathbf{B}})$ 有两个元素，$\pi$ 的核是 $\operatorname{Gal}(\bar{k}/k)$ 的指标为 2 的开子群，按 Galois 理论它对应于 k 的一个二次扩张 $k_{1}$。把 $k_{1}$ 的非平凡对合记作 $x\mapsto\bar{x}$。

证明存在唯一的双边理想 $\mathfrak{m}$（$\mathrm{U}(\mathfrak{g})$ 的），使得 $\mathrm{D} = \mathrm{U}(\mathfrak{g}) / \mathfrak{m}$ 是维数为 $2(l + 1)^2$ 的单代数，且其中心是 $k$ 的二次扩张（方法同上）。D 的中心可与 $k_{1}$ 等同起来。理想 $\mathfrak{m}$ 在 $\mathrm{U}(\mathfrak{g})$ 的主反自同构下稳定；于是过渡到商即定义出 D 的一个对合反自同构 $\sigma$，使得 $\sigma(x) = \bar{x}$ 对所有 $x \in k_{1}$ 成立。复合映射 $\mathfrak{g} \to \mathrm{U}(\mathfrak{g}) \to \mathrm{D}$ 把 $\mathfrak{g}$ 与李子代数 $\mathfrak{s}\mathfrak{u}_{\mathrm{D},\sigma}$——由元素 $x$（满足 $\sigma(x) = -x$ 且 $\mathrm{Tr}_{\mathrm{D}/k_1}(x) = 0$）组成——等同起来。反之，若 $\Delta$ 是中心单 $k_{1}$-代数（维数为 $(l + 1)^2$），且带有一个对合反自同构 $\sigma$（它在 $k_{1}$ 上的限制为 $x \mapsto \bar{x}$），则李代数 $\mathfrak{s}\mathfrak{u}_{\Delta,\sigma}$ 是 $\mathrm{A}_l$ 型的绝对单李代数，且相应的同态 $\pi$ 是与 $k_{1}$ 相伴的那一个。两个这样的代数 $\mathfrak{s}\mathfrak{u}_{\Delta,\sigma}$ 与 $\mathfrak{s}\mathfrak{u}_{\Delta',\sigma'}$ 同构当且仅当存在 $k$-同构 $f: \Delta \to \Delta'$ 使得 $\sigma' \circ f = f \circ \sigma$。

证明：当 $\mathrm{D} = \mathbf{M}_{l+1}(k_{1})$ 时，存在 $l + 1$ 阶的可逆埃尔米特矩阵 H，在相差一个 $k^{*}$ 中元素乘积的意义下唯一，使得

$$
\sigma (x) = H. ^ {t} \bar {x}. H ^ {- 1}
$$

对所有 $x \in \mathbf{M}_{l+1}(k_1)$ 成立；于是代数 g 可与代数 $\mathfrak{su}(l + 1, H)$（由满足 $x.H + H.^t\bar{x} = 0$ 且 $\operatorname{Tr}(x) = 0$ 的矩阵 x 组成）等同起来。

## 解答

---
