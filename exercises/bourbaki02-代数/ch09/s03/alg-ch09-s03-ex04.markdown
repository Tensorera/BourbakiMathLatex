## 题面

¶ a) 设 A 是一个环（交换或不交换），σ 是 A 的一个自同构，使得存在可逆元素 γ ∈ A 满足 γ^σ = γ，且对一切 ξ ∈ A 有 ξ^σ² = γξγ^-1。设 B 是具有两个元素的基 (e₁, e₂) 的左 A-模；证明：在 B 中取下式作为乘法，便在 B 上定义了一个环结构

$$
(\xi e _ {1} + \eta e _ {2}) (\xi^ {\prime} e _ {1} + \eta^ {\prime} e _ {2}) = (\xi \xi^ {\prime} + \eta \eta^ {\prime \sigma} \gamma) e _ {1} + (\eta \xi^ {\prime \sigma} + \xi \eta^ {\prime}) e _ {2}.
$$

对这个环结构，$e_1$ 是单位元（与 A 的单位元 1 视为同一）；若令 $e_2 = \rho$，则 $\rho^2 = \gamma$ 且 $\rho\xi = \xi^\sigma\rho$（对一切 $\xi \in A$）。此外，B 是一个右 A-模，1 与 $\rho$ 组成它的基。若 A 是一个体，则 B 是体的必要充分条件是 $\gamma$ 不是形如 $\lambda^\sigma\lambda$（其中 $\lambda \in A$）的元素。（参见第 VIII 章，§ 12，习题 8。）

b) 设 J 是 A 的一个对合反自同构。假设存在可逆元素 $\delta\in\mathsf{A}$ 满足下列条件：

$$
\delta^ {J} = \delta , \quad \delta^ {\sigma} \delta = \gamma \gamma^ {J}, \quad (\xi^ {J}) ^ {\sigma} = \delta (\xi^ {\sigma}) ^ {J} \delta^ {- 1} \quad \text { for   all } \quad \xi \in A.\tag{1}
$$

证明：这时可把 J 扩张为 B 的一个对合反自同构（仍记作 J），办法是令

$$
(\xi + \eta \rho) ^ {J} = \xi^ {J} + \gamma^ {- 1} \delta^ {\sigma} (\eta^ {J}) ^ {\sigma} \rho .\tag{2}
$$

此外，若 A 与 B 都是体，且 $\sigma$ 不是内自同构，证明条件 (1) 是使 J 可扩张为 B 的对合反自同构的必要条件（令 $\rho^{J} = \alpha + \beta\rho$，其中 $\alpha, \beta$ 属于 A，证明必有 $\alpha = 0$，其法是写出条件 $(\rho\xi)^{J} = \xi^{J}\rho^{J}$（对一切 $\xi \in A$））。

c) 假设条件 (1) 成立，且对合反自同构 J 已由 (2) 扩张到 B 上。设 F 是一个单式 B-模，E 是把 F 的标量环限制到 A 而得到的单式 A-模；映射 $j: x \to \rho x$ 于是是 E 到其自身上的一个半线性双射，它关于 A 的自同构 $\sigma$，且满足 $j^{2}(x) = \gamma x$。设 $\Phi$ 是 F 上的一个埃尔米特型（关于 J）；对 $x \in E$、$y \in E$，令 $\Phi(x, y) = \Phi_{1}(x, y) + \Phi_{2}(x, y)\rho$，其中 $\Phi_{1}(x, y) \in A$、$\Phi_{2}(x, y) \in A$。证明 $\Phi_{1}$ 是 E 上的一个埃尔米特型（关于 J），且满足

$$
\Phi_ {1} (j (x), j (y)) = (\Phi_ {1} (x, y)) ^ {\sigma} \delta ;
$$

我们有 $\Phi_{2}(x,y)=\Phi_{1}(x,j(y))\delta^{-1}$，$\Phi_{2}$ 是 E 上关于反自同构（一般非对合）$\xi\to(\xi^{\mathrm{J}})^{\sigma}$ 的半双线性型，且满足

