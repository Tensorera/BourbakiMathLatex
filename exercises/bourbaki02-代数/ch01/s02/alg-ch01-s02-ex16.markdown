## 题面

¶ 设 $\top$ 是集合 E 上的一个结合律，E\* 为 E 的可消去元素所成的集合；假设 E\* 非空且每个可消去元素都是中心元素。设 $\mathfrak{F}$ 表示具有以下性质的子集 $\mathbf{X}$ （ $\mathbf{E}$ 的）所成的集合：存在 $y \in \mathrm{E}^*$ 使得 $\delta_y(\mathrm{E}) \subset \mathbf{X}$ 。

(a) 证明 $\mathfrak{F}$ 中两个集合的交集属于 $\mathfrak{F}$ 。

(b) 设 $\Phi$ 为这样的函数 $f$ 所成的集合：定义在 $\mathfrak{F}$ 中一个集合上，取值于

E 且满足：对 $X \in \mathfrak{F}$ ， $f(\mathbf{X})$ 属于 F。设 R 表示 $\Phi$ 的元素 f 与 g 之间的关系：“存在集合 $X \in F$ 使得 f 与 g 在 X 上的限制相同”。证明 R 是一个等价关系；设 $\Psi = \Phi/R$ 为 $\Phi$ 在该关系下的商集。

(c) 设 $f$ 与 $g$ 是 $\Phi$ 的两个元素， $A \in \mathfrak{F}$ 与 $B \in \mathfrak{F}$ 为 $f$ 与 $g$ 分别定义于其上的集合；存在 $X \subset B$ 属于 $\mathfrak{F}$ ，使得 $g(X) \subset A$ ；若 $g_X$ 是 $g$ 在 $X$ 上的限制，证明映射 $f \circ g_X$ 属于 $\Phi$ ，且其类（模 R）仅依赖于 $f$ 与 $g$ 的类（而不依赖于 $X$ ）；这个类称为 $f$ 的类与 $g$ 的类的复合；证明这样在 $\Psi$ 上定义的合成律是结合的且有单位元。

(d) 对所有 $a \in \mathbb{E}$ ，证明左平移 $\gamma_{a}$ 属于 $\Phi$ ；令 $\phi_{a}$ 为其类（模 R）。证明映射 $x \mapsto \phi_{x}$ 是 E 到 $\Psi$ 的一个子幺半群上的同构，且若 $x \in \mathbb{E}^{*}$ ，则 $\phi_{x}$ 在 $\Psi$ 中可逆（考察 $\gamma_{x}$ 的逆映射，证明它属于 $\Phi$ 且其类（模 R）是 $\phi_{x}$ 的逆元）。由此推出第 4 号定理 1 的一个推广。

## 解答

英文原书印刷页 129 的 (b) 使用 $f^{-1}(X)$，即取原像。这里按原书定义 $\Phi$。若用题面中的正像，(c) 的存在性和 (d) 都可能失效。在 $(\mathbb N,+)$ 中，$\mathfrak F$ 是含有某个尾集的集合族。令 $g(n)$ 是 $n>0$ 的因子 $2$ 的指数，并令 $g(0)=0$。任一尾集的像都是 $\mathbb N$，但任一尾集都含奇数，所以没有属于 $\mathfrak F$ 的集合被 $g$ 送入 $\mathbb N\setminus\{0\}$。再如在 $(\mathbb Z,\cdot)$ 中，$\gamma_0(\mathbb Z)=\{0\}$ 不含任何 $y\mathbb Z$（$y\ne0$）。

**(a)** $E^\ast$ 对乘法封闭，因为左、右平移的复合仍分别单射。若 $Ey\subset X$、$Ez\subset Y$，其中 $y,z\in E^\ast$，则 $Eyz\subset X\cap Y$。这是因为 $Eyz\subset Ez$，又由 $yz=zy$ 有 $Eyz\subset Ey$。$\mathfrak F$ 对取超集也封闭，且含 $E$。

