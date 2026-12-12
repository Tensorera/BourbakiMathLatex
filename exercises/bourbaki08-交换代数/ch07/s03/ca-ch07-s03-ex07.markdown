## 题面

**第 7 题** ¶

设 K 是一个 Noether 因子分解整环，F 是多项式$K[X_{1},\ldots,X_{n}]$环  中的极端元；假设当$q(i)>0$给$1\leqslant i\leqslant n$每个  赋予权 （$X_{i}$）时，F 是等重的且权为> q0。设 A 是分式域  的代数闭包  $\Omega$中由 K、（）以及多项式$K(X_{1},\ldots,X_{n})$  的一$X_{i}$个根$1\leqslant i\leqslant n$ z 生成的整环，其中 $Z^{c}-F$c 是与 q 互素的整数。证明以下两种情形中 A 是因子分解整环：

**(1)** $c \equiv 1 \pmod{q}$；

**(2)** 每个有限生成的射影 K-模都是自由的（例如 K 是域、主理想整环或局部环时成立）。（第一种情形，考虑分式环 A[1/z]；证明它是因子分解整环{}，{并}应用第 4 节命题 3。第二种情形，取整数 d 使 ，并取  中满足  的 ；整环 B =$cd \equiv 1 \pmod{q}$ A[$z' \in \Omega$z'] 由$z = z'^{d}$第一种情形是因{}子{}分解的，并且是自由 A-模。将 B 看作分次环，令  的权为 q，每个  的$z'$权为 ，并将问题化为证$X_{i}$明 A $cdq(i)$的两个齐次元素 u、v 的理想 Au ∩ Av 是主理想，使用 §1 的习题 16；最后考虑 B 中的理想 Bu ∩ Bv，并使用第一章，§3，第 6 节，命题 12。）特别地，如果 K 是域，且 a、b、> 是两两互素的三个整数 0，则整环

$$
\mathbf {A} = \mathrm{K} [ \mathrm{X}, \mathrm{Y}, \mathrm{Z} ] / (\mathrm{Z} ^ {a} - \mathrm{X} ^ {b} - \mathrm{Y} ^ {c})
$$

是因子分解的。

## 解答

置 $A=K[X_1,\ldots,X_n,Z]/(Z^c-F)$，各变量在商中的像用小写记。对 $F$ 用 Eisenstein 判据，得 $A$ 为整环；又 $A/(z)=K[X_1,\ldots,X_n]/(F)$ 为整环，故 $z$ 为素元。

若 $c=1+mq$，在 $A[z^{-1}]$ 中令 $y_i=x_i z^{-mq(i)}$。加权齐次性给出 $F(y)=z^{c-mq}=z$，而 $x_i=y_iF(y)^{mq(i)}$。于是
$$
A[z^{-1}]=K[y_1,\ldots,y_n,1/F(y)].
$$
$y_i$ 代数无关，因为左侧分式域的超越次数为 $n$，而右侧分式域由这 $n$ 个元素生成。故此局部化是唯一分解整环，对素元 $z$ 用 Nagata 判据得到 $A$ 的唯一分解性质。

一般地选 $d\ge1$ 使 $cd\equiv1\bmod q$。置 $B=K[X_1,\ldots,X_n,T]/(T^{cd}-F)$，以 $z\mapsto t^d$ 定义 $A\to B$。$B=A[T]/(T^d-z)$ 在 $A$ 上自由，因此忠实平坦；由前一步 $B$ 为唯一分解整环。取分次 $\deg t=q$、$\deg x_i=cdq(i)$，并把它限制到 $A$，则 $A_0=B_0=K$。$A$ 的正规性由 $B$ 下降：若 $u/v$ 在 $A$ 上整，则在 $B$ 上整，故 $u\in vB\cap A=vA$。于是 $A$ 是 Krull 环。

设 $I=Au\cap Av$，其中 $u,v$ 为非零齐次元。平坦性给出 $IB=Bu\cap Bv$，这是主理想，且生成元可以取齐次（习题 3(a) 的次数论证）。由于 $B/B_+=K=A/A_+$，
$$
I/A_+I \cong IB/B_+IB
$$
是集中在一个次数上的一维 $K$ 空间。取其一个齐次基向量在 $I$ 中的齐次提升，按次数归纳可知该提升生成 $I$。因此任意两个齐次主理想的交是主理想；清分母后，这也适用于齐次主分式理想。

对任一齐次高度一素理想 $\mathfrak p$，取非零齐次 $a\in\mathfrak p$。因为 $\mathfrak p$ 是 $(a)$ 的极小素理想，Noether 性保证它是 $A/(a)$ 的伴随素理想，故 $\mathfrak p=(a):b$。可选齐次 $b$：一个见证元各齐次分量在 $A/(a)$ 中的零化理想均包含 $\mathfrak p$，且它们的交为 $\mathfrak p$。若每个都严格包含 $\mathfrak p$，从每个取一个环外于 $\mathfrak p$ 的元素相乘便矛盾。于是 $\mathfrak p=A\cap (a/b)A$ 主生成。利用习题 3(a) 得 $A$ 为唯一分解整环。

对 $Z^a-X^b-Y^c$ 的特例，以 $c,b$ 作为 $X,Y$ 的权，$X^b+Y^c$ 的权次数为 $bc$。它是不可约多项式：将 $Y$ 进赋值延到含根 $\alpha$（$\alpha^b=-Y^c$）的域，则 $v(\alpha)=c/b$，故 $1,\alpha,\ldots,\alpha^{b-1}$ 的赋值落在模 $\mathbf Z$ 的不同陪集中，从而在 $K(Y)$ 上独立。用 Gauss 引理，再由 $\gcd(a,bc)=1$ 应用上述结果。

---
