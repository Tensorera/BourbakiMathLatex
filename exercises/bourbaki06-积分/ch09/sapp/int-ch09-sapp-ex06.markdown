## 题面

设 E 是一个实向量空间，Q、H 与 $H_{0}$ 是 E 上的正二次型。假设 $H \leqslant a \cdot H_{0}$，其中 a 是一个正实数。证明 $\operatorname{Tr}(Q/H_{0}) \leqslant a \cdot \operatorname{Tr}(Q/H)$。（利用 No. 1 的 Remark 1 化为 E 有限维的情形，然后利用 E 的一个对 H 与 $H_{0}$ 都正交的基的存在性，由 Prop. 1 得出结论。）

## 解答

如果右侧为 $+\infty$ 则不等式直接成立。以下设 $\operatorname{Tr}(Q/H)<\infty$，故 $\ker H\subset\ker Q$。从 $H\le aH_0$ 得 $\ker H_0\subset\ker H$。对每个有限维子空间 $D$，先模去 $H_0|_D$ 的核，三种型都从商空间拉回且迹不变。现在 $H_0$ 正定，可取 $H_0$ 标准正交基 $(e_i)$，使 $H$ 对角化，写 $\eta_i=H(e_i)\in[0,a]$。当 $\eta_i=0$ 时 $Q(e_i)=0$；对正的 $\eta_i$，$e_i/\sqrt{\eta_i}$ 构成模去 $H$ 核后的 $H$ 标准正交基。于是
\[
\operatorname{Tr}(Q|_D/H_0|_D)
=\sum_iQ(e_i)\le a\sum_{\eta_i>0}\frac{Q(e_i)}{\eta_i}
=a\operatorname{Tr}(Q|_D/H|_D).
\]
对 $D$ 取上确界即得结论。

---
