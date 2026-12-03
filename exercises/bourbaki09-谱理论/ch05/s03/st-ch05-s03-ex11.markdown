## 题面

设 G 为局部紧群。

设 $\varrho$ 与 $\pi$ 为 G 的酉表示。我们称 $\varrho$ 弱包含于 $\pi$ ，并记作 $\varrho \leqslant \pi$ ，如果 $\varrho$ 的对角矩阵系数所成的集合包含于 $\pi$ 的对角矩阵系数的有限和所成的集合在赋予紧收敛拓扑的空间 $\mathcal{C}(\mathrm{G})$ 中的闭包内。

**a)** 关系“$\varrho$ 与 $\pi$ 是 G 的酉表示且 $\varrho \leqslant \pi$”是一个预序关系。若 $\varrho'$ （相应地 $\pi'$ ）同构于 $\varrho$ （相应地 $\pi$ ），则 $\varrho \leqslant \pi$ 当且仅当 $\varrho' \leqslant \pi'$ 。

**b)** 若 $\varrho$ 同构于 $\pi$ 的一个子表示，则 $\varrho \leqslant \pi$ 。若 I 与 J 是非空有限集，且若 $\varrho \leqslant \pi$ ，则 $\bigoplus_{i \in I} \varrho \leqslant \bigoplus_{j \in J} \pi$ 。

**c)** 设 X 为 $\varrho$ 的空间 E 中生成 $\pi$ 的一个子集。我们有 $\varrho \leqslant \pi$ ，当且仅当每个矩阵系数 $g \mapsto \langle x | \varrho(g)x \rangle$ （带 $x \in X$ ）都属于 $\pi$ 的对角矩阵系数的有限和所成的集合在赋予紧收敛拓扑的空间 $\mathcal{C}(\mathrm{G})$ 中的闭包。（证明 E 中满足这一性质的元素所成的集合 Y 是 E 的一个闭向量子空间。）

**d)** 设 H 为 G 的闭子群。设 $\pi$ 与 $\varrho$ 为 G 的酉表示，使得 $\varrho \leqslant \pi$ ；则我们有 $\operatorname{Res}_{\mathrm{H}}^{\mathrm{G}}(\varrho) \leqslant \operatorname{Res}_{\mathrm{H}}^{\mathrm{G}}(\pi)$ 。

**e)** 设 H 为 G 的闭子群，$\nu$ 为 H 上的哈尔测度。设 $\pi$ 与 $\varrho$ 为 H 的酉表示，使得 $\varrho \leqslant \pi$ ；则我们有 $\operatorname{Ind}_{\mathrm{H}}^{\mathrm{G}}(\varrho) \leqslant \operatorname{Ind}_{\mathrm{H}}^{\mathrm{G}}(\pi)$ 。（令 $\varrho' = \operatorname{Ind}_{\mathrm{H}}^{\mathrm{G}}(\varrho)$ ，$\pi' = \operatorname{Ind}_{\mathrm{H}}^{\mathrm{G}}(\pi)$ ；利用 (c)，化归为逼近形如 $g \mapsto \langle f | \varrho'(g)f \rangle$ 的矩阵系数，其中 f 形如

$$
f (x) = \int_ {\mathrm{H}} f (x h) \varrho (h) y d \nu (y)
$$

（其中 $\varphi\in\mathcal{K}(\mathrm{G})$ ，$y$ 属于 $\varrho$ 的空间。）

## 解答

记 $C_\pi$ 为 $\pi$ 的对角系数有限和在紧收敛拓扑下的闭锥。若 $\pi_*$ 与 $\varrho_*$ 是相应的全群 $C^*$-代数表示，则有判据
$$
\varrho\le\pi\quad\Longleftrightarrow\quad
\ker\pi_*\subset\ker\varrho_* .
$$
说明如下。对归一化对角系数，有限和可按其在单位元处的值归一化成单位向量系数的凸组合。如果这样的组合紧收敛，则它们也在 $L^1(G)$ 的对偶配对中收敛（用统一有界性及紧支撑稠密），进而在全群 $C^*$-代数上弱星收敛。因此极限的正泛函消去 $\ker\pi_*$。若每个 $\varrho$ 的向量泛函都消去这个核，极化即知 $\varrho_*$ 本身消去它。