**(b)** 对 $f\colon A\to E$（$A\in\mathfrak F$），定义中的原像在 $A$ 内取得。关系 $R$ 自反且对称。若 $f,g$ 在 $X\in\mathfrak F$ 上相同，$g,h$ 在 $Y\in\mathfrak F$ 上相同，则 $f,h$ 在 $X\cap Y\in\mathfrak F$ 上相同，故 $R$ 传递。

**(c)** 取 $X=g^{-1}(A)\in\mathfrak F$。在 $X$ 上，$f\circ g$ 有定义。对任意 $T\in\mathfrak F$，它的原像为 $g^{-1}(f^{-1}(T))\in\mathfrak F$。若改用任意满足题设的定义域 $X'\subseteq B$，则原像相应与 $X'$ 作交，仍在 $\mathfrak F$ 中。两个定义域的交也在 $\mathfrak F$ 中，所以选取定义域不改变等价类。

若 $f,\widetilde f$ 在 $C\in\mathfrak F$ 上相同，而 $g,\widetilde g$ 在 $D\in\mathfrak F$ 上相同，则两种复合在 $D\cap g^{-1}(C)$ 上都有定义并相等。故复合只依赖于两类。对三个映射 $f\colon A\to E$、$g\colon B\to E$、$h\colon C\to E$，两种括号在 $h^{-1}(g^{-1}(A))\in\mathfrak F$ 上都取 $f(g(h(x)))$，故结合。恒等映射的类是单位元。

**(d)** 若 $Ey\subseteq T\in\mathfrak F$，则对 $x\in E$ 有 $a(xy)=(ax)y\in T$，故 $Ey\subseteq\gamma_a^{-1}(T)$。因此 $\gamma_a\in\Phi$。关系 $\gamma_{ab}=\gamma_a\circ\gamma_b$ 给出同态 $a\mapsto\phi_a$。若 $\phi_a=\phi_b$，则 $\gamma_a,\gamma_b$ 在某个 $Ey$（$y\in E^\ast$）上相等。任选 $z\in E^\ast$，代入 $zy\in Ey$ 得 $azy=bzy$，右消去 $zy$ 得 $a=b$。

对 $x\in E^\ast$，$\gamma_x$ 是 $E$ 到 $Ex$ 的双射。令 $h\colon Ex\to E$ 为其逆映射。若 $T$ 包含 $Ey$，则 $h^{-1}(T)=xT$ 包含 $xEy=E(xy)$，故 $h\in\Phi$。$h\circ\gamma_x$ 在 $E$ 上为恒等映射，$\gamma_x\circ h$ 在 $Ex\in\mathfrak F$ 上为恒等映射，因此 $[h]=\phi_x^{-1}$。

由此 $E$ 同构于 $\Psi$ 的一个子半群。若 $E$ 本有单位元，其左平移是恒等映射，所以像是子幺半群。无单位元时不能一般地把像称为子幺半群，例如正整数加法。

为得到定理 1 的推广，取 $\Psi$ 中由 $\phi_a$（$a\in E$）和 $\phi_y^{-1}$（$y\in E^\ast$）生成的子幺半群 $Q$。由于 $y$ 在 $E$ 中是中心元，$\phi_y$ 及其逆与全部 $\phi_a$ 交换。因此 $Q$ 的每个元素都可写为 $\phi_a\phi_y^{-1}$，包括 $1=\phi_y\phi_y^{-1}$ 和 $\phi_a=\phi_{ay}\phi_y^{-1}$。两个这样的分数相等当且仅当 $az=by$，其中另一分数为 $\phi_b\phi_z^{-1}$。这是因为乘以可逆的 $\phi_y\phi_z$ 后，等式化成 $\phi_{az}=\phi_{by}$。

若 $f\colon E\to F$ 是到任一幺半群的同态，且 $f(E^\ast)$ 都可逆，则 $\phi_a\phi_y^{-1}\mapsto f(a)f(y)^{-1}$ 定义良好。上面的等价条件在 $F$ 中仍可交叉相乘，因为 $f(y),f(z)$ 与 $f(E)$ 交换。乘积公式 $(a/y)(b/z)=(ab)/(yz)$ 说明它是保单位元同态。它延拓 $f$，且生成元的像被 $f$ 唯一确定。

---
