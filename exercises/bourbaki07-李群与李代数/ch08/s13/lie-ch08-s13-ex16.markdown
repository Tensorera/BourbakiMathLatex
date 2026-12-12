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

记 $n=l+1$。在代数闭包上，维数 $n$ 的两个单模恰是标准模及其对偶（习题 2）。它们的零化子在主反自同构下互换。

**a)** $\pi$ 平凡时，这两个标记分别下降，且由 §7 习题 8 得两个中心在 $k$ 的单商，维数 $n^2$，反自同构给两者相反。到任一个商中的映射，扩域后都是标准或对偶的标准表示，故把 $\mathfrak g$ 同构到约化迹零代数，等式可由扩域检验。$D$ 分裂使迹零代数分裂；反之若 $\mathfrak g$ 分裂，标准权模在 $k$ 上有绝对单的实现，故该商是矩阵代数。对任意中心单代数 $\Delta$，其分裂同构间的过渡自同构都是内的（Skolem–Noether），故其迹零代数有平凡的图作用。Lie 同构在包络代数上置换这两个规范商，必要条件是 $\Delta$ 与 $\Delta'$ 同构或反同构；反同构取负在迹零部分是 Lie 同构，给充分性。

**b)** 非平凡图作用交换两权，故一个二元轨道给唯一指定维数和中心的单商，其中心由稳定子得到 $k_1$。主反自同构固定这一零化子，下降成反对合 $\sigma$；它在扩域后的两个中心因子上交换，故在 $k_1$ 上是题中共轭。$\mathfrak g$ 的像满足 $\sigma(x)=-x$ 和约化迹零。扩到代数闭包后，$D$ 是两个矩阵代数，$\sigma$ 反同构地交换两者，所以这两个条件把元素完全由其中一份的迹零矩阵确定。故像恰好等于该代数。反过来，对 $(\Delta,\sigma)$ 作同样的扩域计算给绝对型 $A_l$；交换中心两个嵌入的 Galois 元，把两份标准表示交换为对偶，故其图作用正是对应二次角色。Lie 同构由唯一包络商诱导，自动与主反对合交换，给题述必要性；充分性由限制得到。

分裂 $D$ 时，把 $\sigma$ 与 $X\mapsto\bar X^t$ 复合，得中心线性的矩阵代数自同构，由 Skolem–Noether 为 $H$ 共轭。平方为恒等意味着 $H=c\,\bar H^t$，其中 $c\bar c=1$。用 Hilbert 90 缩放 $H$ 可使 $\bar H^t=H$，此后可保持 Hermitian 的比例恰为 $k^\times$。条件 $\sigma(X)=-X$ 等价于 $XH+H\bar X^t=0$，再加普通迹零即所求。

---
