## 题面

设 E 是特征 $\neq 2$ 的交换域上的一个有限维向量空间。用 H 表示 E 上一个非退化二次型，用 S 表示 $E \times E$ 上使得对 E 中所有 x 有 $\mathrm{H}(x) = \mathrm{S}(x, x)$ 的对称双线性型。设 Q 是 E 上的一个二次型。

**a)** 存在自同态 $u$（$\mathbf{E}$ 的），它由关系式 $\mathbf{Q}(x) = \mathrm{S}(u(x), x)$ 与 $\mathrm{S}(u(x), y) = \mathrm{S}(x, u(y))$（$x$、$y$ 在 $\mathbf{E}$ 中）刻画。置 $\operatorname{Tr}(\mathbf{Q}/\mathbf{H}) = \operatorname{Tr}(u)$。

**b)** 推广 No. 1 的 Remark 3。

**c)** 若 $(e_i)_{1\leqslant i\leqslant m}$ 是 E 的对 H 标准正交的基，则 $\operatorname{Tr}(\mathbf{Q}/\mathbf{H}) = \sum_{i=1}^{m}\mathrm{Q}(e_i)$。

## 解答

**a)** 设 $B_Q$ 为 $Q$ 的对称极化型。非退化性使 $x\mapsto S(x,\cdot)$ 成为 $E\to E^*$ 的同构，所以存在唯一线性 $u$ 使 $S(ux,y)=B_Q(x,y)$。$B_Q$ 对称故 $S(ux,y)=S(x,uy)$，置 $y=x$ 即得 $Q(x)$。反过来，对 $Q$ 极化可由这两条条件恢复 $S(ux,y)=B_Q(x,y)$（域的特征不为 2），所以 $u$ 唯一，据此可定义 $\operatorname{Tr}(Q/H)$。

**b)** 对任意基，记 $h=(S(e_i,e_j))$、$q=(B_Q(e_i,e_j))$。按列向量约定，$u$ 的矩阵为 $h^{-1}q$，故
\[
\operatorname{Tr}(Q/H)=\operatorname{Tr}(h^{-1}q)=\operatorname{Tr}(qh^{-1}).
\]
这里只用了 $h$ 的可逆性，不需要正定性，这就是 No. 1 注 3 的推广。换基矩阵 $P$ 把 $h,q$ 分别换成 $P^{\mathsf T}hP,P^{\mathsf T}qP$，从而 $h^{-1}q$ 按相似变换，迹与基无关。

**c)** 给定这类标准正交基，$h$ 是单位阵，$q$ 的第 $i$ 个对角元是 $B_Q(e_i,e_i)=Q(e_i)$，代入即得所求。

---
