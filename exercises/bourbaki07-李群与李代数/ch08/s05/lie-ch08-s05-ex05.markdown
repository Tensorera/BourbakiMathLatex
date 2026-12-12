## 题面

**第 5 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

a) 令 $a \in \operatorname{Aut}(\mathfrak{g})$，令 $\mathfrak{n}$ 为 $a - 1$ 的幂零空间。证明下列条件等价：

**(i)** $\operatorname{Ker}(a - 1)$ 是 $\mathfrak{g}$ 的嘉当子代数。

**(ii)** $\mathfrak{n}$ 是 $\mathfrak{g}$ 的嘉当子代数，且 $a\in \mathrm{Aut}_0(\mathfrak{g})$。

**(iii)** $\dim\mathfrak{n}=\operatorname{rk}(\mathfrak{g})$，且 $a\in\operatorname{Aut}_{0}(\mathfrak{g})$。

**b)** 从现在起假设 k 是代数闭的。设 V 是向量空间，R 是 V 中的根系，$T_{Q}$ 是群 $\operatorname{Hom}(Q(R), k^{*})$，n 是一个 $\geq 1$ 的整数，而 $T_{n}$ 是 $T_{Q}$ 的子群，由阶整除 n 的元素组成。~设 $\zeta$ 是本原 $n$ 次单位根，属于 $k$。对于所有 $H \in \mathrm{P}(\mathrm{R}^{\vee})$，令 $\psi(H)$ 为 $\gamma \mapsto \zeta^{\gamma(H)}$ 所表示的 $\mathrm{T}_{\mathrm{Q}}$ 中元素。映射 $\psi$ 是从 $\mathrm{P}(\mathrm{R}^{\vee})$ 到 $\mathrm{T}_n$ 的同态，其核为 $n\mathrm{P}(\mathrm{R}^{\vee})$。令 $t \in \mathrm{T}_n$，令 $\mathrm{C}$ 为 $\mathrm{P}(\mathrm{R}^{\vee}) \otimes \mathbf{R}$ 中的一个单房。存在 $w \in \mathrm{W}(\mathrm{R})$ 和 $H \in \mathrm{P}(\mathrm{R}^{\vee})$，使得 $\frac{1}{n} H \in \overline{\mathrm{C}}$ 且 $\psi(wH) = t$。（使用第VI章§2第1节。）

**c)** 令 $\mathfrak{h}$ 为 $\mathfrak{g}$ 的嘉当子代数，令 $\mathbb{R}$ 为 $(\mathfrak{g},\mathfrak{h})$ 的根系。令 $n,\zeta ,\psi$ 如 $b$ ) 中，令 $f$ 如第2节中。令 $H\in \mathrm{P}(\mathrm{R}^{\vee})$。在 $\mathfrak{g}$ 中，$f(\psi (H))$ 不变的元素集合为 $\mathfrak{h}\oplus \sum_{\alpha \in \mathbb{R}'}\mathfrak{g}^\alpha$，其中 $\mathbb{R}'$ 是由 $\alpha \in \mathbb{R}$ 且满足 $\alpha (H)\in n\mathbf{Z}$ 的元素组成的集合；并且 $f(\psi (H))$ 满足 $a$ ) 中的条件，当且仅当 $\frac{1}{n} H$ 属于一个单房。

$d$ ) 从现在起假设 $\mathfrak{g}$ 是单的。令 $\mathfrak{h}$ 和 $\mathbb{R}$ 如 $c$ ) 中，令 $(\alpha_{1},\ldots ,\alpha_{l})$ 为 $\mathbb{R}$ 的一个基，令 $h$ 为 $\mathbb{R}$ 的 Coxeter 数，令 $\zeta$ 为本原 $h$ 次单位根，属于 $k$，并令 $H$ 为 $\mathfrak{h}$ 中满足 $\alpha_{i}(H) = 1$（$i = 1,\dots,l$）的元素。证明下列性质：

