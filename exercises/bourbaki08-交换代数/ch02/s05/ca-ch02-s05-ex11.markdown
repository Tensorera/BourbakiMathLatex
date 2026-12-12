## 题面

**第 11 题**

设 K 是一个特征 $\neq2$ 的域；考虑一个多项式 $g(\mathbf{X})\in\mathbf{K}[\mathbf{X}]$ ，其次数为偶数且 $\geqslant2$ ，它的所有根（在 K 的一个代数闭扩张中）都互不相同，并且满足 $g(0)\neq0$ 。令 B = K[X]，

$$
\mathbf {A} = \mathbf {B} [ \mathbf {Y} ] / (\mathbf {Y} ^ {2} - f (\mathbf {X}))
$$

其中 $f(\mathbf{X}) = \mathbf{X}g(\mathbf{X})$ 。

**(a)** 设 $\pmb{y}$ 是 $\mathbf{Y}$ 在 $\mathbf{A}$ 中的类。证明每个 $a \in \mathbf{A}$ 都可以唯一地写成 $a = \mathbf{P} + y\mathbf{Q}$ 的形式，其中 $\mathbf{P}$ 与 $\mathbf{Q}$ 属于 $\mathbf{B}$ 。令 $\bar{a} = \mathbf{P} - y\mathbf{Q}$ ，$\mathrm{N}(a)=a\bar{a}=\mathrm{P}^{2}-f\mathrm{Q}^{2}$ 。证明关系 $\mathrm{N}(a)=0$ 蕴含 a=0；由此推出 A 是一个整环。证明 A 的可逆元素就是 K 中 $\neq0$ 的元素。

**(b)** 设 $m$ 是理想 $AX + Ay$ （在 $A$ 中）；证明 $m$ 是极大的，且理想 $m_m$ （在 $A_m$ 中）由 $y$ 生成（注意 $X = y^2 / g(X)$ ）。由此推出 $m$ 是一个可逆 $A$ -模（利用定理 1）。证明 $m^2 = AX$ ；由此推出 $m$ 不是 $A$ 的主理想，并且 $A$ 的分式域中可逆 $A$ -模的类群不化为单位元。（若 $m = At$ ，则 $X = \lambda t^2$ ，其中 $\lambda \in K$ ，从而 $\lambda^{-1}X = P^2 + fQ^2$ ，其中 $P \in B$ ，$Q \in B$ ；证明这样的关系式不可能成立。）

## 解答

**(a)** 模首一多项式 $Y^2-f$ 作除法，得到唯一的 $P+yQ$，$P,Q\in K[X]$。映射 $y\mapsto-y$ 给共轭自同构，范数为 $N(a)=P^2-fQ^2$ 且可乘。若 $P,Q$ 同时非零，$P^2$ 的次数为偶而 $fQ^2$ 的次数为奇，不可能抵消最高项；若只有一项非零，也不可能为零。故 $N(a)=0$ 仅当 $a=0$。于是 $ab=0$ 时 $N(a)N(b)=0$，由 $K[X]$ 整得 $a=0$ 或 $b=0$，所以 $A$ 是整环。若 $a$ 为单位，则 $N(a)$ 为 $K[X]$ 的单位即非零常数。同一奇偶次数比较强制 $Q=0$、$P\in K^\times$。反之这些元素明显可逆。

**(b)** 模 $\mathfrak m=(X,y)$ 的商为 $K$，故极大。在 $A_\mathfrak m$ 中 $g(X)$ 为单位，所以 $X=y^2/g(X)$，$\mathfrak m A_\mathfrak m=(y)$。在其他极大理想处，$\mathfrak m$ 变为单位理想。它有限生成，且各处自由秩一，故由第 6 题是秩一投射理想，也即非零可逆分式理想。又 $X^2,Xy,y^2=Xg(X)$ 都在 $(X)$ 中，而 $X,g(X)$ 在 $K[X]$ 中互素，所以 $X$ 是 $X^2$ 和 $Xg(X)$ 的线性组合。由此 $\mathfrak m^2=(X)$。

若 $\mathfrak m=(t)$，则两非零生成元相差单位，有 $X=\lambda t^2$，其中 $\lambda\in K^\times$。写 $t=P+yQ$ 后比较常数和 $y$ 的系数，得 $\lambda^{-1}X=P^2+fQ^2$ 及 $2PQ=0$。无论 $P$ 还是 $Q$ 为零，右边的非零项次数都不可能为 $1$：前一种给奇数次数至少为 $3$，后一种给偶数次数。矛盾，故 $\mathfrak m$ 非主，其类是分式理想类群中的非平凡元素（且平方为单位类）。

---