反向，若向量状态消去该核，它下降到 $B=C^*(G)/\ker\pi_*$ 的状态。在 $B$ 的忠实表示 $\pi_*$ 里，单位向量状态的凸包弱星稠密于所有状态：否则 Hahn–Banach 分离在某个自伴元素 $b$ 上给严格分离，而忠实表示下 $\sup_{\|x\|=1}\langle x,\pi_*(b)x\rangle$ 已等于 $b$ 的谱上界，也就是全体状态的上确界（非幺时可在单位化中看）。由此得到归一化正定函数在 $\sigma(L^\infty,L^1)$ 中的逼近。正文 Raikov 定理说在归一化正定函数集上，该弱拓扑与紧收敛拓扑一致，因此所求系数属于 $C_\pi$。零向量不需归一化。

**(a)、(b)** 核判据给反身性、传递性及同构不变。子表示直接给系数包含；非空有限重复制成的直和具有同一个核，因此保持不等式。

**(c)** 对单个 $x$，同一判据的泛函论证给 $g\mapsto\langle x,\varrho(g)x\rangle\in C_\pi$ 当且仅当 $\varrho_*(a)x=0$ 对每个 $a\in\ker\pi_*$。事实上若泛函消去核，就对 $a^*a$ 求值得 $\|\varrho_*(a)x\|^2=0$；反向立即。故题引的 $Y$ 是线性闭子空间，且不变：右乘群元素的乘子使 $\ker\pi_*$ 保持，而 $\varrho_*(a)\varrho(g)=\varrho_*(a[g])$。若 $X$ 生成 $\varrho$，$X\subset Y$ 迫使 $Y$ 为全空间。题面此处的「生成 $\pi$」应指生成 $\varrho$。

**(d)** $H$ 的紧子集也是 $G$ 的紧子集，故限制保持紧收敛逼近；限制对角系数正是限制表示的对角系数。

**(e)** 按诱导表示的通常模型，令 $\kappa$ 对应商测度，且对 $\phi\in\mathcal K(G)$、$y$ 为原空间向量，令
$$
F_{\phi,y}(x)=\int_H\phi(xh)\varrho(h)y\,d\nu(h).
$$
这是所给提示的修正式。它满足 $F_{\phi,y}(xh_0)=\varrho(h_0)^{-1}F_{\phi,y}(x)$，且此类向量的线性张成在诱导空间中稠密（可由诱导表示用紧支撑连续截面积分建立的模型）。将此向量的诱导对角系数展开为在 $G/H$ 及 $H\times H$ 上的积分，被积函数为
$$
\Big(\frac{\kappa(g^{-1}x)}{\kappa(x)}\Big)^{1/2}
\overline{\phi(xh)}\phi(g^{-1}xk)
\langle y,\varrho(h^{-1}k)y\rangle .
$$
若 $g$ 遍历紧集 $C$，取 $K=\operatorname{supp}\phi$。只在 $xH$ 属于 $K$ 的像时有贡献，可在估计中取代表 $x\in K$。于是 $h\in K^{-1}K\cap H$、$k\in K^{-1}CK\cap H$，从而 $h^{-1}k$ 落在固定紧集 $D\subset H$。其余各因子及积分范围的测度均有统一有限界。由 $\varrho\le\pi$，可在 $D$ 上以 $\pi$ 的有限和对角系数一致逼近最后一个因子。代入积分，恰给用 $\pi$ 替换后相应诱导向量的有限和对角系数，且误差在 $C$ 上一致小（至多为上述统一常数乘 $D$ 上的误差）。故这些生成向量满足 (c)，得诱导后的弱包含。

---
