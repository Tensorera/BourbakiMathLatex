## 题面

\* 我们假设 $k$ 是一个域。设 $g$ 是域 $k$ 上的一个李代数，维数为 $n$ ，U 为其包络代数。证明 $dhU = n$ 。（利用第 196 页习题 26、习题 27，d)，以及第 197 页习题 28，c)。）\*

## 解答

记 $U=U(\mathfrak g)$，以增广作用于 $k$。$U^\circ\simeq U$，故按习题 26 的投射维数等式，只须求 $\operatorname{dp}_U k$。Chevalley–Eilenberg 分解的第 $j$ 项为 $U\otimes_k\bigwedge^j\mathfrak g$，以通常的作用项和括号项为微分。其正合性也可用 PBW 过滤验证：给 $U$ 的过滤次数加上外幂次数，则伴随分次分解是对称代数上由基变量定义的 Koszul 分解，因逐次降低有限过滤次数，原分解正合。该分解长 $n$，给出上界。

为证下界，令 $L=k$ 带有一维作用 $x\cdot 1=\operatorname{tr}(\operatorname{ad}x)$。迹杀掉交换子，故此为李代数模。取非零体积形式 $\omega\in\bigwedge^n\mathfrak g^*$。当 $n>0$，每个 $(n-1)$-上链为 $\iota_x\omega$ 的形式（将 $L$ 的向量空间识别为 $k$）。在平凡系数的复形中，由 Cartan 公式，
$$
d_0\iota_x\omega=\mathcal L_x\omega
= -\operatorname{tr}(\operatorname{ad}x)\omega .
$$
其中 Lie 导数逐参数施加 $-\operatorname{ad}x$。在系数 $L$ 中，微分还加上 $\chi\wedge(-)$，其中 $\chi=\operatorname{tr}\operatorname{ad}$，而 $\chi\wedge\iota_x\omega=\chi(x)\omega$。两项抵消，故所有最高次上链都不是非零余边界，得到 $\operatorname{Ext}_U^n(k,L)\simeq L\otimes_k\bigwedge^n\mathfrak g^*\ne0$。当 $n=0$，$U=k$，维数直接为零。

---
