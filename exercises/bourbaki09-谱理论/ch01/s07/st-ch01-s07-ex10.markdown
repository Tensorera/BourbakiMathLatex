## 题面

在下面的习题中，所有 Banach 空间都取在 C 上。

设 E 为复 Hilbert 空间。设 $x_1$ 与 $x_2$ 为 E 的自同态。证明 $x_1 \otimes x_2$ 作为 E $\widehat{\otimes}_2$ E 的自同态，其谱等于 $\mathrm{Sp}(x_1) \mathrm{Sp}(x_2)$。（把 $\overline{\mathrm{E}} \widehat{\otimes}_2$ E 与从 E 到 E 的 Hilbert--Schmidt 算子所成的空间等同起来，参见 EVT 5，第 52 页，定理 1，b)，并应用前一个习题。）

## 解答

取 $E$ 上由正交基给出的共轭线性等距对合 $J$。用线性酉映射 $x\mapsto\overline{Jx}$ 把第一个 $E$ 识别为共轭空间 $\overline E$，再用
$$
\overline E\widehat\otimes_2 E\ \longrightarrow\ \mathcal L_2(E),
\qquad
\bar x\otimes y\longmapsto(z\mapsto\langle x,z\rangle y)
$$
的标准酉同构（内积第一变量共轭线性）。在这个识别下，$x_1\otimes x_2$ 变为 $T\mapsto x_2 T B$，其中 $B=(Jx_1J)^*$，这在单张量上直接验证。共轭线性等距 $J$ 和取伴随各使谱复共轭，故 $\operatorname{Sp}(B)=\operatorname{Sp}(x_1)$。由习题 9(d)，所得谱为 $\operatorname{Sp}(x_2)\operatorname{Sp}(x_1)$，即所求。

---