**(i)** 同态 $\gamma \mapsto \zeta^{\gamma (H)}$ 从 Q(R) 到 $k^{*}$ 定义了 $\operatorname {Aut}(\mathfrak{g},\mathfrak{h})$ 中的一个元素，该元素满足 $a$ ) 中的条件，且阶为 $h$。（使用 $c$ )、第VI章§2的命题5和第VI章§1的命题31。）

**(ii)** $\mathfrak{g}$ 的每个有限阶自同构都满足 $a$ ) 中的条件，且其阶 $\geq h$。

**(iii)** $\mathfrak{g}$ 的阶为 $h$ 且满足 $a$ ) 中条件的自同构在 $\mathrm{Aut}_e(\mathfrak{g})$ 中构成一个共轭类。（使用第3节的命题5。）

**e)** 令 $\mathfrak{h}$ 和 $\mathrm{R}$ 如 $c$ ) 中，令 $w$ 为 $\mathrm{W(R)}$ 中的 Coxeter 变换。令 $s \in \operatorname{Aut}(\mathfrak{g}, \mathfrak{h})$ 满足 $\varepsilon(s) = w$。证明 $s$ 满足 $a$ ) 中的条件，且阶为 $h$。（使用第VI章§1的命题33、第V章§6第2节和第VII章§4的命题9。）

$f)$ 若 $s \in \operatorname{Aut}(\mathfrak{g})$，则下列条件等价：

**(i)** $s$ 满足 $a$ ) 中的条件，且阶为 $h$；

**(ii)** 存在一个 $\mathfrak{h}$，它是 $\mathfrak{g}$ 的在 $s$ 下稳定的嘉当子代数，使得 $s|\mathfrak{h}$ 是 $(\mathfrak{g},\mathfrak{h})$ 的 Weyl 群中的 Coxeter 变换。（使用 $d$ ) 和 $e$ )。）

$g$ ) $d$ ) (i) 中的自同构的特征多项式为

$$
\mathrm{A} (\mathrm{T}) = (\mathrm{T} - 1) ^ {l} \prod_ {\alpha \in \mathrm{R}} (\mathrm{T} - \zeta^ {\alpha (H)}).
$$

自同构 $s$ 在 $e$ ) 中的特征多项式为

$$
\mathrm{B} (\mathrm{T}) = \left(\mathrm{T} ^ {h} - 1\right) ^ {l} \prod_ {i = 1} ^ {l} \left(\mathrm{T} - \zeta^ {m _ {i}}\right) \quad \left(m _ {i} \text { being   the   exponents   of } \mathrm{R}\right).
$$

（使用第VI章§1第11节的命题33 (iv)。）由关系 $\mathrm{A(T)} = \mathrm{B(T)}$ 推出，对于所有 $j \geq 1$，满足该条件的 $i$（即 $m_i \geq j$）的个数等于满足条件 $\alpha\in R_{+}$ 且 $\alpha(H)=j$ 的元素个数；从而重新得到第VI章§4的习题6 c) 的结果。$^{12}$

## 解答

**a)** 全部条件可扩到代数闭包检验。若固定子代数为 Cartan，则 $a$ 逐点固定它，必为相应环面中的根标量作用 $f(t)$。它半单，广义固定空间与固定空间一致，又属 $\operatorname{Aut}_0$，故 (i)⇒(ii)⇒(iii)。

反向设 (iii)，在伴随半单代数群中作乘法 Jordan 分解 $a=a_s a_u$。$a_s$ 可共轭进极大环面，其固定李代数含相应 Cartan $\mathfrak h$。因为 $a_u$ 幺幂且与 $a_s$ 交换，$a-1$ 的广义零空间正是 $a_s$ 的固定空间。由维数恰为秩，它就是 $\mathfrak h$。于是 $a_u$ 保持 $\mathfrak h$，在其根系上的作用为一（有限阶图作用且幺幂）；故 $a_u$ 逐点固定 $\mathfrak h$，落在环面中。环面没有非平凡幺幂元，所以 $a=a_s$，实际固定代数也是 $\mathfrak h$，得 (i)。

