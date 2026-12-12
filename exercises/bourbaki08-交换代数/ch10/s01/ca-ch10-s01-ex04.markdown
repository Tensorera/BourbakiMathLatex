## 题面

**第 4 题**

设 A 为环，J 为 A 的一个有限生成理想，M 为 A-模，P 为平坦 A-模。证明有 $\operatorname{prof}_{\mathrm{A}}(\mathrm{J};\mathrm{P}\otimes_{\mathrm{A}}\mathrm{M})\geqslant\operatorname{prof}_{\mathrm{A}}(\mathrm{J};\mathrm{M})$ ，且当 P 忠实平坦时等号成立。

## 解答

取 $J$ 的有限生成组 $\mathbf x$。Koszul 上同调的第一个非零次数等于深度。因为 $P$ 平坦，
$$
H^i(\mathbf x,P\otimes_A M)\simeq P\otimes_A H^i(\mathbf x,M).
$$
消失的次数仍消失，所以深度不降；当 $P$ 忠实时，任何非零的次数仍非零，故相等。两边全消失时同样适用。

---
