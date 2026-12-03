## 题面

在本节习题中，除非另有说明，G 表示赋有左哈尔测度的局部紧拓扑群，该测度记为 $\mu$。

令 X 为赋有有界正测度 $\mu$ 的局部紧空间。对于每个巴拿赫空间 F，记 S(X, $\mu$ ; F) 为从 X 到 F 的 $\mu$-可测函数按 $\mu$-几乎处处相等关系所得的等价类空间，并赋予依测度收敛拓扑（INT, IV, 第 194 页，第 5 节第 11 号）。记 A 为 $\mathcal{L}(\mathrm{L}_{\mathbf{C}}^{2}(\mathrm{X},\mu))$ 的交换子代数，它由函数 $f \in \mathcal{L}_{\mathbf{C}}^{\infty}(\mathrm{X},\mu)$ 所对应的乘法自同态组成。

记 $e\colon \mathbf{R}\to \mathbf{C}$ 为同态 $t\mapsto \exp (2i\pi t)$。

令 E 为拓扑向量空间。

**a)** 令 $f \in \mathrm{S}(\mathrm{X}, \mu; \mathbf{R})$，使得 $|f(x)| \geqslant 1$ 对 $\mu$-几乎所有 $x \in \mathrm{X}$ 都成立。存在实数 $t \in ]0, 1[$，使得

$$
\mu (\{x \in \mathrm{X} \mid t f (x) \in [ 1 / 4, 3 / 4 ] + \mathbf {Z} \}) \geqslant \frac {2}{5} \mu (\mathrm{X}).
$$

**b)** 令 u 为从 E 到 $\mathrm{S}(\mathrm{X},\mu;\mathbf{R})$ 的线性映射。对于每个 $x\in E$，记 $\varrho_{u}(x)$ 为 A 中由函数 $e\circ u(x)$ 的乘法自同态给出的元素，该函数属于 $\mathcal{L}_{\mathbf{C}}^{\infty}(\mathrm{X},\mu)$。映射 $\varrho_{u}$ 是从 G 到 $\mathrm{L}_{\mathbf{C}}^{2}(\mathrm{X},\mu)$ 的连续表示，当且仅当映射 u 连续。（若 u 不连续，使用上一问题验证 $\varrho$ 不连续。）

**c)** 令 $\varrho$ 为 E 在 $\mathrm{L}^2 (\mathrm{X},\mu)$ 中的酉表示，且其像包含于 $\mathcal{A}$。存在唯一的连续线性映射 $u\colon \mathrm{E}\to \mathrm{S}(\mathrm{X},\mu ;\mathbf{R})$，使得 $\varrho = \varrho_{u}$。（先考虑 $\mathrm{E} = \mathbf{R}$ 的情形，然后应用斯通定理。）

## 解答

视 $E$ 为实拓扑向量空间（若原为复空间，则取其底层实空间）。设 $P=[1/4,3/4]+\mathbb Z$。

**(a)** 对任一固定的 $|a|\ge1$，考察 $t\in(0,1)$ 中满足 $ta\in P$ 的比例。由于 $P$ 对取负不变，可设 $a>0$，写 $a=N+r$，$N\ge1,0\le r<1$。比例为
$$
\frac{N/2+|P\cap[0,r]|}{N+r}.
$$
当 $r\in[0,1/4]$，最小值在 $r=1/4$；当 $r\in[1/4,3/4]$，分子为 $N/2+r-1/4$，比例递增；最后一段的比例至少 $1/2$。因此总比例至少 $N/(2N+1/2)\ge2/5$。将 $a=f(x)$ 用 Fubini 在 $(t,x)$ 上积分，便存在一个 $t$ 使所给不等式成立。

**(b)** 题中的表示群是 $E$ 的加法群。$u$ 线性使 $e^{2\pi i u(x+x')}=e^{2\pi i u(x)}e^{2\pi i u(x')}$，故确为酉群同态。对模恒为一的乘子，从恒等的差依测度趋零等价于对应算子强趋恒等：一个方向用有限测度下的常函数 $1\in L^2$ 作测试；反方向对任意 $L^2$ 向量，将积分按相位差是否少于固定 $\delta$ 拆开，利用相位差至多 $2$ 及 $L^2$ 积分对小测度集的绝对连续性。若 $u$ 连续，取指数保持依测度连续，于是得到强连续，并由酉性得到联合连续。

反过来设表示连续。固定 $\varepsilon,\eta>0$，取单位元的平衡邻域 $V$，使得 $z\in V$ 时
$$
\|(e^{2\pi i u(z)}-1)1\|_2^2<4\eta/5.
$$
若某 $x\in\varepsilon V$ 满足 $A=\{|u(x)|\ge\varepsilon\}$ 有测度至少 $\eta$，把 (a) 用于限制在 $A$ 的 $f=u(x)/\varepsilon$，得 $0<t<1$，使 $t u(x)/\varepsilon$ 在 $P$ 中的集合测度至少 $(2/5)\mu(A)$。在该集合上指数与 $1$ 的距离平方至少为 $2$。但 $tx/\varepsilon\in V$，与上式矛盾。于是 $\mu(A)<\eta$，这是所需的依测度连续性。

**(c)** 先对一参数酉群用 Stone 定理得自伴生成元 $A$。因为群的各算子都是乘子，它们与所有有界乘子交换，所以预解式 $(iI-A)^{-1}$ 也交换。有限测度下，乘子代数等于自身交换子：若有界算子 $B$ 与所有乘子交换，则在有界函数 $h$ 上有 $Bh=hB1$；在示性函数上测试 $\|Bh\|_2\le\|B\|\|h\|_2$ 得 $B1$ 本质有界，再由稠密性得 $B=M_{B1}$。因此预解式为 $M_r$，其单射性表明 $r\ne0$ 几乎处处。$A=iI-(M_r)^{-1}$ 遂为乘以 $i-1/r$ 的最大乘法算子。自伴性使该函数几乎处处实值，所以一参数群写成乘以 $e^{2\pi i t f}$，其中 $f$ 为某实可测函数。

对每个 $x\in E$ 将这个结果应用于 $t\mapsto\varrho(tx)$，记其函数为 $u(x)$。用表示律比较 $\varrho(t(x+y))$ 和 $\varrho(tx)\varrho(ty)$，对所有有理数 $t$ 可取共同满测集。若实数 $d$ 满足 $e^{2\pi i td}=1$ 对所有有理 $t$，必有 $d=0$。故 $u(x+y)=u(x)+u(y)$ 几乎处处；同理对每个实数 $a$，有 $u(ax)=au(x)$。这给出线性映射，且 $\varrho=\varrho_u$。由 (b)，$u$ 连续。同一有理参数论证也保证任何另一个线性实现都逐点等于它。

---
