## 题面

**第 12 题** ¶

设 A 为整环，K 为其分式域。证明下列性质彼此等价：

$(\alpha)$ 对 A 的每个素理想 $\mathfrak{p}$，局部环 $A_{\mathfrak{p}}$ 都是赋值环。

(β) 对 A 的每个极大理想 m，局部环 $A_{m}$ 都是赋值环。

A 中每个有限生成理$\neq0$想  都是可逆的（因而有限$\neq0$生成分式理想  构成一个群）。

(δ) 每个无挠有限生成 A-模都是投射模。

(ε) 对所有 $x \in \mathbf{K}$，分式理想 $\mathbf{A} + \mathbf{A}x$ 都是可逆的。

(ζ) 对所有 $x \neq 0$ 的 $\mathbf{K}$ 中元素，存在 $y \in \mathbf{K}$，使 $y \equiv 0 \pmod{1}$、$y \equiv 0 \pmod{x}$ 且 $y \equiv 1 \pmod{1 - x}$。

$(\eta)$ 若 A 的理想有限族为 $(a_{i})$，则同余方程组 $x \equiv c_{i} \pmod{a_{i}}$ 有解的充要条件是对每一对指标 i、j 都有 $c_{i} \equiv c_{j} \pmod{(a_{i} + a_{j})}$（“中国剩余定理”）。

(θ) 若 $a, b, c$ 是三个 $A$ 的理想，则 $a \cap (b + c) = a \cap b + a \cap c$。

**(ι)** (ι) 若 $a, b, c$ 是三个 $A$ 的理想，则 $a + (b \cap c) = (a + b) \cap (a + c)$。

**(κ)** (κ) A 是整闭的，且 A 的每个有限生成理想都是除性的。

(λ) A 是整闭的，并且对属于 $z \neq 0$$\mathbf{K}$) A $x, y$$\mathbf{A}$) A$z = x + yz^2$ 是整闭的，并且对属于  的 ，存在属于  的 ，使 。

(μ) A 是整闭的，并且若 a、b、c 是三个有限生成分式理想 $\neq0$，关系 ab = ac 蕴含 b = c。

**(v)** 对每个有限生成 A-模 M，M 的挠子模是 M 的直和因子。

(σ) 每个满足 A ⊂ B ⊂ K 的环 B 都是整闭整环。

于是称 A 为 Prüfer 整环（或 Prüferian 整环）。

（证明 $(\alpha)$、$(\beta)$、$(\gamma)$ 和 $(\delta)$ 的等价性，使用第二章 § 5 第 2 节定理 1 和第 6 节定理 4。为证明 $(\varepsilon)$ 蕴含 $(\gamma)$，使用整环中三个分式理想之间的恒等式 $(a + b)(b + c)(c + a) = (a + b + c)(ab + bc + ca)$。为证明 $(\zeta)$ 蕴含 $(\eta)$，对 $a_i$ 的个数作归纳。$(\eta)$、$(\theta)$ 和 $(\iota)$ 的等价性已在代数第六章 § 1 习题 25 中证明。证明 $(\lambda)$ 蕴含 $(\varepsilon)$：注意 $(\lambda)$ 蕴含关系

$$
x (\mathbf {A} + \mathbf {A} z) \subset z (\mathbf {A} + \mathbf {A} z),
$$

使用§ 1 的习题 6 (b)，并注意

$$
(\mathbf {A} + \mathbf {A} z) (\mathbf {A} y + \mathbf {A} x / z) = \mathbf {A}.
$$

证明 $(\mu)$ 蕴含 $(\lambda)$，注意恒有

$$
z (\mathrm{A} + \mathrm{Az}) \subset (\mathrm{A} + \mathrm{Az} ^ {2}) (\mathrm{A} + \mathrm{Az}).
$$

