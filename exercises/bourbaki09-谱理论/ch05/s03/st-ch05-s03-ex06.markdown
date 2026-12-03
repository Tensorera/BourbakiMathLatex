## 题面

设 G 为离散拓扑群。设 A 为 $\mathcal{L}(\ell^{2}(\mathrm{G}))$ 中由左正则表示 $\lambda$ 的像生成的对合子代数。这是一个含幺星代数。

对每个正定型函数 $\varphi\in\mathrm{Pos}(\mathrm{G})$ ，存在唯一的从 A 到 A 的完全正线性映射 $u_{\varphi}$ （参见习题 4），使得 $u_{\varphi}(\boldsymbol{\lambda}(g))=\varphi(g)\boldsymbol{\lambda}(g)$ 对所有 $g\in\mathrm{G}$ 成立。（利用 $\varphi$ 的一个循环希尔伯特表示。）

## 解答

令 $(\pi,x)$ 是 $\varphi$ 的循环实现。在 $\ell^2(G)\widehat\otimes H_\pi$ 上定义有界映射
$$
V:\ell^2(G)\to\ell^2(G)\widehat\otimes H_\pi,\qquad
Ve_h=e_h\otimes\pi(h^{-1})x ,
$$
其范数为 $\|x\|$。由第 4 题，$a\mapsto V^*(a\otimes I)V$ 完全正。对 $g,h\in G$，$(\lambda(g)\otimes I)Ve_h$ 只有首坐标 $gh$，在此处与 $Ve_{gh}$ 的内积为
$$
\langle\pi(h^{-1}g^{-1})x,\pi(h^{-1})x\rangle
=\langle x,\pi(g)x\rangle=\varphi(g).
$$
因此该完全正映射把 $\lambda(g)$ 送到 $\varphi(g)\lambda(g)$。有限线性组合的像仍在同一线性包；由有界性，映射在范数闭包 $A=C_r^*(G)$ 上取值于 $A$。这些线性组合在 $A$ 稠密，且从含幺 $C^*$-代数出发的完全正映射有界（例如用第 4 题的表示），因此这样的映射唯一。

---
