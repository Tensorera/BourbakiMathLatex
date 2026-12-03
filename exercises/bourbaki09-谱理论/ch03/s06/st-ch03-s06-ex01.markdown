## 题面

设 A 是 $\mathbf{C}$ 的紧子集，它等于其内部 V 的闭包。我们置 $\mathcal{C}(\mathrm{A}) = \mathcal{C}(\mathrm{A};\mathbf{C})$ 。设 $B(A)$ 是 $\mathcal{C}(\mathrm{A})$ 中由在 V 上的限制为全纯的函数 $f\in \mathcal{C}(\mathrm{A})$ 所组成的向量子空间；

它是 $\mathcal{C}(\mathrm{A})$ 的一个巴拿赫子代数。设 $u \in \mathcal{L}(\mathrm{B}(\mathrm{A}))$ 是满足 $u(f)(z) = zf(z)$ （对所有 $z \in \mathrm{A}$ 及每个 $f \in \mathrm{B}(\mathrm{A})$ ）的线性映射。

**a)** $u$ 的谱等于 A。

**b)** 对每个 $z \in V$ ，B(A) 的自同态 u - z 是指标为 1 的弗雷德霍姆自同态。

**c)** 对每个 $z \in A - V$ ，B(A) 的自同态 u - z 不是弗雷德霍姆自同态。

**d)** u 的稳定谱是 A 的边界，u 的敏感谱是空集，而 u 的本质谱是 A。

**e)** 我们假设 A 在 $\mathbf{C}$ 中的余集是连通的。对每个 $h \in \mathcal{L}^{c}(\mathrm{B}(\mathrm{A}))$ ，$u + h$ 的本质谱等于 A。

## 解答

a) 若 $\lambda\notin A$，乘法 $f\mapsto(z-\lambda)^{-1}f$ 给出逆；若 $\lambda\in A$，乘积在 $\lambda$ 处为零，不能产生常函数 $1$。故谱为 $A$。

b) 若 $\lambda\in V$，对任意 $g\in B(A)$ 且 $g(\lambda)=0$，$g/(z-\lambda)$ 的奇性在 $\lambda$ 可去，所得仍属 $B(A)$。因此像等于求值的核，有余维一。乘法单射（连续函数若只可能在 $\lambda$ 非零，而 $\lambda$ 为聚点，则为零）。所以是 Fredholm，按本书用余核维数减核维数的符号，指标为 1。

c) 若 $\lambda\in\partial A$，取 $w_j\notin A$ 趋于 $\lambda$。函数 $f_j(z)=\operatorname{dist}(w_j,A)/(z-w_j)$ 属于 $B(A)$，范数为一，且 $\|(u-\lambda)f_j\|\le\operatorname{dist}(w_j,A)+|w_j-\lambda|\to0$。故单射 $u-\lambda$ 的像不闭。

d) a)–c) 给 Calkin 中谱恰为边界。$A=\overline V$ 无孤立点，所以敏感谱为空，按本书定义余下的本质谱为整个 $A$。

e) 对紧扰动，边界仍在稳定谱、因而在本质谱中。对 $\lambda\in V$，指标保持为 1，故 $V$ 仍是谱的内部，因而在本质谱中。对连通开集 $\mathbb C\setminus A$，$u+h-\lambda$ 是全纯的指标零 Fredholm 族，且在 $|\lambda|$ 大时可逆。用局部核—余核的有限维 Schur 补（见习题 3 的论证），不可逆参数离散，其谱投影有限秩。因此该开集内所有新谱点均为敏感点，不进入本质谱。

---
