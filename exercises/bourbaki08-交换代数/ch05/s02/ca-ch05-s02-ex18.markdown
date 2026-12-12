## 题面

**第 18 题** ¶

设 A 是局部整闭整环，K 是它的分式域，m 是它的极大理想，$k = \mathbf{A} / \mathfrak{m}$ 是它的剩余域。设 $\mathbf{K}'$ 是 $\mathbf{K}$ 的次数为 $n$ 的有限代数扩张，$\mathbf{A}'$ 是 $\mathbf{K}'$ 中包含 $\mathbf{A}$ 的子环，它在 $\mathbf{A}$ 上整且以 $\mathbf{K}'$ 为分式域，$\mathfrak{m}_i$（$1 \leqslant i \leqslant r$）是 $\mathbf{A}'$ 的诸极大理想。称理想 $\mathfrak{m}$ 在 $\mathbf{A}'$ 中是非分歧的，如果存在 $(w_i)_{1 \leqslant i \leqslant n}$，它构成 $\mathbf{K}'$ 在 $\mathbf{K}$ 上的一组基，由 $\mathbf{A}'$ 的元素组成，且其判别式 $D_{\mathbf{K}' / \mathbf{K}}(w_1, \ldots, w_n)$（《代数》第九章 §2）属于 $\mathbf{A} - \mathfrak{m}$。

**(a)** 证明：若 $\mathfrak{m}$ 在 $\mathbf{A}'$ 中非分歧，则 $\mathbf{K}'$ 是 $\mathbf{K}$ 的可分扩张，$\mathbf{A}'$ 是 $\mathbf{A}$ 在 $\mathbf{K}'$ 中的整闭包，并且是自由 $\mathbf{A}$ -模，它在 $\mathbf{A}$ 上的任何基都是 $\mathbf{K}'$ 在 $\mathbf{K}$ 上的基；$\mathfrak{mA}'$ 是 $\mathbf{A}'$ 的 Jacobson 根，而 $\mathbf{A}' / \mathfrak{mA}'$ 是 $k$ 上秩为 $n$ 的半单 $k$ -代数，它在 $k$ 上可分，且是诸域 $\mathbf{A}' / \mathfrak{m}_i'$ 的直合成。

**(b)** 设 $d_{i}$ 是 $A'/m_{i}'$ 在 $A/m$ 上的次数的可分部分。证明：若 $k$ 是无限的，则 $\sum_{i=1}^{r} d_{i} \leqslant n$（利用习题 17 (c)）；此外，下列条件等价：

（α）m 在 A' 中非分歧。

$(\beta)$ $\mathbf{A}'$ 是有限生成 A-模，且 $\mathbf{A}' / \mathfrak{mA}'$ 是半单 $k$ -代数并在 $k$ 上可分。

$(\gamma)\sum_{i=1}^{r}d_{i}\leqslant n.$

（为看出 $(\beta)$ 蕴涵 $(\gamma)$，注意，利用第二章 § 3 第 2 节命题 4 的推论 2，A-模 $A'$ 有一个生成系，其元素模 $mA'$ 的剩余类构成 $A'/mA'$ 在 $k$ 上的一组基；由此推出

$$
[ \mathbf {K} ^ {\prime}: \mathbf {K} ] \leqslant [ (\mathbf {A} ^ {\prime} / \mathsf {m A} ^ {\prime}): k ].
$$

为看出 $(\gamma)$ 蕴涵 $(\alpha)$，利用习题 17 (c) 证明：存在 $\mathbf{A}' / \mathfrak{mA}'$ 在 $k$ 上的一组基，由一个元素的诸幂 $\xi^i$（$\xi$ 为该元素，$0 \leqslant i \leqslant n - 1$）组成；若 $x \in \mathbf{A}'$ 是剩余类 $\xi$ 的一个元素，则推出 $\mathrm{D}_{\mathrm{K}' / \mathrm{K}}(1, x, \ldots, x^{n-1})$ 属于 $\mathbf{A} - \mathfrak{m}$。）给出一个例子，其中 $\mathbf{K}'$ 在 $\mathbf{K}, \mathbf{A}' / \mathfrak{mA}' = \mathbf{A} / \mathfrak{m}$ 上可分，而 $\mathbf{A}'$ 不是有限生成 A-模（参见习题 9 (c)）。

