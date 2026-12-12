## 题面

**第 12 题**

设 A 为 Noether 局部环，并设 M 与 N 为非零的有限生成 $\mathrm{A}$-模。假设 M 的投射维数有限。设 $q$ 为使 $\operatorname{Tor}_q^A(M, N) \neq 0$ 的最大整数。

**a)** 假设 $\mathrm{prof}_{\mathrm{A}}(\mathrm{Tor}_{q}^{\mathrm{A}}(\mathrm{M},\mathrm{N})) = 0$ 。证明等式 $\mathrm{prof}_{\mathrm{A}}(\mathrm{N}) + q = \mathrm{dp}_{\mathrm{A}}(\mathrm{M})$ （可对 $\mathrm{prof}_{\mathrm{A}}(\mathrm{N})$ 用归纳法推理，考虑一个元素 $x$ （属于 $\mathfrak{m}_{\mathrm{A}}$ ，且在 N 中为非零因子））。

**b)** 我们进一步假设 A-模 $M \otimes_{A} N$ 具有有限长度。由 a) 推出：$\operatorname{Tor}_{i}^{A}(M, N)$ 对 i > depth(A) - depth(M) - depth(N) 为零，且在等号成立时非零。特别地，$\operatorname{prof}(M) + \operatorname{prof}(N) \leqslant \operatorname{prof}(A)$ 。

## 解答

**a)** 若 $\operatorname{prof}N=0$，取分解末项次数 $d=\operatorname{pd}M$。其秩非零且微分的系数在极大理想中，故 $N$ 的非零 socle 在该末项张量中给非零同调，得 $q=d$。若 $\operatorname{prof}N>0$，取 $N$-正则元 $x\in\mathfrak m$。Tor 长列给 $\operatorname{Tor}_{q+1}(M,N/xN)\simeq 0:_{\operatorname{Tor}_q(M,N)}x$，高次为零。右端有原来非零的 socle，故深度零。归纳给 $\operatorname{prof}(N/xN)+q+1=d$，即所求。

**b)** 各 Tor 的支撑都在 $\operatorname{Supp}M\cap\operatorname{Supp}N=\operatorname{Supp}(M\otimes N)$ 内，故非零者均有有限长度，最高项深度为零。由 a) 和 $\operatorname{pd}M=\operatorname{prof}A-\operatorname{prof}M$，得到所求最高次数。张量在局部非零，所以该次数非负，给最后不等式。

---
