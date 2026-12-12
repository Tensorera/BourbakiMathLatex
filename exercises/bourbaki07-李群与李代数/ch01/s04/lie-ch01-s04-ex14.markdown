## 题面

**第 14 题** ¶

第 4 节的约定除非另有说明均有效。

令 g 为李代数，b 为 g 的次不变子代数，且 b 在 g 中的中心化子$\mathfrak{z}(b)$为零。

**(a)** 中心化子$\mathfrak{z}(\mathcal{C}^{\infty}\mathfrak{b})$（即$\mathcal{C}^{\infty}\mathfrak{b}$在$\mathfrak{g}$中的中心化子）包含于$\mathcal{C}^{\infty}\mathfrak{b}$。（若$\mathfrak{z}(\mathcal{C}^{\infty}\mathfrak{b})\not\subset\mathcal{C}^{\infty}\mathfrak{b},\mathfrak{z}(\mathcal{C}^{\infty}\mathfrak{b})\not\subset\mathfrak{b}$，由习题 13 得；$\mathcal{C}^{\infty}\mathfrak{b}$是$\mathfrak{g}$的理想（§ 1，习题 14）；令$\mathfrak{c}=\mathfrak{b}+\mathfrak{z}(\mathcal{C}^{\infty}\mathfrak{b})$；$\mathfrak{c}$是子代数，$\mathfrak{b}$在$\mathfrak{c}$中是次不变的；$\mathfrak{b}$是$\mathfrak{b}_{1}\subset\mathfrak{c}$的理想，其中$\mathfrak{b}\neq\mathfrak{b}_{1}$；令$y\in\mathfrak{b}_{1},y\notin\mathfrak{b};y=x+x'$，其中$x\in\mathfrak{z}(\mathcal{C}^{\infty}\mathfrak{b}),x'\in\mathfrak{b}$；则$x\in\mathfrak{z}(\mathcal{C}^{\infty}\mathfrak{b})\cap\mathfrak{b}_{1},x\notin\mathfrak{b};\mathfrak{b}_{1}=\mathrm{Kx}+\mathfrak{b}$是子代数；$\mathcal{C}^{\infty}\mathfrak{c}=\mathcal{C}^{\infty}\mathfrak{b}$，因为$\mathfrak{c}\cap\mathfrak{z}(\mathcal{C}^{\infty}\mathfrak{b})\subset\mathcal{C}^{\infty}\mathfrak{b}$，从而$\mathcal{C}^{k}\mathfrak{c}\subset\mathcal{C}^{k}\mathfrak{b}$对所有$k$均成立；$\mathfrak{z}(\mathcal{C}^{\infty}\mathfrak{b})\cap\mathfrak{b}\not\subset\mathcal{C}^{\infty}\mathfrak{b}$，因此$\mathfrak{b}$的中心由习题 13 知非零；特别地，$\mathfrak{z}(\mathfrak{b})\neq\{0\}$，矛盾。）

**(b)** 由 (a) 推出，若$\mathfrak{D}$表示$\mathcal{C}^{\infty}\mathfrak{b}$的导子李代数，$\mathfrak{a}$表示$\mathcal{C}^{\infty}\mathfrak{b}$的中心，则$\dim \mathfrak{g} \leqslant \dim \mathfrak{D} + \dim \mathfrak{a}$（令$\mathfrak{g}$通过伴随表示作用于$\mathcal{C}^{\infty}\mathfrak{b}$。）

## 解答

记 $L=\mathcal C^\infty\mathfrak b,\ Z=Z_{\mathfrak g}(L)$。由 §1 第 14 题，$L$ 是 $\mathfrak g$ 的理想，故 $Z$ 也是理想。

**(a)** 首先 $Z\cap\mathfrak b\subseteq L$，否则第 13 题用于 $\mathfrak b$ 可知 $Z(\mathfrak b)\ne0$，违反 $Z_{\mathfrak g}(\mathfrak b)=0$。若 $Z\not\subseteq L$，从而 $Z\not\subseteq\mathfrak b$。令 $\mathfrak c=\mathfrak b+Z$，将次不变链逐项同 $\mathfrak c$ 相交，在其末端找到真包含 $\mathfrak b$ 且以之为理想的项。取该项中不在 $\mathfrak b$ 的元素，再从它减去 $\mathfrak b$ 分量，可得 $x\in Z\setminus\mathfrak b$ 正规化 $\mathfrak b$。令 $\mathfrak b'=\mathfrak b+Kx$。由于 $[x,\mathfrak b]\subseteq Z\cap\mathfrak b\subseteq L$，从 $k=2$ 起逐项有 $\mathcal C^k\mathfrak b'=\mathcal C^k\mathfrak b$：额外的括号都落在 $L$，它包含于每一项。因此 $\mathcal C^\infty\mathfrak b'=L$。但 $x$ 中心化 $L$，且 $x\notin L$，第 13 题给出 $\mathfrak b'$ 中的非零中心元素，后者必中心化 $\mathfrak b$，矛盾。

**(b)** 伴随表示给 $\mathfrak g\to\operatorname{Der}L$，核为 $Z$。由（a），$Z\subseteq L$，所以 $Z=Z(L)=\mathfrak a$。取维数即得结论。

---
