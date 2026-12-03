## 题面

¶ 设 K 是一个交换域，其中 $2 = 0$ ，A 为多项式环 $\mathrm{K}[\mathrm{X}, \mathrm{Y}, \mathrm{Z}]$ ，E 为 A 模 $\mathrm{A}^3/\mathrm{M}$ ，其中 M 是 $\mathrm{A}^3$ 的由元素 $(\mathrm{X}, \mathrm{Y}, \mathrm{Z})$ （属于 $\mathrm{A}^3$）生成的子模；最后，设 F 为 A 关于理想 $\mathrm{AX}^2 + \mathrm{AY}^2 + \mathrm{AZ}^2$ 的商 A-模。证明存在一个从 $\mathrm{E}^2$ 到 F 中的交错双线性映射，它不是任何从 $\mathrm{E}^2$ 到 F 中的双线性映射的斜对称化，但在 $\mathsf{T}^2(\mathbf{E})$ 中模 $\mathfrak{S}_2''$ 等于自同态 $z \mapsto az$ 的核（把 $\mathsf{T}^2(\mathbf{E})$ 看作 $\mathsf{T}^2 (\mathbf{A}^3)$ 的商模，并证明 $z\mapsto az$ 的核是对称张量模 $\mathsf{S}_2^{\prime}(\mathbf{A}^3)$ 的典范像）。

## 解答

写 $x=(X,Y,Z)^{\mathsf T}$，以矩阵单位对应 $A^3\otimes_A A^3$ 的标准基，则

$$
T^2(E)=\mathbf M_3(A)/R,\qquad
R=\{xu^{\mathsf T}+v x^{\mathsf T}:u,v\in A^3\}.
$$

这是因为分别在两个张量因子中过渡到 $E$，会消去含关系向量 $x$ 的张量。交换两因子对应转置，故特征 $2$ 下 $a$ 由 $C\mapsto C+C^{\mathsf T}$ 给出。

若 $C+C^{\mathsf T}=xu^{\mathsf T}+v x^{\mathsf T}$，比较对角元得 $x_i(u_i+v_i)=0$。$A$ 是整环且每个 $x_i$ 非零，所以 $u=v$。因此用 $C-xu^{\mathsf T}$ 代表同一个类，就得到对称矩阵代表。反过来，对称矩阵的像均被 $a$ 消去。因此 $\ker a$ 恰为 $S_2'(A^3)$ 的典范像。对称矩阵由 $e_i e_i^{\mathsf T}$ 及 $e_i e_j^{\mathsf T}+e_j e_i^{\mathsf T}$ 生成，其中后者可由 $(e_i+e_j)(e_i+e_j)^{\mathsf T}$ 与两个对角项相减得到。因此这个像正是外平方的关系模 $\mathfrak J_2''(E)$。题中的符号 $\mathfrak S_2''$ 若读成对称化算子的像，就不能等于该核。事实上，令 $X,Y,Z$ 都为零，$e_1\otimes e_1$ 的像仍非零，而在特征 $2$ 下任一对称化像的对角元均为零。

现在把 $F=A/(X^2,Y^2,Z^2)$ 记为 $B$，并在 $B$ 上取矩阵

$$
D=\begin{pmatrix}
0&Z&Y\\ Z&0&X\\ Y&X&0
\end{pmatrix}.
$$

由 $D=D^{\mathsf T}$、对角元为零以及 $Dx=0$，它定义一个以 $B$ 为值的交错双线性映射，并且在两变量中都消去关系向量，故下降到 $E^2$。若它是一个双线性映射的斜对称化，该映射在自由模上有系数矩阵 $C\in\mathbf M_3(B)$，满足

$$
Cx=C^{\mathsf T}x=0,\qquad C+C^{\mathsf T}=D.
$$

这些等式对多项式总次数分次相容，取 $C$ 的一次部分仍满足它们。写 $C_{ij}=\sum_k c_{ij,k}x_k$，其中 $c_{ij,k}\in K$。因 $B$ 的次数二部分以 $x_jx_k$（$j<k$）为基，由 $Cx=0$ 比较系数，得到 $c_{ij,k}=c_{ik,j}$。同理由 $C^{\mathsf T}x=0$ 得 $c_{ij,k}=c_{kj,i}$。这两个交换生成三个指标的全部排列，故 $c_{ij,k}=c_{ji,k}$，即 $C=C^{\mathsf T}$。于是在特征 $2$ 下 $C+C^{\mathsf T}=0$，与 $D\ne0$ 矛盾。

---
