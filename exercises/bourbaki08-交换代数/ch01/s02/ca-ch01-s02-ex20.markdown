## 题面

**第 20 题**

设 A 是整环，B 是作为 A-模平坦的 A-代数，M 是无挠 A-模。证明：若 $t \in B$ 不是零因子，则对 $z \in B \otimes_{A} M$ 关系 t. z = 0 蕴含 z = 0。（归结为 M 有限生成的情形，且通过把 M 嵌入一个有限生成的自由 A-模，归结为 M = A 的情形。）

## 解答

若 $M$ 有限生成，设 $K=\operatorname{Frac}(A)$。无挠性给出 $M\hookrightarrow K\otimes_A M\simeq K^r$，以一个共同分母乘有限个生成元的坐标，使其嵌入 $A^r$。$B$ 平坦，故 $B\otimes_AM$ 嵌入 $B^r$。乘 $t$ 在 $B^r$ 单射，于是也在该子模单射。一般的 $z$ 来自某个有限生成子模 $M_0\subset M$；左平坦性使 $B\otimes_AM_0\hookrightarrow B\otimes_AM$ 单射，而它与乘 $t$ 交换。由有限生成情形得 $z=0$。

---
