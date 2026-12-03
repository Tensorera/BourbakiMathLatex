## 题面

仅在习题 1 至 5 中，K 表示一个完备的非阿基米德、非离散的赋值域，其赋值记为 $x \mapsto |x|$ 。我们还用 $\mathrm{G} \subset \mathbf{R}_{+}^{*}$ 表示 $\mathrm{K}^{*}$ 在映射 $x \mapsto |x|$ 下的像。所考虑的巴拿赫空间都是 $\mathrm{K}$ 上的巴拿赫空间。

我们用 A 表示 K 的由元素 $x \in \mathrm{K}$（满足 $|x| \leqslant 1$）组成的子环；它是一个局部环，其极大理想由 $x \in \mathrm{A}$（满足 $|x| < 1$）组成。

设 I 是一个集合，E 是巴拿赫空间 $\mathcal{C}_{0}(\mathrm{I})$（参见习题 1 的问题 c)）。对 $i \in I$，用 $\varphi_{i} \in E$ 表示 $\{i\}$ 的特征函数。设 $u \in \mathcal{L}^{\mathrm{c}}(\mathrm{E})$ 满足 $\|u\| \leqslant 1$ 。

**a)** 子空间 $E_{0}$ 由这样的元素 $x \in E$ 组成：$\|x\| \leqslant 1$；它在 u 下稳定。

**b)** 对 A 的每个非零理想 a，线性映射 u 通过过渡到商定义一个自同态 $u_{a}$，它作用于 A/a-模 $E_{a} = E_{0}/aE_{0}$ 。这个 A/a-模是自由的，且 $u_{a}$ 的像包含于一个有限生成的子模中。

**c)** 存在唯一的形式级数 $f_{u} \in A[[t]]$，使得对 A 的每个非零理想 a，$f_{u}$ 在 $(A/\mathfrak{a})[[t]]$ 中的像等于 A, VIII, p. 455 中定义的多项式 $\det(1 - tu_{\mathfrak{a}})$。

$d)$ 设 $v \in \mathcal{L}^{\mathrm{c}}(\mathrm{E})$，并设 $c \in \mathrm{K}^{*}$ 满足 $\|cv\| \leqslant 1$ 。形式级数 $f_{cv}$ 与满足此性质的 $c$ 的选取无关。

我们将用 $\det(1-tv)$ 表示形式级数 $f_v$，这里 $c \in \mathbf{K}^*$ 为任意满足 $\|cv\| \leqslant 1$ 的元素。

## 解答

记 $A$ 为赋值环，令 $u_{ij}=(u\varphi_j)(i)$ 及 $\rho_i=\sup_j|u_{ij}|$。由习题 2(b)，$\rho_i$ 在有限集外趋于零。

**a)** $\|u\|\le1$ 直接给出 $u(E_0)\subset E_0$，且 $E_0$ 是 $A$-模。

**b)** 对非零理想 $\mathfrak a$，由 $A$-线性，$\mathfrak a E_0$ 也稳定。该子模正是所有坐标均在 $\mathfrak a$ 的 $x\in E_0$ 所组成的子模。为证反包含，取 $0\ne c\in\mathfrak a$；在有限集外 $\|x(i)\|\le|c|$，故尾部在 $cE_0$，而有限部分显然在 $\mathfrak a E_0$。于是约化后 $E_{\mathfrak a}\simeq(A/\mathfrak a)^{(I)}$。当 $\rho_i\le|c|$ 时第 $i$ 输出坐标模 $\mathfrak a$ 为零，因此像在一个有限坐标子模中。

**c)** 对 $n\ge1$ 定义
$$
a_n(u)=(-1)^n\sum_{\substack{J\subset I\\ |J|=n}}\det(u_{ij})_{i,j\in J},\qquad a_0(u)=1 .
$$
行列式的绝对值至多 $\prod_{i\in J}\rho_i$。因为 $\rho_i\le1$ 且在有限集外趋零，各项在有限集外趋零，故按有限部分和取极限给出 $a_n(u)\in A$。模 $\mathfrak a$ 后，只需保留 b) 的有限行集，其中之主子式的和恰是 $\det(1-tu_{\mathfrak a})$ 的系数。这里约化也与上述和相容，因为可用一点更小的非零主理想控制和的尾部。故 $f_u(t)=\sum_n a_n(u)t^n$ 有所需性质。唯一性来自所有非零主理想交为零。

**d)** 印本若照字面读作 $f_{cv}(t)$ 本身与 $c$ 无关，则取一维空间及 $v=1$ 即得反例 $f_{cv}(t)=1-ct$。正确的不变量是 $f_{cv}(t/c)$。的确，对任意完全连续 $v$，其行范数有界且在有限集外趋零，故 c) 的主子式公式也直接在 $K$ 中定义 $a_n(v)$。每个 $n$ 阶主子式齐次，故 $a_n(cv)=c^n a_n(v)$，所以 $f_{cv}(t/c)=\sum_n a_n(v)t^n$ 与 $c$ 无关。这就是下文使用的 $\det(1-tv)$。

---
