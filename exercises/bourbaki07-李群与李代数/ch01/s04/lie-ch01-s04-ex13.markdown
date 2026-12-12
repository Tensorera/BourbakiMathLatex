## 题面

**第 13 题** ¶

第 4 节的约定除非另有说明均有效。

令 g 为李代数，$\mathfrak{z}$为 g 中$C^{\infty}g$的中心化子。若$\mathfrak{z} \not\subset C^{\infty}g$，则 g 的中心非零。（写成$g = C^{\infty}g + t$，其中 t 是 g 的幂零子代数（习题 12）。令$g_{1} = \mathfrak{z} + t$。令 b 为幂零子代数，满足$g_{1} = C^{\infty}g_{1} + \mathfrak{b}$。证明$g = C^{\infty}g + \mathfrak{b}$且$C^{\infty}g_{1} \subset \mathfrak{z} \cap C^{\infty}g$。令 y 为$\mathfrak{z}$中不属于$C^{\infty}g$的元素。写成$y = x + x'$，其中$x \in \mathfrak{b}, x' \in C^{\infty}g_{1}$；于是$x \in \mathfrak{z}$且$x \neq 0$，因此$\mathfrak{z} \cap \mathfrak{b}$是 b 的非零理想；利用习题 3 (a)，推出 g 中存在非零元素，它与$C^{\infty}g$及 b 可交换。）

## 解答

写 $L=\mathcal C^\infty\mathfrak g$。$\mathfrak z=Z_{\mathfrak g}(L)$ 是理想，由第 12 题，取幂零子代数 $\mathfrak t$ 使 $\mathfrak g=L+\mathfrak t$。因此 $\mathfrak g_1=\mathfrak z+\mathfrak t$ 是子代数。其下中心列稳定项 $L_1$ 包含于 $L$，因为逐项包含于 $\mathfrak g$ 的下中心列。它也包含于 $\mathfrak z$，因为 $\mathfrak g_1/\mathfrak z$ 为幂零代数 $\mathfrak t$ 的同态像。再用第 12 题写 $\mathfrak g_1=L_1+\mathfrak b$，其中 $\mathfrak b$ 幂零。由 $\mathfrak g=L+\mathfrak g_1$ 和 $L_1\subseteq L$ 得 $\mathfrak g=L+\mathfrak b$。

取 $y\in\mathfrak z\setminus L$，写成 $x+x'$（$x\in\mathfrak b,\ x'\in L_1$），可知 $x\ne0$ 且 $x\in\mathfrak z$。所以 $\mathfrak z\cap\mathfrak b$ 是 $\mathfrak b$ 的非零理想，由第 3 题（a）含有一个非零的 $v\in Z(\mathfrak b)$。它还中心化 $L$，故中心化 $L+\mathfrak b=\mathfrak g$。

---
