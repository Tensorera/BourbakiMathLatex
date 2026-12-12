## 题面

**第 9 题**

设 V 是有限域 K（特征异于 2）上一个 4 维向量空间，Q 是 V 上一个指数为 2 的非退化二次型（Algebra, Chap. IX, §4, no. 2）。设 G = O(Q) 是这个型的正交群；这是一个由反射生成的有限群（loc. cit., §6, no. 4, Prop. 5）。

**a)** 设 E 是 V 的一个极大全迷向子空间，$G_{E}$ 是 G 中由使 $g(x) = x$（对所有 $x \in E$）的元素 g 组成的子群。证明 $G_{E}$ 同构于 K 的加法群，且不含任何伪反射。

**b)** 证明 G 的对称不变元代数不是一个分次多项式代数（利用前一习题）。

## 解答

a) 选 Witt 分解 \(V=E\oplus E'\)，两者皆全迷向且相互对偶，型的双线性矩阵为 \(\bigl(\begin{smallmatrix}0&I\\I&0\end{smallmatrix}\bigr)\)。逐点固定 \(E\) 的正交矩阵先写成 \(\bigl(\begin{smallmatrix}I&A\\0&D\end{smallmatrix}\bigr)\)，保持配对给 \(D=I\)，保持 \(E'\) 上的零型给 \(A+A^\top=0\)。在特征不为 \(2\) 时，二维斜对称矩阵恰为 \(\bigl(\begin{smallmatrix}0&a\\-a&0\end{smallmatrix}\bigr)\)。乘法对应于 \(a\) 的加法，故 \(G_E\cong(K,+)\)。\(a\ne0\) 时 \(A\) 秩为 \(2\)，故 \(\operatorname{rank}(g-I)=2\)，没有伪反射。

b) 用非退化型同构 \(V\cong V^*\)，逐点固定 \(E\) 就是习题 8 b) 的某个逐点稳定子。若 \(S^G\) 是分次多项式代数，则该子群须由伪反射生成，但 a) 给出其非平凡且不含任何伪反射，矛盾。

---
