## 题面

设 $\mathbf{A}$ 是一个整环，其中每个非空理想集合都有极大元，并且每个极大理想都是主理想；证明 $\mathbf{A}$ 是主理想整环。（注意，如果 $\mathfrak{a} \neq \mathbf{A}$ 是 $\mathbf{A}$ 的理想，则存在一个极大理想 $(p) \supset \mathfrak{a}$ 使得 $\frac{1}{p} \mathfrak{a}$ ——它是 $\mathbf{A}$ 的理想——严格包含 $\mathfrak{a}$ .)

b) 设 K 为一个域，设 $\mathrm{K}_{1}=\mathrm{K}((\mathrm{X}))$ 为 K 上单未定元 X 的形式幂级数域（IV，第 38 页），并设 $B=K_{1}[Y]$ 为系数在 $K_{1}$ 中的、关于 Y 的形式幂级数环。设 A 为 B 的由那些幂级数 $\sum_{n=0}^{\infty}a_{n}(\mathrm{X})\mathrm{Y}^{n}$ 组成的子环，其中幂级数 $a_{0}(\mathrm{X})$ 仅包含指数 $\geqslant 0$ 的 X 的幂。证明主理想 (X) 是 A 的唯一极大理想，但由元素 $YX^{-n}$ ( $n \geqslant 0$ 为任意整数）生成的 A 的理想不是主理想。

## 解答

**(a)** 若有非主理想，取一个按包含关系极大的非主理想 $\mathfrak a$，并取极大理想 $(p)$ 包含它。由于零理想是主理想，$\mathfrak a\ne0$，故 $p\ne0$。定义 $\mathfrak b=\{x\in A:px\in\mathfrak a\}$，则 $\mathfrak a=p\mathfrak b\subset\mathfrak b$。若相等，取 $0\ne a_0\in\mathfrak a$，可反复写 $a_j=pa_{j+1}$ 且 $a_{j+1}\in\mathfrak a$。因 $p$ 不是单位且 $A$ 是整环，得到严格递增的主理想链 $(a_0)\subsetneq(a_1)\subsetneq\cdots$，违背极大元条件。故 $\mathfrak b$ 严格包含 $\mathfrak a$，由选择知 $\mathfrak b$ 为主理想，但这样 $\mathfrak a=p\mathfrak b$ 也是主理想，矛盾。

**(b)** 题中的 $B$ 按文字为 $K((X))[[Y]]$。于是 $A=K[[X]]+YB$。若 $u$ 的 $Y$ 常数项在 $K[[X]]$ 内可逆，则 $u$ 在 $B$ 中的逆的常数项是它的逆，故 $u^{-1}\in A$。若常数项在 $XK[[X]]$ 中，则 $u\in XA$，因为除以 $X$ 后 $Y$ 常数项仍属于 $K[[X]]$。而 $A/XA\simeq K$，所以 $XA$ 正好是非单位的集合且为唯一极大理想。

题给理想是递增并集 $\bigcup_{n\ge0}YX^{-n}A$，因为 $YX^{-n}=X(YX^{-n-1})$。这些包含全部严格，否则约去 $YX^{-n}$ 后将有 $X^{-1}\in A$。若并集为主理想，其生成元须属于某一项，整条并集即包含于该项，矛盾。

---