**(c)** 把 (b) 的结果推广到 $k$ 为有限的情形（在习题 16 的记号下，证明：若 $n$ 在 $B'$ 中非分歧，则 $m$ 在 $A'$ 中非分歧；利用 $B / n$ 是无限的这一事实，使用习题 16 (c)，从而得到一个元素 $z \in B'$，使得

$$
\mathrm{D} _ {\mathbf {K} ^ {\prime} (\mathbf {X}) / \mathbf {K} (\mathbf {X})} (1, z, \dots , z ^ {n - 1}) \in \mathrm{B} - n;
$$

证明可设 $z$ 是 $\mathbf{A}'[\mathbf{X}]$ 中的一个多项式，并且把上面的判别式表为 $\mathbf{X}$ 的多项式，便得到由 $n$ 个元素 $w_{i}$（$1 \leqslant i \leqslant n$）组成的一个组，属于 $\mathbf{A}'$，使得 $\mathrm{D}_{\mathrm{K}'/\mathrm{K}}(w_1, \ldots, w_n) \in \mathbf{A} - \mathfrak{m}$）。

## 解答

**(a)** 非零判别式说明 $K'/K$ 可分。令 $M=\sum_i Aw_i$，而 $D=(\operatorname{Tr}(w_iw_j))_{ij}$ 的行列式在 $A$ 中可逆。任一在 $A$ 上整的 $u\in K'$，其 $\operatorname{Tr}(uw_i)$ 都在 $A$ 中，因为这些迹整于 $A$ 且属于 $K$。在 $K$ 基 $(w_i)$ 中写 $u=\sum_i a_iw_i$，迹方程及 $D^{-1}\in M_n(A)$ 给出 $a_i\in A$。因此 $M=A'$，且它就是整闭包。任何 $A$ 基经分式域扩张都成 $K'$ 的 $K$ 基。

有限自由代数的乘法迹可与模 $\mathfrak m$ 交换，所以 $R=A'/\mathfrak mA'$ 的迹型非退化，$\dim_k R=n$。若 $x$ 是幂零元，则 $xy$ 对任何 $y$ 都幂零，乘法迹为零，故非退化性迫使 $x=0$。因而 $R$ 是有限个域的积。各有限域因子的迹型也非退化，故这些域均可分。由 $R$ 约化，$\mathfrak mA'$ 就等于 $A'$ 所有极大理想的交（所有极大理想均在 $\mathfrak m$ 上），得到 Jacobson 根与直积分解的断言。

**(b)** 这里等价条件 $(\gamma)$ 应为 $\sum_i d_i=n$；$\le n$ 是无条件的上界。例如 $A=k[[T]]$、$A'=k[[s]]$ 且 $T=s^2$，$k$ 为特征零无限域时，上界为 $1<2$，但 $s^2=0$ 在剩余纤维中给出非零幂零元，故不满足 $(\beta)$。

任一 $R=A'/\mathfrak mA'$ 的元素的极小多项式次数至多为 $n$：取一个提升 $x$，它在 $K$ 上的极小多项式为 $A[T]$ 中次数不超过 $n$ 的首一多项式（由整性及 $A$ 整闭），归约后仍给出此次数的零化多项式。对任意有限个不同的极大理想，用中国剩余定理将 $R$ 映满其剩余域的积。该积中各元素的次数同样至多 $n$。因为 $k$ 无限，习题 17 (c) 迫使所选分量的可分次数之和不超过 $n$。故全部极大理想有限（至多 $n$ 个），各可分次数有限，并有题列上界。

$(\alpha)\Rightarrow(\beta)$ 已由 (a) 证明。若 $(\beta)$ 成立，则 $R$ 为有限个可分域的积，其维数 $\sum_i d_i$。用 Nakayama 引理将其一组基提升为 $A'$ 的生成系，故经分式域扩张有 $n\le\dim_kR$，与上界结合即得等号。反过来若等号成立，$R$ 的约化商是这些剩余域的积（中国剩余定理），且幂等元可模幂零根提升。因此 $R$ 自身分解成对应的有限个准素代数。若某个因子有非零幂零根或剩余域非可分，由习题 17 (c) 的严格不等式会出现次数大于 $n$ 的元素，矛盾。于是 $R$ 是维数为 $n$ 的可分域之积。又由该习题（或对各因子取本原元并逐一平移使极小多项式互素），有元素 $\xi\in R$ 的极小多项式可分且次数为 $n$，从而 $1,\xi,\ldots,\xi^{n-1}$ 成基。取其提升 $x\in A'$，$x$ 的首一极小多项式因归约零化 $\xi$ 而次数恰为 $n$、归约恰是 $\xi$ 的极小多项式。其判别式归约非零，故 $1,x,\ldots,x^{n-1}$ 给出 $(\alpha)$。

最后给出剩余纤维确为 $k$、但整闭包不有限的例子。取无限域 $k=\overline{\mathbb F_p}$、$K=\bigcup_{j\ge0}k(t^{1/p^j})$，$A$ 为 $t$ 阶赋值环。令 $\theta^p-\theta=t^{-1}$、$K'=K(\theta)$。记
$$
s_j=t^{1/p^j},\qquad \theta_j=\theta-\sum_{i=1}^j t^{-1/p^i}.
$$
有 $\theta_j^p-\theta_j=s_j^{-1}$。对 $k(s_j)$ 的 $s_j$ 阶赋值，负阶元素 $u$ 的 $u^p-u$ 的阶是 $p$ 的倍数，非负阶元素则无极点，所以此方程在 $k(s_j)$ 中无根。于是原方程在 $K$ 无根；其根相差 $\mathbb F_p$ 的常数，分裂域的 Galois 群为 $\mathbb F_p$ 的非平凡加法子群，故 $[K':K]=p$ 且可分。

写 $A_j=k[s_j]_{(s_j)}$、$\pi_j=\theta_j^{-1}$。$\pi_j$ 满足关于 $s_j$ 的 Eisenstein 方程
$$
\pi_j^p+s_j\pi_j^{p-1}-s_j=0 .
$$
$A'_j=A_j[\pi_j]$ 是有限局部整环，其模 $s_j$ 的商为 $k[U]/(U^p)$。其极大理想由 $\pi_j$ 生成，因为 $s_j=\pi_j^p/(1-\pi_j^{p-1})$，分母为单位。故 $A'_j$ 是离散赋值环、是 $A_j$ 在 $k(s_j,\theta)$ 内的整闭包，剩余域为 $k$。各 $A'_j$ 随 $j$ 递增，包含为局部包含：最大理想由在 $A_j$ 极大理想上方的唯一素理想决定。于是 $A'=\bigcup_j A'_j$ 是 $A$ 在 $K'$ 中的整闭包（整方程与待检验元素可同放在某一层），是剩余域为 $k$ 的赋值环。将各赋值归一化至 $v(t)=1$，它们相容，且 $v(\pi_j)=1/p^{j+1}$。对 $A'$ 任意正阶元 $b$，取足够大的 $j$ 使 $0<v(s_j)\le v(b)$，则 $b/s_j\in A'$，故 $b\in\mathfrak m A'$。这证明 $\mathfrak m A'$ 就是 $A'$ 的极大理想，因而 $A'/\mathfrak mA'=k$。若 $A'$ 有限于 $A$，Nakayama 引理会使它由 $1$ 生成，与分式域扩张次数 $p>1$ 矛盾。

**(c)** 用习题 16 的 $B,B'$ 引入有理未定元。$B$ 是局部整闭整环，剩余域 $k(X)$ 无限。习题 16 保持总分式域次数 $n$、极大理想及各可分剩余次数，因此在 $B'/B$ 上应用 (b) 给出一般上界。若 $\sum_i d_i=n$，则在 $B'$ 中有 $z$，使 $1,z,\ldots,z^{n-1}$ 的判别式是 $B$ 的单位。写 $z=f(X)/s(X)$，$f\in A'[X]$、$s\in A[X]\setminus\mathfrak m A[X]$；用 $f$ 替换 $z$，判别式只乘以单位的平方幂，故可设 $z=f$。

各 $f^i$ 为 $A'$ 系数多项式，使此判别式属于 $A[X]\setminus\mathfrak m A[X]$。取 $K'$ 的一个正规闭包，在其中的整闭包取位于 $\mathfrak m$ 上的素理想。判别式是各 $K$-嵌入对 $1,f,\ldots,f^{n-1}$ 求值所得行列式的平方；在该素理想模下，此行列式是非零多项式。对各列的 $X$ 系数按多线性展开，至少一组来自各 $f^i$ 的系数 $w_i\in A'$ 的行列式模该素理想非零。它的平方 $D_{K'/K}(w_1,\ldots,w_n)$ 在 $A\setminus\mathfrak m$，故 $\mathfrak m$ 在 $A'$ 中非分歧。其他方向 $(\alpha)\Rightarrow(\beta)\Rightarrow(\gamma)$ 的证明均未用 $k$ 无限，故也适用。

---