$$
\Phi_ {2} (j (x), j (y)) = (\Phi_ {2} (x, y)) ^ {\sigma} \delta^ {\sigma}
$$

and

$$
\Phi_ {2} (y, x) = \gamma^ {\mathrm{J}} \delta^ {- 1} ((\Phi_ {2} (x, y)) ^ {\mathrm{J}}) ^ {\sigma}.
$$

逆命题。要使 $\Phi$ 非退化，必须且只需 $\Phi_{1}$ 或 $\Phi_{2}$ 非退化。B 是交换环 K 上对应于 K 的元素对 $(\alpha, \beta)$（其中 $\beta$ 可逆）的四元数代数、A 是 B 的子代数 K + Ku、J 与 $\sigma$ 是映射 $\xi \to \bar{\xi}$（第 II 章，§ 7，第 8 小节）的特殊情形。

d) 设 u 是 A-模 E 的一个自同构。要使 u 是 B-模 F 的保持型 $\Phi$ 不变的自同构，必须且只需 u 满足下列三个条件中的任意两个：

$1^{\circ} u$ 保持 $\Phi_{1}$ 不变；

$2^{o} u$ 保持 $\Phi_{2}$ 不变；

$3^{o} u$ 与 $j$ 交换。

## 解答

**a)** 在歪多项式环 $A[T;\sigma]$（$Ta=\sigma(a)T$）中，$T^2-\gamma$ 与 $T$ 交换，并满足 $(T^2-\gamma)a=\sigma^2(a)(T^2-\gamma)$。因 $\sigma$ 可逆，所生成理想为双边。用首一多项式除去最高次，可知商中每个元素唯一写作 $\xi+\eta\rho$，其中 $\rho$ 为 $T$ 的像（非零倍数的次数至少 $2$）。展开乘积得题给公式，故结合性与单位律来自商环。又 $\eta\rho=\rho\sigma^{-1}(\eta)$，所以 $1,\rho$ 也是右基。

若 $A$ 为体且 $\gamma=\sigma(\lambda)\lambda$，则 $(T+\sigma(\lambda))(T-\lambda)=T^2-\gamma$，故商有零因子。反过来，若商中两个非零元素的积为零，二者的代表都必须恰为一次（非零常数可逆）。将右因子首项系数吸收入左因子，可取右因子为 $T-\lambda$，再从左因子外提首项系数。两个首一一次式的积必须是 $T^2-\gamma$，比较系数得左因子 $T+\sigma(\lambda)$ 和 $\gamma=\sigma(\lambda)\lambda$。无零因子时，非零元的左右乘法在有限维的对应侧 $A$-空间上单射，因而满射，所以它可逆。

**b)** 令 $q=\rho^{-1}\delta=\gamma^{-1}\delta^\sigma\rho$。要把 $J$ 反向扩张且送 $\rho$ 到 $q$，只须检验定义关系。$(\rho a)^J$ 所需的等式 $a^J q=q(\sigma(a))^J$，左乘 $\rho$ 后就是 (1) 中的最后一式。又
$$
q^2=\rho^{-2}\delta^\sigma\delta=\gamma^J.
$$
因此存在相应反同态，并有 $q^J=\delta^J q^{-1}=\rho$，所以是对合反自同构。计算 $(\eta\rho)^J=q\eta^J$ 即给出 (2)。

反过来设扩张存在且 $A,B$ 为体。写 $\rho^J=\alpha+\beta\rho$，在 $a^J\rho^J=\rho^J(\sigma(a))^J$ 中比较常数项。若 $\alpha\ne0$，$a^J\alpha=\alpha(\sigma(a))^J$ 会使 $\sigma$ 为内自同构，故 $\alpha=0$。置 $\delta=\rho\rho^J\in A^\times$，由对合得 $\delta^J=\delta$。再由 $\rho^J=\rho^{-1}\delta$ 的平方及上述反向关系，依次得到 (1) 的第二、第三式。

