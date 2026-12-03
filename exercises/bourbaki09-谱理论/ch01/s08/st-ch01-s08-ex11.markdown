## 题面

下面所有的 Banach 空间与所有的 Banach 代数都是复的。

设 X 为一度量空间，其距离记作 d。函数 $f: X \to C$ 称为 Lipschitz 函数，如果存在实数 $c \geqslant 0$，使得对 X 中所有 $x$ 与 $y$ 有

$$
| f (x) - f (y) | \leqslant c d (x, y)
$$

（参见 FVR，IV，第 7 页，定义 1）。我们用 $\mathrm{Lip}_b(\mathrm{X})$ 表示 X 上有界 Lipschitz 函数所成的集合。

**a)** 集合 $\mathrm{Lip}_b(\mathrm{X})$ 是 $\mathcal{C}(\mathrm{X})$ 的一个子代数。

**b)** 赋以范数

$$
\| f\| = \sup_{x\in \mathrm{X}}|f(x)| + \sup_{\substack{x,y\in \mathrm{X}\\ x\neq y}}\frac{|f(x) - f(y)|}{d(x,y)},
$$

以及对合 $f \mapsto \overline{f}$ 后，代数 $\mathrm{Lip}_b(\mathrm{X})$ 是一个交换对合 Banach 代数。它一般不是星代数。

**c)** 对任意交换 Banach 代数 A，我们用 $\mathsf{X}_{m}(\mathsf{A})$ 表示度量空间 $\mathsf{X}(\mathsf{A})$，它赋有由 A 的对偶 $A'$ 的范数所诱导的距离。度量空间 $\mathsf{X}_{m}(\mathsf{A})$ 是完备的，且直径 $\leqslant 2$。

**d)** 设 A 为幺交换 Banach 代数。Gelfand 变换把 A 映到 $\operatorname{Lip}_{b}(\mathsf{X}_{m}(\mathsf{A}))$ 中。若 A 是半单的，则它诱导从 A 到其像上的一个同胚。

以下我们假设 X 是紧度量空间。记 $A = \operatorname{Lip}_{b}(X)$。

**e)** 映射 $\varphi$ 把 $x \in X$ 映到特征标 $f \mapsto f(x)$，它是从 $X$ 到 $X(A)$ 上的一个同胚。

**f)** 设 $d_{1}$ 为由同胚 $\varphi$ 诱导的 X 上的距离。则 $d_{1}$ 与 d 等价。

## 解答

记 $L(f)=\sup_{x\ne y}|f(x)-f(y)|/d(x,y)$。

**a)、b)** $L(fg)\le\|f\|_\infty L(g)+\|g\|_\infty L(f)$，故有界 Lipschitz 函数组成代数，$\|f\|_\infty+L(f)$ 次乘。共轭等距且为对合。若 $(f_n)$ 在此范数下 Cauchy，则一致收敛到 $f$；对固定 $n$ 把 $f_n-f_m$ 的 Lipschitz 差分界逐对令 $m\to\infty$，即可知 $L(f_n-f)\to0$，故完备。一般不是 $C^*$-代数，例如在 $[0,1]$ 上取 $f(t)=t$，则 $\|f\|=2$，而 $\|f^*f\|=\|t^2\|_\infty+L(t^2)=3<4$。

**c)** 特征范数至多 $1$，故直径至多 $2$。一列范数 Cauchy 特征在 $A'$ 中收敛，其极限线性且乘法，因为逐点值收敛。一般非幺情形无法排除这个极限为零。例如令 $A$ 为序列代数 $\{a:\sup_n n|a_n|<\infty,\ n|a_n|\to0\}$，取逐点乘积和 $\|a\|=\sup_n n|a_n|$；第 $n$ 个点评价是非零特征，范数为 $1/n$，故是 Cauchy 列却在 $X(A)$ 中无极限。这反驳了题面的一般完备性。在含单位时，极限在 $1$ 处取 $1$，故完备；一般若包含零特征，所得集合也完备。

**d)** $\|\mathcal Ga\|_\infty\le\|a\|$，且 $|\chi(a)-\eta(a)|\le\|\chi-\eta\|\|a\|$，故 Gelfand 变换连续进入该 Lipschitz 代数。半单性保证单射，但印本的拓扑同胚一般不成立。取 $A=C^2([0,1])$ 赋通常的 $C^2$ 代数范数（例如各阶除以阶乘后求和）。特征是各点评价，因多项式在范数中稠密且坐标谱为 $[0,1]$。对偶距离与通常距离双边可比：上界来自 $\|f'\|_\infty\le\|f\|$，下界来自以坐标函数测试。于是 $\mathcal G(n^{-2}\sin(nt))$ 的 Lipschitz 范数趋零，但原函数的二阶导数范数不趋零。故逆不连续。

**e)** $A$ 分离点，因为有界距离函数可用于测试。对任一特征 $\chi$，若有限个 $f_i-\chi(f_i)$ 没有公共零点，则 $\sum_i|f_i-\chi(f_i)|^2$ 严格正，且由紧性远离零。它的倒数仍有界 Lipschitz，故它在 $A$ 中可逆；但它被 $\chi$ 消去（各乘积有一个消去因子），矛盾。由紧性，所有这类函数有公共零点 $x$，故 $\chi$ 是点评价。于是点评价给出从紧空间 $X$ 到 Hausdorff 特征空间的连续双射，因而是同胚。

**f)** 由范数定义，$d_1(x,y)\le d(x,y)$。设 $D$ 为 $X$ 的直径，用 $z\mapsto d(z,y)$ 测试，它的一致范数至多 $D$、Lipschitz 常数至多 $1$。归一化得 $d_1(x,y)\ge d(x,y)/(D+1)$，故两距离等价。

---
