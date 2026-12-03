## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

对每个非零实数 t，我们记 $s(t) = t/|t|$，并置 $s(0) = 0$（符号函数）。

若 E 是一个拓扑向量空间，$(x_{h})_{h\in\mathbf{Z}}$ 是 E 的元素的一个族，我们称通项为 $x_{h}$ 的级数在 E 中对称收敛到 $x\in E$，如果序列 $(s_{n})_{n\geqslant1}$（由

$$
s _ {n} = \sum_ {- n \leqslant h \leqslant n} x _ {h}
$$

所定义）在 E 中收敛到 $x$。

局部紧拓扑空间 X 上的概率测度是总质量为 1 的正测度。我们用 $\mathcal{P}(\mathrm{X})$ 表示 X 上概率测度所成的集合。

除另有说明外，G 表示一个局部紧交换拓扑群。

设 H 是一个可数离散群，不必交换。a) 群 H 是顺从的（EVT，IV，第 73 页，习题 4）当且仅当存在 H 的有限子集的一个递增序列 $(\mathrm{F_N})_{\mathrm{N}}$，使得对每个 $x \in \mathrm{H}$，有

$$
\lim _ {N \to + \infty} \frac {1}{\operatorname{Card} (F _ {N})} \operatorname{Card} ((F _ {N} - x F _ {N}) \cup (x F _ {N} - F _ {N})) = 0
$$

（“Følner 序列”）。若 H 交换，则它是顺从的。

**b)** 设 G 是一个紧交换群。取定有限子集的一个序列 $(\mathrm{F}_{\mathrm{N}})_{\mathrm{N}\geqslant1}$（离散群 $\widehat{G}$ 的，如 a) 中那样），并用 $\varphi_{N}$ 表示 $F_{N}$ 的特征函数。置

$$
\psi_ {\mathrm{N}} = \frac {1}{\operatorname{Card} \left(\mathrm{F} _ {\mathrm{N}}\right)} \varphi_ {\mathrm{N}} * \widetilde {\varphi} _ {\mathrm{N}}.
$$

函数 $\psi_{N}$ 具有有限支集，它满足 $0 \leqslant \psi_{N} \leqslant 1$，且

$$
\lim _ {\mathrm{N} \to + \infty} \psi_ {\mathrm{N}} (\chi) = 1
$$

（对所有 $\chi\in\widehat{\mathbf{G}}$）。

**c)** 设 $\mu_{\mathrm{N}}$ 是 G 上的以连续映射

$$
\sum_ {\chi \in \widehat {\mathrm{G}}} \psi_ {\mathrm{N}} (\chi) \chi .
$$

测度序列 $(\mu_{\mathrm{N}})_{\mathrm{N}\geqslant1}$ 收敛到 $\varepsilon_{e}$（在 $\mathcal{M}^{1}(\mathrm{G})$ 中，赋以在 $\mathcal{C}(\mathrm{G})$ 中紧收敛的拓扑）。（应用 INT，VIII，§2，第 7 节，引理 4。）

**d)** 设 $f\in \mathcal{C}(\mathrm{G})$。于是我们有

$$
f = \lim _ {N \to \infty} \sum_ {\chi \in \widehat {G}} \psi_ {N} (\chi) \mathcal {F} (f) (\chi) \chi
$$

（在 $\mathcal{C}(\mathrm{G})$ 中）。

**e)** 把 Fejér 定理（II，第 242 页命题 23）作为这一命题的特殊情形重新得出。

## 解答

**(a)** 若有 Følner 序列，对 $u\in\ell^\infty(H)$ 定义 $m_N(u)=|F_N|^{-1}\sum_{x\in F_N}u(x)$。取弱星聚点，得到正归一泛函。左平移改变 $m_N(u)$ 至多 $\|u\|_\infty|sF_N\triangle F_N|/|F_N|$，故极限左不变。

反过来设有左不变均值。对给定有限 $S\subset H$，集合
$$
\{(s\cdot p-p)_{s\in S}:p\ge0,\ \sum_xp(x)=1,\ p\text{ 有限支集}\}
$$
的范数闭包含 $0$。否则在有限直和 $\bigoplus_{s\in S}\ell^1(H)$ 中分离该凸集和 $0$，并对点质量 $p=\delta_x$ 代入，得到有界实函数 $u_s$ 使 $\sum_s[u_s(sx)-u_s(x)]$ 有一致正下界，与左不变均值矛盾。因此可使 $\sum_s\|s\cdot p-p\|_1<\eta$。令 $F_t=\{x:p(x)>t\}$，则 $\int |F_t|dt=1$，且 $\int\sum_s|sF_t\triangle F_t|dt<\eta$，故有非空 $F_t$ 使 $\sum_s|sF_t\triangle F_t|<\eta|F_t|$。

若 $H$ 无限，可取此有限集的任意多个两两不交的右平移，其并保持同样的左误差界，且可任意大。再将预先指定的有限集加入，所增加的误差至多 $2$ 倍该有限集大小（每个 $s$），故可同时要求 Følner 集包含此前选出的集与更多被枚举元素。依次对穷尽 $H$ 的有限 $S_N$ 取误差 $1/N$，即得递增序列。有限群直接取 $H$。若 $H$ 交换，每个有限 $S$ 生成的子群为 $\mathbb Z^d$ 与有限群的积，取长方盒与整个有限因子即可使这些有限平移的相对边界趋零，故有左不变均值。

**(b)** 有
$$
\psi_N(\chi)=\frac{|F_N\cap\chi F_N|}{|F_N|}
=1-\frac{|F_N\triangle\chi F_N|}{2|F_N|}.
$$
其支集包含于有限集 $F_NF_N^{-1}$，所需界和点态极限立得。题中的序列以 $\widehat G$ 可数（或已有所需序列）为前提：不可数时，有限支集的序列不可能在每点趋一。对任意 $\widehat G$，用有限 $S$ 和误差作指标得到相应 Følner 网，同样的证明适用。

**(c)** 对以归一化 Haar 测度为基底所给的密度，有恒等式
$$
K_N(x)=\sum_\chi\psi_N(\chi)\chi(x)
=\frac1{|F_N|}\left|\sum_{\chi\in F_N}\chi(x)\right|^2.
$$
由正交性 $\mu_N=K_N\,dx$ 为概率测度。对每个特征标，其积分趋于特征标在 $e$ 的值。特征标的线性组合由 Stone–Weierstrass 在 $C(G)$ 中稠密，因此对任意连续函数也收敛。又各泛函范数一致有界，借助 $C(G)$ 任何紧集上的有限一致范数网，积分收敛在该紧集上一致，得到题给拓扑。

**(d)** 显示的有限和正是 $\mu_N*f$。由于 $x\mapsto(y\mapsto f(xy^{-1}))$ 从紧群 $G$ 到 $C(G)$ 连续，其像紧，由 (c)，对该族的积分一致趋于在 $e$ 处取值，即一致趋于 $f$。

**(e)** 取 $G=\mathbb T$、$F_N=\{0,\ldots,N-1\}\subset\mathbb Z$，则 $\psi_N(h)=(1-|h|/N)_+$，$K_N$ 即 Fejér 核。(d) 给 Fejér 平均的一致收敛。

---