**b)** $P(R^\vee)=\operatorname{Hom}(Q(R),\mathbf Z)$。用本原单位根把 $\mathbf Z/n$ 与 $\mu_n$ 等同，逐基元取指数，故 $\psi$ 满射且核为 $nP(R^\vee)$。给定 $t=\psi(H_0)$，用仿射 Weyl 群把 $H_0/n$ 送入选定单房的闭包。仿射变换由有限 Weyl 元及余根格平移组成，乘回 $n$ 后平移落在 $nP(R^\vee)$。将有限 Weyl 元移到另一边，即得 $H/n\in\overline C,\ \psi(wH)=t$。

**c)** 在根线上的特征值为 $\zeta^{\alpha(H)}$，Cartan 上为一，所以给出题述固定代数。它为 Cartan 当且仅当无根满足 $\alpha(H)\in n\mathbf Z$，即 $H/n$ 不落入任何仿射反射超平面，等价于在某个开单房中。

**d)** 记最高根 $\theta=\sum n_i\alpha_i$，且 $\sum n_i=h-1$。在基本单房内部的条件为 $\alpha_i(x)>0$、$\theta(x)<1$。取各 $\alpha_i(H)=1$ 则 $H/h$ 在其内部，而且简单根标量为本原 $h$ 次单位根，故阶恰 $h$，证 (i)。(ii) 原文缺少“满足 a) 条件”的限定，恒等元立即否定字面命题。对任何满足 a) 的有限阶元，a) 给它共轭于环面。若其阶为 $n$，以 b)、c) 把参数放进基本开单房，则各 $\alpha_i(H)$ 为正整数、$\sum n_i\alpha_i(H)<n$，故 $n\ge h$。若 $n=h$，这些整数全为 $1$，于是 Weyl 元把参数送到 (i) 的参数。代数闭域上 $\operatorname{Aut}_e=\operatorname{Aut}_0$，所有所用 Weyl 搬运均可在其中实现，故 (iii) 的共轭类唯一。

**e)** 在 Cartan 上，Coxeter 变换无特征值 $1$，且在根集上的每个轨道长为 $h$，共有 $\ell$ 个。$s$ 因 Weyl 标签在 $W$ 中而属 $\operatorname{Aut}_0=\operatorname{Aut}_e$。在一个根轨道的 $h$ 条根线上，$s$ 是循环带标量的矩阵，特征多项式 $T^h-c$（$c$ 为环行标量之积），特征值 $1$ 的重数至多一。第 VII 章 §4 命题 9 给广义固定空间的维数至少为秩 $\ell$。于是每个轨道都必须贡献一，即 $c=1$ 全部成立。故 $s^h=1$，而 Cartan 上已具阶 $h$，且广义固定空间维数恰 $\ell$，由 a) 得正则。

**f)** (ii)⇒(i) 是 e)。反向先在任一固定模型 Cartan 中选一个 Coxeter 变换的提升，由 e) 及 d)(iii)，它与题给 $s$ 共轭。把其稳定 Cartan 随共轭运输，即得 (ii)。

**g)** 对主环面元直接在根分解取特征值给 $A(T)$。对提升，每个根轨道块由 e) 给 $T^h-1$，而 Cartan 上的特征值为 $\zeta^{m_i}$，故给 $B(T)$。由共轭二式相等。若记 $a_j$ 为高度 $j$ 的正根数，单从这个相等比较 $\zeta^j$ 的重数，得到的是
$$
a_j+a_{h-j}=\ell+\#\{i:m_i=j\}\quad(1\le j<h).
$$
因为正、负根的高度在指数中只读到模 $h$，这个式子本身不能区分两项。可用原题所引 Kostant 的主 $\mathfrak{sl}_2$ 定理恢复逐高度结论：主三元组的半单元是 $2H$，其伴随模分解为 $\bigoplus_i V(2m_i)$。其特征值 $2j$ 的重数，一方面就是 $a_j$，另一方面每个 $m_i\ge j$ 的分量恰贡献一。因此 $a_j=\#\{i:m_i\ge j\}$。对 $j$ 求生成函数即为第 VI 章的公式。 [Kostant，《The principal three-dimensional subgroup and the Betti numbers of a complex simple Lie group》](https://doi.org/10.2307/1970103)

---
