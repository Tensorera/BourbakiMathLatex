## 题面

**第 13 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 $(\mathfrak{g},\mathfrak{h},\mathrm{B},(X_{\alpha})_{\alpha\in\mathrm{B}})$ 为带标架半单李代数，R 为 $(\mathfrak{g},\mathfrak{h})$ 的根系，$\Delta$ 为相应的邓金图，且 $\varPhi$ 为下式的一个子群

$$
\operatorname{Aut} (\mathrm{R}, \mathrm{B}) = \operatorname{Aut} (\Delta).
$$

若 $s \in \varPhi$，则按以下条件将 $s$ 延拓为 $\mathfrak{g}$ 的一个自同构

$$
s (X _ {\alpha}) = X _ {s \alpha}, \quad \text { and } \quad s (H _ {\alpha}) = H _ {s \alpha} \quad \text { for   all } \alpha \in \mathrm{B}, \text { cf.   Prop. } 1.
$$

于是将 $\varPhi$ 与 $\operatorname{Aut}(\mathfrak{g},\mathfrak{h})$ 的一个子群相识别；以 $\tilde{\mathfrak{g}}$（分别地，$\tilde{\mathfrak{h}}$）表示 g（分别地，h）中在 $\varPhi$ 下不变的元素所成的子代数。

**a)** 令 $\alpha \in \mathbf{B}$，令 $\mathbf{X} = \varPhi.\alpha$。利用第VI章中的图版，证明只有以下两种情形可能：

**(i)** $X$ 中异于 $\alpha$ 的每个元素都与 $\alpha$ 正交；

**(ii)** 存在唯一元素 $\alpha'$，它属于 $X - \{\alpha\}$，且不与 $\alpha$ 正交，并且 $n(\alpha, \alpha') = n(\alpha', \alpha) = -1$。

**b)** 令 i 为限制映射 $h^{*} \to \tilde{h}^{*}$，令 $\tilde{\mathbf{B}} = i(\mathbf{B})$；映射 $\mathbf{B} \to \tilde{\mathbf{B}}$ 将 $\tilde{B}$ 与 $B/\varPhi$ 相识别。证明 $\tilde{g}$ 是半单李代数，$\tilde{h}$ 是其中的分裂嘉当子代数，且 $\tilde{B}$ 是 $\mathrm{R}(\tilde{\mathfrak{g}}, \tilde{\mathfrak{h}})$ 的一个基。（注意 $\tilde{B}$ 包含于 $\mathrm{R}(\tilde{\mathfrak{g}}, \tilde{\mathfrak{h}})$ 中，且 $\mathrm{R}(\tilde{\mathfrak{g}}, \tilde{\mathfrak{h}})$ 的每个元素都是 $\tilde{B}$ 中元素的具有相同符号的整数系数线性组合。）若 $\tilde{\alpha} \in \tilde{B}$，相应的逆根 $H_{\tilde{\alpha}} \in \tilde{h}$ 由下式给出

$$
\begin{array}{l} H _ {\tilde {\alpha}} = \sum_ {i (\alpha) = \tilde {\alpha}} H _ {\alpha} \quad \text {in case (i) of a)} \\ H _ {\tilde {\alpha}} = 2 \sum_ {i (\alpha) = \tilde {\alpha}} H _ {\alpha} \quad \text {in case (ii) of a)}, \end{array}
$$

其中求和遍历 $\alpha \in \mathrm{B}$ 中满足 $i(\alpha) = \tilde{\alpha}$ 的元素。若 $\beta \in \mathrm{B}$ 的像为 $\tilde{\beta} \in \tilde{\mathrm{B}}$，则

$$
n (\tilde {\beta}, \tilde {\alpha}) = \sum_ {i (\alpha) = \tilde {\alpha}} n (\beta , \alpha) \quad \text { in   case   (i) }
$$

$$
n (\tilde {\beta}, \tilde {\alpha}) = 2 \sum_ {i (\alpha) = \tilde {\alpha}} n (\beta , \alpha) \quad \text { in   case   (ii) }.
$$

推出 $\mathrm{R}(\tilde{\mathfrak{g}},\tilde{\mathfrak{h}})$ 的邓金图如何由二元组 $(\varDelta,\varPhi)$ 确定。

**c)** 证明若 $\mathfrak{g}$ 是单的，则 $\tilde{\mathfrak{g}}$ 也是单的。

若 $\mathfrak{g}$ 属于 $A_l$ 型，$l \geq 2$，且 $\varPhi$ 的阶为2，则 $\tilde{\mathfrak{g}}$ 属于 $B_{l/2}$ 型（当 $l$ 为偶数时），属于 $C_{(l+1)/2}$ 型（当 $l$ 为奇数时）。

若 $\mathfrak{g}$ 属于 $D_l$ 型，$l \geq 4$，且 $\varPhi$ 的阶为2，则 $\tilde{\mathfrak{g}}$ 属于 $B_{l-1}$ 型。

若 $\mathfrak{g}$ 属于 $\mathrm{D}_4$ 型，且 $\varPhi$ 的阶为3或6，则 $\tilde{\mathfrak{g}}$ 属于 $\mathrm{G}_2$ 型。

若 g 属于 $E_{6}$ 型，且 $\Phi$ 的阶为2，则 $\tilde{g}$ 属于 $F_{4}$ 型。

## 解答

---
