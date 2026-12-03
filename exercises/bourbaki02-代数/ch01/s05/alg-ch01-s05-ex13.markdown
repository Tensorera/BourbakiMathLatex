## 题面

¶ 设 G 是集合 X 的一个传递置换群，H 是某元素 $x \in X$ 的稳定化子。证明以下性质的等价性：

(a) 每个子群 $\mathbf{H}'$ （$\mathbf{G}$ 中包含 $\mathbf{H}$ 者）都等于 $\mathbf{H}$ 或 $\mathbf{G}$。

(b) X 的每个子集 Y，若对所有 $g \in G$，gY 要么包含于 Y，要么与 Y 不相交，则 Y 要么等于 X，要么由单个元素组成。

（如果 $\mathbf{H}'$ 满足 (a) 且 $\mathbf{Y} = \mathbf{H}'x$，则 $g\mathbf{Y} = \mathbf{Y}$ 对所有 $g \in \mathbf{H}'$ 成立，且 $g\mathbf{Y} \cap \mathbf{Y} = \varnothing$ 对所有 $g \notin \mathbf{H}'$ 成立。反之，若 $\mathbf{Y}$ 具有性质 (b)，则集合 $\mathbf{H}'$（由 $g \in \mathbf{G}$ 中满足 $g\mathbf{Y} = \mathbf{Y}$ 的那些 g 组成）是 $\mathbf{G}$ 的包含 $\mathbf{H}$ 的一个子群。）

满足条件(a)和(b)且并非仅由恒等元组成的传递置换群 G 称为本原群。

## 解答

这里 (b) 应限于非空子集。按字面若 $X$ 非空，$Y=\varnothing$ 也满足关于平移的条件，却既不等于 $X$ 也不是单点集。对非空 $Y$，如果 $gY\cap Y\ne\varnothing$，则由假设 $gY\subseteq Y$。同理 $g^{-1}Y\cap Y\ne\varnothing$，故 $g^{-1}Y\subseteq Y$，于是 $gY=Y$。

证明 (a) 蕴含 (b)。由传递性，可把 $Y$ 平移为一个包含 $x$ 的集合，平移不改变条件。令 $K=\{g:gY=Y\}$，这是一个子群。每个 $h\in H$ 固定 $x\in Y$，故 $hY$ 与 $Y$ 相交，因此 $H\subseteq K$。任意 $y\in Y$ 都可写为 $gx$，这时 $y$ 同时属于 $gY$ 与 $Y$，故 $g\in K$。于是 $Y=Kx$。由 (a)，$K$ 是 $H$ 或 $G$，所以 $Y$ 是 $\{x\}$ 或 $X$。

反过来，对 $H\subseteq K\subseteq G$，令 $Y=Kx$。若 $gY\cap Y\ne\varnothing$，则有 $k_1,k_2\in K$ 满足 $gk_1x=k_2x$，即 $k_2^{-1}gk_1\in H\subseteq K$，所以 $g\in K$ 且 $gY=Y$。因此可应用 (b)。若 $Kx=\{x\}$，则 $K=H$。若 $Kx=X$，则对任意 $g\in G$ 有 $gx=kx$ 对某个 $k\in K$ 成立，于是 $k^{-1}g\in H\subseteq K$，即 $g\in K$。故 $K=G$。

---
