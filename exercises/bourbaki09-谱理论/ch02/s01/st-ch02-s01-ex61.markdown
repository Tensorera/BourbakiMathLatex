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

设 $r \geqslant 1$ 为整数。设 $A = (a_{i,j})$ 为一个 $(r, r)$ 型的整系数对称正定矩阵，并设 $N \geqslant 1$ 为使得矩阵 $A^* = NA^{-1}$ 也有整系数的整数。我们用 Q（相应地，$\widetilde{Q}$）表示与 A（相应地，与 $A^{-1}$）相伴的整二次型，也就是说，$Q(x) = {}^t xAx$ 对所有 $x \in \mathbf{Z}^r$ 成立。我们用 $(a, b) \mapsto \langle a|b \rangle_A$ 表示与 A 相伴的双线性型，于是 $\langle a|b \rangle_A = {}^t aAb$。

我们用 H 表示由复数 z（满足 $\mathcal{I}(z)>0$）组成的集合。它是 C 的一个开子集。我们用 log: $H\to C$ 表示对数的主值分支在 H 上的限制（FVR，III，第 10 页）。设 $k\in N$ 为奇整数。对 $z\in H$，我们记 $z^{k}=\exp(k\log(z))$。

**a)** 群 $\mathrm{SL}_2(\mathbf{Z})$ 按下式传递地作用于 $\mathbf{H}$：

$$
\left( \begin{array}{c c} a & b \\ c & d \end{array} \right) \cdot z = \frac {a z + b}{c z + d}, \qquad \left( \begin{array}{c c} a & b \\ c & d \end{array} \right) \in \mathrm{SL} _ {2} (\mathbf {Z})
$$

（参看 TA，I，第 150 页，练习 5）。

**b)** 对每个复数 $z \in \mathbf{H}$ 以及每个 $x \in \mathbf{Z}^r$，级数

$$
\sum_{\substack{m\in \mathbf{Z}^{r}\\ m\equiv x\bmod \mathrm{N}}}\exp (i\pi \mathrm{Q}(m)z)
$$

绝对收敛且在紧集上一致收敛。

我们用 $\theta_{\mathrm{A}}(z;x)$ 或 $\theta_{\mathrm{Q}}(z;x)$ 表示这个级数的和（“与 Q 相伴的 θ 函数”）。它是 $\mathbf{H}$ 上的一个全纯函数。

**c)** 对每个 $y \in \mathbf{Z}^r$，有

$$
\sum_ {m \in {\bf Z} ^ {r}} \exp (i \pi Q (m + y) z) = \frac {1}{\sqrt {\det (A)}} \Bigl (\frac {i}{z} \Bigr) ^ {r / 2} \sum_ {m \in {\bf Z} ^ {r}} \exp \Bigl (- i \pi \frac {\widetilde {Q} (m)}{z} + m \cdot y \Bigr),
$$

（应用 Poisson 公式与练习 1。）

**d)** 我们用 H 表示 $(\mathbf{Z}/\mathrm{NZ})^{r}$ 的由元素 $\alpha\in(\mathbf{Z}/\mathrm{NZ})^{r}$（满足 $A\alpha=0$，在 Z/NZ 中）组成的子群。群 H 的基数为 det(A)。H 的每个特征标都具有如下形式

$$
\psi_ {\beta} (\alpha) = \exp \Bigl (2 i \pi \frac {\langle \alpha | \beta \rangle_ {\mathrm{A}}}{\mathrm{N} ^ {2}} \Bigr),
$$

其中 $\beta\in\mathrm{H}$。

**e)** 对每个 $\alpha \in \mathrm{H}$ 与 $z\in \mathbf{H}$，有 $\theta_{\mathrm{Q}}(z + 2;\alpha) = \exp \bigl (\frac{2i\pi\mathrm{Q}(\alpha)}{\mathrm{N}^2}\bigr)\theta_{\mathrm{Q}}(z;\alpha)$。

**f)** 对每个 $\alpha \in \mathrm{H}$ 与 $z\in \mathbf{H}$，有

