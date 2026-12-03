## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

我们沿用上一习题的记号。

设 $\boldsymbol{\mu} = (\mu_n)_{n\in \mathbf{N}}$ 为满足条件 (24) 的实数序列。我们考虑测度 $\nu \in \mathcal{M}_{\mathrm{m}}(\mathbf{R})$ （使 $\mu_{n} = \nu (x^{n})$ ，对所有 $n\in \mathbf{N}$ ）的唯一性问题。我们假设半双线性形式 $b_{\boldsymbol{\mu}}$ 是分离的（参见上一习题的问题 $f$ ））。

**a)** 若存在具有紧支撑的测度 $\nu \in \mathcal{M}_{\mathrm{m}}(\mathbf{R})$ 使 $\nu(x^{n}) = \mu_{n}$ （对所有 $n \in \mathbf{N}$ ），则 $\nu$ 是 $\mathcal{M}_{\mathrm{m}}(\mathbf{R})$ 中使 $\nu(x^{n}) = \mu_{n}$ （对所有 $n \in \mathbf{N}$ ）成立的唯一测度。

**b)** 设 $\nu \in \mathcal{M}_{\mathrm{m}}(\mathbf{R})$ 满足 $\nu (x^n) = \mu_n$ （对所有 $n\in \mathbf{N}$ ）。对每个 $p\in \mathbf{C}[\mathrm{X}]$ ，我们有 $p\in \mathcal{L}^2 (\mathbf{R},\nu)$ 且 $\| p\| = b_{\mu}(p,p)$ 。

**c)** 从 C[X] 到 $\mathcal{L}^{2}(\mathbf{R},\nu)$ 的典范单射通过连续性与过渡到商，定义了从 $E_{\mu}$ 到 $\mathrm{L}^{2}(\mathbf{R},\nu)$ 的一个等距。在下文中，我们把 $E_{\mu}$ 与它的像等同起来，该像是 $\mathrm{L}^{2}(\mathbf{R},\nu)$ 的一个闭子空间。

$d)$ 我们有 $u_{\mu} \subset m_x$ ，其中 $m_x$ 表示乘以 $x$ 的算子（在 $\mathrm{L}^2(\mathbf{R}, \nu)$ 中）。

**e)** 测度 $\nu$ 是常函数 1 关于 $m_x$ 的谱测度。

**f)** 设 $\nu \in \mathcal{M}_{\mathrm{m}}(\mathbf{R})$ 。我们有 $\nu(x^n) = \mu_n$ （对所有 $n \in \mathbf{N}$ ），当且仅当存在希尔伯特空间 F 与 F 上满足下列条件的自伴部分算子 $v$ ：

**(i)** 空间 $E_{\mu}$ 是 F 的闭子空间，且从 $E_{\mu}$ 到 F 的典范单射是等距的；

**(ii)** 我们有 $u_{\mu} \subset v$ ；

**(iii)** 测度 $\nu$ 是常函数 $1 \in E_{\mu}$ 关于 v 的谱测度。

**g)** 存在唯一的测度 $\nu \in \mathcal{M}_{\mathrm{m}}(\mathbf{R})$ 使 $\nu(x^{m}) = \mu_{n}$ （对所有 $n \in \mathbf{N}$ ），当且仅当部分算子 $u_{\boldsymbol{\mu}}$ 本质自伴。

**h)** 设 $\nu_{lg}$ 为 R 上的正测度，其支撑含于 $R_{+}$ ，且它在 $R_{+}^{*}$ 上的限制相对于勒贝格测度具有密度

$$
t \mapsto \frac {1}{t} \exp (- \log (t) ^ {2} / 2)
$$

设 $\widetilde{\nu}_{lg}$ 为 R 上的正测度，其支撑含于 $R_{+}$ ，它在 $R_{+}^{*}$ 上的限制以密度 $t \mapsto 1 + \sin(2\pi \log(t))$ 相对于 $\nu_{lg}$ 定义。

我们有 $\nu_{\mathrm{lg}} \in \mathcal{M}_{\mathrm{m}}(\mathbf{R})$ 且 $\widetilde{\nu}_{\mathrm{lg}} \in \mathcal{M}_{\mathrm{m}}(\mathbf{R})$ 。

**i)** 我们有 $\nu_{\mathrm{lg}}(x^n) = \widetilde{\nu}_{\mathrm{lg}}(x^n)$ （对所有 $n\in \mathbf{N}$ ）。

## 解答

