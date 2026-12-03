## 题面

设A、B为两个环，E为右A-模，F为左A-模，G为(B, A)-双模。

(a) 证明存在且仅存在一个Z-线性映射

$$
\eta : \mathrm{E} \otimes_ {\mathrm{A}} \mathrm{F} \rightarrow \operatorname{Hom} _ {\mathrm{B}} (\operatorname{Hom} _ {\mathrm{A}} (\mathrm{E}, \mathrm{G}), \mathrm{G} \otimes_ {\mathrm{A}} \mathrm{F})
$$

它将张量积 $x \otimes y$ （其中 $x \in \mathbf{E}$ 且 $y \in \mathbf{F}$ ）映射到映射 $v_{x,y}: u \mapsto u(x) \otimes y$ （从 $\operatorname{Hom}_{\mathbf{A}}(\mathbf{E}, \mathbf{G})$ 到 $\mathbf{G} \otimes_{\mathbf{A}} \mathbf{F}$ 中的）。当 $\mathbf{B} = \mathbf{A}$ 且 $\mathbf{G} = {}_s\mathbf{A}_d$ 时，该同态约化为典范同态（15）（第 2 号）。

(b) 证明若 F 是投射 A-模，且 E 与 G 满足：对于 E 中的 $x \neq 0$ ，存在 $u \in \operatorname{Hom}_{\mathbf{A}}(\mathbf{E}, \mathbf{G})$ 使得 $u(x) \neq 0$ ，则同态 $\eta$ 是单射。

## 解答

**(a)** 对给定 $x,y$，$u\mapsto u(x)\otimes y$ 是左 $B$-线性的。它对 $x,y$ 分别可加，且
$$
u(xa)\otimes y=u(x)a\otimes y=u(x)\otimes ay.
$$
所以由张量积的泛性质得到唯一的 $\eta$。取 $B=A,\ G=A$ 的正则双模时，求值公式正是正文的（15）。

**(b)** 若 $F$ 为自由模，选基 $(e_j)$，将张量 $z$ 写成 $\sum_j x_j\otimes e_j$。在 $G\otimes_A F\simeq G^{(J)}$ 中，$\eta(z)(u)$ 的各坐标是 $u(x_j)$。若 $\eta(z)=0$，分离点假设使每个 $x_j=0$，故 $z=0$。一般投射 $F$ 嵌入一个自由模作为直因子，张量积仍保留这个分裂单射。由 $\eta$ 对 $F$ 的自然性，自由情形的单射性蕴含 $F$ 上的单射性。

---