证明 $(\kappa)$$(\lambda)$ 蕴含 ，注意每个分式$A t$$A$$A z^2$明  $A z$蕴$(\nu)$$(\gamma)$ 蕴含 ，注意每个分式主理$\mathfrak{a} \neq 0$$A$明  蕴含 $c \in \mathfrak{a}(A: \mathfrak{a})$，注意每个$\mathfrak{b} = c \mathfrak{a}$$(\sigma)$$(\beta)$ 蕴含 ，注$A$意每$z \in K - A$$z^{-1} \in A$蕴含 ，注意每个分$z \in A[z^2]$式主理想  都包含  和 ，也包含 。为证明  蕴含 ，对非零有限生成整理想  的 ，取非零元素 ，并对理想  应用第一节习题 32。为证明  蕴含 ，将问题化为  是局部环的情形，取 ，证明 ，注意该假设蕴含 。

## 解答

以 $(\gamma)$ 表示每个非零有限生成理想可逆，以 $(\nu)$ 表示有限生成模的挠子模为直和因子。题面 $(\lambda)$ 的方程是：对 $z\in K^\times$，有 $u,v\in A$ 使 $z=u+v z^2$。下面建立各等价。

**局部条件、可逆性与投射性。** $(\alpha)\Rightarrow(\beta)$ 显然；任一 $\mathfrak p$ 在某极大理想 $\mathfrak m$ 下，$A_{\mathfrak p}$ 又是 $A_{\mathfrak m}$ 的局部化，而赋值环的任意局部化仍是赋值环，故反向成立。若 $(\beta)$ 成立，有限生成理想 $I\ne0$ 在各 $A_{\mathfrak m}$ 中由一个元生成，且有限生成性使
$(A:I)_{\mathfrak m}=A_{\mathfrak m}:I_{\mathfrak m}$。故 $I(A:I)$ 在每处局部化都为单位理想，全局亦然，得 $(\gamma)$。后者推出 $(\varepsilon)$（对分式理想先清分母）。反之 $(\varepsilon)$ 使每个局部环 $R=A_{\mathfrak m}$ 的 $R+Rz$ 可逆，故主。若 $R+Rz=Rw$，写 $1=wa,z=wb$，则 $(a,b)=R$，至少一个为单位，从而 $z\in R$ 或 $z^{-1}\in R$，即 $(\beta)$。此处 $z=0$ 无需考虑。

若 $(\gamma)$ 成立，有限生成无挠模可嵌入 $K^r$。取一个非零坐标像，所得有限生成分式理想可逆，因而投射，故该投影分裂。核是有限生成无挠模，秩少一，归纳证明整个模投射，得到 $(\delta)$。反之非零有限生成理想在 $(\delta)$ 下为秩一投射模，从而局部自由秩一，依上面的局部乘逆判据可逆。

**同余条件与格律。** $(\beta)$ 推出 $(\zeta)$：在每个 $R=A_{\mathfrak m}$，若 $z\in R$ 就取 $y=z$；若 $z\notin R$，则 $z^{-1}$ 在极大理想中，故 $z^{-1}-1$ 是单位，因而 $(1-z)R$ 含 $1$，可取 $y=0$。这正是局部地有
$1\in(R\cap Rz)+(1-z)R$，而有限交与和均与局部化交换，故全局也有 $1\in(A\cap Az)+(1-z)A$，给出满足的 $y$。反过来在 $R=A_{\mathfrak m}$ 中使用 $(\zeta)$，写 $y\in R$、$y=zb$、$1-y=c(1-z)$。若 $c$ 可逆，则 $z\in R$；若 $c$ 在极大理想内，则 $z(b-c)=1-c$ 为单位，故 $z^{-1}\in R$。所以 $(\beta)$ 成立。

赋值环的理想全序，因而在每个极大局部环上 $(\theta),(\iota)$ 都成立，逐极大局部检验给出全局。反过来 $(\theta)$ 亦可传给每个 $R=A_{\mathfrak m}$。对非零 $x,y$ 且 $x+y\ne0$，取 $I=(x),J=(y),L=(x+y)$，则
$I=(I\cap J)+(I\cap L)$。在局部环内主理想 $I$ 的两个真子理想都包含于 $\mathfrak m R I$，不能和为 $I$，故 $x\in(y)$ 或 $x\in(x+y)$。后一种写 $x=d(x+y)$、$y=(1-d)(x+y)$，两系数有一个是单位，仍得 $(x),(y)$ 可比。因此 $R$ 为赋值环，即 $(\beta)$。