**a)** 设已知实现测度 $\nu$ 的支撑在 $[-R,R]$。任一具有相同矩的 $\widetilde\nu$ 满足
$$
\widetilde\nu(\{|x|\ge r\})\le r^{-2n}\mu_{2n}\le\mu_0(R/r)^{2n}
\quad(r>R).
$$
令 $n\to\infty$ 得 $\widetilde\nu$ 同样支撑在 $[-R,R]$。在此紧区间多项式一致稠密于连续函数；两测度由矩条件在多项式上的积分相同，继而在所有连续函数上积分相同，故相等。

**b)** 由全体矩绝对有限，$|p|^2$ 可积，且
$$
\|p\|_{L^2(\nu)}^2=\int|p|^2\,d\nu=b_\mu(p,p).
$$
印本左侧缺平方；等价地 $\|p\|_{L^2}=\sqrt{b_\mu(p,p)}$。

**c)** b) 表明 $p\mapsto[p]_{L^2(\nu)}$ 的核为形式零空间，并且诱导的等距线性映射延拓到完备化 $E_\mu$。完备等距像是闭的。这里分离假设亦保证多项式本身单射入 $L^2(\nu)$。

**d)** 多项式 $p$ 与 $xp$ 皆平方可积，故在该嵌入下 $m_x[p]=[Xp]=u_\mu[p]$，即 $u_\mu\subset m_x$。

**e)** 乘法算子 $m_x$ 在 Borel 集 $B$ 上的谱投影是乘以 $\mathbf1_B$，所以 $1$ 的标量谱测度给出 $\langle1,\mathbf1_B\rangle=\nu(B)$。

**f)** 若矩条件成立，取 $F=L^2(\nu)$、$v=m_x$；c)–e) 给出三条条件。反过来，若三条条件成立，$v$ 在多项式子空间上与 $u_\mu$ 一致，故 $v^n1=[X^n]$。谱定理于是给出 $\nu(x^n)=\langle1,v^n1\rangle=b_\mu(1,X^n)=\mu_n$。

**g)** 按前后语境，题面 $\nu(x^m)=\mu_n$ 应为 $\nu(x^n)=\mu_n$。若 $u_\mu$ 本质自伴，设 $T=\overline{u_\mu}$；任何 f) 的自伴扩张 $v$ 因闭而包含 $T$。对 $\lambda\notin\mathbb R$，给定 $x\in E_\mu$，用 $y=R(T,\lambda)x$ 得 $(\lambda-v)y=x$，故 $R(v,\lambda)|_{E_\mu}=R(T,\lambda)$。对共轭 $\lambda$ 也成立，故 $E_\mu$ 约化该预解式，其谱测度限制为 $T$ 的谱测度。于是 $1$ 的谱测度由 $T$ 唯一决定。

反过来，若 $u_\mu$ 不本质自伴，上一题的共轭给出两个相同的非零亏指数，故在 $E_\mu$ 本身有至少两个不同的自伴扩张。它们关于 $1$ 的谱测度必不同：若相同，则对任意多项式 $p,q$ 及 $\lambda\notin\mathbb R$，
$$
\langle [p],R(v,\lambda)[q]\rangle
=\int\overline{p(x)}(\lambda-x)^{-1}q(x)\,d\nu(x)
$$
均由同一测度给出。多项式稠密，故两扩张的预解式相等，因而算子相等，矛盾。由 f) 这两个测度都实现所求矩，完成等价证明。

**h)、i)** 先取题给标准的无原子解释，两测度在 $0$ 处质量为零。以 $s=\log t$ 作变量代换，对于 $n\ge0$，
$$
\int_0^\infty t^n\,d\nu_{\mathrm{lg}}(t)
=\int_\mathbb R e^{ns-s^2/2}\,ds
=\sqrt{2\pi}\,e^{n^2/2}.
$$
第二个密度的乘子 $1+\sin(2\pi s)$ 介于 $0$ 与 $2$，故也是正测度且所有矩有限。两者的第 $n$ 阶矩之差是
$$
e^{n^2/2}\int_\mathbb R e^{-y^2/2}\sin(2\pi(y+n))\,dy=0,
$$
其中 $y=s-n$，利用 $n$ 为整数使正弦不变，且被积函数为奇函数。两个测度因其正半轴密度不同而不同。若仅按题面指定在严格正半轴的限制，则 $0$ 的原子质量未定。任意有限原子质量都不影响 h) 或正阶矩，i) 在 $n=0$ 时要求两者在 $0$ 的质量相同。

---
