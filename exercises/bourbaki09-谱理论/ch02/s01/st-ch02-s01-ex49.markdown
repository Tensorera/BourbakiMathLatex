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

设 $k$ 是特征为 $p$、基数为 $q$ 的有限域。我们给 $k$ 赋以计数测度，并用 $\widehat{f}$ 表示函数 $f: k \to \mathbf{C}$ 的逆 Fourier 变换。

**a)** 设 $\chi$ 是 $k^{*}$ 的一个非平凡特征标。我们延拓 $\chi$ 到 $k$，置 $\chi(0) = 0$。证明 $|\widehat{\chi}(\psi)| = \sqrt{q}$（对所有 $\psi \in \widehat{k}$（满足 $\psi \neq 1$））。（“Gauss 和”。）

**b)** 设 $d \mid q - 1$ 是整数。证明对每个特征标 $\psi \neq 1$（$k$ 的），有

$$
\left| \sum_ {x \in k} \psi (x ^ {d}) \right| \leqslant (d - 1) \sqrt {q},
$$

当 d = 2 时取等号。

**c)** 设 $\chi_{1}$ 与 $\chi_{2}$ 是 $k^{*}$ 的非平凡特征标，如问题 a) 中那样用 0 延拓到 k。我们置

$$
\mathrm{J} \left(\chi_ {1}, \chi_ {2}\right) = \sum_ {x \in k} \chi_ {1} (x) \chi_ {2} (1 - x)
$$

（“Jacobi 和”）。若 $\chi_1\chi_2\neq 1$，则对每个特征标 $\psi \neq 1$（$k$ 的），有

$$
\mathrm{J} (\chi_ {1}, \chi_ {2}) = \frac {\widehat {\chi} _ {1} (\psi) \widehat {\chi} _ {2} (\psi)}{\widehat {\chi_ {1} \chi_ {2}} (\psi)}, \qquad | \mathrm{J} (\chi_ {1}, \chi_ {2}) | = \sqrt {q}.
$$

**d)** 假设 p 是模 4 同余于 1 的素数。存在整数 a 与 b 使得 $a^{2} + b^{2} = p$（“Fermat 二平方定理”）。（对 $F_{p}^{*}$ 的适当选取的阶的特征标考察一个 Jacobi 和。）

**e)** 假设 p 是奇素数。设 $\lambda \in \widehat{k}^{*}$ 是唯一的 2 阶特征标（“Legendre 特征”）。设 $\chi$ 是 $k^{*}$ 的一个非平凡特征标，并置 $\eta = \chi^{2}$。证明对 k 的每个特征标 $\psi \neq 1$，我们有

$$
\widehat {\eta} (\psi) \widehat {\lambda} (\psi) = \chi (4) \widehat {\chi} (\psi) \widehat {\chi \lambda} (\psi)
$$

（“Hasse–Davenport 公式”）。

**f)** 假设 p 是奇数。设 $N_{p}$ 是 $(x,y)\in\mathbf{F}_{p}\times\mathbf{F}_{p}$ 中满足 $y^{2}=x^{4}+1$ 者的个数。我们有

$$
\left| \mathrm{N} _ {p} - p \right| \leqslant 2 \sqrt {p}.
$$

（当 $p$ 模 4 同余于 3 时，证明 $\mathrm{N}_p = p$；否则，验证 $\mathrm{N}_p - p = -\sum_x \lambda(x^4 + 1)$，其中 $\lambda$ 是模 $p$ 的 Legendre 特征，并用 Jacobi 和表示这个和。）

**g)** 把这些公式与 Γ 函数所满足的公式相比较（FVR，VII）。

## 解答

记 $G(\chi)=\widehat\chi(\psi)=\sum_{x\ne0}\chi(x)\psi(x)$，平凡乘法特征也在零点取 $0$。固定非平凡加法特征 $\psi$，则 $G(1)=-1$。

**(a)** 在 $|G(\chi)|^2$ 的双重和中令 $x=uy$，得到
$$
|G(\chi)|^2=\sum_{u\ne0}\chi(u)\sum_{y\ne0}\psi((u-1)y).
$$
内和在 $u=1$ 时为 $q-1$，其余时为 $-1$。因 $\sum_{u\ne0}\chi(u)=0$，结果为 $q$。