$$
\theta_ {\mathrm{Q}} \Bigl (- \frac {1}{z}; \alpha \Bigr) = \frac {1}{\sqrt {\det (\mathrm{A})}} (- i z) ^ {r / 2} \sum_ {\beta \in \mathrm{H}} \psi_ {\beta} (\alpha) \theta_ {\mathrm{Q}} (z; \beta).
$$

$g)$ 设 $g = \begin{pmatrix} a & b \\ c & d \end{pmatrix} \in \mathrm{SL}_2(\mathbf{Z})$ 满足 $c \neq 0$、$d > 0$ 且 $b \equiv c \equiv 0 \mod 2$。对 $\alpha \in \mathrm{H}$ 与 $z \in \mathbf{H}$，有

$$
\theta_ {\mathrm{Q}} (g \cdot z; \alpha) = \frac {1}{d ^ {r / 2} \det (\mathrm{A})} (c z + d) ^ {r / 2} \sum_ {\beta \in \mathrm{H}} \Phi (\alpha , \beta) \theta_ {\mathrm{Q}} (z; \beta),
$$

其中

$$
\Phi (\alpha ,\beta) = \sum_{\gamma \in \mathrm{H}}\psi_{\gamma}(\alpha)\Bigl (\sum_{\substack{\delta \text{mod.} d\mathrm{N}\\ \delta \equiv \alpha \text{mod.}\mathrm{N}}}\exp \Bigl (\frac{i\pi}{d\mathrm{N}^{2}} (b\mathrm{Q}(\delta) + 2\langle \gamma |\delta \rangle_{\mathrm{A}} - c\mathrm{Q}(\gamma))\Bigr)\Bigr)
$$

（先考虑 $\theta_{\mathrm{Q}}(\widetilde{g} \cdot z; \alpha)$，其中 $\widetilde{g} = g\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$。注意公式 $d\widetilde{g} \cdot z = b - (dz - c)^{-1}$ 并应用上一问题；注意 $\Phi(\alpha, \beta)$ 只依赖于 $\beta$ 模 N 的值。）

**h)** 再设 $c \equiv 0 \mod. 2\mathrm{N}$。则

$$
\theta_ {\mathrm{Q}} (g \cdot z; x) = \frac {\tau}{d ^ {r / 2}} (c z + d) ^ {k} \theta_ {\mathrm{Q}} (z; a \alpha),
$$

其中

$$
\tau = \sum_{\substack{\delta \text{mod.} d\mathrm{N}\\ \delta \equiv x\text{mod.}\mathrm{N}}}\exp \Bigl (\frac{i\pi b\mathrm{Q}(\delta)}{d\mathrm{N}^{2}}\Bigr).
$$

**i)** 再设 $d$ 为奇数。我们有 $\tau = \exp \left(\frac{i\pi abQ(\alpha)}{N^2}\right)\tau_Q(c;d)$，其中

$$
\tau_ {\mathrm{Q}} (c, d) = \sum_ {x \in (\mathbf {Z} / d \mathbf {Z}) ^ {r}} e \left(- \frac {i \pi c \mathrm{Q} (x)}{d}\right)
$$

（“Gauss 和”。）

**j)** 设 $d = p_{1} \cdots p_{k}$，其中 $p_{1}, \ldots, p_{k}$ 为素数。我们置

$$
\left(\frac {n}{d}\right) = \prod_ {i = 1} ^ {k} \ell_ {p _ {i}} (n)
$$

其中，对每个奇素数 $p$，我们用 $\ell_p$ 表示 $(\mathbf{Z}/p\mathbf{Z})^*$ 的唯一的 2 阶特征标，它被延拓到 $\mathbf{Z}/p\mathbf{Z}$（通过置 $\ell_p(0) = 0$；“Jacobi 符号”）。若 $d$ 与 $2c\det(\mathrm{A})$ 互素，则

$$
\tau_ {\mathrm{Q}} (c, d) = \Big (\frac {\det (\mathrm{A})}{d} \Big) \Big (\overline {{\varepsilon}} _ {d} \Big (\frac {2 c}{d} \Big) \sqrt {d} \Big) ^ {r},
$$

其中

