## 题面

(a) 设 K 是一个交换域。证明：K 为 K 上类型为 $(\alpha, \beta, \gamma)$ 的四元数代数的中心的必要充分条件是以下情形之一成立：(1) $\beta\gamma \neq 0$ ；(2) $\gamma = 0$ , $\beta \neq 0$ 且 $\beta^{2} + 4\alpha \neq 0$ ；(3) $\beta = 0$ , $\alpha \neq 0$ 或 $\gamma \neq 0$ ，且 $2 \neq 0$ 在 K 中。

(b) 设 K 是一个交换域，使得 $2 \neq 0$ 在 K 中；证明 K 上类型为 $(1, \gamma)$ 的四元数代数同构于矩阵代数 $\mathbf{M}_{2}(\mathbf{K})$ （考虑该代数由元素 $\frac{1}{2}(1 + i)$ , $\frac{1}{2}(1 - i)$ , $(j + k/2\gamma)$ , $\frac{1}{2}(j - k)$ 组成的基）。

(c) 设 K 是一个交换域，使得 $2 \neq 0$ 在 K 中，并设 E 为 K 上类型为 $(\alpha, \gamma)$ 的四元数代数。四元数 $z \in E$ 称为纯的，如果 $\overline{z} = -z$ （或等价地 $T(z) = 0$ ）。证明：若 z 是纯四元数，则每个四元数 $tzt^{-1}$ （其中 $t \in E$ 可逆）也是纯的。

(d) 若 $u, v$ 是任意两个四元数，则 $uv - vu$ 是纯的。由此推出，若 $u, v, w$ 是任意三个四元数，则

$$
(u v - v u) ^ {2} w = w (u v - v u) ^ {2}.
$$

(e) 证明：若 E 中存在四元数 $z \neq 0$ 使得 $\mathrm{N}(z) = 0$ ，则也存在纯四元数 $z' \neq 0$ 使得 $\mathrm{N}(z') = 0$ 。（注意，在公式 (33)（第 5 号）的记号下，若 $\alpha$ 不是 K 中的平方数，则 E 中存在 $z \neq 0$ 使得 $\mathrm{N}(z) = 0$ 这一事实等价于存在元素 $y \in \mathrm{K} + \mathrm{Ki}$ 使得 $\gamma = \mathrm{N}(y)$ 。）

## 解答

**(a)** 写 $B=K+Ki$，有 $i^2=\alpha+\beta i$、$\bar i=\beta-i$。代数为 $B\oplus Bj$，且 $jb=\bar b j$、$j^2=\gamma$。设 $z=x+yj$，其中 $x,y\in B$。令 $\delta=2i-\beta$。由 $zi=iz$ 和 $zj=jz$，得到中心的充要条件

$$
y\delta=0,\qquad x=\bar x,\qquad \gamma(y-\bar y)=0.
$$

若 $\delta=0$，则 $2=\beta=0$，$i,j$ 交换，整个代数是中心。若 $\delta\ne0$，则 $B$ 中被共轭固定的元素恰为 $K$，因为 $a+bi$ 与其共轭之差是 $b\delta$。若 $\gamma\ne0$，上述条件迫使 $x,y\in K$，再由 $y\delta=0$ 得 $y=0$，因而中心为 $K$。若 $\gamma=0$，则中心为 $K$ 当且仅当乘以 $\delta$ 在 $B$ 上单射。由于 $\delta^2=\beta^2+4\alpha$，当右端非零时 $\delta$ 可逆，当右端为零时非零的 $\delta$ 本身在核中。将 $\delta\ne0$ 的情形依 $\beta$ 是否为零分开，即得题列三种条件。

**(b)** 矩阵代数结论需要 $\gamma\ne0$。在此条件下，取

$$
i\longmapsto
\begin{pmatrix}1&0\\0&-1\end{pmatrix},
\qquad
j\longmapsto
\begin{pmatrix}0&\gamma\\1&0\end{pmatrix}.
$$

它们满足 $i^2=1$、$j^2=\gamma$、$ji=-ij$，所以给出代数同态。$1,i$ 张成对角矩阵，$j,ij$ 张成非对角矩阵，因为 $2\gamma\ne0$，故此同态为同构。若 $\gamma=0$，非零双边理想 $Bj$ 的平方为零，故代数不同构于无非零真双边理想的 $\mathbf M_2(K)$。

**(c)** 对可逆 $t$，$t\bar t=N(t)$ 是非零标量，且 $\bar t=N(t)t^{-1}$。因此

$$
\overline{tzt^{-1}}=\bar t^{-1}\bar z\bar t
=t\bar zt^{-1}.
$$

若 $z$ 为纯四元数，则右端为 $-tzt^{-1}$，故其共轭元素也是纯的。

**(d)** 由 $\bar u=T(u)-u$、$\bar v=T(v)-v$，且迹在 $K$ 中，得

$$
\overline{uv-vu}=\bar v\bar u-\bar u\bar v=vu-uv.
$$

所以 $q=uv-vu$ 是纯四元数。纯四元数满足 $q^2=-q\bar q=-N(q)\in K$，因而 $q^2$ 与任意 $w$ 交换。

**(e)** 若 $\gamma=0$，可取 $z'=j$。若 $\alpha=0$，可取 $z'=i$。若 $\alpha=d^2\ne0$，用 $jk+kj=0$、$j^2=\gamma$、$k^2=-\alpha\gamma$ 得 $(j+d^{-1}k)^2=0$，故可取这一个非零纯四元数。

剩下 $\gamma\ne0$ 且 $\alpha$ 非平方，此时 $B=K(i)$ 是域。写非零零范数元为 $x+yj$。公式 $N(x+yj)=N_B(x)-\gamma N_B(y)$ 表明 $y\ne0$，且 $u=x/y$ 有 $N_B(u)=\gamma$，因而也非零。取 $z'=i+(i/u)j$，其第一项的迹为零，第二项在 $Bj$ 中也为纯四元数，且

$$
N(z')=N_B(i)-\gamma N_B(i/u)=0.
$$

因此得到所求的非零纯四元数。

---