**(b)** $k^\times$ 为循环群，非零元素 $u$ 的 $d$ 次根数为 $\sum_{\chi^d=1}\chi(u)$。加上 $x=0$ 的项后，平凡特征的和与之抵消，余下 $d-1$ 个 Gauss 和，用 (a) 得界。$d=2$ 只余一个和，因此取等。

**(c)** 展开两个 Gauss 和之积，按 $s=x+y$ 分类。$s=0$ 的项和为零，因为 $\chi_1\chi_2$ 非平凡；对 $s\ne0$，令 $x=st$、$y=s(1-t)$，得到 $G(\chi_1)G(\chi_2)=G(\chi_1\chi_2)J(\chi_1,\chi_2)$。用 (a) 得结论。

**(d)** 在 $\mathbb F_p^\times$ 取四阶特征 $\chi$。$J(\chi,\chi)$ 是 Gaussian 整数，因为每个加数属于 $\{0,1,-1,i,-i\}$，且 $\chi^2\ne1$。由 (c)，其模平方为 $p$，所以写成 $a+ib$ 即得二平方表示。

**(e)** 若 $\chi\ne\lambda$，则 $\chi^2,\chi\lambda$ 均非平凡。令 $t=2x-1$ 得
$$
J(\chi,\chi)=\overline{\chi(4)}\sum_t\chi(1-t^2)
=\overline{\chi(4)}J(\chi,\lambda).
$$
第二个等号按 $u=t^2$ 分组，利用根数 $1+\lambda(u)$ 及 $\sum_u\chi(1-u)=0$。将两个 Jacobi 和代入 (c)，消去非零的 $G(\chi)$，得到题式。若 $\chi=\lambda$，两边都为 $-G(\lambda)$，因为 $\lambda(4)=1$。

**(f)** 每个 $x$ 有 $1+\lambda(x^4+1)$ 个对应的 $y$，故
$N_p-p=\sum_x\lambda(x^4+1)$，题提示的负号不符。若 $p\equiv3\pmod4$，四次幂与平方的值分布相同，故该和为 $\sum_x\lambda(x^2+1)=-1$，因为 $(y-x)(y+x)=1$ 有 $p-1$ 个有序解。若 $p\equiv1\pmod4$，取四阶 $\chi$ 并按非零 $u=x^4$ 分类，根数为 $1+\chi(u)+\lambda(u)+\bar\chi(u)$。来自 $x=0$ 及平凡特征的贡献相消；$\lambda$ 项为 $\lambda(-1)J(\lambda,\lambda)=-1$，因为代 $v=t/(1-t)$ 将 $J(\lambda,\lambda)$ 变为 $\sum_{v\ne-1}\lambda(v)=-\lambda(-1)$。余下两项共轭，故
$$
N_p-p=-1+2\operatorname{Re}[\chi(-1)J(\chi,\lambda)].
$$
因此正确的居中界是 $|N_p-(p-1)|\le2\sqrt p$。题面 $|N_p-p|\le2\sqrt p$ 也存在反例：在 $\mathbb F_{29}$ 中，非零四次幂为 $1,7,16,20,23,24,25$。这些值加一后，只有 $23+1$ 与 $24+1$ 为平方，每项各对应四个 $x$，所以 $N_{29}=2+2\cdot8=18$，差 $11>2\sqrt{29}$。

**(g)** (c) 的 Jacobi 和是有限域中 Beta 积分与 Gamma 商关系
$B(a,b)=\Gamma(a)\Gamma(b)/\Gamma(a+b)$ 的对应物。证明中按 $s=x+y$ 分组对应于该积分证明中的变量 $s=x+y,\ t=x/(x+y)$。公式 (e) 是 Gamma 倍增公式
$\Gamma(z)\Gamma(z+1/2)=2^{1-2z}\sqrt\pi\,\Gamma(2z)$ 的有限域对应：特征平方对应参数加倍，乘二次特征对应参数加半，因子 $\chi(4)$ 对应变量重标给出的二的幂。

---