$$
\varepsilon_ {d} = \left\{ \begin{array}{l l} 1 & \text { if } d \equiv 1 \bmod . 4 \\ i & \text { if } d \equiv - 1 \bmod . 4. \end{array} \right.
$$

（将二次型对角化并利用上一练习。）

$k)$ 若 $g$ 模 4N 与单位矩阵同余，则

$$
\theta_ {\mathrm{Q}} (g \cdot z; \alpha) = \left(\frac {2 c}{d}\right) ^ {r} (c z + d) ^ {k} \theta_ {\mathrm{Q}} (z; \alpha).
$$

$^{*}$ 这意味着映射 $z \mapsto \theta_{q}(z; \alpha)$ 是一个权为 r/2、水平为 4N 的全纯模形式。（FM，编写中。）$^{*}$

## 解答

记 $L=\mathbf Z^r$、$B(s,t)=s^{\mathsf t}At$、$Q(t)=B(t,t)$，并设 $L^*=A^{-1}L$。$A^{-1}$ 所给二次型 $\widetilde Q$ 一般只有有理系数。为区分两处同名的 $H$，以 $\mathbb H$ 记上半平面，以 $D=L^*/L$ 记 d) 的有限群。对 $u\in D$ 使用归一化
$$
\Theta_u(z)=\sum_{x\in u+L}e^{i\pi z Q(x)}.
$$
若 $\alpha\in(\mathbf Z/N\mathbf Z)^r$ 且 $A\alpha\equiv0\pmod N$，则 $u=\alpha/N\bmod L$；题面 b) 定义的函数满足 $\theta_Q(z;\alpha)=\Theta_u(N^2z)$。e)–k) 的变换在此归一化下陈述，另有个别系数和指标需校正。

**a)** 分母在 $\mathbb H$ 内非零，且 $\operatorname{Im}(gz)=\operatorname{Im}(z)/|cz+d|^2$，矩阵乘法对应分式线性变换的复合，所以确为作用。它不传递：$\operatorname{Im}(g i)=1/(c^2+d^2)\le1$，故 $2i$ 不在 $i$ 的轨道中。换为 $\mathrm{SL}_2(\mathbf R)$ 就有传递性，因为 $\begin{pmatrix}\sqrt y&x/\sqrt y\\0&1/\sqrt y\end{pmatrix}$ 把 $i$ 送到 $x+iy$。

**b)** 若 $z$ 在紧集 $K\subset\mathbb H$ 中，则 $\operatorname{Im}z\ge\eta>0$；正定性给出 $Q(m)\ge c\|m\|^2$。各项的模由 $e^{-\pi c\eta\|m\|^2}$ 控制，其在 $L$ 上可和，故绝对、紧一致收敛且和全纯。

**c)** 对任意 $y\in\mathbf R^r$，Poisson 求和给出
$$
\sum_{m\in L}e^{i\pi z Q(m+y)}
=\frac{(-iz)^{-r/2}}{\sqrt{\det A}}\sum_{\xi\in L}
 e^{-i\pi\widetilde Q(\xi)/z+2\pi i\,\xi\cdot y}.
$$
事实上，高斯的 Fourier 变换在 $z=it$、$t>0$ 时由实正定矩阵平方根换元和一维高斯积分得出，再对 $z$ 全纯延拓；平移 $m\mapsto m+y$ 给出相位 $e^{2\pi i\,\xi\cdot y}$。这解释了题面漏掉的 $2\pi i$。若将末项按题面读成实数 $\xi\cdot y$，取 $z=i$、非零整向量 $y$，右端按 $\xi$ 与 $-\xi$ 配对后严格大于 $y=0$ 时的值，而左端不变。

**d)** 映射 $\alpha\mapsto\alpha/N$ 将题面的有限群同构到 $D$，因为 $N L^*\subset L$。又 $A$ 诱导 $D\simeq L/AL$，故 $|D|=\det A$。配对 $\psi_v(u)=e^{2\pi i B(u,v)}$ 在两个变量模 $L$ 意义下定义良好。若 $\psi_v$ 平凡，则对每个 $m\in L$ 有 $B(A^{-1}m,v)=m\cdot v\in\mathbf Z$，即 $v\in L$。因此 $D\to\widehat D$ 单射，两边等势，故是同构。

