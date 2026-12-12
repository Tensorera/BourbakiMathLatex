## 题面

**第 12 题**

设 A 为 Noether 局部环。为使 A 是 Grothendieck 环，必须且只需：对每个有限整 A-代数 B、B 的每个极大理想 m 以及完备化环 $\widehat{B_{m}}$ 的每个满足 $B_{m} \cap q = (0)$ 的素理想 q，局部环 $(\widehat{B_{m}})_{q}$ 都是正则的（为证此条件必要，由前一习题只需证明：对 A 的每个素理想 p 与 $\kappa(\mathfrak{p})$ 的每个有限扩张 K，环 $K \otimes_{A} \widehat{A}$ 都是正则的；可引入一个以 $K$ 为分式域的有限整 A-代数 B，记 $\mathfrak{m}_{1},\ldots,\mathfrak{m}_{r}$ 为其极大理想，并把 $K\otimes_{A}\widehat{A}$ 的局部环解释为某个 $\widehat{B_{\mathfrak{m}_{i}}}$ 的局部环。

## 解答

记 $\widehat A$ 为原局部环完备化。若 $B$ 是有限整的 $A$-代数且为整环，设 $A\to B$ 的核为 $\mathfrak p$、$K=\operatorname{Frac}B$。有限半局部代数的完备化公式给
$$
B\otimes_A\widehat A\simeq\prod_{\mathfrak m}\widehat{B_\mathfrak m}.
$$
证明是 $B$ 中 $\mathfrak m_A B$ 进拓扑与各极大理想之交的进拓扑共终，再逐层用中国剩余定理。把 $B\setminus\{0\}$ 倒置，左侧为 $K\otimes_A\widehat A$，右侧的局部环正是各素点缩回到零的题中那些局部环。

若 $A$ 是 $G$ 环，其在 $\mathfrak p$ 的形式纤维绝对正则，沿有限扩张 $\kappa(\mathfrak p)\to K$ 后正则，故题述条件成立。反之，对任意 $\mathfrak p$ 和任意有限域扩张 $K/\kappa(\mathfrak p)$，可选有限整 $A/\mathfrak p$-子代数 $B\subset K$ 且分式域为 $K$：把有限个域生成元乘非零分母，使它们各自整，并取生成的代数。题述条件对这个 $B$ 给 $K\otimes_A\widehat A$ 的全部局部环正则。对各有限纯不可分扩张检验，得 $A\to\widehat A$ 绝对正则，再由习题 11 得 $A$ 是 $G$ 环。此方向用到原题括号中给出的构造。

---
