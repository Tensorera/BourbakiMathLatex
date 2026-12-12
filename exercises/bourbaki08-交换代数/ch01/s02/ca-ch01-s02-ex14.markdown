## 题面

**第 14 题** ¶

设 A、B 是两个环，E 是左 A-模，F 是 (A, B)-双模，G 是右 B-模；考虑典范同态（《代数学》第二章 §4 习题 5）

$$
\sigma \colon \operatorname{Hom} _ {\mathbb {B}} (\mathrm{F}, \mathrm{G}) \otimes_ {\mathrm{A}} \mathrm{E} \rightarrow \operatorname{Hom} _ {\mathbb {B}} (\operatorname{Hom} _ {\mathrm{A}} (\mathrm{E}, \mathrm{F}), \mathrm{G})
$$

它满足 $(\sigma(u \otimes x))(v) = u(v(x))$ ，对所有 $x \in \mathbf{E}$ ， $u \in \operatorname{Hom}_{\mathbf{B}}(\mathbf{F}, \mathbf{G})$ ，

$$
v \in \operatorname{Hom} _ {\mathbf {A}} (\mathrm{E}, \mathbf {F}).
$$

证明：若 G 是内射 B-模（《代数学》第二章 §2 习题 11）且 E 有限表示，则 $\sigma$ 是双射。（先考虑 E 是自由且有限生成的情形。）

## 解答

取有限表示 $A^m\to A^n\to E\to0$，对 $F$ 取 $\operatorname{Hom}_A(-,F)$，得到右 $B$ 模正合列
$$
0\to\operatorname{Hom}_A(E,F)\to F^n\to F^m .
$$
因 $G$ 内射，再取 $\operatorname{Hom}_B(-,G)$ 后得以 $\operatorname{Hom}_B(\operatorname{Hom}_A(E,F),G)$ 为余核的右正合列。另一方面，与 $\operatorname{Hom}_B(F,G)$ 张量原有限表示，得以题给 $\sigma$ 的定义域为余核的列。在 $A^m,A^n$ 两个有限自由项上，$\sigma$ 是把双边都写为相应有限个 $\operatorname{Hom}_B(F,G)$ 的自然同构，由有限基逐坐标验证。自然性给出余核同构，正是 $\sigma$。

---
