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

**a)** 设 $\mathbf{H} \subset \mathbf{C}$ 为由复数 $z$（满足 $\mathcal{I}(z) > 0$）组成的开集。函数

$$
\Theta (z) = \sum_ {n \in \mathbf {Z}} e ^ {2 i \pi n ^ {2} z}
$$

在 H 上全纯，且它满足 $\Theta(z) = (z/i)^{-1/2}\Theta(-1/z)$（对 $z\in\mathrm{H}$），其中 $z\mapsto(z/i)^{1/2}$ 是 H 上延拓函数 $iy\mapsto\sqrt{y}$ 的唯一的全纯函数。（利用练习 16，b)。）

**b)** 设 m 与 n 为严格正的整数。我们有

$$
\frac {1}{\sqrt {m}} \sum_ {k = 0} ^ {m - 1} e ^ {2 i \pi k ^ {2} n / m} = \frac {e ^ {i \pi / 4}}{\sqrt {2 n}} \sum_ {k = 0} ^ {2 n - 1} e ^ {- 2 i \pi k ^ {2} m / (2 n)}.
$$

（在上一问题的关系式中取 $z = -2in / m + iy$，并令 $y \to 0$。）

**c)** 对每个整数 $m \geqslant 1$ 以及每个 $n \in Z$，置

$$
\tau (n, m) = \sum_ {k = 0} ^ {m - 1} e ^ {2 i \pi k ^ {2} n / m}.
$$

对所有严格正的整数 $m_{1}$ 与 $m_{2}$，我们有

$$
\tau (1, m _ {1} m _ {2}) = \tau (m _ {2}, m _ {1}) \tau (m _ {1}, m _ {2}).
$$

**d)** 若 m 为奇数，我们有 $\tau(1,m)=i^{((m-1)/2)^{2}}\sqrt{m}$。（利用 a)。

**e)** 若 p 是一个奇素数，则 $\tau(n,p)=\ell_{p}(n)\tau(1,p)$，其中 $\ell_{p}$ 是 $(\mathbf{Z}/p\mathbf{Z})^{*}$ 的唯一的 2 阶特征标，被延拓到 $Z/pZ$（通过置 $\ell_{p}(0)=0$）。

**f)** 设 $p \neq q$ 为两个奇素数。我们有

$$
\ell_ {p} (q) \ell_ {q} (p) = \frac {\tau (1 , p q)}{\tau (1 , p) \tau (1 , q)}.
$$

**g)** 由此给出二次互反律的一个新证明（参看 A，V，第 156 页，练习 23）：对所有满足 $p \neq q$ 的奇素数，有

$$
\ell_ {p} (q) \ell_ {q} (p) = (- 1) ^ {(p - 1) (q - 1) / 4}.
$$

## 解答

**a)** 应先将题面的指数和变换式统一为同一归一化。设
$$
\vartheta(z)=\sum_{k\in\mathbf Z}e^{i\pi k^2z}.
$$
该级数由高斯衰减在上半平面的每个紧集上正规收敛。Poisson 公式和高斯函数的 Fourier 变换给出
$$
\vartheta(z)=(-iz)^{-1/2}\vartheta(-1/z)
$$
（先在 $z=iy$ 计算，再由恒等定理延拓，平方根在 $z=iy$ 取正值）。题面 $\Theta(z)=\vartheta(2z)$ 因而满足 $\Theta(z)=(-2iz)^{-1/2}\Theta(-1/(4z))$。题面写的变换式与该定义不相容，例如取 $z=2i$，左端大于 $1$，而右端为 $\Theta(i/2)/\sqrt2$。由 $k^2\ge k$ 和 $e^{-\pi}<1/20$，有 $\Theta(i/2)\le1+2/(e^\pi-1)<\sqrt2$。

**b)** 在 $\vartheta$ 的变换中取 $z=2n/m+iy$，令 $y\downarrow0$。对周期为 $M$ 的序列 $u(k)$，
$$
\sqrt y\sum_{k\in\mathbf Z}u(k)e^{-\pi y k^2}
\longrightarrow\frac1M\sum_{k=0}^{M-1}u(k)
$$
来自按模 $M$ 分组的高斯 Riemann 和。记 $x=2n/m$。有 $-1/(x+iy)=-1/x+iy/x^2+O(y^2)$；以上极限中可略去这个 $O(y^2)$，因为指数之差乘 $\sqrt y$ 的绝对和至多 $C\sqrt y\,y^2\sum_k k^2e^{-c y k^2}=O(y)$。两端的相位序列分别以 $m$ 和 $2n$ 为周期。再用 $(-iz)^{-1/2}\to e^{i\pi/4}/\sqrt x$，得到
$$
\frac{1}{\sqrt m}\sum_{k=0}^{m-1} e^{2\pi i k^2n/m}
=\frac{e^{i\pi/4}}{\sqrt{2n}}\sum_{k=0}^{2n-1}e^{-2\pi i k^2m/(4n)}.
$$
右端指数分母须为 $4n$；原式取 $m=n=1$，两端分别为 $1$ 和 $0$。

**c)** 此式需假定 $(m_1,m_2)=1$。此时 $k=m_2x+m_1y$ 给出模 $m_1m_2$ 的全部剩余类，且 $k^2/(m_1m_2)\equiv m_2x^2/m_1+m_1y^2/m_2\pmod1$，从而和分解。当 $m_1=m_2=2$ 时，原式两端分别为 $2+2i$ 和 $4$。

**d)** b) 令 $n=1$，得到 $\tau(1,m)/\sqrt m=e^{i\pi/4}(1+e^{-i\pi m/2})/\sqrt2$。若 $m\equiv1\pmod4$，此值为 $1$；若 $m\equiv3\pmod4$，则为 $i$，正是 $i^{((m-1)/2)^2}$。

**e)** 若 $p\nmid n$，模 $p$ 的平方方程 $k^2=t$ 有 $1+\ell_p(t)$ 个根，所以
$$
\tau(n,p)=\sum_{t\bmod p}\ell_p(t)e^{2\pi i nt/p}
=\ell_p(n)\tau(1,p).
$$
第一等式用到 $\sum_t e^{2\pi i nt/p}=0$，第二等式把 $nt$ 换元。若 $p\mid n$，则 $\tau(n,p)=p$；题面等式需限于 $p\nmid n$。

**f)** 把 c) 用于互素的 $p,q$，再在两个因子上用 e)。由 d) 两个分母均非零。

**g)** 令 $\varepsilon_m=1$ 或 $i$，依 $m\equiv1$ 或 $3\pmod4$ 而定。由 d)–f)，左端是 $\varepsilon_{pq}/(\varepsilon_p\varepsilon_q)$。两素数皆为 $3\bmod4$ 时该比为 $-1$，其余情形为 $1$，即所需 $(-1)^{(p-1)(q-1)/4}$。

---
