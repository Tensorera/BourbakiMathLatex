## 题面

**第 3 题**

设 u 是 G 的一个不可约表示，$\lambda$ 是它的最高权。对 $x \in g$，用 $\bar{x}$ 表示 $\overline{C}$ 中在 $\mathrm{Ad}(G)$ 下与 x 共轭的唯一元素。证明等式 $\|u(x)\|_{\infty} = |\delta(\lambda)(\bar{x})|$。

## 解答

一般应取两个极端权值的绝对值之最大值。选不变 Hermitian 内积，$u(x)$ 斜 Hermitian，故其范数是特征值绝对值的最大值。共轭到 $\bar x$ 后，权在闭占优室的实评价（以 $\delta/i$ 记）最大为 $\delta(\lambda)(\bar x)/i$，因为每个权由 $\lambda$ 减非负单根和得到。最小为 $\delta(w_0\lambda)(\bar x)/i$，可对对偶模应用同一性质。因此
$$
\|u(x)\|_\infty=\max\{|\delta(\lambda)(\bar x)|,\ |\delta(w_0\lambda)(\bar x)|\}.
$$
取 $SU(3)$ 标准模与占优室的 $x=i\operatorname{diag}(1,1,-2)$，则最高权值绝对值为一，范数为二，反驳只取第一项的式子。自对偶模的两个极值互反，此时原式成立。

---