两个分配律等价（一般格的分配律，或用一个律展开另一个等式的右边）。由 $(\iota)$，两两相容的同余方程可逐个求解：若 $x_0$ 已解决前 $n-1$ 个，则
$$
x_0-c_n\in\bigcap_{i<n}(\mathfrak a_i+\mathfrak a_n)
=\left(\bigcap_{i<n}\mathfrak a_i\right)+\mathfrak a_n.
$$
用交中的元素调节 $x_0$ 即得到解。反向若有 $(\eta)$，任取 $x\in(\mathfrak a+\mathfrak b)\cap(\mathfrak a+\mathfrak c)$，对 $\mathfrak a,\mathfrak b,\mathfrak c$ 分别取同余类 $x,0,0$；一个解给出 $x\in\mathfrak a+(\mathfrak b\cap\mathfrak c)$，即 $(\iota)$。

**整闭、除性的条件。** $(\gamma)$ 情形 $A$ 是各赋值局部环的交，故整闭，且可逆理想都除性，得 $(\kappa)$。若有 $(\kappa)$，有限生成分式理想 $J=A+Az^2$ 也除性。对任一包含 $J$ 的主分式理想 $At$，有 $1/t,z^2/t\in A$，所以 $(z/t)^2\in A$，由整闭性有 $z/t\in A$。故 $z$ 属于所有这些 $At$，因而属于 $J$，得 $(\lambda)$。若 $z=u+vz^2$，令 $I=A+Az$。因 $uI\subset zI$，$(u/z)I\subset I$，由有限忠实模及整闭性得 $u/z\in A$。于是 $I(Av+A(u/z))$ 的各生成乘积都在 $A$ 中，且 $zv+u/z=1$ 在此积中，故它等于 $A$。这证明 $(\lambda)\Rightarrow(\varepsilon)$。$(\gamma)$ 又给出有限生成分式理想可消去，故有 $(\mu)$。反向设 $(\mu)$，用 $zI\subset JI$，得 $(J+Az)I=JI$。消去 $I$ 得 $z\in J$，即 $(\lambda)$。

**挠子模与上环。** 由 $(\delta)$，有限生成模除以挠子模后的商仍有限生成、无挠、投射，故短正合列分裂，得到 $(\nu)$。若有 $(\nu)$，对非零有限生成整理想 $\mathfrak a$ 取 $0\ne c\in \mathfrak a(A:\mathfrak a)$，将第 1 节习题 32 用于 $c\mathfrak a$ 的一组非零生成向量，得
$$
A=\mathfrak a(A:\mathfrak a)+c\widetilde{\mathfrak a}.
$$
而 $c\widetilde{\mathfrak a}\subseteq cA\subseteq\mathfrak a(A:\mathfrak a)$，故后者为 $A$，即 $(\gamma)$。

最后在 $(\alpha)$ 下，任一上环 $B$ 的极大局部环 $B_{\mathfrak n}$ 包含 $A_{\mathfrak n\cap A}$，后者为赋值环，因此 $B_{\mathfrak n}$ 也为赋值环（任一个分式或其逆已在较小环中）。所以 $B$ 整闭，得 $(\sigma)$。反过来 $(\sigma)$ 可先局部化到任意 $A_{\mathfrak m}$，因为它的每个上环也是 $A$ 的上环。设 $A$ 局部，若有 $z,z^{-1}\notin A$，则第 V 章 §2 习题 14 (b) 给出 $A[z]\to k[T]$ 把 $z$ 送到 $T$（$A$ 在 $K$ 中整闭）。然而 $z$ 整于 $A[z^2]$，由 $(\sigma)$ 有 $z\in A[z^2]$；在该映射下将得到 $T$ 是 $T^2$ 的多项式，矛盾。故 $A$ 为赋值环，得到 $(\beta)$。综上全部条件等价。

---
