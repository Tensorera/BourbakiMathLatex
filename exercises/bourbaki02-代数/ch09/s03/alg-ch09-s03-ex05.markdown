## 题面

设 A 是一个交换环，E 是一个 A-模，$(x_{i})_{i\in I}$ 是 E 的一个生成组；设 R 是模 $\mathrm{A}^{(\mathrm{I})}$ 中由元素 $(y_{i})_{i\in\mathrm{I}}$（满足 $\sum_{i}y_{i}x_{i}=0$）组成的子模，$(a_{\lambda})_{\lambda\in\mathrm{L}}$ 是 R 的一个生成组（其中 $a_{\lambda}=(a_{\lambda i})_{i\in\mathrm{I}}$）。设 $(b_{ij})$ 是 A 的元素的一个族 $(i\in\mathrm{I},j\in\mathrm{I})$。要存在一个二次型 Q 使 $\mathrm{Q}(x_{i})=b_{ii}$ 且 $\Phi(x_{i},x_{j})=b_{ij}$（对 $i\neq j$）（ $\Phi$ 表示与 Q 相伴的双线性型），必须且只需对 I 中一切 i, j 有 $b_{ij}=b_{ji}$，且对一切 $\lambda\in L$ 与 $i\in I$ 有

$$
\sum_ {\{i, j \}} b _ {i j} a _ {\lambda i} a _ {\lambda j} = \sum_ {j \neq i} b _ {i j} a _ {\lambda j} + 2 b _ {i i} a _ {\lambda i} = 0;\tag{3}
$$

于是有 $\mathrm{Q}(\sum_{i}a_{i}x_{i})=\sum_{\{i,j\}}b_{ij}a_{i}a_{j}$。由此推出第 4 小节命题 3 的一个新证明。（注意 $x_{i}^{\prime}=1\otimes x_{i}$ 组成 $A^{\prime}\otimes_{A}E$ 的一个生成组，且 $A^{\prime}$-模 $A^{\prime}\otimes_{A}E$ 同构于 $A^{\prime(I)}/R^{\prime}$，其中 $A^{\prime(I)}$ 与 $A^{\prime}\otimes_{A}A^{(I)}$ 视为同一，而 $R^{\prime}$ 由 R 在 $A^{(I)}$ 到 $A^{\prime(I)}$ 中的典范映射下的像生成。）

## 解答

固定 $I$ 的一个全序。法文原式 (3) 是两组各自等于零的条件，并非把两左端相等。令 $L=A^{(I)}$，给其基 $e_i$ 定义二次型
$$
q(\textstyle\sum_i t_i e_i)=\sum_i b_{ii}t_i^2+\sum_{i<j}b_{ij}t_it_j.
$$
其极化型 $B$ 满足 $B(e_i,e_j)=b_{ij}$ 对 $i\ne j$，$B(e_i,e_i)=2b_{ii}$。任何有这些数据的二次型必须由此公式给出，且 $b_{ij}$ 必须对称。令 $R=\ker(L\to E)$；$q$ 能下降当且仅当 $q(r)=0$ 且 $B(x,r)=0$ 对所有 $r\in R$、$x\in L$ 成立，因为 $q(x+r)-q(x)=q(r)+B(x,r)$。由于 $a_\lambda$ 生成 $R$，只需检查 $q(a_\lambda)=0$ 和 $B(e_i,a_\lambda)=0$（用双线性与二次加法展开）。它们正是两组 (3)，给出所求公式及充要性。

对任意标量扩张 $A\to A'$，$E'=A'^{(I)}/R'$，其中 $R'$ 由 $a_\lambda$ 的像生成。将 $b_{ij}$ 送到 $A'$，上述方程仍成立，故给出扩张二次型。这个型满足 $Q'(1\otimes x)=h(Q(x))$，而 $Q'$ 在生成元上的值及极化值由此关系唯一固定，故扩张唯一（也就是第 4 小节命题 3）。

---
