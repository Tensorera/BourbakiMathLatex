## 题面

**第 13 题** ¶

设 A、B 是两个环，F 是 (A, B)-双模，G 是右 B-模。证明：若 G 是内射的（《代数学》第二章 §2 习题 11）且 F 是平坦左 A-模，则右 A-模 $\operatorname{Hom}_{B}(F, G)$ 是内射的。（利用同构

$$
\operatorname{Hom} _ {\mathbf {A}} (\mathbf {E}, \operatorname{Hom} _ {\mathbf {B}} (\mathbf {F}, \mathbf {G})) \rightarrow \operatorname{Hom} _ {\mathbf {B}} (\mathbf {E} \otimes_ {\mathbf {A}} \mathbf {F}, \mathbf {G})
$$

其中 E 是右 A-模（《代数学》第二章 §4 第 1 目）。）

## 解答

若 $E'\hookrightarrow E$ 是右 $A$ 模单射，$F$ 的左平坦性使 $E'\otimes_A F\hookrightarrow E\otimes_A F$ 为右 $B$ 模单射。由 $G$ 内射，任一 $E'\otimes_A F\to G$ 延拓到 $E\otimes_A F$。题给张量–Hom 伴随是自然的，故这正表示任一 $E'\to\operatorname{Hom}_B(F,G)$ 延拓到 $E$，所求右 $A$ 模内射。

---
