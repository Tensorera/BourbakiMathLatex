## 题面

**第 17 题**

沿用习题 16 的记号，并假设 W 有限。令 H 为 A 的墙的集合。对任意 $H \in H$，将 A 中由 H 确定且包含 C 的半部 $H^{+}$ 与之关联。证明可以对 H 的元素编号，使映射 $j \mapsto \bigcap_{i \leqslant j} H_{i}^{+}$ 在区间 [1, $\operatorname{Card}(\mathfrak{H})$ ] 上严格递减。（考虑族 $\mathfrak{F}$，它由集合 $\mathrm{H}^{+}$ 的交按包含关系排序而成，并考虑 $(\mathrm{F}_{0},\ldots,\mathrm{F}_{q})$ 这一 $\mathfrak{F}$ 中长度最大的严格递减序列。对任意 $\mathrm{H}\in\mathfrak{H}$，存在 $i$，使得 $\mathrm{H}^{+}\supset\mathrm{F}_{j}$（当 $j\geqslant i$ 时）且 $\mathrm{H}^{+}\not\supset\mathrm{F}_{i-1}$：证明 $\mathrm{F}_{i}=\mathrm{H}^{+}\cap\mathrm{F}_{i-1}$。）

## 解答

取最长元 $w_0$，它的存在因 $W$ 有限，且由习题 22(a)、(b) 从 $w_0C$ 到 $C$ 的最短廊恰跨每堵墙一次（该两项的证明只用习题 16 和 18）。按这条廊过墙的先后给墙编号。在跨 $H_j$ 之前的室已进入所有 $H_i^+$（$i<j$），尚处于 $H_j$ 对侧。该室不可能全落在墙内，因此至少一个顶点在以前的交中，加入 $H_j^+$ 后被剔除。每一步均严格缩小。

---