**e)** 若 $x\in u+L$，则 $Q(x)-Q(u)\in\mathbf Z$，因为 $B(u,L)\subset\mathbf Z$。故 $\Theta_u(z+2)=e^{2\pi iQ(u)}\Theta_u(z)$。等价地，b) 的 $\theta_Q$ 的自变量须移 $2/N^2$；其移 $2$ 本来就是周期。取 $A=(2),N=2,\alpha=1$，题面原式的相位为 $-1$，而 $\theta_Q(i;1)>0$，所以原式不成立。

**f)** 在 c) 令 $y=u$、自变量为 $-1/z$，再将 $\xi$ 改写为 $A v$，$v\in L^*$。以 $v\bmod L$ 分组后得
$$
\Theta_u(-1/z)=\frac{(-iz)^{r/2}}{\sqrt{\det A}}\sum_{v\in D}\psi_v(u)\Theta_v(z).
$$
对应于 b) 的原定义，左边为 $\theta_Q(-1/(N^4z);\alpha)$ 时，右边的因子为 $(-iN^2z)^{r/2}$，其余 $\Theta_v$ 换成 $\theta_Q(z;\beta)$。

**g)** 写 $w=-1/z$，则 $gz=b/d-1/[d(dw-c)]$。按 $x\bmod dL$ 把 $u+L$ 分组；在每一组中 $e^{i\pi b Q(x)/d}$ 为常数，因为 $b$ 偶且 $u\in L^*$。对组内的其余高斯项用 c)，格距 $d$ 带来 $d^{-r}$。将对偶指标改写为 $v\in L^*$，相位与高斯的乘积写作
$$
e^{i\pi wQ(v)}
\exp\!\left(\frac{i\pi}{d}\,[bQ(x)+2B(v,x)-cQ(v)]\right).
$$
令 $W(u,v)$ 为后面的指数在 $x\in(u+L)/dL$ 上的和。$v$ 换成 $v+h$（$h\in L$）时，同时置 $x\mapsto x+ch$；方括号增量为 $ad(2B(x,h)+cQ(h))$，使指数不变。因而 $W$ 只依赖 $v\bmod L$，Poisson 后得到
$$
\Theta_u(gz)=\frac{[-i(dw-c)/d]^{r/2}}{\sqrt{\det A}}
 \sum_{v\in D}W(u,v)\Theta_v(w).
$$
利用 f) 代入，两个非零因子 $-i(dw-c)$、$-iz$ 都在右半平面，乘积为 $cz+d$，其主辐角等于两辐角之和。因此
$$
\Theta_u(gz)=\frac{(cz+d)^{r/2}}{d^{r/2}\det A}
 \sum_{t\in D}\Phi(u,t)\Theta_t(z),\qquad
\Phi(u,t)=\sum_{v\in D}\psi_v(t)W(u,v).
$$
这里 $\psi_v$ 的自变量是输出指标 $t$，即题面记号中的 $\beta$，而写成 $\alpha$ 会消去对 $\beta$ 的依赖。用 $x=\delta/N,\ v=\gamma/N$ 展开 $W$，即题面内和。

**h)** 若 $2N\mid c$，则 $cv\in L$、$cQ(v)\in2\mathbf Z$。在 $W$ 中将 $x$ 换为 $x+cv$，上式方括号变成 $bQ(x)+ad[2B(x,v)+cQ(v)]$。故
$$
W(u,v)=\tau\psi_v(au),\qquad
\tau=\sum_{x\in(u+L)/dL}e^{i\pi bQ(x)/d}.
$$
特征标正交性使 g) 的和只保留 $t=-au$，且 $\Theta_{-au}=\Theta_{au}$。于是
$$
\Theta_u(gz)=d^{-r/2}\tau(cz+d)^{r/2}\Theta_{au}(z).
$$
题面权指数应为 $r/2$；$x$ 与 $\alpha$ 应指同一个剩余类。