**c)** 法文原题的模条件为含幺。$j$ 是左乘 $\rho$，故 $j(ax)=\sigma(a)j(x)$、$j^2=\gamma$，且可逆。写 $a=\Phi_1(x,y)$、$b=\Phi_2(x,y)$。从 $A$ 的标量规则和 (2) 比较系数，$\Phi_1$ 为 Hermite 型，$\Phi_2$ 的第二槽扭曲为 $\sigma\circ J$，且
$$
\Phi_2(y,x)=\gamma^J\delta^{-1}\bigl(\Phi_2(x,y)^J\bigr)^\sigma,
$$
这里用了 $\gamma^{-1}\delta^\sigma=\gamma^J\delta^{-1}$。又
$$
\rho(a+b\rho)q=a^\sigma\delta+b^\sigma\delta^\sigma\rho,
\qquad (a+b\rho)q=b\delta+a q .
$$
第一式比较 $\Phi(jx,jy)$ 给出两条协变式，第二式比较 $\Phi(x,jy)$ 的常数项给出 $\Phi_2(x,y)=\Phi_1(x,jy)\delta^{-1}$。

逆向取满足协变式的 $A$-Hermite 型 $h=\Phi_1$，定义 $b=g(x,y)=h(x,jy)\delta^{-1}$。则 $h(jx,jy)=h(x,y)^\sigma\delta$，故 $g(jx,y)=h(x,y)^\sigma$。利用 $j^{-1}y=\gamma^{-1}jy$ 及 (1)，还得
$$
h(jx,y)=h(x,j^{-1}y)^\sigma\delta=g(x,y)^\sigma\gamma .
$$
例如第二等式用到 $(\gamma^J)^\sigma=\delta\gamma^J\delta^{-1}$ 及 $\delta^\sigma\delta=\gamma\gamma^J$。于是 $h+g\rho$ 对第一槽的 $\rho$ 作用线性；对 $A$ 线性显然。再由
$$
g(y,x)=h(jx,y)^J\delta^{-1}
=\gamma^J\delta^{-1}(g(x,y)^J)^\sigma
$$
可知它满足 Hermite 对称性，这也给出右槽的半线性。反过来从满足题设两式及半线性的 $g=\Phi_2$ 出发，令 $h(x,y)=g(x,j^{-1}y)\delta$。由 (1) 得 $h$ 的右扭曲为 $J$，由 $g$ 的协变式得到 $h(jx,jy)=h(x,y)^\sigma\delta$ 及 $h(jx,y)=g(x,y)^\sigma\gamma$。$g$ 的对称关系于是给出
$h(y,jx)=g(y,x)\delta=\gamma^J(g(x,y)^\sigma)^J=h(jx,y)^J$，由 $j$ 满射即知 $h$ 为 Hermite 型。因 $j$ 与 $\delta$ 可逆，$h,g$ 在第一槽有同一根空间，而在第二槽的根空间经 $j$ 对应；$h+g\rho$ 的根空间与 $h$ 的相同。因此三种非退化性等价。

对题给四元数代数，取 $\rho=v$，$\gamma=\beta$，$A=K+Ku$，$\sigma,J|_A$ 皆为共轭。采用四元数标准共轭 $\rho^J=-\rho$ 时 $\delta=-\beta$；代入上式，得到 $h(jx,jy)=-\beta\,\overline{h(x,y)}$，而 $g$ 为 $A$-双线性且 $g(y,x)=-g(x,y)$，在对角上还可直接由 $J(\Phi(x,x))=\Phi(x,x)$ 读出相应条件。

**d)** 只要 $u$ 与 $j$ 交换，由 $g(x,y)=h(x,jy)\delta^{-1}$ 可知保持 $h$ 与保持 $g$ 等价；此时 $u$ 正是 $B$-线性的，保持两系数等价于保持 $\Phi$。若 $u$ 保持 $h,g$，则 $h(ux,ju(y))=h(ux,uj(y))$ 对所有 $x,y$ 成立，所以在 $h$ 非退化时 $ju=uj$。任取其中两项的完整断言需要这一非退化性。反例为 $A=\mathbb R,\ B=\mathbb C,\ \rho=i,\ \sigma=1,\ \gamma=-1,\ \delta=1,\ F=B$，取零型。$u$ 为复共轭，保持两个零系数而不与左乘 $i$ 交换。

---
