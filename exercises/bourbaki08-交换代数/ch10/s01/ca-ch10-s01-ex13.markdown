## 题面

**第 13 题** ¶

设 A 为环，J 为 A 的理想，M 为 A-模。对每个整数 $n \geqslant 0$ ，用 $\operatorname{prof}_{n}(\mathbf{J}; \mathbf{M})$ 表示诸序列长度的上确界（在 $\overline{\mathbf{N}}$ 中），这些序列由 $\mathrm{M}[\mathrm{X}_{1}, \ldots, \mathrm{X}_{n}]$ -正则的、属于 $\mathrm{JA}[\mathrm{X}_{1}, \ldots, \mathrm{X}_{n}]$ 的元素组成。

**a)** 证明序列 $\left(\operatorname{prof}_{n}(\mathrm{J};\mathrm{M})\right)_{n\geqslant0}$ 是递增的；用 $\operatorname{prof}_{\infty}(\mathrm{J};\mathrm{M})$ 表示它的极限（在 $\overline{\mathbf{N}}$ 中）。证明我们有 $\operatorname{prof}_{\infty}(\mathrm{J};\mathrm{M})\leqslant\operatorname{prof}_{\mathrm{A}}(\mathrm{J};\mathrm{M})$ 。

**b)** 当理想 J 是有限生成的时，证明等式 $\operatorname{prof}_{\infty}(\mathrm{J};\mathrm{M})=\operatorname{prof}_{\mathrm{A}}(\mathrm{J};\mathrm{M})$ （按第 4 节定理 2 的证明方式推理，并利用习题 12。）

**c)** 在一般情形，证明 $\operatorname{prof}_{\infty}(J;M)$ 是诸数 $\operatorname{prof}_{\mathrm{A}}(J';M)$ 的上确界，其中 $J'$ 取遍含于 J 的有限生成理想组成的集合。

**d)** 设 $J'$ 为 A 的一个理想，使得 $V(J') = V(J)$ 。证明我们有 $\text{prof}_{\infty}(J'; M) = \text{prof}_{\infty}(J; M)$ 。

**e)** 设 A 为一个高为 1 的赋值环，且不是 Noether 的，并设 m 为其极大理想。证明我们有 $\operatorname{prof}_{\infty}(\mathfrak{m};\mathrm{A})=1$ 和 $\operatorname{prof}_{\mathrm{A}}(\mathfrak{m};\mathrm{A})\geqslant2$ （参见习题 2）。

## 解答

**a)** 加变量是忠实平坦，原正则序列仍正则。任意有限长度序列若属于扩张理想，正则序列深度公式给扩张深度至少该长度。对可能非有限生成的 $J$，扩张深度至少关系还可直接在原域验证：对任意 $A/J$-模 $N$，取自由分解，单位分量使 $\operatorname{Ext}_A^i(N,M)$ 是 $\operatorname{Ext}_A^i(N,M[X_1,\ldots,X_n])$ 的直因子。后者由扩域伴随等于在多项式环上对 $N[X_1,\ldots,X_n]$ 的 Ext。序列使这些低次群消失，故原深度大于等于长度。对长度取上确界。

**b)** 有限生成时扩张保持深度（由有限 Koszul 复形）。只要目标长度尚小于深度，就对当前商模再加一个变量，按习题 12(b) 在扩张理想中取下一个正则元。正则序列的深度公式保证可取到任意不超过深度的有限长度。结合 a) 即得相等。

**c)** 每一序列的有限多个多项式只用到有限多个来自 $J$ 的系数，故它已经属于某个有限生成 $J'$ 的扩张。反过来每个这样的 $J'$ 都包含于 $J$，再由 b) 得公式。

**d)** 若有限生成 $I\subset J$，其各生成元的某个正幂属于 $J'$，令这些幂生成 $I' \subset J'$，则有 $I^N\subset I'\subset I$ 对某个 $N$ 成立。习题 12(c) 和深度的单调性给两边深度相等。对有限子理想取上确界得一边不等式，交换 $J,J'$ 得等式。

**e)** $\mathfrak m$ 内每个非零有限生成理想均是非零主理想，深度为一；故 c) 给 $\operatorname{prof}_\infty=1$。实际 Ext 深度由习题 2 至少为二。

---
