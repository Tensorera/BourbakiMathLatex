## 题面

¶ 设 A, B 为两个环，E 为左 A-模，F 为 (A, B)-双模，G 为右 B-模。

(a) 证明存在且仅存在一个Z-线性映射

$$
\sigma : \operatorname{Hom} _ {\mathrm{B}} (\mathrm{F}, \mathrm{G}) \otimes_ {\mathrm{A}} \mathrm{E} \rightarrow \operatorname{Hom} _ {\mathrm{B}} (\operatorname{Hom} _ {\mathrm{A}} (\mathrm{E}, \mathrm{F}), \mathrm{G})
$$

使得对于 $x \in \mathbf{E}$ 和 $u \in \operatorname{Hom}_{\mathbf{B}}(\mathbf{F}, \mathbf{G})$ , $\sigma(u \otimes x)$ 是映射 $v \mapsto u(v(x))$ （从 $\operatorname{Hom}_{\mathbf{A}}(\mathbf{E}, \mathbf{F})$ 到 $\mathbf{G}$ 中的）。

(b) 若 E 是有限生成的投射 A-模，证明 $\sigma$ 是双射。

(c) 假设 G 是内射 B-模（§ 2，习题 11），且 E 是某个 A-线性映射 $\mathbf{A}_s^m \to \mathbf{A}_s^n$ 的余核。证明 $\sigma$ 是双射的（从正合序列 $\mathbf{A}_s^m \to \mathbf{A}_s^n \to \mathbf{E} \to 0$ 出发，并利用 (b)、内射模的定义以及 §2 第 1 号的定理 1 以及 §3 第 6 号的命题 5）。

## 解答

**(a)** $(u,x)\mapsto[v\mapsto u(v(x))]$ 对两个变量都可加，并且关于 $A$ 平衡，因为 $(ua)(v(x))=u(av(x))=u(v(ax))$。所得关于 $v$ 的函数右 $B$-线性，因为 $u(v(x)b)=u(v(x))b$。故泛性质给出唯一 $\sigma$。

**(b)** 对 $E=A_s^n$，用基在两端识别为 $\operatorname{Hom}_B(F,G)^n$。求值公式在这些识别下是恒等。再利用对 $E$ 的自然性及两个有限直和分解，限制到任一有限生成投射直因子便得到同构。

**(c)** 给定 $A_s^m\to A_s^n\to E\to0$。用 $\operatorname{Hom}_B(F,G)\otimes_A-$ 得到右正合列。另一方面，先取 $\operatorname{Hom}_A(-,F)$ 得短端为 $0\to\operatorname{Hom}_A(E,F)$ 的左正合列，再取 $\operatorname{Hom}_B(-,G)$。因 $G$ 内射，所得对应列右正合。由求值公式，两列之间的 $\sigma$ 构成交换图。自由的前两项上竖箭头同构，故其余核之间的 $\sigma$ 也同构。

---
