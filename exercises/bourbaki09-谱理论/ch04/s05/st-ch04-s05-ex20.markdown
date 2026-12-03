## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 $u$ 为希尔伯特空间 E 上的一个部分算子。我们用 $\mathrm{dom}(u)^{\mathrm{an}}$ 表示由满足下列条件的向量 $x \in \mathrm{E}$ 组成的空间：$x \in \mathrm{dom}(u^n)$ 对每个整数 $n \in \mathbf{N}$ 成立，且幂级数

$$
\sum_ {n \in \mathbf {N}} \frac {\| u ^ {n} (x) \|}{n !} z ^ {n}\tag{23}
$$

的收敛半径 > 0。$\text{dom}(u)^{\text{an}}$ 的元素称为 u 的解析向量。

设 $x$ 为 E 中的一个元素，$x$ 属于 $\mathrm{dom}(u^n)$ （对所有 $n \in \mathbf{N}$ ）。设 $\mathrm{E}_x$ 为由诸向量 $u^n(x)$ （$n \in \mathbf{N}$ ）生成的 E 的子空间的闭包，$u_x$ 为 $\overline{\mathrm{E}}_x$ 上以 $\mathrm{E}_x$ 为定义域、由 $u$ 通过过渡到子空间导出的部分算子。我们称 $x$ 是 $u$ 的一个唯一性向量，如果 $u_x$ 本质自伴。

**a)** 假设 u 对称，且 E 含有 u 的唯一性向量的一个完全子集。则 u 本质自伴。（证明 $u + i1_{E}$ 的像与 $u - i1_{E}$ 的像都在 E 中稠密。）

以下设 u 对称，且 E 含有解析向量的一个完全子集。

**b)** 对 u 的每个解析向量 x，部分算子 $u_{x}$ （在 $\overline{E}_{x}$ 上）有一个自伴扩张。

**c)** 设 $x$ 为 $u$ 的一个解析向量，$r > 0$ 为幂级数 (23) 的收敛半径。设 $v$ 为 $u_x$ 的一个自伴扩张。对每个 $t \in \mathbf{R}$ （满足 $|t| < r$ ），我们有

$$
\langle e ^ {i t v} (x) \mid x \rangle = \sum_ {n \in \mathbf {N}} \frac {(i t) ^ {n}}{n !} \langle u ^ {n} (x) \mid x \rangle .
$$

（利用 $x$ 关于 $v$ 的谱测度，证明左端是定义在由 $t \in \mathbf{C}$ （满足 $|t| < r$ ）组成之集上的一个解析函数的限制，并计算该函数在 0 处的幂级数展开。）

**d)** 对每个 $t \in R$ ，酉算子 $e^{itv}$ 只依赖于 $u_x$ ，且算子 $u_x$ 本质自伴。（利用 V 第 428 页定理。） e) 由此推出 u 本质自伴。

**e)** E 上闭的对称部分算子 u 自伴，当且仅当 $\text{dom}(u)^{\text{an}}$ 在 E 中稠密。

## 解答

记 $D_x=\operatorname{span}\{u^nx:n\ge0\}$、$H_x=\overline{D_x}$。题面的闭包符号按原书应理解为 $u_x$ 在 $H_x$ 中的定义域为 $D_x$。$D_x$ 在 $u$ 下稳定。

**a)** 若 $x$ 是唯一性向量，$u_x$ 的闭包自伴，故 $u_x\pm i$ 的像均稠密于 $H_x$：自伴闭包的对应像是 $H_x$，且图闭包允许在原域逼近。于是 $H_x\subseteq\overline{\operatorname{ran}(u\pm i)}$。全体给定唯一性向量张成稠密子空间，故两个像在 $E$ 中均稠密。稠定对称算子的亏空间判据给出 $u$ 本质自伴。

**b)** $u_x$ 对称，各矩 $m_n=\langle x,u^nx\rangle$ 为实数，因为对称性可逐次转移 $u$，使 $m_n=\langle u^nx,x\rangle$。因此 $\langle u^ix,u^jx\rangle=m_{i+j}$ 也都是实数。系数共轭 $p(u)x\mapsto\bar p(u)x$ 保持范数，因而良定义并延拓为 $H_x$ 的共轭线性等距对合 $J$。它与 $u_x$ 在 $D_x$ 上交换，由伴随定义也与 $u_x^*$ 交换。因共轭线性，$J$ 将 $\ker(u_x^*-i)$ 等距送到 $\ker(u_x^*+i)$。两个亏指数相同，故由 von Neumann 扩张定理存在自伴扩张 $v$。

**c)** 按本书内积第一变量共轭线性的约定，题式右端应为 $(-it)^n$；若将内积中的两向量对调，才用 $(it)^n$。设 $\nu$ 是 $x$ 关于 $v$ 的谱测度。因 $D_x$ 在 $v$ 下稳定，$v^n x=u^nx$。对 $0<s<r$，用 Cauchy–Schwarz 和单调收敛得
$$
\int_{\mathbb R} e^{s|\lambda|}\,d\nu(\lambda)
\le \|x\|\sum_{n\ge0}\frac{s^n}{n!}\|u^n x\|<\infty.
$$
因此 $\int e^{-iz\lambda}\,d\nu(\lambda)$ 在条带 $|\operatorname{Im}z|<r$ 上全纯：在任一紧子集上可以选稍大的指数作支配，容许逐项求导。对实数 $t$ 该积分为 $\langle e^{itv}x,x\rangle$；在 $0$ 展开得到
$$
\langle e^{itv}x,x\rangle
=\sum_{n=0}^\infty\frac{(-it)^n}{n!}\langle u^nx,x\rangle
\quad(|t|<r).
$$
例如 $u=1$ 时，两种符号已经不同。

**d)** 若 $v,w$ 为两个自伴扩张，c) 给出它们关于 $x$ 的谱测度 Fourier 变换在 $0$ 附近相等。恒等定理使它们在整个条带上相等，Fourier 唯一性遂给出谱测度相同。对任意多项式 $p,q$，有
$$
\langle p(v)x,e^{itv}q(v)x\rangle
=\int \overline{p(\lambda)}e^{it\lambda}q(\lambda)\,d\nu(\lambda),
$$
且 $p(v)x=p(u)x$、$q(v)x=q(u)x$。所以 $v,w$ 产生的酉算子在稠密多项式子空间的所有矩阵系数相同，从而对每个 $t$ 都相同。酉群决定其生成元，或由半轴 Laplace 积分恢复预解式（习题 8），故 $v=w$。一个有自伴扩张的闭对称算子若有非零亏空间，改变亏空间之间的酉识别即可产生不同的扩张。因此这个唯一性证明了 $u_x$ 本质自伴。

**e)** 每个解析向量由 b)–d) 知为唯一性向量，题设有全体的解析向量族，所以 a) 给出 $u$ 本质自伴。

**f)** 法文印本把最后一问编号为 f)。若闭对称的 $u$ 有稠密解析向量，由 e) 本质自伴，闭性随即给出自伴。反之，自伴 $u$ 的紧谱支撑向量由习题 19 稠密，且在这样的向量上 $\|u^nx\|\le M^n\|x\|$，故都是解析向量。

---
