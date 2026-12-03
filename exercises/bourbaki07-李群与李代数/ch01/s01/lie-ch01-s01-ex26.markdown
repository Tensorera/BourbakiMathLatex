## 题面

**第 26 题** ¶

(a) 设 K 为特征为 $\neq 2$  的域，E 为 $n$  维 K 向量空间，$\Phi$ 是 E 上的非退化对称双线性型。设 E 关于 $\Phi$ 具有一组正交基，令 $R$ 表示 $\Phi$ 关于该基的每个矩阵 $U$ 属于正交群 $\mathbf{G}(\Phi)$ 且满足 $\det(I + U) \neq 0$ 可写成

$$
U = (I - R ^ {- 1} S) ^ {- 1} (I + R ^ {- 1} S),
$$

其中 $S = R(U - I)(U + I)^{-1}$ 是交错矩阵，满足 $\det(I - R^{-1}S) \neq 0$；反之，对每个矩阵 $S$ 满足这些条件的矩阵 $U = (I - R^{-1}S)^{-1}(I + R^{-1}S)$ 是 $\mathbf{G}(\Phi)$ 的矩阵，满足 $\det(I + U) \neq 0$ 。令 $S_{ij}, S_{ij}', S_{ij}''$ 为 $3n(n - 1)/2$ 个不定元（ $1 \leqslant i < j \leqslant n$ )

并令 L 为包含形式幂级数环 $K[[S_{ij}, S'_{ij}, S''_{ij}]]$。若以 $S, S', S''$ 表示矩阵

$$
\sum_ {i <   j} \mathrm{S} _ {i j} (E _ {i j} - E _ {j i}), \qquad \sum_ {i <   j} \mathrm{S} _ {i j} ^ {\prime} (E _ {i j} - E _ {j i}), \qquad \sum_ {i <   j} \mathrm{S} _ {i j} ^ {\prime \prime} (E _ {i j} - E _ {j i}),
$$

则 $\operatorname{det}(I - R^{-1}S) \neq 0$，以及对 $S'$ 和 $S''$ 的类似结论也成立；若记

$$
U = (I - R ^ {- 1} S) ^ {- 1} (I + R ^ {- 1} S), \quad U ^ {\prime} = (I - R ^ {- 1} S ^ {\prime}) ^ {- 1} (I + R ^ {- 1} S ^ {\prime}),
$$

则还有 $\operatorname{det}(I + UU') \neq 0$ . 记

$$
F (S, S ^ {\prime}) = R \left(U U ^ {\prime} - I\right) \left(U U ^ {\prime} + I\right) ^ {- 1} = \left(f _ {i j} \left(S, S ^ {\prime}\right)\right);
$$

其中 $f_{ij}(S, S')$ 属于形式幂级数环 $K[[S_{ij}, S_{ij}']]$，并将 $F(S, S')$ 看作系数属于 K 上 n 阶矩阵代数的形式幂级数，可写为：

$$
F (S, S ^ {\prime}) = S + S ^ {\prime} + o _ {2} (S, S ^ {\prime})
$$

其中，在矩阵$o_2(S, S')$的元素中，各项的次数关于$\geqslant 1$均为$S_{ij}$，且次数关于$\geqslant 1$均为$S_{ij}'$；同理：

$$
U = I + 2 R ^ {- 1} S + o _ {2} ^ {\prime} (S)
$$

的元素是 $o_2'(S)$ 为阶数 $\geqslant 2$。证明 $F(S, S')$ 是 $K$ 上的形式群律，维数为 $n(n - 1)/2$ ；该形式群称为形式正交群（对应于 $\Phi$ ），并记为 $G(\Phi)$（这里滥用记号）。

**(b)** 若记$M(S) = (m_{ij}(S)) = (I - R^{-1}S)^{-1}(I + R^{-1}S)$ ，$M$ 是从 $\mathbf{G}(\Phi)$ 到 $\mathbf{GL}(n, \mathbf{K})$  的形式同态。令 $\mathfrak{o}(\Phi)$ 为 $\mathbf{G}(\Phi)$，并令 $(\mathrm{T}_{ij})_{i < j}$ 表示该代数的一组基，满足 $\mathrm{T}_{ij}^{(e)} = \mathrm{D}_{ij}^{(e)}$（参见练习 24 (d)）；若元素 $D = \sum_{i < j} c_{ij} T_{ij}$ 属于 $\mathfrak{o}(\Phi)$ 被识别为矩阵 $D = \sum_{i < j} c_{ij}(E_{ij} - E_{ji})$ ，证明（按练习 24 (d) 的记号，并使用练习 25 中将...的李代数与 $\mathbf{GL}(n, \mathbf{K})$ 识别为 $\mathfrak{gl}(n, \mathbf{K})$）:

$$
M ^ {*} (D) = 2 R ^ {- 1} D.
$$

推出，$M^*$ 是 $\mathfrak{o}(\Phi)$ 到由 $\mathfrak{gl}(n, \mathbf{K})$ 所成的子代数，矩阵 $X$ 满足 ${}^{t}XR + RX = 0$（对每个有序对 $(a, b)$ 个元素 $E$ ，将其识别为单列矩阵，考察 $\Phi(a + M(S).a, b + M(S).b) = {}^{t}a.(I + {}^{t}M(S))R(I + M(S)).b$ 作为取常数项后的形式幂级数，并利用由 $X \in \mathfrak{gl}(n, \mathbf{K})$ 满足 ${}^{t}XR + RX = 0$ 的子代数维数为 $n(n - 1)/2$）。

**(c)** 类似地定义任意

（交换）域上，并证明其李代数被识别为由 $\mathfrak{gl}(2n,\mathbf{K})$ 所成的子代数，其中矩阵 X 满足

$$
{ } ^ { t } X A + A X = 0 , \quad \text {   where   } \quad A = \left( \begin{array} { c c } 0 & I _ { n } \\ - I _ { n } & 0 \end{array} \right) .
$$

## 解答

---