**i)** 因 $ad-bc=1$、$2N\mid c$，有 $ad u\in u+L$；又 $c$ 模 $d$ 可逆，故 $x=ad u+cy$、$y\in L/dL$ 遍历求和域。展开给出
$$
\frac{bQ(x)}d=a^2bd\,Q(u)+2abc B(u,y)+(ac-c/d)Q(y).
$$
第一项与 $abQ(u)$ 差 $ab^2cQ(u)\in2\mathbf Z$，第二项及 $acQ(y)$ 在 $2\mathbf Z$。故 $\tau=e^{i\pi abQ(u)}\tau_Q(c,d)$，其中
$$
\tau_Q(c,d)=\sum_{y\in L/dL}e^{-i\pi c Q(y)/d}.
$$

**j)** 设 $d$ 奇且 $(d,2c\det A)=1$。对每个 $p^m\mid d$，模 $p^m$ 的二次型可以对角化成单位系数：模 $p$ 至少有一向量取非零值（否则极化会使整个双线性型为零）；将它提升为基向量并正交拆下，再归纳。中国剩余定理将这些基拼成模 $d$ 的基，所得单位对角元 $a_1,\ldots,a_r$ 的乘积与 $\det A$ 相差单位平方。

记 $G(t,d)=\sum_{x\bmod d}e^{2\pi i t x^2/d}$。对奇 $p$ 和 $p\nmid t$，按 $x=y+p^{m-1}z$ 分组，内和迫使 $p\mid y$，从而 $G(t,p^m)=pG(t,p^{m-2})$（$m\ge2$，$G(t,1)=1$）。习题 60 e) 给出 $m=1$ 的比值 $\ell_p(t)$；再由中国剩余定理的因子分解得 $G(t,d)/G(1,d)=(t/d)$。习题 60 d) 给出 $G(1,d)=\varepsilon_d\sqrt d$。于是
$$
\tau_Q(c,d)=\prod_{j=1}^r G(-ca_j/2,d)
=\left(\frac{\det A}{d}\right)
 \left(\overline{\varepsilon_d}\left(\frac{2c}{d}\right)\sqrt d\right)^r .
$$
此处 $2$ 在模 $d$ 中取逆，且 $\varepsilon_d(-1/d)=\overline{\varepsilon_d}$；这也固定了法文版未标共轭处的符号。

**k)** 在 g) 的范围下，若 $g\equiv I\bmod 4N$，则 $au=u$ 在 $D$ 中、$abQ(u)\in2\mathbf Z$、$d\equiv1\bmod4N$ 且 $(d,2c\det A)=1$。每个整除 $\det A$ 的素数都整除 $N$，因为 $D$ 被 $N$ 消去。对奇 $p\mid\det A$，二次互反律和 $d\equiv1\bmod4p$ 给出 $(p/d)=(d/p)=1$；若 $2\mid\det A$，则 $d\equiv1\bmod8$ 并有 $(2/d)=1$。所以 j) 的行列式符号和 $\varepsilon_d$ 都为 $1$。h)–j) 给出
$$
\Theta_u(gz)=\left(\frac{2c}{d}\right)^r(cz+d)^{r/2}\Theta_u(z).
$$
对 $c=0$ 的矩阵，作用是 $4N$ 的整数倍平移，结论由 e) 得出。若在同余子群中 $c\ne0,d\le0$，可在右侧乘上适当的 $4N$ 倍平移使新的 $d>0$，再用 e) 消去平移，得到同样的权及常数乘子。

最后，$\Theta_u$ 在各尖点全纯：对任一整系数行列式为 $1$ 的矩阵，若 $c\ne0$，写 $gz=a/c-1/[c(cz+d)]$，将 $u+L$ 按 $2|c|L$ 分组。$e^{i\pi aQ(x)/c}$ 在每组恒定，余项用 c) 后，在除去权因子 $(cz+d)^{r/2}$ 后至多差一个常数相位，得到有限个级数的组合，指数关于 $z$ 的频率是 $Q(v)/8\ge0$、$v\in L^*$。这些频率因 $A^{-1}$ 有理而有公分母，且高斯和在高处绝对一致收敛。若 $c=0$，原级数本身已给出所需展开。这给出星号说明中的权和尖点条件。

---
