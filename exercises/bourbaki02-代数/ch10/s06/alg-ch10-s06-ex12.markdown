## 题面

设G是一个群。称一个 $\mathbf{Z}^{(G)}$ -模M是余诱导的（相应地，诱导的），如果存在一个Z-模A使得M同构于 $\operatorname{Hom}_{\mathbf{Z}}(\mathbf{Z}^{(G)}, \mathbf{A})$ （相应地， $\mathbf{Z}^{(G)} \otimes_{\mathbf{Z}} \mathbf{A}$ ）。

a) 每一个 $\mathbf{Z}^{(G)}$ -模都同构于一个余诱导模的子模，并且同构于一个诱导模的商模。

b) 设 M 为一个 $\mathbf{Z}^{(G)}$ -模。证明以下条件是等价的：

α) M 是某个余诱导模的直和项。

β) M 关于 Z 是内射的（第170页习题19）。

γ) 存在 M 上的 G-平均（第I卷，第136页，习题8），即一个 $\mathbf{Z}^{(G)}$ -同态

$m: \mathbf{C}^{1}(\mathbf{G}, \mathbf{M}) \to \mathbf{M}$ （$\mathbf{C}^{1}(\mathbf{G}, \mathbf{M})$ 上的 G-模结构由 $(gf)(x) = gf(g^{-1}x)$ （对 $g \in \mathbf{G}, x \in \mathbf{M}$ ）定义）使得如果 $f_{x}$ 是取值为 $x \in \mathbf{M}$ 的常值函数，则有 $m(f_{x}) = x$ 。

c) 证明以下条件是等价的：

α) M 是某个诱导模的直和项。

β) M 相对于 Z 是投射的（习题19，第170页）。

$\gamma)$ 存在一个 $\mathbf{Z}$ -自同态 $\rho$ （定义在 $\mathbf{M}$ 上），使得对每一个 $x \in \mathbf{M}$ ，族 $(\rho(g^{-1} x))_{g \in G}$ 具有有限支撑，并且有 $x = \sum g\rho(g^{-1} x)$ 。

d) 设 M 是一个内射（相应地，投射） $\mathbf{Z}^{(G)}$ -模，相对于 $\mathbf{Z}$ 。证明 $\mathrm{H}^q (\mathbf{G},\mathbf{M}) = 0$ （相应地， $\mathrm{H}_q(\mathrm{G},\mathrm{M}) = 0$ ）对每个 $q\geqslant 1$ 成立。

e) 若 G 是有限的，证明诱导模与余诱导模（分别相对于 Z 的投射模与内射模）的概念是一致的。

## 解答

置 $A=\mathbb Z[G]$。相对于 $\mathbb Z$ 的投射、内射性质只要求对在阿贝尔群上分裂的短正合列作提升、延拓。

**(a)** 有自然的 $G$-线性满射 $A\otimes_{\mathbb Z}M\to M$，$g\otimes x\mapsto gx$，其阿贝尔群截面为 $x\mapsto1\otimes x$。也有 $G$-线性单射 $M\to\operatorname{Hom}_{\mathbb Z}(A,M)$，送 $x$ 至 $g\mapsto gx$，求值于 $1$ 是其阿贝尔群收缩。

**(b)** 余诱导模相对于 $\mathbb Z$ 内射，因为它与限制标量伴随，且所有考察的列在 $\mathbb Z$ 上分裂，故其直因子亦如此。反之相对内射性将 (a) 的嵌入 $G$-线性分裂。把余诱导模的函数写作 $\varphi(x)=x f(x^{-1})$（$x\in G$），则右平移作用变成题给的对角作用，(a) 的嵌入变成常值函数。收缩恰是题给的平均。

**(c)** 诱导模相对于 $\mathbb Z$ 投射，是限制函子的左伴随；其直因子仍如此，而相对投射性使 (a) 的满射 $G$-线性分裂。对任一这样的截面 $s$，记 $\rho(x)$ 为 $s(x)$ 的单位元坐标，等变性给出 $g$ 坐标为 $\rho(g^{-1}x)$。这些坐标有有限支撑，且满射应用到 $s(x)$ 恰给出题给等式。反过来，按这个式子定义 $s(x)=\sum_g g\otimes\rho(g^{-1}x)$，则有限支撑保证良定义、换元给出等变性，且它是截面。

**(d)** 把标准投射分解限制到 $\mathbb Z$ 后，它分裂并分解平凡模 $\mathbb Z$。由伴随，余诱导系数的上同调复形成为对这个限制分解取 $\operatorname{Hom}_{\mathbb Z}(-,U)$，正次数无同调。诱导系数的同调复形同样化成与 $U$ 在 $\mathbb Z$ 上张量，正次数无同调。直因子继承消失性质。

**(e)** 若 $G$ 有限，$g\otimes u$ 对应于仅在 $g^{-1}$ 取值 $u$ 的函数，给出 $A\otimes_{\mathbb Z}U\simeq\operatorname{Hom}_{\mathbb Z}(A,U)$；左平移和右平移的作用按该式相符。取直因子后用 (b)、(c)，得到相对内射与相对投射的等价。

---
