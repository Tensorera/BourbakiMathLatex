## 题面

设 G 为局部紧群，β 为 G 上的一个左 Haar 测度。若 G 不约化为 e，则 L¹(G,β) 是一个（对卷积的）具有异于 0 的零因子的代数。为作出 L¹(G,β) 中两个使 f * g = 0 的非零元素 f, g，可按如下方式进行：

$1^{\circ}$ $\mathbf{G}$ 含有一个紧子群 $\mathbf{H}$ （不约化为 $e$ ），且在其中 $\Delta(x)=1$ 的情形。取 $f$ 为一个集合 $\mathbf{A}$ 的特征函数，取 $g$ 为两个特征函数之差 $\varphi_{s\mathbf{B}}-\varphi_{\mathbf{B}}$ ，其中 $\mathbf{A}$ 与 $\mathbf{B}$ 适当选取。

$2^{\circ}$ $\mathbf{G} = \mathbf{Z}$ 的情形。证明这时可取

$$
f (n) = \frac {1}{2 n - 1} - \frac {1}{2 n + 1}
$$

对所有 $n \in \mathbf{Z}$ ，以及 $g(n) = f(-n)$ 。

$3^{\circ}$ 一般情形。先证明 G 中存在一个 $a \neq e$ 使 $\Delta(a) = 1$ 。于是 $a$ 生成的子群在 G 中的闭包 H 或者是一个紧子群，或者是一个同构于 Z 的子群 (GT, V, §1, Exer. 2)。第一种情形用 $1^{\circ}$ 的结果；第二种情形取

$$
f (t) = \sum_ {n = - \infty} ^ {+ \infty} \alpha_ {n} \varphi_ {\mathrm{U} a ^ {- n}} (t), \quad g (t) = \sum_ {n = - \infty} ^ {+ \infty} \beta_ {n} \varphi_ {a ^ {n} \mathrm{U}} (t),
$$

适当选取 U 与序列 $(\alpha_{n})$ 、$(\beta_{n})$ （借助 $2^{\circ}$ ）。

## 解答

**1°** 取 $s\in H\setminus\{e\}$，并取紧单位邻域 $V$，令 $A=VH$。它是紧右 $H$ 不变集，Haar 测度为正。于是 $f=1_A$ 非零，而 $f*\varepsilon_s=f$，因为 $\Delta(s)=1$。取一个正测度紧单位邻域 $B$，小到 $sB$ 与 $B$ 不交，令 $g=1_{sB}-1_B$。它是 $\varepsilon_s*(1_B\beta)-1_B\beta$ 的密度，故非零且由结合律 $f*g=0$。

**2°** 题给的 $f(n)=-2/(4n^2-1)$ 是偶函数。若按题取 $g(n)=f(-n)$，则 $(f*g)(0)=\sum_n f(n)^2>0$，所以这对函数有误。一个正确构造是在圆周上取两个非零实偶的光滑函数 $F,Q$，支集不交（分别支承于零点和 $\pi$ 附近的小弧）。设 $a_n,b_n$ 为它们的 Fourier 系数。它们都为实数，且由二次分部积分有 $O(n^{-2})$ 衰减，故 $a,b\in\ell^1(\mathbb Z)$。两序列非零，而它们的卷积的 Fourier 和是 $FQ=0$，故 $a*b=0$。

**3°** 若所有非单位元都不在 $\ker\Delta$，则模函数是到交换群 $\mathbb R_+^*$ 的单射，迫使 $G$ 交换，进而 $\Delta=1$，与 $G$ 非平凡矛盾。故取 $a\ne e$ 且 $\Delta(a)=1$。$a$ 生成的闭子群 $H$ 或紧，或为离散的无限循环群，按题给循环子群定理。紧情形用 **1°**。离散情形取相对紧开单位邻域 $U$，使 $U^{-1}U$ 与 $UU^{-1}$ 都只在 $e$ 处遇 $H$。则诸 $Ua^n$ 两两不交，诸 $a^nU$ 也两两不交。以 **2°** 的零因子系数 $a_n,b_n$ 构造测度 $\lambda=\sum_n a_n\varepsilon_{a^n}$、$\rho=\sum_n b_n\varepsilon_{a^n}$，它们有界且 $\lambda*\rho=0$。再令 $f\beta=(1_U\beta)*\lambda$、$g\beta=\rho*(1_U\beta)$，即题面形式，第一列系数按 $n\mapsto-n$ 取。因模为一，各平移项恰是相应示性函数，且不交和的两个 $L^1$ 函数都非零。结合律给 $(f\beta)*(g\beta)=0$。

---
