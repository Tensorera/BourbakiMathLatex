## 题面

设 K 是特征为 0 的域。称 K 上两个未定元 X, Y 的多项式所成的代数 $K[X,Y]$ 的自同态 U 为复合算子，如果对每个多项式 $f \in K[X,Y]$ ，置 $g = U(f)$ 后有 $g(X + S, Y + T) = U_{X,Y}(f(X + S, Y + T))$ ，其中 S 和 T 是另外两个未定元。

a) 把 prop. 1 与 th. 1 推广到这些算子。由此导出公式 $e^{\mathrm{S + T}} = e^{\mathrm{S}}e^{\mathrm{T}}$ 的一个新证明。

b) 对形如 $D_{X}^{p}D_{Y}^{q}u(D_{X},D_{Y})$ （其中形式级数 u 的常数项不为零）的复合算子，定义阿佩尔多项式 $u_{mn}$ ，并推广 VI, p.~273 与 274 的 props. 4、5 和 6 。

c) 特别考虑由 $U(f(\mathrm{X},\mathrm{Y})) = f(\mathrm{X} + 1, \mathrm{Y} + 1) - f(\mathrm{X},\mathrm{Y} + 1) - f(\mathrm{X} + 1, \mathrm{Y}) + f(\mathrm{X},\mathrm{Y})$ 定义的复合算子 U ；对应于这个算子的阿佩尔多项式称为伯努利多项式，记作 $B_{m,n}$ 。证明 $\mathrm{B}_{m,n}(\mathrm{X},\mathrm{Y}) = \mathrm{B}_{m}(\mathrm{X})\mathrm{B}_{n}(\mathrm{Y})$ 。

## 解答

这里的自同态按本节约定指 $K$-线性端算子，算子本身无须保持多项式乘法；c) 的差分正是这样的算子。

a) 对 $f(X+S,Y+T)$ 作二元泰勒展开，逐项比较 $S,T$ 系数，知题设平移条件等价于 $U$ 同时与 $D_X,D_Y$ 交换。再在平移等式中令 $X=Y=0$，得到
$$
U=\sum_{i,j\ge0}\frac{(U(X^iY^j))(0,0)}{i!j!}D_X^iD_Y^j.
$$
此级数施于任一多项式只有有限多项。反之每个这样的形式级数都与两偏导交换。表示是唯一的，因为算子作用在 $X^iY^j$ 后的常数项可恢复对应系数。由于偏导彼此交换，级数乘法对应算子复合，因此 $u(S,T)\mapsto u(D_X,D_Y)$ 是到全体这类算子的代数同构。比较平移 $(X,Y)\mapsto(X+1,Y+1)$ 与两个坐标分别平移的复合：其符号按上式为 $\sum_{i,j}S^iT^j/(i!j!)$，而直接以 $D_X+D_Y$ 作一元沿对角线的泰勒展开又知其符号为 $e^{S+T}$。分别平移的符号为 $e^S,e^T$，故得 $e^{S+T}=e^Se^T$。

b) 写 $U=D_X^pD_Y^q V$，$V=u(D_X,D_Y)$，且 $u(0,0)\ne0$。定义 $u_{mn}=V^{-1}(X^mY^n)$。则
$$
D_Xu_{mn}=m u_{m-1,n},\qquad D_Yu_{mn}=n u_{m,n-1},\qquad
Uu_{mn}=D_X^pD_Y^q(X^mY^n),
$$
其中负指标项按零理解。与平移交换给出
$$
u_{mn}(X+A,Y+B)=
\sum_{i=0}^m\sum_{j=0}^n\binom mi\binom nj u_{ij}(X,Y)A^{m-i}B^{n-j}.
$$
对 $f(X+A,Y+B)$ 分别在两个坐标对 $(X,Y)$ 与 $(A,B)$ 上施加 $V^{-1}$，结果相同，因为对应的偏导在该表达式上相同。对 $(A,B)$ 端先作二元泰勒展开，然后对等式两边施加 $U_{X,Y}$，可得广义泰勒公式
$$
(D_X^pD_Y^q f)(X+A,Y+B)
=\sum_{i,j\ge0}
\frac{U(D_X^iD_Y^j f)(X,Y)}{i!j!}\,u_{ij}(A,B).
$$
最后 $U_{X,Y} e^{XS+YT}=S^pT^q u(S,T)e^{XS+YT}$，而生成级数为 $\sum_{m,n}u_{mn}(X,Y)S^mT^n/(m!n!)=e^{XS+YT}/u(S,T)$，因为 $V^{-1}$ 在此指数级数上对应乘以 $1/u(S,T)$。

c) 题给差分算子是两个一元差分算子的乘积，其符号为 $(e^S-1)(e^T-1)$，所以 $p=q=1$、$1/u(S,T)=ST/[(e^S-1)(e^T-1)]$。由 b) 的生成公式，二元生成级数分解为 $Se^{SX}/(e^S-1)$ 与 $Te^{TY}/(e^T-1)$ 的乘积。比较系数即得 $B_{m,n}(X,Y)=B_m(X)B_n(Y)$。

---
